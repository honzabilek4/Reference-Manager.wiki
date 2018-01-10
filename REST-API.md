### Service `/notes`
* `GET /notes` - get all stored notes
* `GET /notes/:id` - get note with given ID
* `DELETE /notes/:id` - delete note with given ID
* `POST /notes/add { "text": "text" }` - create a note
* `PUT /notes/:id { "text": "text" }` - update existing note

#### Example:
```json
GET /notes/1
{ 
  "id": 1,
  "text": "This highly anticipated new edition of the classic, Jolt Award-winning work has been thoroughly 
 updated to cover Java SE 5 and Java SE 6 features introduced since the first edition." 
}
```

### Service `/references`
* `GET /references` - get all stored references
* `GET /references/:id` - get reference with given ID
* `DELETE /references/:id` - delete reference with given ID
* `POST /references/add { "title": "title", "authors": ["author1", "author2", "author3"], "venue": "venue", "pagesStart": NUM, "pagesEnd": NUM}` - create a reference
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
```### Service `/tags`

### Service `/users`

### Examples

* `GET http://localhost:8080/pa165/rest/notes
