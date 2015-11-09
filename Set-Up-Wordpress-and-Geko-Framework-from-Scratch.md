The following will outline how to set up a Wordpress installation and theme from scratch using the Geko Core Plugin. You will need an FTP client, as well as a terminal, such as puTTy.

**1. Uncompress Wordpress**

First you will need a compressed copy of Wordpress. This example will be working with a .tar.gz, which can be acquired [Wordpress's website](http://en-ca.wordpress.org/download/). Save it to the directory you wish you unpack it on, then unpack it in terminal with the following command:

`tar -zxvf wordpress-3.9.1-en_CA.tar.gz`


**2. Rename Wordpress and Change Ownership**

Next you will want to rename your uncompressed _wordpress_ directory to whatever you want your project to be called. For this example, we'll call it 'scratch':

`mv wordpress scratch`

At this point, you should change the ownership of your newly created directory:

`chown -R user:psaserv scratch`


**3. Clone Geko from GitHub**

Now, you need to clone the Geko Core Plugin from GitHub. Execute the following command from your new directory (_scratch_):

`git clone https://github.com/jdesamero/Geko.git`

The new directory the clone creates (_Geko_) will become your _wp-content_ folder. To make this change, first you must rename the existing _wp-content_ folder to something else: `mv wp-content wp-content-old`. Then, you can rename _Geko_ to _wp-content_: `mv Geko wp-admin`


***

_The next steps are most easily executed using an FTP client._

**4. Copy files from wp_content_old to wp_content**

You will now need to copy some files and folders from _wp-content-old_ to _wp-content_. First copy all sub-folders and files from _languages_. You can also copy all sub-folders and files of _plugins_ and _themes_ over into their respective folders.


**5. Create a .gitignore**

You can now create a _.gitignore_ file for your Wordpress site. Return to your terminal, and run the following command from _wp-content_: `git commit -m '<Testing only'`

This will list the files and directories that have been added to your directory. Copy this list from your terminal and create a _.gitignore_ file in _wp-content_, then paste the list. Be sure to add an asterisk(*) after any item that ends with a forward slash(/). Also be sure to remove the hashes(#) and tabbing.


**6. Set up Database and wp-config**

Next, you can set up your database and _wp-config.php_ file. Open your database software of choice (we're using Navicat). Connect to your server and create a new database. Once this is done, be sure to grant full privileges to the user you will use in the _wp_config.php_ file.

_In Navicat, this is done by clicking 'User' on the menu bar, then right clicking the user and selecting 'Edit'. From here, click 'Add Privilege' above the list of existing privileges. This will open a window in which you can select your newly created database and check off all permissions. Be sure to save._

Next, in your browser, navigate to your _domain.com_/scratch/wp-admin/install.php. Follow the steps and input your database name (the one you just created), your username (the one you just granted privileges to), and the password that corresponds to the username. Leave 'Database Host' as 'localhost'. Changing 'Table Prefix' is optional - 'wp_' is a standard Wordpress prefix. 

Complete the rest of the install, inputting whatever values you want for your site. When finished, you should be taken to Wordpress's dashboard. The only thing you are required to do here is go to Plugins and activate the Geek Oracle Core Plugin.


