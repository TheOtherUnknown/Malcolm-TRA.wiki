Malcolm's trivia module requires a Sqlite3 backend in which to store the question data using multiple tables. This approach does not currently scale well to multiple servers.

Currently, the bot requires full permissions to the database file. (Powerusers: see the `trivia_game.rb` file if you'd like to take on the responsibility of having the database elsewhere or with more strict permissions.)

To configure this database, some setup is needed. This will eventually be done with a setup script. 