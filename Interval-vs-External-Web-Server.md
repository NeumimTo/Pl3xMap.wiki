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

The default address to bind to is `0.0.0.0` which simply means "any address the machine gets." Most people will want to leave this setting alone. It is only used if you have multiple network cards installed on the machine and need to bind to a specific one. If you dont understand what that means, then this option isn't for you and you should leave it alone.

The default port is 8080. You will want to ensure this port is open to outside internet connections so others can access the map. If you have access to port 80 and no other services are using it, you can set it to port 80 which will allow users to use the map without specifying a port in the address bar.

## External Server

There are 2 main options people use these days for web servers. Apache2, and Nginx.

Todo: fill out basic instructions for common setups