To keep our databases in order please use database migrations each time you start changing the database.
<br>This means call (with python beenet.py running..)
[http://localhost:5000/api/scripts/migration](http://localhost:5000/api/scripts/migration)

This calls: /api/scripts/migrate.py

When you want to create a change in the database you MUST write a migration file and put it in:
<br>/api/migrations/

This file has the following format:
<br>####_v#_YourTitle_migration.py

For example:
<br>0001_v1_MigrationTitle_migration.py

Inside each migration file is a doUpgrade() function, and an opposing doRevert() function.

It is suggested you make a copy of the template file: 
000X_TEMPLATE_MIGRATION.py
 
Rename it and change the contents to suite your needs.

### Renaming the template file
Everyone in our project should increment the #### value to be one higher than the highest previous version.

Inside the migration file you need two functions:
<br>doUpgrade, and doRevert.

Inside doUpgrade, please make changes to the DB structure AS THEY CURRENLY ARE.. that is if you are writing 0010_v1_feature_migration.py, you should be making changes to the database as they appear after 0009_v#_old_migration.py
<br>You may explicitly call doReverts of old migrations, although not advised. 

TODO: make a revertTo(MigrationVersion) function to automatically revert all the way back to a certain migration.

### Changing the contents of a migration file
It is mandatory that you write a doRevert() function, when possible, or flag the fullRevertPossible to False if it a revert is not possible. In this function you may all the database queries you want.

If you have not pushed your code to the origin remote server, you may make changes to your local migration file as you see fit without changing the name. 
<br>After a push to the origin, the migration file should stay the same. If you made a mistake in this origin file you should write a new migration file with an incremented #### migration number. 

If you are making minor changes, specifically changes that don't change the schema of the database, you may write a new version of the migration.. 
<br>0006_v1_Feature_migration.py would then be:
<br>0006_v2_Feature_migration.py

Use this with great care, and increment the last migration number #### when possible. 
<br>The database will rebuild from scratch all the migrations. The database rebuild starts with the lowest migration number #### then, each migration version v# is built before moving to the next highest migration number.

You may for example have:<br>

def doUpgrade(myCursor)
<br>&nbsp;&nbsp;&nbsp;&nbsp;theCommand="""DROP TABLE old_table;""" #Modify the db to remove old stuff..
<br>&nbsp;&nbsp;&nbsp;&nbsp;myCursor.execute(theCommand)
<br><br>&nbsp;&nbsp;&nbsp;&nbsp;theCommand= """CREATE TABLE new_table (newValue text);"""
<br>&nbsp;&nbsp;&nbsp;&nbsp;myCursor.execute(theCommand)
<br><br>def doRevert(myCursor)
<br>&nbsp;&nbsp;&nbsp;&nbsp;theCommand="""DROP TABLE new_table;"""
<br>&nbsp;&nbsp;&nbsp;&nbsp;myCursor.execute(theCommand)
<br><br>&nbsp;&nbsp;&nbsp;&nbsp;theCommand="""CREATE TABLE old_table (oldValue text);"""    <br>&nbsp;&nbsp;&nbsp;&nbsp;myCursor.execute(theCommand)