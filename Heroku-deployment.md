# Deploy to Heroku

## First 

Config and comment the particular lines in the _.env_ and _config/settings/production.py_ files

## Run 
`heroku create --buildpack https://github.com/heroku/heroku-buildpack-python`

`heroku addons:create heroku-postgresql:hobby-dev`
`heroku pg:backups schedule --at '02:00 Europe/Madrid' DATABASE_URL`
`heroku pg:promote DATABASE_URL`

`heroku addons:create heroku-redis:hobby-dev`
`heroku addons:create mailgun`

`heroku config:set DJANGO_ADMIN_URL="$(openssl rand -base64 32)"`
`heroku config:set DJANGO_SECRET_KEY="$(openssl rand -base64 64)"`
`heroku config:set DJANGO_SETTINGS_MODULE='config.settings.production'`
`heroku config:set DJANGO_ALLOWED_HOSTS='.herokuapp.com'`
`heroku config:set PYTHONHASHSEED=random`
`heroku config:set DJANGO_ADMIN_URL=\^somelocation/`

`git push heroku master`
`heroku run python manage.py migrate`
`heroku run python manage.py check --deploy`
`heroku run python manage.py createsuperuser`
`heroku open`