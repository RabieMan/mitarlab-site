# MitarLab – אתר · Website

**MitarLab by RabieMan Labs — Play 11 instruments in the air with on-device hand tracking**

האתר הציבורי של **MitarLab · מיתר לאב**, נגינה באוויר מול המצלמה הקדמית, מבית [RabieMan Labs](https://rabiemanlabs.com/).
הקוד של האפליקציה נמצא בריפו פרטי (`RabieMan/mitarlab-app`). כאן יש רק את מה שחייב להיות ציבורי. האתר יתפרסם ב-GitHub Pages מ-`main` בכתובת **https://mitarlab.rabiemanlabs.com/** (קובץ `CNAME`) אחרי שהריפו יהפוך לציבורי. ה-DNS ב-Cloudflare: רשומת CNAME `mitarlab` ← `rabieman.github.io`, **בלי פרוקסי (ענן אפור)**, כי כלל כותרות האבטחה של Cloudflare (`frame-ancestors 'none'`) היה חוסם את הדפים כשהם נפתחים בתוך חלון. אין flows בריפו.

The public website of MitarLab. The app code lives in a private repo; this repo holds only the public pages.

## דפים · Pages

| דף · Page | שפות · Languages | כתובת · URL |
|---|---|---|
| דף הבית · Landing | עברית · العربية · English (בורר שפות) | https://mitarlab.rabiemanlabs.com/ |
| מדיניות פרטיות · Privacy | he · ar · en (`?lang=he\|ar\|en`) | https://mitarlab.rabiemanlabs.com/privacy.html |
| תנאי שימוש · Terms | he · ar · en | https://mitarlab.rabiemanlabs.com/terms.html |
| הודעות צד שלישי · Notices | he · ar · en | https://mitarlab.rabiemanlabs.com/licenses.html (הקישור נמצא בסוף דף התנאים) |

הקישור למדיניות הפרטיות הוא הקישור שמוזן ב-Play Console (וב-App Store Connect).

`robots.txt` (26.12.2026) points search engines to the brand sitemap at https://rabiemanlabs.com/sitemap.xml, where this site is listed; the landing page carries a `canonical` link to its own address.

## תוכן · Content

- **קשר:** mitarlab@rabiemanlabs.com
- **בורר שפות:** שפה אחת בכל פעם, נשמרת במפתח `rl_lang` כמו באתר הבית; `?lang=he|ar|en` או `#ar` / `#en` פותחים שפה ישירות, והקישורים המשפטיים בתחתית עוברים באותה שפה.
- **גופנים:** Heebo ו-Cairo מקומיים (`fonts/`, SIL OFL 1.1) – הדף לא פונה ל-Google Fonts.
- **סרטון:** סרטון אחד באנגלית (YouTube `j2TfljIu4e8`, 58 ש') מתחת לכותרת בכל שפה, נטען מ-`youtube-nocookie` רק בלחיצה. תמונת שער לכל שפה `img/promo-poster-<lang>.jpg`, עם "זמינה עכשיו" ותגי החנויות (`thumbnail.html` בריפו הפרטי).
- **תמונת שיתוף:** `img/og.jpg` (1200×630), נוצרת בריפו הפרטי עם `python3 tools/store_graphics.py` (`store/og-he.jpg`). אחרי החלפה מעלים את `?v=` בתגיות ה-OG.
- **הדפים המשפטיים:** זהים לעותקים שבאפליקציה (`www/privacy.html`, `terms.html`, `licenses.html`). כל שינוי נעשה בשני המקומות, ומעדכנים את תאריך "עודכן לאחרונה".

## סטטוס · Status

**ציבורית ב-App Store מ-27.12.2026 וב-Google Play (1.0.2).** שני כפתורי החנויות פעילים, עם קישור לכל שפה. 27.12.2026: סרטון הפרומו בדף הבית, ומשפט עליו בדף הפרטיות (העותק שבאפליקציה יתעדכן בגרסה הבאה). 26.12.2026: בתנאי השימוש (he/ar/en), בסעיף "שימוש בטוח", נוספה אזהרה על התחממות הטלפון וצריכת סוללה. העותק שבתוך האפליקציה יקבל את אותו נוסח בגרסה הבאה; עד אז `terms.html` באתר חדש ממנו. 26.12.2026: דף הפרטיות (he/ar/en) אומר שדוח התקלות, שנשלח רק ביוזמת המשתמש, כולל את דגם הטלפון ומצבו (חיסכון בסוללה, חום). 18.12.2026 (ערב): תיקון פיסוק ברשימת ההגדרות בדף הפרטיות (עברית ואנגלית), בלי שינוי בתוכן. 18.12.2026: דף הרישיונות מקשר לטקסט המלא של Apache 2.0, MIT ו-OFL (`licenses/`, `fonts/OFL-*.txt`), ומדיניות הפרטיות אומרת שמגרסה 1.0.1 המדדים שספריית זיהוי הידיים בנויה לשלוח ל-Google חסומים, ונתוני שימוש לא יוצאים מהמכשיר (זהה לעותק שבאפליקציה). 7.12.2026: `privacy.htm` מפנה ל-`privacy.html` (בעמוד העברי של App Store נשמרה בטעות הכתובת `privacy.htm`; תיקון השדה עצמו בגרסה הבאה). 5.12.2026: מעבר לדומיין `mitarlab.rabiemanlabs.com` (CNAME, תגיות השיתוף). דף הפרטיות עודכן 1.12.2026: בלי שמות פלטפורמה ("האפליקציה המותקנת", "חנות האפליקציות"), כי אותו דף מוצג גם באייפון. הריפו פרטי כרגע. לפני ההגשה הראשונה ל-Play Console: הופכים אותו לציבורי, מפעילים Pages (`main` / root), ומעבירים את הקישורים בחלון האודות באפליקציה לכתובות האתר. מ-3.12.2026 מוצגים בדף כפתורי App Store ו-Google Play הרשמיים באפור (לא לחיצים) עם "בקרוב" מתחת לכל אחד. בהשקה הציבורית כל כפתור נהיה פעיל עם הקישור לחנות.

## `img/`

`icon.png` · `favicon.png` · `rabieman-labs.webp` · `og.jpg` · ארבעה צילומים בכל שפה (540×960): `01-guitar` · `02-instruments` · `03-qanun` · `04-looper`, כל אחד ב-`-he.jpg`, `-ar.jpg` ו-`-en.jpg`. הם מוקטנים מתמונות החנות (`store/phone-<lang>-*.png`) שנוצרות עם `tools/store_shots.py`.

---

© 2026 RabieMan Labs

- 30.12.2026 (Search Console): `licenses.html` מסומן `noindex` (נשאר נגיש ומקושר, לא מופיע בחיפוש); לכל דף `canonical` לכתובת שלו בלי `?lang=`, כך שגרסאות השפה נספרות כדף אחד.
- 31.12.2026 (נגישות): בדיקה אוטומטית (axe, WCAG 2.1 AA) ותיקון הממצאים: עיגול ה-Play בכפתור הסרטון הוא קישוט בלבד (לא כפתור בתוך כפתור), וגלריית צילומי המסך נגישה במקלדת עם שם בכל שפה. המראה לא השתנה.
- 1.1.2027: השנה בשורת הזכויות בתחתית מתעדכנת לבד ("© 2026–2027"): 2026 היא שנת הפרסום, והשנה הנוכחית נכתבת בסקריפט קצר בסוף `index.html`.
