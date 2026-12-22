# Multi Messenger CRM

[Русский](README.md) · Windows x64 · English and Russian interface

Manage WhatsApp, Telegram and MAX conversations, contacts and reply templates in one inbox. The director runs CRM on a Windows PC. Staff can use a separate website.

**[Download the Windows installer](https://github.com/AlexRoss75/MultiMessengerCRM/releases/latest/download/MultiMessengerCRM-Setup.exe)** · [Release notes](https://github.com/AlexRoss75/MultiMessengerCRM/releases/latest)

**Already using CRM?** [Update CRM](#update-crm) and keep your data.

## Verify the installer

Starting with version 0.1.22, the installer is digitally signed. Download **MultiMessengerCRM-Setup.exe**, right-click the file and open **Properties → Digital Signatures**. Select **ИП Вододохов Николай Сергеевич** and click **Details**. Check that Windows reports a valid signature. If the signature is missing, invalid or belongs to a different publisher, do not run the file.

To check the SHA-256 hash, open PowerShell in the download folder and run `Get-FileHash .\MultiMessengerCRM-Setup.exe -Algorithm SHA256`. Compare the result with the hash on the [release page](https://github.com/AlexRoss75/MultiMessengerCRM/releases/latest).

## Install it yourself

1. Run **MultiMessengerCRM-Setup.exe**. The installer includes PHP, MySQL and Node.js.
2. Keep `C:\MMCRM` or select another empty folder.
3. Wait for **System is running** in the Windows app, then click **Open chats**. Your inbox opens in the browser.
4. To use a web account, install **Google Chrome**, open **Accounts**, click **+**, choose the messenger, enter the number with the country code and sign in. To connect an Android phone, enable USB debugging, attach the phone by USB and approve the connection on the phone.

Use the **Multi Messenger CRM** desktop shortcut to start the app next time. You can delete the downloaded installer.

~~~text
C:\MMCRM\
├── app\             Program files and dependencies
├── data\            Settings, conversations and attachments
├── backups\         Program and data backups created before updates
├── logs\            Diagnostic logs
├── .mmcrm-install   Installation marker
└── .mmcrm-lock      Lock for maintenance operations
~~~

## Install with an AI agent

Give the agent access to your PC and send this request.

> Install Multi Messenger CRM from https://github.com/AlexRoss75/MultiMessengerCRM using https://github.com/AlexRoss75/MultiMessengerCRM/blob/main/GUIDE.md#agent. If already installed, check its health and report the version. Otherwise download the latest official EXE, verify its SHA-256, install it and check the inbox. Report the version, location and results in English. Do not connect accounts, send messages or import data without my permission.

## Update CRM

Open **Menu → Updates**, select **Install … and restart CRM**, and wait for CRM to restart.

The installer backs up your program and data in `backups`. If validation fails, it restores the previous version. If CRM reports disabled templates, review them in the editor before enabling them again.

## Delete an account from CRM

Open **Accounts** and find the right number and messenger. Click **Settings** at the right end of the row or double-click a blank part of the row. Under **Connection**, select **Disconnect web version** and **Disconnect phone** for any active links. Disconnecting keeps your chats.

The red **Delete account from CRM** button appears there once both links are gone. Check the number, messenger and chat count before confirming. Deletion permanently removes the chats and attachments from CRM and the connected staff site. The account and messages remain in the messenger. [Step-by-step guide in Russian](GUIDE.md#как-удалить-аккаунт-из-crm)

## Phone commands and system controls

Open **Menu → Commands**. The system status and either **Stop system** or **Start system** appear at the top. The window stays open when the system stops. You can start or stop CRM without selecting any phones.

To control individual phones, select them in the table, open **Menu → Commands** and choose an action under **Phone commands**. Restarting the ADB server affects all phones. Select **Back to phones** or press **Esc** to return to the table.

## Staff site and data transfer

- To set up a staff site, open **Menu → Staff site**. Enter the HTTPS site URL and FTP details. Select **Test FTP** to verify sign-in and read access to the directory. Enter the MySQL settings, select **Install staff site** and wait for confirmation. The counter shows how many files CRM has uploaded and verified. Use an empty database and a hosting account with PHP and FTPS. After updating CRM, select **Update staff site**.
- To move to another PC, open **Menu → Transfer data**. Select the sections, export to an empty folder and take `MMCRM.transfer` to the new PC. The file can contain sign-in details and messages. Keep it private. Import conversations into an empty CRM before connecting a staff site.
- **Menu → Diagnostics** checks the local site and chat list as soon as the page opens. Select **Open logs** for details.
