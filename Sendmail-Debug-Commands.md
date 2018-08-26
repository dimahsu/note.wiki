### Check Configuration
``` 
# sendmail -d0.1 -bv root
```
or
```
# cat /etc/mail/sendmail.mc
```

### Change Sender
```
# vi /etc/mail/sendmail.mc
```
Append/add/modify the lines as follows:

```
MASQUERADE_AS(`our.domain')     # masquerade headers
FEATURE(`masquerade_envelope')  # also masquerade the envelope
FEATURE(`masquerade_entire_domain')dnl # masquerade whole domain
MASQUERADE_DOMAIN(`target.domain') dnl # Only masquerade for target.domain
```

Save and close the file. Replace domain name target.domain with 'our.domain' name. Update and restat sendmail server:

```
# m4 /etc/mail/sendmail.mc > /etc/mail/sendmail.cf
# /etc/init.d/sendmail restart
```

