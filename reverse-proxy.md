## nginx
### basic
```nginx
location ~ ^/(static|register) {
        proxy_pass http://localhost:5000;
}
```

### advanced
If you want to use your own registration page, since you for example already have a static webpage in `/var/www/html` you can use this setup that only proxies `POST` requests to the application
```nginx
root /var/www/html;

location /static {
    proxy_pass http://localhost:5000;
}

location /register {
    # alias resources/example.html;

    if ($request_method = POST ) {
        proxy_pass http://localhost:5000;
    }
}
```
#### optional
If you want to create/disable/list tokens not just locally, but also over the internet you should also proxy pass the /token location.
```nginx
location /token {
    proxy_pass http://localhost:5000;
}
```
To access this URL you need to send a Authorization Header with your shared secret
```
Authorization: SharedSecret verysecuresecret
```