Microblog project uses hexagonal architecture. Below is a diagram of the project.

microblog
|_ cmd
|    |_ main.go
|_ config
|    |_ config.go
|_ internal
     |_ adapter
     |    |_ handler
     |    |      |_ followed.go
     |    |      |_ healthcheck.go
     |    |      |_ middleware.go
     |    |      |_ tweet.go
     |    |      |_ user.go
     |    |_ repository
     |           |_ followed.go
     |           |_ tweet.go
     |           |_ user.go
     |_ core
          |_ domain
          |      |_ followed.go
          |      |_ tweet.go
          |      |_ user.go
          |_ port
          |      |_ handler
          |      |     |_ followed.go
          |      |     |_ ping.go
          |      |     |_ tweet.go
          |      |     |_ user.go
          |      |_ repository
          |      |     |_ followed.go
          |      |     |_ tweet.go
          |      |     |_ user.go
          |      |_ service
          |            |_ followed.go
          |            |_ tweet.go
          |            |_ user.go
          |_ service
                 |_ followed.go
                 |_ tweet.go
                 |_ user.go
