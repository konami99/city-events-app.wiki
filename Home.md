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
    "user": {
      "email": {
        "eq": "konami99@hotmail.com"
      }
    },
    "status": {
      "eq": "approved"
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

*[_type == "event" && status=="pending" && references(*[_type=="category" && title == 'outdoor']._id)] {
  status,
  slug,
  categories[] ->
}

export const client = createClient({
  projectId: 'your-project-id',
  dataset: 'your-dataset-name',
  useCdn: true, // set to `false` to bypass the edge cache
  apiVersion: '2023-05-03', // use current date (YYYY-MM-DD) to target the latest API version
  // token: process.env.SANITY_SECRET_TOKEN // Only if you want to update content with the client
})

// uses GROQ to query content: https://www.sanity.io/docs/groq
export async function getPosts() {
  const posts = await client.fetch('*[_type == "post"]')
  return posts
}
```