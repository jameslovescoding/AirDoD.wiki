## Web service setup

We are using Render's web service, with Node runtime, and hosted in Ohio.

### Environment Variables

We need the following environment variables:

* DATABASE_URL = "the internal URL of Postgres"
* JWT_EXPIRES_IN = "the expiration duration for the token in seconds, I use 604800"
* JWT_SECRET = "the secret key for JSON web token"
* NODE_ENV = "production"
* SCHEMA = "airdod_schema"

### Build command

To run database migration and seed at build, use the following build command:

```

npm install &&
npm run build &&
npm run sequelize --prefix backend db:migrate &&
npm run sequelize --prefix backend db:seed:all


```

For production:

```
npm install && 
npm run render-postbuild && 
npm run build && 
npm run sequelize --prefix backend db:migrate && 
npm run sequelize --prefix backend db:seed:all

```

### Start Command

```
npm start
```

### Auto-Deploy 

This one should be set to Yes

## Database service

We are using PostgreSQL version 15, located in Ohio.
 

To access the backend Postgres database, go to render dashboard and enter the database service. Find the PSQL Command in "Info" tab and paste it to the terminal.

### Use the following command to get all lists of schemas.

```
\dn
```

### Use the following command to get all lists of tables within the schema.

```
\dt airdod_schema.*
```

### Use the following command to drop the schema to reset the database.

```
DROP SCHEMA airdod_schema CASCADE;
```

After dropping the schema, you can rebuild the restart the web service.