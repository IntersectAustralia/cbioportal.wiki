To learn more on Docker, kindly refer to the [Docker Introduction] (https://github.com/cBioPortal/cbioportal/wiki/Docker-Introduction) wiki page.

### Step 1 | Install Docker

First, make sure that you have the latest version of Docker installed on your machine.    
[Get latest Docker version](https://www.docker.com)

### Step 2 | Database Setup

#### Option 1 | Setup a Docker MySQL instance

##### A. Setup a Docker Network

Because MySQL and cBioPortal are running on separate containers, Docker needs to know how to link them. Using Docker's legacy --link flag tends to be fragile since it will break if the MySQL container is restarted. We can get around this by using the newer ‘Docker networks’ feature.

```bash
docker network create cbio-net
```

##### B. Start a MySQL docker container:

```bash
docker run -d --name "cbioDB" \
	--restart=always \
	--net=cbio-net \
	-p 8306:3306 \
	-e MYSQL_ROOT_PASSWORD=P@ssword1 \
	-e MYSQL_USER=cbio \
	-e MYSQL_PASSWORD=P@ssword1 \
	-e MYSQL_DATABASE=cbioportal \
	-v /seed/DB/path:/cbioDB \
	mysql
```

##### C. Import Seed DB

Connect to the running docker container

```bash
docker exec -it cbioDB /bin/bash
```

Once inside the docker container run

```bash
gunzip cbioportal-seed.sql.gz
mysql --user=cbio --password=P@ssword1 cbioportal  < /cbioDB/cbioportal-seed.sql
```

[MySQL Docker Hub] (https://hub.docker.com/_/mysql/)    
[MySQL Docker Github] (https://github.com/docker-library/docs/tree/master/mysql)

#### Option 2 | Setup a MySQL instance running on a host

Coming soon...

### Step 3 | Prepare Configuration files

Coming soon...

### Step 4 | Run docker container

Coming soon...

## Docker Container Maintenance

Coming soon...