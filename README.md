# Learning-Docker-First-Project

# 🚀 Step 1 (Part A) — Folder & File Setup

We’ll first prepare the **project structure** and all necessary source files before running Docker. Do this carefully step by step.

---

## 1) Make the main project folder

```bash
mkdir docker-todo
cd docker-todo
```

---

## 2) Create API subfolder

```bash
mkdir api
cd api
```

Now inside `docker-todo/api/` we will create 4 files:

* `package.json`
* `server.js`
* `Dockerfile`
* `.dockerignore`

---

## 3) Create `package.json`

Use a text editor (e.g., `nano package.json`) and paste:

```json
{
  "name": "todo-api",
  "version": "1.0.0",
  "description": "Minimal ToDo API for Docker practice",
  "main": "server.js",
  "type": "module",
  "scripts": {
    "start": "node server.js"
  },
  "dependencies": {
    "cors": "^2.8.5",
    "express": "^4.19.2",
    "morgan": "^1.10.0"
  }
}
```

---

## 4) Create `server.js`

```js
import express from 'express';
import cors from 'cors';
import morgan from 'morgan';

const app = express();
const PORT = process.env.PORT || 3000;

app.use(cors());
app.use(express.json());
app.use(morgan('dev'));

let id = 1;
const todos = [
  { id: id++, text: 'learn docker', done: false },
];

app.get('/health', (req, res) => res.json({ status: 'ok' }));

app.get('/todos', (req, res) => {
  res.json(todos);
});

app.post('/todos', (req, res) => {
  const { text } = req.body || {};
  if (!text || !text.trim()) {
    return res.status(400).json({ error: 'text is required' });
  }
  const todo = { id: id++, text: text.trim(), done: false };
  todos.push(todo);
  res.status(201).json(todo);
});

app.patch('/todos/:id', (req, res) => {
  const todoId = Number(req.params.id);
  const todo = todos.find(t => t.id === todoId);
  if (!todo) return res.status(404).json({ error: 'not found' });
  todo.done = !todo.done;
  res.json(todo);
});

app.delete('/todos/:id', (req, res) => {
  const todoId = Number(req.params.id);
  const idx = todos.findIndex(t => t.id === todoId);
  if (idx === -1) return res.status(404).json({ error: 'not found' });
  const [removed] = todos.splice(idx, 1);
  res.json(removed);
});

app.listen(PORT, () => {
  console.log(`API listening on port ${PORT}`);
});
```

---

## 5) Create `.dockerignore`

```gitignore
node_modules
npm-debug.log
Dockerfile*
.dockerignore
.git
.gitignore
```

---

## 6) Create `Dockerfile`

```Dockerfile
FROM node:20-alpine
WORKDIR /app
COPY package.json ./
RUN npm install --omit=dev
COPY server.js ./
EXPOSE 3000
CMD ["npm", "start"]
```

---

✅ At this point you have the full **folder & file setup** ready.

Your project structure should look like this:

```text
docker-todo/
└─ api/
   ├─ package.json
   ├─ server.js
   ├─ Dockerfile
   └─ .dockerignore
```

---

# 👉 Next (Part B): Build the Docker image and run the container ("live mode").

We will do that once you confirm Part A is done.


🚀 Step 1 (Part B) — Build & Run the Node.js API Container
1) Build the Docker image

From inside the docker-todo/api/ folder:

# Build the image with name todo-api and tag 1.0
docker build -t todo-api:1.0 .


Verify it built successfully:

docker images


You should see todo-api in the list.

2) Run the container
docker run -d \
  --name todo-api \
  --restart unless-stopped \
  -p 3000:3000 \
  todo-api:1.0


Check if it’s running:

docker ps

3) Test the API

Try in your terminal:

# Health check
curl http://localhost:3000/health

# Add a todo
curl -X POST http://localhost:3000/todos \
  -H "Content-Type: application/json" \
  -d '{"text":"practice docker"}'

# List todos
curl http://localhost:3000/todos


Or just open in browser:

http://localhost:3000/health

http://localhost:3000/todos

4) Play with logs and exec
# See logs
docker logs -f todo-api

# Open shell inside container
docker exec -it todo-api sh





