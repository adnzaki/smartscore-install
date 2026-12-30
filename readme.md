# Important before installation

Because this package is private, you have to ask for Github token in order to pull the image when running docker compose and run this command:
```bash
echo "GITHUB_TOKEN" | docker login ghcr.io -u adnzaki --password-stdin
```

After that, you can run docker compose as usual:
```bash
docker compose -f docker-compose.ghcr.yml up -d
```

**Update to the latest version**:
  ```bash
  docker compose -f docker-compose.ghcr.yml pull app
  docker compose -f docker-compose.ghcr.yml up -d app
  ```
