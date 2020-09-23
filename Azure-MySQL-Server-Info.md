### Admin Credentials

```
Username: inventory
Password: Inv3nt0ry
```

### Server Info 

```
Server name: inv-db.mysql.database.azure.com
Server admin login name: inventory@inv-db
```

#### Example Environment Connections

```
JDBC
String url ="jdbc:mysql://inv-db.mysql.database.azure.com:3306/{your_database}?useSSL=true&requireSSL=false"; myDbConn = DriverManager.getConnection(url, "inventory@inv-db", {your_password});

Node.js
var conn = mysql.createConnection({host: "inv-db.mysql.database.azure.com", user: "inventory@inv-db", password: {your_password}, database: {your_database}, port: 3306, ssl:{ca:fs.readFileSync({ca-cert filename})}});

```