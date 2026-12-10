# DigiByte wallet stack on Linux

Guía sencilla para instalar en un servidor Linux los dos contenedores que
necesita [digiwallet](https://github.com/digibyte-electrum/digiwallet):

1. `digibyte-docker`: nodo completo DigiByte Core.
2. `digibyte-electrs`: índice Electrum para consultar saldos, historial y
   transacciones.

Los ejemplos están pensados para Linux AMD64 y Docker Compose. Usa rutas con
espacio suficiente para la cadena completa y el índice de electrs. No publiques
el puerto RPC `14022` en Internet y utiliza una contraseña RPC única.

## 1. Instalar Docker — opcional

Comprueba primero si Docker y Compose ya están disponibles:

```bash
docker --version
docker compose version
docker info
```

Si los comandos anteriores funcionan, continúa con el paso 2. Si no tienes
Docker, sigue la [documentación oficial de Docker Engine](https://docs.docker.com/engine/install/)
para tu distribución. En Ubuntu, una instalación habitual desde el
repositorio oficial de Docker es:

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

Si quieres usar Docker sin `sudo`, añade tu usuario al grupo `docker` y vuelve
a iniciar sesión. Ese grupo concede privilegios equivalentes a root:

```bash
sudo usermod -aG docker "$USER"
```

## 2. Instalar DigiByte Core

### Crear directorios y permisos

Los datos y la configuración quedan fuera del contenedor, por lo que no se
perderán al actualizar la imagen:

```bash
mkdir -p "$HOME/digibyte-docker/data" "$HOME/digibyte-docker/config"
cd "$HOME/digibyte-docker"
sudo chown -R 1000:1000 data config
chmod 700 data config
```

La imagen ejecuta DigiByte Core con UID/GID `1000`. No crees otro usuario con
ese UID si ya está ocupado en el servidor.

### Crear la configuración RPC

Genera una contraseña aleatoria y escríbela en `config/digibyte.conf`:

```bash
openssl rand -hex 32
nano config/digibyte.conf
```

Contenido mínimo recomendado; sustituye la contraseña por el valor generado:

```ini
server=1
txindex=1
listen=1
port=12024
rpcport=14022
rpcbind=0.0.0.0
rpcallowip=172.30.0.0/24
rpcuser=electrumx
rpcpassword=CAMBIA_ESTO_POR_UN_SECRETO_LARGO
```

Protege el archivo:

```bash
sudo chown 1000:1000 config/digibyte.conf
chmod 600 config/digibyte.conf
```

No subas este archivo a Git ni compartas la contraseña RPC.

### Crear `compose.yml`

En `~/digibyte-docker/compose.yml` guarda lo siguiente. La red fija
`dgb-electrum-net` será reutilizada por el contenedor electrs:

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

Inicia el nodo:

```bash
sudo docker compose pull
sudo docker compose up -d
sudo docker compose ps
sudo docker compose logs -f digibyte
```

### Comprobar la sincronización

En otra terminal, consulta periódicamente el estado:

```bash
cd "$HOME/digibyte-docker"
sudo docker compose exec digibyte digibyte-cli \
  -conf=/opt/blockchain/config/digibyte.conf getblockchaininfo
```

La sincronización principal ha terminado cuando:

- `initialblockdownload` es `false`.
- `blocks` coincide con `headers`.

Comprueba también que el índice de transacciones está listo:

```bash
sudo docker compose exec digibyte digibyte-cli \
  -conf=/opt/blockchain/config/digibyte.conf getindexinfo
```

No instales ni arranques electrs hasta que DigiByte Core haya terminado la
descarga de bloques y `txindex` esté disponible. La primera sincronización puede
tardar bastante; los datos se conservan en `~/digibyte-docker/data`.

## 3. Instalar DigiByte electrs

### Crear directorios y permisos

Abre otra terminal y prepara el directorio del índice:

```bash
mkdir -p "$HOME/digibyte-electrs/data" "$HOME/digibyte-electrs/config"
cd "$HOME/digibyte-electrs"
sudo chown -R 568:568 data config
chmod 750 data config
```

La imagen publicada de electrs utiliza UID/GID `568` para escribir el índice.

### Crear `electrs.toml`

Crea `config/electrs.toml` con el mismo usuario y contraseña definidos en
`~/digibyte-docker/config/digibyte.conf`:

```toml
network = "digibyte"
auth = "electrumx:CAMBIA_ESTO_POR_EL_MISMO_SECRETO_RPC"
daemon_rpc_addr = "digibyte:14022"
daemon_p2p_addr = "digibyte:12024"
electrum_rpc_addr = "0.0.0.0:50001"
monitoring_addr = "0.0.0.0:4225"
db_dir = "/data"
log_filters = "INFO"
```

Protege la configuración:

```bash
sudo chown 568:568 config/electrs.toml
chmod 640 config/electrs.toml
```

### Crear `compose.yml`

En `~/digibyte-electrs/compose.yml` guarda:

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

Arranca electrs y observa la construcción del índice:

```bash
sudo docker compose pull
sudo docker compose up -d
sudo docker compose ps
sudo docker compose logs -f electrs
```

En el primer arranque aparecerán mensajes como `loading ... headers`,
`indexing ... blocks` y `chain updated`. La construcción del índice puede
tardar; no borres `~/digibyte-electrs/data` y reiniciar el contenedor no elimina
el progreso guardado.

## 4. Comprobar la conexión entre contenedores

Comprueba que ambos contenedores están en la red compartida:

```bash
sudo docker network inspect dgb-electrum-net
sudo docker inspect -f '{{.State.Status}}' digibyte
sudo docker inspect -f '{{.State.Status}}' dgb_electrs
```

Los logs de DigiByte Core deben mostrar que el nodo sigue operativo y los logs
de electrs deben mostrar que avanza la altura del índice. Si electrs no avanza,
revisa primero:

```bash
cd "$HOME/digibyte-docker"
sudo docker compose exec digibyte digibyte-cli \
  -conf=/opt/blockchain/config/digibyte.conf getblockcount

cd "$HOME/digibyte-electrs"
sudo docker compose logs --tail=100 electrs
```

Si hay un error de autenticación, la contraseña de `auth` en `electrs.toml` no
coincide con `rpcpassword`. Si hay un error de conexión, confirma que el nodo
está en `dgb-electrum-net` y que el servicio se llama `digibyte`.

## 5. Conectar digiwallet

Cuando electrs esté indexando y su servidor RPC esté disponible, configura
digiwallet con:

```text
<IP-o-hostname-del-servidor>:50011:t
```

El sufijo `:t` indica Electrum TCP sin TLS. No uses los puertos `14022` ni
`12024` en digiwallet: son los puertos internos de RPC y P2P de DigiByte Core.

## Operación básica

```bash
# Nodo DigiByte
cd "$HOME/digibyte-docker"
sudo docker compose ps
sudo docker compose logs -f digibyte

# Índice Electrum
cd "$HOME/digibyte-electrs"
sudo docker compose ps
sudo docker compose logs -f electrs
```

Para actualizar imágenes sin borrar los datos:

```bash
sudo docker compose pull
sudo docker compose up -d
```

Haz copias de seguridad de `~/digibyte-docker/data`,
`~/digibyte-docker/config` y `~/digibyte-electrs/data`. No uses comandos que
eliminen volúmenes o directorios de datos si quieres conservar la sincronización.
