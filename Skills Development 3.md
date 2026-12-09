# Docker

Installing docker:
```bash
sudo pacman -S docker
```

Add the docker group to the current user:
```bash
sudo usermod -aG docker $(whoami)
```

Start the docker daemon:
```bash
sudo systemctl enable --now docker
```

Build with docker file:
```bash
sudo docker build . -t something # -t means tag or name of the container
```

## Docker Compose

### Why Docker-Compose?
It helps run multiple containers, with one declarative file.

Run the Docker Compose file:
```bash
sudo docker compose up
```

Stop the Running Docker Compose:
```bash
sudo docker compose down
# Remove data if volume attacted in the container
sudo docker compose down -v
```

List the process of the Docker Compose:
```bash
sudo docker compose ps
```

Force docker to rebuild the images before starting:
```bash
sudo docker compose up --build
```


Example:
```d
services:
  mysql:
    image: mysql:8.0 
    container_name: mysql_server
    restart: unless-stopped
    ports:
      - "3306:3306"
    environment:
      MYSQL_ROOT_PASSWORD: root_password
      MYSQL_DATABASE: my_database
      MYSQL_USER: my_user
      MYSQL_PASSWORD: secure_user_password
    volumes:
      - mysql_data:/var/lib/mysql

  phpmyadmin:
    image: phpmyadmin:latest
    container_name: phpmyadmin
    restart: unless-stopped
    depends_on:
      - mysql
    ports:
      - "8080:80"
    environment:
      PMA_HOST: mysql
      PMA_PORT: 3306
      MYSQL_USER: duck
      MYSQL_PASSWORD: duck
      MYSQL_ROOT_PASSWORD: root_password

volumes:
  mysql_data:
```

# CI/CD 
A CI/CD pipeline is an automated workflow that allows software teams to build, test, and release code updates quickly and safely.

