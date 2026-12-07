# A16 – End-to-End Flow

Name: V. Thamilinpan

## Project Purpose
This project is a student register app. It shows the full flow of data:
HTML front end -> Express server -> Mongoose -> MongoDB Atlas.
A student's name, email and course are sent from the page to the server
and saved in the database.

## How to Run
1. Clone the repo:
   `git clone https://github.com/vijaysanthuru2007-cyber/a16-end-to-end-flow.git`
2. Go to the backend folder: `cd a16-end-to-end-flow/backend`
3. Install packages: `npm install`
4. Copy the example file: `cp .env.example .env`
5. Open `.env` and put your own MongoDB Atlas string in `MONGO_URI`.
6. Start the server: `node server.js`
   You should see "Server running on http://localhost:5000" and "MongoDB connected".
7. Open `frontend/index.html` in the browser.

## API Addresses
| Method | Address | Purpose |
|--------|---------|---------|
| GET | http://localhost:5000/api/status | Check the server and database connection |
| POST | http://localhost:5000/api/students | Add a new student (name, email, course) |

## Flow Diagram
```
 Browser (HTML form)
        |
        |  fetch() request
        v
 Express server (localhost:5000)
        |
        |  Mongoose model (Student)
        v
 MongoDB Atlas (Cluster0, database a16db)
        |
        |  response goes back the same way
        v
 Browser shows the result

 ##Author
   V, Thamilinpan
```