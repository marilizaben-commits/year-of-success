THE YEAR OF SUCCESS - install guide (about 10 minutes)

WHAT THIS IS
A copy of your app that can live on your iPhone Home Screen like a normal app,
with its own icon, full screen, and it opens without internet after the first visit.
Your entries stay in the phone's own storage. The files you upload contain only the app, never your data.

PART 1 - Put the app online for free (GitHub Pages)
1. Go to github.com and create a free account (or sign in).
2. Click the + at the top right > New repository.
   Name: year-of-success   Visibility: Public   (free Pages need a public repository; it only holds the app code)
   Click Create repository.
3. On the new repository page click "uploading an existing file".
4. Unzip this folder on your computer, open it, select EVERYTHING inside
   (index.html, manifest.webmanifest, sw.js and the icons folder) and drag it into the upload area.
   Make sure the icons folder is uploaded with its 4 pictures. Click Commit changes.
5. Open Settings > Pages (left menu). Under "Build and deployment" choose
   Source: Deploy from a branch, Branch: main, Folder: / (root). Click Save.
6. Wait 1 to 2 minutes and refresh the Pages screen. It shows your address:
   https://YOUR-USERNAME.github.io/year-of-success/

PART 2 - Install it on the iPhone
1. Open that address in SAFARI on the iPhone (not inside another app).
2. Tap the Share button > Add to Home Screen > Add.
3. Open it from the new Home Screen icon.

PART 3 - Bring your existing data across
1. In your current Claude version: Settings > Export backup and save the file.
2. Send the file to the phone (AirDrop, iCloud Drive, or email to yourself).
3. In the new Home Screen app: Settings > Import backup and pick that file.
   Your entries and photos come across.

GOOD TO KNOW
- This app stores data in the device it is on. The phone and the computer will have separate copies
  until the sync upgrade (Supabase) is added later. Use Export/Import to move data meanwhile.
- Export a backup now and then (the Dashboard reminds you). If you delete the app from the Home Screen
  or clear Safari data, the data on that device is lost.
- To update the app later: replace the files in the repository (Add file > Upload files).

ΣΥΝΟΠΤΙΚΑ (ΕΛΛΗΝΙΚΑ)
1. Φτιάξε δωρεάν λογαριασμό στο github.com και ένα δημόσιο repository "year-of-success".
2. Ανέβασε όλα τα αρχεία του φακέλου (και τον φάκελο icons).
3. Settings > Pages > Deploy from a branch > main > / (root) > Save.
4. Άνοιξε τη διεύθυνση https://ΟΝΟΜΑ.github.io/year-of-success/ στο Safari του iPhone.
5. Share > Add to Home Screen.
6. Για τα παλιά δεδομένα: Ρυθμίσεις > Εξαγωγή αντιγράφου στην τρέχουσα έκδοση, και Εισαγωγή αντιγράφου στη νέα εφαρμογή.
