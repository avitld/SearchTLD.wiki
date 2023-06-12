## Prerequisites
To set up a tor instance of SearchTLD, you will need to have already [set up SearchTLD](https://github.com/avitld/SearchTLD/wiki/Installing-SearchTLD).

You will need
1. Access to root privileges.

## Installation

First of all, install tor on your server:
```
sudo apt install tor torsocks
```

Then edit ``/etc/tor/torrc`` and uncomment these two lines:
```
HiddenServiceDir /var/lib/tor/hidden_service/
HiddenServicePort 80 127.0.0.1:80
```

And restart tor:
```
systemctl restart tor
```

Now view your hostname:
```
cat /var/lib/tor/hidden_service/hostname
```

Then make an nginx website config.
The way you allow nginx to use PHP differs, but you can see the method in your regular SearchTLD config.

For this guide, I will use the Debian config:
```
server {
	listen 127.0.0.1:80;
	root /var/www/SearchTLD;
	index index.php index.html;
	server_name your-onion-domain.onion;

	add_header Onion-Location http://your-onion-domain.onion$request_uri;
	
	location ~/.php$ {
		include snippets/fastcgi-php.conf;

		fastcgi_pass unix:/run/php/php8.2-fpm.sock;
	}
}
```

Then restart NGINX, and everything should work.

If you want to link this tor instance on the website footer, you can just add an <a> tag in ``other/footer.php``