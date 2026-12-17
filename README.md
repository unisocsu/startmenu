# Start Menu – תפריט התחלה בסגנון Windows לאנדרואיד

אפליקציית Android (חבילה `kernel.unisocsu.startnenu`, שם תצוגה "Start Menu") שמביאה למכשיר חוויה של תפריט התחלה / סרגל משימות בסגנון מחשב שולחני.

## מה האפליקציה עושה

- **תפריט התחלה** – רשימת כל האפליקציות המותקנות עם שדה חיפוש מהיר.
- **סרגל משימות** – קיצורי דרך נעוצים לתחתית המסך, כולל דפדפן, חיוג והגדרות, יחד עם כפתור התפריט.
- **שירות התראות** (`StatusNotificationService`) – התראה קבועה שמאפשרת להפעיל את התפריט מכל מקום.

## מבנה

| קובץ | תפקיד |
|---|---|
| `app/src/main/java/kernel/unisocsu/startnenu/MainActivity.java` | מסך התפריט, רשימת האפליקציות והחיפוש |
| `.../StatusNotificationService.java` | שירות ההתראה הקבועה |
| `app/src/main/res/values/strings.xml` | מחרוזות בעברית |
| `.github/workflows/main.yml` | בניית APK אוטומטית |

## בנייה

ה-workflow `.github/workflows/main.yml` בונה APK של debug ומעלה אותו כ-Artifact. אפשר גם לפתוח את הפרויקט ב-Android Studio.
