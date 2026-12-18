# Brew Board

A coffee poll: vote for your favourites and watch the counts and the Top 5 change without reloading. The Express API counts one vote per coffee from each browser and never loses a vote.

**Live app:** https://brew-board-coffee-rating-app.onrender.com

**Built for:** Workora Full Stack Development, Task 3 (Coffee Rating Application)

## What it does

- Twelve coffees with live vote counts
- One vote per coffee from each browser; a repeat vote is refused
- Votes show at once and are confirmed by the server
- A Top 5 leaderboard where ties share a rank
- New counts every 10 seconds, without reloading

## Start it on your computer

1. Install Node.js 22 or newer.
2. In this folder, run `npm install`.
3. Run `npm run dev` and open http://localhost:3000.
4. To start again from the original counts, stop the server and run `npm run reset`.

## API

| Method | Address | What it does |
|---|---|---|
| GET | /api/coffees | Every coffee with its votes. `myVote` is true for the ones this voter voted for |
| POST | /api/coffees/:id/vote | One vote. Send the `X-Voter-Id` header. Answers 200, or 400, 404 or 409 |
| GET | /api/leaderboard?limit=5 | The most-voted coffees with their rank (limit 1 to 12) |

Every error comes back as JSON: `{ "error": "what went wrong" }`.

## How I checked it

- Manually tested voting on different coffee cards and checked whether the vote count increased correctly.
- Verified that repeat votes are rejected and the Top 5 leaderboard updates correctly.
- Ran the API checker successfully: 13 of 13 checks passed.

## What this project taught me

I learned how to build REST APIs using Node.js and Express. Implementing one vote per browser and updating the Top 5 leaderboard was challenging. I also learned how to test APIs, store data in JSON files, and deploy a web application using GitHub and Render.
