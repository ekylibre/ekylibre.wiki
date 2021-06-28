


## A. Ekylibre repository & schema

Go to your development repo (could be for example /home/ksauze/projects/)

``` bash
# go to your development repo
cd ~/projects/
# Clone the repo
git clone git@github.com:ekylibre/ekylibre.git
# go to the ekylibre folder created_at
cd ekylibre
# Install gems and yarn packages
bundle install && yarn install
# Copy of the necessary configuration files
cp config/database.yml.sample config/database.yml
cp .env.dist .env
# Add a local GPG key
gpg --gen-key
```

Edit config/database.yml to set correctly the connexion between Ekylibre and your Postgresql DB (username and password)

Edit .env to set correctly variables (GPG_EMAIL: EMAIL_USED_TO_GENERATE_THE_KEY previously set)

``` bash
# Create and migrate the database
bundle exec rake db:create db:migrate
# Configure your first tenant
echo '127.0.0.1  demo.ekylibre.lan' | sudo tee --append /etc/hosts
```

## B. Lexicon schema

``` bash
sudo apt update && sudo apt -y upgrade
# go to your development repo
cd ~/projects/
# Clone the repo
git clone git@gitlab.com:ekylibre/lexicon/lexicon-cli.git && cd lexicon-cli
# Create the necessary configuration file and the out directory
mkdir out
mv .env.dist .env
```

Edit .env to set DB variables (credentials of your DB)

``` yml
# Database server configuration
PRODUCTION_DATABASE_USER=ekylibre # DB user - look at ekylibre/config/database.yml
PRODUCTION_DATABASE_PASSWORD=ekylibre # DB password - look at ekylibre/config/database.yml
PRODUCTION_DATABASE_HOST=127.0.0.1 # DB host - default is 127.0.0.1
PRODUCTION_DATABASE_PORT=5432 # DB port - default is 5432
PRODUCTION_DATABASE_NAME=ekylibre_development # DB name - look at ekylibre/config/database.yml
```

Download and load the lexicon in your DB

``` bash
# Check the available versions
bin/lexicon remote ls
# return for example
> 4.1.6-light
> 4.1.7-light
# Choose and Download the lexicon version in the out folder
bin/lexicon remote download 4.1.7-light
# Load the lexicon in your DB
bin/lexicon production load 4.1.7-light --no-validate
# Enable the lexicon version
bin/lexicon production enable 4.1.7-light
```

## C. Demo Data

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

## D. Launch your first farm !

``` bash
# Go to ekylibre folder
cd ~/projects/ekylibre
foreman s
```

Go to demo.ekylibre.lan:3000
