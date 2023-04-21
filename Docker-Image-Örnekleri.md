# Redis
`docker run --name redis -p 6379:6379 -v c:/dockervolumes/redis/data:/data redis`
# PostgreSQL
`docker run --name postgresql -p 5432:5432 -d -e POSTGRES_PASSWORD=A3g3e4A6s -v c:/dockervolumes/postgresql/data/:/var/lib/postgresql/data postgresql`
# Microsoft SQL Server
`docker run --name mssql -p 1433:1433 -d -e "ACCEPT_EULA=Y" -e "MSSQL_SA_PASSWORD=Pss123!" -v c:/dockervolumes/mssql/data:/var/opt/mssql/data -v c:/dockervolumes/mssql/log:/var/opt/mssql/log -v c:/dockervolumes/mssql/secrets:/var/opt/mssql/secrets mcr.microsoft.com/mssql/server:2022-latest`
# Oracle
`docker run --name oracle -p 1521:1521 -p 5500:5500 -p 2484:2484 -e "ORACLE_SID=ORCLCDB" -e "ORACLE_PWD=Pss123!" -v c:/dockervolumes/oracle/oradata/:/opt/oracle/oradata container-registry.oracle.com/database/free:latest`
# Seq
`docker run --name seq -p 5341:80 -d --restart unless-stopped -e ACCEPT_EULA=Y -v c:/dockervolumes/seq/data:/data datalust/seq:latest`
# MariaDB
`docker run --name mariadb -p 3306:3306 -d -e "MARIADB_USER=user1" -e "MARIADB_PASSWORD=Pss123!" -e "MARIADB_ROOT_PASSWORD=Pss123!" -v c:/dockervolumes/mariadb/:/var/lib/mysql mariadb:latest`
