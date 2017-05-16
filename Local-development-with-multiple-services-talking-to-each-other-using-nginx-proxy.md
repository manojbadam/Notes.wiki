
# Purpose
When we have two dependent micro services (API and UI) and we want to run the integration tests together along with reverse-proxy in our local environment (Windows PC or Mac) and validate all the changes before moving to Ethos. we can do this using the nginx-proxy docker image.  Assuming you have two separate repositories, cloned locally on to your machine. For the sake of explanation, I'm taking repository 1 as my API which will be feeding my repository 2 UI application.

# Introduction
We are going to use the "jwilder/nginx-proxy" docker image for orchestrating the services in our local environment. It is an Automated nginx-proxy sets up a container running nginx and docker-gen. docker-gen generates reverse proxy configs for nginx and reloads nginx when application containers are started and stopped by listening to docker.sock events on your local machine.
### Step 1 - Build the application docker images locally
We need to build the docker images of your services locally for both the repositories
```cd /git/myapi
docker build -t myapi .
cd /git/myui
docker build -t myui .
```
### Step 2 - Run the nginx proxy container
Here we are mapping the docker.sock file of host with container. so that docker-gen can listen to the docker daemon events and generate the nginx configs dynamically
```
docker run -d -p 80:80 -v /var/run/docker.sock:/tmp/docker.sock -t jwilder/nginx-proxy
```
### Step 3 - Run the service containers
Start the application containers with additional environment variables with the VIRTUAL_HOST information. 
```
#start the api container, you can pass additional environment variables or start commands
docker run -d -e VIRTUAL_HOST=api.127.0.0.1.xip.io -p 5000:5000 myapi

#start the UI container (assuming UI needs the endpoint of API), you can pass additional environment variables or start commands
docker run -d -p 8000:3000 -e APIURL=http://api.127.0.0.1.xip.io -e VIRTUAL_HOST=ui.127.0.0.1.xip.io myui
```
### Step 4 - Verify the endpoints 
Verify the endpoints if the provided VIRTUAL_HOST is working 
```
# Try to access the below endpoints on browser and check if everything is working fine or not
http://api.127.0.0.1.xip.io/<api_related_endpoints>
Ex - http://api.127.0.0.1.xip.io/health

http://ui.127.0.0.1.xip.io/<ui_related_endpoints>
Ex - http://ui.127.0.0.1.xip.io/v1/index.html
```
If you want to emulate the AWS ELB behavior in your local environment. If you want to add and test your SSL behavior in your local environment, you can add the SSL certificates to the nginx-proxy container.

