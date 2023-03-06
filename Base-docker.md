# Docker

This guide will show you how to run Ekylibre via docker-compose

## A. Clone Ekylibre & Lexicon-cli Repo

Go to your development repo (could be for example /home/ksauze/projects/)

For ekylibre

``` bash
# go to your development repo
cd ~/projects/
# Clone the repo
git clone https://github.com/ekylibre/ekylibre.git

```

For lexicon-cli

``` bash
cd ~/projects/
# Clone the repo
git clone git@gitlab.com:ekylibre/lexicon/lexicon-cli.git && cd lexicon-cli
# Create the necessary configuration file and the out directory
mkdir out
mv .env.dist .env
```

## B. Set your credentials

For Ekylibre

Go to `cd ~/projects/ekylibre`

Edit `docker/dev/database.sample.yml` to match your DB installation

``` yml
test:
  adapter: postgis
  encoding: unicode
  database: ekylibre_test
  schema_search_path: public,postgis,lexicon
  host: db # the docker alias db host
  username: ekylibre # change with your DB user if needed
  password: ekylibre # change with your DB password if needed
  postgis_extension: []
development:
  adapter: postgis
  encoding: unicode
  database: ekylibre_development
  schema_search_path: public,postgis,lexicon
  host: db # the docker alias db host
  username: ekylibre # change with your DB user if needed
  password: ekylibre # change with your DB password if needed
  postgis_extension: []
```

For Lexicon-cli

Go to `cd ~/projects/lexicon-cli`

Edit `.env` to match your DB installation

``` yml
# Database server configuration
PRODUCTION_DATABASE_USER=ekylibre # change with your DB user if needed
PRODUCTION_DATABASE_PASSWORD=ekylibre # change with your DB password if needed
PRODUCTION_DATABASE_HOST=db # the docker alias db host
PRODUCTION_DATABASE_PORT=5432
PRODUCTION_DATABASE_NAME=ekylibre_development
```

## C. Add lexicon to the container

The current **VERSION** is **4.1.7-light**

``` bash
$ docker-compose run app bash # Run a bash terminal inside your (not up yet) container
$ cd /lexicon-cli # On issue: check that your lexicon-cli is correctly located (~)
$ bin/lexicon remote download VERSION
$ bin/lexicon production load VERSION --no-validate
$ bin/lexicon production enable VERSION
$ docker-compose down && docker-compose up
```

## D. Demo Data

``` bash
# Go to ekylibre folder
cd ~/projects/ekylibre
# Create a folder for demo data
mkdir db/first_runs/demo
# Grab demo data in this folder
git clone git@github.com:ekylibre/first_run-demo.git db/first_runs/demo
# Launch first run
bundle exec rake first_run
```

## E. Launch your first farm !

``` bash
# Go to ekylibre folder
cd ~/projects/ekylibre
foreman s
```

Go to demo.ekylibre.lan:3000

## F. Troubleshootings

### lexicon_cli permission issues

`$ chmod a+w ~/lexicon-cli/`

### ekylibre permission_issues

`$ cd eky`

`$ sudo chown -R ekylibre:ekylibre`

### PG::ConnectBad

Make sure that your database environment variables are correctly setup

`$ docker-compose run app bash`

`$ psql --host=db ekylibre_development # password: password -> should connect you to your db`

If your db doesn’t exist, create it

`$ docker-compose run app bash`

`$ bin/rake db:create`

## Schema PostGis does not exist

```bash
$ docker-compose run app bash
$ psql --host=db ekylibre_development
$ CREATE EXTENSION postgis;
```

If Schema postgis already exists when trying to create it

```bash
$ docker-compose run app bash
$ psql --host=db ekylibre_development
$ CREATE SCHEMA postgis;
$ UPDATE pg_extension SET extrelocatable = TRUE WHERE extname = 'postgis';
$ ALTER EXTENSION postgis SET SCHEMA postgis;
```

### PG::UndefinedTable on server start

Almost there,  just a tiny migration

```bash
$ docker-compose run app bash
$ bin/rake db:migrate
```

### PG::UndefinedFunction: ERROR:  function uuid_generate_v4() does not exist, on migration

You’re closer than ever

```bash
$ docker-compose run app bash
$ psql --host=db ekylibre_development
$ CREATE EXTENSION "uuid-ossp"; // then re-run migration
```
