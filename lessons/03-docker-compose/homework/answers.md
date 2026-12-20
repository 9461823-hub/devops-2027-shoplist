1. שני containers; image אחד.

2. `{"message":"Shalom, Rivka!"}` ו-`{"message":"Hello, Rivka!"}`.

3. פורטי מחשב שונים; אותו פורט פנימי (`8000`).

4.
   ```yaml
   greeter-fr:
     build:
       context: ../../02-docker-basics/homework/greeter
     environment:
       GREETING: Bonjour
     ports:
       - "9003:8000"
   ```

5. Greeter לא שומר נתונים; postgres שומר מוצרים ב-volume.