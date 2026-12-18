# Reading List with MongoDB – Assignment 10

Web Programming – Fall 2026  
Student: Harun Ahmet Koç  
Student ID: 230408013

**Testing environment:** Docker was not installed in the test environment. I used a local standalone MongoDB 8.0.12 process and mongosh 2.5.7 to run actual API, database, persistence and browser tests. The Compose configuration is included for normal use, but the Docker CLI commands themselves were not executed in this environment. No Atlas cluster or credentials are included.

## About

This assignment continues the Reading List from Assignment 9. The server stores books and authors in MongoDB using Mongoose. Books reference authors by ObjectId, and tags are embedded strings. The React client can manage both resources, filter and page through books and show current statistics.

## Git history

The original Assignment 9 final commit is tagged `assignment9-final`. The history before the tag is retained.

## Installation and running

Use an LTS version of Node.js and Docker with the Compose plugin.

From the repository root:

```bash
docker compose up -d
```

The Compose file runs MongoDB 8 and publishes port 27017 only on localhost. The named volume keeps the files between container restarts.

In the server directory:

```bash
cd server
cp .env.example .env
npm ci
npm run seed
npm start
```

The seed command deletes existing books and authors and replaces them with example data. Run it only when you want to reset the database.

In a second terminal:

```bash
cd client
cp .env.example .env
npm ci
npm run dev -- --strictPort
```

Open http://localhost:5173. The API runs at http://localhost:3000/api. The server scripts use Node's --env-file-if-exists=.env option, so the documented defaults also work without a local .env.

Environment variables:
- PORT: server port, default 3000.
- CLIENT_ORIGIN: exact permitted client origin, default http://localhost:5173.
- MONGODB_URI: default mongodb://127.0.0.1:27017/readinglist.
- VITE_API_URL: default http://localhost:3000/api.

## File organization

- compose.yaml: MongoDB service and named data volume.
- server/models/Author.js and Book.js: Mongoose schemas, field validation, indexes and relationships.
- server/models/shared.js: Common JSON transform and field type setters.
- server/server.js: Express routes, queries, error translation and database connection.
- server/seed.js: Repeatable seed data.
- server/.env.example: Server configuration template.
- client/src/api/request.js: Shared request and error helper.
- client/src/api/books.js and authors.js: Fetch API functions.
- client/src/components/: Book and author forms, filters, list, statistics and pagination.
- client/src/App.jsx: React state, effect cleanup and server-confirmed changes.
- client/.env.example: Client API configuration template.
- .gitignore: Excludes node_modules, dist and real .env files.

## API details

The author and book endpoints expose MongoDB ObjectIds as string id values. Populated books include the linked author's id and name. Unknown body fields are ignored and the client cannot set the document ID or timestamps.

The list API returns an array and X-Total-Count for the matching filter before pagination. Count and page queries run concurrently using Promise.all. MongoDB's native rating sort places null before number values for ascending order and after number values for descending order. I used that ordering deliberately rather than adding a computed field.

The server waits for the database connection and both model indexes before listening. Duplicate errors are mapped from database error 11000, not a search-before-insert approach. The author-existence and delete checks protect normal sequential API requests; a production concurrent system would need transactional or other coordinated integrity guarantees.

## Testing evidence — curl --include

These are actual responses from a local test server on port 38300, connected to MongoDB 8 on port 27039. Each response includes the real status line, headers and body.

```text
$ curl --include --silent --show-error --max-time 5 -X GET -H 'Origin: http://127.0.0.1:38301' http://127.0.0.1:38300/api/stats
HTTP/1.1 200 OK
X-Powered-By: Express
Access-Control-Allow-Origin: http://127.0.0.1:38301
Vary: Origin
Access-Control-Expose-Headers: X-Total-Count
Content-Type: application/json; charset=utf-8
Content-Length: 111
ETag: W/"6f-OAiZ7jOTAW8F/2dAHknoYW3RUhk"
Date: Fri, 18 Dec 2026 09:38:20 GMT
Connection: keep-alive
Keep-Alive: timeout=5

{"total":8,"read":5,"unread":3,"averageRating":4.4,"byGenre":{"fiction":4,"fantasy":2,"science":1,"history":1}}
```

