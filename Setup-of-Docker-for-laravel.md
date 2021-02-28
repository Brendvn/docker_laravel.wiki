# Welcome to the docker_laravel wiki!

## Docker-compose Setup

### Folder structure
> dockerfiles
>> Contain setup for composer, nginx and php

### env folder
Create mariadb.env file in /env folder with credentials

### ini folder
Contains php.ini file for setting up xdebug (php version is 8.0 and xdebug version is 3.0.3)

### nginx folder
Contains setup for nginx

### Utility container

1. Composer
2. Artisan

## Running containers

There is a help bash script with simplified commands to help you.

Create `src` folder in root directory.
Run following commands:
 
1. `./cube.sh composer new`
2. `./cube.sh composer change`

Now the src folder will be populated with Laravel files.
Edit mysql variables in  /src/.env to match these in the mariadb.env file.
Note: `DB_HOST` will be `mariadb`

3. `./cube.sh start build`

To test you database connection and if credentials are correct in `src/.env`

4. `./cube.sh artisan migrate`

That should be it...
Happy coding.
 


