# Exercise: SQL SELECT Statements
 
These queries should be run against the movie database. If you have not loaded it yet, see [Uploading the Movie Database](../upload_moviedb). The tables are in the `moviedb` schema, so begin your script with `SET search_path TO moviedb, public;`.

Each query should be run against a single table (i.e, no joins are necessary). All of these questions can be answered using the `film` table.

Your exercise should be submitted as one SQL script file. Use semicolons to terminate SQL statements. Use comments to indicate Question 1, Question 2, etc. You may also find it useful to copy the entire list of questions into the script file, and comment out the question itself.

1. Which films were released in 1927? Show the title and release date, sorted by release date.
1. Return the unique film titles that contain between 1 and 2 text characters inclusive (letters, numbers, punctuation, etc., in a text string). **HINT:** Use the `DISTINCT` keyword and the `length()` function. Do *not* use the `GROUP BY` clause.
1. List the title, original language code, and release date of all films whose original language is Estonian ("et"), Icelandic ("is") or Latvian ("lv"). Sort the results by language code, then by title.
1. Show all the attributes for films with a runtime of exactly 240 minutes.
1. List all the films whose titles have a "u" as the second character, end in either an "o" or an "a", do not start with an "L" or an "M", and do not contain a space.
1. Which films have more than 25,000 votes (`vote_count`)? Show the title and vote count, sorted from the most to the fewest votes.
1. Often we can only half-remember a line. A famous movie tagline is "Just when you thought it was safe to go back in the water". But which film is it from? Because of differences in capitalization and punctuation, you may not be able to search for the string exactly as you remember it. Construct a query that returns the title, release date, and tagline. Is there only one answer?
1. What is the title and release date of the oldest film in the database?
