## `influxdb:2-alpine`

```console
$ docker pull influxdb@sha256:cc97594eb3ee5543f1d3a7cd86f77cb3e9eac03247d4f1ef4d9a150a65bcaf38
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `influxdb:2-alpine` - linux; amd64

```console
$ docker pull influxdb@sha256:3909a94bf3f243b0cd442f0bd716a702c453691f8e1232e47eb827c30c88dcae
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **89.0 MB (89001897 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0afeb2f767a079e8408dde4730c3f13c8b30e93dd064b7c27f90c5c3d094d363`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:51 GMT
ADD alpine-minirootfs-3.23.8-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:51 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 21:04:21 GMT
RUN echo 'hosts: files dns' >> /etc/nsswitch.conf # buildkit
# Tue, 08 Dec 2026 21:04:44 GMT
RUN apk add --no-cache       bash       ca-certificates       curl       gnupg       run-parts       setpriv       tzdata &&     update-ca-certificates # buildkit
# Tue, 08 Dec 2026 21:04:45 GMT
RUN case "$(apk --print-arch)" in       x86_64)  arch=amd64 ;;       aarch64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     curl -fL "https://github.com/TomWright/dasel/releases/download/v3.4.1/dasel_linux_${arch}.gz" | gzip -d > /usr/local/bin/dasel &&     case ${arch} in       amd64) echo '3c947a8dcd88856a32c172081db091c38059394fb57a15fa43871f6d046427e1  /usr/local/bin/dasel' ;;       arm64) echo 'a128c5554c53e6e4af880700adba1d212ce651db208da1592fb1cae0e959cbc6  /usr/local/bin/dasel' ;;     esac | sha256sum -c - &&     chmod +x /usr/local/bin/dasel &&     dasel version # buildkit
# Tue, 08 Dec 2026 21:04:45 GMT
RUN addgroup -S -g 1000 influxdb &&     adduser -S -G influxdb -u 1000 -h /home/influxdb -s /bin/sh influxdb &&     mkdir -p /home/influxdb &&     chown -R influxdb:influxdb /home/influxdb # buildkit
# Tue, 08 Dec 2026 21:04:47 GMT
ENV INFLUXDB_VERSION=2.10.3
# Tue, 08 Dec 2026 21:04:47 GMT
RUN case "$(apk --print-arch)" in       x86_64)  arch=amd64 ;;       aarch64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys       24C975CBA61A024EE1B631787C3D57159FC2F927 &&    curl -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz"          -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc" &&     gpg --batch --verify "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc"                          "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz" &&     tar xzf "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz" &&     cp "influxdb2-${INFLUXDB_VERSION}/influxd" /usr/local/bin/influxd &&     rm -rf "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz"            "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc"            "influxdb2-${INFLUXDB_VERSION}" &&     influxd version # buildkit
# Tue, 08 Dec 2026 21:04:47 GMT
ENV INFLUX_CLI_VERSION=2.9.1
# Tue, 08 Dec 2026 21:04:48 GMT
RUN case "$(apk --print-arch)" in       x86_64)  arch=amd64 ;;       aarch64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys       24C975CBA61A024EE1B631787C3D57159FC2F927 &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz"          -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc" &&     gpg --batch --verify "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc"                          "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz" &&     tar xzf "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz" -C /usr/local/bin ./influx &&     rm -rf "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz"            "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc" &&     influx version # buildkit
# Tue, 08 Dec 2026 21:04:48 GMT
RUN mkdir /docker-entrypoint-initdb.d &&     mkdir -p /var/lib/influxdb2 &&     chown -R influxdb:influxdb /var/lib/influxdb2 &&     mkdir -p /etc/influxdb2 &&     chown -R influxdb:influxdb /etc/influxdb2 # buildkit
# Tue, 08 Dec 2026 21:04:48 GMT
VOLUME [/var/lib/influxdb2 /etc/influxdb2]
# Tue, 08 Dec 2026 21:04:48 GMT
COPY default-config.yml /etc/defaults/influxdb2/config.yml # buildkit
# Tue, 08 Dec 2026 21:04:48 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 08 Dec 2026 21:04:48 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 08 Dec 2026 21:04:48 GMT
CMD ["influxd"]
# Tue, 08 Dec 2026 21:04:48 GMT
EXPOSE map[8086/tcp:{}]
# Tue, 08 Dec 2026 21:04:48 GMT
ENV INFLUX_CONFIGS_PATH=/etc/influxdb2/influx-configs
# Tue, 08 Dec 2026 21:04:48 GMT
ENV INFLUXD_INIT_PORT=9999
# Tue, 08 Dec 2026 21:04:48 GMT
ENV INFLUXD_INIT_PING_ATTEMPTS=600
# Tue, 08 Dec 2026 21:04:48 GMT
ENV DOCKER_INFLUXDB_INIT_CLI_CONFIG_NAME=default
```

-	Layers:
	-	`sha256:74c614fb2c68574f50c582dcc9c18c46618bd6ff2019768190aacfb861ce51d2`  
		Last Modified: Thu, 05 Nov 2026 18:00:58 GMT  
		Size: 3.9 MB (3852589 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:76a94a3f75657026a2b5c7d211df670bbd64011a1a8f028b4eb2bf76222cf2e8`  
		Last Modified: Tue, 08 Dec 2026 21:04:36 GMT  
		Size: 279.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9705a5c1e45cfacdcb142c8d031a6a475daa4413de497d900f18c1a38c521705`  
		Last Modified: Tue, 08 Dec 2026 21:04:59 GMT  
		Size: 10.2 MB (10234129 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:643be5cd21f55ae9a5958af95cad10a6e72b8aee5e794a5c814f227cf2af2375`  
		Last Modified: Tue, 08 Dec 2026 21:04:58 GMT  
		Size: 3.8 MB (3822796 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b45db1420b069731d4931f78cc80a3ea419f80819e2f44a59e7b3c6efa37903`  
		Last Modified: Tue, 08 Dec 2026 21:04:58 GMT  
		Size: 949.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:01d171a9bc31e8256b5c18d043d897f9d5f714aed2b1ffe1890dd8f618867c65`  
		Last Modified: Tue, 08 Dec 2026 21:05:00 GMT  
		Size: 57.6 MB (57607047 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:701e57085378003686494f69b2f4897793d3295e0a97faa545d37ef7e54f236a`  
		Last Modified: Tue, 08 Dec 2026 21:05:00 GMT  
		Size: 13.5 MB (13476878 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37c4905c46b27e2186df45f3c6e39518f770d1e6944bee341a75da76eb0d62e7`  
		Last Modified: Tue, 08 Dec 2026 21:05:00 GMT  
		Size: 210.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9ed599eaf8d66edb0bef2ef4f787249423854d66c83574e0a001bfc06ffe721`  
		Last Modified: Tue, 08 Dec 2026 21:05:00 GMT  
		Size: 234.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e99288e71d3cd49f90427137b7b15944620437350c63df8a7bbcbb1a948632df`  
		Last Modified: Tue, 08 Dec 2026 21:05:01 GMT  
		Size: 6.8 KB (6786 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:2-alpine` - unknown; unknown

```console
$ docker pull influxdb@sha256:feb104e7ff93dd9276b8f9a244959b1832b9a90a63deafcf3720724ca7bbb478
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **967.4 KB (967367 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dd5a0fd733605970a7bd5d8cb99d40aab939b4b259f7cd5ea111a9c63dbaa33d`

```dockerfile
```

-	Layers:
	-	`sha256:4c2503896e11e164b8c1c540ffa9f76a81e5e8af8ddd06791d7e5b6cae385bb5`  
		Last Modified: Tue, 08 Dec 2026 21:04:58 GMT  
		Size: 936.7 KB (936748 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:79f5f3f0af2899ac366b0a82311e4a02c63bc54ba4695d573bb3ee1531e7a7e3`  
		Last Modified: Tue, 08 Dec 2026 21:04:58 GMT  
		Size: 30.6 KB (30619 bytes)  
		MIME: application/vnd.in-toto+json

### `influxdb:2-alpine` - linux; arm64 variant v8

```console
$ docker pull influxdb@sha256:83ce98ab53928f2e82536ff3ce630c3a827dfd3e6df24afe1a8dd9bbdf4613b4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **84.9 MB (84901514 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b0647d7d97cbedb12de3392df30df04a7595f0ab8ed45f4f6c706eb93d403e33`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:48 GMT
ADD alpine-minirootfs-3.23.8-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:48 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 21:04:39 GMT
RUN echo 'hosts: files dns' >> /etc/nsswitch.conf # buildkit
# Tue, 08 Dec 2026 21:04:40 GMT
RUN apk add --no-cache       bash       ca-certificates       curl       gnupg       run-parts       setpriv       tzdata &&     update-ca-certificates # buildkit
# Tue, 08 Dec 2026 21:04:41 GMT
RUN case "$(apk --print-arch)" in       x86_64)  arch=amd64 ;;       aarch64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     curl -fL "https://github.com/TomWright/dasel/releases/download/v3.4.1/dasel_linux_${arch}.gz" | gzip -d > /usr/local/bin/dasel &&     case ${arch} in       amd64) echo '3c947a8dcd88856a32c172081db091c38059394fb57a15fa43871f6d046427e1  /usr/local/bin/dasel' ;;       arm64) echo 'a128c5554c53e6e4af880700adba1d212ce651db208da1592fb1cae0e959cbc6  /usr/local/bin/dasel' ;;     esac | sha256sum -c - &&     chmod +x /usr/local/bin/dasel &&     dasel version # buildkit
# Tue, 08 Dec 2026 21:04:41 GMT
RUN addgroup -S -g 1000 influxdb &&     adduser -S -G influxdb -u 1000 -h /home/influxdb -s /bin/sh influxdb &&     mkdir -p /home/influxdb &&     chown -R influxdb:influxdb /home/influxdb # buildkit
# Tue, 08 Dec 2026 21:04:43 GMT
ENV INFLUXDB_VERSION=2.10.3
# Tue, 08 Dec 2026 21:04:43 GMT
RUN case "$(apk --print-arch)" in       x86_64)  arch=amd64 ;;       aarch64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys       24C975CBA61A024EE1B631787C3D57159FC2F927 &&    curl -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz"          -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc" &&     gpg --batch --verify "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc"                          "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz" &&     tar xzf "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz" &&     cp "influxdb2-${INFLUXDB_VERSION}/influxd" /usr/local/bin/influxd &&     rm -rf "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz"            "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc"            "influxdb2-${INFLUXDB_VERSION}" &&     influxd version # buildkit
# Tue, 08 Dec 2026 21:04:43 GMT
ENV INFLUX_CLI_VERSION=2.9.1
# Tue, 08 Dec 2026 21:04:44 GMT
RUN case "$(apk --print-arch)" in       x86_64)  arch=amd64 ;;       aarch64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys       24C975CBA61A024EE1B631787C3D57159FC2F927 &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz"          -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc" &&     gpg --batch --verify "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc"                          "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz" &&     tar xzf "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz" -C /usr/local/bin ./influx &&     rm -rf "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz"            "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc" &&     influx version # buildkit
# Tue, 08 Dec 2026 21:04:44 GMT
RUN mkdir /docker-entrypoint-initdb.d &&     mkdir -p /var/lib/influxdb2 &&     chown -R influxdb:influxdb /var/lib/influxdb2 &&     mkdir -p /etc/influxdb2 &&     chown -R influxdb:influxdb /etc/influxdb2 # buildkit
# Tue, 08 Dec 2026 21:04:44 GMT
VOLUME [/var/lib/influxdb2 /etc/influxdb2]
# Tue, 08 Dec 2026 21:04:44 GMT
COPY default-config.yml /etc/defaults/influxdb2/config.yml # buildkit
# Tue, 08 Dec 2026 21:04:44 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 08 Dec 2026 21:04:44 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 08 Dec 2026 21:04:44 GMT
CMD ["influxd"]
# Tue, 08 Dec 2026 21:04:44 GMT
EXPOSE map[8086/tcp:{}]
# Tue, 08 Dec 2026 21:04:44 GMT
ENV INFLUX_CONFIGS_PATH=/etc/influxdb2/influx-configs
# Tue, 08 Dec 2026 21:04:44 GMT
ENV INFLUXD_INIT_PORT=9999
# Tue, 08 Dec 2026 21:04:44 GMT
ENV INFLUXD_INIT_PING_ATTEMPTS=600
# Tue, 08 Dec 2026 21:04:44 GMT
ENV DOCKER_INFLUXDB_INIT_CLI_CONFIG_NAME=default
```

-	Layers:
	-	`sha256:0aeae9e5c96856ad8a51ac2a81bf4ce73766c2199992b92fd9302dd7ec7a38de`  
		Last Modified: Thu, 05 Nov 2026 18:00:56 GMT  
		Size: 4.2 MB (4190221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d2ba41e5c3df3809e9d4c942ec0883ea46a7114363dfb5fe6652364e7639a2f`  
		Last Modified: Tue, 08 Dec 2026 21:04:54 GMT  
		Size: 279.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ddcb87c124672b4664f71cb69731f07267848adf09fdabcb16633fa2103dd558`  
		Last Modified: Tue, 08 Dec 2026 21:04:55 GMT  
		Size: 10.2 MB (10187372 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:436df60eb815c040791a3135cf60451ef7a18154a068b58a7245df969b7ec536`  
		Last Modified: Tue, 08 Dec 2026 21:04:55 GMT  
		Size: 3.5 MB (3459171 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3c34eafed3b7ed2c3fd4dde5899a985329b8349e072e0e105725cb553284de6f`  
		Last Modified: Tue, 08 Dec 2026 21:04:55 GMT  
		Size: 950.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2df4cd379a2f170831878a9f059cba827c25009140018794acce7a9c74c4f846`  
		Last Modified: Tue, 08 Dec 2026 21:04:57 GMT  
		Size: 54.7 MB (54675387 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9bcf6df4d192ab3b699f6ece054880caafebc3b81ccd1b61a74033193fb7c824`  
		Last Modified: Tue, 08 Dec 2026 21:04:56 GMT  
		Size: 12.4 MB (12380903 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ebf791765775473a8c7eb4d3e607081d4fb7d266825e9ea2b58bd1a8b51d78bb`  
		Last Modified: Tue, 08 Dec 2026 21:04:56 GMT  
		Size: 210.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:614b34747e05c33a3c8114af9106d60f2d762d50fd146607c2b11c5429df2cb4`  
		Last Modified: Tue, 08 Dec 2026 21:04:56 GMT  
		Size: 234.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:833e5dc45ea433787c82bdc6bb53ffa6dc1c26c5f2723c3a9e8fc895bb109027`  
		Last Modified: Tue, 08 Dec 2026 21:04:57 GMT  
		Size: 6.8 KB (6787 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:2-alpine` - unknown; unknown

```console
$ docker pull influxdb@sha256:640fc289fba24de9eda274a49ca85f5819aeddca36c73bccfa2e57d2922739af
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **966.2 KB (966160 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:445b609b15c61f6f82800e3dd7e1550d652bf6a00a088cf2553210161e19a4d0`

```dockerfile
```

-	Layers:
	-	`sha256:917444077b02aec02a47988f90c43bbee39ada468bbc2aa7cd432668a6e515cf`  
		Last Modified: Tue, 08 Dec 2026 21:04:55 GMT  
		Size: 935.3 KB (935347 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:34f2735d5f8461f5bf6be7dbd23b8e9da5b450327a6b33447e2e7bef2b5a54db`  
		Last Modified: Tue, 08 Dec 2026 21:04:55 GMT  
		Size: 30.8 KB (30813 bytes)  
		MIME: application/vnd.in-toto+json