### Step 1 - Add Certs path to the nginx-proxy docker container
```
#If you have a shared or wildcard cert, which is going to be used for multiple services (myapi_1, myapi_2 etc..) then you can add the crt and key file as 
* shared.crt
* shared.key
docker run -d -p 80:80 -p 443:443 -v $PWD:/etc/nginx/certs -v /var/run/docker.sock:/tmp/docker.sock:ro jwilder/nginx-proxy
 
#If you have a different certificate for each service, you can add the crt and key files as
* api_1.mydomain.com.crt
* api_1.mydomain.com.key
* api_2.mydomain.com.crt
* api_2.mydomain.com.key
docker run -d -p 80:80 -p 443:443 -v $PWD:/etc/nginx/certs -v /var/run/docker.sock:/tmp/docker.sock:ro jwilder/nginx-proxy
```
### Step 2 - Start the service container with additional arguments
#### Case -1 (shared or wildcard certificate)
```
#If you have a shared or wildcard cert, which is going to be used for multiple services (myapi_1, myapi_2 etc..) then you can add the crt and key file as 
* shared.crt
* shared.key
docker run -d -e VIRTUAL_HOST=api.mydomain.com -e CERT_NAME=shared -p 5000:5000 myapi
 
------------------------------------------
Example Nginx configuration (inside the nginx-proxy docker contanier)

server {
	server_name _; # This is just an invalid value which will never trigger on a real hostname.
	listen 80;
	access_log /var/log/nginx/access.log vhost;
	return 503;
}

# api.mydomain.com
upstream api.mydomain.com {
			server 172.17.0.4:5000;
}

server {
	server_name api.mydomain.com;
	listen 80 ;
	access_log /var/log/nginx/access.log vhost;
	return 301 https://$host$request_uri;
}

server {
	server_name api.cloudops.adobe.com;
	listen 443 ssl http2 ;
	access_log /var/log/nginx/access.log vhost;
	ssl_protocols TLSv1 TLSv1.1 TLSv1.2;
	ssl_ciphers '******';
	ssl_prefer_server_ciphers on;
	ssl_session_timeout 5m;
	ssl_session_cache shared:SSL:50m;
	ssl_session_tickets off;
	ssl_certificate /etc/nginx/certs/shared.crt;
	ssl_certificate_key /etc/nginx/certs/shared.key;
	add_header Strict-Transport-Security "max-age=31536000";
	location / {
		proxy_pass http://api.mydomain.com;
	}
}
```
#### Case 2 - different certificates for each endpoints
```
#If you have a different certificate for each service, you can add the crt and key files as
* api_1.mydomain.com.crt
* api_1.mydomain.com.key
* api_2.mydomain.com.crt
* api_2.mydomain.com.key
docker run -d -e VIRTUAL_HOST=api_1.mydomain.com -p 5000:5000 myapi_1
docker run -d -e VIRTUAL_HOST=api_2.mydomain.com -p 6000:6000 myapi_2
 
------------------------------------------
Example Nginx configuration (inside the nginx-proxy docker contanier)



server {
	server_name _; # This is just an invalid value which will never trigger on a real hostname.
	listen 80;
	access_log /var/log/nginx/access.log vhost;
	return 503;
}

# api_1.mydomain.com
upstream api_1.mydomain.com {
			server 172.17.0.4:5000;
}

server {
	server_name api_1.mydomain.com;
	listen 80 ;
	access_log /var/log/nginx/access.log vhost;
	return 301 https://$host$request_uri;
}

server {
	server_name api_1.mydomain.com;
	listen 443 ssl http2 ;
	access_log /var/log/nginx/access.log vhost;
	ssl_protocols TLSv1 TLSv1.1 TLSv1.2;
	ssl_ciphers '****';
	ssl_prefer_server_ciphers on;
	ssl_session_timeout 5m;
	ssl_session_cache shared:SSL:50m;
	ssl_session_tickets off;
	ssl_certificate /etc/nginx/certs/api_1.mydomain.com.crt;
	ssl_certificate_key /etc/nginx/certs/api_1.mydomain.com.key;
	add_header Strict-Transport-Security "max-age=31536000";
	location / {
		proxy_pass http://api_1.mydomain.com;
	}
}
# api_2.mydomain.com
upstream api_2.mydomain.com {
			server 172.17.0.3:6000;
}

server {
	server_name api_2.mydomain.com;
	listen 80 ;
	access_log /var/log/nginx/access.log vhost;
	return 301 https://$host$request_uri;
}

server {
	server_name api_2.mydomain.com;
	listen 443 ssl http2 ;
	access_log /var/log/nginx/access.log vhost;
	ssl_protocols TLSv1 TLSv1.1 TLSv1.2;
	ssl_ciphers '****';
	ssl_prefer_server_ciphers on;
	ssl_session_timeout 5m;
	ssl_session_cache shared:SSL:50m;
	ssl_session_tickets off;
	ssl_certificate /etc/nginx/certs/api_1.mydomain.com.crt;
	ssl_certificate_key /etc/nginx/certs/api_1.mydomain.com.key;
	add_header Strict-Transport-Security "max-age=31536000";
	location / {
		proxy_pass http://api_2.mydomain.com;
	}
}
```
#### Case 3 - If you would like the reverse proxy to connect to your backend using HTTPS instead of HTTP, set VIRTUAL_PROTO=https on the backend container.
```
#If you would like the reverse proxy to connect to your backend using HTTPS instead of HTTP, set VIRTUAL_PROTO=https on the backend container.
docker run -d -e VIRTUAL_HOST=api_1.mydomain.com -e VIRTUAL_PROTO=https -p 5000:5000 myapi
 
-----------------------------------------------
Example Nginx configuration (inside the nginx-proxy docker contanier)
 
server {
	server_name _; # This is just an invalid value which will never trigger on a real hostname.
	listen 80;
	access_log /var/log/nginx/access.log vhost;
	return 503;
}

# api_1.mydomain.com
upstream api_1.mydomain.com {
			server 172.17.0.4:5000;
}

server {
	server_name api_1.mydomain.com;
	listen 80 ;
	access_log /var/log/nginx/access.log vhost;
	return 301 https://$host$request_uri;
}

server {
	server_name api_1.mydomain.com;
	listen 443 ssl http2 ;
	access_log /var/log/nginx/access.log vhost;
	ssl_protocols TLSv1 TLSv1.1 TLSv1.2;
	ssl_ciphers '****';
	ssl_prefer_server_ciphers on;
	ssl_session_timeout 5m;
	ssl_session_cache shared:SSL:50m;
	ssl_session_tickets off;
	ssl_certificate /etc/nginx/certs/api_1.mydomain.com.crt;
	ssl_certificate_key /etc/nginx/certs/api_1.mydomain.com.key;
	add_header Strict-Transport-Security "max-age=31536000";
	location / {
		proxy_pass https://api_1.mydomain.com;
	}
}
```
Flowchart


#### Gotchas
The above mentioned Virtual hosts (*.xip.io) are just for reference. You can use something like (*.mydomain.com) and keep the entries in /etc/hosts for "api.mydomain.com" and "ui.mydomain.com" pointing to 127.0.0.1
Don't use docker-compose to start the service containers, It may or may not be working. There is a known [issue](https://github.com/jwilder/nginx-proxy/issues/502) 

### Reference links
http://jasonwilder.com/blog/2014/03/25/automated-nginx-reverse-proxy-for-docker/
https://github.com/jwilder/nginx-proxy/issues/582