```text
$ curl --include --silent --show-error --max-time 5 -X GET -H 'Origin: http://127.0.0.1:38301' 'http://127.0.0.1:38300/api/books?genre=fantasy&read=true&limit=1&page=1'
HTTP/1.1 200 OK
X-Powered-By: Express
Access-Control-Allow-Origin: http://127.0.0.1:38301
Vary: Origin
Access-Control-Expose-Headers: X-Total-Count
X-Total-Count: 2
Content-Type: application/json; charset=utf-8
Content-Length: 285
ETag: W/"11d-2bAY9l5oMV/SNk/HYi4nWcpq8PA"
Date: Fri, 18 Dec 2026 09:38:20 GMT
Connection: keep-alive
Keep-Alive: timeout=5

[{"title":"The Hobbit","author":{"name":"J.R.R. Tolkien","id":"6b24ff091163e6889bef914d"},"year":1937,"genre":"fantasy","read":true,"rating":5,"tags":["adventure","classic"],"createdAt":"2026-12-18T09:38:17.585Z","updatedAt":"2026-12-18T09:38:17.585Z","id":"6b24ff091163e6889bef9152"}]
```

```text
$ curl --include --silent --show-error --max-time 5 -X GET -H 'Origin: http://127.0.0.1:38301' http://127.0.0.1:38300/api/books/6b24ff091163e6889bef9152
HTTP/1.1 200 OK
X-Powered-By: Express
Access-Control-Allow-Origin: http://127.0.0.1:38301
Vary: Origin
Access-Control-Expose-Headers: X-Total-Count
Content-Type: application/json; charset=utf-8
Content-Length: 283
ETag: W/"11b-sBrWlXj/BoiYxhY7zx06hvpgg0k"
Date: Fri, 18 Dec 2026 09:38:20 GMT
Connection: keep-alive
Keep-Alive: timeout=5

{"title":"The Hobbit","author":{"name":"J.R.R. Tolkien","id":"6b24ff091163e6889bef914d"},"year":1937,"genre":"fantasy","read":true,"rating":5,"tags":["adventure","classic"],"createdAt":"2026-12-18T09:38:17.585Z","updatedAt":"2026-12-18T09:38:17.585Z","id":"6b24ff091163e6889bef9152"}
```

```text
$ curl --include --silent --show-error --max-time 5 -X POST -H 'Origin: http://127.0.0.1:38301' -H 'Content-Type: application/json' --data-binary '{"title":"Test Mongo Book","author":"6b24ff091163e6889bef914e","year":2020,"genre":"science","read":true,"rating":4,"tags":["  TEST  ","Mongo"]}' http://127.0.0.1:38300/api/books
HTTP/1.1 201 Created
X-Powered-By: Express
Access-Control-Allow-Origin: http://127.0.0.1:38301
Vary: Origin
Access-Control-Expose-Headers: X-Total-Count
Location: /api/books/6b24ff0ca6273052f0520762
Content-Type: application/json; charset=utf-8
Content-Length: 280
ETag: W/"118-sNVbPxfKS/CrnaFBvbumjnXXIu4"
Date: Fri, 18 Dec 2026 09:38:20 GMT
Connection: keep-alive
Keep-Alive: timeout=5

{"title":"Test Mongo Book","author":{"name":"George Orwell","id":"6b24ff091163e6889bef914e"},"year":2020,"genre":"science","read":true,"rating":4,"tags":["test","mongo"],"createdAt":"2026-12-18T09:38:20.235Z","updatedAt":"2026-12-18T09:38:20.235Z","id":"6b24ff0ca6273052f0520762"}
```

```text
$ curl --include --silent --show-error --max-time 5 -X GET -H 'Origin: http://127.0.0.1:38301' http://127.0.0.1:38300/api/stats
HTTP/1.1 200 OK
X-Powered-By: Express
Access-Control-Allow-Origin: http://127.0.0.1:38301
Vary: Origin
Access-Control-Expose-Headers: X-Total-Count
Content-Type: application/json; charset=utf-8
Content-Length: 111
ETag: W/"6f-V7VbzxyN2hG+ZGcQi6+f0XPgWzY"
Date: Fri, 18 Dec 2026 09:38:20 GMT
Connection: keep-alive
Keep-Alive: timeout=5

{"total":9,"read":6,"unread":3,"averageRating":4.3,"byGenre":{"fiction":4,"fantasy":2,"science":2,"history":1}}
```

