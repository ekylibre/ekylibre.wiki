## A. Ekylibre repository & schema

Go to your development repo (example: /home/ksauze/projects/)

Assuming all command like bin/rake or rails s are under your ekylibre installation folder (example: /home/ksauze/projects/ekylibre)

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
bin/rake db:create db:migrate
# Load the reference data from Lexicon
bin/rake lexicon:load
```

## B. Data

### 1. Demo Data

``` bash
# Go to ekylibre folder
cd ~/projects/ekylibre
# Create a folder for demo data
mkdir db/first_runs
# Grab demo data in this folder
git clone git@github.com:ekylibre/first_run-demo.git db/first_runs
# Launch first run
bin/rake first_run
# Configure your first tenant
echo '127.0.0.1  demo.ekylibre.lan' | sudo tee --append /etc/hosts
```

### 2. Your Data

``` bash
# Init your farm, example: my-farm
bin/rake first_run tenant:init TENANT=my-farm
# Configure your first tenant
echo '127.0.0.1  my-farm.ekylibre.lan' | sudo tee --append /etc/hosts
```

### 3. Launch !

``` bash
foreman s
```

Go to demo.ekylibre.lan:3000 or my-farm.ekylibre.lan:3000
