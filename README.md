<p align="center">
  <img src="banner.svg?v=1" width="100%" alt="UniEvent: one place to find, create and join student-led events at AAU Copenhagen" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Node.js-Express_5-3fb950?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js and Express" />
  <img src="https://img.shields.io/badge/MongoDB-Atlas-ffa657?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB Atlas" />
  <img src="https://img.shields.io/badge/Tests-Jest-56d4dd?style=for-the-badge&logo=jest&logoColor=white" alt="Jest" />
  <img src="https://img.shields.io/badge/Semester-2nd_·_team_of_7-e8743b?style=for-the-badge" alt="2nd semester, team of 7" />
</p>

---

### <img src="https://api.iconify.design/lucide/target.svg?color=%23e8743b" width="22" height="22" /> The problem

Student events at AAU Copenhagen are spread across Discord, Facebook, Instagram and posters. They get missed, and fewer people show up.

We surveyed **26 software students**: **65%** want to join social events, but **more than half** find it hard to find information about them. Interviews with students and event organizers confirmed it: the information exists, but there is no single place for it.

**UniEvent** is a web platform where students log in with their student account and can **find, create and join** student-led events in one place.

Built as the 2nd-semester project **"A larger program developed by a group"** in the Software programme at Aalborg University Copenhagen, under the semester theme *Improving the study environment at AAU Copenhagen*.

---

### <img src="https://api.iconify.design/lucide/sparkles.svg?color=%23e8743b" width="22" height="22" /> Features

- **Login** with student email; the header shows your name
- **Event overview** split into sections: *Attending*, *My events*, *Upcoming*, *Newly added*, *Past* and *My past events*
- **Semester visibility**: an event can be shown to everyone or only to selected semesters
- **Calendar** with a **monthly** view (up to 5 events per day) and a **weekly** view with hourly slots from 06:00 to 23:00
- **Event details** in a pop-up, with an **Attend / Unattend** button that updates instantly and shows who is attending
- **Create, edit and delete** your own events (edit and delete are only shown to the organizer)
- **Search** by title or description, and **category filters** that are remembered between visits

<p align="center">
  <img src="screens.svg?v=1" width="100%" alt="Screens: login, calendar and create event" />
</p>

---

### <img src="https://api.iconify.design/lucide/layers.svg?color=%23e8743b" width="22" height="22" /> Architecture

<p align="center">
  <img src="architecture.svg?v=1" width="100%" alt="Architecture: browser, Express server, MongoDB Atlas" />
</p>

UniEvent is a classic **three-tier web application**:

- **Frontend:** plain HTML, CSS and JavaScript, no framework. Each page has its own script that calls the backend with `fetch` and builds the page with the DOM.
- **Backend:** a **Node.js + Express 5** REST API. `server.js` sets up the middleware (`cors`, `express.json`), mounts the routes and only starts listening **after** the database connection succeeds.
- **Database:** **MongoDB Atlas** with two collections, `users` and `events`, accessed with the official MongoDB driver. `db.js` creates **one shared client** that the whole app reuses, instead of reconnecting on every request.

The backend follows a **routes → controllers** split: route files only map URLs to functions, and all logic lives in the controllers.

<details>
<summary><b>Project structure</b></summary>
<br/>

```text
AAU-Student-event-page/
├── backend/
│   ├── server.js              # Express app: middleware, routes, starts after DB connects
│   ├── config.js              # Port, Mongo URI, DB and collection names (from .env)
│   ├── db.js                  # One shared MongoClient: connectDB() and getDB()
│   ├── routes/
│   │   ├── authRoutes.js      # POST /api/login
│   │   └── eventRoutes.js     # /api/events CRUD + attend
│   └── controllers/
│       ├── authController.js  # login()
│       └── eventController.js # getAll, getById, create, update, delete, toggleAttendance
├── public/
│   ├── login_page.html · event_overview.html · calendar.html · create_events.html
│   ├── css/                   # One stylesheet per page + shared variables, header/footer, tags
│   └── js/
│       ├── login_handler.js   # Login + saves the user in localStorage
│       ├── eventOverview.js   # Fetches events, sorts them into sections, renders cards
│       ├── calendar.js        # Monthly and weekly calendar
│       ├── event_details.js   # Pop-up, attend button, edit/delete, toasts
│       ├── createEvent.js     # Create and edit form (POST or PATCH)
│       ├── filter.js          # Category filter panel
│       └── validateEvent.js   # Form validation, shared with the Jest tests
├── tests/
│   ├── validateEvent.test.js  # 8 tests
│   └── authController.test.js # 1 test with a mocked database
├── .env.example
└── package.json
```

