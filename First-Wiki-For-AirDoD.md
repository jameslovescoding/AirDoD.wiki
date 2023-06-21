# Welcome to the AirDoD wiki!

## Purpose of this document:
- help myself remember important things about this project.
- help other people understand how to maintain or modify this project.
- help the recruiter or interviewer know what I have been going through.

## Design of database schema

1. I realized that the database schema is the foundation of the whole backend service. Spending some time to design the database schema is well worth it. If you get the schema wrong, you will spend much more effort and time fixing it. And changing schema can quickly introduce more bugs into the project, significantly slowing development speed.
2. The table "Users" and "Spots" have more than one relationship. A user can comment on a spot. A user can also own a spot. So, in order to define two relationships between the two tables/models, I used super many-to-many relationships as well as using an alias to help manage.

## Sequelize migration and seed

## Render service setups

## Some details about APIs

## Things could be improved
