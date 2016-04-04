### Git

Clone the repository:
- git clone https://github.com/CSStudents/MyAdvisor.git

Checkout the dev branch:
- git fetch origin
- git checkout dev

### Play Framework:
https://www.playframework.com/download
- download Play 2.4.6 "Damiya", typesafe-activator-1.3.7-minimal.zip
- OR offline distribution, typesafe-activator-1.3.7.zip
  - prefer offline distr for running play with/without internet connection

All activator commands are used from within the project directory.

To run the project: "activator run"
To run tests: "activator test"
To open the Play console: "activator"
To prepare the project to be used in Eclipse: "activator", then "eclipse"

### Heroku Postgres:
- Install the Heroku toolbelt for your OS (https://toolbelt.herokuapp.com/)
- Install Postgres SQL for your OS (https://devcenter.heroku.com/articles/heroku-postgresql#local-setup)
- Add the path to Postgres SQL's bin directory to your environmental variables
- Clone the app repository
  - > cd [Parent Directory For App Repository]
  - > heroku git:clone -a heroku-postgres-4d02c3db
- > cd heroku-postgres-4d02c3db
- Run any Heroku commands
  - > heroku pg:psql --app heroku-postgres-4d02c3db HEROKU_POSTGRESQL_GOLD

#### Manually deploying to Heroku:
1. cd into main myadvisor directory (same level as .git)
2. git remote add heroku https://git.heroku.com/heroku-postgres-4d02c3db.git
3. git push heroku master

Example PSQL commands:
- \d
  - lists all relations (tables)
- \d [relation]
  - lists all columns, types, special attributes (eg. NOT NULL) for a given relation 
- select * from TABLE_NAME;
  - lists all rows from TABLE_NAME
- select COL_NAME_1, COL_NAME_2,..., COL_NAME_N from TABLE_NAME where CONDITIONS;
  - lists specified columns for a table for all rows meeting specified conditions
- insert into TABLE_NAME values (ATTR_1, ATTR_2,..., ATTR_N);
  - inserts the tuple (ATTR_1, ATTR_2,..., ATTR_N) into TABLE_NAME

Heroku documentation:
- https://devcenter.heroku.com/start
- https://devcenter.heroku.com/articles/heroku-postgresql

PSQL documentation:
- http://www.postgresql.org/docs/current/static/app-psql.html