</details>

---

### <img src="https://api.iconify.design/lucide/route.svg?color=%23e8743b" width="22" height="22" /> REST API

<p align="center">
  <img src="api.svg?v=1" width="100%" alt="REST API endpoints" />
</p>

Example: joining an event.

```http
PATCH /api/events/665f1c…/attend
Content-Type: application/json

{ "userId": "6650a1…" }
```

```json
{
  "title": "Board game night",
  "attending": ["6650a1…", "6650b2…"],
  "attendeeNames": ["Marius Hansen", "Freya Hansen"]
}
```

---

### <img src="https://api.iconify.design/lucide/git-pull-request-arrow.svg?color=%23e8743b" width="22" height="22" /> Request flow: attending an event

<p align="center">
  <img src="attend-flow.svg?v=1" width="100%" alt="Sequence diagram for attending an event" />
</p>

One endpoint handles both **attend** and **unattend**. `toggleAttendance()` looks up the event, checks whether your id is already in the `attending` array, adds or removes it, saves the array with `$set`, then looks up the names of everyone attending with `$in`. The frontend uses the response to update the button, the attendee count and the list **without reloading the page**, and also updates its local copy of the events so the cards stay in sync.

---

### <img src="https://api.iconify.design/lucide/database.svg?color=%23e8743b" width="22" height="22" /> Data model and the aggregation pipeline

Two collections:

| Collection | Main fields |
|---|---|
| `users` | `_id`, `name`, `email`, `password`, `semester` |
| `events` | `title`, `description`, `date`, `startTime`, `endTime`, `location`, `organizer`, `organizerId`, `creatorSemester`, `imageUrl`, `categories[]`, `visibility[]`, `attending[]` (user ids) |

Events store **only the ids** of attendees. To show names on the cards, `GET /api/events` joins the two collections in one database query:

<p align="center">
  <img src="aggregation.svg?v=1" width="100%" alt="MongoDB aggregation pipeline: addFields, lookup, project" />
</p>

```js
db.collection("events").aggregate([
  { $addFields: {                      // ids are stored as strings, _id is an ObjectId
      attendingObjectIds: { $map: {
        input: { $ifNull: ["$attending", []] }, as: "id",
        in: { $cond: [{ $eq: [{ $type: "$$id" }, "string"] }, { $toObjectId: "$$id" }, "$$id"] }
  } } } },
  { $lookup: { from: "users", localField: "attendingObjectIds",
               foreignField: "_id", as: "attendeeDetails" } },
  { $project: { title: 1, date: 1, /* … */ attendeeNames: "$attendeeDetails.name" } }
]);
```

The `$addFields` stage is there because the frontend sends user ids as **strings**, while `_id` in `users` is an **ObjectId**. Without converting them first, `$lookup` would find no matches.

---

### <img src="https://api.iconify.design/lucide/monitor.svg?color=%23e8743b" width="22" height="22" /> Frontend logic

- **Who is logged in:** after a successful login, the user's id, name and semester are saved in `localStorage`, so every page knows who you are.
- **Sections:** `distributeEvents()` sorts all events into the six sections by date, by whether you attend or organize them, and by **semester visibility** (`ALL`, or a list of semesters).
- **Search and filters:** `filterEvents()` combines the selected categories with the search text (title or description). The selected categories are saved in `localStorage`.
- **Calendar:** builds a month grid (empty cells before the 1st, today highlighted, events as coloured "pills" by category) or a week grid with hourly slots.
- **Form validation** (`validateEvent.js`), run before anything is sent:
  - title is required, max 50 characters; organizer max 30 characters
  - the date must be **tomorrow or later**
  - start and end time are required, and the end must be after the start
  - **1 to 3** categories

