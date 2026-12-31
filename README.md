# ReviewLake OpenAPI: the reviews API spec for Google, Tripadvisor, Booking.com and 50+ sites

The OpenAPI 3.1 file of the [ReviewLake reviews API](https://docs.reviewlake.io/?utm_source=github&utm_medium=reviewlake-openapi). Use it to generate a client in your
language, import the API into Postman or Insomnia, or give an AI agent the exact endpoints and fields.

**[Get an API key](https://reviewlake.io/contact?utm_source=github&utm_medium=reviewlake-openapi)** · [Docs](https://docs.reviewlake.io/?utm_source=github&utm_medium=reviewlake-openapi) · [API reference](https://docs.reviewlake.io/api-reference?utm_source=github&utm_medium=reviewlake-openapi) · [Review sites](https://docs.reviewlake.io/guides/sites?utm_source=github&utm_medium=reviewlake-openapi)

30 days free, on up to 5 locations across 3 review sites. No card needed.

## The file

- **In this repo:** [`openapi.json`](openapi.json)
- **Always the latest:** [docs.reviewlake.io/openapi.json](https://docs.reviewlake.io/openapi.json?utm_source=github&utm_medium=reviewlake-openapi)

A GitHub Action copies the latest file here every night. When it changed, there's a new commit and a
[release](https://github.com/ReviewLake-io/reviewlake-openapi/releases), so you can see what changed and pin a version.

## Import it into Postman or Insomnia

Choose **Import** and paste this address:

```text
https://docs.reviewlake.io/openapi.json
```

Then set your API key as a bearer token. See
[Authentication](https://docs.reviewlake.io/api-reference/authentication?utm_source=github&utm_medium=reviewlake-openapi).

## Generate a client

A TypeScript client, with [Hey API](https://heyapi.dev):

```sh
npx -p typescript@5 -p @hey-api/openapi-ts openapi-ts -i https://docs.reviewlake.io/openapi.json -o reviewlake
```

For Go, Java, PHP, Ruby, C# and more, give the same address to
[OpenAPI Generator](https://openapi-generator.tech).

## Ready-made clients

| Use it from | How |
|---|---|
| [Node.js / TypeScript](https://github.com/ReviewLake-io/reviewlake-node) | `npm install reviewlake` |
| [Python](https://github.com/ReviewLake-io/reviewlake-python) | `pip install reviewlake` |
| [Claude, Cursor and other AI apps](https://github.com/ReviewLake-io/reviewlake-mcp) | `npx -y @reviewlake/mcp` |
| [n8n](https://github.com/ReviewLake-io/n8n-nodes-reviewlake) | Install `n8n-nodes-reviewlake` under Community Nodes |

## Found a mistake?

The file is generated from the API, so please [open an issue](https://github.com/ReviewLake-io/reviewlake-openapi/issues)
rather than a pull request, or write to [hello@reviewlake.io](mailto:hello@reviewlake.io).

## Licence

[MIT](LICENSE)
