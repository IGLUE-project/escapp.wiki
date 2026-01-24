## Dependencies

* Install [git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
```shell
sudo apt install git-all
```

* Install [node](https://nodejs.org/es/) (24.x.x) with npm.
```shell
curl -sL https://deb.nodesource.com/setup_24.x | sudo -E bash -
sudo apt update
sudo apt -y install nodejs
````

* Install [postgres](https://postgresql.org)  
```shell
sudo apt-get update
sudo apt-get install postgresql postgresql-contrib
````

## External services
* Create a [Sendgrid](https://sendgrid.com) account or set up another SMTP service.


## Download and install Escapp
* Clone this repository:
```shell
git clone http://github.com/IGLUE-project/escapp
cd escapp
```

* Install code dependencies:
```shell
npm install
```

* Create user and database:
```shell
sudo -i -u postgres
psql
create database escapp_prod;
create user loguser with encrypted password 'xxxxxx';
grant all privileges on database escapp_prod to loguser;
\q
exit
```
* Configure environment variables in `.env` file. You can start by copying `.env.example` into `.env`
```shell
cp .env.example .env
```
In the .env file you have to provide the necessary information to configure your Escapp instance. More details about each variable [here](https://github.com/IGLUE-project/escapp/wiki/Environment-variables).

* Create database tables:
```shell
npm run migrate_local
```
* Add the reusable puzzles
```shell
npm run default_reusable_puzzles
```

## Deploy Escapp (production)

* Save SSL certificates in or change the corresponding paths in the .env file:
````
/etc/ssl/private/key.pem
/etc/ssl/certs/cert.pem
/etc/ssl/certs/DigiCertCA.pem
````
* Upload the Privacy policy, Terms of Use, and Cookie policy of your Escapp instance in each language. They can be in pdf or html format.
````
public/cookies/cookies_en.html public/cookies/cookies_en.pdf 
public/terms/terms_en.html public/terms/terms_en.pdf 
public/privacy/privacy_en.html public/privacy/privacy_en.pdf
````
* Set the `NODE_ENV` environment variable to production:
```shell
export NODE_ENV=production
```

* Run the server:

```shell
npm run start_production
```
* [ **Optional** ] Create an admin user:

```shell
npm run create-admin -- --name "Admin" --surname "Admin" --email admin@example.org --password mysupersecretpassword0000
```

* [ **Optional** ] Install the npm package `pm2` and run the server with it:

```shell
sudo npm install -g pm2
sudo npm run start_production_pm2
```

* [ **Optional** ]  Update escapp to the latest version and redeploy

```shell
cd escapp
git pull origin master
npm install
npm run migrate_local
npm run default_reusable_puzzles
sudo pm2 stop 0
sudo npm run start_production_pm2
```


## Development only

If you are exploring Escapp locally, you can add sample users using the following command
* [ **Optional** ] Seed database (only in development):

```shell
npm run seed_local
```

* Run the server in development mode:
```shell
npm run dev
```