```text
$ curl --include --silent --show-error --max-time 5 -X POST -H 'Origin: http://127.0.0.1:38301' -H 'Content-Type: application/json' --data-binary '{"title":"","author":"6b24ff091163e6889bef914e","year":999,"genre":"bad"}' http://127.0.0.1:38300/api/books
HTTP/1.1 400 Bad Request
X-Powered-By: Express
Access-Control-Allow-Origin: http://127.0.0.1:38301
Vary: Origin
Access-Control-Expose-Headers: X-Total-Count
Content-Type: application/json; charset=utf-8
Content-Length: 185
ETag: W/"b9-2VoRAvXBO49qcHMFLL6j3PlkfSQ"
Date: Fri, 18 Dec 2026 09:38:20 GMT
Connection: keep-alive
Keep-Alive: timeout=5

{"error":"Validation failed.","details":["Path `title` is required.","Path `year` (999) is less than minimum allowed value (1000).","`bad` is not a valid enum value for path `genre`."]}
```

```text
$ curl --include --silent --show-error --max-time 5 -X POST -H 'Origin: http://127.0.0.1:38301' -H 'Content-Type: application/json' --data-binary '{"title":"Unread","author":"6b24ff091163e6889bef914e","year":2020,"genre":"science","read":false,"rating":4,"tags":["  TEST  ","Mongo"]}' http://127.0.0.1:38300/api/books
HTTP/1.1 400 Bad Request
X-Powered-By: Express
Access-Control-Allow-Origin: http://127.0.0.1:38301
Vary: Origin
Access-Control-Expose-Headers: X-Total-Count
Content-Type: application/json; charset=utf-8
Content-Length: 118
ETag: W/"76-SINb8Zkp/BFemvuWeg9WmfRvvZ4"
Date: Fri, 18 Dec 2026 09:38:20 GMT
Connection: keep-alive
Keep-Alive: timeout=5

{"error":"Validation failed.","details":["Rating must be an integer from 1 to 5 and is only allowed for read books."]}
```

```text
$ curl --include --silent --show-error --max-time 5 -X GET -H 'Origin: http://127.0.0.1:38301' http://127.0.0.1:38300/api/books/not-id
HTTP/1.1 400 Bad Request
X-Powered-By: Express
Access-Control-Allow-Origin: http://127.0.0.1:38301
Vary: Origin
Access-Control-Expose-Headers: X-Total-Count
Content-Type: application/json; charset=utf-8
Content-Length: 59
ETag: W/"3b-Vte4eHuZ3HngmFb6MJxGdlB4itE"
Date: Fri, 18 Dec 2026 09:38:20 GMT
Connection: keep-alive
Keep-Alive: timeout=5

{"error":"Invalid book ID.","details":["Invalid book ID."]}
```

```text
$ curl --include --silent --show-error --max-time 5 -X GET -H 'Origin: http://127.0.0.1:38301' http://127.0.0.1:38300/api/books/000000000000000000000001
HTTP/1.1 404 Not Found
X-Powered-By: Express
Access-Control-Allow-Origin: http://127.0.0.1:38301
Vary: Origin
Access-Control-Expose-Headers: X-Total-Count
Content-Type: application/json; charset=utf-8
Content-Length: 27
ETag: W/"1b-z2XdT0RBVuOwsYq0WL+e3NUScIM"
Date: Fri, 18 Dec 2026 09:38:20 GMT
Connection: keep-alive
Keep-Alive: timeout=5

{"error":"Book not found."}
```

```text
$ curl --include --silent --show-error --max-time 5 -X POST -H 'Origin: http://127.0.0.1:38301' -H 'Content-Type: application/json' --data-binary '{"title":"Test Mongo Book","author":"000000000000000000000001","year":2020,"genre":"science","read":true,"rating":4,"tags":["  TEST  ","Mongo"]}' http://127.0.0.1:38300/api/books
HTTP/1.1 400 Bad Request
X-Powered-By: Express
Access-Control-Allow-Origin: http://127.0.0.1:38301
Vary: Origin
Access-Control-Expose-Headers: X-Total-Count
Content-Type: application/json; charset=utf-8
Content-Length: 101
ETag: W/"65-zOZgKcYTs2SxiS0RH0SWQmI0eD0"
Date: Fri, 18 Dec 2026 09:38:20 GMT
Connection: keep-alive
Keep-Alive: timeout=5

{"error":"Author must be an existing author ID.","details":["Author must be an existing author ID."]}
```

