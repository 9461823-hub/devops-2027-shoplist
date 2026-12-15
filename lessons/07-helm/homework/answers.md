# תשובות לשיעורי הבית — שיעור 7

1. **Chart** הוא חבילת התבניות והערכים שממנה Helm בונה משאבים; **release** הוא התקנה מסוימת של chart. למשל, `shop` הוא release של `helm/shoplist` ב-namespace `shop`.

2. הסרנו את `namespace.yml` כדי שה-chart לא ייצור או ינהל namespace בעצמו, וכך אפשר להתקין אותו ב-namespaces שונים. בוחרים namespace בפקודה עם `-n`, ויוצרים אותו במידת הצורך עם `--create-namespace`.

3. `values-big.yaml` מכיל רק את הערכים שרוצים לשנות, כמו מספר עותקי backend ו-stats. יתר הערכים, למשל `frontend.nodePort`, מגיעים מברירות המחדל שב-`values.yaml` של ה-chart.

4. Kubernetes מבצע עדכון הדרגתי ומשאיר את ה-pods הישנים עד שהחדשים מוכנים. ה-image השבור לא עולה ולכן ה-pod החדש לא עובר readinessProbe, אבל ה-pods הישנים ממשיכים לשרת את האפליקציה.

5. rollback לא מוחק את ההיסטוריה ולא משנה revision ישן; הוא יוצר revision חדש עם התוכן של revision 2. לכן אחרי revisions 1, 2 ו-3, החזרה ל-2 נרשמת כ-revision 4.

6. בלי `helm.sh/resource-policy: keep`, `helm uninstall` היה מוחק גם את ה-PVC של Postgres. הנתונים, כולל שלושת המוצרים, היו נמחקים יחד איתו.

7. Helm היה משאיר את `replicas` ריק, כי `replica` אינו שם ערך קיים, ו-Kubernetes היה משתמש בברירת המחדל של replica אחד. אפשר לגלות זאת בפלט של `helm template`, שבו רואים את ה-YAML שנוצר.

8. מעבר למגבלת הזיכרון של `512Mi` גורם ל-container להיהרג ב-`OOMKilled` ולהיות מופעל מחדש. מעבר למגבלת CPU של ליבה אחת גורם ל-throttling ולהאטה, לא להריגה, כי CPU הוא משאב שאפשר להגביל בזמן שימוש.

9. גיבוי הוא משימה שאמורה לרוץ בזמנים קבועים ולהסתיים, ולכן CronJob יוצר Job לפי לוח זמנים. Deployment מנסה להשאיר את ה-pod פועל, ולכן כשהגיבוי היה מסתיים הוא היה מופעל שוב ושוב במקום להמתין להרצה הבאה.
