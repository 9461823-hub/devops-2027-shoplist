# שיעורי בית — שיעור 5

## חלק א — מפת ה-cluster

| רכיב | איפה הוא רץ | מה הוא עושה, במשפט אחד | אנלוגיה |
|---|---|---|---|
| API server | הנהלה | מקבל בקשות מ-kubectl ומהרכיבים האחרים, בודק אותן ומעדכן את מצב ה-cluster. | מוקד ההזמנות |
| etcd | הנהלה | שומר את ההגדרות ואת המצב הרצוי והנוכחי של משאבי ה-cluster. | ספר ההזמנות |
| scheduler | הנהלה | בוחר node מתאים לכל Pod שעדיין לא שובץ. | הסדרנית |
| controller manager | הנהלה | משווה בין המצב הרצוי למצב בפועל ויוצר או מתקן משאבים כדי להשלים את הפער. | המפקחת |
| kubelet | כל node | מקבל את ה-Pods ששובצו ל-node שלו, דואג להריץ אותם ומדווח על מצבם. | אחראית המשמרת |
| container runtime | כל node | מוריד או משתמש ב-images ומריץ את ה-containers של ה-Pods. | התנור |
| kube-proxy | כל node | מנתב תעבורה של Services אל ה-Pods המתאימים. | השליח |
| CoreDNS | פועל כ-Pods ב-cluster, לא בכל node | מתרגם שמות Services לכתובות IP, כמו DNS פנימי. | ספר הטלפונים של הקונדיטוריה |

## חלק ב — תרחישים

1. **Scale:** `kubectl` שולח ל-API server בקשה לשנות את מספר העותקים ל-4, וה-API server שומר את המצב הרצוי ב-etcd. ה-Deployment controller מזהה שרצים רק 2 מתוך 4 ומעדכן את ה-ReplicaSet, שיוצר עוד 2 Pods. ה-scheduler משבץ אותם ל-nodes מתאימים. ה-kubelet בכל node מבקש מה-runtime להפעיל את ה-containers, ומדווח ל-API server כשה-Pods פועלים.

2. **Container קרס:** ה-kubelet מבחין בכשל ומבקש מה-runtime להפעיל מחדש את ה-container באותו Pod. אם מוחקים את ה-Pod כולו, ה-ReplicaSet מזהה שחסר עותק לעומת המצב הרצוי ויוצר Pod חלופי. לכן container שנופל מתחדש בתוך ה-Pod, ואילו Pod שנמחק מוחלף ב-Pod חדש.

3. **Node נכבה:** ה-control plane מפסיק לקבל heartbeat מה-node ומסמן אותו `NotReady`. לאחר זיהוי הכשל ופינוי ה-Pods, ה-ReplicaSet של ה-Deployment יוצר Pods חלופיים, וה-scheduler משבץ אותם ל-nodes זמינים. ב-Docker Desktop יש node יחיד, ולכן כשהמחשב נכבה אין node חלופי; ה-Pods לא יפעלו עד שהמחשב וה-cluster יחזרו.

4. **מעבר ל-EKS:** `imagePullPolicy: Never` ייכשל אם ה-image אינו קיים מקומית בכל worker; צריך לדחוף אותו ל-ECR ולהשתמש בשם ה-image שבמאגר, עם `IfNotPresent` או `Always`. `NodePort` אינו חושף את השירות אוטומטית לאינטרנט; לחשיפה חיצונית ב-EKS משתמשים בדרך כלל ב-Service מסוג `LoadBalancer` או ב-Ingress שמאחוריו LoadBalancer.

5. **Pod בודד:** Pod שנוצר ישירות עם `kubectl run` אינו מנוהל על ידי Deployment, ולכן מחיקתו לא תגרום ליצירת Pod חדש. ה-Pod של `web` מנוהל על ידי Deployment ו-ReplicaSet, ששומרים על מספר העותקים הרצוי. כדי ש-stats יחזור תמיד, יש להגדיר לו Deployment.

## בונוס

אם משנים את `replicas` ל-0, ה-Deployment נשאר אך ה-controller מסיר את כל ה-Pods. גם ה-Service נשאר, אבל אין לו Pods להעביר אליהם בקשות, ולכן הדפדפן לא יקבל תשובה מהאפליקציה.
