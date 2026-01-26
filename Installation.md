# Escapp Installation and Deployment Guide

This guide walks you through the system requirements, dependencies, installation, configuration, and deployment of **Escapp**, both for production and local development environments.

1. <a href="#requirements">System Requirements</a>
2. <a href="#dependencies">Dependencies</a>
3. <a href="#eservices">External Services</a>
4. <a href="#install">Download and Install Escapp</a>
5. <a href="#database">Database and Environment Setup</a>
6. <a href="#production">Production Deployment</a>
7. <a href="#update">How to update Escapp to the latest version in a production instance</a>
8. <a href="#development">Development Mode</a>

---

## 1. <a name="requirements">System Requirements</a>

Before starting, make sure your system meets the following minimum requirements:

- **Operating system**: Linux (Ubuntu 20.04 or newer recommended)
- **CPU**: 2 cores or more
- **Memory**: At least 4 GB RAM
- **Disk space**: Minimum 10 GB free
- **Network**: Outbound internet access (for npm, external services, etc.)
- **Permissions**: Ability to install system packages and manage services (sudo access)

---

## 2. <a name="dependencies">Dependencies</a>

### 2.1 Git

[git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) is required to clone the Escapp repository.

```shell
sudo apt update
sudo apt install git-all
```

###  2.2 Node.js and npm

Escapp requires [node](https://nodejs.org/es/) 24.x.x (npm is included).

```shell
curl -sL https://deb.nodesource.com/setup_24.x | sudo -E bash -
sudo apt update
sudo apt -y install nodejs
```

Verify the installation:
```shell
node -v
npm -v
```

## 2.3 PostgreSQL

Escapp uses [PostgreSQL](https://postgresql.org) as its database backend.
```shell
sudo apt update
sudo apt install postgresql postgresql-contrib
```

Ensure the PostgreSQL service is running:
```shell
sudo systemctl status postgresql
```

# 3. <a name="eservices">External Services</a>

Escapp requires an email delivery service. You may create a [SendGrid](https://sendgrid.com/) account. Alternatively, you may configure any other SMTP-compatible email service. See "5.2 Environment Configuration" for details.

# 4. <a name="install">Download and Install Escapp</a>

## 4.1 Clone the Repository

```shell
git clone https://github.com/IGLUE-project/escapp
cd escapp
```

## 4.2 Install Node.js Dependencies
```shell
npm install
```

# 5. <a name="database">Database and Environment Setup</a>
## 5.1 Create Database

Log in as the PostgreSQL superuser:
```shell
sudo -i -u postgres
psql
```

Create the database and user:
```sql
CREATE DATABASE escapp_prod;
CREATE USER loguser WITH ENCRYPTED PASSWORD 'xxxxxx';
GRANT ALL PRIVILEGES ON DATABASE escapp_prod TO loguser;
```

Exit PostgreSQL:
```sql
\q
```

Then exit the postgres user:
```shell
exit
```

## 5.2 Environment Configuration

Copy the example environment file:
```shell
cp .env.example .env
```

Edit the .env file and provide the required configuration values (database credentials, SMTP details, URLs, secrets, etc.).

Detailed explanations of each variable are available [here](https://github.com/IGLUE-project/escapp/wiki/Environment-variables).

## 5.3 Initialize the Database

Create the database tables:
```shell
npm run migrate_local
```

Add the default reusable puzzles:
```shell
npm run default_reusable_puzzles
```

# <a name="production">6. Production Deployment</a>
## 6.1 SSL Certificates

Ensure your SSL certificates are available on the server, or update the paths in the .env file accordingly.

Example paths:
```
/etc/ssl/private/key.pem
/etc/ssl/certs/cert.pem
/etc/ssl/certs/DigiCertCA.pem
```

## 6.2 Legal Documents

Upload the Terms of Use, Privacy Policy, and Cookie Policy. Files may be provided in HTML or PDF format. You may provide different files for each supported language.

Example structure:
```
public/cookies/cookies_en.pdf
public/terms/terms_en.pdf
public/privacy/privacy_en.pdf
```

## 6.3 Set Production Environment
```shell
export NODE_ENV=production
```

## 6.4 Start the Server
```shell
npm run start_production
```

## 6.5 (Optional) Create an Admin User
```shell
npm run create-admin -- \
  --name "Admin" \
  --surname "Admin" \
  --email admin@example.org \
  --password mysupersecretpassword0000
```

## 6.6 (Optional) Run with PM2

Install PM2 globally:
```shell
sudo npm install -g pm2
```

Start Escapp using PM2:
```shell
sudo npm run start_production_pm2
```


# 7. <a name="update">How to update Escapp to the latest version in a production instance</a>

To update Escapp to the latest version and redeploy:
```shell
cd escapp
git pull origin master
npm install
npm run migrate_local
npm run default_reusable_puzzles
sudo pm2 stop 0
sudo npm run start_production_pm2 
```

# 8. <a name="development">Development Mode</a>

The following steps are intended only for local development.

## 8.1 (Optional) Seed the Database

Populate the database with sample users and data:
```shell
npm run seed_local
```

## 8.2 Run the Development Server
```shell
npm run dev
```

The application will start in development mode with hot reloading enabled.
