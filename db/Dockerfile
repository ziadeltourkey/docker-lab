FROM mysql:8.0
# ay .sql file felfolder dah hyrun auto f awl bdaya
COPY init.sql /docker-entrypoint-initdb.d/init.sql
ENV MYSQL_ROOT_PASSWORD=root
EXPOSE 3306
# by5li el node mysql2 driver enha tlog mn 8eer tls
CMD ["--default-authentication-plugin=mysql_native_password"]
