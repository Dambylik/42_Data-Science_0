1. From this directory run:

```bash
docker compose up -d
```

1. Connect with the required command:

```bash
psql -U okapshai -d piscineds -h localhost -W
# enter: mysecretpassword
```

Stopping and cleaning data

```bash
docker compose down
# to remove the volume as well:
docker compose down -v
```

To remove all containers (stopped + running):
```bash
docker rm $(docker ps -aq)
```