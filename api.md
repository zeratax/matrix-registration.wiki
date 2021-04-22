# curl
## administrator
following actions are only available if `admin_api_shared_secret` is set in the config and you have access to this value.
this value has to be different from the default `APIAdminPassword` used in the examples here, otherwise these endpoints are disabled.

to make the admin api accessible via the web refer to [reverse-proxy](https://github.com/ZerataX/matrix-registration/wiki/reverse-proxy#optional)
### creating a new token
```bash
curl -X POST \
     -H "Authorization: SharedSecret APIAdminPassword" \
     -H "Content-Type: application/json" \
     -d '{"max_usage": 1, "expiration_date": "2021.12.04"}' \
     http://localhost:5000/api/token
```

### listing all tokens
```bash
curl -H "Authorization: SharedSecret APIAdminPassword" \
     http://localhost:5000/api/token
```

### disabling a token
```bash
curl -X PATCH \
     -H "Authorization: SharedSecret APIAdminPassword" \
     -H "Content-Type: application/json" \
     -d '{"active": false}' \
     http://localhost:5000/api/token/DoubleWizardSki
```

### getting the status of a token
```bash
curl -H "Authorization: SharedSecret APIAdminPassword" \
     http://localhost:5000/api/token/DoubleWizardSki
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