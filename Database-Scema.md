https://dbdiagram.io/
```
Table Users {
  id integer [primary key]
  email email [not null, unique]
  hashedPassword string [not null]
}

Table Reviews {
  id integer [primary key]
  title string [not null, unique]
  reviewText text [not null]
  rating integer [not null]
  gameId integer [not null]
  userId integer [not null]
}

Table Games {
  id integer [primary key]
  title string [not null, unique]
  description text [not null]
  genre string [not null]
  publisher string [not null]
  yearOfRelease date [not null]
  imgLink string [not null]
  
}

Table GroupOfCollections {
  id integer [primary key]
  name string [not null, unique]
  userId integer [not null]
  collectionsId integer [not null]
}

Table Collections {
  id integer [primary key]
  gameId integer [not null]
}

Ref: Users.id > Reviews.userId
Ref: Games.id > Reviews.gameId

Ref: "GroupOfCollections"."userId" - "Users"."id"

Ref: "Collections"."id" < "GroupOfCollections"."collectionsId"

Ref: "Games"."id" < "Collections"."gameId"
```