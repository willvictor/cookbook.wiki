# What is the cookbook?

This project ("The cookbook") is a web application for creating, sharing, and rating recipes. At a first approximation, it is a re-write of Chris' original cookbook web app (at nomnomcity.xyz). The goals of creating this cookbook are at least the following:
1. Chris and Will (and a few others) actually do use the current cookbook. We want to nurture the use-case of sharing recipes with our friends.
2. Now that we're no longer roommates, building the cookbook together is a fun project we can collaborate on, and it will help us keep in touch.
3. Chris and Will both want to work on a project outside of work, purely for fun, where we can develop skills that we might not develop as professional software engineers at later stage software firms. These include: (1) working with the newest/bleeding edge technologies from the start of a project (2) owning the entire lifecycle of an app (including building a deployment/testing/ci-cd pipeline).

#What are the core use-cases and features of the cookbook?
1. **Browsing recipes:** Users should come to the cookbook to find recipes. The homepage should be a list of recipes (searchable by various criteria) that provides a small amount of info about each recipe (a title, a rating, a thumbnail, etc.).
2. **Viewing an individual recipe:** users should be able to view an individual recipe and use it to cook. This means the page should be mobile friendly (since many people reference the recipe on their phone while cooking). 
3. **Rating/reviewing recipes:** users should be able to rate/review recipes, and other viewers should be able to read their reviews.
4. **Creating new recipes** users should be able to create new recipes

... TODO... further fill out the core use cases and features

# What is the technical architecture of the cookbook?
The cookbook is built as two npm projects (i.e. two separate folders, each with their own package.json files); one project is for the front end `cookbook-front-end`, and one is for the backend `cookbook-api`. The github repo has just these two folders and a readme at the top level. The cookbook uses a postgres database as a storage layer.
* `cookbook-api` is an express-js server that uses graphql (express-graphql) as an api query language. Thus, it only serves one endpoint, the graphql endpoint.
  * **ORM** the server connects with the database using an ORM called `sequelize`. 
  * **Database migrations** `cookbook-api` contains code for running raw sql scripts to create/update the data model on the database (dbup). Any time you wish to add a new column to a table, or create a table, etc, you should add a new file to the folder `cookbook-api/domain/scripts` with a name like `00X-add-column-to-table.sql`. The scripts are run in alphabetical-order, so be sure to name them with the appropriate prefix. To run the scripts, simple run `npm run dbup` from a command line inside the project. Note that once a script has been run against the database, it will not be run again in the future.
  * **Domain objects for the ORM** `cookbook-api` stores Domain Objects for the sequelize ORM in `domain/models`. Each time you add a new sql script to update the data model, you should also make a corresponding change in the domain object. See the docs at https://sequelize.org/master/manual/ to decide how to appropriately update the models based on your change.
* `cookbook-front-end` is a create-react-app with typescript. The react app uses apollo-client as both a middleware (for querying the graphql api) and an app data store.

... WIP

