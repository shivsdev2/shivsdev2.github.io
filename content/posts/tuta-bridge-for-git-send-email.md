---
title: "Configure git send-email with Tuta Bridge"
---

I wanted to configure git to send plain-text mails, and git send-email
requires server port and those stuff. Tuta mail dosent provide a SMTP
server, SMTP sever port. So we can use Tuta Bridge
\[https://github.com/spartanz51/tutabridge\] , unofficial bridge that
can provide such interface, the server runs on your own machine.

Seting TutaBridge up is very easy, atleast was easy for me. Iam on a
Fedora Machine, so i downloaded the RPM file from this section
https://github.com/spartanz51/tutabridge#download

``` bash
sudo dnf install TutaBridge-Linux.rpm
```

The binary is saved with the name *tutabridge-gui* in /bin To start the
service, run

``` bash
tutabridge-gui
```

You will be asked to enter some login details, fill it correctly.

After the login is complete, go to *Connect* section there. In the
*AUTHENTICATION* area, you will see your password that git will require,
dont share it with anyone.

1025 is the *Outgoing* port, it will be required to send mails,
127.0.0.1 will be the Server

``` bash
git config --global sendemail.smtpServer 127.0.0.1
git config --global sendemail.smtpServerPort 1025
git config --global sendemail.smtpEncryption ssl
git config --global sendemail.smtpUser 'YOUR MAIL HERE'
git config --global sendemail.smtpPass 'REPLACE THIS'
```

Replace the 'REPLACE THIS' with the password that we got from the
*AUTHENTICATION* area. Now, you will have to tell git to trust
TutaBridge ssl keys, Do so by,

``` bash
git config --global sendemail.smtpSslCertPath "$HOME/.config/tutabridge/cert.pem"
```

Your git email-send should be configured by now, you can generate a
patch with

``` bash
git format-patch -1 HEAD
```

and send it to yourself to verify it works by

``` bash
git send-email --to='YOUR MAIL' 0001-*.patch
```
