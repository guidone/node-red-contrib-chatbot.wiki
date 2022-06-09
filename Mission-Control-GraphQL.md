With the `MC GraphQL node` it's possible to query the database entity Mission Control is based on.

The endpoint is `http://localhost:1880/graphql` and with a [GraphQL client](https://altair.sirmuel.design/) it's possible to explore queries and mutations.

There are several entities

| Entity | Description | 
|---|---|
| contents | 1 |
| users | 2 |
| admins | 3 |
| messages | 4 |

For example, to fetch

```graphql
query {
  contents(
    limit: 1, 
    order: "reverse:createdAt",
    namespace: "content"
  ) {
    id,
    title,
    body,
    createdAt,
    fields {
      name,
      value
    }
  }
}
```

 