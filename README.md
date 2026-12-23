# Automated Email Sender (AES) - Desktop Releases

Official Windows desktop executable releases for AES by RaffWorks.

- [Latest release](https://github.com/raffworks/aes-releases/releases/latest)
- [Download latest AutomatedEmailSender.exe](https://github.com/raffworks/aes-releases/releases/latest/download/AutomatedEmailSender.exe)
- [Changelog](CHANGELOG.md)

## Update on Windows

AES 15.0.3 Aero requires Microsoft Edge WebView2. Complete any v14 jobs and close Aero beta before upgrading. Pending v14 jobs do not transfer. AES 15.0.0 and 15.0.1 use About → Check for updates → Download and verify. Close AES and open the verified file. From 15.0.2, Update Now restarts AES in place. If the banner is missing, open About → Check for updates with a valid license and an internet connection. Keep the EXE in a writable folder. When AES 14 offers **Update Now**, finish any active batch first, then select the button. For a manual update, download the latest executable above. The Windows x64 executable is unsigned. Compare its SHA-256 hash with the SHA256SUMS.txt file from the same release.

## Connect an account

1. In **Settings**, choose **Connect Google** and approve sending through Gmail in your browser. AES 15.0.3 includes the desktop configuration. You can also use an App Password with a supported provider.
2. In **Diagnostics**, choose the saved address and check the connection without sending a message. If gmail.send is missing, reconnect in Settings and grant send permission.
3. To read Gmail or Yahoo messages, open **Mailbox**. AES reuses a saved App Password. With Google Connect, select **Open Gmail** to read mail in your browser.

[English guide](https://aes.raffworks.com.my/user-guide.html#s3) · [Panduan Bahasa Melayu](https://aes.raffworks.com.my/user-guide-ms.html#s3)

The executable is distributed through GitHub Releases. Keep your existing AES license and settings; AES stores its local configuration under `%APPDATA%\AES`.

For assistance, email support@raffworks.com.my.
