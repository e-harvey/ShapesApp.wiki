The database is responsible for storing the user's most recent high score.  This will allow multiple clients of the shapes app to their friend's high scores while playing online.  Additionally, the database will maintain a seed used for loading the same block configurations on every clients screen when "playing with friends".  The first friend to invite others to a game will end up generating this seed and that friend's client will distribute the seed to their friends via the database.


# Activity diagram for a given client attempting to access the database #
![Database subsystem.png](https://bitbucket.org/repo/8dp6Ro/images/4090489019-Database%20subsystem.png)

# Entity relation diagram depicting the entities and their relations among one another #
![ShapesApp ER Diagram.png](https://bitbucket.org/repo/8dp6Ro/images/496039443-ShapesApp%20ER%20Diagram.png)