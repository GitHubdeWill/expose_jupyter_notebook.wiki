Welcome to the expose_jupyter_notebook wiki!

This is a tutorial to access jupyter notebook (and other http/https services) from machines in the subnet from the Internet using pagekite.

- A backend Linux machine with ssh access (the machine to be exposed)

- A frontend Linux machine with ssh access (the machine that have a public ip address)

Note: ngrok can be a simpler solution for temporary use, especially if you don't have a public ip.

### Step 1
get pagekite on both machine
`curl -O https://pagekite.net/pk/pagekite.py`

change permission
`chmod +x pagekite.py`

### Step 2
run frontend on frontend machine (Need to be root.) For this tutorial it will be your.server.com

`sudo pagekite.py --daemonize --isfrontend --runas=nobody:nogroup \
--ports=41232,54634,36578,47375 --protos=https,http \
--domain=https,http:your.server.com:SECRET`

ports will be the ports separated by comma that will be open on frontend machine

protos will be the protocols for the ports separated by comma

SECRET will be the password that should be matched

More can be read in [pagekite doc](https://github.com/pagekite/PyPagekite/tree/main/doc)

### Step 3
run backend on backend server (No root)

`pagekite.py --daemonize \
--your.server.com:41232 \
--service_on=https/41232:your.server.com:localhost:8888:SECRET \
--service_on=http/47375:your.server.com:localhost:80:SECRET`

Just replace the fields with corresponding arguments

More can be read in [pagekite doc](https://github.com/pagekite/PyPagekite/tree/main/doc)

### Notes
I recommend using https (you can do this using [letsencrypt](https://letsencrypt.org/)) for notebook as you can execute code directly to the machine. Also, you should add password protection to the notebook itself.