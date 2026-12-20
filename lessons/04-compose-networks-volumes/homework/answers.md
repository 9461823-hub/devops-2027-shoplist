# תשובות לשיעורי בית — שיעור 4

1. stats ניגש ל-backend דרך רשת Compose, בכתובת `http://backend:5000`. הדפדפן ניגש אליו דרך Nginx ב-`http://localhost:8080/api/`; Nginx מעביר את הבקשה ל-backend.

2. `docker compose down` שומר את המוצרים ב-named volume `postgres-data`. `docker compose down -v` מוחק את ה-volume ואת המוצרים. ה-bind mount של `init.sql` אינו volume לנתוני המסד.

3. זה bind mount: הנתיב מתחיל ב-`../` ומצביע לקובץ מהמחשב. שינוי בקובץ אחרי יצירת המסד לא יעדכן את המסד, כי קובצי האתחול רצים רק כשהמסד מאותחל לראשונה.

4. הרשת `docker_default` וה-volume `docker_postgres-data`. Compose יצר אותם לפי שם תיקיית הפרויקט (`docker`) ושם ה-volume שהוגדר (`postgres-data`).

5. ה-image הסופי כולל Nginx וקובצי האתר שנבנו בתיקיית `dist`, אך לא כולל Node.js או כלי בנייה. אין `CMD` כי יורשים אותו מ-image של Nginx. ל-stats אין תלויות או שלב בנייה נפרד, ולכן אין צורך ב-multi-stage.

6. single: 101 MB; multi: 101 MB; kitchen: 244 MB. `multi` כמעט באותו גודל כמו `single` כי שניהם מבוססים על אותו image של Nginx; ה-image הסופי לא כולל את Node.js וכלי הבנייה.

7. `/api/stats` תואם לשני ה-locations, אך Nginx בוחר בהתאמה הארוכה יותר ומעביר אותו ל-`stats:3000/stats`. `/api/products` עובר דרך `location /api/`; הלוכסן בסוף `proxy_pass` מסיר את הקידומת `/api/`, ולכן ה-backend מקבל `/products`.
