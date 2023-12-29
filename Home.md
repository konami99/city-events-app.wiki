Welcome to the city-events-app wiki!

https://on7y4gyd.api.sanity.io/v2023-08-01/graphql/production/default

```
query getAllUser($where: UserFilter) {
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
```