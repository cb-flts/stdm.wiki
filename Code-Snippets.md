Please see below links on code snippets illustrating the use of specific APIs:
## 1. Integrating the Document Viewer
The class responsible for managing the view of PDF documents is called **PDFViewerProxy** and is dependent on Google Chrome. It is a requirement for _chrome.exe_ to be specified in the system path. 

The code snippet below illustrates how to integrate the viewer framework in your widget:
```
from PyQt4.QtGui import (
    QMessageBox,
    QWidget
)

from stdm.network.cmis_manager import (
    PDFViewerException,
    PDFViewerProxy
)

class PDFViewerWidget(QWidget):
    def __init__(self, parent=None):
        # Create instance of viewer proxy
        try:
            self._pdf_proxy = PDFViewerProxy(self)
        except PDFViewerException as pve:
            QMessageBox.warning(
                self,
                'View PDF Error',
                str(pve)
            )
        
        # Connect signal that shows error messages
        self._pdf_proxy.error.connect(
            self.on_pdf_view_error
        )
    
    def on_pdf_view_error(self, error_info):
        # error_info is a tuple containing the document UUID (0) and error message (1).
        err_msg = err_info[1]
        QMessageBox.critical(
            self,
            self.tr('View PDF Error'),
            err_msg
        )

    def view_document(self):
        # Function/slot raised to view a document.
        try:
            self._pdf_proxy.view_document(
                doc_uuid,
                doc_name
            )
        except PDFViewerException as pve:
            QMessageBox.warning(
                self,
                'View PDF Error',
                str(pve)
            )
```
The _doc_uuid_ and _doc_name_ variables refer to _document_identifier_ and _name_ properties respectively in an entity's supporting document object.

TODO:
* Automatically set the installation path of Google Chrome so that the path does not have to be added to the search directories manually.
* Automatically close relevant Google Chrome windows when **PDFViewerProxy** object is deleted.
* Append document type to Google Chrome window title (dependent on whether capability is provided by Google Chrome Extensions API).

## 2. Highlighting Reference Plot during Certificate Generation
The snippet below illustrates how to enable the highlighting of the reference plot during the process of generating a certificate of land hold title. The code also enables labeling of features using values in the _plot_number_ field.

First ensure that the following classes have been imported:
```
from qgis.core import (
    QgsRuleBasedRendererV2,
    QgsSymbolV2
)
```
Then incorporate the snippet below:

```
# Style reference plot using its primary key
filter_exp = '"id" = ' + plot.id
scheme_symbol = QgsSymbolV2.defaultSymbol(
	layer.geometryType()
)
rule_renderer = QgsRuleBasedRendererV2(scheme_symbol)
root_rule = rule_renderer.rootRule()

# Rule for highlighting reference plot
scheme_rule = root_rule.children()[0].clone()
scheme_rule.setLabel('Reference Plot')
scheme_rule.setFilterExpression(filter_exp)
scheme_symbol_layer = scheme_rule.symbol().symbolLayer(0)
scheme_symbol_layer.setFillColor(Qt.yellow)
scheme_symbol_layer.setOutlineColor(Qt.black)
root_rule.appendChild(scheme_rule)

# Rule for all 'other' plots
def_rule = root_rule.children()[0].clone()
def_rule.setLabel('Plots')
def_rule.setIsElse(True)
def_symbol_layer = def_rule.symbol().symbolLayer(0)
def_symbol_layer.setFillColor(Qt.transparent)
def_symbol_layer.setOutlineColor(Qt.black)
root_rule.appendChild(def_rule)

# Remove default rule
root_rule.removeChildAt(0)

# Set renderer
layer.setRendererV2(rule_renderer)

# Enable labeling
layer.setCustomProperty("labeling", "pal")
layer.setCustomProperty("labeling/enabled", "true")
layer.setCustomProperty("labeling/fontFamily", "Arial")
layer.setCustomProperty("labeling/fontSize", "8")
layer.setCustomProperty("labeling/fieldName", "plot_number")
layer.setCustomProperty("labeling/placement", "0")

layer.triggerRepaint()
```

