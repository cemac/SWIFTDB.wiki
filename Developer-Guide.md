:warning: Requires formalising :warning: 
## Setting up the environment

```bash
cd SWIFTDB
source BACKUP/.env
source .env
```
## Running Locally

1. in templates/layout.html.j2 comment out 
```html
<!-- Force HTTPS -->
<script language="JavaScript">
  var loc = window.location.href+'';
  if (loc.indexOf('http://')==0){
    window.location.href = loc.replace('http://','https://');
  }
</script>
```
```html
<!-- Force HTTPS 
<script language="JavaScript">
  var loc = window.location.href+'';
  if (loc.indexOf('http://')==0){
    window.location.href = loc.replace('http://','https://');
  }
</script> -->
```

```
python populatedb.py
python populatearchive.py
python manage.py db upgrade
python manage.py runserver
```



## Running on Heroku
 test in staging area
 ```bash
  cd SWIFTDB2/
  heroku login
  heroku create test-sandbox
  heroku create --remote staging
  git push staging master
  git config heroku.remote staging
  heroku -a constraint-test config:set APP_SETTINGS='config.DevelopmentConfig'
  heroku config:set SECRET_KEY='secret key'
  heroku config:set ADMIN_PWD='password'
  heroku config:set DATABASE_URL=" "
  heroku run -a app-name python populatedb.py
  heroku run -a app-name python populatearchvie.py
  heroku run -a app-name python manage.py db upgrade

  ```
 Refer to [**this**](https://devcenter.heroku.com/articles/multiple-environments) for more information


  **NB** when updating via populatePSQL.py users are not deleted 
  Subsequent:

  ```bash
  heroku login
  git config heroku.remote staging
  git add -A
  git commit -a -m 'commit messgae'
  git push staging develop:master
  heroku run  -a app-name python manage.py db upgrade
  ```
*Adding collaborators on Heroku follow [**these instructions**](https://devcenter.heroku.com/articles/collaborating#add-collaborators)*

## Database updates

```bash
heroku login
git push heroku master
heroku pg:psql
# SQL code
```

## Other


