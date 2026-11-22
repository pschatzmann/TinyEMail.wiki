The GUI is an optional e-mail client for a 240 x 320 screen. It runs on the desktop (an SDL2 window) and on the Hosyond ESP32-S3 2.8" board. It needs [TinyMaterialDesign](https://github.com/pschatzmann/TinyMaterialDesign), [TinyFonts](https://github.com/pschatzmann/TinyFonts), [TinyFATFS](https://github.com/pschatzmann/TinyFATFS) and [TinyJPEG](https://github.com/pschatzmann/TinyJPEG); see [Dependencies](Dependencies).

Include it in a sketch:

```cpp
#include <TinyEMailGUI.h>

App<RGB565> app(board);
TinyEMailGUI gui(app, TinyEMailGUI::Config{"me@gmail.com", "app-password", 10, "mails.img"});

void setup() { app.begin(); gui.begin(); }
void loop()  { gui.tick(); app.update(); }
```

The `Config` holds the mail account (address and app password), the chip select of the SD card (ESP32) and the disk image file that holds the mails (desktop). The IMAP and SMTP servers are set on the setup screen; the defaults are the Gmail servers.

Every mail is stored in a folder of the storage; each attachment is a file in that folder (see [Storage](#storage)).

## List of mails

![The list of mails](https://raw.githubusercontent.com/wiki/pschatzmann/TinyEMail/images/gui/list.png)

The title shows the selected folder: `Mails (Inbox)` or `Mails (Sent)`. Each mail is a card with the icon, the subject and the sender:

- an envelope for a received mail,
- an envelope with a paperclip for a received mail with attachments,
- a paper plane for a sent mail.

Tap a card to open the mail.

## Menu

![The menu](https://raw.githubusercontent.com/wiki/pschatzmann/TinyEMail/images/gui/menu.png)

The menu is opened with the icon at the top right. Its entries:

- **Fetch**: downloads the unread mails of the account into the Inbox.
- **New mail**: opens the compose screen.
- **Inbox** / **Sent**: selects the folder shown in the list. The selected entry is marked with `>`.
- **Setup**: opens the setup dialog.
- **Exit**: leaves the program (on the board: restarts).

## Mail

![A mail with a rendered HTML body](https://raw.githubusercontent.com/wiki/pschatzmann/TinyEMail/images/gui/mail.png)

The header shows the sender and the date; the labels are small. The body is rendered from the stored file while it is read: HTML (headings, paragraphs, lists, entities) or plain text. The back arrow in the title bar returns to the list.

## Mail with attachments

![A mail with its attachments](https://raw.githubusercontent.com/wiki/pschatzmann/TinyEMail/images/gui/mail-attachments.png)

The attachments are shown as badges below the body. Tap a badge to open the attachment. The back arrow returns to the mail.

## Attachment: text

![A text attachment](https://raw.githubusercontent.com/wiki/pschatzmann/TinyEMail/images/gui/attachment-text.png)

Text files (`.txt`, `.csv`, `.log`, `.md`, `.json`, `.xml`, `.html`) are shown as text. HTML files are rendered.

## Attachment: picture

![A picture attachment](https://raw.githubusercontent.com/wiki/pschatzmann/TinyEMail/images/gui/attachment-image.png)

Pictures are shown at their size: JPEG (decoded with TinyJPEG while the file is read), PNG, GIF and BMP. PNG, GIF and BMP are decoded from memory and are limited to 32 KB. Other files show their name and size.

## Sent

![The Sent folder](https://raw.githubusercontent.com/wiki/pschatzmann/TinyEMail/images/gui/sent.png)

Mails that were sent from the GUI are kept in the Sent folder.

## New mail

![The compose screen](https://raw.githubusercontent.com/wiki/pschatzmann/TinyEMail/images/gui/compose.png)

- **To**: one or more addresses, separated by `,` or `;`.
- **Subject** and **Message** (the message scrolls when it is longer than the box).
- **Send** logs in to the SMTP server, sends the mail and keeps a copy in the Sent folder. A failure is shown in the title (for example `Login failed: not sent`).
- **Cancel** returns to the list.

## Setup

![The setup dialog](https://raw.githubusercontent.com/wiki/pschatzmann/TinyEMail/images/gui/setup.png)

- **Dark mode**: switches the theme (the title bar becomes black). The setting is saved at once.
- **IMAP server** and **Port**, **SMTP server** and **Port**: the servers used for fetching and sending. **Save** stores them, **Cancel** closes the dialog without storing them.

## Login

When Fetch or Sign in fails, the login screen opens with the reason in its message. It has the address and the app password of the account; **Sign in** tries them and, when the fetch works, stores them in the setup file. **Cancel** returns to the list.

## WiFi

On the board the GUI connects with the WiFi of TinyMaterialDesign (`Esp32Wifi`). The WiFi page opens at start when there is no connection, when a connection is lost, and when Fetch or Send needs one. It lists the networks of a scan; the password and the connection are set there. On the desktop, the GUI starts connected to a simulated network.

## Storage

The mails are stored with [TinyFATFS](https://github.com/pschatzmann/TinyFATFS):

- on the board, on an SD card (`fatfs::ArduinoSpiIO`),
- on the desktop, in a disk image file (`fatfs::FileIO`, 32 MB, created on first use).

Layout of the storage:

```
mails/setup.txt          dark=, address=, password=, imap=, port=, smtp=, smtpport=
mails/m<uid>/mail.txt    From, Subject, Date, Box (inbox or sent) and one Attachment line per file
mails/m<uid>/body.html   the HTML body (if there is one)
mails/m<uid>/body.txt    the text body (if there is one)
mails/m<uid>/<name>      each attachment as a file
```

The password is stored as plain text in `setup.txt`.

## Desktop

Build and start the GUI on the desktop with CMake (see [Desktop build](Desktop-build)):

```sh
cmake -S . -B build -DTINYEMAIL_BUILD_TESTS=OFF -DTINYEMAIL_BUILD_EXAMPLES=ON -DTINYEMAIL_BUILD_GUI=ON
cmake --build build --target tinyemail_gui
./build/examples/tinyemail_gui
```

On the first start the desktop GUI creates the disk image `mails.img` in the working directory and fills it with test mails from `examples/MailGUI/TestData.h`.
