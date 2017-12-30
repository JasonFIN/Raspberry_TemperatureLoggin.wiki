# Database filename
temperaturelog.db

# Schema
sqlite> .schema
CREATE TABLE temperatures (id INTEGER PRIMARY KEY AUTOINCREMENT, sensor_id INTEGER, temperature NUMERIC, humidity NUMERIC, currentdate DATE, currenttime TIME, misc TEXT);

# Example dataset
sqlite> SELECT * FROM temperatures
   ...> ;
1|1|21|35|2017-12-16|19:21:09|All ok.
2|1|21|35|2017-12-16|19:32:16|All ok.
3|1|21|35|2017-12-16|19:33:08|All ok.
4|1|21|35|2017-12-16|19:36:39|
5|2|21|31|2017-12-16|19:36:39|
6|3|22|28|2017-12-16|19:36:39|
7|1|21|35|2017-12-16|20:28:38|
8|2|21|31|2017-12-16|20:28:38|
9|3|22|28|2017-12-16|20:28:38|
10|1|21|44|2017-12-30|15:21:28|
11|2|22|29|2017-12-30|15:21:28|
12|3|22|38|2017-12-30|15:21:28|
