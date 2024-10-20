# Host a website with Nginx in Ubuntu
1. Install NGINX
2. Deactivate virtual host
`sudo unlink /etc/nginx/sites-enabled/default`
3. Set your site's root directory. Avoid using default location like `/var/www/`, `/srv/` \
`sudo mkdir -p /var/www/example.com/` \
`sudo chmod 755 -R /var/www/example.com` - set full permission to owner and read, execute permission to groups and others \
`sudo chown -R example_user:example_group /var/www/example.com` - Change owner/group of given file to a specific user and group.
Why change owner/group? [Answer](https://superuser.com/a/689881)
4. Copy front-end distribution files to Host directory. In your local terminal: \
`rsync -avP path_to_dist example_user@example_host:/var/www/example.com` or \
`rsync -avzhP path_to_dist example_user@example_host:/var/www/example.com` - a is archive, v is verbosity, z is compression, h is human-readable, P is progress
6. Create `/etc/nginx/conf.d/example.com.conf` configuration file
```nginx
server {
	# listen on IPv4
    listen         80;
    # listen on IPv6
    listen         [::]:80;
    server_name    example.com www.example.com;
    root           /var/www/example.com;
    index          index.html;
    location / {
        try_files $uri $uri/ =404;
    }
    
    location /map {
        proxy_pass http://127.0.0.1:5000;
        include proxy_params;
    }
    gzip             on;
    gzip_comp_level  3;
    gzip_types       text/plain text/css application/javascript image/*;
}
```
7. Reload nginx
`sudo nginx -s reload` \
### Nginx useful command:
- `systemctl status nginx`
- `sudo systemctl stop nginx`
- `sudo systemctl start nginx`
- `sudo systemctl restart nginx`
- `sudo systemctl reload nginx`
- `sudo systemctl disable nginx`
- `sudo systemctl enable nginx`
- `nginx -s reload`
- `nginx -t`
### Sources:
- [Install Nginx on Ubuntu](https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-ubuntu-22-04)
- [Deploying a React Application on Ubuntu 18.04](https://www.linode.com/docs/guides/how-to-deploy-a-react-app-on-ubuntu-18-04/)
