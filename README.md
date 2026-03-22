<div align="center">

# landing-blog

a retro-styled blog and landing page with a windows 98 aesthetic

[![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)](https://nodejs.org)
[![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)](https://expressjs.com)
[![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)](https://mongodb.com)
[![EJS](https://img.shields.io/badge/EJS-B4CA65?style=flat-square&logo=ejs&logoColor=black)](https://ejs.co)
[![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)

</div>

---

a full-stack blog built with the MERN stack (minus React — using EJS for server-side templating instead). styled with 98.css to give it a windows 98 look. has user auth, session management, and an admin dashboard protected behind JWT.

---

## stack

**backend**
- **node.js** — runtime
- **express.js** — routing and middleware
- **mongodb** + **mongoose** — database and ODM

**frontend**
- **ejs** — server-side HTML templating (`express-ejs-layouts`)
- **98.css** — retro windows 98 styling

**auth & sessions**
- **bcrypt** — password hashing
- **jsonwebtoken** — admin dashboard auth
- **express-session** + **connect-mongo** — session storage in mongodb

**utilities**
- **dotenv** — environment variables
- **cookie-parser** — cookie handling
- **method-override** — enables `PUT` and `DELETE` from HTML forms
- **nodemon** — auto-restarts server on file changes (dev only)

---

## setup

```bash
git clone https://github.com/5R4V4N/landing-blog.git
cd landing-blog
npm install
```

create a `.env` file in the root:

```
MONGO_URI=your_mongodb_connection_string
SESSION_SECRET=your_session_secret
JWT_SECRET=your_jwt_secret
PORT=3000
```

---

## running it

```bash
npm start
```

or in dev mode with auto-restart:

```bash
npx nodemon app.js
```

then open `http://localhost:3000`.

---

<div align="center">
made by <a href="https://github.com/5R4V4N">@5R4V4N</a>
</div>
