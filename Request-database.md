## Create DB

```
 CREATE TABLE http_requests.client_requests(
    ID INT PRIMARY KEY NOT NULL,
    Accept TEXT NOT NULL,
    Host TEXT NOT NULL,
    Remote-Addr TEXT NOT NULL,
    User-Agent CHAR(50) NOT NULL,
    Connection TEXT,
    Cache-Control TEXT,
    Accept-Language TEXT
    Accept-Encoding TEXT
    );
```