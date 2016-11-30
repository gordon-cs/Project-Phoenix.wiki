## Migrations:

The Code-First approach is all about initializing the database; starting off. 

You don't have a database, but you want one. So you write some tight C# code that represents what you want the schema of your database to be like. Entity Framework uses your code to generate a database for you.

This is great! But that is where it stops. If you decide later on (after creating the database using code-first) that, *"Oh! I want to add another table called BOOKS"*, the code-first approach doesn't let you simply update the schema. You will need to :
- Update your tight C# code to reflect the new BOOKS table
- Run Code First Database Initialization again, which will drop your old database, and create a new one.

**Entity Framework Migrations** is a tool that helps you "Migrate" from one database schema to another, without deleting the database.

It does this by storing change lists (called migrations...they should have called them change lists) in your project. These change lists have commands that would alter the database schema. You can then apply theses change lists to the database to make it reflect the schema you want.
 
Example:  
I have a database that I generated using plain-ole code-first. I realize... *oh...I forgot to add another table!* I create a new Migration that documents the creation of the new table. I then apply this Migration to the database. 

## So............why are we using it?:
*Note:* We access the database (views and tables) through the DbSets in the Context class.

The problem is views. 
We would like to use Code-first to create our tables, but there are views in the way.  
The dbSets indicate to EntityFramework that corresponding tables should be made. Entity framework will try to create a table out of every DbSet in the Context class, and there is no way of differentiating between view and table.

Alternative:  
Use a migration to initialize the views using plain sql. The migration gets applied to the database and the views get created. We can then write another migration that creates the tables.
CLEAN.