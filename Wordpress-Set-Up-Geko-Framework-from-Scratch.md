[Main](/jdesamero/Geko/wiki) → [Wordpress-based Development](Wordpress-based-Development) → [Installation/Setup](Wordpress-Installation-Setup)

**Prerequisites:**

* SSH terminal access
* `git` command line package installed
* Navicat for managing the MySQL database

The following will outline how to set up a Wordpress installation and theme from scratch using the **Geko Framework**. You will need an FTP client, as well as a terminal, such as puTTy.

Note that this type of setup has a number of uses/advantages:

* when making enhancements to the **Geko Framework** itself, allows developers to push changes via `git` to the [Geko repository](https://github.com/jdesamero/Geko) on [GitHub](https://github.com)
* makes it easy get most up-to-date code via `git pull`

**1. Uncompress Wordpress**

First you will need a compressed copy of Wordpress. This example will be working with a `.tar.gz`, which can be acquired [Wordpress's website](http://en-ca.wordpress.org/download/). Save it to the directory you wish you unpack it on, then unpack it in terminal with the following command:

`tar -zxvf wordpress-3.9.1-en_CA.tar.gz`


**2. Rename Wordpress and Change Ownership**

Next you will want to rename your uncompressed `wordpress` directory to whatever you want your project to be called. For this example, we'll call it `scratch`:

`mv wordpress scratch`

At this point, you should may have to change ownership of your newly created directory:

`chown -R user:group scratch`


**3. Clone Geko from GitHub**

Now, you need to clone the Geko Core Plugin from GitHub. Execute the following command from your new directory (`scratch`):

`git clone https://github.com/jdesamero/Geko.git`

The new directory the clone creates (`Geko`) will become your `wp-content` folder. To make this change, first you must rename the existing `wp-content` folder to something else: `mv wp-content wp-content-old`. Then, you can rename `Geko` to `wp-content`: `mv Geko wp-admin`


**4. Copy files from `wp_content_old` to `wp_content`**

You will now need to copy some files and folders from `wp-content-old` to `wp-content`. First copy all sub-folders and files from `languages`. You can also copy all sub-folders and files of `plugins` and `themes` over into their respective folders.

> **Note:** When moving files around, it may be easier to use an SFTP client rather than the terminal.

**5. Create a `.gitignore` file**

You can now create a `.gitignore` file for your Wordpress site. Return to your terminal, and run the following command from `wp-content`: `git commit -m '<Testing only'`

This will list the files and directories that have been added to your directory. Copy this list from your terminal and create a `.gitignore` file in `wp-content`, then paste the list. Be sure to add an asterisk (`*`) after any item that ends with a forward slash (`/`). Also be sure to remove the hashes (`#`) and tabbing.


**6. Set up Database and `wp-config.php`**

Next, you can set up your database and `wp-config.php` file. Open your database software of choice (we're using Navicat). Connect to your server and create a new database. Once this is done, be sure to grant full privileges to the user you will use in the `wp_config.php` file.

> **Tip:** To set user privileges in Navicat, click "User" on the menu bar, then right clicking the user and selecting "Edit". From here, click "Add Privilege" above the list of existing privileges. This will open a window in which you can select your newly created database and check off all permissions. Be sure to save.

Next, in your browser, navigate to your `[some.domain.com]/scratch/wp-admin/install.php`. Follow the steps and input your database name (the one you just created), your username (the one you just granted privileges to), and the password that corresponds to the username. Leave **Database Host** as `localhost`. Changing **Table Prefix** is optional - `wp_` is a standard Wordpress prefix. 

Complete the rest of the install, inputting whatever values you want for your site. When finished, you should be taken to Wordpress's dashboard. The only thing you are required to do here is go to Plugins and activate the Geek Oracle Core Plugin.

