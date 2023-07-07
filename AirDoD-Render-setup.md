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