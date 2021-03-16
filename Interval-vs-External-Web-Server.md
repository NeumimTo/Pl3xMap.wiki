## Internal Server

Pl3xMap ships with a very basic internal web server to help host your map files. It has all the bells and whistles you'll need to get your map online and sharable.

```yaml
  # the internal web server settings
  internal-webserver:

    # set to true to use the internal web server.
    # set to false if you want to run your own
    # external web server
    enabled: true

    # the ip the internal web server will bind to
    # (leave this alone if you don't know what it does)
    bind: 0.0.0.0

    # the port the internal web server will bind to
    port: 8080
```

By default, the internal web server is enabled for your convenience. If you need a more advanced setup (like ssl certs) you will want to use an external server instead.

The default address to bind to is `0.0.0.0` which simply means "any address the machine gets". It is only used if you have multiple network cards installed on the machine and need to bind to a specific one. If you dont understand what that means, then this option isn't for you and you should leave it alone.

The default port is 8080. You will want to ensure this port is open to outside internet connections so others can access the map. If you have access to port 80 and no other services are using it, you can set it to port 80 which will allow users to use the map without specifying a port in the address bar.

## External Server

There are 2 main options people use these days for web servers. Apache2, and Nginx.

### Apache

_todo_

### Nginx

This guide will show you how to serve the map with Nginx without a Reverse Proxy w/ SSL. Thanks to @KoxSosen for putting it together.

This guide assumes that you have:
- root/sudo access on the machine
- you run a linux distro with `apt-get`
- you have TCP ports `80` and `443` open
- you already ran pl3xmap once with the internal webserver enabled  
- the server is currently offline
- you have **the latest stable release** of Nginx installed (`1.19.8` as of writing this)
- the nginx config has not been modified since installation (Should not be an issue if you know what you're doing)
- you've followed this guide up to Step 4: https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-ubuntu-20-04



#### 1 - Set up a Server Block for Pl3xMap

This will be the directory that Nginx will serve the map from

```sh
$ sudo mkdir -p /var/www/YOUR_DOMAIN/html
```

Replace `YOUR_DOMAIN` with the domain you wish to use. This can be the name of your subdomain if you have one

***

#### 2 - Assign the correct permissions to the server block

This will allow your user to read/write to the directory

```sh
# assign ownership to the user
$ sudo chown -R $USER:$USER /var/www/YOUR_DOMAIN/html

# gives the owner read/write/execute perms and only read/execute perms to other users/groups
$ sudo chmod -R 755 /var/www/YOUR_DOMAIN
```

***

#### 3 - Move the files from the default pl3xmap web directory (`~/plugins/Pl3xMap/web`) to Ngnix's web root directory (`/var/www/YOUR_DOMAIN/html`)

This can be done in one of two ways:

##### Creating a symlink from the pl3xmap web directory:

```sh
$ sudo ln -s /path/to/your/server/plugins/Pl3xMap/web /var/www/YOUR_DOMAIN/html
```

As usual, replace `YOUR_DOMAIN` with your domain, and `/path/to/your/server/` to the path where you run the server.

Updating the path in pl3xmap's config is not required if using a symlink. Instead, your server block configuration will require additional options.

##### Copying the web directory to nginx's root directory:

```sh
$ sudo cp /path/to/your/server/plugins/Pl3xMap/web /var/www/YOUR_DOMAIN/html 
```

As usual, replace `YOUR_DOMAIN` with your domain, and `/path/to/your/server/` to the path where you run the server.

Now that you moved the web directory to `/var/www/YOUR_DOMAIN/html`, you need to update the path in pl3xmap's config.

The option can be found in [`config.yml`](Default-config.yml):
```yml
  # web directory settings (where all the public files go)
  web-directory:

    # the path where the public web directory is
    # relative paths are from the plugin directory
    # absolute paths will work here, too
    path: /var/www/YOUR_DOMAIN/html
```

***

#### 4 - Setting up the server block

```sh
$ sudo nano /etc/nginx/sites-available/YOUR_DOMAIN
```

This will create a new file under `/etc/nginx/sites-available`. Paste the snippet below:

```yml
server {
  listen 80; # listens on port 80
  listen [::]:80; # listen to all addresses on port 80

  root /var/www/YOUR_DOMAIN/html; # sets the root dir
  index index.html; # the index file name

  server_name YOUR_DOMAIN; # the name of the server

  location / { # location of your files
    try_files $uri $uri/ =404; # if location == null return 404
  }
}

```

This will create a new block for pl3xmap. As usual, replace `YOUR_DOMAIN` with your domain.  
After you're done editing the file, do `Ctrl + S` to save the file and `Ctrl + X` to exit.

***

#### 5 - Activating the server block

```sh
$ sudo ln -s /etc/nginx/sites-available/YOUR_DOMAIN /etc/nginx/sites-enabled/
```

This command will symlink our new block file with one in `/etc/ngnix/sites-enabled/`. This is the directory where Nginx will read for live site blocks, and enable them.

To avoid a possible hash bucket memory problem that can arise from adding additional server names, it is necessary to adjust a single value in the `/etc/nginx/nginx.conf` file:

```yml
...
http {
    ...
    server_names_hash_bucket_size 64; # uncomment this option
    ...
}
...
```

This option controls server names. You can learn more [here](https://gist.github.com/muhammadghazali/6c2b8c80d5528e3118613746e0041263).

***

#### 6 - Testing our configuration

```sh
$ sudo nginx -t
```

Testing is very important. This command will check for syntax errors and any misconfigured options

***

#### 7 - Restart Nginx

```sh
$ sudo systemctl restart nginx
```

If there were no errors, restart Nginx with this command. Start up your server and make sure nothing appears in `/path/to/your/server/plugins/Pl3xMap/web`

Navigating to `http://YOUR_IP/` should show you the map.

***

#### 8 - Add ssl for an encrypted connection & security

If you would like to do it manually, please refer to [this guide](https://github.com/mikroskeem/nginx-config/blob/master/doc/certbot.md). Otherwise, you can set up SSL pretty quickly by running the commands below:

```sh
$ sudo apt-get update
$ sudo apt-get install certbot
$ sudo cerbot --nginx
```

Make sure to choose your server block and your preferred option during the installation. Wait for it to finish and SSL should be set up.

***