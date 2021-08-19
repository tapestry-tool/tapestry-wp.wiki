Docker can be used to encapsulate and simplify our dependency structure and speed up the process of running the WordPress instance. It is theoretically suitable for both development and production environments.

## ⚠️ Important Notes on using Docker ⚠️

***Note on Docker: By default, Docker containers only accepts internet traffic from the host machine.*** This means any LAN devices cannot access the tapestry website hosted using Docker without additional setup. This may limit your ability to test tapestry using other devices (mobile devices connected to LAN).

In addition, Docker outputs PHP error logs to `docker.stderr` by default. Meaning you can only view PHP error logs by viewing the docker container logs. **This behaviour is hardcoded by Docker, and it can make debugging the PHP backend tricky as the PHP prints will not be visible.** You can view the docker container logs (and the PHP errors) by doing `docker logs -f [CONTAINER_ID]` while the container is running. Learn more about this workaround [by clicking here](https://carlosguzman.dev/how-to-see-the-error-logs-in-wordpress-with-docker-in-linux/).

## Basic Setup Steps
1. Make sure you have [installed Docker](https://docs.docker.com/get-docker/) for your host system, and cloned the branch of this repository you want to run. **Note**: the following steps assume that your system has a standard version of the **make** command installed, but the provided `Makefile` simply provides convenient aliases to standard shell commands, so these can be easily adapted if you do wish to use **make**.
2. In the root of the repository, run
    ```
    > make init
    ```
    This will start up the required containers, then set up the WP installation with starting data, such as plugins and users.
    Notes:
    - You may see an error related to connecting to the database, which means that the containers were not ready when we tried to install the data. In this case, run `make stop` then follow [these steps.](#setting-container-wait-time)
    - When prompted for your Link Preview Key, enter the value you obtained in the [steps above](#getting-external-links-to-work). The script will create the `.env` file for you.
3. If you completed the previous step successfully, you should have a WP instance running on `localhost`. You can now run the Tapestry app from the `templates/vue` directory (see `make start-app`).
4. When you are finished, make sure to run `make stop` to close the containers. This will also shut down the running node application if it is still running.

## Setting Container Wait-Time
If your machine is low on resources, or you have a lot of containers running, you may find that container start-up takes to long and prevents the install script from executing properly. The simple fix is to increase the amount of time the script waits:
1. Run `make stop` to bring down all containers and processes.
2. Copy the file `bin/config-sample.sh` to `bin/config.sh`.
3. In the file you just created, set the wait time to some bigger number, and try running your command again.

## Managing Data
Most of the site data is stored in the WP mySQL database. This is mounted to a volume
in `docker-compose.yml`. By default, this volume is used for the initial setup and for
all subsequent usage. To clear the data and start from scratch, run `make stop` 
then `make clear-db`. Of course, you'll need to do the WP installation again.

## Checking the WordPress Debug File
1. In VS Code, click the Docker tab at the left side of the window. Under the "CONTAINERS" header, right-click "docker_wordpress" and select "attach shell" from the dropdown menu.
2. In the Terminal, run `chown www-data:www-data wp-content`. Then, navigate to the `wp-content` directory and type `tail debug.log`.

## Docker Commands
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