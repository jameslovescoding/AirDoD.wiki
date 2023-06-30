# Welcome to the AirDoD wiki!

## Purpose of this document:
- help myself remember important things about this project.
- help other people understand how to maintain or modify this project.
- help the recruiter or interviewer know what I have been going through.

## Design of database schema

1. I realized that the database schema is the foundation of the whole backend service. Spending some time to design the database schema is well worth it. I spent a whole day working on the database schema, and the result was very good. I had very few bugs which expedited my development. From what I see from other people, database-related bugs are the hardest and most time-consuming to fix.
2. The table "Users" and "Spots" have more than one relationship. A user can comment on a spot. A user can also own a spot. So, to define two relationships between the two tables/models, I used super many-to-many relationships and alias to help model these relationships. I also find asking the right question critical when searching for answers. 
3. I learned the differences between SQLite and Postgres from the design and deployment of the backend of this project. SQLite runs in the local development environment, while Postgres runs on the remote server in the production environment. I learned how to set up the config and adjust the database schema accordingly, depending on the environment.

## Sequelize migration and seed
1. The dev mode uses SQLite, and the prod mode uses Postgres. When executing migration and seed, adding some modification to sequelize-generated migration and seed is necessary. Please take previous files as examples to avoid errors.
2. The current build command for the web service will undo migration and seed, which means the database will lose its data every time it restarts. Change the build command in Render's setting panel if you don't want this to happen and keep previous data.
3. For the production environment, previous data is valuable, so don't drop the table, use migration to modify the database schema.

## Render service setups

## Some details about APIs

## Things could be improved
