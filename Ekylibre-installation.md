## A. Ekylibre & Lexicon

Go to your development repo (example: /home/ksauze/projects/)

Assuming all command like bin/rake or rails are under your ekylibre installation folder (example: /home/ksauze/projects/ekylibre)

``` zsh
# go to your development repo
cd ~/projects/
# Clone the repo
git clone https://github.com/ekylibre/ekylibre.git
# go to the new ekylibre folder
cd ekylibre
# Clean gems and install gems
vim uninstall_gems.sh
#!/usr/bin/env bash

uninstall() {
  list=`gem list --no-versions`
  for gem in $list; do
    gem uninstall $gem -aIx
  done
  gem list
  gem install bundler
}

#rbenv versions --bare
RBENVPATH=`rbenv root`
echo $RBENVPATH
RUBIES=`ls $RBENVPATH/versions`
for ruby in $RUBIES; do
  echo '---------------------------------------'
  echo $ruby
  rbenv local $ruby
  uninstall
done
:wq
chmod +x uninstall_gems.sh
./uninstall_gems.sh
bundle install
# Install yarn packages
 yarn install
# Copy of the necessary configuration files
vim config/database.yml
test:
  adapter: postgis
  encoding: unicode
  database: ekylibre_test
  schema_search_path: public,postgis,lexicon
  host: localhost
  username: ekylibre # change with your DB user if needed
  password: ekylibre # change with your DB password if needed
  postgis_extension: []
development:
  adapter: postgis
  encoding: unicode
  database: ekylibre_development
  schema_search_path: public,postgis,lexicon
  host: localhost
  username: ekylibre # change with your DB user if needed
  password: ekylibre # change with your DB password if needed
  postgis_extension: []
:wq
cp .env.dist .env
# Exit the server and be sure to connect in SSH as the ekylibre user
# The user ekylibre should have been created before
# Add a local GPG key
ssh ekylibre@example.com
gpg --gen-key
```

Edit config/database.yml to set correctly the connection between Ekylibre and your PostgreSQL DB (username and password)

Edit .env to set correctly variables (GPG_EMAIL: EMAIL_USED_TO_GENERATE_THE_KEY previously set)

``` zsh
# Create and migrate the database
bin/rake db:create db:migrate
# Load the reference data from Lexicon
export MINIO_HOST=https://io.ekylibre.tech/
export MINIO_ACCESS_KEY=ekylibre
export MINIO_SECRET_KEY=Gandi2021%
bin/rake lexicon:load
```

## B. Data

### 1. Demo Data

``` zsh
# Go to ekylibre folder
cd ~/projects/ekylibre
# Create a folder for demo data
mkdir db/first_runs
# Grab demo data in this folder
git clone https://github.com/ekylibre/first_run-demo.git db/first_runs
# Launch first run
bin/rake first_run
# Configure your first tenant
echo '127.0.0.1  demo.ekylibre.lan' | sudo tee --append /etc/hosts
```

### 2. Your Data

``` zsh
# Init your farm, example: my-farm
bin/rake tenant:init TENANT=my-farm
# Configure your first tenant
echo '127.0.0.1  my-farm.ekylibre.lan' | sudo tee --append /etc/hosts
```

### 3. Launch !

``` zsh
gem install foreman
foreman s
```

Go to demo.ekylibre.lan:3000 or my-farm.ekylibre.lan:3000
