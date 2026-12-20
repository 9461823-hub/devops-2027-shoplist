

## תשובות לשאלות

1. נתנו ל-images שמות קבועים שתואמים לערכי `image:` ב-Kubernetes, בלי תלות בשם הפרויקט ש-Compose יוצר. עבור התג `local`, ברירת המחדל היא `IfNotPresent`: אם ה-image לא קיים ב-node, Kubernetes ינסה להוריד אותו מה-registry; `Never` מונע ניסיון הורדה.

2. ב-PowerShell שלפתי ופענחתי עם: `$b64 = kubectl get secret postgres-secret -n shoplist -o jsonpath='{.data.POSTGRES_PASSWORD}'; [Text.Encoding]::UTF8.GetString([Convert]::FromBase64String($b64))`; התקבל `shoppass`. Base64 אינו הצפנה, ולכן כל מי שיכולה לקרוא את ה-Secret יכולה לפענח אותו.

3. ה-PVC שמוגדר ב-`postgres-pvc.yml` נשאר גם כשה-Pod נמחק ומחבר את ה-Pod החדש לאותם נתונים. `kubectl delete pvc postgres-pvc -n shoplist` היה מוחק את בקשת האחסון, וב-StorageClass עם מדיניות מחיקה מתאימה גם את הנתונים.

4. Kubernetes לא מסדר את העלייה עם `depends_on`, ולכן קריאות למסד עלולות להיכשל עד ש-Postgres מוכן. ה-Service מנתב רק ל-Pods שעברו `readinessProbe`; עם זאת, ה-`/health` הנוכחי של backend אינו בודק חיבור למסד, ולכן probe אמיתי שתלוי במסד צריך לבדוק גם אותו.

5. כש-selector של Service הוחלף ל-`app: backnd`, ה-Pods של backend נשארו `Running`, אבל הבקשות נכשלו והנורית של backend הפכה לאדומה. `kubectl get endpoints` הראה שאין כתובות, כי ה-selector לא תאם ל-label `app: backend` של ה-Pods.

6. ערכי ConfigMap שמוזרקים כמשתני סביבה נקראים כשה-Pod נוצר ולא מתעדכנים בתוך Pod שכבר רץ. אחרי `apply` צריך להריץ `kubectl rollout restart deployment/backend -n shoplist`.

7. בטקסט של 12 קובצי ה-YAML מופיעה המחרוזת `shoplist` 17 פעמים; 12 מהן הן הגדרות namespace (שם ה-Namespace ועוד 11 שדות `namespace`). בשינוי ידני צריך לעדכן את 12 הקבצים, ואילו Helm יאפשר להגדיר את ה-namespace לעותק החדש פעם אחת.