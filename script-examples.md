# script examples
## administrator
Some easy to use scripts

following actions are only available if `admin_secret` is set in the config and you have access to this value

to make the admin api accessible via the web refer to [reverse-proxy](https://github.com/ZerataX/matrix-registration/wiki/reverse-proxy#optional)
### creating a new token
Automatically set expiration 7 days or user input from now, then generate message to copy/paste to registrant: 

```bash
#!/bin/sh
timeOutput=7
echo "Expire in \"$timeOutput\" days or enter a new value: "
read timeInput
if [ -n "$timeInput" ]
then
    timeOutput=$timeInput
fi
exdate=$( date -v+"$timeOutput"d +%d.%m.%Y )
tokenwords=$( curl -X POST \
     -H "Authorization: SharedSecret admin_secret" \
     -H "Content-Type: application/json" \
     -d '{"one_time": true, "ex_date": "'"$exdate"'"}' \
     http://localhost:5000/token | jq -r '.name' )
msgdate=$( date -v+"$timeOutput"d +%b" "%d )
clear
echo ""
echo ""
echo ""
echo "Register account before ""$msgdate"" with this link:"
echo "https://example.tld/register?token=""${tokenwords}"
echo "Then download Element Secure Messenger on apple:"
echo "https://itunes.apple.com/us/app/element/id1083446067?mt=8"
echo "Or Android:"
echo "https://play.google.com/store/apps/details?id=im.vector.app"
echo ""
echo ""
echo ""
```