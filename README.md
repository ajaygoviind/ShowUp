# ShowUp
# ShowUp

ShowUp is a small web app that helps a group of friends see who is coming to an activity. Anyone in the group can create an activity and answer **present**, **absent** or **unsure**, with an optional reason.

Built by Ajay Govind Raveendran for the IU course *Project Java and Web Development* (DLBCSPJWD01).

## Features

- Create an activity with a title and a date
- See all activities and everyone's answers in one list
- Answer present, absent or unsure, with an optional reason
- Data is stored in a database, so it is still there after a restart
- Works on desktop and phone screen sizes

## Tech stack

| Part | Technology |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Backend | Node.js, Express |
| Database | SQLite (better-sqlite3) |
| Tests | Jest, supertest |

## Install and run

You need [Node.js](https://nodejs.org) version 22, or 24 and newer, and Git.

```bash
git clone https://github.com/ajaygoviind/ShowUp.git
cd ShowUp
npm install
node index.js
```

Then open <http://localhost:3000> in your browser. Press `Ctrl+C` in the terminal to stop the server.

The database file `showup.db` is created automatically on the first start, with one example activity in it. To start again with fresh data, stop the server and delete that file.

### Run it in GitHub Codespaces

If you don't want to install anything, open the repository on GitHub and choose **Code → Codespaces → Create codespace**. In the terminal, run `npm install` and then `node index.js`. Open the app from the **Ports** tab (port 3000).

## How to use it

1. Type your name at the top of the page.
2. Enter a title and a date, then click **Create**.
3. Click **present**, **absent** or **unsure** next to an activity.
4. Type a reason if you want to, or leave it empty.

## Run the tests

```bash
npm test
```

Four automated tests check the server routes: listing activities, creating an activity, saving an answer, and the error for an unknown activity. They use a temporary database, so your own data is not touched.

## API

| Method | Route | What it does |
|---|---|---|
| GET | `/activities` | Returns all activities with their answers |
| POST | `/activities` | Creates an activity (`title`, `date`, optional `location`) |
| POST | `/activities/:id/rsvp` | Saves an answer (`name`, `status`, optional `reason`) |

## Project structure

```
index.js            server, routes and database setup
public/index.html   the page
public/app.js       browser code: loads activities, sends answers
public/style.css    styling and phone layout
tests/app.test.js   automated tests
```

## Known limits and future ideas

- There is one shared group and no login, so people type their own name.
- Answering twice adds a second answer instead of replacing the first.
- Future ideas: multiple groups, user accounts, support for sports clubs.

## AI assistance

An AI assistant (Claude) was used for guidance, explanations and parts of the code and documentation.
