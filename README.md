# Form Assistant PWA

Static PWA for iPhone. Upload the contents of this folder to a GitHub repository and enable GitHub Pages.

## Publish
1. Create a GitHub repository named `form-assistant`.
2. Upload all files in this folder to the repository root.
3. In repository Settings → Pages, set Source to Deploy from a branch, branch `main`, folder `/ (root)`, then Save.
4. Wait for the Pages URL shown in Settings → Pages.
5. Open the URL in Safari on iPhone → Share → Add to Home Screen.

## Privacy
The source files intentionally do not contain the user's name, employee number, or phone number. Enter these in the app on the iPhone. The app stores them in local browser storage on that device. Do not add personal data to the repository or commit history.

## Limitation
iOS/Safari does not allow this PWA to directly fill another website's Microsoft Forms fields. It can store/copy the data, open the form, and provide a checklist; final form entry and submission happen in Microsoft Forms.
