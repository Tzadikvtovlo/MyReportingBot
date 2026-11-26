<div dir="rtl">

# MyReportingBot — בוט דיווח חברת חשמל

תוסף כרום (Popup ו-Side Panel) יחד עם סקריפט **Google Apps Script**, המבצע אוטומציה לדיווח קריאת מונה באתר **חברת החשמל** (`iec.co.il`).

## מבנה ויכולות עיקריות
- **ממשק תוסף מלא בעברית (`app.html`, `app.js`, `app.css`):** תמיכה ב-Popup ובפאנל הצדדי (Side Panel) לניהול הדיווחים, הצגת לוג פעולות והתראות מובנות.
- **אימות דו-שלבי אוטומטי (OTP) מ-Gmail:** התיקייה `GoogleScript/` (`GoogleScript.gs`) מאזינה למיילים הנכנסים מאת `Hashmal103@iec.co.il`, מחלצת את קוד ה-OTP בן 6 הספרות ומעבירה את השרשור לאשפה כדי למנוע שימוש חוזר.
- **מעקב עדכונים:** בדיקת גרסאות אוטומטית דרך GitHub Releases.

## התקנה
- התוסף כולל Workflow אוטומטי (`.github/workflows/release.yml`) האורז גרסת התקנה בעת עדכון `manifest.json`.
- עבור קריאת קוד האימות מ-Gmail יש לפרוס את הקובץ `GoogleScript/GoogleScript.gs` כ-Web App בחשבון Google Apps Script.

## רישיון
שימוש אישי בלבד — כל הזכויות שמורות ל-[Tzadikvtovlo](https://github.com/Tzadikvtovlo) כמפורט בקובץ `License.txt`.

</div>
