## `telegraf:alpine`

```console
$ docker pull telegraf@sha256:f25ea28084d19bf15374caa21efbe165c2a14f0916ccc09a61fc7a1889311c25
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `telegraf:alpine` - linux; amd64

```console
$ docker pull telegraf@sha256:9bf8c4b3d1c83d82b70392d6ca42c867595638ddddb44ffab46b5b2e4c3d2993
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **103.1 MB (103078113 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a08d9f78042834232ce2a417a61c71c88e79eeb6de2c1c7dbf80bb6a8889fad5`
-	Entrypoint: `["\/sbin\/tini","--","\/entrypoint.sh"]`
-	Default Command: `["telegraf"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:51 GMT
ADD alpine-minirootfs-3.23.8-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:51 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 18:18:11 GMT
RUN echo 'hosts: files dns' >> /etc/nsswitch.conf # buildkit
# Tue, 15 Dec 2026 18:18:12 GMT
RUN apk add --no-cache iputils ca-certificates net-snmp-tools procps lm_sensors tzdata setpriv libcap tini &&     update-ca-certificates # buildkit
# Tue, 15 Dec 2026 18:18:20 GMT
ENV TELEGRAF_VERSION=1.41.0
# Tue, 15 Dec 2026 18:18:20 GMT
RUN ARCH= &&     case "$(apk --print-arch)" in         x86_64) ARCH='amd64';;         aarch64) ARCH='arm64';;         *) echo "Unsupported architecture: $(apk --print-arch)"; exit 1;;     esac &&     set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     apk add --no-cache --virtual .build-deps wget gnupg tar &&     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done &&     wget --no-verbose https://dl.influxdata.com/telegraf/releases/telegraf-${TELEGRAF_VERSION}_linux_${ARCH}.tar.gz.asc &&     wget --no-verbose https://dl.influxdata.com/telegraf/releases/telegraf-${TELEGRAF_VERSION}_linux_${ARCH}.tar.gz &&     gpg --batch --verify telegraf-${TELEGRAF_VERSION}_linux_${ARCH}.tar.gz.asc telegraf-${TELEGRAF_VERSION}_linux_${ARCH}.tar.gz &&     mkdir -p /usr/src /etc/telegraf &&     tar -C /usr/src -xzf telegraf-${TELEGRAF_VERSION}_linux_${ARCH}.tar.gz &&     mv /usr/src/telegraf*/etc/telegraf/telegraf.conf /etc/telegraf/ &&     mkdir /etc/telegraf/telegraf.d &&     cp -a /usr/src/telegraf*/usr/bin/telegraf /usr/bin/ &&     gpgconf --kill all &&     rm -rf *.tar.gz* /usr/src /root/.gnupg &&     apk del .build-deps &&     addgroup -S telegraf &&     adduser -S telegraf -G telegraf &&     chown -R telegraf:telegraf /etc/telegraf &&     for g in $(id -Gn root); do [ "$g" = 'root' ] || delgroup root "$g"; done # buildkit
# Tue, 15 Dec 2026 18:18:20 GMT
EXPOSE map[8092/udp:{} 8094/tcp:{} 8125/udp:{}]
# Tue, 15 Dec 2026 18:18:20 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 15 Dec 2026 18:18:20 GMT
ENTRYPOINT ["/sbin/tini" "--" "/entrypoint.sh"]
# Tue, 15 Dec 2026 18:18:20 GMT
CMD ["telegraf"]
```

-	Layers:
	-	`sha256:74c614fb2c68574f50c582dcc9c18c46618bd6ff2019768190aacfb861ce51d2`  
		Last Modified: Thu, 05 Nov 2026 18:00:58 GMT  
		Size: 3.9 MB (3852589 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a43be8e76e71cf1fb0f8788c11e59cae561d1e4138971bce385cff78d05f5a47`  
		Last Modified: Tue, 15 Dec 2026 18:18:37 GMT  
		Size: 279.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e57fd7a7545ee5a0f8fb792a29c41150e8e371c4e9413d0173361305d6043f2`  
		Last Modified: Tue, 15 Dec 2026 18:18:37 GMT  
		Size: 2.6 MB (2578260 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9828153b1b1b31127e5eb7208df1d2c93d147148f73d177a21a7ef0f2930c337`  
		Last Modified: Tue, 15 Dec 2026 18:18:40 GMT  
		Size: 96.6 MB (96646350 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dfb4e7baaa152606d205d415361560dbe751f8f0165f7755afbb0d8ff395bea8`  
		Last Modified: Tue, 15 Dec 2026 18:18:37 GMT  
		Size: 635.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `telegraf:alpine` - unknown; unknown

```console
$ docker pull telegraf@sha256:9630373f431ff4a2c453d650cb5df948403c739972ae1f1c4558b044364c7bd6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.2 MB (1166988 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d91131cfdb8da503a4c6509d400a68b59801beae9100bc38bb654149494000a2`

```dockerfile
```

-	Layers:
	-	`sha256:98278a6f8f62bddec6c907d253017fc8a55c7331e6708ca1e494ee739356ea47`  
		Last Modified: Tue, 15 Dec 2026 18:18:37 GMT  
		Size: 1.2 MB (1151200 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:47229e4727fe18b86e6ab5696449629ba301e864182615dc86ccfd5cb7ce3ca2`  
		Last Modified: Tue, 15 Dec 2026 18:18:36 GMT  
		Size: 15.8 KB (15788 bytes)  
		MIME: application/vnd.in-toto+json

### `telegraf:alpine` - linux; arm64 variant v8

```console
$ docker pull telegraf@sha256:72fc6a9b90ae0e29b0779ac2e4d993872b1359ce046cc2d204fb99b2eb83e35e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **93.4 MB (93366284 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3489124f1d11df5c58031bb2245efc341b146c4d7bd40f061808c65afddbd6a8`
-	Entrypoint: `["\/sbin\/tini","--","\/entrypoint.sh"]`
-	Default Command: `["telegraf"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:48 GMT
ADD alpine-minirootfs-3.23.8-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:48 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 18:18:18 GMT
RUN echo 'hosts: files dns' >> /etc/nsswitch.conf # buildkit
# Tue, 15 Dec 2026 18:18:19 GMT
RUN apk add --no-cache iputils ca-certificates net-snmp-tools procps lm_sensors tzdata setpriv libcap tini &&     update-ca-certificates # buildkit
# Tue, 15 Dec 2026 18:18:27 GMT
ENV TELEGRAF_VERSION=1.41.0
# Tue, 15 Dec 2026 18:18:27 GMT
RUN ARCH= &&     case "$(apk --print-arch)" in         x86_64) ARCH='amd64';;         aarch64) ARCH='arm64';;         *) echo "Unsupported architecture: $(apk --print-arch)"; exit 1;;     esac &&     set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     apk add --no-cache --virtual .build-deps wget gnupg tar &&     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done &&     wget --no-verbose https://dl.influxdata.com/telegraf/releases/telegraf-${TELEGRAF_VERSION}_linux_${ARCH}.tar.gz.asc &&     wget --no-verbose https://dl.influxdata.com/telegraf/releases/telegraf-${TELEGRAF_VERSION}_linux_${ARCH}.tar.gz &&     gpg --batch --verify telegraf-${TELEGRAF_VERSION}_linux_${ARCH}.tar.gz.asc telegraf-${TELEGRAF_VERSION}_linux_${ARCH}.tar.gz &&     mkdir -p /usr/src /etc/telegraf &&     tar -C /usr/src -xzf telegraf-${TELEGRAF_VERSION}_linux_${ARCH}.tar.gz &&     mv /usr/src/telegraf*/etc/telegraf/telegraf.conf /etc/telegraf/ &&     mkdir /etc/telegraf/telegraf.d &&     cp -a /usr/src/telegraf*/usr/bin/telegraf /usr/bin/ &&     gpgconf --kill all &&     rm -rf *.tar.gz* /usr/src /root/.gnupg &&     apk del .build-deps &&     addgroup -S telegraf &&     adduser -S telegraf -G telegraf &&     chown -R telegraf:telegraf /etc/telegraf &&     for g in $(id -Gn root); do [ "$g" = 'root' ] || delgroup root "$g"; done # buildkit
# Tue, 15 Dec 2026 18:18:27 GMT
EXPOSE map[8092/udp:{} 8094/tcp:{} 8125/udp:{}]
# Tue, 15 Dec 2026 18:18:27 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 15 Dec 2026 18:18:27 GMT
ENTRYPOINT ["/sbin/tini" "--" "/entrypoint.sh"]
# Tue, 15 Dec 2026 18:18:27 GMT
CMD ["telegraf"]
```

-	Layers:
	-	`sha256:0aeae9e5c96856ad8a51ac2a81bf4ce73766c2199992b92fd9302dd7ec7a38de`  
		Last Modified: Thu, 05 Nov 2026 18:00:56 GMT  
		Size: 4.2 MB (4190221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4bf247a4e2b2d9792e01f3f3575a060dc42c964f5c48b67bdcbccedcf71a635b`  
		Last Modified: Tue, 15 Dec 2026 18:18:42 GMT  
		Size: 279.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f69c24e07f17b7c50506416959ca8f5aaa62db1d83940f9f1e5bd0200780f43`  
		Last Modified: Tue, 15 Dec 2026 18:18:42 GMT  
		Size: 2.6 MB (2628616 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fba7ea2c541e9ae7a49b548827eb9dca82869d39819c23ab4737db7b334706e0`  
		Last Modified: Tue, 15 Dec 2026 18:18:44 GMT  
		Size: 86.5 MB (86546533 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd51694884c13f67303b7d81467ffc77a46cb5b287a6df2775cc463cde1c1439`  
		Last Modified: Tue, 15 Dec 2026 18:18:42 GMT  
		Size: 635.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `telegraf:alpine` - unknown; unknown

```console
$ docker pull telegraf@sha256:c999c0a78d2422cbe7993035ab78252c4fc53be40fa2d4cb649d0b40eb01d253
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.2 MB (1162099 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dfd235b1168737b65c5f0011bfb2a4d60dd40fd96c21dbf6a278f51406ea562a`

```dockerfile
```

-	Layers:
	-	`sha256:e3e5993557c2807412222b5c8526cc57632b8d969ae8738ade3f5f3eefa5b06d`  
		Last Modified: Tue, 15 Dec 2026 18:18:42 GMT  
		Size: 1.1 MB (1146189 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f2c3ea597e8a3d0a355d8061bcfb9c8d701c3ee8dd009b92eebbd7cf1db8e7a9`  
		Last Modified: Tue, 15 Dec 2026 18:18:42 GMT  
		Size: 15.9 KB (15910 bytes)  
		MIME: application/vnd.in-toto+json
