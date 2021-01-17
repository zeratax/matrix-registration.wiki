# curl
## administrator
following actions are only available if `admin_secret` is set in the config and you have access to this value

to make the admin api accessible via the web refer to [reverse-proxy](https://github.com/ZerataX/matrix-registration/wiki/reverse-proxy#optional)
### creating a new token
```bash
curl -X POST \
     -H "Authorization: SharedSecret verysecuresecret" \
     -H "Content-Type: application/json" \
     -d '{"one_time": true, "ex_date": "24.12.2020"}' \
     http://localhost:5000/token
```

### listing all tokens
```bash
curl -H "Authorization: SharedSecret verysecuresecret" \
     http://localhost:5000/token
```

### disabling a token
```bash
curl -X PUT \
     -H "Authorization: SharedSecret verysecuresecret" \
     -H "Content-Type: application/json" \
     -d '{"disable": true}' \
     http://localhost:5000/token/DoubleWizardSki
```

### getting the status of a token
```bash
curl -H "Authorization: SharedSecret verysecuresecret" \
     http://localhost:5000/token/DoubleWizardSki
```

## user
these actions are available to every user

## registering an account
```bash
curl -X POST \
     -F 'username=test' \
     -F 'password=verysecure' \
     -F 'confirm=verysecure' \
     -F 'token=DoubleWizardSki' \
     http://localhost:5000/register
```