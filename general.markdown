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
- app.db - sqlite3 database will all information, see app/models.py for database information, or you can query the database directly
- db_repository - migration database

Application Layout - Python
---------------------------
The main application is located in the app/ directory
- __init__.py - application setup
    - Initial app and database setup/connection
    - Google OAuth2 setup
    - Logging setup w/ mail
    - import views, models starts the application
- decorators.py - threading for the server
- emails.py - responsible for anything involving emailing
    - send_async_email - spawn a thread the send an email
    - send_email - setup the email to send then send it with send_async_email
    - send_welcome - sends the RC3 welcome message to new users
    - send_newsletter - not finished, will send newsletter
    - contact_us - users can send us emails, this is the method to do it
- facebook.py - facebook posting ability (NOT IMPLEMENTED)
- forms.py - definitions of forms that are used on the site
    - get_sorted_userlist - returns sorted list of users based on username or nickname if it is different than the username
    - class MultiCheckboxField - checkboxes support
    - class LoginForm - not used (for now)
    - class EditForm - for editing your profile
    - class Edit_Challenge - for editing challenges
    - class ContactUs - form to contact the RC3 eboard
    - class Create_Challenge - for creating challenges
    - class Add_Subscriber - add someone to the mailing list (expand on this in the future)
    - class Permission_User - change user permissions
    - Send_Newsletter - send out the newsletter to specified places (broken right now)
- models.py - database model definition and methods, the while database is explained in the [database section](database) of the wiki
    - User - a user of the site
    - Post - a post on the site (when posting board is implemented)
    - Challenge - a challenge on the site
    - Score - a score for a user/challenge
- views.py - defines how the website works, see the [views wiki page](views) for a guide on how to add a new page
    - Handles authorization

Application Layout - HTML
-------------------------
Coming soon ;)
