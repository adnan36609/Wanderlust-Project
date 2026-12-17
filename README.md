# Wanderlust

Wanderlust is a server-rendered travel listing application. Users can browse stays, search and filter listings, and read reviews. Signed-in users can create, edit, and delete listings they own, upload a listing photo, and post or delete reviews. Listings include a single image, price, location, country, category tags, and a Mapbox-mapped location.

The app is an Express/EJS monolith with MongoDB via Mongoose. Images are stored with Cloudinary, locations are geocoded with Mapbox, and authentication uses Passport sessions.

## 1. Overview

### Implemented features

- **Browse and discover listings**
  - Listing grid with image, title, price per night, and location/country.
  - Free-text search across title, description, location, and country (case-insensitive regular-expression match).
  - Category filters for all ten enum values: Trending, Iconic Cities, Luxe, Mountains, Castles, Pools, Camping, Boats, Beaches, and Pet Friendly.
  - A client-side toggle that switches displayed prices between base price and a calculated 18% GST price (INR formatting).

- **Authentication and sessions**
  - Signup, login, and logout.
  - Passport Local strategy with `passport-local-mongoose` for username/password hashing and authentication.
  - Signup automatically logs the user in.
  - MongoDB-backed sessions via `express-session` and `connect-mongo`.
  - Flash messages for success/error feedback and redirect-to-original-URL behavior after login.

- **Listing management (hosts)**
  - Create a listing with title, description, price, location, country, one or more categories, and one uploaded image.
  - Locations are geocoded server-side with Mapbox and stored as GeoJSON `Point` coordinates.
  - Images are uploaded with Multer and stored in Cloudinary; the database keeps the image URL and filename.
  - Listing owners can edit and delete their listings. Edit/delete controls are shown only to the owner.
  - Deleting a listing triggers a Mongoose post hook that deletes associated reviews.

- **Maps**
  - Mapbox geocoding when creating a listing and when running the seed script.
  - A Mapbox GL JS map on the listing detail page with a marker and popup.

- **Reviews**
  - Signed-in users can submit a 1–5 rating and comment for a listing.
  - Reviews appear on the listing page with the author's username and rating.
  - Review authors can delete their own reviews.
  - There is no average-rating calculation, review aggregation, or duplicate-review check.

- **UI**
  - Responsive Bootstrap 5 layout with custom CSS, Font Awesome icons, and Google Fonts.
  - Server-rendered EJS templates with a shared layout, navbar, footer, flash alerts, and a custom error page.
  - Client-side form validation markup for Bootstrap styling; server-side validation is separate.

### Not implemented

There is no booking, reservation, availability/calendar, payment, messaging, or host-dashboard flow. The **Reserve** button on the listing page is a non-interactive button and does not create a booking or reservation. There is no account editing, password reset, email verification, image gallery, or pagination.

## 2. Tech Stack & Architecture

### Stack

| Area | Implementation |
| --- | --- |
| Runtime | Node.js (declared engine `v24.13.0`), CommonJS |
| Web framework | Express 4.21.2 |
| Templating | EJS 5.0.2 with `ejs-mate` 4.0.0 layouts |
| Database/ODM | MongoDB through Mongoose 9.4.1 |
| Sessions | `express-session` 1.19.0 + `connect-mongo` 5.1.0 |
| Authentication | Passport 0.7.0, Passport Local 1.0.0, `passport-local-mongoose` 9.1.0 |
| Validation | Joi 18.2.3 for listing/review request bodies |
| File uploads | Multer 2.2.0 + `multer-storage-cloudinary` 4.0.0 + Cloudinary 1.41.3 |
| Maps | `@mapbox/mapbox-sdk` 0.16.2 geocoding (server-side); Mapbox GL JS v2.15.0 (client-side via CDN) |
| Front-end | Bootstrap 5.3.8 and Font Awesome 6.7.2 via CDN; custom CSS/vanilla JS in `public/` |
| Tests/lint | None configured; `npm test` is a placeholder that exits with code 1 |

### Architecture

The project follows a conventional server-rendered MVC layout:

- **Models** (`models/`) define Mongoose schemas and relationships: `Listing` (with review and owner references), `Review`, and `User`.
- **Routes** (`routes/`) define paths, HTTP methods, and middleware chains.
- **Controllers** (`controller/`) contain the request handlers and business logic.
- **Views** (`views/`) contain EJS templates; `layouts/boilerplate.ejs` provides the shared HTML shell.
- **Middleware** (`middleware.js`) contains validation, authentication, ownership, and redirect logic.
- **Utilities** (`utils/`) contain async error forwarding and a small `ExpressError` class.

