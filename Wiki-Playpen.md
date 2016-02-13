> You must replace `meowmeowmeow` with your personal API key.

<!--- -->

> This is the next line. There is code below:
>
> ```php
> <?php
> ...
> 
> echo 'This is a test';
>
> ```
> 

<table><tr><td>
<b>Previous Topic:</b> [[Define Entity/Query/Manage Classes|Standalone Define Entity Query Manage Classes]]
</td><td>
<b>Next Topic:</b> [[Define Query Class|Standalone Define Query Class]]
</td></tr></table>



This is a test
~~TODAY~~
* Apple
* Banana
* Orange

<center>

| <a href="http://dev.geekoracle.com/wiki_images/Geko/point_event_listing.png" target="_blank"><img src="http://dev.geekoracle.com/wiki_images/Geko/point_event_listing.png" width="277" /></a> | <a href="http://dev.geekoracle.com/wiki_images/Geko/point_event_details.png" target="_blank"><img src="http://dev.geekoracle.com/wiki_images/Geko/point_event_details.png" width="277" /></a> |
| :---: | :---: |
| __Listing Page__ | __Details Page__ |

</center>

| Col | Fruit | Color |
| :---: | :---: | :---: |
| 1 | Apple | Red |
| 2 | Lemon | Yellow |
| 3 | Grape | Purple |

| First Name | Last Name |
| ---------- | --------- |
|   Lida     | Jabbari   |
|   Karen    | Read      |


## Level 2

### Level 3

#### Level 4

_Some stuff, there is some more stuff_

* hello

Some French guy said:

> Pardon my french

~~Mistaken text.~~

This is Javascript:

	var oSome = function() {
		return false;
	};

This is PHP

	$sTitle = 'This is a test';
	foreach ( $aFoo as $oBar ) {
		$oBar->doStuff();
		$oBar->doMoreStuff();
	}



```php

$sTitle = 'This is a test';
foreach ( $aFoo as $oBar ) {
	$oBar->doStuff();
	$oBar->doMoreStuff();
}

```

Here's an example:

```
function test() {
  console.log("notice the blank line before this function?");
}
```




Back to [Home](/jdesamero/Geko/wiki)
-----------------------------------------------

## How to Clone a Wordpress Dev Site in 8 Steps

In order to clone a wordpress dev site for use in another location, first you need to connect to your server by a terminal and then follow the **8** quick steps:


1. **_Step1 (Dump Database)_**


   You have to go to your source path which is `/var/www/vhosts/geekoracle.com/dev.geekoracle.com/template` 

   then do the following command:

   ```
   [root@mt2 template]# /var/www/bin/wordpress.sh.php -s dumpdb
   ```

   By running this command you will have a file like `wpgeekoracle_dev_template.2014-03-25.sql` in your source                    path, so if you are still in your path, by `ls` command you will easily find the file.


1. **_Step2 ( Copy Directories )_**


   While you are in your destination path which is `/destination.geekoracle.com/destination.geekoracle.com`
   , run this command:

   ```
   cp -R /var/www/vhosts/geekoracle.com/dev.geekoracle.com/template geko
   ```

   By running this command you will copy directories recursively in your destination and in a new folder of            `geko`
   

1. **_Step3 ( Edit Config file )_**


   You will need to make some changes in config file, so you have to go to your destination path which is     `/destination.geekoracle.com/destination.geekoracle.com/geko`, and then edit your config file which is `wp-config.php` 

   ```
   nano wp-config.php
   ```

<center>

| <a href="http://dev.geekoracle.com/wiki_images/Geko/wp-config-php.png" target="_blank"><img src="http://dev.geekoracle.com/wiki_images/Geko/wp-config-php.png" width="277" /></a> |
| :---: |
| __nano wp-config.php__ |

</center>


   and then make the following changes in the file:

   ```
   define('DB_NAME', 'Your DB Name'); 
   ```

   and then you need to put your database username:

   ```
   define('DB_USER', 'Your DB Username');
   ```
   and then you need to put your database password:

   ```
   define('DB_PASSWORD', 'Your DB Password');
   ```
   Then you can save your changes by `CTRL+X`

1. **_Step4 ( Copy Database )_**


   While you are in your destination path which is    `/destination.geekoracle.com/destination.geekoracle.com/geko`
   , run this command:
   
   ```
   /var/www/bin/wordpress.sh.php -s copydb -f 1
   ```

   By means of this command `wpgeekoracle-dev-template.date.sql` will be copied in your destination path.

