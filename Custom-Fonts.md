# Data Source
## Self-Hosted
On your Data folder, set a folder for the fonts (e.g. `assets/fonts`).
On the setting's File Picker, choose that folder, save and reload. The font should now show up in the dropdown selector on the Language Settings menu.

## Forge VTT
On your Assets Library, set a folder for the fonts (e.g. `assets/fonts`).
On the setting's File Picker, choose that folder, save and reload. The font should now show up in the dropdown selector on the Language Settings menu.

## Amazon S3
I did not test it on Amazon S3 since I don't have it. According to people that do use Amazon S3, it worked without any problems.

# Known Issues
Do not name a folder with the same name as a folder in the Core Data (e.g. `fonts`), it might read Core Data's folder instead and won't load the fonts.