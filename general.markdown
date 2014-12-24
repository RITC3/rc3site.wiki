General Setup and Site Layout
=============================
This is all about where to go to find what in the site

Configration Files
------------------
- config.py - Setup for the application, reads from app.stuff
    - CSRF_ENABLED - Protects against CSRF attacks
    - SQLALCHEMY_DATABASE_URI - database path
    - SQLALCHEMY_MIGRATE_REPO - DB repository
    - SECRET_KEY - database key
    - GOOGLE_CONSUMER_KEY - OAuth2 consumer key
    - GOOGLE_CONSUMER_SECRET - OAuth2 consumer secret
    - MAIL_SERVER - the server that the newsletter and alerts will be sent from
    - MAIL_PORT - server port that the newsletter and alerts will be sent from
    - MAIL_USE_SSL - Self explanatory
    - MAIL_USERNAME - Self explanatory
    - FACEBOOK_TOKEN - Facebook consumer token
    - BASE_ADMINS - comma separated list of base admins to make when the DB is created (no spaces!)
    - SOCIAL_MEDIA - What social media we could use
    - DEFAULT_MEDIA - What social media is checked to post to by default
    - USER_ROLES - dictionary defining user roles
- rc3.wsgi - How apache interfaces with python, leave this file alone, unless you change the DIR of the website

Setup Files
-----------
- db_create.py - creates an initial database with the base admins defined in config.py, will ask to delete the DB if it already exists
- setup.bash - run this to do an initial setup of the site after cloning from the repository, it will set up flask in a virtualenv and a new database

Application Database
--------------------
- app.db - Sqlite3 database will all information, see app/models.py for database information, or you can query the database directly
- db_repository - migration database
