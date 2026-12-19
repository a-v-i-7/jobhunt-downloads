# JobHunt downloads

JobHunt is a desktop app that keeps track of your job search: it reads your
job mail, keeps every application in one place, and helps you prepare.
Your jobs, mail and resume are stored on your own PC.

This is an early test version for Windows 10 and 11.

**[Download JobHunt for Windows](https://github.com/a-v-i-7/jobhunt-downloads/releases/latest/download/JobHunt-0.1.0-windows.zip)** (63 MB)

## Start

1. Unzip the whole folder first (right-click the zip, "Extract All").
   JobHunt doesn't start from inside the zip.
2. Open `JobHunt.exe`. Windows may say "Windows protected your PC", because
   this test version isn't signed yet. If you trust where you got this link,
   click "More info", then "Run anyway".
3. Log in with your Outlook, Hotmail or Live mailbox. Gmail comes later.
   Work or school accounts may be refused by the company.
4. Connect Claude on the Settings page. It needs an API key or a Console
   account from Anthropic, and Anthropic bills you for what you use. A Claude
   Pro or Max plan can't be used here. Without Claude you can still add and
   track jobs yourself.

## Your data

- Jobs, mail and resume are stored on your PC, in `%LOCALAPPDATA%\JobHunt`.
- The mail and resume text Claude works on is sent to Anthropic, under your
  own account.
- JobHunt never sends mail.

## Remove it

Delete the JobHunt folder. To delete your data too, delete
`%LOCALAPPDATA%\JobHunt`.