Request flow:

1. Express serves static files from `public/` and renders EJS responses.
2. Session, flash, and Passport middleware load the current user and flash messages; `currentUser`, `success`, `error`, and `searchQuery` are exposed to views.
3. A router matches the path and runs auth/validation/ownership middleware where required.
4. The controller queries Mongoose, geocodes or uploads files as needed, then renders a page or redirects.
5. Unmatched routes produce a 404 `ExpressError`; the final error middleware renders `error.ejs` with the error status/message.

Forms use POST with method override (`?_method=PUT` or `?_method=DELETE`) via `method-override`.

Authentication and sessions:

- Passport uses the Local strategy with `User.authenticate()`; users are serialized/deserialized by username through `User.findByUsername`.
- Sessions are stored in MongoDB with a 7-day cookie (`httpOnly` only; `secure` and `sameSite` are not set).
- Signup creates a user with `User.register()` and then calls `req.login()`. Login uses Passport and redirects to the saved URL or `/listings`.
- The `User` schema declares a required `email` and uses the `passport-local-mongoose` plugin for username, password hash, and salt.

External services:

- **Cloudinary**: image storage. Uploads use the fixed folder `wanderlust_dev` and allow PNG, JPG, and JPEG.
- **Mapbox**: server-side forward geocoding for listing creation/seeding, and client-side Mapbox GL JS for the detail map. The same `MAP_TOKEN` is used for both.

### Routes

| Method | Path | Notes |
| --- | --- | --- |
| GET | `/` | Redirects to `/listings` |
| GET | `/listings` | List/search/filter listings |
| POST | `/listings` | Auth required; single image upload; Joi validation |
| GET | `/listings/new` | Auth required |
| GET | `/listings/:id` | Public listing detail |
| GET | `/listings/:id/edit` | Auth + listing owner |
| PUT | `/listings/:id` | Auth + owner; optional image upload; Joi validation |
| DELETE | `/listings/:id` | Auth + owner |
| POST | `/listings/:id/reviews` | Auth required; Joi validation |
| DELETE | `/listings/:id/reviews/:reviewId` | Auth + review author |
| GET/POST | `/signup` | Signup form / create user and log in |
| GET/POST | `/login` | Login form / Passport Local authentication |
| GET | `/logout` | Logs out and redirects to `/listings` |

There is no JSON API; responses are rendered HTML pages or redirects.

## 3. Project Structure

```text
Wanderlust/
├── app.js                     # Entry point: Express setup, DB/session/Passport config, routers, error handling
├── package.json               # Dependencies and scripts (no start/seed script)
├── package-lock.json          # Locked dependency tree
├── .env                       # Local secrets/config; gitignored, not tracked
├── .gitignore                 # Ignores .env and node_modules/
├── cloudConfig.js             # Cloudinary config and Multer Cloudinary storage
├── schema.js                  # Joi schemas for listing and review bodies
├── middleware.js              # Listing/review validation, auth, ownership, redirect URL
├── models/
│   ├── listing.js             # Listing schema, refs, delete cascade for reviews
│   ├── review.js              # Review schema (rating 1–5, comment, author, date)
│   └── user.js                # User schema (required email) + passport-local-mongoose plugin
├── controller/
│   ├── listing.js             # Index/search/filter, show, create, edit form, update, delete
│   ├── review.js              # Create/delete review
│   └── user.js                # Signup, login, logout
├── routes/
│   ├── listing.js             # /listings CRUD routes
│   ├── review.js              # /listings/:id/reviews routes
│   └── user.js                # /signup, /login, /logout
├── views/
│   ├── layouts/boilerplate.ejs# Shared layout, head, navbar/footer inclusion, scripts
│   ├── includes/
│   │   ├── navbar.ejs         # Search, host CTA, auth links
│   │   ├── footer.ejs         # Footer links/social links
│   │   └── flash.ejs          # Success/error alert rendering
│   ├── listings/
│   │   ├── index.ejs          # Filters, GST toggle, listing grid
│   │   ├── new.ejs            # Create-listing form
│   │   ├── edit.ejs           # Edit-listing form
│   │   └── show.ejs           # Detail, map, owner actions, review form/list
│   ├── users/
│   │   ├── signup.ejs         # Signup form
│   │   └── login.ejs          # Login form
│   └── error.ejs              # Error page
├── public/
│   ├── CSS/                   # style, filter, navbar, footer, rating, maps, show
│   ├── JS/                    # script.js (form validation), map.js (Mapbox GL)
│   └── images/                # favicon assets
└── init/
    ├── index.js               # Destructive seed: clears listings, geocodes, inserts samples
    └── data.js                # 12 sample listings
```

