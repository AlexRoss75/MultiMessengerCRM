# Multi Messenger CRM

[Русский](README.md) · **Windows x64** · English and Russian interface

Manage WhatsApp, Telegram and MAX conversations in one inbox. Connect Android phones, keep track of contacts, use reply templates and review the message queue. The director can also set up a separate website for staff.

**[Download the Windows installer](https://github.com/AlexRoss75/MultiMessengerCRM/releases/latest/download/MultiMessengerCRM-Setup.exe)** · [Release notes](https://github.com/AlexRoss75/MultiMessengerCRM/releases/latest)

## Install it yourself

1. Save **MultiMessengerCRM-Setup.exe** to Downloads and run it. You can download the installer without a GitHub account or Git.
2. Keep `C:\MMCRM` or choose an empty folder. If Windows asks to install Microsoft runtime components, approve the prompt.
3. Open **Multi Messenger CRM** from the desktop. Wait for MySQL and PHP to start and choose **Open chats**. A fresh installation has an empty inbox.
4. To connect an Android phone, enable USB debugging and connect the phone by cable. Confirm the prompt on the phone and check the number under **Accounts**.

The installer is currently unsigned. To check the download, open PowerShell in the download folder, run `Get-FileHash .\MultiMessengerCRM-Setup.exe` and compare the result with SHA256 on the [release page](https://github.com/AlexRoss75/MultiMessengerCRM/releases/latest).

You can remove the downloaded installer after setup. Keep the installation folder. The `app` folder holds the program, `data` holds your settings and conversations, and `logs` contains diagnostic information.

## Install with an AI agent

Give the agent permission to run programs on this PC, then copy this request.

> Install Multi Messenger CRM from https://github.com/AlexRoss75/MultiMessengerCRM using https://github.com/AlexRoss75/MultiMessengerCRM/blob/main/GUIDE.md#agent. Check for an existing installation first. If found, report its health and version without reinstalling it. Otherwise download the official EXE from the latest release, verify its SHA256, install it, start it and verify the inbox. Report the version, location and results in English. Do not connect accounts, send messages or import data without my permission.

## Updates and data

- Use **Maintenance → Check for updates**, then **Update program**. You can also run the new installer in the existing folder. Updates preserve your settings and data.
- If setup reports incompatible data, keep the existing installation. Use **Maintenance → Transfer data** with a separate clean installation. Save your transfer password separately. A browser profile may require signing in again on a different PC.
- For the optional staff website you need HTTPS hosting, PHP, MySQL and FTPS. In **Maintenance**, choose **Configure site connection**, then **Install staff site**. For an existing site choose **Update staff site**.
- For troubleshooting use **Diagnostics** and **Open logs**. Keep credentials, phone numbers, chat content and full logs private.

[Detailed guide for the director and AI agent (Russian)](GUIDE.md)
