
# Directory architecture

Microblog project uses hexagonal architecture. Below is a diagram of the project.

```
microblog
|_ cmd
|    |_ main.go
|_ config
|    |_ config.go
|_ internal
     |_ adapter
     |    |_ handler
     |    |     |_ followed.go
     |    |     |_ healthcheck.go
     |    |     |_ middleware.go
     |    |     |_ tweet.go
     |    |     |_ user.go
     |    |_ repository
     |          |_ followed.go
     |          |_ tweet.go
     |          |_ user.go
     |_ core
          |_ domain
          |     |_ followed.go
          |     |_ tweet.go
          |     |_ user.go
          |_ port
          |     |_ handler
          |     |     |_ followed.go
          |     |     |_ ping.go
          |     |     |_ tweet.go
          |     |     |_ user.go
          |     |_ repository
          |     |     |_ followed.go
          |     |     |_ tweet.go
          |     |     |_ user.go
          |     |_ service
          |           |_ followed.go
          |           |_ tweet.go
          |           |_ user.go
          |_ service
                 |_ followed.go
                 |_ tweet.go
                 |_ user.go
```

# Components architecture

This project is composed by the Microblog API and a persistence layer that uses an in memory storage. Microblog project uses this storage to facilitate the development of the exercise.

``` mermaid
architecture-beta
    group api(cloud)[Microblog]

    service server(server)[Server] in api
    service disk(disk)[Storage] in api

    server:R -- L:disk
```

## Components architecture in a productive environment

 In a productive environment, it should use a relational database as a MySQL to store **user** and **followed** data. I prefer this technology because it allows to established relationships between tables.

For the tweet entity, I prefer MongoDB because it's an unstructured database. It allows data to be varied and changed, for example by increasing the number of characters allowed in tweets. It's also highly available.

```mermaid
architecture-beta
    group api(Microblog)[API]

    service mysql(database)[MySQL] in api
    service mongodb(database)[MongoDB] in api
    service server(server)[Server] in api

    mysql:L -- R:server
    mongodb:T -- B:server
```

Additionally, I would apply the CQRS pattern to separate write traffic from read traffic.

### Tables

In a production environment these could be the tables in the MySQL database.

#### Table User

- The primary key is the user_id. It avoids duplicate entries. Queries are faster when used for filter. 
- The unique index prevents 2 users from having the same nickname.

 ```sql
CREATE TABLE User (
  user_id INT NOT NULL,
  nickname VARCHAR(45) NOT NULL,
  created_at DATETIME NOT NULL DEFAULT CURRENT_TIME,
  PRIMARY KEY (user_id),
  UNIQUE INDEX `nickname_unique_idx`
  );
 ```

#### Table Followed

- The primary key and the index generate efficient queries. 
- The unique index on the user_id and followed_user_id pair prevents duplicate entries.

 ```sql
CREATE TABLE Followed (
  id INT NOT NULL DEFAULT AUTO_INCREMENT,
  user_id INT NOT NULL,
  followed_user_id INT NOT NULL,
  enabled TINYINT NOT NULL,
  created_at DATETIME NOT NULL DEFAULT CURRENT_TIME,
  update_at DATETIME NOT NULL DEFAULT CURRENT_TIME,
  PRIMARY KEY (id),
  UNIQUE INDEX `user_id_followed_user_id_unique_idx` (user_id, followed_user_id)
);
 ```

