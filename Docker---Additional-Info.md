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