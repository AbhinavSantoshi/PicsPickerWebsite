# Pics Picker Website

This folder contains the complete, standalone marketing and info website for the **Pics Picker** Android application. It uses a lightweight static approach designed for portability and fast loading, fully styled with the brand language extracted from the Android app (Slate tokens).

## Evidence Map (Data Lineage)

All factual inputs and assets are verifiable against the main repository structure:
- **App Name**: "Pics Picker" (`app/src/main/res/values/strings.xml`, `<string name="app_name">`)
- **App Description**: "Quickly sort and declutter your photo library." (`app/src/main/res/values/strings.xml`, `settings_about_description`)
- **Tagline**: "Made for my mother — because sorting photos should feel like joy. ✨" (`strings.xml`, `settings_about_tagline`)
- **Key Features**: Tinder-style swipe interface, Review Bin, Folder/Date Filtering (`Product/requirements/PRD.md`) combined with action names "Left to delete · Right to keep · Up to favorite" (`strings.xml`)
- **Colors & Typography**: Slate design tokens (Primary `F8FAFC`, BrandBlue `2563EB`, Delete Red `DC2626`, Keep Green `059669`, Favorite Gold `D97706`). Extracted directly from `app/src/main/java/io/picspicker/app/ui/theme/Color.kt` and `Type.kt`.
- **Privacy Policy Details**: App does not have Internet permissions. Data remains local on device (extracted from `app/src/main/AndroidManifest.xml` and privacy string "Your photos never leave your device.").
- **Logo**: `app_logo.png` pulled from the repository root.
- **Screenshots**: Copied from `temp/ScreenShots/` inside the repo.

## Setup and Development

This site requires no heavy frameworks or build steps, operating purely on Vanilla HTML, CSS, and JS. 

### Running Locally

To run the site locally, use any basic static file server over this `/website/` directory.

Using Python (if installed):
```bash
python -m http.server 8000
```
Then visit `http://localhost:8000`

Using Node.js:
npx serve .
```

### Deployment

The entire `/website/` folder can be uploaded directly to static site hosts without a build step:
- **GitHub Pages**: You can serve the contents directly or configure an Action to copy this folder to the `gh-pages` branch.
- **Netlify / Vercel**: Drag and drop the folder, or set the root directory to `/website` in the UI. Ensure the "Build command" is empty and "Publish directory" is set to `.`.
- **Amazon S3**: Upload all files, enabling Static Website Hosting.

### Missing Info Constraints

Check the `MISSING_INFO.md` file for placeholders you must update with actual values before a production deployment (e.g. `play_store_url` and `contact_email`). Replace those `[[MISSING: ...]]` tokens directly in `index.html` and `privacy.html`.
