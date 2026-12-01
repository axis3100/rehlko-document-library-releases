# Rehlko Document Library: downloads

Downloads and updates for the Rehlko Document Library app used by Pritchard Power Systems staff.

## Get the app

Open **[the latest release](../../releases/latest)** and download:

- **Windows:** `RehlkoDocumentLibrary-Setup-X.Y.Z.exe`. Run it; no administrator rights are needed.
- **Linux:** `RehlkoDocumentLibrary-X.Y.Z-x86_64.AppImage`. Make it executable and run it.

Once installed, the app checks here when it starts and offers new versions itself.

## Publishing a new document catalogue

The app downloads `catalog/Search_Results_Export.csv` from this repository when it starts. To publish a new one:

1. Export the search results from distributor.rehlko.com as usual.
2. Rename the file to exactly **`Search_Results_Export.csv`**.
3. On GitHub, open the **catalog** folder, choose **Add file ▸ Upload files**, drop the file in and **Commit changes** to `main`.

Within a few minutes, each copy of the app loads it on its next start (or **Help ▸ Check for updates**). It then shows what changed and offers to re-download changed files.

The app refuses a file that isn't a Rehlko export or that has less than half as many documents as the current one.

App releases are published here automatically by the build workflows; don't upload them by hand.
