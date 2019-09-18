# Introduction

This is project is made as a part of my master studies, for the subject "Software engineering tools and methods". It is a generic web shop developed using [_**Clojure**_](https://clojure.org/) programming language in conjuction with MySQL database and [Lumunis](http://www.luminusweb.net/) web framework.

For the application _user guide_ please visit this [url](https://docs.google.com/document/d/1wBLyrkPeNl6UI_JVeChLIqO2luoli1gANx008bo56Ag/edit?usp=sharing).

# Getting started

To be able to run the application, you essentially need three items up and running:

1. Clojure (obviously)
2. [Leiningen](https://leiningen.org/)
3. MySQL DBMS

After the repository is being cloned, in the root directory there is going to be a file named _**script.sql**_. It's a MySQL script for the database both creation and initial data seed. After the script execution, there the database called _clojure_ will appear.

The next one is the dev-config.edn file, also sitting inside the project's root directory. The only item that needs the configuration is :database-url as a jdbc connection string. 

Since our newly created database is called clojure, the connection string should be something like this:
"jdbc:mysql://localhost:3306/clojure?user=someusername&password=somepassword"

and the last step is the **lein run** command being run on your command line tool inside the root folder. After that, everything should be up and running. Your console should look something like this:

![](https://i.ibb.co/TR2sGBr/console.png)

Open the browser and visit http://localhost:3100


