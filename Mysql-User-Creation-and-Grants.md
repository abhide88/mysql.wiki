# User Creation:

# Mysql 8.0
CREATE USER 'data_dump'@'127.0.0.1' IDENTIFIED BY '8J90W8H1pdcv';
GRANT ALL ON *.* TO 'data_dump'@'127.0.0.1';
flush privileges;


# Mysql 5.5

GRANT ALL PRIVILEGES ON *.* TO 'data_dump'@'127.0.0.1' IDENTIFIED BY '8J90W8H1pdcv';
flush privileges;



#!/bin/bash

MYSQL_PASS="8J90W8H1pdcv"
MYSQL_ROOT="data_dump"
mysql -u "$MYSQL_ROOT" -p"$MYSQL_PASS" -h 127.0.0.1 -e "SHOW DATABASES"