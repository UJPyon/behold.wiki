# Database Schema
## Users
| column name     	| data type 	| details                    	|
|-----------------	|-----------	|----------------------------	|
| id              	| integer   	| not null, primary key      	|
| name           	| string    	| not null, indexed, unique  	|
| username           	| string    	| not null, indexed, unique  	|
| password_digest 	| string    	| not null                   	|
| session_token   	| string    	| not null, indexed, unique  	|
| avatar_url     	| string    	| not null               	|
| about_info            | string        |                               |
| created_at      	| datetime  	| not null                   	|
| updated_at      	| datetime  	| not null                   	|

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## Projects
| column name 	| data type 	| details                    	|
|-------------	|-----------	|----------------------------	|
| id          	| integer   	| not null, primary key      	|
| title       	| string   	| not null     	                |
| description  	| string   	| not null     	                |
| artist_id    	| integer    	| not null, indexed, unique  	|
| thumbnail_url | string        | not null                      |
| views    	| integer    	| not null, default: [0]  	|
| created_at  	| datetime  	| not null                   	|
| updated_at  	| datetime  	| not null                   	|

* index on `artist_id, unique: true`

## Images
| column name 	| data type 	| details                    	|
|-------------	|-----------	|----------------------------	|
| id          	| integer   	| not null, primary key      	|
| artist_id    	| integer    	| not null, indexed, unique  	|
| project_id	| integer    	| not null, indexed, unique  	|
| url         	| string    	| not null, indexed, unique  	|
| created_at  	| datetime  	| not null                   	|
| updated_at  	| datetime  	| not null                   	|

* index on `artist_id, unique: true`
* index on `project_id, unique: true`
* index on `url, unique: true`

## Comments
| column name  	| data type 	| details                   	|
|--------------	|-----------	|---------------------------	|
| id           	| integer   	| not null, primary key     	|
| author_id    	| integer   	| not null, indexed, unique 	|
| body         	| string    	| not null                  	|
| project_id 	| integer   	| not null, indexed         	|
| created_at   	| datetime  	| not null                  	|
| updated_at   	| datetime  	| not null                  	|

* index on `author_id, unique: true`
* index on `project_id`

# Joins Tables;

## Appreciations
| column name    	| data type 	| details                   	|
|----------------	|-----------	|---------------------------	|
| id             	| integer   	| not null, primary key     	|
| project_id    	| integer   	| not null, indexed	        |
| appreciator_id 	| integer    	| not null, indexed 	        |
| created_at     	| datetime  	| not null                  	|
| updated_at     	| datetime  	| not null                  	|

* index on `project_id`
* index on `appreciator_id`
* index on `appreciations, [project_id, appreciator_id], unique: true`