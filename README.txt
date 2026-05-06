=====================================================
  MASTER PH TUTORIAL CENTER — WEBSITE SETUP GUIDE
=====================================================

FILES STRUCTURE:
  index.html          — Main single-page website
  css/style.css       — All styles
  js/main.js          — All JavaScript
  img/                — Put your images here (logo, instructor photos, etc.)
  README.txt          — This file

=====================================================
  STEP 1 — SET UP CONTACT FORM (Required)
=====================================================
The contact form uses Formspree (free, no backend needed).

1. Go to https://formspree.io
2. Sign up for a FREE account using mvbapan@gmail.com
3. Create a new form → it gives you a Form ID like "xabcdefg"
4. In index.html, find this line:
      action="https://formspree.io/mvbapan@gmail.com"
   Replace it with:
      action="https://formspree.io/f/YOUR_FORM_ID"
5. Done! All form submissions will auto-send to mvbapan@gmail.com

=====================================================
  STEP 2 — FACEBOOK LIVE FEED (Optional upgrade)
=====================================================
The site already embeds the official Facebook Page Plugin
which shows your timeline automatically.

Your Facebook page is already connected:
  https://www.facebook.com/profile.php?id=61571513949369

The plugin loads automatically when the page loads.
If it doesn't show (due to browser privacy settings),
the 3 fallback cards with links to your FB page appear.

=====================================================
  STEP 3 — ADD YOUR PHOTOS
=====================================================
- Put your logo as:         img/favicon.png
- Instructor photos as:     img/instructor-1.jpg, img/instructor-2.jpg, etc.
  Then in index.html, replace the placeholder SVG inside
  .instructor-img-placeholder with:
    <img src="img/instructor-1.jpg" alt="Name" class="instructor-img" />

=====================================================
  STEP 4 — UPDATE YOUR INFO
=====================================================
Search and replace in index.html:
- Phone: "+63 (XXX) XXX-XXXX" → your real number
- Address: update Dasmariñas, Cavite details
- Instructor names/bios: update to your real team
- Program names/descriptions: update to your real programs
- Schedule dates: update to current real class dates

=====================================================
  STEP 5 — HOSTING (Free options)
=====================================================
A) Netlify (easiest):
   1. Go to https://netlify.com → Sign up free
   2. Drag your entire folder onto the dashboard
   3. You get a free URL instantly!
   4. Connect a custom domain if you have one

B) GitHub Pages (also free):
   1. Push folder to a GitHub repo
   2. Enable Pages in repo settings

=====================================================
  CUSTOMIZATION TIPS
=====================================================
- Colors: Edit css/style.css, change --gold and --bg-dark variables
- Font: Change the Google Fonts import in style.css
- Add more program cards by copying a .prog-card block in index.html
- Add more schedule rows by copying a <tr> block in the schedule table
