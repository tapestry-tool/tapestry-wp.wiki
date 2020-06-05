This is a step by step guide for running the Tapestry local development environment using Docker.
### File Structure and Docker
 1. Make a new folder on your local machine. This can be called anything, but will map to the `plugins` folder in your docker container, so I'll refer to it as `plugins`.
 2. Clone the `tapestry-wp` repository into the currently empty plugins directory. Path should look like:

    ```
    - plugins
    | - tapestry-wp
    ```
 3. Download and install [Docker](https://docs.docker.com/get-docker/) for your OS.
 4. Build the required `wp-config.php` file inside `tapestry-wp/docker`. Copy and rename the `wp-config-sample.php` to `wp-config.php`. The only changes that need to be made from the sample is generation of the secret keys. There are instructions to do so in the file.
 5. Navigate to `plugins/tapestry-wp/docker` and start the stack with `docker-compose up`. The first build process should take a while (~5 min) but following builds will be quicker. You'll know that the build process is complete when the output becomes colored (after the build is complete, the containers all output to the same console)
 6. Open `localhost:8000` in your browser. You should be greeted with a WordPress setup page.
 7. Follow the WordPress setup instructions with a simple, memorable username and password. I use `root` and `root`.
 8. Go to Settings > Permalinks in the Admin Dashboard. Change the permalinks the use Post-Name rather than the default. This is required for Tapestry's API calls.
 9. Go to Plugins on the Admin Dashboard and Activate Tapestry. You can now create Tapestries from the Admin dashboard.

 ### Plugins
We use a number of WordPress plugins to extend functionality of the Tapestry app. We'll now need to install those plugins on our local environment.
 1. WordPress comes default with 2 plugins: Akismet Anti-Spam and Hello Dolly greetings. You can remove these on the WordPress dashboard by pressing deactivate, then delete.
 2. H5P can be installed by following the graphical guide on their website [here](https://h5p.org/documentation/setup/wordpress).
 3. Gravity Forms comes as a .zip file, and can be installed on the WordPress admin dashboard by going to Plugins > Add New and pushing the Upload Plugin button at the top. There is a video demonstrating this installation on the Gravity Forms page [here](https://www.gravityforms.com/get-started-with-gravity-forms-first-step/). The Gravity Forms .zip and license key is pinned the #dev Slack channel.
 3. Gravity Forms Image Choices is installed the same way as Gravity Forms. Documentation is [here](https://jetsloth.com/support/gravity-forms-image-choices/getting-started/). Like Gravity Forms, the .zip file and license key is pinned in the #dev Slack channel.