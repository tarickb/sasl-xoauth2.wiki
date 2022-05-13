# Sender Based Relay Example (Sender Based w/ Catch-all)
### Use Case:

Let's say that we have 4 gmail accounts. fax@test.net, everything@test.net, important@test.net and sender@test.net

Our relay server is configured with an IP of 169.254.1.12.

We want mail sent by the organization to be sent through our relay to appear as the account specified in the "From:" field of the message. If there is no sender defined, or it doesn't match the other 3 addresses, then send the mail from the everything@test.net account.

### Let's Start!
After a working relay server is configured, the /etc/postfix/main.cf can be modified to add in the following lines.

```
smtp_sender_dependent_authentication = yes
sender_dependent_relayhost_maps = hash:/etc/postfix/sender_relay
```

Then, the /etc/postfix/sasl_passwd file can be modified

```
fax@test.net fax@test.net:/etc/tokens/fax@test.net
important@test.net important@test.net:/etc/tokens/important@test.net
sender@test.net sender@test.net:/etc/tokens/sender@test.net

[smtp.gmail.com]:587 everything@test.net:/etc/tokens/everything@test.net
```

Then edit the /etc/postfix/sender_relay

```
fax@test.net [smtp.gmail.com]:587
important@test.net [smtp.gmail.com]:587
sender@test.net [smtp.gmail.com]:587
```

Each of these accounts will need to be set up with oauth2 and have their information placed at `/etc/tokens/[address]` or `/var/spool/postfix/etc/tokens/[address]`

Don't forget to run postmap on the newly created files.
```
$ cd /etc/postfix
$ sudo postmap sasl_passwd sender_relay
```