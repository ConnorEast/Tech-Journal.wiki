<!DOCTYPE html><html><head></head><body>
<a href="https://github.com/ConnorEast/Tech-Journal/wiki/SYS%E2%80%90265:-SysADM-&-Net-Services"><< <i>Previous Page</i> </a>
<h2>Commands used</h2>
<table><tr><th>Command</th><th>Reason</th></tr>
<tr><td>mkdir ~/docker</td><td>create a directory to keep Docker files</td></tr>
<tr><td>touch docker-compose.yml</td><td>Create the base docker file</td></tr>
<tr><td>touch nginx.conf</td><td>Create a file that the docker file will call on to run nginx</td></tr>
<tr><td>touch .exe</td><td>create an environmental vairables document so that data is not hard coded into the front facing website</td></tr>
<tr><td>docker-compose down && docker-compose up -d</td><td>Turns off any currnetly running docker file before restarting the the file in the directory you are currently in</td></tr>
<tr><td>netstat -tulpn | grep 8090</td><td></td></tr>
</table>
<br><br>
<h2>Handwritten ".yml"&"nginx.conf"&".env" documents</h2>
<table>
<tr><th><h3>DOCKER-COMPOSE.yml SETUP</h3></th></tr>
<tr><td>
<p>version: "3.3"</p>

<p>services:</p>
<p>  api:</p>
<p>    image: ghcr.io/benbusby/yeetfile:latest</p>
<p>    container_name: yeetfile</p>
<p>    restart: unless-stopped</p>
<p>    ports:</p>
<p>      - 8090:8090</p>
<p>    expose:</p>
<p>      - 8090</p>
<p>    depends_on:</p>
<p>      db:</p>
<p>        condition: service_healthy</p>
<p>    environment:</p>
<p>      - YEETFILE_DEBUG=${YEETFILE_DEBUG}</p>
<p>      - YEETFILE_STORAGE=${YEETFILE_STORAGE}</p>
<p>      - YEETFILE_DEFAULT_USER_STORAGE=${YEETFILE_DEFAULT_USER_STORAGE}</p>
<p>      - YEETFILE_DEFAULT_USER_SEND=${YEETFILE_DEFAULT_USER_SEND}</p>
<p>      - YEETFILE_HOST=${YEETFILE_HOST}</p>
<p>      - YEETFILE_PORT=${YEETFILE_PORT}</p>
<p>      - YEETFILE_DB_USER=${YEETFILE_DB_USER}</p>
<p>      - YEETFILE_DB_PASS=${YEETFILE_DB_PASS}</p>
<p>      - YEETFILE_DB_NAME=${YEETFILE_DB_NAME}</p>
<p>      - YEETFILE_DB_HOST=${YEETFILE_DB_HOST}</p>
<p>    volumes:</p>
<p>       - ./volumes/yeetfile/uploads:/app/uploads</p>

<p>  db:</p>
<p>    image: postgres:16-alpine</p>
<p>    container_name: yeetfile-db</p>
<p>    restart: unless-stopped</p>
<p>    volumes:</p>
<p>      - ./volumes/yeetfile/data:/var/lib/postgresql/data</p>
<p>    environment:</p>
<p>      - POSTGRES_HOST_AUTH_METHOD=${POSTGRES_HOST_AUTH_METHOD}</p>
<p>      - POSTGRES_USER=${YEETFILE_DB_USER}</p>
<p>      - POSTGRES_PASSWORD=${YEETFILE_DB_PASS}</p>
<p>      - POSTGRES_DB=${YEETFILE_DB_NAME}</p>
<p>    expose:</p>
<p>      - "5432"</p>
<p>    healthcheck:</p>
<p>      test: [ "CMD-SHELL", "pg_isready -U $$POSTGRES_USER"]</p>
<p>      interval: 3s</p>
<p>      retries: 5</p>
<p>      timeout: 5s</p>

<p>  nginx:</p>
<p>    image: nginx:latest</p>
<p>    container_name: yeetfile-nginx</p>
<p>    restart: unless-stopped</p>
<p>    ports:</p>
<p>      - "80:80"</p>
<p>    depends_on:</p>
<p>      - api</p>
<p>    volumes:</p>

</td></tr>
<tr><th><h3>NGINX SETUP</h3></th></tr>
<tr><td>
events{}

http {
	server{
		listen 80;
	
		location /{
			proxy_pass http://api:8090;
			proxy_set_header Host $host;
			proxy_set_header X-Real-IP $remote_addr;
			proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
			proxy_set_header X-Forwarded-Proto $scheme;
		
		
		}

	
	}

}



</td></tr>
<tr><th><h3> .ENV file Setup </h3></th></tr>
<tr><td>
YEETFILE_DEBUG=0
YEETFILE_STORAGE=local
YEETFILE_DEFAULT_USER_STORAGE=-1
YEETFILE_DEFAULT_USER_SEND=-1
YEETFILE_HOST=0.0.0.0
YEETFILE_PORT=8090
YEETFILE_DB_USER=postgres
YEETFILE_DB_PASS=postgres
YEETFILE_DB_NAME=yeetfile
YEETFILE_DB_HOST=db
POSTGRES_HOST_AUTH_METHOD=md5
</td></tr>
</table>
<h3>Deliverable 1: Working yeetfile page</h3>
<img src="https://github.com/user-attachments/assets/722fc145-02e8-4390-ab04-07aae6ad5a96">
<h3>Deliverable 2: Working text sending</h3>
<img src="https://github.com/user-attachments/assets/a4294342-d0ef-4cd9-9db4-16093675a981">
<img src="https://github.com/user-attachments/assets/ceb9b9c7-6e1c-4228-b2eb-aec037b9ec24">








</body><html>