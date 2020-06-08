This is a step-by-step guide on installing a local dev environment on a Mac OS machine for working on Tapestry. If you have a non-Mac O/S, please adjust your installation (e.g. WAMP or LAMP instead of MAMP or install piece by piece, etc.)

> Here I am using MAMP v5.5 and Wordpress v.5.2.2.

## MAMP and Wordpress

1. Install MAMP (from [here](https://www.mamp.info/en/downloads/))
2. In the installer, make sure to select MAMP (**not** MAMP PRO). To do this, press customize at the 'installation type' section of the installer and uncheck MAMP PRO.
3. We need to locally install Wordpress. First, download Wordpress (from [here](https://wordpress.org/download/)).
4. Unzip the Wordpress file to a folder of your choosing. This will be the root folder of your local dev environment.
5. Open MAMP.
6. Go to File > Preferences and set the root folder to your Wordpress folder from earlier.
7. Click on start servers. The MAMP starter website should open in your browser. If it does not, navigate to `‌http://localhost:8888/MAMP/?language=English`.

## Database

8. Now we need to setup the local database. Under the MySQL section of the MAMP website, click on the phpMyAdmin link.
9. In the phpMyAdmin website, click on New on the left sidebar. Put a database name (I put tapestry) and leave the other option the same. Click create. Your new database should appear on the left sidebar. Take note of your database name.
10. Go back to the MAMP website, and take note of the User and Password under the MySQL section.

## Wordpress

11. Now we need to setup Wordpress. Navigate to `localhost:8888`, and follow the steps.
12. When it asks for the database information, put in your database name, user, and password. Leave the other settings the same.
13. Remember the username and password that you made during setup. This will be used to login to the Wordpress dashboard.

## Tapestry

14. Now we need to get Tapestry installed as a plugin. Navigate to your original Wordpress folder then go to `wp-content/plugins`.
15. Clone the tapestry-wp repo into this folder.
16. Go into templates/vue directory in the tapestry plugin folder and follow the instructions in the README file there
17. Go back to the Wordpress site and login to your dashboard. Navigate to Plugins and if Tapestry was installed correctly, it should appear there. Click activate to activate the plugin.
18. In the Wordpress admin dashboard, go to Settings > Permalinks and pick the "postname" option, then save (this is required for now - we may be able to fix it in the future to be more flexible)
19. If everything works correctly, you should see 'Tapestries' as a tab on the sidebar.

Once you're done, you're all set to go!