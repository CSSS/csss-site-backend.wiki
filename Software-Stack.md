The csss website uses lots of software, separated between the front and backend:

Backend
- python - https://devguide.python.org/versions/
  - gunicorn - https://gunicorn.org/
  - uvicorn - https://www.uvicorn.org/
  - fastapi - https://fastapi.tiangolo.com/
- nginx - https://www.nginx.com/
- supervisor - http://supervisord.org/
  - TODO: just switch to a systemd service
- certbot - https://certbot.eff.org/
  - You can find the certificate at `/etc/letsencrypt/live/api.sfucsss.org/fullchain.pem`

Frontend
- react