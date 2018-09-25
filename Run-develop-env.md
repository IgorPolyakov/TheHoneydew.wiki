# Install dependency
```sh
$ apt install ruby ruby-dev nodejs postgresql libpq-dev libxml2-dev libxslt-dev git
$ gem install bundle
```
# Start up Database
#### Create database user 
```sh
$ sudo su postgres
psql
psql> CREATE USER some_user WITH PASSWORD 'some_password';
psql> ALTER ROLE some_user SUPERUSER;
psql> \du
psql> \q
exit
```

# Clone repository
```sh
$ git clone https://github.com/IgorPolyakov/TheHoneydew
$ cd TheHoneydew
```

# Setup ENV
```sh
$ bundle install
```

#### Create masterkey
```
$ touch config/master.key
``` 
**EDIT** this config, add your password `config/database.yml`, and set master password to `master.key`

# Start application
#### Create db & add migration
```sh
rails db:create
rails db:migrate
rails db:seed
```

#### Run developer server
```sh
rails server
```