# Install
```
$ apt install ruby ruby-dev nodejs postgresql libpq-dev libxml2-dev libxslt-dev git
$ gem install bundle
```
# Clone repo
```
$ git clone https://github.com/IgorPolyakov/TheHoneydew
```
# Get up ENV
```
$ cd ~/TheHoneydew
$ bundle install
```
# Start up Database
#### Create database user 
```
$ sudo su postgres
psql
psql> CREATE USER some_user WITH PASSWORD 'some_password';
psql> ALTER ROLE some_user SUPERUSER;
psql> \du
psql> \q
exit
```
#### Copy base config file
```
$ cp TheHoneydew/config/database.yml.example TheHoneydew/config/database.yml
$ cp TheHoneydew/config/secrets.yml.example TheHoneydew/config/secrets.yml
``` 
**EDIT** this config, add your password TheHoneydew/config/database.yml

# Start application
#### Create db & add migration
```
rails db:create
rails db:migrate
rails db:seed
```

#### Run developer server
```
rails server
```