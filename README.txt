PLATE – protein, fiber and calorie tracker (standalone)

WHAT'S IN THIS FOLDER
index.html     the app
manifest.json  name and icon used when you add it to your home screen
sw.js          lets the app open without internet (logging still works offline)
icon-*.png     app icons

PUT IT ONLINE (free, GitHub Pages)
1. Create a free account at github.com.
2. Tap "+" > New repository, name it e.g. "plate", set it to Public, and create it.
3. Tap "uploading an existing file" and upload all the files from this folder
   (not the folder itself), then tap "Commit changes".
4. Go to Settings > Pages > Branch: "main" / "(root)" > Save.
5. After a minute your app is at https://YOUR-USERNAME.github.io/plate/

ADD IT TO YOUR IPHONE
Open that address in Safari > Share > Add to Home Screen.

TURN ON PHOTO RECOGNITION
1. Go to aistudio.google.com, sign in, then choose "Get API key" > Create API key.
2. In the app: Settings > Photo recognition > paste the key > Test key.
   The app uses gemini-3.8-flash. If its free daily limit runs out, the app
   switches to gemini-3.5-flash-lite automatically (same key, separate free
   allowance) until the limit resets at 9:00 Polish time.
3. Recommended: in Google Cloud Console > APIs & Services > Credentials,
   edit the key and restrict it to "Websites" = https://YOUR-USERNAME.github.io/*
   so nobody else can use it.

YOUR DATA
Goals and meals are stored only on your phone, inside the home-screen app.
The Logs tab shows today's rings and meals. Tap the days at the top, use the
arrows, or swipe the rings sideways to see earlier days (meals you add then are
logged on that day).
Adding food without a photo: tap "Type it in" and search the built-in list of
~150 common foods (English, Polish, Russian or Croatian names), foods you've logged before, or
packaged products online (Open Food Facts). Change the grams and the
nutrition updates automatically.
The Plan tab suggests meal plans (rest of today, tomorrow or 7 days) that fit
your protein, fiber and calorie goals, with a shopping list for the week.
The Stats tab keeps a full year (and more): averages, goal hit rates, streaks,
a year calendar, monthly summaries and your top protein and fiber foods.
Use Settings > Export backup now and then. Your API key is never included in backups.
Photos are never saved: not in the app, not in backups. A photo is sent once to
Google's Gemini API when you tap "Estimate", with storage turned off for the
request, then discarded. Only the meal's foods and nutrition numbers are kept.

UPDATING THE APP SAFELY (your data and goals are kept)
- Your goals and meals are stored on your phone, not in these files. Uploading
  new versions of index.html etc. to GitHub never changes or deletes them.
- Always update by uploading the new files to the same GitHub repository. Keep
  the same address (https://YOUR-USERNAME.github.io/plate/): data belongs to
  that address.
- Do NOT delete the Plate icon from your home screen to update: on iPhone,
  removing a home-screen web app can erase the data stored inside it. If you
  ever need to (for example for a new icon), first use Settings > Export backup,
  then add the app again and use Import backup.
- The home-screen app and a Safari tab keep separate data. Always open Plate
  from the home-screen icon.
- Import backup only adds missing meals and settings; it never replaces what
  you already have, so it's safe to import an older backup.
- The app reminds you to back up every 2 weeks once you've logged a few days.
