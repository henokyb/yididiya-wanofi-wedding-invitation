# Yididiya & Wanofi: Wedding Invitation Website

This is a real, responsive, five-section website. It works offline when you open `index.html` and can be hosted free with GitHub Pages.

## Preview
Double-click `index.html` to open it in your browser. On mobile, upload the website to GitHub Pages to preview.

## Edit names, stories, schedule, and Google Maps
- `index.html`: change the couple's names and headings if needed.
- `config.js`: change `story`, `venues`, and `gallery`.
- For each venue, replace the sample `itinerary` entries with `{time: '9:00 AM', activity: 'Family gathering'}` etc. Use your **actual** times.
- Paste a Google Maps **Share > Copy link** URL into the relevant venue's `mapsUrl` value. Google Maps links are disabled until you add them.
- `date` is December 26, 2026 at 3:00 PM Ethiopia time (+03:00), based on the church arrival itinerary. Change it if you want a different countdown target. The Add to Calendar button currently creates an all-day event on December 26.

## Replace and add photos
1. Put your JPG, PNG, or WebP files in the `photos` folder.
2. For the hero photo, edit the `url('photos/photo-4.jpg')` line in `style.css`, or replace `photos/photo-4.jpg` with your preferred image.
3. Set `storyPhoto: 'photos/your-story-photo.jpg'` in `config.js`.
4. Set `gallery: ['photos/one.jpg','photos/two.jpg','photos/three.jpg']` in `config.js`. Add as many photos as you like.
5. Upload the changed files to your GitHub repository. The published site will update.

## Publish for free using GitHub Pages
1. Sign in at https://github.com and create a **public** repository, for example `wedding-invitation`.
2. Extract this ZIP, then upload the **contents** of this folder (`index.html`, `style.css`, `script.js`, `config.js`, and the `photos` folder) to the repository root. Do not upload just the ZIP.
3. In the repository, go to **Settings > Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**, choose **main** and **/(root)**, then Save.
5. GitHub will display your published website address. It generally has the format `https://YOUR-USERNAME.github.io/wedding-invitation/`.
6. To edit later, replace files in the repository or edit `config.js` directly in GitHub and commit changes.

## Notes
- The hero uses one of the four photographs you supplied.
- All four supplied photographs are included, the supplied itineraries are entered, and all three map links are configured. The love-story paragraph is still a generic placeholder until you supply your personal story.
- The Bride’s House itinerary repeats the Groom and Groomsmen photography activities at 9 AM and 10 AM exactly as supplied; please review these entries before publishing.
- The map buttons use your supplied Google Maps short links. Test them on your phone before sending invitations.
- This site does not collect RSVP data and does not require paid services.
- Avoid publishing private home addresses if you do not want them accessible to anyone with the link.
- The four wedding photographs were supplied by the user. The original design concept included a Microsoft Copilot-generated visual, which is not used in this updated website.
