# New user **deploy**
Use the `adduser` command to add a new user to your system
```
$ sudo adduser deploy
```
Use the `usermod` command to add the user to the sudo group.
```
$ sudo usermod -aG sudo username
```
# Install dependencies
### postgresql
```
$ sudo apt install postgresql libpq-dev
```
### create assets
```
$ sudo apt install nodejs
```
### build nokogiri
```
$ sudo apt install libxslt-dev libxml2-dev
```
### compile ruby
```
$ sudo apt install libssl-dev libreadline-dev zlib1g-dev git build-essential
```
### nginx
```
$ sudo apt install nginx
```

# Install ruby & bundler
```
$ git clone https://github.com/rbenv/rbenv.git ~/.rbenv
$ cd ~/.rbenv && src/configure && make -C src
$ echo 'PATH="$HOME/.rbenv/bin:$HOME/.rbenv/shims:$PATH"' >> ~/.bashrc
$ mkdir -p "$(rbenv root)"/plugins
$ git clone https://github.com/rbenv/ruby-build.git "$(rbenv root)"/plugins/ruby-build
$ rbenv install 2.5.1
$ rbenv global 2.5.1
```

```
$ gem install bundler
```
# Start up Database
```
sudo su postgres
psql
psql> CREATE USER deploy WITH PASSWORD 'some_password';
psql> ALTER ROLE deploy SUPERUSER;
psql> \du
psql> \q
exit
```
# Nginx

```
sudo nano /etc/nginx/sites-available/default
```
# Configure Systemd
```
$ sudo cp ~/TheHoneydew/config/aiskru.service /etc/systemd/system/aiskru.service
$ sudo systemctl daemon-reload
$ sudo systemctl start aiskru.service
```
### Allow the user to restart the service without entering a password
```
$ sudo nano /etc/sudoers
```
Add text `%deploy ALL=NOPASSWD: /bin/systemctl restart aiskru.service`


# Mina
```
$ mina setup
$ mina deploy
```
