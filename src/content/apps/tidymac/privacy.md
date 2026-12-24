---
effectiveDate: 2026-12-24
---

TidyMac is made by Abdullah Emroze. This policy explains what happens to your
information when you use TidyMac.

## The short version

TidyMac does not know who you are. There is no account and no advertising, and
your files and their names never leave your Mac. If you agree, TidyMac shares
anonymous usage statistics and crash reports. It asks first, and works the same
if you say no.

## What TidyMac reads on your Mac

To do its job, TidyMac looks at files and system information on your machine:
caches and logs, installed applications and their support files, disk usage,
and live readings such as processor, memory, disk and battery. All of this is
read on your Mac and shown to you there. File names, folder names, app names
and file contents are never sent to us.

Scan results and your settings are stored on your Mac and are removed when
you uninstall the app.

## What TidyMac removes

Nothing is removed until you have seen the list and confirmed it. Files you
clean go to the Trash, so you can restore them until you empty it. Uninstalling
an app and emptying the Trash delete permanently; TidyMac says so before you
confirm. Deleting an app that an installer set up for all users asks for your
Mac password through the standard macOS prompt; TidyMac never sees or stores it.

## Usage statistics and crash reports

TidyMac asks once whether you want to share these. Nothing is sent before you
answer, and you can change your answer at any time in About TidyMac.

If you share, TidyMac sends:

- **Usage.** Which tabs and features you use, how many items a clean or an
  uninstall covered, how much space it freed, and how long a scan took.
- **About your Mac.** The TidyMac version, the macOS version, whether the Mac
  has an Apple or Intel chip, and your country.
- **A random ID** made on your Mac, so that several events count as one install.
  It is not linked to your name, email or hardware. Turning sharing off deletes
  it from your Mac.
- **Crash reports.** Where in TidyMac's code a crash or freeze happened, with
  the Mac model and macOS version. File paths and email addresses are removed
  before the report leaves your Mac.

Usage goes through our own server, hosted by Vercel, which works out the country
from your IP address and does not pass the address on. The statistics are stored
by PostHog in the United States. Crash reports go to Sentry in Germany; like any
web request they reveal your IP address to Sentry, and TidyMac does not add it
to the report. We use this only to fix problems and to decide what to improve.

**Downloads.** The download button on our website and the updater count each
download with the version, the country and where the link was. This is not
linked to you or to your copy of TidyMac.

## Network use

TidyMac makes these network requests, and no others:

- **Updates for TidyMac.** When it starts, when your Mac wakes and every few
  hours, TidyMac asks our server whether a newer version is out. It sends only
  its build number. An update is downloaded when you press Update.
- **Usage statistics and crash reports,** only if you agreed to share them.
- **Updates for your apps.** When the Apps tab lists your apps, TidyMac checks
  whether they have updates. For apps that update themselves with Sparkle, it
  downloads that app's public update feed from the app's own developer. For
  apps installed with Homebrew, it asks Homebrew.
- **Updating an app.** Only when you press Update on an app installed with
  Homebrew.
- **Speed test.** Only when you press Test Speed in the menu bar, using the
  networkQuality tool built into macOS, which measures against Apple's servers.

Like any web request, these reveal your device's IP address to the server that
answers, and an update feed request tells that app's developer the app is
installed. They contain nothing about your files. TidyMac has no licence key.

## Children

TidyMac is not directed at children under 13 and does not knowingly collect
information from anyone.

## Changes

If this policy changes, the new version will be published at this address
with a new effective date.

## Contact

Questions about this policy: emrozeae@gmail.com
