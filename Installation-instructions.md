Installation:

1. /php files go to directory where they will be accessible, e.g. 
if your desired URL is http://www.kirdyk.com/forum and your document root 
is /var/www/html - copy the content of /php to /var/www/html/forum

2. Move images to /var/www/html/images and js files to /var/www/html/js

3. Create database 'confa' and setup tables with create_tables.sql, 
then run the rest of the sql files.

4. Then, edit settings.php - setup title for forum,
database configurations and directory under which forum will be.

Dependencies:

**phalconphp** extension is required for REST API, **mbstring** extension is required for highlighting of the differences between revisions of the messages.

To install **mbstring**, run **yum install php-mbstring** and **service httpd restart**

Known-To-Work Combinations

Apache 2.0 + PHP Version 5.4.16 + phalconPHP 2.0.8

Apache 2.0 + PHP Version 5.6.30-1 + phalconPHP 2.0.13