## 3. Using the CMIS Framework to Upload Supporting Documents
The `stdm.network.cmis_manager` module provides a flexible framework for uploading supporting documents to a [CMIS](http://docs.oasis-open.org/cmis/CMIS/v1.1/CMIS-v1.1.html) server. In the background, it uses the Apache Chemistry [cmislib](https://chemistry.apache.org/python/docs/) to connect to any CMIS-compatible content repository. 

The framework consists of three main classes:
* `CmisManager` - contains generic helper functions for connecting to a CMIS server and managing folders as well as documents therein;
* `CmisEntityDocumentMapper`- uses the `CmisManager` to handle the upload and removal of documents pertaining to an STDM Entity object. An entity's supporting document must be enabled in the configuration in order to use this class as will be shown in the subsequent section below;
* `CmisDocumentMapperException` - wraps errors that are thrown by the `CmisEntityDocumentMapper` class. These include, but not limited to, errors related to creation or deletion of an entity's document type folder(s), missing context folder, missing `CmisManager` attribute, missing document type mapping in the mapper class etc.

The framework produces a directory structure (in the CMIS server) as illustrated below:

[[images/file_hierarchy.png]]

where:
* _Context Folder_ corresponds to the root folder under which all the FLTS related folders and documents will be stored. This folder **MUST** be manually created once the CMIS server has been installed and configured;
* _Temp_ corresponds to a staging folder where files are temporarily uploaded and subsequently moved to the corresponding entity's folder when the entity data is saved in the database.

All folders, including _Temp_, and files under the context folder are automatically created based on the parameters specified in a `CmisEntityDocumentMapper` class.

Lets see how to use these framework using a (hypothetical) example where the requirement is to archive a signed and scanned certificate together with the current timestamp.

### Prerequisites
* An entity named _Certificate_ has been created in the current profile;
* A datetime field named _archive_date_ has been defined in the _Certificate_ entity;
* The _Certificate_ entity has a supporting document type named _Archive_ defined in its configuration.

```
from datetime import datetime

from stdm.settings import current_profile
from stdm.data.configuration import entity_model
from stdm.data.pg_utils import export_data
from stdm.network.cmis_manager import (
    CmisDocumentMapperException,
    CmisManager,
    CmisEntityDocumentMapper
)


CERT_PATH = 'C:/Documents/Scans/MLD.003A.pdf'
CERT_ENTITY_NAME = 'Certificate'
CERT_DOC_TYPE = 'Archive'
CERT_NUMBER = 'MLD.003A'

# Get current profile
curr_profile = current_profile()

# Exit if the current profile is not set
if not curr_profile:
    return

# Get the certificate entity in the configuration
cert_entity = curr_profile.entity(CERT_ENTITY_NAME)

# Similarly, if not defined then exit
if not cert_entity:
    return

# Then we need to get the entity's model class including the one for storing the
# metadata of the supporting documents. These are SQLAlchemy classes.
cert_cls, cert_doc_cls = entity_model(
            cert_entity,
            with_supporting_document=True
        )

# Create an instance of the CMIS manager
cmis_mgr = CmisManager()

# Test connection to the CMIS server using connection details 
# specified in the settings
conn_status = cmis_mgr.connect()

if not conn_status:
    print 'Connection to the CMIS server failed. Check URL and/or login credentials.'
    return

# Create doc mapper for managing the upload of the certificate
cert_doc_mapper = CmisEntityDocumentMapper(
                        cmis_mgr,
                        doc_model_cls=cert_doc_cls,
                        entity_name=CERT_ENTITY_NAME
                    )

# Get the name of the lookup table containing the document types associated with 
# the certificate entity
cert_doc_type_table = cert_entity.supporting_doc.document_type_entity.name

# Get the primary key, name and code of the certificate document type in the lookup
cert_doc_types = export_data(cert_doc_type_table)

# Map the required document types to the Cmis document mapper. In this case, we 
# only specified one document type for the certificate hence the code below will 
# only loop once
for doc in cert_doc_types:
    doc_type = doc.value
    code = doc.code
    doc_type_id = doc.id
    cert_doc_mapper.add_document_type(doc_type, code, doc_type_id)

# Once we have configured the document mapper, then we can go ahead and upload the document.
# The required arguments are the file path and the corresponding name of the document type.
cert_doc = cert_doc_mapper.upload_document(CERT_PATH, CERT_DOC_TYPE)

# The code above uploads the PDF file to the staging Temp folder. If the upload is successful,
# it returns a cmislib.domain.Document object.
# We can get the unique identifier of the document for subsequent optional operations such as 
# removing the document.
cmis_props = cert_doc.getProperties()
doc_uuid = cmis_props['cmis:versionSeriesId']
# To remove the document, use ‘cert_doc_mapper.remove_document(CERT_DOC_TYPE, doc_uuid)'

# Now lets create our SQLAlchemy object for saving textual data and document metadata to the DB.
cert_db = cert_cls()

# Set current date/time
cert_db.archive_date = datetime.now()

# Move the certificate from Temp to the entity's folder hierarchy and return the corresponding 
# SQAlchemy objects (as a list) containing the documents' metadata. When using the function 
# 'persist_documents' use a string value that uniquely identifies the document otherwise the 
# operation will fail since each file in a folder in the CMIS server needs to be unique, else if 
# not specified then the document mapper will assign a unique UUID for the file.
cert_db_docs = cert_doc_mapper.persist_documents(CERT_NUMBER)

# Set the 'documents' attribute of our certificate object for the metadata to be attached
cert_db.documents = cert_db_docs

# Finally save the object, it will also update the corresponding supporting documents tables
cert_db.save()

print 'Certificate successfully saved!'
```

Based on the example above, the resulting directory structure in the CMIS server will be as shown below:
[[images/certificate_archive.png]]