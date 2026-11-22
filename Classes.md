The classes of the library.

| Class | What it is |
|-------|------------|
| [`TinyEMail`](https://pschatzmann.github.io/TinyEMail/classTinyEMail.html) | The main class: `login()`, `send()`, `receive()`. It is not a `Stream`. |
| [`TinySMTP`](https://pschatzmann.github.io/TinyEMail/classTinySMTP.html) | SMTP connection: a `Stream` and `Print` with the SMTP commands. |
| [`TinyIMAP`](https://pschatzmann.github.io/TinyEMail/classTinyIMAP.html) | IMAP connection: a `Stream` and `Print` with `LOGIN`, `SELECT`, `UID SEARCH`, `UID FETCH`, `UID STORE` (`setFlag()`), `LOGOUT`. |
| [`TinyMIME`](https://pschatzmann.github.io/TinyEMail/classTinyMIME.html) | Splits a received message into its parts, for a stream or a string. |
| [`TinyMIMEReader`](https://pschatzmann.github.io/TinyEMail/classTinyMIMEReader.html), [`TinyLineSource`](https://pschatzmann.github.io/TinyEMail/classTinyLineSource.html) | Reads the parts of a message as a stream, line by line (used by `receive()`). |
| [`TinyHtml`](https://pschatzmann.github.io/TinyEMail/classTinyHtml.html) | Writes escaped HTML to a `Print`, e.g. the body of a mail. |
| [`TinyMail`](https://pschatzmann.github.io/TinyEMail/structTinyMail.html), [`TinyMailAttachment`](https://pschatzmann.github.io/TinyEMail/structTinyMailAttachment.html) | The mail and the attachment (`TinyEMail::Mail` and `TinyEMail::Attachment` are aliases). |
| [`TinyPart`](https://pschatzmann.github.io/TinyEMail/structTinyPart.html), [`TinyMailParts`](https://pschatzmann.github.io/TinyEMail/classTinyMailParts.html) | A part of a received mail, and the parts of a mail for the `for` loop (forward only). |
| [`TinyMailPart`](https://pschatzmann.github.io/TinyEMail/structTinyMailPart.html), [`TinyMailData`](https://pschatzmann.github.io/TinyEMail/classTinyMailData.html) | The metadata of a part, and its decoded data (a `Stream`). |
| [`TinyTextStream`](https://pschatzmann.github.io/TinyEMail/classTinyTextStream.html), [`TinyBufferStream`](https://pschatzmann.github.io/TinyEMail/classTinyBufferStream.html) | Read only streams over a text and over bytes in memory. |
| [`TinyVector`](https://pschatzmann.github.io/TinyEMail/classTinyVector.html) | A small vector; its memory is taken from PSRAM when the board has it. |
| [`TinyLogger`](https://pschatzmann.github.io/TinyEMail/classTinyLogger.html) | The logger, with `Logger` as the static object. |

`TinyEMail.h` includes everything. The classes are in `src/TinyEMail/`, so
`TinySMTP` is `#include <TinyEMail/TinySMTP.h>` when used alone.

`TinySMTP` and `TinyIMAP` are `Stream`s and `Print`s, so they can also be used
for other commands. For example, with `TinySMTP`:

```cpp
TinySMTP smtp(secure);
if (smtp.begin() && smtp.readReply() == 220 && smtp.ehlo("esp32")) {
  smtp.quit();
}
smtp.end();
```

`TinyVector` takes its memory from PSRAM when the board has it (ESP32 boards
with PSRAM enabled), and from the normal heap otherwise. Define
`TINY_EMAIL_USE_PSRAM` to use PSRAM in any case.
