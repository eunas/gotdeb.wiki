**Upcoming feature.<br />This will be implemented in version 1.6.2**<br /><br />
Let's Encrypt is a free, automated, and open certificate authority brought to you by the Internet Security Research Group.
It basically gives you a free valid SSL/TLS Certificate for your domain name. The certificate is valid for 3 months, and will then have to be renewed.

If you use the GotDeb auto-installer we will setup the certificate for you, and make sure the certificate is renewed every 3 months.<br />
Furthermore nginx will redirect all http requests to https.

**_`Before you attempt to install a certificate from Let's Encrypt with GotDeb, it's important that you point www.your-domain.com and your-domain.com to your servers main IP address. Else the install will fail.`_**

Let's Encrypt is still in beta, and so is this installer. It has been fully tested and works great.

Read more about Let's Encrypt here:
https://letsencrypt.org/
