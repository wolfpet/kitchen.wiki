Installation:

1. /php files go to directory where they will be accessible, e.g. 
if your desired URL is http://www.kirdyk.com/forum and your document root 
is /var/www/html - copy the content of /php to /var/www/html/forum

Move images to /var/www/html/images and js files to /var/www/html/js

Create database 'confa' and setup tables with create_tables.sql, 
then run the rest of the sql files.

Then, edit settings.php - setup title for forum,
database configurations and directory under which forum will be.
