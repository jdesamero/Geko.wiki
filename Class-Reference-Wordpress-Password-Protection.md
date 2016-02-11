[Main](/jdesamero/Geko/wiki) → [[Geko Class Reference]] → [[Class Reference Wordpress Management]]

The Geko Framework includes this handy plugin for keeping your work on a dev environment protected from public access. When someone requests any front-end page, they will be served up a login form before being allowed to view any content. Once successfully logged in, the user will not have to repeat this process again during their session. (Note: This login is separate from Wordpress's `wp-login.php` login)

To use, activate the plugin from the **Plugins** page from the backend of Wordpress (it is included with any Geko deployment).

Once activated, you can configure the plugin from **Settings > Password Protect**. Provide a username and password, and optional message, then click Update Options. Once saved, you will have to login once per session to view any frontend content.

### Geko Password Protect Backend
![Geko Password Protect Backend](http://geekoracle.com/clientview/doc/password-protect-backend.jpg)

### Geko Password Protect Frontend
![Geko Password Protect Frontend](http://geekoracle.com/clientview/doc/password-protect-frontend.jpg)