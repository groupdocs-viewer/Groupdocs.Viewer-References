---
title: WebDocumentOptions
second_title: GroupDocs.Viewer for Java API Reference
description: Contains options for rendering web documents.
type: docs
weight: 38
url: /java/com.groupdocs.viewer.options/webdocumentoptions/
---

**Inheritance:**
java.lang.Object
```
public class WebDocumentOptions
```

Contains options for rendering web documents. For details, see the [documentation](../https://docs.groupdocs.com/viewer/java/render-web-documents/).


The WebDocumentOptions class provides functionality to customize the appearance
of HTML, PDF, PNG, or JPEG outputs when rendering Web documents in the GroupDocs.Viewer component.


Example usage:

````

 try (Viewer viewer = new Viewer("Invoice.htm")) {
     // Create a PDF file for with page size set to A3 1190 x 842 points.
     PdfViewOptions viewOptions = new PdfViewOptions("output.pdf");
     viewOptions.getWebDocumentOptions().setPageSize(PageSize.A3);
     viewer.view(viewOptions);
 }
 
````


## Constructors

| Constructor | Description |
| --- | --- |
| [WebDocumentOptions()](#WebDocumentOptions--) | Creates WebDocumentOptions that provide options for rendering word processing documents.
 |
| [WebDocumentOptions(WebDocumentOptions other)](#WebDocumentOptions-com.groupdocs.viewer.options.WebDocumentOptions-) | Creates a new instance of WebDocumentOptions by cloning the provided WebDocumentOptions object.
 |
## Methods

| Method | Description |
| --- | --- |
| [getPageSize()](#getPageSize--) | Gets the size of the output page.
 |
| [setPageSize(PageSize pageSize)](#setPageSize-com.groupdocs.viewer.options.PageSize-) | Sets the size of the output page.
 |
| [getLeftMargin()](#getLeftMargin--) | Gets the distance (in points) between the left edge of the page and the left boundary of the body text.
 |
| [setLeftMargin(double leftMargin)](#setLeftMargin-double-) | Sets the distance (in points) between the left edge of the page and the left boundary of the body text.
 |
| [getRightMargin()](#getRightMargin--) | Gets the distance (in points) between the right edge of the page and the right boundary of the body text.
 |
| [setRightMargin(double rightMargin)](#setRightMargin-double-) | Sets the distance (in points) between the right edge of the page and the right boundary of the body text.
 |
| [getTopMargin()](#getTopMargin--) | Gets the distance (in points) between the top edge of the page and the top boundary of the body text.
 |
| [setTopMargin(double topMargin)](#setTopMargin-double-) | Sets the distance (in points) between the top edge of the page and the top boundary of the body text.
 |
| [getBottomMargin()](#getBottomMargin--) | Gets the distance (in points) between the bottom edge of the page and the bottom boundary of the body text.
 |
| [setBottomMargin(double bottomMargin)](#setBottomMargin-double-) | Gets the distance (in points) between the bottom edge of the page and the bottom boundary of the body text.
 |
### WebDocumentOptions() {#WebDocumentOptions--}
```
public WebDocumentOptions()
```


Creates WebDocumentOptions that provide options for rendering word processing documents.
For details, see the [documentation](../https://docs.groupdocs.com/viewer/java/render-web-documents/).


### WebDocumentOptions(WebDocumentOptions other) {#WebDocumentOptions-com.groupdocs.viewer.options.WebDocumentOptions-}
```
public WebDocumentOptions(WebDocumentOptions other)
```


Creates a new instance of WebDocumentOptions by cloning the provided WebDocumentOptions object.
For details, see the [documentation](../https://docs.groupdocs.com/viewer/java/render-web-documents/).


**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| other | com.groupdocs.viewer.options.WebDocumentOptions | The WebDocumentOptions object to clone.
 |

### getPageSize() {#getPageSize--}
```
public PageSize getPageSize()
```


Gets the size of the output page.
If the contents do not fit within the default page size, you can set a larger page size, such as [PageSize.A3](../../com.groupdocs.viewer.options/pagesize#A3).


***Note:** The default page size is [PageSize.LETTER](../../com.groupdocs.viewer.options/pagesize#LETTER) (792 x 612 points).*
For details, see the [documentation](../https://docs.groupdocs.com/viewer/java/render-web-documents/#set-the-output-page-size).


**Returns:**
[PageSize](../../com.groupdocs.viewer.options/pagesize) - The size of the output page.

### setPageSize(PageSize pageSize) {#setPageSize-com.groupdocs.viewer.options.PageSize-}
```
public void setPageSize(PageSize pageSize)
```


Sets the size of the output page.
If the contents do not fit within the default page size, you can set a larger page size, such as [PageSize.A3](../../com.groupdocs.viewer.options/pagesize#A3).


***Note:** The default page size is [PageSize.LETTER](../../com.groupdocs.viewer.options/pagesize#LETTER) (792 x 612 points).*
For details, see the [documentation](../https://docs.groupdocs.com/viewer/java/render-web-documents/#set-the-output-page-size).


**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| pageSize | [PageSize](../../com.groupdocs.viewer.options/pagesize) | The size of the output page.
 |

### getLeftMargin() {#getLeftMargin--}
```
public double getLeftMargin()
```


Gets the distance (in points) between the left edge of the page and the left boundary of the body text.


***Note:** The default value is 5 points.*
For details, see the [documentation](../https://docs.groupdocs.com/viewer/java/render-web-documents/#adjust-page-margins).


**Returns:**
double - The left margin distance in points.

### setLeftMargin(double leftMargin) {#setLeftMargin-double-}
```
public void setLeftMargin(double leftMargin)
```


Sets the distance (in points) between the left edge of the page and the left boundary of the body text.


***Note:** The default value is 5 points.*
For details, see the [documentation](../https://docs.groupdocs.com/viewer/java/render-web-documents/#adjust-page-margins).


**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| leftMargin | double | The left margin distance in points.
 |

### getRightMargin() {#getRightMargin--}
```
public double getRightMargin()
```


Gets the distance (in points) between the right edge of the page and the right boundary of the body text.


***Note:** The default value is 5 points.*
For details, see the [documentation](../https://docs.groupdocs.com/viewer/java/render-web-documents/#adjust-page-margins).


**Returns:**
double - The left margin distance in points.

### setRightMargin(double rightMargin) {#setRightMargin-double-}
```
public void setRightMargin(double rightMargin)
```


Sets the distance (in points) between the right edge of the page and the right boundary of the body text.


***Note:** The default value is 5 points.*
For details, see the [documentation](../https://docs.groupdocs.com/viewer/java/render-web-documents/#adjust-page-margins).


**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| rightMargin | double | The left margin distance in points.
 |

### getTopMargin() {#getTopMargin--}
```
public double getTopMargin()
```


Gets the distance (in points) between the top edge of the page and the top boundary of the body text.


***Note:** The default value is 72 points.*
For details, see the [documentation](../https://docs.groupdocs.com/viewer/java/render-web-documents/#adjust-page-margins).


**Returns:**
double - The left margin distance in points.

### setTopMargin(double topMargin) {#setTopMargin-double-}
```
public void setTopMargin(double topMargin)
```


Sets the distance (in points) between the top edge of the page and the top boundary of the body text.


***Note:** The default value is 72 points.*
For details, see the [documentation](../https://docs.groupdocs.com/viewer/java/render-web-documents/#adjust-page-margins).


**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| topMargin | double | The left margin distance in points.
 |

### getBottomMargin() {#getBottomMargin--}
```
public double getBottomMargin()
```


Gets the distance (in points) between the bottom edge of the page and the bottom boundary of the body text.


***Note:** The default value is 72 points.*
For details, see the [documentation](../https://docs.groupdocs.com/viewer/java/render-web-documents/#adjust-page-margins).


**Returns:**
double - The left margin distance in points.

### setBottomMargin(double bottomMargin) {#setBottomMargin-double-}
```
public void setBottomMargin(double bottomMargin)
```


Gets the distance (in points) between the bottom edge of the page and the bottom boundary of the body text.


***Note:** The default value is 72 points.*
For details, see the [documentation](../https://docs.groupdocs.com/viewer/java/render-web-documents/#adjust-page-margins).


**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| bottomMargin | double | The left margin distance in points.
 |

