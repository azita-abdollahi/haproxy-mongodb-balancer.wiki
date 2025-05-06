# Accessing HAProxy Stats

The stats interface provides a real-time view of:

- Backend server status
- Connection counts
- Load distribution
- Health check results

### Access It

- URL: [http://localhost:8404](http://localhost:8404)
- Credentials: `admin / admin123`

### Customize It

You can change:
- Port: `bind *:PORT`
- Auth: `stats auth USER:PASS`
- Refresh interval: `stats refresh 5s`
