# Scriptorium

Scriptorium is a desktop Bible study reader for Windows, macOS and Linux. It includes dictionaries, commentaries and a place for personal notes.

## Download the app

Choose your platform from [Releases](https://github.com/piakobos/scriptorium/releases) or open the matching file below and choose **Download raw file**. Each package is over 1 GB. If you get a tiny text file, you have a Git LFS pointer. Download the full package from the file page.

* [Mac](release-assets/Scriptorium%20Mac.zip) works on Intel and Apple silicon. Download the ZIP to your Mac and open it in Finder. Extract it into a fresh folder, then move the whole **Scriptorium.app** into Applications. Allow about 7 GB of free space. Keep your existing notes when updating.
* [Windows](release-assets/Scriptorium%20Setup.exe) requires Microsoft Edge WebView2. Close Scriptorium before running the installer.
* [Linux](release-assets/Scriptorium%20Linux.tar.gz) includes runtimes for x86-64 and ARM64 systems with glibc. Extract the archive into your home folder and run **Start Scriptorium.sh**.

### Opening the Mac app

The Mac build is unsigned and has not been notarized by Apple. macOS may ask for approval or block it. Only open software you trust. Keep macOS security protections enabled. If the app cannot open its own window, try **Open Scriptorium in browser.command** from the extracted folder. **Show startup log.command** can help diagnose startup problems.

For extraction errors, download the complete ZIP again and extract into a new folder. The repository's **Code → Download ZIP** option packages the repository and may contain pointers in place of the application files.

Included texts retain their original licences and restrictions. See **Sources & help** in the app and its bundled credits.

## Preparing a release

See [Upload instructions](UPLOAD%20INSTRUCTIONS.txt). Keep only the three application packages in the release-assets folder.
