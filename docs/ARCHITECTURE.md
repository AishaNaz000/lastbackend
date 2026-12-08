# Architecture

```mermaid
flowchart LR
  Browser[React + Vite] -->|HTTPS REST /api| Express[Express API on Vercel]
  Express --> Auth[JWT + RBAC middleware]
  Express --> Models[Mongoose models]
  Models --> Atlas[(MongoDB Atlas)]
  Express --> Uploads[Document upload storage]
  Express --> Poll[Polling endpoints]
  Poll --> Browser
```

Frontend and backend are independently deployed Vercel projects. MongoDB Atlas is the shared persistent database. MongoDB Compass connects to the same Atlas cluster using the same database connection URI; data is not separately duplicated into Compass.
