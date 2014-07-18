When a user visits a webpage, Flask gives that user a session cookie, if it does not already have one.
The session cookies is has the variable session_id. This cookie looks like this:
`session_id = 51b0e7e0-657d-46c1-a7c2-7193003feb56beenet`

Each session is saved in bee_user_sessions is the columns:
sessionID, UID, expiration

By default, a visitor is given a UID of -1, which means they are un-authenticated.
A cookie expires after 30 days.

TODO: For authenticated users, refresh cookie expiration since last usage.

The cookie is generated before any routing code is run by using:
`@app.before_request`
`def get_cookie_before_request():  `

This also creates g.my_cursor that is used for the rest of the application as the cursor to the database.
The database is closed with:
`@app.teardown_appcontext`
`def return_database_connection(exception):`

