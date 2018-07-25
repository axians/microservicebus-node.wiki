These instructions is suited for running a bunch of nodes in separate containers.

## Create a docker file
1. Create a file called "Dockerfile" with the following content:
```
FROM node:8
RUN npm install microservicebus-node
COPY entrypoint.sh /
ENTRYPOINT ["/entrypoint.sh"]
```
2. Create a file called "entrypoint.sh" with the following content:
```
#!/bin/sh
echo "$1"

cd node_modules/microservicebus-node
node start -c $1 -n $2
```
when the file is created run: 
```
chmod +x entrypoint.sh
```
3. Create a docker image (I had to set "chmod -R 777 ." on whole folder before this step):
```
docker build -t msb .
```
4. Create your node and generate a code
5. Create a node container:
```
docker run -d --name [NODENAME] msb [CODE] [NODENAME]
# Eg.
docker run -d --name node-00001 msb QQIN643B node-00001
```
6. To stop the container:
```
docker stop node-00001

# Stop all containers:
docker stop $(docker ps -q)
```
7. To start the container:
```
docker start node-00001

# Start all containers:
docker start $(docker ps -a -q)
```
8. To start container i bash:
```
docker run --entrypoint /bin/bash -i -t msb
```

