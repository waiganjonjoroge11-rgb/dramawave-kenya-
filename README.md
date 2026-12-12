# DramaWave Kenya

A free-to-browse, mobile-friendly drama catalogue with an Android wrapper built using Vite and Capacitor.

## Current features
- Responsive homepage and catalogue
- Search by title, description, and category
- Romance, Drama, Mystery, Thriller and Family filters
- Drama details and episode list
- Browser-local Admin manager to add, edit, and delete catalogue entries
- Add direct MP4/WebM episode URLs and play them in the built-in player
- PWA manifest and service-worker registration
- GitHub Actions workflows for GitHub Pages and a debug Android APK

## Admin preview
Open the website and tap **Admin**. You can manage titles, categories, poster image URLs, descriptions, and episode video URLs.

**Important:** this first Admin manager stores changes in local browser storage on the device being used. It is not secure authentication, it does not sync changes to other visitors, and it is not a production content-management system. Do not enter secrets or treat it as a protected admin console.

## Video requirements
Use direct HTTPS MP4 or WebM links from a host that permits playback/embedding. Only upload or stream films and episodes you own or have permission to distribute. The app does not provide copyrighted films or scrape another streaming service.

## Build and deploy
- Web: GitHub Actions builds `dist` and deploys it to GitHub Pages.
- Android: GitHub Actions creates a debug APK using Capacitor and uploads it as the workflow artifact named `dramawave-kenya-debug-apk`.
- The debug APK is for testing. A public Play Store release requires a separately signed release build and signing-key management.

## Production work still required
- Secure administrator sign-in and role checks on a server
- Shared database and object/video storage so catalogue changes appear to every visitor
- Video hosting/CDN and playback authorisation for licensed content
- Signed Android release APK/AAB and release testing

The initial catalogue titles are illustrative sample entries; they do not contain full episodes and do not imply rights to third-party content.
