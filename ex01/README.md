Run pgAdmin in Docker

1. From this directory run:

```bash
docker compose up -d
```

2. Open pgAdmin in your browser: http://localhost:8080
   - Default login (from `docker-compose.yml` below):
     - Email: admin@local
     - Password: admin

3. Add a new Server in pgAdmin:
   - General -> Name: piscineds (any name you like)
   - Connection -> Host name/address: host.docker.internal
   - Port: 5432
   - Maintenance database: postgres or piscineds
   - Username: okapshai
   - Password: mysecretpassword

Notes: If your Postgres instance is running on the host and `ex00/docker-compose.yml` maps port 5432 to the host (it does), `host.docker.internal:5432` is the simplest address from inside the pgAdmin container. If you run pgAdmin on the host instead, use `localhost:5432`.

Option B — Use a native GUI
- DBeaver (cross-platform): free and powerful. Create a new PostgreSQL connection using the connection information above.
- Postico (macOS native, paid): simple and fast. Use the same connection info.
- TablePlus (macOS): paid but popular.

Tips for browsing data
- After connecting, expand Databases → piscineds → Schemas → public → Tables.
- Use the table viewer to sort/filter by `id` or run SQL queries like:

```sql
SELECT * FROM your_table WHERE id = 1;
```

Files in this folder
- `docker-compose.yml` — optional: runs pgAdmin 4 (web UI) on port 8080 and persists its data in a named volume.

Security note
- The `pgAdmin` container uses a simple default admin account (admin@local / admin) in this example to make setup fast. For production or campus submissions that will be shared, choose stronger credentials.

If you want, I can:
- Preconfigure pgAdmin to auto-register your server (I can add an initialization script), or
- Provide instructions to connect pgAdmin to a Postgres container in `ex00` by creating a user-defined network.
