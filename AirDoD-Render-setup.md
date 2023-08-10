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

To access the backend Postgres database, go to render dashboard and enter the database service. Find the PSQL Command in "Info" tab and paste it to the terminal.

Use the following command to get all lists of schemas.

```
\dn
```

Use the following command to get all lists of tables within the schema.

```
\dt airdod_schema.*
```

Use the following command to drop the schema to reset the database.

```
DROP SCHEMA airdod_schema CASCADE;
```

After dropping the schema, you can rebuild the restart the web service.