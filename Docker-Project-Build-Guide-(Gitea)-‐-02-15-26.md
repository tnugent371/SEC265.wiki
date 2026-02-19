For my project I setup a gitea environment, basically an open source git service, with a postgreSQL database.

From here, I assume you have Docker installed, are using a Linux system, and have basic connectivity.


First, make a directory for this to live.


`mkdir ~/gitea-stack`
`cd ~/gitea-stack`


Then, make your docker.compose.yml file:

`vi docker.compose.yml`



```services:
  db:
    image: postgres:16 # Just a specific version of postgres
    container_name: gitea-db # Giving it a name so it's easier to manage
    restart: always
    environment:
      - POSTGRES_USER=trevor.nugent
      - POSTGRES_PASSWWORD=obviouslySuperSecure123
      - POSTGRES_DB=gitea
    volumes: # Sets a permanent volume that won't change even if postgres has a version update, is restarted, etc.
      - gitea_db:/var/lib/postgresql/data
    networks:
      - gitea_net # Puts it under the same network as gitea so they can communicate

  gitea:
    image: gitea/gitea:latest
    container_name: gitea-app
    restart: always
    depends_on:
      - db # Makes gitea watch postgres as a dependancy it requires
    ports:
      - "3000:3000"
      - "2222:22"
    environment:
      - GITEA__database__DB_TYPE=postgres
      - GITEA__database__HOST=db:5432
      - GITEA__database__NAME=gitea
      - GITEA__database__USER=trevor.nugent
      - GITEA__database__PASSWD=obviouslySuperSecure123
    volumes:
      - gitea_data:/data
    networks:
      - gitea_net

volumes:
  gitea_db:
  gitea_data:

networks:
  gitea_net:
```





(docker-compose.yml file based on the one here: https://docs.gitea.com/installation/install-with-docker#postgresql-database with a few uneeded portions removed and my own username/password used.  Note: This is not my actual password, nice try)

Then, run


`ufw allow 3000`
`ufw allow 5432`


And finally


`docker compose up -d`


From there, connect to the web app at your-ip:3000, select postgres for your db, and input your username and password, and select install.

Then... You're done!

That's it.
