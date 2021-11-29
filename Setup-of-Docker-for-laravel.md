# Welcome to the docker_laravel wiki!

## Docker-compose Setup

### Folder structure
> dockerfiles
>> Setup for composer, nginx and php

> env folder
>> Create mariadb.env file in /env folder with credentials

```
MYSQL_DATABASE=xxxxx
MYSQL_USER=xxxxx
MYSQL_PASSWORD=xxxxx
MYSQL_ROOT_PASSWORD=xxxxx
```

> ini folder
>> The php.ini file for setting up xdebug (php version is 8.0 and xdebug version is 3.0.3)

> nginx folder
>> Setup for nginx

### Utility containers

1. Composer
2. Artisan

## Running containers

There is a help bash script with simplified commands to help you.

Create `src` folder in root directory.
Run following commands:
 
1. `./cube composer new`
2. `./cube composer change`

Now the src folder will be populated with Laravel files.

Edit mysql variables in  /src/.env to match these in the mariadb.env file.

Note: `DB_HOST` will be `mariadb`

3. `./cube start build`

To test you database connection and if credentials are correct in `src/.env`


**Change the DB connection to match mariadb.env**

**ALSO remember to change the DB_HOST=mariadb**

4. `./cube artisan migrate`

### Changes to dockerfiles

If you edit the files in the dockerfiles folder you will need to run `./cube.sh start build`


Pages served to `http://localhost:8000/`

That should be it...
Happy coding.
 


