<p align="center">
  <a href="http://nestjs.com/" target="blank"><img src="https://nestjs.com/img/logo-small.svg" width="120" alt="Nest Logo" /></a>
</p>

# Execute in dev

1. Clone repo
2. Execute

```
yarn install
```

3. Have Nest CLI installed

```
nmp i -g @nestjs/cli
```

4. Run DB

```
docker-compose up -d
```

5. Rebuild DB with seed

```
http://localhost:3000/api/v2/seed
```
