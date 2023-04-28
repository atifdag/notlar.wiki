# Redis
`docker run --name redis -p 6379:6379 -v c:/dockervolumes/redis/data:/data redis:latest`
# PostgreSQL
`docker run --name postgresql -p 5432:5432 -d -e "POSTGRES_PASSWORD=parola" -v c:/dockervolumes/postgresql/data/:/var/lib/postgresql/data postgres:latest`
# Microsoft SQL Server
`docker run --name mssql -p 1433:1433 -d -e "ACCEPT_EULA=Y" -e "MSSQL_SA_PASSWORD=parola" -v c:/dockervolumes/mssql/data:/var/opt/mssql/data -v c:/dockervolumes/mssql/log:/var/opt/mssql/log -v c:/dockervolumes/mssql/secrets:/var/opt/mssql/secrets mcr.microsoft.com/mssql/server:2022-latest`
# Seq
`docker run --name seq -p 5341:80 -d --restart unless-stopped -e ACCEPT_EULA=Y -v c:/dockervolumes/seq/data:/data datalust/seq:latest`
# MariaDB
`docker run --name mariadb -p 3306:3306 -d -e "MARIADB_USER=user1" -e "MARIADB_PASSWORD=parola" -e "MARIADB_ROOT_PASSWORD=parola2" -v c:/dockervolumes/mariadb/:/var/lib/mysql mariadb:latest`
# RabbitMQ
`docker run --name rabbitmq --hostname rabbitmq.local --rm -it -p 15672:15672 -p 5672:5672 -v c:/dockervolumes/rabbitmq/mnesia/:/var/lib/rabbitmq/mnesia/ rabbitmq:3-management`
