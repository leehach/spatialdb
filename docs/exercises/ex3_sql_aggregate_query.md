# Exercise: SQL Aggregate Query

These queries should be run against the movie database. The tables are in the `moviedb` schema, so begin your script with `SET search_path TO moviedb, public;`.

Each query should be run against a single table (i.e, no joins are necessary). All of these queries require the use of [aggregate functions](https://www.postgresql.org/docs/current/static/functions-aggregate.html). Most require the use of the `GROUP BY` clause, as well.

Your exercise should be submitted as one SQL script file. Use semicolons to terminate SQL statements. Use comments to indicate Question 1, Question 2, etc. You may also find it useful to copy the entire list of questions into the script file, and comment out the question itself.

1. How long would it take to watch every film in the database, one after another? Give the answer in days. (The `runtime` column is in minutes.)
1. The `film_country` table records the production countries of each film. Show the country codes and number of films produced by each country.
1. Now show only the country producing the most films.
1. The `release` table records releases of different types (premiere, theatrical, digital, etc.), identified by `release_type_id`. How many releases are there of each type, and what is the earliest and latest release date for each type? Sort the results by release type ID.
1. For each year, what is the average runtime of French-language films (original language code "fr")? Sort your results by year.
1. What is the `person_id` and number of films the person appears in for all people who have acted in more than one film? Order the results from most to least films, then by `person_id`. **NOTE:** A person may play more than one role in the same film, which should only count as one film.
1. Which films had more than 500 different people in their crew? Show the `film_id`, the number of people, and the number of crew credits, sorted from the most to the fewest people. **NOTE:** A person may hold more than one job on a film, so you cannot rely on the number of rows in `crew_credit` to answer this question.
1. In what years were films released in more than 30 different original languages?
