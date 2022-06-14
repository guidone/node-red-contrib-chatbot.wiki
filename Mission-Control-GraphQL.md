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

## Creating a token

In order to access and explore the GraphQL server with clients like [Altair](https://altair.sirmuel.design/) is necessary to create an access token and use it with basic authentication

* Go to Mission Control ➡️ Configuration ➡️ Access token and create and access token
* Copy the access token
* Open the "Headers" section in Altair client (left toolbar) and create and header named "Authorization" with value "Bearer <the-token-just-created>"

## Content entity

**Contents** is a blog-post-like table with some fields like title, body, language, category and some custom multi-purpose fields (like custom fields and JSON payload) that can be used in multiple situations.

![Contents section in MissionControl](https://raw.githubusercontent.com/guidone/node-red-contrib-chatbot/master/docs/images/content.gif)

| Field | Type |Description | 
|---|---|---|
| id | number | Unique id for the content |
| title | string | The title of the content |
| language | string | Two ISO letters defining the language of the content |
| namespace | string | A string defining the namespace this content belongs to. Default is "content" and can be anything, only contents with namespace "content" will be listed in the content post section. In order to show different namespaces a dedicated plugin is required. |
| body | string | The body of the content |
| id | number | Unique id for the content |
| slug | string | It's the unique identifier for this content, a kind of external and readable primary key. Can be used, for example, for multi language support |
| payload | string / json | A generic JSON payload, can contain anything |
| chatbotId | string | The unique identifier of the chatbot this content belongs to. By default the `MC Content node` only searches for contents within the same chatbot (Mission Control can handle multiple bots) |
| cratedAt | date | Creation date |
| modifiedAt | date | Modification date |
| categoryId | number | Id of the category | 


 