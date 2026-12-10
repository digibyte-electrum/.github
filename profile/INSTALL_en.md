# DigiByte wallet stack on Linux

Simple instructions for installing the two containers required by
[digiwallet](https://github.com/digibyte-electrum/digiwallet) on a Linux
server:

1. `digibyte-docker`: a full DigiByte Core node.
2. `digibyte-electrs`: the Electrum index used for balances, history, and
   transactions.

These examples target Linux AMD64 and Docker Compose. Use storage paths with
enough space for the full blockchain and the electrs index. Do not expose RPC
port `14022` to the Internet, and use a unique RPC password.

## 1. Install Docker — optional

First check whether Docker and Compose are already available:

```bash
docker --version
docker compose version
docker info
```

If these commands work, continue with step 2. If Docker is not installed,
follow the [official Docker Engine installation guide](https://docs.docker.com/engine/install/)
for your distribution. On Ubuntu, a typical installation from Docker's
official repository is:

```bash
sudo apt update
sudo apt install -y ca-certificates curl openssl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
  -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

echo "Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo \"$VERSION_CODENAME\")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc" | \
  sudo tee /etc/apt/sources.list.d/docker.sources >/dev/null

sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io \
  docker-buildx-plugin docker-compose-plugin
sudo systemctl enable --now docker
```

To use Docker without `sudo`, add your user to the `docker` group and sign in
again. This group grants root-equivalent privileges:

```bash
sudo usermod -aG docker "$USER"
```

## 2. Install DigiByte Core

### Create directories and permissions

The data and configuration stay outside the container, so they are preserved
when the image is updated:

```bash
mkdir -p "$HOME/digibyte-docker/data" "$HOME/digibyte-docker/config"
cd "$HOME/digibyte-docker"
sudo chown -R 1000:1000 data config
chmod 700 data config
```

The image runs DigiByte Core as UID/GID `1000`. Do not create another user with
that UID if it is already used on the server.

### Create the RPC configuration

Generate a random password and write it to `config/digibyte.conf`:

```bash
openssl rand -hex 32
nano config/digibyte.conf
```

Recommended minimum contents; replace the password with the generated value:

```ini
server=1
txindex=1
listen=1
port=12024
rpcport=14022
rpcbind=0.0.0.0
rpcallowip=172.30.0.0/24
rpcuser=electrumx
rpcpassword=REPLACE_WITH_A_LONG_SECRET
```

Protect the file:

```bash
sudo chown 1000:1000 config/digibyte.conf
chmod 600 config/digibyte.conf
```

Do not commit this file to Git or share the RPC password.

### Create `compose.yml`

Save the following as `~/digibyte-docker/compose.yml`. The fixed
`dgb-electrum-net` network will be reused by the electrs container:

```yaml
services:
  digibyte:
    image: ghcr.io/digibyte-electrum/digibyte-core@sha256:fd28db137e1f6ab7a794c7a144efbacfff63ad455301f5fd87820708c4f9e98f
    container_name: digibyte
    user: "1000:1000"
    restart: unless-stopped
    stop_grace_period: 2m
    command:
      - -datadir=/opt/blockchain/data
      - -conf=/opt/blockchain/config/digibyte.conf
    ports:
      - "12024:12024"
    volumes:
      - ./data:/opt/blockchain/data
      - ./config:/opt/blockchain/config:ro
    networks:
      dgb-electrum-net:
        ipv4_address: 172.30.0.2
    mem_limit: 4g
    cpus: "2.0"

networks:
  dgb-electrum-net:
    name: dgb-electrum-net
    driver: bridge
    ipam:
      config:
        - subnet: 172.30.0.0/24
```

Start the node:

```bash
sudo docker compose pull
sudo docker compose up -d
sudo docker compose ps
sudo docker compose logs -f digibyte
```

### Check synchronization

In another terminal, periodically check the status:

```bash
cd "$HOME/digibyte-docker"
sudo docker compose exec digibyte digibyte-cli \
  -conf=/opt/blockchain/config/digibyte.conf getblockchaininfo
```

The main synchronization is complete when:

- `initialblockdownload` is `false`.
- `blocks` matches `headers`.

Also check that the transaction index is ready:

```bash
sudo docker compose exec digibyte digibyte-cli \
  -conf=/opt/blockchain/config/digibyte.conf getindexinfo
```

Do not install or start electrs until DigiByte Core has finished downloading
the blocks and `txindex` is available. The first synchronization may take a
long time; data is kept in `~/digibyte-docker/data`.

## 3. Install DigiByte electrs

### Create directories and permissions

Open another terminal and prepare the index directory:

```bash
mkdir -p "$HOME/digibyte-electrs/data" "$HOME/digibyte-electrs/config"
cd "$HOME/digibyte-electrs"
sudo chown -R 568:568 data config
chmod 750 data config
```

The published electrs image uses UID/GID `568` to write the index.

### Create `electrs.toml`

Create `config/electrs.toml` with the same username and password configured in
`~/digibyte-docker/config/digibyte.conf`:

```toml
network = "digibyte"
auth = "electrumx:REPLACE_WITH_THE_SAME_RPC_SECRET"
daemon_rpc_addr = "digibyte:14022"
daemon_p2p_addr = "digibyte:12024"
electrum_rpc_addr = "0.0.0.0:50001"
monitoring_addr = "0.0.0.0:4225"
db_dir = "/data"
log_filters = "INFO"
```

Protect the configuration:

```bash
sudo chown 568:568 config/electrs.toml
chmod 640 config/electrs.toml
```

### Create `compose.yml`

Save the following as `~/digibyte-electrs/compose.yml`:

```yaml
services:
  electrs:
    image: ghcr.io/digibyte-electrum/electrs:digibyte-support
    container_name: dgb_electrs
    user: "568:568"
    restart: unless-stopped
    stop_grace_period: 2m
    command:
      - --conf
      - /electrs.toml
    networks:
      - dgb-electrum-net
    ports:
      - "50011:50001"
    volumes:
      - ./config/electrs.toml:/electrs.toml:ro
      - ./data:/data

networks:
  dgb-electrum-net:
    external: true
    name: dgb-electrum-net
```

Start electrs and watch the index build:

```bash
sudo docker compose pull
sudo docker compose up -d
sudo docker compose ps
sudo docker compose logs -f electrs
```

On the first start, logs will include messages such as `loading ... headers`,
`indexing ... blocks`, and `chain updated`. Index construction can take time;
do not delete `~/digibyte-electrs/data`. Restarting the container does not
remove saved progress.

## 4. Check the connection between containers

Confirm that both containers are on the shared network:

```bash
sudo docker network inspect dgb-electrum-net
sudo docker inspect -f '{{.State.Status}}' digibyte
sudo docker inspect -f '{{.State.Status}}' dgb_electrs
```

DigiByte Core logs should show that the node is running, and electrs logs should
show the indexed height advancing. If electrs does not advance, first check:

```bash
cd "$HOME/digibyte-docker"
sudo docker compose exec digibyte digibyte-cli \
  -conf=/opt/blockchain/config/digibyte.conf getblockcount

cd "$HOME/digibyte-electrs"
sudo docker compose logs --tail=100 electrs
```

If authentication fails, the `auth` password in `electrs.toml` does not match
`rpcpassword`. If the connection fails, confirm that the node is on
`dgb-electrum-net` and that the service is named `digibyte`.

## 5. Connect digiwallet

When electrs is indexing and its RPC server is available, configure digiwallet
with:

```text
<server-IP-or-hostname>:50011:t
```

The `:t` suffix means plain Electrum TCP without TLS. Do not use ports `14022`
or `12024` in digiwallet: they are DigiByte Core's internal RPC and P2P ports.

## Basic operation

```bash
# DigiByte node
cd "$HOME/digibyte-docker"
sudo docker compose ps
sudo docker compose logs -f digibyte

# Electrum index
cd "$HOME/digibyte-electrs"
sudo docker compose ps
sudo docker compose logs -f electrs
```

To update images without deleting data:

```bash
sudo docker compose pull
sudo docker compose up -d
```

Back up `~/digibyte-docker/data`, `~/digibyte-docker/config`, and
`~/digibyte-electrs/data`. Do not use commands that remove volumes or data
directories if you want to preserve synchronization progress.
