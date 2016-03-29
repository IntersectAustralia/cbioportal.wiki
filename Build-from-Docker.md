To learn more on Docker, kindly refer to the [Docker Introduction] (https://github.com/cBioPortal/cbioportal/wiki/Docker-Introduction) wiki page.

### Step 1 | Install Docker

First, make sure that you have the latest version of Docker installed on your machine.    
[Get latest Docker version](https://www.docker.com)

### Step 2 | Database Setup

#### Option 1 | Setup a Docker MySQL instance

Coming soon...

#### Option 2 | Setup your own MySQL instance

#### A. Setup a Docker Network

Because MySQL and cBioPortal are running on separate containers, there needs to be a method for linking them. Using Docker's --link flag tends to be fragile since it will break if the MySQL container is restarted. We can get around this by using Docker's network options.

```bash
docker network create cbio-net
```

#### B. Start a MySQL docker container:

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

#### C. Import Seed DB

```bash
docker exec -it cbioDB /bin/bash
```

gunzip cbioportal-seed.sql.gz

```bash
mysql --user=cbio --password=P@ssword1 cbioportal  < /cbioDB/cbioportal-seed.sql
```

[MySQL Docker Hub] (https://hub.docker.com/_/mysql/)    
[MySQL Docker Github] (https://github.com/docker-library/docs/tree/master/mysql)

### Step 3 | Prepare Configuration files

Coming soon...

### Step 4 | Run docker container

Coming soon...

## Docker Container Maintenance

Coming soon...