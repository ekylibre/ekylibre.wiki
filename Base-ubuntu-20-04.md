# Ubuntu 20.04

This process is for Ubuntu 20.04

Please don't use Windows, you are just hurting yourself. And if you are using MacOS, you are on your own.

## A. Rbenv & Ruby

1. Git / Curl

``` bash
# Base packages needed
sudo apt install git curl
```

2. Rbenv && Ruby-build

``` bash
git clone https://github.com/rbenv/rbenv.git ~/.rbenv
git clone https://github.com/rbenv/ruby-build.git ~/.rbenv/plugins/ruby-build
echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bashrc
echo 'eval "$(rbenv init -)"' >> ~/.bashrc
```

3. Apply changes in your .bashrc

``` bash
source ~/.bashrc
```

4. Ruby dependencies

``` bash
sudo apt install git build-essential libreadline-dev libssl-dev zlib1g-dev redis-server
```

``` bash
rbenv install 2.6.6
```

Then close and reopen your terminal and

``` bash
rbenv global 2.6.6
rbenv rehash
gem install bundler
```

## B. Node.js

1. NVM

``` bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.35.3/install.sh | bash
```

If it does not work

``` bash
export NVM_DIR="$([ -z "${XDG_CONFIG_HOME-}" ] && printf %s "${HOME}/.nvm" || printf %s "${XDG_CONFIG_HOME}/nvm")"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh" # This loads nvm
```

Then you can run

``` bash
#nvm install --lts
#> Installing latest LTS version.
#> v14.16.1 is already installed.
## check your version
#> Now using node v14.16.1 (npm v6.14.12).
## set your version as default
#nvm alias default 14.16.1

# In March, 2022, it's apparently better to install an older version:
nvm install 14.17.0
nvm alias default 14.17.0
```

2. YARN

``` bash
npm i -g yarn
```

## C. Postgresql

1. Install postgresql/postgis/contrib

``` bash
sudo apt install postgresql postgis postgresql-contrib
```

2. Configure Postgres

``` bash
sudo -su postgres
createuser -d -P -s ekylibre
echo "ALTER USER ekylibre SUPERUSER;" | psql
# set 'ekylibre' as password or remember it for database.yml configuration
```

Edit pg_hba.conf to use md5 password authentication instead of peer authentication for unix sockets

If you don't have vim, install it 
```
sudo apt install vim
```
You can also install pluma if you prefere

`vim /etc/postgresql/<postgresql-version>/main/pg_hba.conf`

replace

```
local   all             postgres                                peer
```

with

```
local   all             postgres                                md5
```


3. PgAdmin4

``` bash
sudo curl https://www.pgadmin.org/static/packages_pgadmin_org.pub | sudo apt-key add
sudo sh -c 'echo "deb https://ftp.postgresql.org/pub/pgadmin/pgadmin4/apt/$(lsb_release -cs) pgadmin4 main" > /etc/apt/sources.list.d/pgadmin4.list && apt update'
sudo apt install pgadmin4 pgadmin4-desktop
```

## D. Proj

1. Check your version of PROJ

``` bash
dpkg -l | grep proj
```

2. If the version is greater (>) than 5.2.0 then

- Download https://gitlab.com/ekylibre/docker-base-images/-/blob/feature/version-3/ruby/2.6/base/share/proj.tar.gz

- (in case of failure, try this URL: https://drive.google.com/file/d/16F3NzqhNHnZ6tzlO39CPhpoUYXz0dVf1 )

- Extract the content of proj.tar.gz

- Create a new directoy (be careful to the path of the file)

``` bash
sudo mkdir -p /opt/proj/share
```

- Then move the extracted proj file into the new repo

``` bash
sudo mv proj /opt/proj/share
```

## E. Java & Redis

1. Install dependencies

``` bash
sudo add-apt-repository ppa:rock-core/qt4
sudo apt-get update
sudo apt-get install libqtcore4
sudo apt install imagemagick graphicsmagick libproj-dev libgeos-dev libffi-dev libgeos++-dev openjdk-8-jdk libqtwebkit-dev libicu-dev libpq-dev tesseract-ocr pdftk python2
```

2.  Add JAVA_HOME in your .bashrc && .profile

``` bash
echo 'export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64' >> ~/.bashrc
echo 'export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64' >> ~/.profile
source ~/.bashrc
source ~/.profile
```

Go to [[Ekylibre installation]]
