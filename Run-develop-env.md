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

#### Create master-key
```
$ echo '586f9a7191d8f27a2b691a5f685311a2' > config/master.key
``` 
change `login` & `password` in this file `config/database.yml`

# Start application
#### Create database, run database migration and add initial data to database after creation
```sh
rails db:create
rails db:migrate
rails db:seed
```

#### Run developer server
```sh
rails server
```