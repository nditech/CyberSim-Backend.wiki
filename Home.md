# Welcome to the CyberSim-Backend wiki!

### Here you can find information on the source code of this project.

You will need some basic understanding on [docker](https://www.docker.com/) and [docker-compose](https://docs.docker.com/compose/).

Main application logic and database related dependencies you should look into before jumping into the project:
* [socket.io](https://socket.io/) for WebSocket communication
* [express](https://expressjs.com/) for REST API
* [knex](http://knexjs.org/) for DB selections and mutations
* [pg](https://node-postgres.com/) for Postgres DB

You can find:
* DB related requests and mutations inside the `src/models` folder.
* * For example, define the starting budget or popularity in `src/models/game.js` like we did with this [pull request](https://github.com/nditech/CyberSim-Backend/pull/31/files)
* Socket communication handling in `src/socketio.js`.
* REST API endpoint handling in `src/app.js`.
* DB migrations and seeds inside the `data` folder.




