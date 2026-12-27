# Stork

Stork is a SvelteKit app for browsing news articles. It reads articles from MongoDB, shows their
locations on a rotating globe, and lists headlines that link to the original articles. The list can
be filtered by date range.

[Project case study](https://aidanyoung.dev/projects/stork)

## Run locally

You need Node.js 22, npm, and access to a running MongoDB instance.

Install dependencies from the repository root:

```sh
npm ci
```

Create a `.env` file in the repository root and set `MONGO_URL` to your MongoDB connection string.
For a local instance listening on the default port without authentication:

```dotenv
MONGO_URL=mongodb://127.0.0.1:27017
```

Stork reads from the `news` database. Store articles in collections named for the date they contain,
using `MM/DD/YYYY` (for example, `01/15/2025`). Use today's date to populate the default article list.
To populate the globe, also provide articles for the previous day. On the first day of a month, the
globe's current date lookup uses day `00` instead.

Article documents use `title`, `author`, `date`, `img`, `href`, `source`, `coordinates`, and
`sentiment`. Set `href` to the original article URL, `img` to the image URL, and `coordinates` to
`[longitude, latitude]`. The repository does not include seed data or a script to populate MongoDB.

Start the development server and open the URL printed by Vite:

```sh
npm run dev
```

## Production build

Set `MONGO_URL` before building. SvelteKit reads it at build time.

```sh
npm run build
npm start
```