---

### <img src="https://api.iconify.design/lucide/flask-conical.svg?color=%23e8743b" width="22" height="22" /> Testing

```bash
npm test
```

**9 Jest unit tests:**

- **`validateEvent` (8 tests):** a valid event passes, plus rejection of an empty or whitespace-only title, an end time before or equal to the start time, a date in the past, no categories, and several errors collected at once.
- **`login()` (1 test):** the database module is replaced with `jest.mock()`, and `getDB()` returns a fake object whose `findOne` resolves to a fake user. The test checks that `login()` answers with status **200**, without touching a real database.

`validateEvent.js` works in **both** the browser and Node, so the same function is used by the form and the tests:

```js
if (typeof module !== "undefined" && module.exports) {
  module.exports = validateEvent;
}
```

On top of the unit tests, we ran **Think-Aloud usability tests** with students and an accessibility and UX evaluation.

---

### <img src="https://api.iconify.design/lucide/pencil-ruler.svg?color=%23e8743b" width="22" height="22" /> Design process

<p align="center">
  <img src="process.svg?v=1" width="100%" alt="Design process: survey, interviews, LoFi, HiFi, Think-Aloud, build and test" />
</p>

We started from real users, not from code: a survey and interviews to understand the problem, **paper prototypes** tested with students, a **high-fidelity Figma prototype** refined from their feedback, **Think-Aloud** usability tests, and only then the implementation.

---

### <img src="https://api.iconify.design/lucide/shield-alert.svg?color=%23e8743b" width="22" height="22" /> Security review

This is a student prototype, and it was built to work, not to be secure. Looking back at the code with what I know now, these are the issues I would fix first:

<p align="center">
  <img src="security.svg?v=1" width="100%" alt="Security review: seven issues with risk level and fix" />
</p>

The biggest lesson: **anything checked only in the browser can be skipped.** Hiding the edit button or validating a form in JavaScript is good for the user, but the server has to check identity, ownership and input itself.

---

### <img src="https://api.iconify.design/lucide/terminal.svg?color=%23e8743b" width="22" height="22" /> Run it locally

You need **Node.js** and a **MongoDB** database (for example a free MongoDB Atlas cluster).

```bash
npm install
cp .env.example .env     # then add your MONGO_URI
npm start                # API on http://localhost:3000
```

Then open `public/login_page.html` with a static server such as VS Code **Live Server**. The `users` collection needs at least one user with `name`, `email`, `password` and `semester`.

---

### <img src="https://api.iconify.design/lucide/graduation-cap.svg?color=%23e8743b" width="22" height="22" /> What I learned

- Building a full-stack web app with a **REST API** and a cloud database
- Designing documents in **MongoDB** and joining collections with an **aggregation pipeline**
- Structuring a backend into **routes, controllers and a shared DB module**
- **Unit testing** with Jest, including **mocking** a database
- **User-centred design:** surveys, interviews, LoFi and HiFi prototypes, Think-Aloud tests
- Working in a **team of 7** with Git and GitHub
- Why **security has to live on the server** (see the review above)

### <img src="https://api.iconify.design/lucide/user.svg?color=%23e8743b" width="22" height="22" /> My role

<!-- Edit this so it matches exactly what you did -->
I worked on the calendar UI, the search and filtering, and the MongoDB aggregations, including the `$lookup` that joins events with user data.

---

<p align="center"><sub>Group project by Abdulhady Ghabour, Aisha Amakaak, Filip Sukhanov, Freya Hedegaard Hansen, Japjot Singh, Marius Piasecki Frey Hansen and Marzia Yousofi · Supervisor: Andres Masegosa · Aalborg University Copenhagen, 2026</sub></p>
