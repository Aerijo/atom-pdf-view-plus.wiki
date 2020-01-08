> :warning: **The service is currently open to large breaking changes, and should only be considered stable once version 1.0.0 is reached.**

The following describes the public interface provided by the `pdfview` [service](https://flight-manual.atom.io/behind-atom/sections/interacting-with-other-packages-via-services/). This service allows packages to subscribe to events on PDFs open in Atom, such as clicks, and to trigger actions such as scrolling to a position.

Other PDF providing / using packages are encouraged to contribute to this service API (please raise an issue with the suggestion first). The goal is to define something that is useful for PDF requiring packages (e.g., `atom-latex`), but also reasonable for PDF providing packages (e.g., this one) to implement.


## Setup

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
    console.log(pdfview);
    pdfview.onDidOpenPdf(pdf => {
      pdf.onDidClick(event => {
        console.log(event);
      });
    });
  }
}
```

Opening a PDF and the dev console, every time you click the page you should see the position appear in the dev console.

## Versions

### v0.0.0

Foo