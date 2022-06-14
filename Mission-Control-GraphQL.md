With the `MC GraphQL node` it's possible to query the database entity Mission Control is based on.

The endpoint is `http://localhost:1880/graphql` and with a [GraphQL client](https://altair.sirmuel.design/) it's possible to explore queries and mutations.

There are several entities

| Entity | Description | 
|---|---|
| contents | A generic blog-post like table (i.e. title, body, date, category) with unlimited types custom fields and a generic JSON payload |
| users | Chatbot users with all all contact details filled automatically and with a generic JSON payload and chat context |
| admins | Mission Control administrators with role based permissions |
| messages | Message store |

For example, to fetch the latest context from namespace "content" (including custom fields)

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

 