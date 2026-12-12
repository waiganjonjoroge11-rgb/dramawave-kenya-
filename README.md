# DramaWave Kenya

A free-to-browse, mobile-friendly drama catalogue with an Android wrapper built using Vite and Capacitor.

## Current features
- Responsive homepage and catalogue
- Search by title, description, and category
- Romance, Drama, Mystery, Thriller and Family filters
- Drama details and episode list
- Firebase-authenticated Admin manager to add, edit, and delete shared catalogue entries
- MP4 file upload through Cloudinary unsigned uploads
- Add direct MP4/WebM episode URLs and play them in the built-in player
- PWA manifest and service-worker registration
- GitHub Actions workflows for GitHub Pages and a debug Android APK

## Admin manager
Open the website and tap **Admin**. Sign in with the authorised Firebase account `waiganjoinfinix@gmail.com` using Google or Firebase email/password authentication. Firestore rules must allow public reads and writes only from that authenticated email. Catalogue changes are stored in `catalogue/public` and shared with visitors.

## MP4 uploads and video requirements
The Admin form supports direct HTTPS MP4/WebM links and MP4 file uploads through a free Cloudinary account. For file uploads, create a Cloudinary **unsigned upload preset**, then enter the Cloudinary cloud name and preset in the Admin form. These two public configuration values are saved only in that browser. Cloudinary hosts the video; Firestore stores its playback URL and catalogue metadata. Upload limits depend on Cloudinary's current free plan. Only upload or stream films and episodes you own or have permission to distribute. The app does not provide copyrighted films or scrape another streaming service.

## Build and deploy
- Web: GitHub Actions builds `dist` and deploys it to GitHub Pages.
- Android: GitHub Actions creates a debug APK using Capacitor and uploads it as the workflow artifact named `dramawave-kenya-debug-apk`.
- The debug APK is for testing. A public Play Store release requires a separately signed release build and signing-key management.

## Production work still required
- Verify Firebase Authentication providers, authorised domains and Firestore rules in the live project
- Configure a Cloudinary unsigned upload preset for MP4 file uploads
- Video playback authorisation and CDN controls for licensed content
- Signed Android release APK/AAB and release testing

The initial catalogue titles are illustrative sample entries; they do not contain full episodes and do not imply rights to third-party content.
