# Important before installation

## Configuration
Rename `env.example` to `.env` and fill out the necessary configurations like database name, database username, database password, random secret strings, default admin username, email and password, etc.

## Run the app
```bash
docker compose up -d
```

## **Update to the latest version**:
  ```bash
  docker compose pull app
  docker compose up -d app
  ```
