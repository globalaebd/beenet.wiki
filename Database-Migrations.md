## Updating Models and the Database
When you add or update a model in you must run: <br>
`(venv) >> python manage.py db migrate`<br>
and<br>
`(venv) >> python manage.py db upgrade`<br>

Note that migration files do need to be hand touched, particularly the order in which something is removed during and downgrade.<br><br>

If you encounter a minor problem try to do a <br>
`(venv) >> python manage.py db downgrade`<br>
delete the migration file and start over.<br>
For major problems, all of the tables in the database, including alembic_version, will need to be cleared.<br><br>

## Troubleshooting Migrations
If you encounter a problem when running a db upgrade or a db downgrade; try:<br>
`(venv) >> python manage.py shell`<br>
`>> db.drop_all()`<br>
This deletes all tables, except alembic_version <br>
from XAMPP click on Shell and type:<br>
`>> mysql -u root`<br>
`show databases;`<br>
`use c3bee_db;`<br>
`show tables;`<br>
`drop table alembic_version;`<br><br>

Now you can run:<br>
`python manage.py db upgrade`<br>
or<br>
`from python manage.py shell   >>  db.create_all()`<br>
or<br>
`python manage.py test` (The only option, for now, to populate the database with sample data)<br>