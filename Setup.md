# Setup

## Read this first

- Don't use SQLite if you can. Please, just don't. It is supported, but not recommended. I'm not responsible if you lose any data, including collected stats. You're going to experience HUGE performance issues while using SQLite (ex. once while testing SQLite support I had to wait around 7 seconds for a response). 
- Docker is recommended. No, this app isn't hard to update or anything like that, but it makes the process even easier if you have something like watchtower running already.
- All Spring Boot apps can be set up without application.yml. You can use application.properties, or environment variables, but application.yml is the only documented way as (I think) it's also the easiest to understand.

## application.yml

application.yml is the main and only configuration file of bmonitord. There's an example in this repo [here](https://github.com/bartosz11/bmonitord/blob/v2/src/main/resources/example.application.yml). It contains a decent amount of comments, so you should be able to follow them. If you don't have access to any SMTP server, you can use [Mailgun](https://mailgun.com). You can sign up for an account for free without a credit card. It's enough for basic usage of bmonitord. No one paid me to tell good things about Mailgun, I just use it personally and it's enough for my needs. 

## Docker setup

Example docker run command: <br>
```docker run -d --name bmonitord -v bmonitord:/home/root -p 8080:8080 bartosz11/bmonitord:v2``` <br>
To run it, you'll need to create the bmonitord volume first. You can do that with: <br>
```docker volume create bmonitord``` <br>

App won't start without application.yml file. When it's running in a Docker container, you need to place it in it's volume. So, if your Docker host is running Linux and your volume is called bmonitord, place the config in ``/var/lib/docker/volumes/bmonitord/_data/``. If your host is running Windows and you're using the WSL backend navigate to ``\\wsl$\docker-desktop-data\data\docker\volumes\bmonitord\_data`` in File Explorer and place it here.

## docker-compose setup

There are two example docker-compose files in this repo: [one without PostgreSQL](https://github.com/bartosz11/bmonitord/blob/v2/docker-compose.example.yml) and [one with PostgreSQL](https://github.com/bartosz11/bmonitord/blob/v2/docker-compose.example.postgres.yml).
You still need a config file, after creating volumes and filling it, place it in the same directory as mentioned in section above.

