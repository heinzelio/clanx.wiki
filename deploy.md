Checklist for deploying a new version of the ClanxHölferDB
===========================================================

[look at the mind bending mind map](https://mm.tt/1350680073?t=aV4XxqcipW)

Step 0: git - Commit it, push it & merge it (Only for deployment. Skip for testing.)
-----------------------------
- [ ] **Skip the following, if you only want to deploy the dev branch to the test page**
- [ ] Commit all changes to the dev branch
- [ ] Change file [/templates/info/index.html.twig][16f2ce6c] and commit.
- [ ] Push everything to branch dev. Pull feature branches if necessary.
- [ ] [Create pull request][4c8ee791] to main branch & name it "Deploy version 1.3.4 for [beta testing] | [release]"
- [ ] Go over the commit comments and put all to the description that you want to mention in the release notes.
- [ ] Hit "Merge", then hit "Confirm".

Step 1.A: Test it locally
-------
- [ ] (Adjust your text editor in the file "{clanxRoot}/deploy/config.ps1")
- [ ] You can run the scripts with parameter -verbose for debugging
- [ ] In powershell cd to the rood directory of the clanx project.
- [ ] Run the script `./deploy/01cleanAndLoad.ps1`
  - [ ] It deletes the existing deploy folders
  - [ ] Set parameter "env" to "dev" (it will checkout branch "dev" from github)

Step 1:B Test it on stage server (For deployment only)
-------
- [ ] (Adjust your text editor in the file "{clanxRoot}/deploy/config.ps1")
- [ ] In powershell cd to the rood directory of the clanx project.
- [ ] Run the script `./deploy/01cleanAndLoad.ps1`
  - [ ] It deletes the existing deploy folders
  - [ ] Set parameter "env" to "prod" (it will checkout the latest version tag from the "master" branch of github.)

After Step 2 you have the source code in the folder "clanx.deploy"

Step 2: Build the software
--------------------------
- [ ] In powershell cd to the rood directory of the clanx project.
- [ ] Run the script `./deploy/02build.ps1`
  - [ ] First, the script opens an sql file, where you have to enter the db name. Check the environment where you deploy the app. (prod, stage, local)
  - [ ] Change the file, save it, close the editor.
  - [ ] Next, the script opens the .env file. If it does not exist yet, it must be created.
  - [ ] Fill it with the connection string and mail server configuration. Use the following template:

```
          ↓↓↓↓↓
APP_ENV={prod|dev}
          ↑↑↑↑↑
APP_SECRET=0123456789abcdef0123456789abcdef

###> doctrine/doctrine-bundle ###
                     ↓↓↓↓↓    ↓↓↓↓↓                     ↓↓↓↓↓
DATABASE_URL=mysql://username:password@dbServerUrl:3306/dbName?charset=utf8mb4
                     ↑↑↑↑↑    ↑↑↑↑↑                     ↑↑↑↑↑
###< doctrine/doctrine-bundle ###

###> symfony/swiftmailer-bundle ###
MAILER_TRANSPORT=smtp
                        ↓↓↓↓↓
MAILER_HOST=asmtp.mail.{MY_MAIL_HOST}.{tld}
MAILER_USER={name}@{domain}.{tld}
MAILER_PASSWORD={top secret}
                 ↑↑↑↑↑
MAILER_PORT=465
MAILER_ENCRYPTION=ssl
###< symfony/swiftmailer-bundle ###
```
  - [ ] Afterwards, composer installs all php packages, and yarn installs all js packages. This takes a while.

Step 3: Build the software
--------------------------
- [ ] In powershell cd to the rood directory of the clanx project.
- [ ] Run the script `./deploy/03webpack.ps1`
  - [ ] The script asks you to update "publicpath" in the webpack config file. this path is relative, starting in hour webservers htdocs folder.
  - [ ] Then, it builds all the assets needed by the application.

Step 4: Cleanup
--------------------
- [ ] In powershell cd to the rood directory of the clanx project.
- [ ] Run the script `./deploy/04finishAndCleanup.ps1`
  - [ ] The script cleans up all leftover files from the bundling process
  - [ ] If there are errors, you might need to clean up the files manually


Random thoughts
-------------------
    - [ ] set `APP_ENV=prod` ???
    - [ ] for testing, you need to add `delivery_address: clanx@mailinator.com` for the swiftmail confifiguration. HOW???

Step 5: deployment to prod/stage
---------------------
- [ ] In FileZilla, open folder **clanx.publish** and connect to clanx.ch
- [ ] On server side navigate to `/www/helfertest.clanx.ch`
- [ ] Upload folders **app**, **src** and **web**. ('overwrite', 'Apply to current queue only')
- [ ] In Chrome, FF, Safari, IE, Netscape Navigator or whatever
- [ ] [Login at Hostpoint][74eab984] (with email address), switch [to hosting "clanx"][05480e92] and visit [phpMyAdmin on hostpoint.ch][23d10e3d]
- [ ] If you want to work with the existing test data:
  - [ ] **Make sure you are actually on db clanxch_helfertest** (the test DB)
  - [ ] Run the script `SELECT version FROM info;`. You will now see the current version of the database.
  - [ ] Run all necessary scripts from the [folder .\sql][5c03fed4]. (This has to be done manually. Automatic db update is still science fiction. (Any volunteers?))
- [ ] If you want to test with productive data you can overwrite the test db
  - [ ] **SINCE YOU ARE FIDDELING AROUND WITH PRODUCTIVE DATA, THERE IS NO PLACE TO FOOL AROUND! MAKE BACKUPS FIRST!!**
  - [ ] **go to db clanxch_helfertest** (the test DB)
  - [ ] Go to export. make a backup and copy it to "\clanx.git\sql\backups". add date in format yyyy-mm-dd in front of the filename.
  - [ ] **go to db clanxch_helfer** (the prod DB)
  - [ ] Go to export. make a backup and copy it to "\clanx.git\sql\backups". add date in format yyyy-mm-dd in front of the filename.
  - [ ] **go to db clanxch_helfertest** (the test DB)
  - [ ] In "structure" drop all tables with disabled constraint checks.
  - [ ] **go to db clanxch_helfer** (the prod DB)
  - [ ] Go to operations / "copy database to"; ENTER TARGET DB NAME **clanxch_helfertest**'; select "Structure and data", uncheck all checkboxes. Hit "GO"
  - [ ] **go to db clanxch_helfertest** (the test DB)
  - [ ] Run all needed upgrades [from here][1cc1fc67]
  - [ ] login, go to [users table][7df83d8a] and run the "Randomize data" function.

- [ ] In putty, connect to clanx.ch
- [ ] Copy this line, paste it with a right mouse click and execute.
- [ ] `/usr/local/php71/bin/php ./www/helfertest.clanx.ch/bin/console cache:clear --env=prod`
- [ ] Wait for the following message: `Cache for the "prod" environment (debug=false) was successfully cleared.`
- [ ] Browse to [helfertest.clanx.ch][be544b1e] and check the version.
- [ ] Execute all acceptance tests.

Publish it
----------

- [ ] Make sure you fixed all the bugs.
- [ ] Go to [github to draft a new release][37a7ecc5]
- [ ] Tag it "v0.0.0"
- [ ] Name it "Version 0.0.0"
- [ ] Give a short description of new features and important bug fixes. Copy the description from the pull request. It should look like this:

````
Features:
----------
* Bla

Bugfixes:
---------
* Bla
````

Stage it
--------
- [ ] **CONTINUE WITH PROPER DESCRIPTION**
- [ ] Make a Backup: In FileZilla, download content from `/www/login.clanx.ch` to the local folder `login.clanx.ch - Backup` **BE SURE TO NOT ACCIDENTALLY DO AN UPLOAD AND OVERWRITE THE WEBPAGE** Just download the folders **app**, **src** and **web**.
- [ ] If there are php package updates (check the composer.json) You need to upgrade the vendor folder
- [ ] 



````
Do not do this.
I suspect this is the cause of the ssl problems.
- [ ] On [Hostpoint](https://admin.hostpoint.ch/customer/Websites/Overview) webpage, change path of document root on the page "login.clanx.ch" to `temp.login.clanx.ch`
- [ ] Wait
- [ ] change path of document root of the page "staging.login.clanx.ch" to `login.clanx.ch`
- [ ] Wait
- [ ]
````

- [ ] Trouble shooting: if you have any errors, make sure the "var" folder has "WRITE" privileges.

- [ ] In putty, connect to clanx.ch
- [ ] Copy this line, paste it with a right mouse click and execute.
- [ ] `/usr/local/php71/bin/php ./www/login.clanx.ch/bin/console cache:clear --env=prod`
- [ ] Do not wait for the confirmation message. Just continue with this list :)
- [ ] In FileZilla, open folder **clanx.publish** and connect to clanx.ch
- [ ] On server side navigate to `/www/login.clanx.ch`
- [ ] **those are not correct anymore with SYMFONY 4**
- [ ] Upload folders **app**, **src** and **web**. ('overwrite', 'Apply to current queue only')
- [ ] **IN THE FUTURE FOLLOWING STEPS ARE NOT NEEDED ANYMORE. REMOVE IT AS SOON AS ALL INSTALLATIONS ARE UPGRADED TO DB VERSION 18!**
  - [ ] In Chrome, FF, Safari, IE, Netscape Navigator or whatever
  - [ ] [Login at Hostpoint][74eab984], switch [to hosting "clanx"][05480e92] and visit [phpMyAdmin on hostpoint.ch][c1a0cfd6]
  - [ ] **Make sure you are actually on db clanxch_helfer**
  - [ ] Run the script `SELECT version FROM info;`. You will now see the current version of the database.
  - [ ] Run all necessary scripts from the [folder .\sql][5c03fed4]. (This has to be done manually. Automatic db update is still science fiction. (Any volunteers?))
- [ ] **INSTEAD WE DO THIS**
  - [ ] In putty, call the following commands to upgrade your db
  - [ ] `/usr/local/php71/bin/php ./www/login.clanx.ch/bin/console doctrine:migrations:status`
  - [ ] `/usr/local/php71/bin/php ./www/login.clanx.ch/bin/console doctrine:migrations:migrate --env=prod`
- [ ] Browse to [staging.login.clanx.ch][485f58b5] and check the version.
- [ ] Execute some acceptance tests.


GO LIVE it
----------

````
Do not do this. I suspect this is the cause of the ssl problems.

- [ ] On [Hostpoint](https://admin.hostpoint.ch/customer/Websites/Overview) webpage, change path of document root on the page "login.clanx.ch" to `login.clanx.ch`
- [ ] Wait
- [ ] change path of document root of the page "staging.login.clanx.ch"
- [ ] Wait
````

- [ ] Send EMail to Administrators, inform them about the fucking awesome job you did.

Some images for unconfusement (Staging)
-------------------------------
![Bild](./img/stagingStructure.png)

  [c1a0cfd6]: https://admin.hostpoint.ch/customer/Database/Mysql/DbOverview?_action_pma&db_name=clanxch_helfer "Hostpoint PhpMyAdmin ProdDB"
  [485f58b5]: https://staging.login.clanx.ch/web/app.php/info/ "Staging Version Page"
  [74eab984]: https://admin.hostpoint.ch/customer/Index "Hostpoint Admin"
  [05480e92]: https://admin.hostpoint.ch/customer/Domains/Overview?_action_change_hosting&uid=166549 "Hosting Clanx"
  [23d10e3d]: https://admin.hostpoint.ch/customer/Database/Mysql/DbOverview?_action_pma&db_name=clanxch_helfertest "PhpMyAdmin On Hostpoint"
  [5c03fed4]: https://github.com/chriglburri/clanx/tree/dev/sql "SQL Folder"
  [be544b1e]: https://helfertest.clanx.ch/public/info/ "Helfertest Info"
  [37a7ecc5]: https://github.com/chriglburri/clanx/releases/new "Draft New Release"
  [4c8ee791]: https://github.com/chriglburri/clanx/compare/master...dev?expand=1 "Create Pull Request"
  [16f2ce6c]: https://github.com/chriglburri/clanx/blob/dev/templates/info/index.html.twig "Info View"
  [7167c739]: https://github.com/chriglburri/clanx/releases/new "Create New Release"
  [1cc1fc67]: https://github.com/chriglburri/clanx/tree/dev/sql "sql scripts on Github"
  [7df83d8a]: https://helfertest.clanx.ch/web/app.php/user/ "Users table on helfertest"
