1. Log into AWS and switch to root (sudo su - ubuntu)
    * in /opt/eff.org/
2. `./certbot renew`
3. Update `.pem` files in nginx.conf (in Frontend)
4. Rebuild Frontend
5. `docker-compose up -d`

Notes:
* if memory runs out, run `docker system prune`