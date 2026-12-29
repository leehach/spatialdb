# Exercise: SQL Joins


## Part 1 – Querying with table JOINs

This week's exercise will continue using the movie database. Now that you know how to do joins, assume that all answers should include the names of films, people, etc., not just the ID numbers found in the keys.

Several questions use IMDb ratings, which are in the `imdb_rating` table. If you do not have that table, see [Uploading the Movie Database](../upload_moviedb).

Use table aliases to improve the readability of your queries. You can view the Entity-Relationship Diagram (ERD) in DBeaver to understand relationships among the tables.

1. What are the titles of all the films that have a keyword containing the word "lighthouse"? Show the title, release date, and IMDb average rating, from the highest to the lowest rated. List each film only once.
1. What are the actor names, film titles, character names and IMDb ratings for any librarian character in a film with an IMDb average rating of at least 7.5 and at least 10,000 IMDb votes?
1. Which people have directed 40 or more films? Give the director's name and the number of films; sort the results from most to least films.
1. Some people in the database have no acting credits.
    1. Return the `person_id` and name of everyone who does not appear in the `cast_credit` table, using an outer join.
    2. Return the same information without using a join, using `NOT EXISTS` (or `EXCEPT`).
    3. Confirm that these two resultsets are the same.

    **NOTE:** If you use a `FULL JOIN` to compare the resultsets, you may get the error `could not resize shared memory segment`. Run the following line before your query to turn off parallel query processing:

        SET max_parallel_workers_per_gather = 0;

    and run this line afterward to restore the default:

        RESET max_parallel_workers_per_gather;

1. How many actors have played James Bond in the films of the "James Bond Collection", and how many of those films did each one appear in as Bond? Do not count uncredited roles. Sort the results from most to least films, then by name.
1. List the actor name, number of films, and average IMDb rating of those films for any actor who appears in 5 or more films of the "James Bond Collection". Do not count uncredited roles. Sort the results from most to least films, then by name.
1. The `film` table contains a TMDB user rating (`vote_average`), and the `imdb_rating` table contains an IMDb user rating (`average_rating`). Do the two audiences agree about the work of different directors?
    1. Write a query which returns each director's name, number of films, average TMDB rating, and average IMDb rating. Only include films with at least 100 votes on TMDB (`vote_count`) and at least 100 votes on IMDb (`num_votes`), and only include directors with 10 or more such films.
    2. Modify the query to return only those directors for whom the two average ratings differ by more than 0.5 points, in either direction. **HINT:** This will require an additional condition in the `HAVING` clause.

## Part 2 – Entity-Relationship Diagrams

Create ERDs by hand for the following scenarios. Do not submit online. Bring to class to go over.

1. A university has many students and faculty members. The attributes of
    students are student ID, first name, last name and student address. A
    student can take zero, one or many classes. A class must have at least one
    student. Attributes of professors are professor ID, last name and first
    name. A professor teaches zero, one or many classes and a class is taught
    by one professor only. A course may have zero, one or many classes and a
    class comes from one course only. A class is held in one room but a room
    has many classes.

2. A company has a number of employees. The attributes of employees include
    employee ID, Name, address and birth date. The company also has several
    projects. Attributes of a project include project ID, project name and
    start date. Each employee may be assigned to one or more projects, or may
    not be assigned to a project. A project must have at least one employee
    assigned and may have any number of employees assigned. An employee's
    billing rate may vary by project and the company wishes to record the
    applicable billing rate for each employee when assigned to a particular
    project.


