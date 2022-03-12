There are currently two database options:
* SQLITE
* MYSQL

You can use SQLite if you only want to run SmallPets on one server.
If you want to share data between multiple servers use MySQL, it allows you to sync unlocked pets and settings of users.

## Here is how you configure SQLite:
In the config.yml of SmallPets set the `saveType` to `SQLITE`.
```yml
saveType: SQLITE
```
Now restart the server and everything should be working

## Here is how you configure MySQL:
To configure MySQL we have to modify the config.yml a bit.
Firstly set the `saveType` to `MYSQL`.
```yml
saveType: MYSQL
```
Then fill in the credentials of your database.
```yml
mysql:
  host: localhost
  port: 3306
  database: smallpets
  username: root
  password: ''
```
Now restart the server and everything should be working