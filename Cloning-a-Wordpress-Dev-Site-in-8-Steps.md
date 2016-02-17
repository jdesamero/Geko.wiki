[Main](/jdesamero/Geko/wiki) → [Wordpress-based Development](Wordpress-based-Development)

Making a copy of an existing dev site for parallel development and testing is quick and simple. Follow these 8 steps:

**1. Create a dump of the existing database**

Connect to your server through a terminal and navigate to the directory where the dev site is located:

`/var/www/vhosts/geekoracle.com/dev.geekoracle.com/template`

Once there, execute the following command:

```
/var/www/bin/wordpress.sh.php -s dumpdb
```

This will create a .sql dump file of the dev site's database, which, if you run an ls command will look like this:

```
wpgeekoracle_dev_template.date.sql
```

**2. Copy the directory**

Navigate to your destination directory:

```
/destination.geekoracle.com/destination.geekoracle.com
```

and execute the following command:

```
cp -R /var/www/vhosts/geekoracle.com/dev.geekoracle.com/template geko
```

This will copy the specified directory and all of its files (the first argument in the command), and place them in a brand new folder (the second argument in the command) on your present working directory.

**3. Edit the wp-config.php file**

Before creating your new site's database from the .sql dump created in step 1, some changes must be made in Wordpress's wp-config.php file in the directory created in step 2. You can make these changes via an FTP client or by running a nano command (`nano wp-config.php`).

Make the following changes in the wp-config.php file:

Line 19:
```
define('DB_NAME', 'Give a new DB name');
```

Line 22:
```
define('DB_USER', 'Enter your DB username');
```

Line 25:
```
define('DB_PASSWORD', 'Enter your DB password');
```

Save the changes and run `cat wp-config.php` to ensure the changes are present and saved.

**4. Copy the DB from the .sql file**

In your new directory (geko), run:

```
/var/www/bin/wordpress.sh.php -s copydb -f 1
```

This will copy the data from the .sql file created in step 1 to the database set up in step 3. The terminal will print out a confirmation of the new database name and user permissions. _It's important to note that this command will search for and execute upon the first .sql file it finds. Thus, ensure the only .sql file in the directory is the dump created earlier._

**5. Update paths in new DB**

In your new directory (geko), enter the following command, but do not run it yet: `/var/www/bin/wordpress.sh.php -s migratedb -f '' -f '' -t '' -t ''`

This command will update the paths in the new database so they reflect the new directory you've created instead of the original. 

The 'f' and 't' represent changing a value 'from' something 'to' something else. There can be multiple corresponding pairs ('the first 'f' pairs with the first 't' and so on). In this instance, the complete command would look like this:

```
/var/www/bin/wordpress.sh.php -s migratedb -f '/var/www/vhosts/geekoracle.com/dev.geekoracle.com/template'    -f 'http://dev.geekoracle.com/template' -t '/var/www/vhosts/destination.geekoracle.com/destination.geekoracle.com/geko' -t    'http://destination.geekoracle.com/geko'
```

The terminal will print out the rows and IDs affected.

**6. Remove .sql file**

In your new directory, be sure to remove the .sql dump file:

```
rm wpgeekoracle-dev-template.date.sql
```

**7. Cloning the base theme**

If you are going to be using the base theme (_base_, or _base_with_login_) be sure to clone them, so that you are not altering the master copy. To do this, execute the following command from the root of your dev directory:

`/var/www/bin/migrate_geko.sh.php -s clone -c 'geko_base' -n '<new folder>' -p '<New Title>'`  
or  
`/var/www/bin/migrate_geko.sh.php -s clone -c 'geko_base_with_login' -n '<new folder>' -p '<New Title>'`

**8. Change ownership of directory**

To allow write permissions to the newly created dev copy, run the following command form the root of your new dev directory:

```
chown -R username:usergroup geko
chmod -R 755 geko
```