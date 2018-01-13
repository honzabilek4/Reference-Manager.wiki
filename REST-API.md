# Table of Contents<a name="top">
0. [Introduction](#introduction)
1. [Notes](#notes)
2. [References](#references)
3. [Tags](#tags)
4. [Users](#users)
5. [Import](#import)
6. [Export](#export)

## Introduction
REST is secured only for logged in users. Sample users in application:

Role | Username | Password | Basic Auth Value Header
--- | --- | --- | ---
admin | adam@user.cz | adamPassword | Basic YWRhbUB1c2VyLmN6OmFkYW1QYXNzd29yZA==
normal | kaja@user.cz | kajaPassword | Basic a2FqYUB1c2VyLmN6OmthamFQYXNzd29yZA==
normal | anna@user.cz | annaPassword | Basic YW5uYUB1c2VyLmN6OmFubmFQYXNzd29yZA==

## Service `/notes`<a name="notes">
[Top](#top)
* `GET /notes` - get all stored notes
* `GET /notes/:id` - get note with given ID
* `DELETE /notes/:id` - delete note with given ID
* `POST /notes/create { "text": "text", referenceId: NUM }` - create a note and assign it to reference
* `PUT /notes/:id { "text": "text", referenceId: NUM }` - update existing note

#### Examples:
```
curl --request GET \
  --user adam@user.cz:adamPassword \
  --url http://localhost:8080/pa165/rest/notes
```

```
curl --request GET \
  --user adam@user.cz:adamPassword \
  --url http://localhost:8080/pa165/rest/notes/1
```

```
curl --request DELETE \
  --user adam@user.cz:adamPassword \
  --url http://localhost:8080/pa165/rest/notes/1
```

```
curl --request POST \
  --user adam@user.cz:adamPassword \
  --url http://localhost:8080/pa165/rest/notes/create \
  --header 'Content-Type: application/json' \
  --data '{ 
	"text": "text",
	"referenceId": 1
}'
```

```
curl --request PUT \
  --user adam@user.cz:adamPassword \
  --url http://localhost:8080/pa165/rest/notes/1 \
  --header 'Content-Type: application/json' \
  --data '{ 
	"text": "new-text",
	"referenceId": 1
}'
```
## Service `/references`<a name="references">
[Top](#top)
* `GET /references` - get all stored references
* `GET /references/:id` - get reference with given ID
* `DELETE /references/:id` - delete reference with given ID
* `POST /references/create { "title": "title", "authors": ["author1", "author2", "author3"], "venue": "venue", "pagesStart": NUM, "pagesEnd": NUM, "userId": NUM}` - create a reference
* `PUT /references/:id { "title": "title", "authors": ["author1", "author2", "author3"], "venue": "venue", "pagesStart": NUM, "pagesEnd": NUM, "userId": NUM}` - update existing reference

#### Example:

```
curl --request GET \
  --user adam@user.cz:adamPassword \
  --url http://localhost:8080/pa165/rest/references
```

```
curl --request GET \
  --user adam@user.cz:adamPassword \
  --url http://localhost:8080/pa165/rest/references/1
```

```
curl --request DELETE \
  --user adam@user.cz:adamPassword \
  --url http://localhost:8080/pa165/rest/references/1
```

```
curl --request POST \
  --user adam@user.cz:adamPassword \
  --url http://localhost:8080/pa165/rest/references/create \
  --header 'Content-Type: application/json' \
  --data '{ 
  "title": "New references",
  "authors": [
    "Sample Author Jr."
  ],
  "venue":" Káčer Donald", 
  "pagesStart": 42,
  "pagesEnd": 47,
  "userId": 1
}'
```

```
curl --request PUT \
  --user adam@user.cz:adamPassword \
  --url http://localhost:8080/pa165/rest/references/1 \
  --header 'Content-Type: application/json' \
  --data '{ 
  "title": "Updated reference",
  "authors": [
    "Sample Author Sr."
  ],
  "venue":"Mickey Mouse", 
  "pagesStart": 9,
  "pagesEnd": 11,
  "userId": 1
}'
```

## Service `/tags`<a name="tags">
[Top](#top)
* `GET /tags` - get all stored tags
* `GET /tags/:id` - get tag with given ID
* `DELETE /tags/:id` - delete tag with given ID
* `POST /tags/create { "name": "name", "referencesId": [ NUM1, NUM2, ... ] }` - create a tag
* `PUT /tags/:id { "name": "name", "referencesId": [ NUM1, NUM2, ... ] }` - update existing tag
* `PUT /tags/:id/shareForUser/:userId { "name": "name", "referencesId": [ NUM1, NUM2, ... ] }` - share a tag for given user
* `PUT /tags/:id/unshareForUser/:userId { "name": "name", "referencesId": [ NUM1, NUM2, ... ] }` - unshare a tag for given user
#### Examples

```
curl --request GET \
  --user adam@user.cz:adamPassword \
  --url http://localhost:8080/pa165/rest/tags
```

```
curl --request GET \
  --user adam@user.cz:adamPassword \
  --url http://localhost:8080/pa165/rest/tags/1
```

```
curl --request DELETE \
  --user adam@user.cz:adamPassword \
  --url http://localhost:8080/pa165/rest/tags/1
```

```
curl --request POST \
  --user adam@user.cz:adamPassword \
  --url http://localhost:8080/pa165/rest/tags/create \
  --header 'Content-Type: application/json' \
  --data '{
	"name": "new-tag",
	"referencesIds": [
            1
        ]
}'
```

```
curl --request PUT \
  --user adam@user.cz:adamPassword \
  --url http://localhost:8080/pa165/rest/tags/1 \
  --header 'Content-Type: application/json' \
  --data '{
	"name": "updated-name",
    "referencesIds": [
            1, 2, 3
        ]
}'
```

```
curl --request PUT \
  --user adam@user.cz:adamPassword \
  --url http://localhost:8080/pa165/rest/1/shareForUser/1 \
  --header 'Content-Type: application/json' \
  --data '{
	"name": "shared-tag"
}'
```

```
curl --request PUT \
  --user adam@user.cz:adamPassword \
  --url http://localhost:8080/pa165/rest/1/unshareForUser/1 \
  --header 'Content-Type: application/json' \
  --data '{
	"name": "shared-tag"
}'
```

## Service `/users`<a name="users">
[Top](#top)

* `GET /users` - get all users
* `GET /users/:id` - get user with given ID

#### Examples

```
curl --request GET \
  --user adam@user.cz:adamPassword \
  --url http://localhost:8080/pa165/rest/users
```

```
curl --request GET \
  --user adam@user.cz:adamPassword \
  --url http://localhost:8080/pa165/rest/users/1
```

## Service `/import`<a name="import">
[Top](#top)
* `GET /import { "content": "BiBTeX entry", "tag": {"name": "name_of_the_tag", "referencesId": [ NUM1, NUM2,...] } }`

#### Examples
```
curl --request POST \
  --user adam@user.cz:adamPassword \
  --url http://localhost:8080/pa165/rest/import/ \
  --header 'Content-Type: application/json' \
  --data '{
  "content": "@misc{the_pilgrimage,\n\ttitle = \"The Pilgrimage\",\n\tauthor = \"Paulo Coelho\",\n\tpages = \"34--67\",\n\taddress = \"Brazil\"\n}\n\n@misc{lord_of_the_rings,\n\ttitle = \"Lord of the Rings\",\n\tauthor = \"J. R. R. Tolkien\",\n\taddress = \"UK\"\n}" ,
  "tag": {
  	"name": "new-tag",
  	"referencesId": []
  }
}
'
```
## Service `/export`<a name="export">
[Top](#top)

* `GET /export/csv/:tagId` - export all references assigned to tag with given ID in csv format 
* `GET /export/bibtex/:tagId` - export all references assigned to tag with given ID in BiBTeX format

#### Examples

```
curl --request GET \
  --user adam@user.cz:adamPassword \
  --url http://localhost:8080/pa165/rest/export/csv/2
```

```
curl --request GET \
  --user adam@user.cz:adamPassword \
  --url http://localhost:8080/pa165/rest/export/bibtex/2
```