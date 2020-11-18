`CREATE USER 'kullanici'@'localhost' IDENTIFIED BY 'parola';`

`GRANT ALL PRIVILEGES ON *.* To 'kullanici'@'localhost';`

`ALTER USER 'kullanici'@'localhost' IDENTIFIED WITH mysql_native_password BY 'parola';`