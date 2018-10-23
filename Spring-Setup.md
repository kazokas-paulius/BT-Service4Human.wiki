### Spring project Setup tutorial by Paulius Kazokas
-------------------------------------------------------------------------------------------------------
0. GitKraken > Init > Github.com > setup project.
1. [Spring Project Generator](https://start.spring.io/).
1.1. Dependencies: JPA, Web, DevTools, Flyway, MySQL, Thymeleaf.
2. Upload 1 files into 0 path.
3. Eclipse open workspace > select lt.baltictalents repository.
(should fucking work)

4. Create **Entity** - create structure.
5. Create **Service** - functionality. (interface)
6. Create **Repository** - mysql methods. (interface)
7. Create **ServiceImpl** - override Service methods.
8. Open MySQL Workbench and create database.
9. In Eclipse application.properties should look like this:

  `spring.flyway.enabled=true
  spring.jpa.hibernate.naming-strategy=org.hibernate.cfg.ImprovedNamingStrategy
  spring.jpa.database-platform=org.hibernate.dialect.MySQL5InnoDBDialect
  spring.jpa.hibernate.ddl-auto=none
  spring.application.name=frontapi
  server.port=8081
  server.servlet.context-path=/
  spring.datasource.url=jdbc:mysql://localhost:3306/db_name?useSSL=false
  spring.datasource.username=username
  spring.datasource.password=password
  spring.datasource.driver-class-name=com.mysql.jdbc.Driver
  spring.jpa.show-sql=true
  spring.thymeleaf.cache=false`

10. Create '_db_' folder in '**src/main/resources**' then '_migration_' folder in '**db**' folder.
11. In 'migration' folder create '_createTable.sql_' and '_insertValues.sql_' files.
12. create table query:

`CREATE TABLE `userdata` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `firstname` varchar(255) DEFAULT NULL,
  `lastname` varchar(255) DEFAULT NULL,
  `username` varchar(255) DEFAULT NULL,
  `password` varchar(255) DEFAULT NULL,
  `email` varchar(255) DEFAULT NULL,
  `phone` int(9) DEFAULT NULL,
  `targetText` varchar(4000) DEFAULT NULL,
  `comment` varchar(255) DEFAULT NULL,
  `ratting` int(1) DEFAULT NULL,
  PRIMARY KEY (`id`)
);`

13. insert values query:

`INSERT INTO user.userdata VALUES (
null, 
"Persikas",
"Jr",
"Persikijus69",
"superslaptasslaptazodis123",
"persiklover69@persikland.prsk",
"123456789",
"cia_pareina_vartotojo_tekstas",
"komentaras parejo",
5
);`

14. Create '_index.html_' and '_style.css_' (or create .sass file and generate css file (taip tures but)
in '**src/main/resources/templates**' folder.
15. Create **Controller** - views. (thymeleaf)

-------------------------------------------------------------------------------------------------------

Whole process:
Repository (get db data) -> Service (sort (do smthng) db data) -> Controller -> (use service into view)

-------------------------------------------------------------------------------------------------------
