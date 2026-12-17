# MongoDB Practice Zone

A browser workspace for learning MongoDB. Students run commands in an editor, inspect JSON results and return to their own practice database between sessions. Administrators manage enrollment options and inspect student work.

## Try a short exercise

In a disposable student workspace, insert a document and query it by topic.

```js
db.lessons.insertOne({ topic: "Indexes", minutes: 15 })
db.lessons.find({ topic: "Indexes" })
```

Check the returned document for the generated `_id`. Change the topic in the filter and compare the results.

## Local development

Use Node.js, npm and a dedicated MongoDB test instance. Set `MONGO_URI` in the server environment before startup. Keep database credentials out of version control.

From the repository root, install each package's dependencies.

```sh
npm --prefix server install
npm --prefix client install
```

Run `npm run dev:server` in one terminal and `npm run dev:client` in another. Open the URL printed by Vite, normally [localhost:5173](http://localhost:5173).

## Application map

| Component | Responsibility |
| --- | --- |
| [React client](client/src/App.tsx) | Sign-up, editor, result viewer and admin interface |
| [API server](server/src/index.ts) | HTTP entry point for the learning workspace |
| [Database layer](server/src/db.ts) | MongoDB connection configuration |
| [Vercel configuration](vercel.json) | Deployment routing for the web app and [API entry point](api/index.js) |

## Classroom use

Use sample data and a database account restricted to the practice environment. Review administrative access and replace any default credentials before sharing a deployment. For Vercel, configure `MONGO_URI` in the project's environment settings.