1. **_Step5 ( Migrate Database )_**


   ```
   /var/www/bin/wordpress.sh.php -s migratedb -f '' -f '' -t '' -t ''
   ```
   For instance:
   
   From:
   
   `/var/www/vhosts/geekoracle.com/dev.geekoracle.com/template
   http://dev.geekoracle.com/template`

   To:

   `/var/www/vhosts/lida.geekoracle.com/lida.geekoracle.com/geko
   http://lida.geekoracle.com/geko`
   
   Finally:

   ```
   /var/www/bin/wordpress.sh.php -s migratedb \
      -f '/var/www/vhosts/geekoracle.com/dev.geekoracle.com/template' -f 'http://dev.geekoracle.com/template' \
      -t '/var/www/vhosts/lida.geekoracle.com/lida.geekoracle.com/geko' -t 'http://lida.geekoracle.com/geko'
   ```

1. **_Step6 ( Remove Dump File )_**

   While you are in your destination path, you have to run the following command:

   ```
   rm wpgeekoracle-dev-template.date.sql
   ```

1. **_Step7 ( Clone Theme )_**

   It is better to clone your base theme, inorder to do that just run the following command:
   
   ```
   /var/www/bin/migrate_geko.sh.php -s clone -c '' -n '' -p ''
   ```

1. **_Step8 ( Allocate Authority )_**

   To give the authority, you need to run the following command:
   
   ```
   chown -R username:psaserv geko
   ```


## How to Clone a Site in Different Servers in 10 Steps

In order to clone a site which is in a source server to a new destination server, first you need to find the primary domain of your site and its path and then you need to connect to your source server by a terminal and then follow the **10** quick steps:

For instance:

From : 

mt1  http://progressivenutritional.com   /var/www/vhosts/absituation.com/progressivenutritional.com

To:  

mt2  http://dev.geekoracle.com/progressive   /var/www/vhosts/geekoracle.com/dev.geekoracle.com/progressive


1. **_Step1 (Dump Database)_**


   You have to go to your source path which is `/var/www/vhosts/absituation.com/progressivenutritional.com` 

   then do the following command:

   ```
   /var/www/bin/wordpress.sh.php -s dumpdb
   ```

   By running this command you will have a file like `wpprogressivenutritional.2014-03-26.sql` in your source                    path, so if you are still in your path, by `ls -lh` command you will easily find the file. As you can see this file is a big file. For the big files it's not good to use cat to display the file.


1. **_Step2 ( Make a Zip File )_**


   Inorder to make a zip file of the folder containing your dump file, you need to go one step back, so while we are in `/var/www/vhosts/absituation.com`, we can make a zip file of folder `progressivenutritional.com` by running the following command:

   ```
   tar -jcvf progressive.tar.bz2 progressivenutritional.com
   ```
   
1. **_Step3 ( Transfer to Destination Server )_**


   While you are in `/var/www/vhosts/absituation.com`, run the following command:

   ```
   scp proressive.tar.bz2 root@mt2.geekoracle.com:
   ```
   By running this command you can see that `proressive.tar.bz2` will be transfered to the destination server    which is `root@mt2.geekoracle.com`. `:` means that transfer the file to the home directory in the    destination server. It is better to have two terminals opened at the same time, one for source server and the    other one for destination server.

1. **_Step4 ( UnZip Your File )_**


   while you are in your destination terminal, run this command:

   ```
   tar -jxvf progressive.tar.bz2
   ```
   By running this command, you will see a folder of `progressivenutritional.com` in home directory.

1. **_Step5 ( Change the path to our Destination )_**


   Now we change our path to our destination which is `/var/www/vhosts/geekoracle.com/dev.geekoracle.com/`, but if you do `ls` you will see that we have already have a folder with the name of `progressive`, so we have to rename this folder to `progressive_old` by running this command:

   ```
   mv progressive progressive_old
   ```
1. **_Step6 ( Move files to our Destination )_**


   We have to change our path to `/var/www/vhosts/geekoracle.com/dev.geekoracle.com/` and then run this command:

   ```
   mv /root/progressivenutritunal.com progressive
   ```
   By running this command all the files in `progressivenutritunal.com` in root will be moved to the folder progressive in `/var/www/vhosts/geekoracle.com/dev.geekoracle.com/` 

1. **_Step7 ( Change the Config file )_**
   

   Now we are going to our destination path which is `/var/www/vhosts/geekoracle.com/dev.geekoracle.com   /progressive` and run this command:

   ```
   nano wp-config.php
   ```
   For DB name, we can go to `progressive_old` folder and take a look at is wp-config.php, and get its DB name, username, and password. It is better to make a dump from DB of progressive_old, while we are in this folder, in case of any problem. So we change our path to `/var/www/vhosts/geekoracle.com/dev.geekoracle.com/progressive_old` and run this command:

   ```
   /var/www/bin/wordpress.sh.php -s dumpdb
   ```  
