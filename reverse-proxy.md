## nginx
### basic
```nginx
location /register {
        proxy_pass http://localhost:5000;
}
```

### advanced
If you want to use your own registration page, since you for example already have a static webpage in `/var/www/html` you can use this setup that only proxies `POST` requests to the application
```nginx
root /var/www/html;

location / {
    # rewrite urls from /page.html to /page
    rewrite ^(/.*)\.html(\?.*)?$ $1$2 permanent;
    rewrite ^/(.*)/$ /$1 permanent;

    try_files $uri/index.html $uri.html $uri/ $uri =404;
    error_page 404 /404.html;
    error_page 500 502 503 504 /500.html;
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