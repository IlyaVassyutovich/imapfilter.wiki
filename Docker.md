# Docker

Here's an example `Dockerfile`, that grabs the latest imapfilter source code from Git, and builds it:

```dockerfile
FROM debian:bullseye-slim

RUN apt-get update && \
    apt-get install -y make gcc git libssl-dev libpcre2-dev liblua5.4-dev && \
    git clone https://github.com/lefcha/imapfilter.git && \
    cd imapfilter && \
    make -j INCDIRS=-I/usr/include/lua5.4/ LIBLUA=-llua5.4 && \
    make install

CMD ["/usr/local/bin/imapfilter", "-c", "/config.lua"]
```

You can build an image:

```sh
docker build -t imapfilter .
```

Assuming a config located in `~/.imapfilter/config.lua`, for example:

```lua
myaccount = IMAP {
    username = 'user',
    password = 'secret',
    ssl = 'auto',
}

while true do
    myaccount.inbox:enter_idle()
    -- processing commands go here
end
```

You can run imapfilter:

```sh
docker run -v ~/.imapfilter/config.lua:/config.lua imapfilter
```