1. **_Step8 ( Copy DB )_**


   While we are in `/var/www/vhosts/geekoracle.com/dev.geekoracle.com/progressive` run this command:
 
   ```
   /var/www/bin/wordpress.sh.php -s copydb -f 1
   ```

1. **_Step9 ( Migrate DB )_**


   While we are in `/var/www/vhosts/geekoracle.com/dev.geekoracle.com/progressive` run this command:
 
   ```
   /var/www/bin/wordpress.sh.php -s migratedb \
      -f '/var/www/vhosts/absituation.com/progressivenutritional.com' -f 'http://progressivenutritional.com' \
      -t '/var/www/vhosts/geekoracle.com/dev.geekoracle.com/progressive' -t 'http://dev.geekoracle.com/progressive'
   ```

1. **_Step10 ( Check the New Site and Remove Dump File )_**


   We have to check the new clone site to make sure that everything is all right, we have to check links also to make sure that they are working properly. Once the site is good we can remove the dump file by running this command:

   ```
   rm wpprogressivenutritional.2014-03-26.sql
   ``` 

   and then if the links in the site did not work properly, you have to go to check the authority of the folder `progressive` by going to `/var/www/vhosts/geekoracle.com/dev.geekoracle.com/` do `ls -lh` and then check the authority of the folder `progressive` it should be the same as other folders, inorder to change it, do this command:

   ```
   chown -R geekoracle:psaserv progressive
   ```
   If it did not work, go to your clone site which is `http://dev.geekoracle.com/progressive/wp-admin` and then go to `setting` and then `permalinks`and press `save` without any changes in this page. It cause the `htaccess` file get the correct parameters.


## How to migrate 3 Sites to Another Server (Media Temple3) in 10 Steps
   
   
In order to migrate a site with all its second domains which is in a source server (sevenl) to a new destination server (mt3), first of all it is good to know that each domain has its own username and password to connect to terminal on sevenl, so you need to know their username and password.

Primary domain: manulifecentre.com
Second Domain: shopmanulifecentre.com
Third domain: livemanulifecentre.com

they are all in sevenl server, now we want to migrate them to mt3, so first of all we need to know their path by ftp, so need to know their username and password for each of them to connect to each of them by ftp.
First we want to migrate shopmanulifecentre.com to mt3, so:

From:
sevenl http://shopmanulifecentre.com     /home/shopmanulifecentre.com/public_html

To:
mt3 http://shopmanulifecentre.com      /var/www/vhosts/manulifecentre.com/shopmanulifecentre.com



1. **_Step1 (Dump Database)_**


   You have to go to your source path which is `/home/shopmanulifecentre.com/public_html` 

   then do the following command:

   ```
   mysqldump -u shopmanulifecentre -p --default-character-set=latin1 -N database name(shopmanulifecentre) > \    backup.sql
   ```

   By running this command you will have a file like `backup.sql` in your source path, so if you are still in your path, by `ls -lh` command you will easily find the file. 

1. **_Step2 ( Make a Zip File )_**


   Inorder to make a zip file of the folder containing your dump file, you need to go one step back, so while 
we are in `/home/shopmanulifecentre.com`, we can make a zip file of folder `public_html` by running the following command:

   ```
   tar -jcvf shopmanulifecentre.tar.bz2 public_html
   ```
   
1. **_Step3 ( Transfer to Destination Server )_**


   While you are in `/home/shopmanulifecentre.com`, run the following command:

   ```
   scp shopmanulifecentre.tar.bz2 root@mt3.geekoracle.com:
   ```
   By running this command you can see that `shopmanulifecentre.tar.bz2` will be transfered to the destination server    which is `root@mt3.geekoracle.com`. `:` means that transfer the file to the home directory in the    destination server. It is better to have two terminals opened at the same time, one for source server and the    other one for destination server.

1. **_Step4 ( check sites on plesk )_**

   
   Before unzip the file, we have to make sure that on mt3 all the config of shopmanulifecentre.com is good on plesk,so we connect to mt3 plesk an then go to customer tab, and find manulifecentre.com in subscription, then go to manage hosting and then websites and domains tab and then you can see all the second and third domain of that, but unfortunatelly we just see manulifecentre.com, se we have to add two new domains, shopmanulifecentre.com and livemanulifecentre.com with the following options:

<center>

| <a href="http://dev.geekoracle.com/wiki_images/Geko/mt3-plesk.png" target="_blank"><img src="http://dev.geekoracle.com/wiki_images/Geko/mt3-plesk.png" width="277" /></a> |
| :---: |
| __mt3 Plesk__ |

