# docker-ssh-tunnel
SSH tunnel that supports remote and local port forwarding in docker.

For local port forwarding the tunnel permits only a single endpoint to be exposed to the
client, and for remote port forwarding the tunnel permits only a single listening port to
be opened. Running shell commands is disallowed.

## Configuration
The tunnel runs either as a server, which runs `sshd` and restricts what clients may forward,
or as a client, which connects to a server with `ssh` and sets up the forwarding. The client
can also be a plain `ssh` command instead of this image, see [Usage](#usage).

Both modes are configured through the following environment variables:

- `TUNNEL_MODE`: Set to either *server* (default) or *client*.
- `TUNNEL_DIRECTION`: Set to either *local* or *remote*. *local* is suitable when the client
   wishes to connect to a private service that it cannot reach, and *remote* is suitable
   when the client wishes to expose a private service it can reach to another host.
- `TUNNEL_USER`: The user that the tunnel runs under on the server.
- `TUNNEL_ENDPOINT`: The endpoint on this container's side of the tunnel, see below.
- `TUNNEL_PEER_PUBLIC_KEY`: The public key of the other side of the tunnel, see below.

### Server
- `TUNNEL_ENDPOINT`: For *local* port forwarding, this should be set to the
   private service that the client wishes to connect to, for example `www.mysite.internal:80`.
   For *remote* port forwarding, this should be set to the wildcard IP and the port that
   the client wishes to open on the server container, for example `0.0.0.0:80`.
- `TUNNEL_PEER_PUBLIC_KEY`: The client's public key, which is allowed to log in as
   `TUNNEL_USER`. This variable was previously named `TUNNEL_PUBLIC_KEY`, which is still
   accepted in server mode.

### Client
- `TUNNEL_ENDPOINT`: For *local* port forwarding, this is the address and port the
   client container listens on, for example `0.0.0.0:5555`. For *remote* port forwarding,
   this is the private service reachable from the client container that should be exposed,
   for example `www.mysite.internal:80`.
- `TUNNEL_PEER_ENDPOINT`: Must match the server's `TUNNEL_ENDPOINT`.
- `TUNNEL_HOST`: The host name or IP of the server.
- `TUNNEL_PORT`: The ssh port of the server, defaults to `22`.
- `TUNNEL_PRIVATE_KEY_FILE`: Path to the private key inside the container, for example a
   docker secret. Recommended over `TUNNEL_PRIVATE_KEY`.
- `TUNNEL_PRIVATE_KEY`: The private key itself. Note that environment variables can be read
   by anyone with access to `docker inspect`.
- `TUNNEL_PEER_PUBLIC_KEY`: The server's public host key, which is the contents of
   `/etc/ssh/ssh_host_ed25519_key.pub` in the server container, for example
   `ssh-ed25519 AAAA...`. Host keys are never trusted on first use, so this is required.
   Copy the key from the server through a trusted channel rather than using `ssh-keyscan`,
   which would trust whoever answers on the network.

The client container exits when the connection is lost, so give it a restart policy such as
`restart: unless-stopped` to reconnect. Arguments passed as the container command are
forwarded to `ssh` in client mode, for example `-v` for verbose logging.

## Usage
Docker compose example:
```yml
services:
  tunnel:
    image: ghcr.io/william-stacken/ssh-tunnel:latest
    environment:
      TUNNEL_USER: tunnel
      TUNNEL_PEER_PUBLIC_KEY: ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIIDO2tvIOSuhNvK7fkE7gAkUXPbFa5hRujmnH0G1Wdy0 only-used-for-testing
      TUNNEL_DIRECTION: local # or remote
      TUNNEL_ENDPOINT: www.mysite.internal:80
    volumes:
      - my-ssh-config:/etc/ssh
    ports:
      - "127.0.0.1:2222:22"
    command: ["-e"] # Recommended, see Logging below
```
A client can set up local port forwarding to it with plain `ssh` using this command:
```sh
ssh -NL "localhost:5555:$TUNNEL_PEER_ENDPOINT" "$TUNNEL_USER@$TUNNEL_HOST"
```
Where `5555` is the port to open on the client's machine and `$TUNNEL_PEER_ENDPOINT` is the service
reachable from the tunnel container that the client wishes to connect to. After setting up
the tunnel, the client can connect to `localhost:5555` to access `$TUNNEL_PEER_ENDPOINT`.

The client can set up remote port forwarding as such:
```sh
ssh -NR "$TUNNEL_PEER_ENDPOINT:www.mysite.internal:80" "$TUNNEL_USER@$TUNNEL_HOST"
```
Where `$TUNNEL_PEER_ENDPOINT` is the wildcard IP and port that should be opened on the
`$TUNNEL_HOST` and `www.mysite.internal:80` is the private service the client wishes to
expose. After setting up the tunnel, `www.mysite.internal:80` can be reached by connecting
to `$TUNNEL_PEER_ENDPOINT` on `$TUNNEL_HOST`.

The client can also run as a container. For local port forwarding to the server above:
```yml
services:
  tunnel-client:
    image: ghcr.io/william-stacken/ssh-tunnel:latest
    restart: unless-stopped
    environment:
      TUNNEL_MODE: client
      TUNNEL_DIRECTION: local
      TUNNEL_USER: tunnel
      TUNNEL_HOST: tunnel.example.com
      TUNNEL_PORT: 2222
      TUNNEL_ENDPOINT: 0.0.0.0:5555
      TUNNEL_PEER_ENDPOINT: www.mysite.internal:80
      TUNNEL_PRIVATE_KEY_FILE: /run/secrets/tunnel_key
      TUNNEL_PEER_PUBLIC_KEY: ssh-ed25519 AAAA...
    secrets:
      - tunnel_key
    ports:
      - "127.0.0.1:5555:5555"

secrets:
  tunnel_key:
    file: ./id_ed25519
```
Other containers can then reach `www.mysite.internal:80` through `tunnel-client:5555`.

## Logging
In server mode, any arguments passed as the container command are forwarded to `sshd`. By default `sshd`
logs to syslog, which is not available in the container, so login attempts are discarded.
It is recommended to pass `-e` so that `sshd` logs to stderr instead, which makes
connections, accepted logins and failed login attempts visible in `docker logs`:
```yml
    command: ["-e"]
```
To also log the fingerprint of the key used for each login, increase the log level:
```yml
    command: ["-e", "-o", "LogLevel=VERBOSE"]
```
If the tunnel is exposed to the internet, expect noise from scanners and consider
configuring log rotation for the container (for example `max-size` and `max-file` with the
`json-file` logging driver). Note that the logs contain client IP addresses.

## Demo

Start by running `cd test && ./setup && docker compose up -d`.

- **Local port forwarding**: Run
  `ssh -NL 5555:private-server:4444 -o "IdentitiesOnly=yes" -i test/keys/id_ed25519 tunneluser@localhost -p 2222`
  in one terminal and then run `nc localhost 5555` in another terminal. You should receive a
  message from a private service.
- **Remote port forwarding**: Run `nc -l 5555` in one terminal and then run
  `ssh -NR 0.0.0.0:4444:localhost:5555 -o "IdentitiesOnly=yes" -i test/keys/id_ed25519 tunneluser@localhost -p 2223`
  in another temrinal. You should receive a message from a client in the terminal that
  ran `nc -l 5555`.
- **Client mode**: The demo also starts tunnel clients. Run `nc localhost 5556` for the local
  forwarding client and `nc localhost 4445` for the remote forwarding client. Both should
  return the message from the private service.

## Publishing
`GITHUB_ACTOR=$YOUR_NAME TAG=1.0 GITHUB_TOKEN=$YOUR_TOKEN ./publish`