`node_modules/` is installed locally and omitted above. There is no root `index.js`; `package.json` still declares `"main": "index.js"`.

## 4. Setup & Usage

### Prerequisites

- Node.js **v24.13.0** as declared in `package.json` engines, plus npm.
- A reachable MongoDB instance; the connection string is supplied through `ATLASDB_URL` (the variable name suggests MongoDB Atlas, but any Mongo URI accepted by Mongoose works).
- A Mapbox account/token for geocoding and the detail map.
- A Cloudinary account and credentials for image uploads.
- No frontend/build step: CSS/JS are served statically from `public/`.

### Install

From the project root:

```bash
npm install
```

`npm ci` can be used instead to install from the committed `package-lock.json`.

### Environment variables

Create a root `.env` file (it is gitignored). The repo does not provide a `.env.example`.

| Variable | Required | Purpose |
| --- | --- | --- |
| `ATLASDB_URL` | Yes | MongoDB connection string used by the app and seed script |
| `SECRET` | Yes | Session secret for `express-session`/`connect-mongo` |
| `MAP_TOKEN` | Yes | Mapbox token for server geocoding and client-side Mapbox GL |
| `CLOUD_NAME` | Yes | Cloudinary cloud name |
| `CLOUD_API_KEY` | Yes | Cloudinary API key |
| `CLOUD_API_SECRET` | Yes | Cloudinary API secret |
| `PORT` | No | HTTP port; defaults to `8080` |
| `NODE_ENV` | No | When not `production`, the app loads `.env` via dotenv; in production it expects environment variables to be supplied externally |

Example format (placeholders only):

```dotenv
PORT=8080
NODE_ENV=development
ATLASDB_URL=<mongodb-connection-string>
SECRET=<long-random-session-secret>
MAP_TOKEN=<mapbox-token>
CLOUD_NAME=<cloudinary-cloud-name>
CLOUD_API_KEY=<cloudinary-api-key>
CLOUD_API_SECRET=<cloudinary-api-secret>
```

Do not commit `.env` or real credentials. The app uses `ATLASDB_URL` for Mongoose and the session store, `SECRET` for session signing, `MAP_TOKEN` for Mapbox, and the three Cloudinary variables for uploads.

### Seed data (optional)

There is no `npm run seed` script. Run the seed script directly after creating at least one user through the signup form:

```bash
node init/index.js
```

Behavior:

- Connects using `ATLASDB_URL` and loads `../.env` explicitly.
- Deletes **all** listings before inserting sample data.
- Uses the first user in the database as the owner of every listing.
- Geocodes each sample location/country with Mapbox, assigns the returned geometry, and inserts the records.
- Closes the Mongo connection when finished.
- If no user exists, it logs that no user was found and exits after having cleared listings.
- If geocoding fails, there is no transaction/fallback; listings may already be cleared.
- Re-running clears and replaces the listing collection.

Sample data lives in `init/data.js`: 12 listings with direct Unsplash image URLs and no reviews. It is not wired into Cloudinary, so those URLs are external image links rather than Cloudinary assets.

### Run the server

There is no `npm start` script and no root `index.js`. Start the app directly:

```bash
node app.js
```

The server listens on `process.env.PORT` or `8080` and prints the listening port. Open:

```text
http://localhost:8080
```

`GET /` redirects to `/listings`. The app starts listening only after a successful Mongo connection; if the connection fails, the error is logged and the server does not start.

### Common usage

1. Open `/listings` to browse. Use the navbar search or a category filter to narrow results.
2. Sign up or log in. Signup logs you in automatically; login redirects to the originally requested page when available.
3. Click **Become a host**, fill the listing form, and upload one image. The location is geocoded on submit.
4. Open a listing to see details, the map, price, owner, and reviews.
5. As the listing owner, use **Edit listing** / **Delete listing**. As a signed-in user, submit a review; review authors can delete their reviews.
6. Use the tax toggle on the listing grid to view prices with the hardcoded 18% GST markup.

