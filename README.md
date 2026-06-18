# Sanity CMS POC

This repository contains a Sanity Studio proof of concept used to test Sanity CMS content modeling and API consumption from mobile applications.

The repository contains:

* Sanity Studio setup
* Sanity schema definitions
* Example `store` document type
* GROQ and GraphQL API examples

The actual content is not stored in Git. Content is stored remotely in Sanity Content Lake.

---

## Project Structure

```text
schemaTypes/
  store.ts
  index.ts

sanity.config.ts
sanity.cli.ts
package.json
```

Example schema:

```ts
import {defineField, defineType} from 'sanity'

export const store = defineType({
  name: 'store',
  title: 'Store',
  type: 'document',
  fields: [
    defineField({
      name: 'name',
      title: 'Name',
      type: 'string',
    }),
    defineField({
      name: 'address',
      title: 'Address',
      type: 'string',
    }),
    defineField({
      name: 'city',
      title: 'City',
      type: 'string',
    }),
  ],
})
```

---

## Running Sanity Studio Locally

Install dependencies:

```bash
npm install
```

Start Studio:

```bash
npm run dev
```

Open Studio:

```text
http://localhost:3333
```

The local Studio is only the editor/admin UI. It connects to the remote Sanity project and dataset.

Content created in Studio is stored remotely in Sanity Content Lake, not locally and not in Git.

---

## Content Model

The current POC uses one document type:

```text
store
```

Fields:

```text
name
address
city
```

Example published document:

```json
{
  "_id": "store-1",
  "_type": "store",
  "name": "Test Store 1",
  "address": "Main Street 1",
  "city": "Belgrade"
}
```

---

## Sanity API Details

Replace `<PROJECT_ID>` with the project ID from `sanity.config.ts`.

```text
projectId: <PROJECT_ID>
dataset: production
apiVersion: 2025-02-19
```

---

## Testing GROQ API

GROQ endpoint:

```text
https://<PROJECT_ID>.apicdn.sanity.io/v2025-02-19/data/query/production
```

GROQ query:

```groq
*[_type == "store"] {
  "id": _id,
  name,
  address,
  city
}
```

Example `curl` request:

```bash
curl "https://<PROJECT_ID>.apicdn.sanity.io/v2025-02-19/data/query/production?query=*[_type==\"store\"]{\"id\":_id,name,address,city}"
```

Expected response shape:

```json
{
  "result": [
    {
      "id": "store-1",
      "name": "Test Store 1",
      "address": "Main Street 1",
      "city": "Belgrade"
    }
  ]
}
```

---

## Testing GraphQL API

GraphQL requires the Sanity GraphQL schema to be deployed first.

Deploy GraphQL schema:

```bash
npx sanity graphql deploy --playground
```

GraphQL endpoint:

```text
https://<PROJECT_ID>.api.sanity.io/v2025-02-19/graphql/production/default
```

GraphQL query:

```graphql
query Stores {
  allStore {
    id: _id
    name
    address
    city
  }
}
```

Example `curl` request:

```bash
curl -X POST "https://<PROJECT_ID>.api.sanity.io/v2025-02-19/graphql/production/default" \
  -H "Content-Type: application/json" \
  -d '{"query":"query Stores { allStore { id: _id name address city } }"}'
```

Expected response shape:

```json
{
  "data": {
    "allStore": [
      {
        "id": "store-1",
        "name": "Test Store 1",
        "address": "Main Street 1",
        "city": "Belgrade"
      }
    ]
  }
}
```

Note: `allStore` is generated from the Sanity schema after GraphQL deployment. If the schema changes, redeploy the GraphQL schema and verify the generated query fields in GraphQL Playground.

---

## GROQ vs GraphQL Notes

GROQ works directly against Sanity Content Lake and does not require GraphQL schema deployment.

GraphQL requires a generated schema deployment step before it can be queried.

For this POC:

* GROQ is used to test Sanity-native content querying.
* GraphQL is used to compare schema-driven querying.
* Both APIs fetch the same `store` content.

---

## Access Notes

If the dataset is public and only published content is used, mobile apps can call the public API endpoints without Sanity user credentials.

If someone needs to run Studio and edit or publish content, they need access to the Sanity project with their own Sanity account.

Do not share personal Sanity credentials or tokens.

---

## Useful Commands

Start Studio:

```bash
npm run dev
```

Deploy GraphQL schema:

```bash
npx sanity graphql deploy --playground
```

Deploy Studio:

```bash
npx sanity deploy
```
