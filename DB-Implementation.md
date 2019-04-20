For our database implementation we will be using a MySQL database instance.<br><br>
Database creation has been accomplished through PythonAnywhere. Credentials are contained in the group G-Drive folder.<br><br>
Files are contained in GitHub gradebook repo under /databaseScripts. There is a file for schema implementation and initial data population.<br>

For interaction with the database within the code base SQLAlchemy will be applied.<br>

Documentation can be found at:<br>
[Alchemy Documentation](https://docs.sqlalchemy.org/en/13/core/engines.html#database-urls)<br><br>
Tutorial can be found at:<br>
[DataCamp: Alchemy](https://campus.datacamp.com/courses/introduction-to-relational-databases-in-python/basics-of-relational-databases?ex=1)<br><br>

<strong>MySql useful command line statements</strong><br>
Show all open processes (our DB has a max of 5 processes in pooling, need to work on closing processes if the call fails, retry)<br>
`show full processlist;`<br><br>


List all user defined tables in DB:<br>
`show tables;`<br><br>

<strong>Python notebook useful statements</strong><br>
To load our DB code and start a flask app in a notebook use the following:<br>
`import sys`<br>
`sys.path.insert(0, '/home/IS668ProjectGradeBook/mysite')`<br>
`from flask import Flask`<br>
`from database.appsSharedModels import *`<br>
`from database.databaseConfig import testDBEndPoint, prodDBEndPoint`<br>
<br>
`tools = dbTools()`<br>
`def create_app():`<br>
    `app = Flask(__name__)`<br>
    `app.config['SQLALCHEMY_DATABASE_URI'] = testDBEndPoint`<br>
    `app.config['SQLALCHEMY_POOL_TIMEOUT'] = 200`<br>
    `app.config['SQLALCHEMY_TRACK_MODIFICATIONS'] = False`<br>
    `db.init_app(app)`<br>
    `return app`<br>
<br>
`app = create_app()`<br>
`app.app_context().push()`

Example of how to query:<br>
`db.session.query(users).options(db.defer('user_password')).all()`<br>
<br>Example of how to print the actual query:<br>
`print(str(db.session.query(users).options(db.defer('user_password'))))`<br>
<br>Example how to query with joins:<br>
`query = (class_rosters.query.join(students).join(term_classes).join(classes).add_columns(students.first_name, students.last_name, classes.class_name))`<br>