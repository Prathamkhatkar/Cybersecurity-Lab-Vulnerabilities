# Web Vulnerability Lab — Juice Shop & DVWA

This is a short, reproducible lab for practicing basic web vulnerabilities locally using Docker.

## How to run
1. Start targets:
   - Juice Shop: `sudo docker run --rm -d --name juice-shop -p 3000:3000 bkimminich/juice-shop`
   - DVWA: `sudo docker run --rm -d --name dvwa -p 8080:80 vulnerables/web-dvwa`
2. Open in browser:
   - Juice Shop: http://localhost:3000
   - DVWA: http://localhost:8080 (login: admin / password)
3. Evidence is stored in the `evidence/screenshots/` folder (included in this package).
