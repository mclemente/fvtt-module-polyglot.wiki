# Data Source
## Self-Hosted
On your Data folder, set a folder for the fonts (e.g. `assets/fonts`).
On the setting's File Picker, choose that folder, save and reload. The font should now show up in the dropdown selector on the Language Settings menu.

## Forge VTT
On your Assets Library, set a folder for the fonts (e.g. `assets/fonts`).
On the setting's File Picker, choose that folder, save and reload. The font should now show up in the dropdown selector on the Language Settings menu.

## Amazon S3
I don't use Amazon S3, so I couldn't really test it. That feature was made by another dev for another module (Soundboard by Blitz), so I can't really tell how different it works in there.

# Known Issues
Do not name a folder with the same name as a folder in the Core Data (e.g. `fonts`), it might read Core Data's folder instead and won't load the fonts.