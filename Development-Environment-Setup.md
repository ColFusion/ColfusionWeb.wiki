# THIS IS OUTDATED INFO, go [HERE](https://github.com/ColFusion/ColFusion/wiki/Development-Environment-Setup).

## A set of steps to setup local development environment

1. Depending on your OS, install either LAMP, MAMP, or WAMP.
2. Clone source code to your local machine into hosting folder (folder that will be served by the Apache web server). Make sure on your local machine you checkout develop branch.
3. Download Neo4j community version. Code is known to work with version 1.9.2 and up to 2.0.0
4. Create database by running [this sql script](https://github.com/ColFusion/ColfusionServer/blob/master/ColFusionServerDAL/src/main/resources/ColfusionDB.sql). To run the script you can either use MySQL Workbench, phpmyadmin interfaces or run in mysql command in terminal.
5. If you are on Unix based system, you might need to give write permissions to cache/templates_c and OriginalSmarty/templates_c folder, upload_raw_data, temp, sourceDesAttachments folders.
6. You might need to change there the log file should be created by updating [this line](https://github.com/ColFusion/ColfusionWeb/blob/develop/conf/log4php.xml#L7) on your local machine.
7. Log into Neo4j admin page and to indexes tab (the url should be something like this: http://localhost:7474/webadmin/#/index/). Add node index with name "sources" and relationship index with name "rels".

By now, you should be able to open Colfusion page on local machine. Open your browser and go to http://localhost/Colfusion/

Continue [here](https://github.com/ColFusion/ColfusionServer/wiki/Development-Environment-Setup) to set up the back end.