# Install
```
$ apt install ruby ruby-dev nodejs postgresql libpq-dev git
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
```
$ sudo su postgres
psql
psql> CREATE USER some_user WITH PASSWORD 'some_password';
psql> ALTER ROLE some_user SUPERUSER;
psql> \du
psql> \q
exit
```
```
$ cp TheHoneydew/config/database.yml.example TheHoneydew/config/database.yml
$ cp TheHoneydew/config/secrets.yml.example TheHoneydew/config/secrets.yml
``` 
edit config, add your password TheHoneydew/config/database.yml

# Start rails application
```
rails db:create
rails db:migrate
rails db:seed
```

# Start server
```
rails server
```