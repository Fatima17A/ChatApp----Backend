# ChatApp Backend

Express, MongoDB, Cloudinary, and Socket.IO backend for ChatApp.

## Run locally

1. Copy `.env.example` to `.env` and fill in the values.
2. Install dependencies with `npm install`.
3. Start the server with `npm run dev` (or `npm start`).

## Environment variables

| Variable | Purpose |
| --- | --- |
| `MONGO_URI` | MongoDB connection string |
| `JWT_SECRET` | Secret used to sign and verify authentication tokens |
| `JWT_EXPIRES_IN` | Authentication token lifetime (default: `15d`) |
| `JWT_COOKIE_EXPIRES_IN` | Authentication cookie lifetime in days (default: `15`) |
| `ADMIN_SECRET_KEY` | Admin login key |
| `CLOUDINARY_CLOUD_NAME` | Cloudinary cloud name |
| `CLOUDINARY_API_KEY` | Cloudinary API key |
| `CLOUDINARY_API_SECRET` | Cloudinary API secret |
| `CLIENT_URL` | Exact frontend origin allowed by HTTP and Socket.IO CORS |
| `NODE_ENV` | Set to `production` when deployed |
| `PORT` | Local server port; hosting providers set this automatically |
| `EMAIL_USERNAME`, `EMAIL_PASSWORD`, `EMAIL_HOST`, `EMAIL_PORT` | Reserved for email integration; the current backend does not send email |

Never commit `.env` or paste secret values into source control.

## Deploy on Render

The included `render.yaml` configures a persistent web service, which supports
the app's Socket.IO connections. Create a Render Blueprint from this GitHub
repository and enter the secret environment variables when prompted. Set
`CLIENT_URL` to the deployed frontend's origin (without a trailing slash).
After deployment, the service health endpoint is `/health`.
