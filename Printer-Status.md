### Compatibility

* :white_check_mark: 2.1 | :no_entry: 2.0 | :no_entry: 1.9 | [...](Roadmap)

### Objective

* Retrieve status information from printers (.e.g. out of paper, offline, etc.).

### Outline

* [Listen for printer status](#listen-for-printers)
* [Setup Callback](#setup-callback)
* [Sample Event](#sample-event)
* [Get Status](#get-status)
* [Full Example](#full-example)

### Listen for Printer Status
Select the printers to get statuses on using [`qz.printers.startListening(...)`](https://qz.io/api/qz.printers#.startListening)

```js
// Specific printer
qz.printers.startListening("ZDesigner LP2844")
   .catch(err => console.error(err);

// All printers
qz.printers.startListening()
   .catch(err => console.error(err)

// Based on best-match
qz.printers.find("ZDesigner").then(printer => {
   console.log("Listening for printer events", printer));
   return qz.printers.startListening(printerName);
}).catch(err => console.error(err));
```

### Setup Callback

Setup a callback to fire when status changes and request status using [`qz.printers.setPrinterCallbacks(...)`](https://qz.io/api/qz.printers#.setPrinterCallbacks) and request immediate status using [`qz.printers.getStatus()`](https://qz.io/api/qz.printers#.getStatus).

```js
qz.printers.setPrinterCallbacks(evt => console.log(evt.severity, evt.eventType, evt.message));

qz.printers.getStatus().then(() => console.log("Listening on printer status"));
   .catch(err => console.error(err));
```

### Sample Event
```js
{
   printerName: "PDFwriter",
   jobName: "My Sample PDF",                                  /* since 2.1.3 */
   eventType: "JOB",                                          /* since 2.1.3 */
   statusText: "PAUSED",                                      /* since 2.1.3 */
   severity: "WARN",
   statusCode: "media-empty", // (or for Windows, 0x00000040) /* since 2.1.3 */
   message: ...
}
```

### Stop listening

Stop listening to all printers

```js
qz.printers.stopListening().then(() => console.log("Stopped listening"))
   .catch(err => console.error(err));
```

### Full example

```js
//setup a callback
qz.printers.setPrinterCallbacks((evt) => { console.log(evt.severity, evt.eventType, evt.message); });

function getPrintersStatus () {
    // get the status of a specific printer
    qz.printers.find("Printer Name").then(printer => {
        // listen to the printer
        qz.printers.startListening(printer).then(() => {
            return qz.printers.getStatus();
        });
    }).catch(function(e) { console.error(e); });
};
```

![image](https://user-images.githubusercontent.com/12505463/54481694-5f78b900-480e-11e9-8b1f-400b2601aba0.png)