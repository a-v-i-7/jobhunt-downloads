# JobHunt downloads

JobHunt is a desktop app that keeps track of your job search: it reads your
job mail, keeps every application in one place, and helps you prepare.
Your jobs, mail and resume are stored on your own computer.

These are early test versions.

| Your computer | Download |
|---|---|
| Windows 10 or 11 | **[JobHunt for Windows](https://github.com/a-v-i-7/jobhunt-downloads/releases/latest/download/JobHunt-0.1.0-windows.zip)** (63 MB) |
| Mac with an Apple chip (M1 or newer) | **[JobHunt for Apple silicon](https://github.com/a-v-i-7/jobhunt-downloads/releases/latest/download/JobHunt-0.1.0-mac-apple-silicon.dmg)** (74 MB) |
| Mac with an Intel processor | **[JobHunt for Intel Macs](https://github.com/a-v-i-7/jobhunt-downloads/releases/latest/download/JobHunt-0.1.0-mac-intel.dmg)** (75 MB) |

Not sure which Mac you have? Open the Apple menu, "About This Mac". "Chip:
Apple M..." means an Apple chip, "Processor: Intel" means Intel. Both need
macOS 12 or newer.

## Start on Windows

1. Unzip the whole folder first (right-click the zip, "Extract All").
   JobHunt doesn't start from inside the zip.
2. Open `JobHunt.exe`. Windows may say "Windows protected your PC", because
   this test version isn't signed yet. If you trust where you got this link,
   click "More info", then "Run anyway".

## Start on a Mac

1. Open the download, drag JobHunt onto the Applications folder next to it,
   then open it from Applications.
2. macOS won't open it the first time, because this test version isn't
   registered with Apple yet. If you trust where you got this link:
   - Close the message with "Done" (not "Move to Trash").
   - Open System Settings > Privacy & Security, scroll down to Security and
     click "Open Anyway" next to JobHunt.
   - Confirm with your Mac's password or Touch ID.

## Then, on both

1. Log in with your Outlook, Hotmail or Live mailbox. Gmail comes later.
   Work or school accounts may be refused by the company.
2. Connect Claude on the Settings page. It needs an API key or a Console
   account from Anthropic, and Anthropic bills you for what you use. A Claude
   Pro or Max plan can't be used here. Without Claude you can still add and
   track jobs yourself.

## Your data

- Jobs, mail and resume are stored on your computer: on Windows in
  `%LOCALAPPDATA%\JobHunt`, on a Mac in `~/Library/Application Support/JobHunt`.
- The mail and resume text Claude works on is sent to Anthropic, under your
  own account.
- JobHunt never sends mail.

## Remove it

Delete the JobHunt folder (Windows), or move JobHunt from Applications to the
Trash (Mac). To delete your data too, delete the data folder named above.
