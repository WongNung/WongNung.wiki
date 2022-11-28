This assumes that you had already ran `docker compose up -d --build` from the README.md.

## Shutting down server
To shutdown the server, run this command in the project folder:
```sh
docker compose down
```

## Starting server again
To start the server again after taking down the containers, run this command in the project folder:
```sh
docker compose up -d
```

## Enter the container
If you need to enter the container whatsoever, run this command:
```sh
docker exec -it wongnung-app-1 /bin/bash
```
Most Linux utilities are available in the container, also includes `python` and `vi`.

## Maintain changes to container (while Shutdown-Start)
Use these commands instead:
```sh
docker compose stop  # instead of `down`
docker compose start  # instead of `up`
```
or better:
```sh
docker compose restart
```

## To update application to latest version
Use these commands in the main folder:
```sh
docker compose down
git pull
docker compose up -d --build
```

## To restart the database
**Warning: All data will be deleted!**

Use these commands in the main folder:
```sh
docker compose down
docker compose up -d -V
```