# New user **deploy**
```sh
$ sudo adduser deploy
```
# Install ruby & bundler
[last ruby by - rbenv](https://github.com/rbenv/rbenv#how-rbenv-hooks-into-your-shell)

```sh
$ gem install bundler
```
# Install dependencies
```
$ sudo apt install postgresql libpq-dev nodejs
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

# Mina 
```
$ mina setup
$ mina deploy
```

# Nginx

/etc/nginx/sites-available/default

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
Add text `%deploy ALL=NOPASSWD: /bin/systemctl start aiskru.service`

