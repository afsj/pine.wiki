# Repository

`git clone https://github.com/afsj/pine`

# Gems

### Install bundler
Follow the instructions on <http://bundler.io/>

### To install gems
`bundle install`

# Database

### Create database
`$ rake db:create`

### Download dump file from Heroku
`$ heroku pg:backups capture`

``$ curl -o pine_dev.dump `heroku pg:backups pineproject.herokuapp.com```

### Restore to local database
`$  pg_restore --verbose --clean --no-acl --no-owner -h localhost -U myuser -d mydb pine_dev.dump`