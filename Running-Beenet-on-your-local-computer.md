# Getting the Application Running

## First time initialization. <br>
1. Make sure you have Python 2.7 installed.<br>
	See: https://www.python.org/downloads/ <br>

If you do not have pip installed on your command line, you will need that.
First, <br>
Download: [https://bootstrap.pypa.io/ez_setup.py](https://bootstrap.pypa.io/ez_setup.py)<br><br>

Start your command line, on Windows: &nbsp;start-> search cmd.exe<br>

Make sure that you are able to call `python` from cmd, by making sure `C:/Python27` is in your environmental variables: [http://www.pythoncentral.io/add-python-to-path-python-is-not-recognized-as-an-internal-or-external-command/](http://www.pythoncentral.io/add-python-to-path-python-is-not-recognized-as-an-internal-or-external-command/)<br><br>
Once this is done, add `;C:\Python27\Scripts` to your environmental variables (see: pip and distribute on Windows: [http://flask.pocoo.org/docs/installation/#installation](http://flask.pocoo.org/docs/installation/#installation))<br>
Once python is callable from your command line, type:
`python C:/PATHTODOWNLOAD/ez_setup.py` <br><br>

Now install pip by running:<br>
`easy_install pip`<br>

You should now set up a virtual environment for Python.
[http://docs.python-guide.org/en/latest/dev/virtualenvs/](http://docs.python-guide.org/en/latest/dev/virtualenvs/)<br>
A virtual environment, among other things, lets you install specific versions of python packages without interfering with your base python installation.

After you have made a clone of beenet, you should cd (change directory) into the root folder of that project. <br>
For example:<br>

   

    cd C:/Path/To/Folder/beenet

Now run:<br>
`virtualenv venv`<br><br>

This will set up an venv folder under your beenet folder which will hold all of your python module installations.<br><br>

Each time you run this project you would need to activate this virtual environment (this is automated later, keep reading).<br><br>

To activate this project from command line you would run<br>

    C:\Path\To\Folder\beenet> .\venv\Scripts\activate

which changes your cmd prompt to:<br>

    (ENV) C:\Path\To\Folder\beenet>

You are now able to run the python module installations in the virtual environment.<br><br>

Start by installing Flask. Please see:<br>
[http://flask.pocoo.org/docs/installation/#installation](http://flask.pocoo.org/docs/installation/#installation)<br><br>

`(venv)...$pip install flask`<br><br>
And MySQL for Python (MySQLdb) <br>
`(venv)...$pip install MySQL-python`<br><br>

If you encounter problems, please see:<br>
[http://stackoverflow.com/questions/12498317/install-mysql-python-in-virtualenv-on-windows-7](http://stackoverflow.com/questions/12498317/install-mysql-python-in-virtualenv-on-windows-7)

In specific you should consider copying the module files and folders inside a global install of MySQL-python ( C:\Python27\Lib\site-packages )
to the venv folder in your Project directory ( C:\PROJECTLOCATION\beenet\ENV\Lib\site-packages )
<br>
<br>You will notice the best place to do a Windows install of MySQL-python is from this fantastic python modules for windows repository:<br>
[http://www.lfd.uci.edu/~gohlke/pythonlibs/#mysql-python](http://www.lfd.uci.edu/~gohlke/pythonlibs/#mysql-python)
<br>
Next install all of the dependencies that this project uses. See the requirements.txt file for more details. <br><br>
`(venv)...$pip install flask-script`<br>
`(venv)...$pip install flask-moment`<br>
`(venv)...$pip install flask-bootstrap`<br>
`(venv)...$pip install flask-sqlalchemy`<br>
`(venv)...$pip install flask-migrate`<br>
`(venv)...$pip install flask-mail`<br>
`(venv)...$pip install flask-login`<br>
`(venv)...$pip install flask-wtf`<br>
`(venv)...$pip install flask-admin`<br>
<br>
Also, <br>
`(venv)...$pip install flask-principal`<br>
`(venv)...$pip install WebOb`<br>
`(venv)...$pip install pytz`<br>

2. You will need a MySQL (the database) instance running.<br>
	I recommend you install XAMPP and only run the MySQL service (Apache will not be necessary since Flask has a built in server for non-production work). To install XAMPP please see:<br>
https://www.apachefriends.org/index.html<br>

3. Once you have MySQL running, you will need to create the database, and database user.<br>
Inside the project's root folder there is a `config.py` file. It has the following values for these fields. Look at it. USE THE VALUES IN `config.py` ONLY!<br>

DB_Name =  DATABASENAME<br>
DB_User =  USERNAME<br>
DB_Pass = PASSWORD<br>

Please use those entries in the following steps:<br>
Launch XAMPP Control Panel<br>
Push Start next to MySQL to launch this service.<br>
Click on the button called Shell<br>
Type:<br>

`mysql -u root`<br>
`create database DATABASENAME;                   #Take note of the semicolon.`<br>
`create user 'USERNAME'@'localhost' identified by 'PASSWORD';`<br>
`grant all privileges on *.* to 'USERNAME'@'localhost' with grant option;`<br>
`FLUSH PRIVILEGES;`<br>
<br>
The first time you run you system you need to set up the database tables:<br>
`python manage.py db upgrade`<br>
You also want to populate the database with default values, test users, and test data:<br>
`python manage.py test`<br>
*Warning, this is a destructive process that erases and resets the date in the database<br>
If you are having problems, try manually deleting the tables in mysql. The order in which you delete <br>
the tables is important, so mess around till you have deleted them all.<br>
Then retry:<br>
`python manage.py test`<br>

## Daily Launch
To launch the application, follow these steps. <br>
###Manual Approach
 1. Launch Git Bash.
 2. Launch MySQL. <br>
Open XAMPP Control Panel and push Start next to MySQL. Make sure you have set up the DB User.

 3. Update the database.
 From a command line (Start-> search cmd.exe)<br>
	run:<br>
	`cd C:/path/to/folder/beenet/`                #This changed directory to that path<br>
	Run,<br>
	`python manage.py db upgrade`<br>
	 The database migration resets your database to match the latest developments.<br>
 4. Start the Flask Development server<br>
	Run,<br>
	`python manage.py runserver` <br><br>
	Leave this process running because it is the server. You can can now check if the server is running at:    [http://localhost:5000](http://localhost:5000)<br>
	
 5. Git the latest version of the right branch:<br>
`git pull origin develop`, or if you have switched to a feature branch<br>
`git pull origin feature/FeatureName` <br>
This gets the latest changes to your files from the repository.<br>
 8. You are up and running, start coding!<br>

###Automated Approach
If you operate on Windows, there is an auto launching executable file you may be interested in. <br>
You can get **StartBEE** here:<br>
 [https://drive.google.com/file/d/0B8u2H90ql1sPS3ZTWC01bk5ESFE/view?usp=sharing](https://drive.google.com/file/d/0B8u2H90ql1sPS3ZTWC01bk5ESFE/view?usp=sharing)
 <br>
 <br>
 Please read the README.txt in the src folder, because there are some configurations you will have to make to the StartBEE.cfg file.
By double clicking on StartBee.exe you can launch a number of commonly used development windows and processes.<br>
It can be configured to only display some of the windows.<br><br>

Let me know if you have any questions: mzamora@globalaebd.org