## 5. Limitations & Future Scope

### Project and deployment

- No `start` or `seed` npm script; `package.json` declares `"main": "index.js"`, but no root `index.js` exists. Use `node app.js` and `node init/index.js` directly. There are also no database migrations.
- No test suite: `npm test` prints an error and exits 1. No lint, formatter, CI, or type-checking configuration is present.
- No Dockerfile, deployment configuration, production environment template, or documented deployment URL/hosting target.
- No `.env.example`; secrets and connection strings must be supplied by the operator. In `production`, dotenv is not loaded, so environment variables must be set externally.
- Hardcoded values include public DNS servers (`8.8.8.8`, `8.8.4.4`), the Cloudinary folder `wanderlust_dev`, INR/`₹` formatting, and an 18% GST markup. These are not configurable.
- `cookie-parser` and `bootstrap-icons` are declared in `package.json` but not referenced in application code.
- Package metadata is incomplete (empty description/author/keywords; package name `phase-1---a`).

### Security and authentication

- Signup/login password inputs use `type="text"` rather than `type="password"`, so passwords are not masked in the UI.
- No CSRF protection on state-changing routes, no rate limiting or account lockout, no Helmet/security-header middleware, and no HTTPS enforcement or reverse-proxy configuration.
- The session cookie is `httpOnly` only; `secure` and `sameSite` are not set. It has a 7-day expiry, and `saveUninitialized` is `true`, so sessions can be created for visitors.
- Logout is a GET route. There is no password reset, email verification, account editing, or password-confirmation field.
- The `User` schema requires email but does not declare it unique or validate its format; application code does not define password rules beyond `passport-local-mongoose`.
- The error page renders `err.message`, so internal error text can be exposed depending on the error.
- A single `MAP_TOKEN` is used for both server-side geocoding and the client-side Mapbox GL map (it is rendered into the listing page), with no separate public/secret token configuration.

### Validation and data handling

- Joi validates listing and review bodies, but signup is not Joi-validated.
- Listing creation requires an uploaded file in practice because the controller reads `req.file.path`/`req.file.filename`; the Joi schema allows an empty/null image, so a submission without a file fails server-side.
- Mapbox geocoding assumes the first result exists. If Mapbox returns no feature, creation/seed fails; there is no fallback coordinates or user-facing geocoding error.
- Ownership middleware (`isOwner`, `isReviewAuthor`) does not handle a missing listing/review cleanly; it can throw rather than returning a 404.
- Search builds a `RegExp` directly from user input without escaping, so regex metacharacters are interpreted; results are not paginated or sorted.
- There is no duplicate-review prevention.
- The edit form does not submit geometry; editing location/country normally leaves the stored coordinates unchanged, so the map may remain at the old location.
- Replacing a listing image does not delete the previous Cloudinary asset, which can leave orphaned files.
- Uploads have no configured file-size limit; allowed formats are enforced by Cloudinary (`png`, `jpg`, `jpeg`).
- The GST toggle is client-side only; no tax is stored or calculated server-side.

### Feature gaps and seed behavior

- No booking/reservation, availability/calendar, payment, or host-dashboard functionality. The **Reserve** button does nothing.
- Only one image per listing is supported; there is no gallery, multiple photos, or image reordering.
- Reviews are stored individually; there is no average rating, rating summary, or review aggregation on listings.
- There is no pagination, sorting, or search suggestions.
- The seed script is destructive, requires an existing user, uses the first user as owner, seeds no users/reviews, and uses direct Unsplash image URLs rather than Cloudinary. It clears listings before inserting, so re-running resets the collection.
- If the seed runs without a user or a geocoding failure occurs, it can leave the listing collection cleared without inserting replacement data.

### Suggested improvements (not implemented)

Add `start`/`seed` scripts and a `.env.example`; configure tests/lint/CI and deployment/HTTPS settings; add CSRF, Helmet/security headers, rate limiting, and secure/SameSite cookies; enforce password/email validation and password masking; add geocoding fallbacks and cleaner 404 handling; add image size/type limits and Cloudinary cleanup; add average ratings, pagination/sorting, and a booking/availability flow if that is intended.
