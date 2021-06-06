# Install the DB for your environment. 
[For instance on CentOS.](https://linuxize.com/series/install-lamp-stack-on-centos-7/)

[Create a Docker instance.](https://hub.docker.com/r/cytopia/mariadb-5.5)

# Install phpMyAdmin 
[For instance on CentOS.](https://linuxize.com/post/how-to-install-and-secure-phpmyadmin-with-apache-on-centos-7/)

# Create DB named in your properties file. 
For instance for /genSpring/src/test/resources/genSpringMySQLTest.properties we have

db.user=genspring

db.url=jdbc:mysql://localhost/genSpringMySQLTest

db.password=P@$$w0rd

db.driver2=com.mysql.jdbc.Driver

db.driver=com.mysql.cj.jdbc.Driver

db.name=genSpringMySQLTest

![Screenshots of add DB](https://github.com/avatar42/genSpring/blob/master/screenshots/AddDBScreenshot.png)

# Create the user

![Screenshot add user](https://github.com/avatar42/genSpring/blob/master/screenshots/AddUserScreenshot.png)

# Give the user access

![Screenshot give user access, select DB](https://github.com/avatar42/genSpring/blob/master/screenshots/GiveAccessDB.png)
 
![Screenshot give user access, select permissions](https://github.com/avatar42/genSpring/blob/master/screenshots/GiveAccessPerms.png)

