## Cursor Cloud specific instructions

This is a minimal zero-dependency Node.js static file server. There is no `package.json`, no build step, no linter, and no test framework.

### Running the application

```
node server.js <port>
```

Example: `node server.js 8888` starts the server at `http://localhost:8888`.

### Key notes

- The server uses only Node.js built-ins (`http`, `fs`, `url`) — no `npm install` is needed.
- Static files are served from the `./public/` directory.
- The root path `/` serves `public/index.html` by default.
- There are no automated tests, no linter, and no build commands in this project.
- Comments in the source code are in Chinese.
