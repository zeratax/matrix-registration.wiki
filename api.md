# curl
## administrator
following actions are only available if you have access to the registration shared_secret
### creating a new token
```console
curl -H "Authorization: SharedSecret verysecuresecret" \
     -H "Content-Type: application/json" \
     -D '{"one_time": true, "ex_date": "24.12.2020"}' \
     http://localhost:5000/token/
```

### listing all tokens
```console
curl -H "Authorization: SharedSecret verysecuresecret" \
     http://localhost:5000/token/
```

### disabling a token
```console
curl -X PUT \
     -H "Authorization: SharedSecret verysecuresecret" \
     -H "Content-Type: application/json" \
     -d '{"disable": true}' \
     http://localhost:5000/token/DoubleWizardSki
```

### getting the status of a token
```console
curl -H "Authorization: SharedSecret verysecuresecret" \
     http://localhost:5000/token/DoubleWizardSki
```

## user
these actions are available to every user

## registering an account
```console
curl -X POST \
     -F 'username=test' \
     -F 'password=verysecure' \
     -F 'confirm=verysecure' \
     -F 'token=DoubleWizardSki' \
     http://localhost:5000/register
```