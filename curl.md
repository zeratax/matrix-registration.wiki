# curl
## administrator
following actions are only available if you have access to the registration shared_secret
### creating a new token
```bash
curl -H "Authorization: shared_secret verysecuresecret" \
     -H "Content-Type: application/json" \
     -D "{'one_time': true, 'ex_date': '24.12.2020'}" \
     http://localhost:5000/token/
```

### listing all tokens
```bash
curl -H "Authorization: shared_secret verysecuresecret" \
     http://localhost:5000/token/
```

### disabling a token
```bash
curl -X PUT
     -H "Authorization: shared_secret verysecuresecret" \
     -d "{'disable': true}"
     http://localhost:5000/token/DoubleWizardSki
```
## user
these actions are available to every user

### getting the status of a token
```bash
curl http://localhost:5000/token/DoubleWizardSki
```

## registering an account
```bash
curl -X POST \
     -F 'username=test' \
     -F 'password=verysecure' \
     -F 'confirm=verysecure' \
     -F 'token=DoubleWizardSki' \
     http://localhost:5000/register
```