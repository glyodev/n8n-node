# Test n8n with NodeJS

## Install

1. Prepare folder

```bash
cd <location-folder>

git clone https://github.com/garycdev/n8n-node

cd n8n-node
```

2. Setup database

    2.1. Create database [mysql (default), postgres or sqlite]
    ```sql
    CREATE DATABASE n8n CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
    ```
    
    2.2. Create user and password with database
    ```sql
    CREATE USER 'n8n'@'localhost' IDENTIFIED BY '<password_user>';
    ```

    2.3. Assign minimal privileges for n8n
    ```sql
    GRANT SELECT, INSERT, UPDATE, DELETE, CREATE, DROP, INDEX, ALTER ON n8n.* TO 'n8n'@'localhost';

    FLUSH PRIVILEGES;
    ```

3. Setup project
```bash
npm install

cp .env.copy .env

# Use vim or nano
vim .env
# or
nano .env
```

4. Edit variables for the project
```bash
N8N_USER_FOLDER=./
N8N_BASIC_AUTH_ACTIVE=true
N8N_BASIC_AUTH_USER=admin
N8N_BASIC_AUTH_PASSWORD=admin123
N8N_ENCRYPTION_KEY=<key_secret>
N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS=true
N8N_PORT=5678

DB_TYPE=mysqldb
DB_MYSQLDB_HOST=127.0.0.1
DB_MYSQLDB_PORT=3306
DB_MYSQLDB_DATABASE=n8n
DB_MYSQLDB_USER=n8n
DB_MYSQLDB_PASSWORD=<password_user>
```

5. Start serve
```bash
npm run start
```

Expected output
```bash
❯ npm run start

> n8n-test@1.0.0 start
> node -r dotenv/config node_modules/n8n/bin/n8n start

Permissions 0777 for n8n settings file .n8n/config are too wide. Changing permissions to 0600..
Initializing n8n process
n8n ready on ::, port 5678
Migrations in progress, please do NOT stop the process.
...

[license SDK] Skipping renewal on init: license cert is not initialized
Version: 1.114.4

Editor is now accessible via:
http://localhost:5678

Press "o" to open in Browser.
```

And create two folders on the project

<img src="images/folders.png" alt="setup" width="150">

6. Open host http://localhost:5678 for configurate Owner Account

> Enter valid email to wait for the activation key

<img src="images/setup.png" alt="setup" width="250">

> Fill customize

<img src="images/custom.png" alt="setup" width="250">

> Validate license forever (valid email)

<img src="images/email.png" alt="setup" width="250">

7. Setup licence with the license send for email

> Check your email and copy the license and click "usage and plan"

<img src="images/license.png" alt="setup" width="250">
<img src="images/check.png" alt="setup" width="350">

> Or Profile > Settings > Usage and plan > Enter activation key

<img src="images/key.png" alt="setup" width="500">

8. Paste license on "Enter activation key"

<img src="images/enter.png" alt="setup" width="400">

9. Check activation

<img src="images/activation.png" alt="setup" width="400">

<br>
<hr>
<br>

Setup finish n8n, now use n8n server.

<hr>
<br>

<b>Dev by:</b> Gary