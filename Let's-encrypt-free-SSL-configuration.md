Sources:
[lets-encrypt-on-google-app-engine](http://blog.seafuj.com/lets-encrypt-on-google-app-engine) and
[lets-encrypt-ssl-google-appengine](http://igorartamonov.com/2015/12/lets-encrypt-ssl-google-appengine/)

1. Open Google Cloud Shell
2. Clone sources from github: ***git clone https://github.com/letsencrypt/letsencrypt***
3. ***cd letsencrypt***
4. Generate certificate: ***sudo ./letsencrypt-auto -a manual certonly***
5. Create [***LetsencryptServlet*** and add it to ***web.xml***](http://igorartamonov.com/2015/12/lets-encrypt-ssl-google-appengine)
6. If you are creating certificates for more than one domain(2 in my case: deti.viacnezsperk.sk and www.deti.viacnezsperk.sk), it will generate code for each one. In case of 2, you will need to remember the first acme-challenge, then press enter and remember the second. After that deploy app and press enter. It will validate the process and generate certificates to /etc/letsencrypt/live/{{www.example.com}}/
7. Get your private key: ***sudo openssl rsa -inform pem -in /etc/letsencrypt/live/www.example.com/privkey.pem -outform pem | less***
8. Get your public key: ***sudo less /etc/letsencrypt/live/www.example.com/fullchain.pem***
9. Go to ***App Engine -> Settings -> SSL Certificates*** and ***Upload a new certificate***
10. Paste private and public keys from 7. and 8.
11. ***The certificate lasts only 90 days :(*** You will have to refresh it manually again