```text
$ curl --include --silent --show-error --max-time 5 -X POST -H 'Origin: http://127.0.0.1:38301' -H 'Content-Type: application/json' --data-binary '{"title":"test mongo book","author":"6b24ff091163e6889bef914e","year":2020,"genre":"science","read":true,"rating":4,"tags":["  TEST  ","Mongo"]}' http://127.0.0.1:38300/api/books
HTTP/1.1 409 Conflict
X-Powered-By: Express
Access-Control-Allow-Origin: http://127.0.0.1:38301
Vary: Origin
Access-Control-Expose-Headers: X-Total-Count
Content-Type: application/json; charset=utf-8
Content-Length: 62
ETag: W/"3e-VS1qUqZVCkeK+f11qyGuicNlOTk"
Date: Fri, 18 Dec 2026 09:38:20 GMT
Connection: keep-alive
Keep-Alive: timeout=5

{"error":"This name or book title and author already exists."}
```

```text
$ curl --include --silent --show-error --max-time 5 -X DELETE -H 'Origin: http://127.0.0.1:38301' http://127.0.0.1:38300/api/authors/6b24ff091163e6889bef914d
HTTP/1.1 409 Conflict
X-Powered-By: Express
Access-Control-Allow-Origin: http://127.0.0.1:38301
Vary: Origin
Access-Control-Expose-Headers: X-Total-Count
Content-Type: application/json; charset=utf-8
Content-Length: 56
ETag: W/"38-+FYYFVuUR0lB/I1DJvkZEbxxHac"
Date: Fri, 18 Dec 2026 09:38:20 GMT
Connection: keep-alive
Keep-Alive: timeout=5

{"error":"Cannot delete an author who still has books."}
```

```text
$ curl --include --silent --show-error --max-time 5 -X PATCH -H 'Origin: http://127.0.0.1:38301' -H 'Content-Type: application/json' --data-binary '{"read":false,"rating":null,"tags":[" new "]}' http://127.0.0.1:38300/api/books/6b24ff0ca6273052f0520762
HTTP/1.1 200 OK
X-Powered-By: Express
Access-Control-Allow-Origin: http://127.0.0.1:38301
Vary: Origin
Access-Control-Expose-Headers: X-Total-Count
Content-Type: application/json; charset=utf-8
Content-Length: 275
ETag: W/"113-C+g6vutSzBMkpior4WyVGYf5d4M"
Date: Fri, 18 Dec 2026 09:38:20 GMT
Connection: keep-alive
Keep-Alive: timeout=5

{"title":"Test Mongo Book","author":{"name":"George Orwell","id":"6b24ff091163e6889bef914e"},"year":2020,"genre":"science","read":false,"rating":null,"tags":["new"],"createdAt":"2026-12-18T09:38:20.235Z","updatedAt":"2026-12-18T09:38:20.403Z","id":"6b24ff0ca6273052f0520762"}
```

```text
$ curl --include --silent --show-error --max-time 5 -X PUT -H 'Origin: http://127.0.0.1:38301' -H 'Content-Type: application/json' --data-binary '{"author":"6b24ff091163e6889bef914e","title":"Replaced","year":2021}' http://127.0.0.1:38300/api/books/6b24ff0ca6273052f0520762
HTTP/1.1 200 OK
X-Powered-By: Express
Access-Control-Allow-Origin: http://127.0.0.1:38301
Vary: Origin
Access-Control-Expose-Headers: X-Total-Count
Content-Type: application/json; charset=utf-8
Content-Length: 261
ETag: W/"105-KnQiPcyD50gbXbmCoOvrrVjOjOo"
Date: Fri, 18 Dec 2026 09:38:20 GMT
Connection: keep-alive
Keep-Alive: timeout=5

{"title":"Replaced","author":{"name":"George Orwell","id":"6b24ff091163e6889bef914e"},"year":2021,"genre":"other","read":false,"rating":null,"tags":[],"createdAt":"2026-12-18T09:38:20.235Z","updatedAt":"2026-12-18T09:38:20.423Z","id":"6b24ff0ca6273052f0520762"}
```

```text
$ curl --include --silent --show-error --max-time 5 -X DELETE -H 'Origin: http://127.0.0.1:38301' http://127.0.0.1:38300/api/books/6b24ff0ca6273052f0520762
HTTP/1.1 204 No Content
X-Powered-By: Express
Access-Control-Allow-Origin: http://127.0.0.1:38301
Vary: Origin
Access-Control-Expose-Headers: X-Total-Count
Date: Fri, 18 Dec 2026 09:38:20 GMT
Connection: keep-alive
Keep-Alive: timeout=5
```

