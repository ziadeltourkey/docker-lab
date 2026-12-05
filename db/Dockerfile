FROM mysql:8.0

# any .sql file in this folder runs automatically on first start
COPY init.sql /docker-entrypoint-initdb.d/init.sql

ENV MYSQL_ROOT_PASSWORD=root

EXPOSE 3306

# lets the node mysql2 driver log in without tls
CMD ["--default-authentication-plugin=mysql_native_password"]