</center>

   You can check the configuration of each site by `Hosting Setting` on the right side of each domain.

1. **_Step5 ( Set site in your local machine )_**


   if you open a terminal of sevenl and then `ping shopmanulifecentre.com` and if you do the same on mt3 server you will find that the ip is not the same. now we want to make the site(shopmanulifecentre.com)on our local machine. so without logging in to terminal, just a terminal in your machine and then run this command:

   ```
   sudo nano /etc/hosts
   ```
   and add this line `ip of mt3 shopmanulifecentre.com www.shopmanulifecentre.com`
   `control+Z` and `yes`. now we have this site on our machine.

1. **_Step6 (make DB in plesk)_**

    In order to change wp-config.php we need to know db name, user name and password, we go to plesk in mt3 and check if the sites have db, unfortunately they dont have, so we have to setup a user and password first and then add DB for each of shopmanulifecentre.com and livemanulifecentre.com, so that for all db have one username and password. the format of db name is wpshopmanulifecentre and wplivemanulifecentre.



1. **_Step7 ( UnZip Your File )_**



   while you are in your destination terminal, run this command:

   ```
   tar -jxvf shopmanulifecentre.tar.bz2
   ```
   By running this command, you will see a folder of `public_html` in home directory.

1. **_Step8 ( Change the path to our Destination )_**


   Now we change our path to our destination which is `/var/www/vhosts/manulifecentre.com/shopmanulifecentre.com`, but if you do `ls` you will see that we have already have a folder with the name of `shopmanulifecentre.com`, so we have to rename this folder to `shopmanulifecentre.com-old` by running this command:

   ```
   mv shopmanulifecentre.com shopmanulifecentre.com-old
   ```
1. **_Step9 ( Move files to our Destination )_**


   We have to change our path to `/var/www/vhosts/manulifecentre.com` and then run this command:

   ```
   mv /root/public_html shopmanulifecentre.com
   ```
   By running this command all the files in `public_html` in root will be moved to the folder shopmanulifecentre.com in `/var/www/vhosts/manulifecentre.com` 

1. **_Step10 ( Change the Config file )_**
   

   Now we are going to our destination path which is `/var/www/vhosts/manulifecentre.com/shopmanulifecentre.com` and run this command:

   ```
   nano wp-config.php
   ```
   For DB name, we have db name and username and password that we make in plesk.

1. **_Step11 ( Copy DB )_**


   While we are in `/var/www/vhosts/manulifecentre.com/shopmanulifecentre.com` run this command:
 
   ```
   /var/www/bin/wordpress.sh.php -s copydb -f 1
   ```

1. **_Step12 ( Migrate DB )_**


   While we are in `/var/www/vhosts/manulifecentre.com/shopmanulifecentre.com` run this command:
 
   ```
   /var/www/bin/wordpress.sh.php -s migratedb \
      -f '/home/shopmanulifecentre.com/public_html' -f 'http://shopmanulifecentre.com' \
      -t '/var/www/vhosts/manulifecentre.com/shopmanulifecentre.com' -t 'http://shopmanulifecentre.com
   ```

1. **_Step13 ( Check the New Site and Remove Dump File )_**


   We have to check the new clone site to make sure that everything is all right, we have to check links also to make sure that they are working properly. Once the site is good we can remove the dump file by running this command:

   ```
   rm backup.sql
   ``` 

   and then if the links in the site did not work properly, you have to go to check the authority of the folder `shopmanulifecentre.com` by going to `/var/www/vhosts/manulifecentre.com/` do `ls -lh` and then check the authority of the folder `progressive` it should be the same as other folders, inorder to change it, do this command:

   ```
   chown -R geekoracle:psaserv shopmanulifecentre.com
   ```
   If it did not work, go to your clone site which is `http://dev.geekoracle.com/progressive/wp-admin` and then go to `setting` and then `permalinks`and press `save` without any changes in this page. It cause the `htaccess` file get the correct parameters.
   In order to check that the site is migrating properly, go to ftp and connect to mt3, go to `/var/www/vhosts/manulifecentre.com/shopmanulifecentre.com` and go to wp-content and then go to theme and find the theme that this site is using, then open file`layout.main.php` and under title tag insert `<!-- mt3 -->` then type url in browser and view the source code to make sure that you see the comment you have already inserted.


## How to add custom fields to wordpress user backend 