```text
$ curl --include --silent --show-error --max-time 5 -X DELETE -H 'Origin: http://127.0.0.1:38301' http://127.0.0.1:38300/api/books/6b24ff0ca6273052f0520762
HTTP/1.1 404 Not Found
X-Powered-By: Express
Access-Control-Allow-Origin: http://127.0.0.1:38301
Vary: Origin
Access-Control-Expose-Headers: X-Total-Count
Content-Type: application/json; charset=utf-8
Content-Length: 27
ETag: W/"1b-z2XdT0RBVuOwsYq0WL+e3NUScIM"
Date: Fri, 18 Dec 2026 09:38:20 GMT
Connection: keep-alive
Keep-Alive: timeout=5

{"error":"Book not found."}
```

```text
$ curl --include --silent --show-error --max-time 5 -X GET -H 'Origin: http://127.0.0.1:38301' http://127.0.0.1:38300/api/stats
HTTP/1.1 200 OK
X-Powered-By: Express
Access-Control-Allow-Origin: http://127.0.0.1:38301
Vary: Origin
Access-Control-Expose-Headers: X-Total-Count
Content-Type: application/json; charset=utf-8
Content-Length: 111
ETag: W/"6f-OAiZ7jOTAW8F/2dAHknoYW3RUhk"
Date: Fri, 18 Dec 2026 09:38:20 GMT
Connection: keep-alive
Keep-Alive: timeout=5

{"total":8,"read":5,"unread":3,"averageRating":4.4,"byGenre":{"fiction":4,"fantasy":2,"science":1,"history":1}}
```

## Mongosh evidence

For Docker, run the following at the repository root after seeding:

```bash
docker compose exec mongo mongosh readinglist --eval 'db.books.findOne()'
docker compose exec mongo mongosh readinglist --eval 'db.authors.findOne()'
docker compose exec mongo mongosh readinglist --eval 'db.books.getIndexes()'
```

The following output was captured from the actual standalone MongoDB 8 database instead of a container:

```text
$ mongosh "mongodb://127.0.0.1:27039/readinglist" --quiet --eval 'db.books.findOne()'
{
  _id: ObjectId('6b24ff091163e6889bef9153'),
  title: '1984',
  author: ObjectId('6b24ff091163e6889bef914e'),
  year: 1949,
  genre: 'fiction',
  read: true,
  rating: 4,
  tags: [ 'dystopia' ],
  createdAt: ISODate('2026-12-18T09:38:17.585Z'),
  updatedAt: ISODate('2026-12-18T09:38:17.585Z'),
  __v: 0
}


$ mongosh "mongodb://127.0.0.1:27039/readinglist" --quiet --eval 'db.authors.findOne()'
{
  _id: ObjectId('6b24ff091163e6889bef914d'),
  name: 'J.R.R. Tolkien',
  born: 1892,
  createdAt: ISODate('2026-12-18T09:38:17.568Z'),
  updatedAt: ISODate('2026-12-18T09:38:17.568Z'),
  __v: 0
}


$ mongosh "mongodb://127.0.0.1:27039/readinglist" --quiet --eval 'db.books.getIndexes()'
[
  { v: 2, key: { _id: 1 }, name: '_id_' },
  {
    v: 2,
    key: { title: 1, author: 1 },
    name: 'title_1_author_1',
    unique: true,
    collation: {
      locale: 'en',
      caseLevel: false,
      caseFirst: 'off',
      strength: 2,
      numericOrdering: false,
      alternate: 'non-ignorable',
      maxVariable: 'punct',
      normalization: false,
      backwards: false,
      version: '57.1'
    }
  }
]
```

The book document contains an ObjectId for its author, not an embedded author name. The tags are stored directly in the book document as an array. Author documents have their own ObjectId and timestamps. The title_1_author_1 index has unique:true and collation strength 2, which enforces case-insensitive title uniqueness for the same author.

## Reasoning questions

### 1. Persistence

Experiment: I added a marker book, restarted Express, and found the same record in the database. I restarted MongoDB with the same data directory and the book was still present; starting with a new empty directory without seeding gave zero books. I could not run Docker itself, but its named volume models the same behavior: docker compose down keeps the volume, whereas down -v deletes it and a new start without seed gives an empty database.

### 2. unique

Experiment: I created a book and tried to create it again with the same author and a different letter case in the title. Mongoose reported MongoServerError with code 11000 and the API returned 409. Unique is an index constraint enforced by MongoDB, not a Mongoose validation rule, so the error translation helper checks the database error code.

### 3. Update validators

Experiment: A scratch script used findByIdAndUpdate without options and stored year 2076, which was outside the allowed range. With runValidators:true, an update to 2077 raised ValidationError because the maximum was 2026; I then restored the original value. Finding the document, changing it and saving it validates the complete document, which is important for the rating/read relationship rather than validating only fields mentioned in the update.

