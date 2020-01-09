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
      "0.1.3": "consumePdfview"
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

### v0.1.3

#### PdfEvents
The entry point of the service; the function registered as the consumer is passed a [`PdfEvents`] object as the first argument. The returned [Disposable](https://flight-manual.atom.io/api/v1.42.0/Disposable/) can be used to unhook the subscription when finished (e.g., when consumer package is disabled). Providers should see the Atom [Emitter](https://flight-manual.atom.io/api/v1.42.0/Emitter/) utility class to easily create these disposables.

> NOTE: This, and all following objects, are only interfaces. They do not imply a particular result for `typeof`, `instanceof`, `constructor.name`, etc. The only guarantee of a package providing this service is that these properties exist and function as described.

- `observePdfViews(cb: (pdf: PdfView => void)): Disposable`
  - This method takes a callback and calls it once on every current PDF, and on every future PDF upon opening. The callback is passed a [`PdfView`] as the first argument, which represents the corresponding open PDF.
- `onDidOpenPdfView(cb: (pdf: PdfView => void)): Disposable`
  - Same as `PdfEvents#observePdfViews`, but is only called on PDFs opened after the consumer has registered.
- TODO: Offer way to directly open / retrieve specific PDF? And does opening with this method trigger the subscriptions, or is it only visible to the one that requested it be opened?


#### PdfView
An interface to a single open PDF, similar to an Atom TextEditor. The returned Disposables can be used to unsubscribe to the events.

- `getPath()`
  - Returns the absolute path of the PDF file, or `undefined` if it does not exist
- `getUrl()`
  - Returns a URL of the PDF file compatible with NodeJS `url` module (WHATWG).
- `onDidInteract(cb: (evt: PdfMouseEvent) => void): Disposable`
  - Subscribes to an event the viewer treats as mouse "interaction". Use this to leave interpretation of interaction up to viewer instead of consumer.
  - E.g., viewers might make it equivalent to `onDidClick`, or `onDidClick` with the <kbd>ctrl</kbd> key pressed.
  - This event should be fired in addition to the interactions regular event.
- `onDidClick(cb: (evt: PdfMouseEvent) => void): Disposable`
  - Subscribes a callback to click events on this editor. This is only guaranteed to fire when the click is on a PDF page. The callback is passed a [`PdfMouseEvent`] as the first argument, representing the location of the click and other contextual information.
  - This will fire twice before a double click. See the [dblclick](https://developer.mozilla.org/en-US/docs/Web/API/Element/dblclick_event) documentation for what is expected behaviour.
  - This need not fire when panning the display with the mouse. More precisely, if the mousedown and mouseup are in different locations during panning, it need not fire.
- `onDidDoubleClick(cb: (evt: PdfMouseEvent) => void): Disposable`
  - Same as `onDidClick`, but only triggers on a double click.
- `scrollToPosition(pos: PdfPosition)`
  - Focuses the PDF on the provided [`PdfPosition`]. The exact location of the focus (centred, top left, etc) is not specified.
  - TODO: Add optional param as second argument to configure focus location & specify default
- `setAutoReload(enabled: boolean)` (default: `true`)
  - Configures the reload behaviour of the PDF viewer for this PDF. Use `false` to prevent the viewer from automatically reloading the PDF when the file changes. To manually trigger a reload, see `PdfView#reload`. If `true` the viewer may reload the PDF contents automatically. It is possible the viewer may not do so even if enabled, in which case this method is a no-op.
- `reload(uri?: string)`
  - Call to trigger a reload of the PDF contents, sourced from the PDF of the provided URI. If the first argument is not provided, the existing URI is used.

#### PdfMouseEvent
An object representing a click on a PDF

- `position: PdfPositionWithDimen`
  - The location of the click
- `altKey`
- `button`
- `buttons`
- `ctrlKey`
- `metaKey`
- `shiftKey`
  - For the above, see the [MouseEvent](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent) documentation. No other properties documented there can be expected.

#### PdfPosition
A location on a PDF, specified by page number and PDF points from the top left

- `pageIndex`
  - The page of the PDF. Pages start at 0.
- `pointX`
  - The horizontal offset in PDF points from the top left corner. Increases to the right.
- `pointY`
  - The vertical offset in PDF points from the top left corner. Increases downwards.

#### PdfPositionWithDimen (extends [`PdfPosition`])
A location on a PDF that also includes the width and height of the page in PDF points. This, with the `pointX` and `pointY` values, can be used to derive the relative location on the page.

- `width`
  - The total width of the page
- `height`
  - The total height of the page


[`PdfEvents`]:#PdfEvents
[`PdfView`]:#PdfView
[`PdfMouseEvent`]:#PdfMouseEvent
[`PdfPosition`]:#PdfPosition
[`PdfPositionWithDimen`]:#PdfPositionWithDimen
