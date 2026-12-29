# Uploading the Movie Database

These instructions assume that you have already followed the instructions on this site to [create a PostGIS server in Docker](creating_a_postgis_server_in_docker.md) and have installed DBeaver. However, the instructions should work in DBeaver against any Postgres database. You can also run the SQL script at the command line with `psql` (instructions not given).

1. Download and unzip `moviedb_data.sql` from Canvas. You can unzip the files whereever you want, but remember where.
2. In DBeaver, find the `gis` database in Connections pane. Right-click it and choose Tools -> Execute script.
3. In the Input textbox of the PostgreSQL script dialog hit Browse and navigate to `top50k_schema_moviedb.sql`. Hit OK.
4. Hit the Start button. The upload should take 5-10 minutes.
5. Find the downloaded scripts in Windows Explorer. Click in the location bar and copy the path to the containing folder.
6. Open `imdb.sql` in a text editor. Find line 30, beginning `\cd`. Paste the path you copied onto that line. Unfortunately you have to replace all the backslashes (`\`) in the path with forward slashes {`/`}. If there are spaces in the path, you will have to surround the path with single quotes (`'`). For example, on my laptop after pasting, the line looks like:
        
        \cd 'C:/Users/tug30201/Documents/Teaching/GIS/Spatial Database Design/data/Movie Databases/IMDb'
7. Save and close the file.
8. Again right-click on GIS and choose Tools -> Execute script.
9. In the Input textbox of the PostgreSQL script dialog hit Browse and navigate to `imdb.sql`. Hit OK.
10. Hit the Start button. This upload should take only a few seconds.

