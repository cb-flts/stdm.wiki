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
The `stdm.network.cmis_manager` module provides a flexible framework that can be used to upload supporting documents to a [CMIS](http://docs.oasis-open.org/cmis/CMIS/v1.1/CMIS-v1.1.html) server. In the background, it uses the Apache Chemistry [cmislib](https://chemistry.apache.org/python/docs/) to connect to any CMIS-compatible content repository. 

The framework consists of three main classes:
* `CmisManager` - contains generic helper functions for connecting to a CMIS server and managing folders as well as documents therein;
* `CmisEntityDocumentMapper`- uses the `CmisManager` to handle the upload and removal of documents pertaining to an STDM Entity object. An entity's supporting document must be enabled in the configuration in order to use this class as will be shown in the subsequent section below;
* `CmisDocumentMapperException` - wraps errors that are thrown by the `CmisEntityDocumentMapper` class. These include, but not limited to, errors related to creation or deletion of an entity's document type folder(s), missing context folder, missing `CmisManager` attribute, missing document type mapping in the mapper class etc.

The framework produces a directory structure (in the CMIS server) as illustrated below:

[[images/file_hierarchy.png]]

where:
* _Context Folder_ corresponds to the root folder under which all the FLTS related folders and documents will be stored. This folder **MUST** be manually created once the CMIS server has been installed and configured;
* _Temp_ corresponds to a staging folder where files are temporarily uploaded and subsequently moved to the corresponding entity's folder when the entity data is saved in the database.

All folders and files under the context folder are automatically created based on the parameters specified in a `CmisEntityDocumentMapper` class.
