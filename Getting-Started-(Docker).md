## Initial Setup
This is a step by step guide for running the Tapestry local development environment using Docker.
#### File Structure and Docker
 1. Make a new folder on your local machine. This can be called anything, but will map to the `plugins` folder in your docker container, so I'll refer to it as `plugins`.
 2. Clone the `tapestry-wp` repository into the currently empty plugins directory. Path should look like:

    ```
    - /plugins
    | - /tapestry-wp
    ```
 3. Download and install [Docker](https://docs.docker.com/get-docker/) for your OS.
 4. Inside the `tapestry-wp/docker` directory, copy `wp-config-sample.php` and rename the copy as `wp-config.php`. Follow the instructions in this file on lines 43-45 to generate the necessary secret keys.
 5. Navigate to `plugins/tapestry-wp/docker` and start the stack with `docker-compose up`. The first build process should take a while (~5 min) but following builds will be quicker. You'll know that the build process is complete when the output becomes colored (after the build is complete, the containers all output to the same console)
 6. Open `localhost:8000` in your browser. You should be greeted with a WordPress setup page.
 7. Follow the WordPress setup instructions with a simple, memorable username and password. I use `root` and `root`.
 8. Go to Settings > Permalinks in the Admin Dashboard. Change the permalinks the use Post-Name rather than the default. This is required for Tapestry's API calls.
 9. Go to Plugins on the Admin Dashboard and Activate Tapestry. You can now create Tapestries from the Admin dashboard.

 #### Plugins
We use a number of WordPress plugins to extend functionality of the Tapestry app. Because of Docker's bind-mount permissions being wonky, we'll have to manually install these to our plugins folder by downloading and unzipping files into the directory we made above (where `tapestry-wp` currently lives)
 1. WordPress by default installs two plugins: Hello Dolly and Akismet Anti-Spam. We can ignore these.
 2. H5P is a publicly available plugin, and can be downloaded on the WordPress site [here](https://wordpress.org/plugins/h5p/). Unzip the folder and place it into the `plugins` directory.
 3. Both Gravity Forms and Gravity Forms Image Choices zip files can be found in the pinned post on #dev slack channel. Same with H5P, unzip and place the plugin folders in the `plugin` directory. 
 When all plugins are installed and the WordPress container has been run, our `plugins` folder should look like:

    ```
    - /plugins
    | - /akismet
    | - /gf-image-choices
    | - /gravityforms
    | - /h5p
    | - /tapestry-wp
    | - hello.php
    | - index.php
    ```
If this is the case, you're ready to start developing Tapestry!

 #### Getting External Links to Work
It's strongly recommended you complete this to get link previews working for the "External Link" content type. To do this, you will need to get an API key for LinkPreview and set a config variable first by following these instructions:

1. Navigate to linkpreview.net and sign up to get an API Key
1. Once logged in, press "Generate new access key" on the top right corner and copy the key
1. In this directory (vue), make a copy of the config-sample.js file and rename it to config.js (if it doesn't exist yet)
1. Open the config.js file and paste the API key as the value of the LINK_PREVIEW_API_KEY variable

If you complete these steps before running npm run build, you will have link previews working

 #### Checking the WordPress Debug File
1. In VS Code, click the Docker tab at the left side of the window. Under the "CONTAINERS" header, right-click "docker_wordpress" and select "attach shell" from the dropdown menu.
2. In the Terminal, run `chown www-data:www-data wp-content`. Then, navigate to the `wp-content` directory and type `tail debug.log`.

 ## Docker Usage
Activate these commands from inside the `docker` folder.
If you are using Git Bash on Windows, make sure to prefix all of these commands with `winpty`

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

 ## Cypress and Docker 
After we merge the appropriate PR (#509), Cypress will run in a standalone Docker container and will interact with our app from an external POV. When this is setup, use the following command to run the Cypress test suite:

 `docker exec e2e cypress run --headless -b chrome`

There also may come a time when we wish to run the Cypress graphical test runner. This is a mildly complicated process because the app is running on Linux inside of its container and that Linux instance does not have direct access to the program (display server) that renders information on your host machine's screen. The following instructions are for Windows, but the same principal could be adapted for OSX, albeit you will need a different X server application. There is more background information on the whole interaction [here](https://gist.github.com/x-yuri/645258bc55023ed0392d4b2559113121).

Steps for Windows:
 1. Download an X server. I used [VcXsrv](https://sourceforge.net/projects/vcxsrv/). When you download and install, launch `Xlaunch.exe` to configure the application. Follow the setup instructions [here](https://dev.to/darksmile92/run-gui-app-in-linux-docker-container-on-windows-host-4kde)
 2. Ensure the `e2e` container is using the host networking in order to easily communicate with the X server. Check that the line `network_mode: host` is in the `docker-compose` file. 
 3. Add the `DISPLAY=host.docker.internal:0.0` env variable to the `e2e` container in the `docker-compose` file. There is already an environment variable being passed to the container in the form of the `baseUrl`. Add the word `DISPLAY` on a line under it, so the file ends up having:
```
e2e:
    environment:
      - CYPRESS_baseUrl=http://localhost:8000
      - DISPLAY=host.docker.internal:0.0
    network_mode: host
```
I do not recommend committing the docker-compose file with this line, as it will break Cypress for anyone without an X server running, and will not fail gracefully. 

 4. Run the test-runner with:
   `docker exec e2e cypress open --project /e2e`