Holy Bible — Malayalam (installable web app)
============================================

This folder is a small website. Host it on https and it can be installed
as an app on iPhone and Android, and it works offline.

Files
  index.html               the app (transliteration text is inside)
  data/ml.js               Malayalam 1910 text (loaded the first time you
                           switch to Malayalam or turn on Parallel, then cached)
  manifest.webmanifest     app name, icons, colours
  sw.js                    offline cache (service worker)
  icons/                   app icons

Two texts
  Transliteration  BSI Telugu edition, same Telugu words in Malayalam letters
  Malayalam 1910   public-domain Malayalam Bible
  Under the chapter title you can switch between them, or press Parallel to
  see both together.

Hosting
  1) Easiest: https://app.netlify.com/drop — drag this folder in, get an https link
  2) GitHub Pages: put these files in a repo, Settings -> Pages -> Deploy
  3) Your own domain: upload the folder

Installing
  Android (Chrome): open the link -> menu (3 dots) -> Install app
  iPhone (Safari):  open the link -> Share -> Add to Home Screen

Notes
  * The app also works when index.html is opened straight from the folder
    (the Malayalam text loads too). Installing needs https or localhost.
  * When you upload a new version, change the CACHE name in sw.js
    (e.g. 'mlbible-v3.1' -> 'mlbible-v3.2') or phones keep the old copy.

Credits
  Malayalam 1910 text: public-domain Malayalam Bible, data from the
  godlytalias/Bible-Database project (WordProject).
