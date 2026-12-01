# Build-a-Test Quest

A classroom game for M.A. Psychology (PSY9101T): the class builds a psychological test together on the smart board, from the first planning decisions to norms and a test manual. Sixteen levels, taught across three classes.

**Open it:** https://khushwantjii.github.io/build-a-test-quest/

| Class | Levels |
|---|---|
| A · Planning and tryout | 0 Mission · 1 Conceptualise · 2 Blueprint · 3 Item clinic · 4 Tryout |
| B · Item analysis | 5 Difficulty · 6 Line-up · 7 Discrimination · 8 Five methods · 9 Distractors · 10 Decision room |
| C · Standardisation | 11 Reliability · 12 Validity · 13 Standardisation · 14 Norms · 15 Manual |

## Before Class A

1. Open the tool and choose **Setup**.
2. Open forms.new (a blank Google Form), then ⋮ → **Apps Script**. Paste the code from Setup and press **Run**.
3. Paste the student form link into Setup.
4. Share the responses sheet as *Anyone with the link: Viewer* and paste its link into Setup (updates almost at once). If your university account blocks link sharing, use File → Share → Publish to web → *Form responses* tab → CSV instead (Google refreshes it about every 5 minutes).
5. Do a practice run, then delete the practice rows from the responses sheet.

Level 4 shows the form link with a QR code for students to scan.

If the network fails, download the sheet as CSV and use **Upload CSV**, or carry on with the built-in demo class (120 simulated students).

Progress is saved in the browser on the classroom computer. Download a session file at the end of each class as a backup.

The demo class and its norms are simulated, for teaching only.

QR codes are drawn with [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) by Kazuhiko Arase (MIT licence).