In order to meet the needs of customers, we have to customize wordpress and make some changes to the base theme in a way that customers could find their desirable fields while working with wordpress and accordingly these changes would affect the customers webpages. 
Imagine that we have the webpage like `http://productiondev.com/pepsi/` consists of the pin number in the first page and then in the second page which we call it `Form1` there is the information of customer and then in the third page which we call it `Form2` there is the message that thanks the customer for their joining to the site. Here is the picture of the first, and second pages.


<center>

| <a href="http://dev.geekoracle.com/wiki_images/Geko/Pepsi-1.png" target="_blank"><img src="http://dev.geekoracle.com/wiki_images/Geko/Pepsi-1.png" width="277" /></a> | <a href="http://dev.geekoracle.com/wiki_images/Geko/Pepsi-2.png" target="_blank"><img src="http://dev.geekoracle.com/wiki_images/Geko/Pepsi-2.png" width="277" /></a> |
| :---: | :---: |
| __Pepsi-login__ | __Pepsi-Form1__ |

</center>



In order to test the accuracy of performing this three pages, we are planning to do some tests.Imagine that user 1000102 wants to enter its pin number in the first page and enter to second page(form 1) and fill out this form and next page then suddenly close the page, so the status of this user is complete - we can find the status of a specific user by login into `http://productiondev.com/pepsi/wp-admin/` and then go to `user` tab and check the status there, but whenever this user login to the system next time(system is not going to build the new user, actually system is using the same user in the second attempt to login to the system) he is not leading to the thank you page(form 2), he is leading to second(form1). so we have to trace the program.
You can also check the status of a web page by left click on the webpage and then go to `view source` and then find `status`. 

It is better to open a chrome for your wp-admin and then have firefox for your test. 

so From this path:
`ssh://root@mt2.geekoracle.com//var/www/vhosts/geekoracle.com/productiondev.com/pepsi/wp-content/themes/pepsi/includes/library/Gloc/service` we open `ContestEntry.php`

From: `ssh://root@mt2.geekoracle.com//var/www/vhosts/geekoracle.com/productiondev.com/pepsi/wp-content/themes/pepsi` we open `layout_widgets.php`, `page_entrydetails.php`, `homepage-php`, `layout_main.php' and `page_thankyou.php`

From: `ssh://root@mt2.geekoracle.com//var/www/vhosts/geekoracle.com/productiondev.com/pepsi/wp-content/themes/pepsi/includes/library/Gloc/page` we open `meta.php`

we add `var_dump (  'contest_user_id' )` in `layout_widgets.php` to trace the program and find out about the value of that. we should check the trend of the program by the means of `var_dump ( '$sContStatusSlug' )` command. By tracing the program we will find that there is a line which `elseif ( 'ces-completed' == $sContStatusSlug )` when we check the `slug` in `Enumeration` we will find that it has written `ces-complete` instead of `ces-completed`! so the program couldn't execute this line: 
`elseif ( 'ces-completed' == $sContStatusSlug )`

Note: we have specific api for Enumeration and special api for language. You can add more status in status section and add more items to Form1, Form2, Completed by the `Enumeration` tab and then editing `Contest Entry Status`.You have also fill out slug field. If you pay attention to the slug of Form1, Form2, and Completed, you willfind that all of them have ces at the begining, it means that all of them belong to the same table.

Have in your mind that `page_entrydetails.php` is the same as Enumeration. You can find the list in the `Favourit NHL` by the means of this Query `Geko_Wp_Enumeration_Query` which is in the `page_entrydetails.php`.
There is also ajax in this program `geko-jquery-geko_ajax_form` for the ajax part.

Pay attention that in this path in ftp:
`ssh://root@mt2.geekoracle.com//var/www/vhosts/geekoracle.com/productiondev.com/pepsi/wp-content/themes/pepsi/includes/library/Gloc/user` has `meta.php`. this is arbitrary, you can add to DB (to Favourite NHL) by this program. we have also `meta.php` in   
`ssh://root@mt2.geekoracle.com//var/www/vhosts/geekoracle.com/productiondev.com/pepsi/wp-content/themes/pepsi/includes/library/Gloc/page` and also in
`ssh://root@mt2.geekoracle.com//var/www/vhosts/geekoracle.com/productiondev.com/pepsi/wp-content/themes/pepsi/includes/library/Gloc/post` 

so in order to add `suite No` field to the standard wordpress in the address section of the Form1, we can do it by
`ssh://root@mt2.geekoracle.com//var/www/vhosts/geekoracle.com/productiondev.com/pepsi/wp-content/themes/pepsi/includes/library/Gloc/user/location` and `manage.php`


If you pay attention to Gloc in ftp, you will find that there are a regulation for each Entity:
each Entity has three parts:
Entity-Query