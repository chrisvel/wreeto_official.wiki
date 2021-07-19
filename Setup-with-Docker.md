The easiest way to get started *now* is to use `docker-compose` and simply execute:

For running the latest version (might be unstable) use `image: chrisvel/wreeto:master`. Instead use the latest stable version as (example) `image: chrisvel/wreeto:version-`.

```
docker-compose up
```

If you decide to just copy the `docker-compose.yml` file in order to deploy it locally, you'll also need to create `.env` (instructions in 4.1) and `docker-entrypoint.sh`. Make sure to add execute permissions to it `sudo chmod +x docker-entrypoint.sh`. 

In order to initialize the database and load the default account, you'll need to run: 

```
docker-compose run app bundle exec rake db:drop db:migrate db:setup
``` 
