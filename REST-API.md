REST is secured for logged in users. Example users:

Role | Username | Password | Basic Auth Value Header
--- | --- | --- | ---
admin | adam@user.cz | adamPassword | Basic YWRhbUB1c2VyLmN6OmFkYW1QYXNzd29yZA==
normal | kaja@user.cz | kajaPassword | Basic a2FqYUB1c2VyLmN6OmthamFQYXNzd29yZA==
normal | anna@user.cz | annaPassword | Basic YW5uYUB1c2VyLmN6OmFubmFQYXNzd29yZA==

## Service `/notes`
* `GET /notes` - get all stored notes
* `GET /notes/:id` - get note with given ID
* `DELETE /notes/:id` - delete note with given ID
* `POST /notes/create { "text": "text", referenceId: NUM }` - create a note and assign it to reference
* `PUT /notes/:id { "text": "text", referenceId: NUM }` - update existing note

#### Example:
```json
curl -i -H "Authorization: Basic YWRhbUB1c2VyLmN6OmFkYW1QYXNzd29yZA==" -X GET http://localhost:8080/pa165/rest/notes/1

HTTP/1.1 200 OK
{ 
  "id": 1,
  "text": "This highly anticipated new edition of the classic, Jolt Award-winning work has been thoroughly updated to cover Java SE 5 and Java SE 6 features introduced since the first edition." 
}
---
curl -i --user adam@user.cz:adamPassword -H "Content-Type: application/json" --data '{"text": "text", "referenceId": 1}' -X POST http://localhost:8080/pa165/rest/notes/create

HTTP/1.1 200 OK

```

## Service `/references`
* `GET /references` - get all stored references
* `GET /references/:id` - get reference with given ID
* `DELETE /references/:id` - delete reference with given ID
* `POST /references/create { "title": "title", "authors": ["author1", "author2", "author3"], "venue": "venue", "pagesStart": NUM, "pagesEnd": NUM}` - create a reference
* `PUT /references/:id { "title": "title", "authors": ["author1", "author2", "author3"], "venue": "venue", "pagesStart": NUM, "pagesEnd": NUM}` - update existing reference

#### Example:
```json
GET /references/1
{ 
  "id":1,
  "title": "Effective Java",
  "authors": [
    "Joshua Bloch"
  ],
  "notes": [ 
    {
      "id": 1,
      "text": "This highly anticipated new edition of the classic, Jolt Award-winning work has been thoroughly updated to cover Java SE 5 and Java SE 6 features introduced since the first edition."
    },
    {
      "id": 3,
      "text": "Bloch explores new design patterns and language idioms, showing you how to make the most of features ranging from generics to enums, annotations to autoboxing."
    }
  ],
  "venue":"USA", 
  "pagesStart":110,
  "pagesEnd":152
}
```
## Service `/tags`
* `GET /tags` - get all stored tags
* `GET /tags/:id` - get tag with given ID
* `DELETE /tags/:id` - delete tag with given ID
* `POST /tags/create { "name": "title", "authors": ["author1", "author2", "author3"], "venue": "venue", "pagesStart": NUM, "pagesEnd": NUM}` - create a tag
* `PUT /tags/:id { "title": "title", "authors": ["author1", "author2", "author3"], "venue": "venue", "pagesStart": NUM, "pagesEnd": NUM}` - update existing tag

#### Examples
```
GET /tags/1
{
  "id":1, 
  "name": "School",
  "references": [ 
    {
      "id": 1,
      "title": "Effective Java",
      "authors": [
        "Joshua Bloch"
      ],
      "notes": [],
      "venue": "USA",
      "pagesStart":110,
      "pagesEnd":152
    }
  ]
}

POST /tags/create
{
  "name": "New tag"
}
```
## Service `/users`
