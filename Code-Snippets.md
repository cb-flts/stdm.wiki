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