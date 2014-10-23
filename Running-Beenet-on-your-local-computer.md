# Getting the Application Running

## First time initialization. <br>
1. Make sure you have Python 2.7 installed.<br>
	See: https://www.python.org/downloads/<br>
        You need to install Flask for python. Please see:<br>
[http://flask.pocoo.org/docs/installation/#installation](http://flask.pocoo.org/docs/installation/#installation)<br>
In summary-<br>
Download: [http://python-distribute.org/distribute_setup.py](http://python-distribute.org/distribute_setup.py)<br>
From command line (start-> search cmd.exe), type:<br>
python C:/PATHTODOWNLOAD/distribute_setup.py <br>
Make sure that you are able to call python from cmd, by making sure C:/Python27 is in your environmental variables: [http://www.pythoncentral.io/add-python-to-path-python-is-not-recognized-as-an-internal-or-external-command/](http://www.pythoncentral.io/add-python-to-path-python-is-not-recognized-as-an-internal-or-external-command/)<br>
Once this is done, add `;C:\Python27\Scripts` to your environmental variables (see: pip and distribute on Windows: [http://flask.pocoo.org/docs/installation/#installation](http://flask.pocoo.org/docs/installation/#installation))<br>
run:<br>
`easy_install pip`<br>
`pip install Flask`<br>

<br>
<br>
`(venv)...$pip install flask`<br>
`(venv)...$pip install flask-script`<br>
`(venv)...$pip install flask-moment`<br>
`(venv)...$pip install flask-bootstrap`<br>
`(venv)...$pip install flask-sqlalchemy`<br>
`(venv)...$pip install flask-migrate`<br>
`(venv)...$pip install flask-mail`<br>
`(venv)...$pip install flask-login`<br>
`(venv)...$pip install flask-wtf`<br>
`(venv)...$pip install flask-admin`<br>
`(venv)...$pip install flask`<br>
`(venv)...$pip install flask-script`<br>
`(venv)...$pip install flask-moment`<br>
`(venv)...$pip install flask-bootstrap`<br>
`(venv)...$pip install flask-sqlalchemy`<br>
`(venv)...$pip install flask-migrate`<br>
`(venv)...$pip install flask-mail`<br>
`(venv)...$pip install flask-login`<br>
`(venv)...$pip install flask-wtf`<br>
`(venv)...$pip install flask-admin`<br>

2. You will need a MySQL (the database) instance running.<br>
	I recommend you install XAMPP and only run the MySQL service (Apache will not be necessary since Flask has a built in server for non-production work). To install XAMPP please see:<br>
https://www.apachefriends.org/index.html<br>

3. Once you have MySQL running, you will need to create the database, and database user.<br>
Inside the project's beenet\api\scripts\ folder there is a file called config.cfg that has the following entries:<br>

DB_Name =  DATABASENAME<br>
DB_User =  USERNAME<br>
DB_Pass = PASSWORD<br>

please use those entries in the following steps:<br>
Launch XAMPP Control Panel<br>
Push Start next to MySQL to launch this service.<br>
Click on the button called Shell<br>
Type:<br>

`mysql -u root`<br>
`create database DATABASENAME;                   #Take note of the semicolon.`<br>
`create user 'USERNAME'@'localhost' identified by 'PASSWORD';`<br>
`grant all privileges on *.* to 'USERNAME'@'localhost' with grant option;`<br>



## Daily Launch
To launch the application, follow these steps. <br>
1. Git the latest version of the right branch:<br>
`git pull origin develop`, or if you have switched to a feature branch<br>
`git pull origin feature/FeatureName` <br>
This gets the latest changes to your files from the repository.

2. Start the Flask Development server<br>
	from a command line (Start-> search cmd.exe)<br>
	run:<br>
	`cd C:/path/to/folder/beenet/`                #This changed directory to that path<br>
	`python beenet.py` <br>
	Leave this process running because it is the server. You can can now check if the server is running at:    [http://localhost:5000](http://localhost:5000)<br>

	
2. Launch MySQL. <br>
Open XAMPP Control Panel and push Start next to MySQL. Make sure you have set up the DB User.

4. Make sure your database is up to date, run a migration by visiting:<br>
[http://localhost:5000/api/scripts/migration](http://localhost:5000/api/scripts/migration)<br>
– The database migration resets your database to match the latest developments.
5. You are up and running, start coding!