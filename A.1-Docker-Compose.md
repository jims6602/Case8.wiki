# Docker Compose   

1. Move to the directory you are working in
```
$ cd /Case8
```

2. Create  docker compose file
```
$ touch docker-compose.yml
$ ls
README.md		docker-compose.yml
```
3. Check the validity of the compose file  
Make sure you are running the right version number. If you get an error this is why. 
```
$ docker-compose config
services:
  database:
    image: redis
  web:
    image: nginx
version: '3.0'
```
4. Run the docker-compose.yml file
```
$ docker-compose up -d
```
5. See the two containers  

```
$ docker ps
$ docker ps
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS               NAMES
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS               NAMES
b3ae31264243        redis               "docker-entrypoint.s…"   13 seconds ago      Up 12 seconds       6379/tcp            case8_database_1
34f2bf21a0ce        nginx               "nginx -g 'daemon of…"   13 seconds ago      Up 12 seconds       80/tcp              case8_web_1
```
6. Stop the two containers  
```
$ docker-compose down
Stopping case8_database_1 ... done
Stopping case8_web_1      ... done
Removing case8_database_1 ... done
Removing case8_web_1      ... done
Removing network case8_default
Removing network case8_default
```

7. See there are no containers running   

```
$ docker ps
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS               NAMES
```