Welcome to the city-events-app wiki!

https://on7y4gyd.api.sanity.io/v2023-08-01/graphql/production/default

```
query getAllUsers($where: UserFilter) {
  allUser(where: $where) {
    name
  }
}

{
  "where": {
    "name": {
      "matches": "richard chouz"
    }
  }
}

query getAllEvents($where: EventFilter) {
  allEvent(where: $where) {
    user {
      name
    }
    title
  }
}

{
  "where": {
    "user": {
      "name": {
        "matches": "richard chou"
      }
    }
  }
}

{
  "where": {
    "startDate": {
      "gte": "2023-12-29T02:00:00.000Z"
    }
  }
}


*[_type == "event" && references(*[_type=="category" && title == 'outdoor']._id)] {

  slug,
  categories[] ->
}
```