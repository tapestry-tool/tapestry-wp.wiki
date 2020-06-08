## Initial Setup
This is a step by step guide for running the Tapestry local development environment using Docker.
#### File Structure and Docker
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

 #### Plugins
We use a number of WordPress plugins to extend functionality of the Tapestry app. We'll now need to install those plugins on our local environment.
 1. WordPress comes default with 2 plugins: Akismet Anti-Spam and Hello Dolly greetings. You can remove these on the WordPress dashboard by pressing deactivate, then delete.
 2. H5P can be installed by following the graphical guide on their website [here](https://h5p.org/documentation/setup/wordpress).
 3. Gravity Forms comes as a .zip file, and can be installed on the WordPress admin dashboard by going to Plugins > Add New and pushing the Upload Plugin button at the top. There is a video demonstrating this installation on the Gravity Forms page [here](https://www.gravityforms.com/get-started-with-gravity-forms-first-step/). The Gravity Forms .zip and license key is pinned the #dev Slack channel.
 3. Gravity Forms Image Choices is installed the same way as Gravity Forms. Documentation is [here](https://jetsloth.com/support/gravity-forms-image-choices/getting-started/). Like Gravity Forms, the .zip file and license key is pinned in the #dev Slack channel.

 ## Docker Usage
Activate these commands from inside the `docker` folder.

`docker-compose up`
Runs the stack, as defined in the `docker-compose.yml` file. The stack will build, then stream the container output into your terminal. Containers should be taken down with the proper command `docker-compose down` (See below)

`docker-compose up --build`
Rebuilds the container images, then runs the stack. Same execution as running `docker-compose up` for the first time. Try this if you're running into compile issues.

`docker-compose up -d`
Runs the stack in detached mode, aka, no container output. Use on production, or if you don't need to see the output from the containers (you often don't)

`docker-compose down` Tears down the stack and removes the containers. This is the proper way to send the containers a shutdown signal, and should be done every time to avoid unexpected behavior.


`docker ps` Lists all running containers, their status, and their output ports. Useful for checking all 3 containers (wordpress, database and Vue app) are running

`docker ps -a` Lists all containers, running or not, and their statuses. Best for debugging container shutdowns.

`docker rm <container-name>`, where container-name is one of: `wp, db, app`. Removes the built container and forces a rebuild when stack is rebuilt. Sometimes fixes issues beyond what `docker-compose up --build` will. Container names can also be seen in `docker ps`.

`docker rm <container-name> --volumes` Removes the built container and it's associated volumes. Volumes are long-term storage that persist between builds. We're using them to store the database info, and the node_modules. Using this will remove the container and it's volume, allowing for a true fresh start.

`docker exec -it <container-name> bash` Allows you to enter the container's terminal. Great for container-specific debugging, or to see what files are actually being used in the container. 

`docker system prune` Removes all shutdown images and all downloaded images. This will force a reset, including requiring docker to rebuild the images our containers are based on.

`docker system prune --volumes` Removes all shutdown images, all downloaded images and all saved volumes. This is as close as possible to a true reset, and will wipe databases as well as all container info. Best saved for a worst case scenario. 