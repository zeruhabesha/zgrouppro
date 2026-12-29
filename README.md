# Z-Group full-stack app

The Z-Group company promotion website and its API in one repository.

## Features

- Public pages for companies and promotions
- Login and admin features
- SMS through Twilio and Clickatell

## Built with

React, Tailwind CSS, Express, MongoDB (Mongoose), Twilio

## Getting started

This is an older version. The root `package.json` has a stray comma that stops `npm install`, so it needs a small fix before the API can run. For a working setup, use the newer repositories below.

The API starts from `server.js` and reads these variables from `.env`:

| Variable | What it is for |
| --- | --- |
| `MONGO_URI` | MongoDB connection string |
| `JWT_SECRET, JWT_EXPIRES` | Secret and lifetime for login tokens |
| `TWILIO_ACCOUNT_SID, TWILIO_AUTH_TOKEN, TWILIO_PHONE_NUMBER` | Twilio settings for SMS |
| `CLICKATELL_API_KEY` | Clickatell key for SMS |
| `PORT` | API port (default 3005) |

Keep your `.env` file out of Git.

## Project structure

| Path | Contents |
| --- | --- |
| `client/` | React client |
| `server.js` | API entry point |
| `models/` | Database models |
| `routes/` | API routes |

## Related

- [zgroup-backend](https://github.com/zeruhabesha/zgroup-backend): the newer API
- [zgroup-promotion](https://github.com/zeruhabesha/zgroup-promotion): the newer website
