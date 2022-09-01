# To create a docker image to run the regression tests against run these commands (**logged as root or add sudo before commands**)
## to remove and old instance
docker stop sql1

docker rm sql1

docker ps -a

## create / run server
docker run -e "ACCEPT_EULA=Y" -e "SA_PASSWORD=GenSpring1" -e "CHECK_POLICY=OFF" -p 1433:1433 --name sql1 -d mcr.microsoft.com/mssql/server:2019-CU5-ubuntu-18.04

docker ps -a
## log onto instance
docker exec -it sql1 "bash"
## create db and user run
/opt/mssql-tools/bin/sqlcmd -S localhost -U SA -P GenSpring1
### Then type / run the SQL commands
CREATE DATABASE genSpringMSSQLTest

GO

USE genSpringMSSQLTest

GO

CREATE LOGIN GS WITH PASSWORD = 'GenSpring1', DEFAULT_DATABASE =genSpringMSSQLTest;

GO

ALTER AUTHORIZATION ON DATABASE::genSpringMSSQLTest to GS

GO
### that last bit should be unneeded as user should have been linked in the previous command.
grant create table to GS

GO

grant alter, insert, select, update, delete on schema::dbo to GS

GO

exit

exit

You should not have a running server and at the prompt.
