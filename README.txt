TRAILMARK v1.1 website (Team Cyprus) - static site, no build step

UPDATE RENDER
1) Copy these files over your local repo folder (index.html + assets/), keep the folder structure.
2) git add .   then   git commit -m "Update site to v1.1"   then   git push
3) Render deploys automatically (or Manual Deploy > Deploy latest commit). Hard refresh: Ctrl+Shift+R.

DOWNLOAD LINKS  (top of index.html, CONFIG)
 APK_URL     = .../releases/download/prototype/trailmark.apk
 APK_32_URL  = .../releases/download/prototype/trailmark-32bit.apk
 Universal backup (FAQ) = .../releases/download/prototype/trailmark-universal.apk

REAL APP SCREENSHOTS
Put phone screenshots in assets/shots/ named shot-01.jpg ... shot-10.jpg (or .png), in the order of the brief:
 01 Home search pill, 02 Search results, 03 Ride mode, 04 Gate Brief + night rule, 05 Trail mode turn,
 06 Stop photo pop-up, 07 Checked, 08 Notice scan chips, 09 Dark mode, 10 Hindi.
A "See it on a real phone" section appears automatically with whichever files exist. No code change needed.
