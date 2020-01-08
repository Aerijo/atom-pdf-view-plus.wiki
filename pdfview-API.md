> :warning: **The service is currently open to large breaking changes, and should only be considered stable once version 1.0.0 is reached.**

The following describes the public interface provided by the `pdfview` [service](https://flight-manual.atom.io/behind-atom/sections/interacting-with-other-packages-via-services/). This service allows packages to subscribe to events on PDFs open in Atom, such as clicks, and to trigger actions such as scrolling to a position.

Other PDF providing / using packages are encouraged to contribute to this service API (please raise an issue with the suggestion first). The goal is to define something that is useful for PDF requiring packages (e.g., `atom-latex`), but also reasonable for PDF providing packages (e.g., this one) to implement.


## Registration

An example of how to interact with it via a package is as follows.
- In your `package.json` file, consume the `pdfview` service. E.g.,
```json
"consumedServices": {
  "pdfview": {
    "versions": {
      "0.0.0": "consumePdfview"
    }
  }
}
```

- In your package entry point, have the corresponding method `consumePdfview` (or whatever you chose to call it, so long as it matches what you declared in the `package.json`)
```js
module.exports = {
  activate() {
    // ...
  }

  consumePdfview(pdfview) {
    // example usage
    console.log(pdfview);
    pdfview.onDidOpenPdf(pdf => { // do something for every opened PDF
      pdf.onDidClick(event => { // subscribe to click events on that opened PDF
        console.log(event); // print the location of the click
      });
    });
  }
}
```

Opening a PDF and the dev console, every time you click the page you should see the position appear in the dev console.

## Versions

### v0.0.0

#### PdfEvents

The entry point of the service; the function registered as the consumer is passed a [`PdfEvents`] object as the first argument

- `onDidOpenPdf(cb: (pdf: PdfEditor => void))`
  - This method takes a callback and calls it once on every current PDF, and on every future PDF upon opening. The callback is passed a [`PdfEditor`] as the first argument, which represents the corresponding open PDF.


#### PdfEditor
An interface to a single open PDF, similar to an Atom TextEditor. 

- `onDidClick(cb: (pos: PdfClick) => void)`
  - Subscribes a callback to click events on this editor. This is only guaranteed to fire when the click is on a PDF page. The callback is passed a [`PdfClick`] as the first argument, representing the location of the click and potentially some other contextual information. 
  - This should not fire on a double click (see `onDidDoubleClick` for this).
- `onDidDoubleClick(cb: (pos: PdfClick) => void)`
  - Same as `onDidClick`, but only triggers on a double click.
- `scrollToPosition(pos: PdfPosition)`
  - Focuses the PDF on the provided [`PdfPosition`]. The exact location of the focus (centred, top left, etc) is not specified.
  - TODO: Add optional param as second argument to configure focus location & specify default
  
#### PdfClick
An object representing a click on a PDF

- `position: PdfPositionWithDimen`
  - The location of the click

#### PdfPosition
A location on a PDF, specified by page number and PDF points from the bottom left

- `pageIndex`
  - The page of the PDF. Pages start at 0.
- `x`
  - The horizontal offset in PDF points from the bottom left corner. Increases to the right.
- `y`
  - The vertical offset in PDF points from the bottom left corner. Increases upwards.

#### PdfPositionWithDimen (extends [`PdfPosition`])
A location on a PDF that also includes the width and height of the page in PDF points. This, with the `x` and `y` values, can be used to derive the relative location on the page.

- `width`
  - The total width of the page
- `height`
  - The total height of the page


[`PdfEvents`]:#PdfEvents
[`PdfEditor`]:#PdfEditor
[`PdfClick`]:#PdfClick
[`PdfPosition`]:#PdfPosition
[`PdfPositionWithDimen`]:#PdfPositionWithDimen