# שיעור 9 — תשובות לשאלות

1. ה-runner של GitHub רץ מחוץ לרשת המקומית שבה נמצא Docker Desktop, וה-cluster הביתי אינו חשוף לאינטרנט כדי לקבל ממנו חיבור. לכן הוא לא יכול להגיע ל-Kubernetes API, וגם לא צריך לפתוח גישה ולשמור ב-GitHub פרטי גישה ל-cluster; במקום זאת Argo CD שרץ בתוך ה-cluster מושך את ההגדרות מ-Git.

2. Sync בודק אם המשאבים בפועל תואמים להגדרות שב-Git, ואילו Health בודק אם המשאבים פועלים כראוי. למשל, Deployment יכול להיות Synced כי ההגדרה שלו תואמת ל-Git, אבל Degraded כי ה-pods שלו נכשלים ב-`CrashLoopBackOff`.

3. Argo CD משתמש ב-Helm כדי לרנדר את ה-templates לקובצי Kubernetes, ואז מחיל ומנהל את המשאבים בעצמו. הוא לא יוצר Helm release, ולכן `helm list -n shop` ריק למרות שמשאבי ShopList קיימים ב-cluster.

4. בלי `selfHeal`, Argo CD היה מזהה שמספר ה-replicas בפועל שונה מהערך שב-Git ומציג `OutOfSync`, אבל לא היה מתקן אותו אוטומטית. ארבעת ה-pods היו נשארים עד sync ידני או עד פעולה אחרת שתחיל מחדש את ההגדרה מ-Git.

5. `git revert` יוצר commit חדש שמחזיר את ההגדרה הרצויה וגם מתעד את השינוי בהיסטוריית Git. `helm rollback` או rollback דרך Argo CD משנים את המצב ב-cluster בלי לשנות את Git, ולכן נוצרת סטייה ש-Argo CD עלול לתקן בחזרה לפי Git.

6. כש-job משתמש ב-`GITHUB_TOKEN`, GitHub לא מפעיל workflow חדש בעקבות push שביצע ה-token, כדי למנוע לולאות של Actions. לכן ה-push של `deploy` מעדכן את הריפו בלי להפעיל שוב את אותו pipeline.

7. `needs: build` מבטיח ש-job של `deploy` יתחיל רק אחרי ש-`build` הסתיים בהצלחה ופרסם את ה-images. בלעדיו jobs יכולים לרוץ במקביל, וה-deploy עלול לכתוב ולדחוף תגיות לפני שה-images זמינים, או לרוץ גם כשה-build נכשל.

8. פותחים את ממשק Argo CD ובוחרים ב-Application `shoplist`; עץ המשאבים וסטטוסי Health מציגים את המשאבים ש-Argo CD מנהל כרגע. התצוגה כוללת רק את המשאבים שבתחום ה-Application, ולא בהכרח כל משאב שקיים ב-cluster.
