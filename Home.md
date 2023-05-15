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
> You can define the starting budget and polling percentage in `src/models/game.js` like we did with this [pull request](https://github.com/nditech/CyberSim-Backend/pull/31/files). For polling percentage, you need to add a decimal to the number (i.e. "55.0").
* Socket communication handling in `src/socketio.js`.
* REST API endpoint handling in `src/app.js`.
* DB migrations and seeds inside the `data` folder.
> Migrating new content into the game should be done using the [Airtable template](https://airtable.com/appV6LxzRJtxUmJ5r/tblyhgYWL2dEatcch/viw7E8WHwsONZ4Ex7?blocks=hide) via the [migration page](https://cybersim.demcloud.org/migrate). There is a built-in debugger to ensure new game content fits the database schema.




