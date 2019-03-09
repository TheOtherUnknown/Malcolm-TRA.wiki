Malcolm's trivia module requires a MySQL/MariaDB backend in which to store the question data. This replaces the sqlite backend which had issues with database locks and general security issues. 

Currently, pulling from a database on localhost only is supported. (Powerusers: see the `trivia.rb` file if you'd like to take on the responsibility of having the database elsewhere.)

To configure this database, some setup is needed. This will eventually be done with a setup script. 