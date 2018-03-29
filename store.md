## Requirements

Development requirements:

* npm
* [yarn](https://yarnpkg.com/en/docs/install)
* [Auth0 account](auth0)

Production requirements:

* docker
* [Auth0 account](auth0)

Infrastructure setup & Environment variables:
* [sample Cloudformation setup](https://github.com/ProjectResound/dev-ops/blob/master/cloudformation/README.md)

## Development

1. For authentication to work, you'll need to have the following environment variables set:
```
AUTH0_CLIENT_ID=123
AUTH0_DOMAIN=something.auth0.com
AUTH0_CALLBACK_URL=http://localhost:8000
AUTH0_AUDIENCE=http://localhost:3000/api/v1
```
1. `yarn install`
1. `yarn start`
1. visit localhost:8000
1. tests are run with the usual `yarn test`

## Docker Deployment

### The simplest way to get a demo of this product with the default settings:

1. Download [docker-compose.yml](https://github.com/ProjectResound/store-upload/blob/master/docker/docker-compose.yml)
2. Determine what URL your API is at. For newer versions of Docker for Mac, this will just be localhost. For containers
hosted on docker-machine, the ip would be what `docker-machine ip` prints out. For this example, I just used the ip of my 
docker-machine (192.168.99.100).
3. Run the following commands in the same directory as `docker-compose.yml`
    * `SECRET_KEY_BASE=pantsareok RAILS_ENV=production docker-compose run api rake db:create`
    * `SECRET_KEY_BASE=pantsareok RAILS_ENV=production docker-compose run api rake db:migrate`
    * `AUTH0_CLIENT_ID=somegibberish AUTH0_DOMAIN=yourauthaccount.auth0.com AUTH0_CALLBACK_URL=http://localhost/ AUTH0_AUDIENCE=http://localhost:3000/api/v1 SECRET_KEY_BASE=pantsareok RAILS_ENV=production docker-compose up`
4. The last command above will launch a container for the api, a container for the default postgres database (as well
as the required migrations), a container for background workers, a container for Redis, and the Resound: Store + Manage
container, which is what is visible when visiting your docker host in the browser.
5. To look at what's going on in the background workers queue, resque-web is by default accessible from:
    `http://[API_URL or localhost]:3000/resque`