### 4. Not found vs invalid

A malformed ID cannot represent a valid ObjectId, so a direct query can produce a CastError. A valid 24-character hexadecimal ID can be parsed, but findById returns null if the document does not exist. The API checks the ID format first and returns 400 for malformed IDs and 404 for valid IDs with no matching document.

### 5. Embedding vs referencing

Tags are small, limited and belong to each book, so an embedded array is simple to read and edit. Authors are separate resources shared by multiple books, so a reference avoids duplicating the author's information. If tags needed their own descriptions or management pages shared across books, a separate referenced tag collection could make more sense.

### 6. Integrity and populate

Experiment: I removed the author-deletion check from a temporary copy of the server, deleted an author with books, and the next request for a related book returned author:null. Populate replaces the stored author ObjectId with the corresponding author document, but it cannot create a missing author. Mongoose debug logging showed one books.find query and one batched authors.find query for the list, rather than one query per book; list pagination also uses a separate count query.

### 7. Secrets and configuration

The local server/.env can contain a private MongoDB URI and is ignored by Git. Only the example configuration with a local URI and the harmless default in server.js are committed. Classmates can copy the template and choose another MongoDB URI through their environment without changing application code.

## Experiment observations

```text
Without validators: 2076
With validators: ValidationError Path `year` (2077) is more than maximum allowed value (2026).
QUERY books find
QUERY authors find
Duplicate: MongoServerError 11000

Orphan author after check removed: null
Server restart: book persisted. MongoDB restart with same dbpath: book persisted. Fresh dbpath without seed: total 0.
```

The temporary experiments used disposable local databases and temporary server/script files, which were removed from the project.

## Self-study notes

- **Case-insensitive unique index:** MongoDB collation strength 2 ignores letter case while preserving accent differences. The compound index uses title and author, so different authors can write books with the same title. The duplicate test changed the title's letter case and still returned 409.
  - https://www.mongodb.com/docs/manual/core/index-case-insensitive/
- **Statistics:** Aggregation using $group could compute counts and averages directly in MongoDB, which is useful for a large collection. For this small assignment I query only read, rating and genre fields and compute statistics in JavaScript each time.
  - https://www.mongodb.com/docs/manual/core/aggregation-pipeline/
- **Object IDs:** isObjectIdOrHexString is stricter than isValidObjectId, which tests whether a value can be cast. The API uses the stricter check for URL IDs and author references.
  - https://mongoosejs.com/docs/api/mongoose.html
- **Debug and populate:** mongoose.set("debug", true) or a debug function prints queries. The scratch test used debug output to see the additional author query, and the API uses populate("author", "name") to expose only the necessary author data.
  - https://mongoosejs.com/docs/populate.html
  - https://mongoosejs.com/docs/api/mongoose.html
- **Lean results:** lean() returns ordinary objects instead of Mongoose documents. I did not use it for the API response because the shared Mongoose toJSON transform provides id and removes _id and __v.
  - https://mongoosejs.com/docs/tutorials/lean.html
- **Docker logging and volume deletion:** docker compose logs mongo prints messages from the database service; docker compose down does not delete named volumes by default, but down -v removes them. Compose was not executable in the test environment, so persistence was tested with standalone MongoDB data directories.
  - https://docs.docker.com/reference/cli/docker/compose/logs/
  - https://docs.docker.com/reference/cli/docker/compose/down/
- **Schema validation:** Mongoose validates documents on save and update validators need explicit runValidators. The assignment uses document save to keep the complete book valid.
  - https://mongoosejs.com/docs/validation.html
- **Rating order:** MongoDB orders null values below numbers, explaining null-first ascending and null-last descending.
  - https://www.mongodb.com/docs/manual/reference/bson-type-comparison-order/

## Challenges

The main challenges were migrating numeric IDs to ObjectIds, validating a complete document after partial updates, mapping duplicate index errors, and protecting author references. I also needed to expose X-Total-Count through CORS so the browser could read the header and return to the preceding page when the last book on a page was deleted.

## Final checks

The production client build passed. Real MongoDB tests covered seeded data, all CRUD operations, validation details, malformed IDs, duplicates, author integrity, paging, statistics, malformed JSON and persistence. Chromium tests covered author creation, tags, populated authors, rating and editing, server validation messages, author deletion conflicts, filtering, and returning to the previous page after deletion. Docker itself was not available to test.
