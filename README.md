# MitarLab – אתר · Website

**MitarLab by RabieMan Labs — Play 11 instruments in the air with on-device hand tracking**

האתר הציבורי של **MitarLab · מיתר לאב**, נגינה באוויר מול המצלמה הקדמית, מבית [RabieMan Labs](https://rabieman.github.io/).
הקוד של האפליקציה נמצא בריפו פרטי (`RabieMan/mitarlab-app`). כאן יש רק את מה שחייב להיות ציבורי. האתר יתפרסם ב-GitHub Pages מ-`main` אחרי שהריפו יהפוך לציבורי.

The public website of MitarLab. The app code lives in a private repo; this repo holds only the public pages.

## דפים · Pages

| דף · Page | שפות · Languages | כתובת · URL |
|---|---|---|
| דף הבית · Landing | עברית · العربية · English (בורר שפות) | https://rabieman.github.io/mitarlab-site/ |
| מדיניות פרטיות · Privacy | he · ar · en (`?lang=he\|ar\|en`) | https://rabieman.github.io/mitarlab-site/privacy.html |
| תנאי שימוש · Terms | he · ar · en | https://rabieman.github.io/mitarlab-site/terms.html |
| הודעות צד שלישי · Notices | he · ar · en | https://rabieman.github.io/mitarlab-site/licenses.html (הקישור נמצא בסוף דף התנאים) |

הקישור למדיניות הפרטיות הוא הקישור שמוזן ב-Play Console (וב-App Store Connect).

## תוכן · Content

- **קשר:** rabieman.labs+mitarlab@gmail.com
- **בורר שפות:** שפה אחת בכל פעם, נשמרת במפתח `rl_lang` כמו באתר הבית; `?lang=he|ar|en` או `#ar` / `#en` פותחים שפה ישירות, והקישורים המשפטיים בתחתית עוברים באותה שפה.
- **גופנים:** Heebo ו-Cairo מקומיים (`fonts/`, SIL OFL 1.1) – הדף לא פונה ל-Google Fonts.
- **תמונת שיתוף:** `img/og.jpg` (1200×630), נוצרת בריפו הפרטי עם `python3 tools/store_graphics.py` (`store/og-he.jpg`). אחרי החלפה מעלים את `?v=` בתגיות ה-OG.
- **הדפים המשפטיים:** זהים לעותקים שבאפליקציה (`www/privacy.html`, `terms.html`, `licenses.html`). כל שינוי נעשה בשני המקומות, ומעדכנים את תאריך "עודכן לאחרונה".

## סטטוס · Status

**בפיתוח, לפני בדיקה סגורה ולפני הגשה ל-App Store.** דף הפרטיות עודכן 1.12.2026: בלי שמות פלטפורמה ("האפליקציה המותקנת", "חנות האפליקציות"), כי אותו דף מוצג גם באייפון. הריפו פרטי כרגע. לפני ההגשה הראשונה ל-Play Console: הופכים אותו לציבורי, מפעילים Pages (`main` / root), ומעבירים את הקישורים בחלון האודות באפליקציה לכתובות האתר. מ-3.12.2026 מוצגים בדף כפתורי App Store ו-Google Play הרשמיים באפור (לא לחיצים) עם "בקרוב" מתחת לכל אחד. בהשקה הציבורית כל כפתור נהיה פעיל עם הקישור לחנות, ויתווסף סרטון פרומו.

## `img/`

`icon.png` · `favicon.png` · `rabieman-labs.webp` · `og.jpg` · ארבעה צילומים בכל שפה (540×960): `01-guitar` · `02-instruments` · `03-qanun` · `04-looper`, כל אחד ב-`-he.jpg`, `-ar.jpg` ו-`-en.jpg`. הם מוקטנים מתמונות החנות (`store/phone-<lang>-*.png`) שנוצרות עם `tools/store_shots.py`.

---

© 2026 RabieMan Labs
