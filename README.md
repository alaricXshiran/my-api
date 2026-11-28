<!-- README for my-api: shown on the repo's GitHub page -->
# my-api

A small, secured REST API built with **Node.js and Express**, made to practise API security basics: API-key authentication, rate limiting and CORS. Ready to deploy on Heroku-style platforms with the included `Procfile`.

## Features

- **API-key authentication:** every request must send a valid `api-key` header, otherwise it gets `403 Forbidden`
- **Rate limiting:** each IP can make up to 100 requests per 15 minutes
- **CORS:** only the frontend at `http://localhost:3000` is allowed to call the API
- **Config from environment variables** with `dotenv`

## Endpoint

### `GET /greet?name=<name>`

Returns a greeting. `name` is optional and defaults to `World`.

```bash
# Example request (replace the key with your own API_KEY value)
curl -H "api-key: your-secret-key" "http://localhost:3000/greet?name=Alaric"
```

```json
{ "message": "Hello, Alaric!" }
```

Without a valid key:

```json
{ "error": "Invalid API Key" }
```

## Tech stack

Node.js · Express · express-rate-limit · cors · dotenv

## Run locally

You need [Node.js](https://nodejs.org/).

```bash
# Get the code and install packages
git clone https://github.com/alaricXshiran/my-api.git
cd my-api
npm install

# Create a .env file with your settings
echo "API_KEY=your-secret-key" > .env
echo "PORT=3000" >> .env

# Start the server on http://localhost:3000
npm start
```

## Deploy

The `Procfile` (`web: node app.js`) lets you deploy straight to Heroku or similar platforms. Set `API_KEY` in the platform's config variables.
