# Ubuntu 22.10

This process is for Ubuntu 22.10.

Please don't use Windows, you are just hurting yourself. And if you are using MacOS, you are on your own.

## A. Rbenv & Ruby

1. Git / Curl / Zsh

``` zsh
# Base packages needed
sudo apt install git curl zsh
```

2. User creation
```zsh
useradd ekylibre -md /srv/http/ekylibre -s /bin/zsh
```

3. Rbenv && Ruby-build

``` zsh
# set recommended zsh options during the first login, then install "Oh My Zsh".
su - ekylibre
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"

git clone https://github.com/rbenv/rbenv.git ~/.rbenv
git clone https://github.com/rbenv/ruby-build.git ~/.rbenv/plugins/ruby-build
echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.zshrc
echo 'eval "$(rbenv init -)"' >> ~/.zshrc
exit
```

4. Apply changes in your .zshrc

``` zsh
source ~/.zshrc
```

5. Ruby dependencies

``` zsh
sudo apt install build-essential libreadline-dev libssl-dev zlib1g-dev redis-server libyaml-dev libgpgme-dev
```

``` zsh
rbenv install 2.6.6
```

Then close and reopen your terminal and

``` zsh
rbenv global 2.6.6
rbenv rehash
gem install bundler:1.17.3
```

## B. Node.js

1. NVM

``` zsh
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.3/install.sh | bash
```

If it does not work

``` zsh
export NVM_DIR="$([ -z "${XDG_CONFIG_HOME-}" ] && printf %s "${HOME}/.nvm" || printf %s "${XDG_CONFIG_HOME}/nvm")"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh" # This loads nvm
```

Then you can run

``` zsh
nvm install 14.21.2
nvm alias default 14.21.2
```

2. YARN

``` zsh
npm i -g yarn
```

## C. Postgresql

1. Install postgresql/postgis/contrib

``` zsh
sudo apt install postgresql postgis postgresql-contrib
```

2. Configure Postgres

``` zsh
su - postgres
createuser -d -P -s ekylibre
echo "ALTER USER ekylibre SUPERUSER;" | psql
# set 'ekylibre' as password or remember it for database.yml configuration
```

Edit pg_hba.conf to use md5 password authentication instead of peer authentication for unix sockets

If you don't have vim, install it 
```
sudo apt install vim
```
You can also install pluma if you prefer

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

``` zsh
sudo curl https://www.pgadmin.org/static/packages_pgadmin_org.pub | sudo apt-key add
sudo sh -c 'echo "deb https://ftp.postgresql.org/pub/pgadmin/pgadmin4/apt/$(lsb_release -cs) pgadmin4 main" > /etc/apt/sources.list.d/pgadmin4.list && apt update'
sudo apt install pgadmin4 pgadmin4-desktop
```

## D. Proj

1. Check your version of PROJ

``` zsh
dpkg -l | grep proj
```

2. If the version is greater (>) than 5.2.0 then download `proj.tar.gz`


``` zsh
wget --content-disposition "https://drive.google.com/u/0/uc?id=16F3NzqhNHnZ6tzlO39CPhpoUYXz0dVf1&export=download"
tar -xvf proj.tar.gz
```

- Create a new directory (be careful to the path of the file)

``` bash
sudo mkdir -p /opt/proj/share
```

- Then move the extracted proj file into the new repo

``` zsh
sudo mv proj /opt/proj/share
```

## E. Java & Redis

1. Install dependencies

``` zsh
sudo add-apt-repository ppa:rock-core/qt4
sudo apt-get update
sudo apt-get install libqtcore4
sudo apt install imagemagick graphicsmagick libproj-dev libgeos-dev libffi-dev libgeos++-dev openjdk-8-jdk libqtwebkit-dev libicu-dev libpq-dev tesseract-ocr pdftk python2
```

2.  Add JAVA_HOME in your .zshrc && .profile

``` zsh
echo 'export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64' >> ~/.zshrc
echo 'export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64' >> ~/.profile
source ~/.zshrc
source ~/.profile
```

Go to [[Ekylibre installation]]
