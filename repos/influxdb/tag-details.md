<!-- THIS FILE IS GENERATED VIA './update-remote.sh' -->

# Tags of `influxdb`

-	[`influxdb:1.11-data`](#influxdb111-data)
-	[`influxdb:1.11-data-alpine`](#influxdb111-data-alpine)
-	[`influxdb:1.11-meta`](#influxdb111-meta)
-	[`influxdb:1.11-meta-alpine`](#influxdb111-meta-alpine)
-	[`influxdb:1.11.10-data`](#influxdb11110-data)
-	[`influxdb:1.11.10-data-alpine`](#influxdb11110-data-alpine)
-	[`influxdb:1.11.10-meta`](#influxdb11110-meta)
-	[`influxdb:1.11.10-meta-alpine`](#influxdb11110-meta-alpine)
-	[`influxdb:1.12-data`](#influxdb112-data)
-	[`influxdb:1.12-data-alpine`](#influxdb112-data-alpine)
-	[`influxdb:1.12-meta`](#influxdb112-meta)
-	[`influxdb:1.12-meta-alpine`](#influxdb112-meta-alpine)
-	[`influxdb:1.12.5-data`](#influxdb1125-data)
-	[`influxdb:1.12.5-data-alpine`](#influxdb1125-data-alpine)
-	[`influxdb:1.12.5-meta`](#influxdb1125-meta)
-	[`influxdb:1.12.5-meta-alpine`](#influxdb1125-meta-alpine)
-	[`influxdb:1.13`](#influxdb113)
-	[`influxdb:1.13-alpine`](#influxdb113-alpine)
-	[`influxdb:1.13-data`](#influxdb113-data)
-	[`influxdb:1.13-data-alpine`](#influxdb113-data-alpine)
-	[`influxdb:1.13-meta`](#influxdb113-meta)
-	[`influxdb:1.13-meta-alpine`](#influxdb113-meta-alpine)
-	[`influxdb:1.13.2`](#influxdb1132)
-	[`influxdb:1.13.2-alpine`](#influxdb1132-alpine)
-	[`influxdb:1.13.2-data`](#influxdb1132-data)
-	[`influxdb:1.13.2-data-alpine`](#influxdb1132-data-alpine)
-	[`influxdb:1.13.2-meta`](#influxdb1132-meta)
-	[`influxdb:1.13.2-meta-alpine`](#influxdb1132-meta-alpine)
-	[`influxdb:2`](#influxdb2)
-	[`influxdb:2-alpine`](#influxdb2-alpine)
-	[`influxdb:2.10`](#influxdb210)
-	[`influxdb:2.10-alpine`](#influxdb210-alpine)
-	[`influxdb:2.10.3`](#influxdb2103)
-	[`influxdb:2.10.3-alpine`](#influxdb2103-alpine)
-	[`influxdb:2.9`](#influxdb29)
-	[`influxdb:2.9-alpine`](#influxdb29-alpine)
-	[`influxdb:2.9.1`](#influxdb291)
-	[`influxdb:2.9.1-alpine`](#influxdb291-alpine)
-	[`influxdb:3-core`](#influxdb3-core)
-	[`influxdb:3-enterprise`](#influxdb3-enterprise)
-	[`influxdb:3.11-core`](#influxdb311-core)
-	[`influxdb:3.11-enterprise`](#influxdb311-enterprise)
-	[`influxdb:3.11.11-core`](#influxdb31111-core)
-	[`influxdb:3.11.11-enterprise`](#influxdb31111-enterprise)
-	[`influxdb:3.12-core`](#influxdb312-core)
-	[`influxdb:3.12-enterprise`](#influxdb312-enterprise)
-	[`influxdb:3.12.4-core`](#influxdb3124-core)
-	[`influxdb:3.12.4-enterprise`](#influxdb3124-enterprise)
-	[`influxdb:alpine`](#influxdbalpine)
-	[`influxdb:core`](#influxdbcore)
-	[`influxdb:data`](#influxdbdata)
-	[`influxdb:data-alpine`](#influxdbdata-alpine)
-	[`influxdb:enterprise`](#influxdbenterprise)
-	[`influxdb:latest`](#influxdblatest)
-	[`influxdb:meta`](#influxdbmeta)
-	[`influxdb:meta-alpine`](#influxdbmeta-alpine)

## `influxdb:1.11-data`

```console
$ docker pull influxdb@sha256:edf742119af295b6b7479edb722cabc41170e03fcac98cf5e1de242b03ae4242
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `influxdb:1.11-data` - linux; amd64

```console
$ docker pull influxdb@sha256:ca3fd64cea58863c23ee99a304c4fca280413cfbefc94cdeb9436d68d853ec8a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **118.3 MB (118331243 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1c591dc42af6bb673c381d64a91b1f1e863bdae6b9224be68582370e3492d5db`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:40:42 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:33:14 GMT
RUN set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done # buildkit
# Sat, 19 Dec 2026 03:33:16 GMT
ENV INFLUXDB_VERSION=1.11.10-c1.11.10
# Sat, 19 Dec 2026 03:33:16 GMT
RUN wget --no-verbose https://dl.influxdata.com/enterprise/releases/influxdb-data_${INFLUXDB_VERSION}_amd64.deb.asc &&     wget --no-verbose https://dl.influxdata.com/enterprise/releases/influxdb-data_${INFLUXDB_VERSION}_amd64.deb &&     gpg --batch --verify influxdb-data_${INFLUXDB_VERSION}_amd64.deb.asc influxdb-data_${INFLUXDB_VERSION}_amd64.deb &&     dpkg -i influxdb-data_${INFLUXDB_VERSION}_amd64.deb &&     rm -f influxdb-data_${INFLUXDB_VERSION}_amd64.deb* # buildkit
# Sat, 19 Dec 2026 03:33:16 GMT
COPY influxdb.conf /etc/influxdb/influxdb.conf # buildkit
# Sat, 19 Dec 2026 03:33:16 GMT
EXPOSE map[8086/tcp:{}]
# Sat, 19 Dec 2026 03:33:16 GMT
VOLUME [/var/lib/influxdb]
# Sat, 19 Dec 2026 03:33:16 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Sat, 19 Dec 2026 03:33:16 GMT
COPY init-influxdb.sh /init-influxdb.sh # buildkit
# Sat, 19 Dec 2026 03:33:16 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 19 Dec 2026 03:33:16 GMT
CMD ["influxd"]
```

-	Layers:
	-	`sha256:7a0f09ed50fc45b7720dfd8e71b473402e44de0efabdc9f035e153a488a19033`  
		Last Modified: Sat, 19 Dec 2026 01:15:57 GMT  
		Size: 48.5 MB (48533776 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:947a1ddac05962828b377dd99187238e77dba9c240bdc36c788f0b9d61ad614d`  
		Last Modified: Sat, 19 Dec 2026 02:40:51 GMT  
		Size: 23.9 MB (23873314 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61058c02f750062ae55358de4a71bc2f7891d02f7a064bc22ae183adb10ca0a3`  
		Last Modified: Sat, 19 Dec 2026 03:33:29 GMT  
		Size: 5.1 KB (5070 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cf8c62f7732b61078953d8e5c451a613a77980ecdbae668d14430bcfd5e2388d`  
		Last Modified: Sat, 19 Dec 2026 03:33:30 GMT  
		Size: 45.9 MB (45917309 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d5f93e528c7c8e39f27b8ab40aee5d8109df5a20372aa220c39ead5782e68f23`  
		Last Modified: Sat, 19 Dec 2026 03:33:29 GMT  
		Size: 242.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:34668b71f0414fe33440c9f989f8fcd381f4be109c6879f253ed7471e37d39fd`  
		Last Modified: Sat, 19 Dec 2026 03:33:29 GMT  
		Size: 251.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6601a4c8bc8979fd3ec9fbc62bb83d2833301eb3bd1a1866931a77f7282683da`  
		Last Modified: Sat, 19 Dec 2026 03:33:30 GMT  
		Size: 1.3 KB (1281 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:1.11-data` - unknown; unknown

```console
$ docker pull influxdb@sha256:0e9c0a47abada54d5744c841f75346c09ad08e336907f45bb54a8809dc485815
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.1 MB (5103557 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:40c48e247f63899e8fde26eb6d929e408fb47ad5b27d255081c09f9a2de1fc34`

```dockerfile
```

-	Layers:
	-	`sha256:a54b2f50292f63bec035acd36fd55c73cffe6a9678f5471557e8e5fba54793ef`  
		Last Modified: Sat, 19 Dec 2026 03:33:29 GMT  
		Size: 5.1 MB (5088912 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ea3d9947db757fb41485f60a23ab089c6ac89b70319d5a1f8da0b3d0e9c9df47`  
		Last Modified: Sat, 19 Dec 2026 03:33:29 GMT  
		Size: 14.6 KB (14645 bytes)  
		MIME: application/vnd.in-toto+json

## `influxdb:1.11-data-alpine`

```console
$ docker pull influxdb@sha256:8796a3b553a63b02156a33eec4632925433bfb06c87fd2d8a1ef89a761343bd9
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `influxdb:1.11-data-alpine` - linux; amd64

```console
$ docker pull influxdb@sha256:e6bec3b71e7fbea8d19db3dda75a37e8e0fdd03d263cf6f04a35519444244a88
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **53.9 MB (53854488 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:df5bf51c112862b782d0cefe1a0beaaddb0924a05e068fd157143f619dcea50d`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:51 GMT
ADD alpine-minirootfs-3.23.8-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:51 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 21:04:21 GMT
RUN echo 'hosts: files dns' >> /etc/nsswitch.conf # buildkit
# Tue, 08 Dec 2026 21:04:22 GMT
RUN apk add --no-cache tzdata bash ca-certificates &&     update-ca-certificates # buildkit
# Tue, 08 Dec 2026 21:04:27 GMT
ENV INFLUXDB_VERSION=1.11.10-c1.11.10
# Tue, 08 Dec 2026 21:04:27 GMT
RUN set -ex &&     apk add --no-cache --virtual .build-deps wget gnupg tar &&     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done &&     wget --no-verbose https://dl.influxdata.com/enterprise/releases/influxdb-data-${INFLUXDB_VERSION}_linux_amd64.tar.gz.asc &&     wget --no-verbose https://dl.influxdata.com/enterprise/releases/influxdb-data-${INFLUXDB_VERSION}_linux_amd64.tar.gz &&     gpg --batch --verify influxdb-data-${INFLUXDB_VERSION}_linux_amd64.tar.gz.asc influxdb-data-${INFLUXDB_VERSION}_linux_amd64.tar.gz &&     mkdir -p /usr/src &&     tar -C /usr/src -xzf influxdb-data-${INFLUXDB_VERSION}_linux_amd64.tar.gz &&     rm -f /usr/src/influxdb-*/influxdb.conf &&     chmod +x /usr/src/influxdb-data-${INFLUXDB_VERSION}/* &&     cp -a /usr/src/influxdb-data-${INFLUXDB_VERSION}/. /usr/bin/ &&     gpgconf --kill all &&     rm -rf *.tar.gz* /usr/src /root/.gnupg &&     apk del .build-deps # buildkit
# Tue, 08 Dec 2026 21:04:27 GMT
COPY influxdb.conf /etc/influxdb/influxdb.conf # buildkit
# Tue, 08 Dec 2026 21:04:27 GMT
EXPOSE map[8086/tcp:{}]
# Tue, 08 Dec 2026 21:04:27 GMT
VOLUME [/var/lib/influxdb]
# Tue, 08 Dec 2026 21:04:27 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 08 Dec 2026 21:04:27 GMT
COPY init-influxdb.sh /init-influxdb.sh # buildkit
# Tue, 08 Dec 2026 21:04:27 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 08 Dec 2026 21:04:27 GMT
CMD ["influxd"]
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
	-	`sha256:1ecc0a03dde9adc8f90f11ebcc6233fb3c2ca16ecc740c1a5f199edec8294f55`  
		Last Modified: Tue, 08 Dec 2026 21:04:37 GMT  
		Size: 1.2 MB (1225099 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef98a3a6ad2396294145dd0e8236741c53c73be74f765b557342c8b033eeb354`  
		Last Modified: Tue, 08 Dec 2026 21:04:38 GMT  
		Size: 48.8 MB (48774749 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b42070a95fd7eb1bb7dfc842b3ec0c6367ebba49ae16f7b15f0c56e59e46659`  
		Last Modified: Tue, 08 Dec 2026 21:04:37 GMT  
		Size: 241.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1129165e312ef3f90530c4f05fd1d3505f05bc2951c73921b97717424fbe3704`  
		Last Modified: Tue, 08 Dec 2026 21:04:38 GMT  
		Size: 251.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e92b7d3e18b2b04618261a8f814de8bd2beeca4c13bfb7bc55467e1fbc39e69`  
		Last Modified: Tue, 08 Dec 2026 21:04:38 GMT  
		Size: 1.3 KB (1280 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:1.11-data-alpine` - unknown; unknown

```console
$ docker pull influxdb@sha256:6535ffe21053923be7234ea0b96501f36f97ce4b8a061119f286b7c96ddc5680
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **775.2 KB (775195 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:abecf022819ecf00050d8b0483c5cf818adf4af243ba54e75c081c0a501f7851`

```dockerfile
```

-	Layers:
	-	`sha256:f00c410847a8811140600028a1503576e4776f15f66b5d82ba71311130307d3c`  
		Last Modified: Tue, 08 Dec 2026 21:04:37 GMT  
		Size: 758.5 KB (758526 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:de826f6fd7d8e50e53cd82a1047662e53298f71264a17d9af6344b718ad6f586`  
		Last Modified: Tue, 08 Dec 2026 21:04:37 GMT  
		Size: 16.7 KB (16669 bytes)  
		MIME: application/vnd.in-toto+json

## `influxdb:1.11-meta`

```console
$ docker pull influxdb@sha256:686a176cefbf4c7221f5ca99f1e4fa48fdc32681527038973fee14896bf1f8c5
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `influxdb:1.11-meta` - linux; amd64

```console
$ docker pull influxdb@sha256:f2419b6be74bf84798702989a2a16cde6e2dd2d417924745f8cdd524f059f83e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **93.7 MB (93742553 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c9ccd321d4b28d9b8ae7d549c7840824096722ad206c371f2c6038d6cb73b5e0`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd-meta"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:40:42 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:33:30 GMT
RUN set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done # buildkit
# Sat, 19 Dec 2026 03:33:31 GMT
ENV INFLUXDB_VERSION=1.11.10-c1.11.10
# Sat, 19 Dec 2026 03:33:31 GMT
RUN wget --no-verbose https://dl.influxdata.com/enterprise/releases/influxdb-meta_${INFLUXDB_VERSION}_amd64.deb.asc &&     wget --no-verbose https://dl.influxdata.com/enterprise/releases/influxdb-meta_${INFLUXDB_VERSION}_amd64.deb &&     gpg --batch --verify influxdb-meta_${INFLUXDB_VERSION}_amd64.deb.asc influxdb-meta_${INFLUXDB_VERSION}_amd64.deb &&     dpkg -i influxdb-meta_${INFLUXDB_VERSION}_amd64.deb &&     rm -f influxdb-meta_${INFLUXDB_VERSION}_amd64.deb* # buildkit
# Sat, 19 Dec 2026 03:33:31 GMT
COPY influxdb-meta.conf /etc/influxdb/influxdb-meta.conf # buildkit
# Sat, 19 Dec 2026 03:33:31 GMT
EXPOSE map[8091/tcp:{}]
# Sat, 19 Dec 2026 03:33:31 GMT
VOLUME [/var/lib/influxdb]
# Sat, 19 Dec 2026 03:33:31 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Sat, 19 Dec 2026 03:33:31 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 19 Dec 2026 03:33:31 GMT
CMD ["influxd-meta"]
```

-	Layers:
	-	`sha256:7a0f09ed50fc45b7720dfd8e71b473402e44de0efabdc9f035e153a488a19033`  
		Last Modified: Sat, 19 Dec 2026 01:15:57 GMT  
		Size: 48.5 MB (48533776 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:947a1ddac05962828b377dd99187238e77dba9c240bdc36c788f0b9d61ad614d`  
		Last Modified: Sat, 19 Dec 2026 02:40:51 GMT  
		Size: 23.9 MB (23873314 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2f1b2d85afabaeed893ec973937948515ae878b557e459dcb6ab1a6ffebeadca`  
		Last Modified: Sat, 19 Dec 2026 03:33:41 GMT  
		Size: 5.1 KB (5055 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b37b4daed17fecd987222aa8cc1cca9ca98b5e0d89dab7c81e5d834178aae156`  
		Last Modified: Sat, 19 Dec 2026 03:33:42 GMT  
		Size: 21.3 MB (21329841 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ea7e13684000a1985a4eab4c3900cd91bbce52d586d8355e92e6c280a96b3dfc`  
		Last Modified: Sat, 19 Dec 2026 03:33:41 GMT  
		Size: 196.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:52061d549c1ab97d045600433ce17410f181429ae4c2166a461aecc016135aac`  
		Last Modified: Sat, 19 Dec 2026 03:33:41 GMT  
		Size: 371.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:1.11-meta` - unknown; unknown

```console
$ docker pull influxdb@sha256:a9d972c0deafc63ed15dd8a315874676c2bb8e77bc9a1981a2fabcfb0831afa2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.8 MB (4821467 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b311ab4d85d9dc95c1efbb098dfcdbaec97fbf6d8096bad9aa8627c63f3d89c0`

```dockerfile
```

-	Layers:
	-	`sha256:beca77d5ad9231ba580810ccacadb074030cc5dfafafc7798d6763dabd625c30`  
		Last Modified: Sat, 19 Dec 2026 03:33:41 GMT  
		Size: 4.8 MB (4808463 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:db77f1b08d39df9a6ab4850bfcba243850a66abc03788f27fc03087682a2b595`  
		Last Modified: Sat, 19 Dec 2026 03:33:41 GMT  
		Size: 13.0 KB (13004 bytes)  
		MIME: application/vnd.in-toto+json

## `influxdb:1.11-meta-alpine`

```console
$ docker pull influxdb@sha256:7e8443d40bc361d1b3bc3d71b7eac7f03dd5e1450e6d7a953097ff4c323ec1ef
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `influxdb:1.11-meta-alpine` - linux; amd64

```console
$ docker pull influxdb@sha256:c14dfa2cf95513677112db89da60cb0048b0245ef2ab05d26653613cb8622e3e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **29.3 MB (29274546 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:190b9edf986664408fc722861ef3d5ea459b75870f0954956aef6d86b3069b9b`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd-meta"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:51 GMT
ADD alpine-minirootfs-3.23.8-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:51 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 21:04:31 GMT
RUN echo 'hosts: files dns' >> /etc/nsswitch.conf # buildkit
# Tue, 08 Dec 2026 21:04:32 GMT
RUN apk add --no-cache tzdata bash ca-certificates &&     update-ca-certificates # buildkit
# Tue, 08 Dec 2026 21:04:36 GMT
ENV INFLUXDB_VERSION=1.11.10-c1.11.10
# Tue, 08 Dec 2026 21:04:36 GMT
RUN set -ex &&     apk add --no-cache --virtual .build-deps wget gnupg tar &&     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done &&     wget --no-verbose https://dl.influxdata.com/enterprise/releases/influxdb-meta-${INFLUXDB_VERSION}_linux_amd64.tar.gz.asc &&     wget --no-verbose https://dl.influxdata.com/enterprise/releases/influxdb-meta-${INFLUXDB_VERSION}_linux_amd64.tar.gz &&     gpg --batch --verify influxdb-meta-${INFLUXDB_VERSION}_linux_amd64.tar.gz.asc influxdb-meta-${INFLUXDB_VERSION}_linux_amd64.tar.gz &&     mkdir -p /usr/src &&     tar -C /usr/src -xzf influxdb-meta-${INFLUXDB_VERSION}_linux_amd64.tar.gz &&     rm -f /usr/src/influxdb-*/influxdb-meta.conf &&     chmod +x /usr/src/influxdb-meta-${INFLUXDB_VERSION}/* &&     cp -a /usr/src/influxdb-meta-${INFLUXDB_VERSION}/. /usr/bin/ &&     gpgconf --kill all &&     rm -rf *.tar.gz* /usr/src /root/.gnupg &&     apk del .build-deps # buildkit
# Tue, 08 Dec 2026 21:04:36 GMT
COPY influxdb-meta.conf /etc/influxdb/influxdb-meta.conf # buildkit
# Tue, 08 Dec 2026 21:04:36 GMT
EXPOSE map[8091/tcp:{}]
# Tue, 08 Dec 2026 21:04:36 GMT
VOLUME [/var/lib/influxdb]
# Tue, 08 Dec 2026 21:04:36 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 08 Dec 2026 21:04:36 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 08 Dec 2026 21:04:36 GMT
CMD ["influxd-meta"]
```

-	Layers:
	-	`sha256:74c614fb2c68574f50c582dcc9c18c46618bd6ff2019768190aacfb861ce51d2`  
		Last Modified: Thu, 05 Nov 2026 18:00:58 GMT  
		Size: 3.9 MB (3852589 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8db7fd6f326fbae86d3619c79703fc0cc6cd42ed7b80206df3f9cfbdd1cc960f`  
		Last Modified: Tue, 08 Dec 2026 21:04:43 GMT  
		Size: 279.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d10c5340002e46884a7b2f3fd09b7145e658085d6facafbd20f329097f092465`  
		Last Modified: Tue, 08 Dec 2026 21:04:43 GMT  
		Size: 1.2 MB (1225094 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f074846b106a3debcb503d38f5bf283385e8c0e1e5a430891d88b6a4ebbecd7`  
		Last Modified: Tue, 08 Dec 2026 21:04:44 GMT  
		Size: 24.2 MB (24196017 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:990081c0b1a94eeb9065e93073b1eb50783c2b37f4d60a127049cdc2048bc1ac`  
		Last Modified: Tue, 08 Dec 2026 21:04:43 GMT  
		Size: 194.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4ed98036d7ceea1461557a8ef582d2afd9dbcd1719f7b7676aa905b0290b3d0e`  
		Last Modified: Tue, 08 Dec 2026 21:04:44 GMT  
		Size: 373.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:1.11-meta-alpine` - unknown; unknown

```console
$ docker pull influxdb@sha256:b9be42009cf553d2fbe43c108dd13402a321e4eb79020db3bbe68ea1f5a65898
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **681.2 KB (681200 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e3f403063dd83667ff55ff05baba0c24e5a20896f96cb48f24e9e772b77b3aa1`

```dockerfile
```

-	Layers:
	-	`sha256:4ce1d0ea9fec8e602401ac6b6ef4108213697de13e1310d7e8885775647c9920`  
		Last Modified: Tue, 08 Dec 2026 21:04:43 GMT  
		Size: 666.2 KB (666155 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e86fd3471fbd78ff64e648e3d2bcbeca0afe600005f9754972bfe9a16aec8ff0`  
		Last Modified: Tue, 08 Dec 2026 21:04:43 GMT  
		Size: 15.0 KB (15045 bytes)  
		MIME: application/vnd.in-toto+json

## `influxdb:1.11.10-data`

```console
$ docker pull influxdb@sha256:edf742119af295b6b7479edb722cabc41170e03fcac98cf5e1de242b03ae4242
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `influxdb:1.11.10-data` - linux; amd64

```console
$ docker pull influxdb@sha256:ca3fd64cea58863c23ee99a304c4fca280413cfbefc94cdeb9436d68d853ec8a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **118.3 MB (118331243 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1c591dc42af6bb673c381d64a91b1f1e863bdae6b9224be68582370e3492d5db`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:40:42 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:33:14 GMT
RUN set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done # buildkit
# Sat, 19 Dec 2026 03:33:16 GMT
ENV INFLUXDB_VERSION=1.11.10-c1.11.10
# Sat, 19 Dec 2026 03:33:16 GMT
RUN wget --no-verbose https://dl.influxdata.com/enterprise/releases/influxdb-data_${INFLUXDB_VERSION}_amd64.deb.asc &&     wget --no-verbose https://dl.influxdata.com/enterprise/releases/influxdb-data_${INFLUXDB_VERSION}_amd64.deb &&     gpg --batch --verify influxdb-data_${INFLUXDB_VERSION}_amd64.deb.asc influxdb-data_${INFLUXDB_VERSION}_amd64.deb &&     dpkg -i influxdb-data_${INFLUXDB_VERSION}_amd64.deb &&     rm -f influxdb-data_${INFLUXDB_VERSION}_amd64.deb* # buildkit
# Sat, 19 Dec 2026 03:33:16 GMT
COPY influxdb.conf /etc/influxdb/influxdb.conf # buildkit
# Sat, 19 Dec 2026 03:33:16 GMT
EXPOSE map[8086/tcp:{}]
# Sat, 19 Dec 2026 03:33:16 GMT
VOLUME [/var/lib/influxdb]
# Sat, 19 Dec 2026 03:33:16 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Sat, 19 Dec 2026 03:33:16 GMT
COPY init-influxdb.sh /init-influxdb.sh # buildkit
# Sat, 19 Dec 2026 03:33:16 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 19 Dec 2026 03:33:16 GMT
CMD ["influxd"]
```

-	Layers:
	-	`sha256:7a0f09ed50fc45b7720dfd8e71b473402e44de0efabdc9f035e153a488a19033`  
		Last Modified: Sat, 19 Dec 2026 01:15:57 GMT  
		Size: 48.5 MB (48533776 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:947a1ddac05962828b377dd99187238e77dba9c240bdc36c788f0b9d61ad614d`  
		Last Modified: Sat, 19 Dec 2026 02:40:51 GMT  
		Size: 23.9 MB (23873314 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61058c02f750062ae55358de4a71bc2f7891d02f7a064bc22ae183adb10ca0a3`  
		Last Modified: Sat, 19 Dec 2026 03:33:29 GMT  
		Size: 5.1 KB (5070 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cf8c62f7732b61078953d8e5c451a613a77980ecdbae668d14430bcfd5e2388d`  
		Last Modified: Sat, 19 Dec 2026 03:33:30 GMT  
		Size: 45.9 MB (45917309 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d5f93e528c7c8e39f27b8ab40aee5d8109df5a20372aa220c39ead5782e68f23`  
		Last Modified: Sat, 19 Dec 2026 03:33:29 GMT  
		Size: 242.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:34668b71f0414fe33440c9f989f8fcd381f4be109c6879f253ed7471e37d39fd`  
		Last Modified: Sat, 19 Dec 2026 03:33:29 GMT  
		Size: 251.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6601a4c8bc8979fd3ec9fbc62bb83d2833301eb3bd1a1866931a77f7282683da`  
		Last Modified: Sat, 19 Dec 2026 03:33:30 GMT  
		Size: 1.3 KB (1281 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:1.11.10-data` - unknown; unknown

```console
$ docker pull influxdb@sha256:0e9c0a47abada54d5744c841f75346c09ad08e336907f45bb54a8809dc485815
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.1 MB (5103557 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:40c48e247f63899e8fde26eb6d929e408fb47ad5b27d255081c09f9a2de1fc34`

```dockerfile
```

-	Layers:
	-	`sha256:a54b2f50292f63bec035acd36fd55c73cffe6a9678f5471557e8e5fba54793ef`  
		Last Modified: Sat, 19 Dec 2026 03:33:29 GMT  
		Size: 5.1 MB (5088912 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ea3d9947db757fb41485f60a23ab089c6ac89b70319d5a1f8da0b3d0e9c9df47`  
		Last Modified: Sat, 19 Dec 2026 03:33:29 GMT  
		Size: 14.6 KB (14645 bytes)  
		MIME: application/vnd.in-toto+json

## `influxdb:1.11.10-data-alpine`

```console
$ docker pull influxdb@sha256:8796a3b553a63b02156a33eec4632925433bfb06c87fd2d8a1ef89a761343bd9
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `influxdb:1.11.10-data-alpine` - linux; amd64

```console
$ docker pull influxdb@sha256:e6bec3b71e7fbea8d19db3dda75a37e8e0fdd03d263cf6f04a35519444244a88
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **53.9 MB (53854488 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:df5bf51c112862b782d0cefe1a0beaaddb0924a05e068fd157143f619dcea50d`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:51 GMT
ADD alpine-minirootfs-3.23.8-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:51 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 21:04:21 GMT
RUN echo 'hosts: files dns' >> /etc/nsswitch.conf # buildkit
# Tue, 08 Dec 2026 21:04:22 GMT
RUN apk add --no-cache tzdata bash ca-certificates &&     update-ca-certificates # buildkit
# Tue, 08 Dec 2026 21:04:27 GMT
ENV INFLUXDB_VERSION=1.11.10-c1.11.10
# Tue, 08 Dec 2026 21:04:27 GMT
RUN set -ex &&     apk add --no-cache --virtual .build-deps wget gnupg tar &&     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done &&     wget --no-verbose https://dl.influxdata.com/enterprise/releases/influxdb-data-${INFLUXDB_VERSION}_linux_amd64.tar.gz.asc &&     wget --no-verbose https://dl.influxdata.com/enterprise/releases/influxdb-data-${INFLUXDB_VERSION}_linux_amd64.tar.gz &&     gpg --batch --verify influxdb-data-${INFLUXDB_VERSION}_linux_amd64.tar.gz.asc influxdb-data-${INFLUXDB_VERSION}_linux_amd64.tar.gz &&     mkdir -p /usr/src &&     tar -C /usr/src -xzf influxdb-data-${INFLUXDB_VERSION}_linux_amd64.tar.gz &&     rm -f /usr/src/influxdb-*/influxdb.conf &&     chmod +x /usr/src/influxdb-data-${INFLUXDB_VERSION}/* &&     cp -a /usr/src/influxdb-data-${INFLUXDB_VERSION}/. /usr/bin/ &&     gpgconf --kill all &&     rm -rf *.tar.gz* /usr/src /root/.gnupg &&     apk del .build-deps # buildkit
# Tue, 08 Dec 2026 21:04:27 GMT
COPY influxdb.conf /etc/influxdb/influxdb.conf # buildkit
# Tue, 08 Dec 2026 21:04:27 GMT
EXPOSE map[8086/tcp:{}]
# Tue, 08 Dec 2026 21:04:27 GMT
VOLUME [/var/lib/influxdb]
# Tue, 08 Dec 2026 21:04:27 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 08 Dec 2026 21:04:27 GMT
COPY init-influxdb.sh /init-influxdb.sh # buildkit
# Tue, 08 Dec 2026 21:04:27 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 08 Dec 2026 21:04:27 GMT
CMD ["influxd"]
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
	-	`sha256:1ecc0a03dde9adc8f90f11ebcc6233fb3c2ca16ecc740c1a5f199edec8294f55`  
		Last Modified: Tue, 08 Dec 2026 21:04:37 GMT  
		Size: 1.2 MB (1225099 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef98a3a6ad2396294145dd0e8236741c53c73be74f765b557342c8b033eeb354`  
		Last Modified: Tue, 08 Dec 2026 21:04:38 GMT  
		Size: 48.8 MB (48774749 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b42070a95fd7eb1bb7dfc842b3ec0c6367ebba49ae16f7b15f0c56e59e46659`  
		Last Modified: Tue, 08 Dec 2026 21:04:37 GMT  
		Size: 241.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1129165e312ef3f90530c4f05fd1d3505f05bc2951c73921b97717424fbe3704`  
		Last Modified: Tue, 08 Dec 2026 21:04:38 GMT  
		Size: 251.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e92b7d3e18b2b04618261a8f814de8bd2beeca4c13bfb7bc55467e1fbc39e69`  
		Last Modified: Tue, 08 Dec 2026 21:04:38 GMT  
		Size: 1.3 KB (1280 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:1.11.10-data-alpine` - unknown; unknown

```console
$ docker pull influxdb@sha256:6535ffe21053923be7234ea0b96501f36f97ce4b8a061119f286b7c96ddc5680
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **775.2 KB (775195 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:abecf022819ecf00050d8b0483c5cf818adf4af243ba54e75c081c0a501f7851`

```dockerfile
```

-	Layers:
	-	`sha256:f00c410847a8811140600028a1503576e4776f15f66b5d82ba71311130307d3c`  
		Last Modified: Tue, 08 Dec 2026 21:04:37 GMT  
		Size: 758.5 KB (758526 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:de826f6fd7d8e50e53cd82a1047662e53298f71264a17d9af6344b718ad6f586`  
		Last Modified: Tue, 08 Dec 2026 21:04:37 GMT  
		Size: 16.7 KB (16669 bytes)  
		MIME: application/vnd.in-toto+json

## `influxdb:1.11.10-meta`

```console
$ docker pull influxdb@sha256:686a176cefbf4c7221f5ca99f1e4fa48fdc32681527038973fee14896bf1f8c5
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `influxdb:1.11.10-meta` - linux; amd64

```console
$ docker pull influxdb@sha256:f2419b6be74bf84798702989a2a16cde6e2dd2d417924745f8cdd524f059f83e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **93.7 MB (93742553 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c9ccd321d4b28d9b8ae7d549c7840824096722ad206c371f2c6038d6cb73b5e0`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd-meta"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:40:42 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:33:30 GMT
RUN set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done # buildkit
# Sat, 19 Dec 2026 03:33:31 GMT
ENV INFLUXDB_VERSION=1.11.10-c1.11.10
# Sat, 19 Dec 2026 03:33:31 GMT
RUN wget --no-verbose https://dl.influxdata.com/enterprise/releases/influxdb-meta_${INFLUXDB_VERSION}_amd64.deb.asc &&     wget --no-verbose https://dl.influxdata.com/enterprise/releases/influxdb-meta_${INFLUXDB_VERSION}_amd64.deb &&     gpg --batch --verify influxdb-meta_${INFLUXDB_VERSION}_amd64.deb.asc influxdb-meta_${INFLUXDB_VERSION}_amd64.deb &&     dpkg -i influxdb-meta_${INFLUXDB_VERSION}_amd64.deb &&     rm -f influxdb-meta_${INFLUXDB_VERSION}_amd64.deb* # buildkit
# Sat, 19 Dec 2026 03:33:31 GMT
COPY influxdb-meta.conf /etc/influxdb/influxdb-meta.conf # buildkit
# Sat, 19 Dec 2026 03:33:31 GMT
EXPOSE map[8091/tcp:{}]
# Sat, 19 Dec 2026 03:33:31 GMT
VOLUME [/var/lib/influxdb]
# Sat, 19 Dec 2026 03:33:31 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Sat, 19 Dec 2026 03:33:31 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 19 Dec 2026 03:33:31 GMT
CMD ["influxd-meta"]
```

-	Layers:
	-	`sha256:7a0f09ed50fc45b7720dfd8e71b473402e44de0efabdc9f035e153a488a19033`  
		Last Modified: Sat, 19 Dec 2026 01:15:57 GMT  
		Size: 48.5 MB (48533776 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:947a1ddac05962828b377dd99187238e77dba9c240bdc36c788f0b9d61ad614d`  
		Last Modified: Sat, 19 Dec 2026 02:40:51 GMT  
		Size: 23.9 MB (23873314 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2f1b2d85afabaeed893ec973937948515ae878b557e459dcb6ab1a6ffebeadca`  
		Last Modified: Sat, 19 Dec 2026 03:33:41 GMT  
		Size: 5.1 KB (5055 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b37b4daed17fecd987222aa8cc1cca9ca98b5e0d89dab7c81e5d834178aae156`  
		Last Modified: Sat, 19 Dec 2026 03:33:42 GMT  
		Size: 21.3 MB (21329841 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ea7e13684000a1985a4eab4c3900cd91bbce52d586d8355e92e6c280a96b3dfc`  
		Last Modified: Sat, 19 Dec 2026 03:33:41 GMT  
		Size: 196.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:52061d549c1ab97d045600433ce17410f181429ae4c2166a461aecc016135aac`  
		Last Modified: Sat, 19 Dec 2026 03:33:41 GMT  
		Size: 371.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:1.11.10-meta` - unknown; unknown

```console
$ docker pull influxdb@sha256:a9d972c0deafc63ed15dd8a315874676c2bb8e77bc9a1981a2fabcfb0831afa2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.8 MB (4821467 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b311ab4d85d9dc95c1efbb098dfcdbaec97fbf6d8096bad9aa8627c63f3d89c0`

```dockerfile
```

-	Layers:
	-	`sha256:beca77d5ad9231ba580810ccacadb074030cc5dfafafc7798d6763dabd625c30`  
		Last Modified: Sat, 19 Dec 2026 03:33:41 GMT  
		Size: 4.8 MB (4808463 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:db77f1b08d39df9a6ab4850bfcba243850a66abc03788f27fc03087682a2b595`  
		Last Modified: Sat, 19 Dec 2026 03:33:41 GMT  
		Size: 13.0 KB (13004 bytes)  
		MIME: application/vnd.in-toto+json

## `influxdb:1.11.10-meta-alpine`

```console
$ docker pull influxdb@sha256:7e8443d40bc361d1b3bc3d71b7eac7f03dd5e1450e6d7a953097ff4c323ec1ef
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `influxdb:1.11.10-meta-alpine` - linux; amd64

```console
$ docker pull influxdb@sha256:c14dfa2cf95513677112db89da60cb0048b0245ef2ab05d26653613cb8622e3e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **29.3 MB (29274546 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:190b9edf986664408fc722861ef3d5ea459b75870f0954956aef6d86b3069b9b`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd-meta"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:51 GMT
ADD alpine-minirootfs-3.23.8-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:51 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 21:04:31 GMT
RUN echo 'hosts: files dns' >> /etc/nsswitch.conf # buildkit
# Tue, 08 Dec 2026 21:04:32 GMT
RUN apk add --no-cache tzdata bash ca-certificates &&     update-ca-certificates # buildkit
# Tue, 08 Dec 2026 21:04:36 GMT
ENV INFLUXDB_VERSION=1.11.10-c1.11.10
# Tue, 08 Dec 2026 21:04:36 GMT
RUN set -ex &&     apk add --no-cache --virtual .build-deps wget gnupg tar &&     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done &&     wget --no-verbose https://dl.influxdata.com/enterprise/releases/influxdb-meta-${INFLUXDB_VERSION}_linux_amd64.tar.gz.asc &&     wget --no-verbose https://dl.influxdata.com/enterprise/releases/influxdb-meta-${INFLUXDB_VERSION}_linux_amd64.tar.gz &&     gpg --batch --verify influxdb-meta-${INFLUXDB_VERSION}_linux_amd64.tar.gz.asc influxdb-meta-${INFLUXDB_VERSION}_linux_amd64.tar.gz &&     mkdir -p /usr/src &&     tar -C /usr/src -xzf influxdb-meta-${INFLUXDB_VERSION}_linux_amd64.tar.gz &&     rm -f /usr/src/influxdb-*/influxdb-meta.conf &&     chmod +x /usr/src/influxdb-meta-${INFLUXDB_VERSION}/* &&     cp -a /usr/src/influxdb-meta-${INFLUXDB_VERSION}/. /usr/bin/ &&     gpgconf --kill all &&     rm -rf *.tar.gz* /usr/src /root/.gnupg &&     apk del .build-deps # buildkit
# Tue, 08 Dec 2026 21:04:36 GMT
COPY influxdb-meta.conf /etc/influxdb/influxdb-meta.conf # buildkit
# Tue, 08 Dec 2026 21:04:36 GMT
EXPOSE map[8091/tcp:{}]
# Tue, 08 Dec 2026 21:04:36 GMT
VOLUME [/var/lib/influxdb]
# Tue, 08 Dec 2026 21:04:36 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 08 Dec 2026 21:04:36 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 08 Dec 2026 21:04:36 GMT
CMD ["influxd-meta"]
```

-	Layers:
	-	`sha256:74c614fb2c68574f50c582dcc9c18c46618bd6ff2019768190aacfb861ce51d2`  
		Last Modified: Thu, 05 Nov 2026 18:00:58 GMT  
		Size: 3.9 MB (3852589 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8db7fd6f326fbae86d3619c79703fc0cc6cd42ed7b80206df3f9cfbdd1cc960f`  
		Last Modified: Tue, 08 Dec 2026 21:04:43 GMT  
		Size: 279.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d10c5340002e46884a7b2f3fd09b7145e658085d6facafbd20f329097f092465`  
		Last Modified: Tue, 08 Dec 2026 21:04:43 GMT  
		Size: 1.2 MB (1225094 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f074846b106a3debcb503d38f5bf283385e8c0e1e5a430891d88b6a4ebbecd7`  
		Last Modified: Tue, 08 Dec 2026 21:04:44 GMT  
		Size: 24.2 MB (24196017 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:990081c0b1a94eeb9065e93073b1eb50783c2b37f4d60a127049cdc2048bc1ac`  
		Last Modified: Tue, 08 Dec 2026 21:04:43 GMT  
		Size: 194.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4ed98036d7ceea1461557a8ef582d2afd9dbcd1719f7b7676aa905b0290b3d0e`  
		Last Modified: Tue, 08 Dec 2026 21:04:44 GMT  
		Size: 373.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:1.11.10-meta-alpine` - unknown; unknown

```console
$ docker pull influxdb@sha256:b9be42009cf553d2fbe43c108dd13402a321e4eb79020db3bbe68ea1f5a65898
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **681.2 KB (681200 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e3f403063dd83667ff55ff05baba0c24e5a20896f96cb48f24e9e772b77b3aa1`

```dockerfile
```

-	Layers:
	-	`sha256:4ce1d0ea9fec8e602401ac6b6ef4108213697de13e1310d7e8885775647c9920`  
		Last Modified: Tue, 08 Dec 2026 21:04:43 GMT  
		Size: 666.2 KB (666155 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e86fd3471fbd78ff64e648e3d2bcbeca0afe600005f9754972bfe9a16aec8ff0`  
		Last Modified: Tue, 08 Dec 2026 21:04:43 GMT  
		Size: 15.0 KB (15045 bytes)  
		MIME: application/vnd.in-toto+json

## `influxdb:1.12-data`

```console
$ docker pull influxdb@sha256:7928d307eff9201bd3c86915466eb3577f4272417640fac229302f0b5e5e9564
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `influxdb:1.12-data` - linux; amd64

```console
$ docker pull influxdb@sha256:775e3286100c63a88bbd43cba23953c269f265954f29973fb820eb51a7cf359a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **126.5 MB (126481444 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:88e212356ddc0d10d5c9ccae977bb95fd0cd83c9280def754b651fb999d03d05`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:40:42 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:33:00 GMT
ENV INFLUXDB_VERSION=1.12.5-c1.12.5
# Sat, 19 Dec 2026 03:33:00 GMT
ENV INFLUXDB_PR=
# Sat, 19 Dec 2026 03:33:00 GMT
ENV INFLUXDB_PV=1.12.5-c1.12.5
# Sat, 19 Dec 2026 03:33:00 GMT
RUN curl -fsSLO "https://dl.influxdata.com/enterprise/releases/influxdb-data_${INFLUXDB_PV}_amd64.deb.asc"          -fsSLO "https://dl.influxdata.com/enterprise/releases/influxdb-data_${INFLUXDB_PV}_amd64.deb" &&     gpg --batch --keyserver hkp://keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb-data_${INFLUXDB_PV}_amd64.deb.asc"         "influxdb-data_${INFLUXDB_PV}_amd64.deb" &&     export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         "/influxdb-data_${INFLUXDB_PV}_amd64.deb" &&     rm -r "influxdb-data_${INFLUXDB_PV}_amd64.deb.asc"           "influxdb-data_${INFLUXDB_PV}_amd64.deb"           /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:33:00 GMT
COPY influxdb.conf /etc/influxdb/influxdb.conf # buildkit
# Sat, 19 Dec 2026 03:33:00 GMT
EXPOSE map[8086/tcp:{}]
# Sat, 19 Dec 2026 03:33:00 GMT
VOLUME [/var/lib/influxdb]
# Sat, 19 Dec 2026 03:33:00 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Sat, 19 Dec 2026 03:33:00 GMT
COPY init-influxdb.sh /init-influxdb.sh # buildkit
# Sat, 19 Dec 2026 03:33:00 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 19 Dec 2026 03:33:00 GMT
CMD ["influxd"]
```

-	Layers:
	-	`sha256:7a0f09ed50fc45b7720dfd8e71b473402e44de0efabdc9f035e153a488a19033`  
		Last Modified: Sat, 19 Dec 2026 01:15:57 GMT  
		Size: 48.5 MB (48533776 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:947a1ddac05962828b377dd99187238e77dba9c240bdc36c788f0b9d61ad614d`  
		Last Modified: Sat, 19 Dec 2026 02:40:51 GMT  
		Size: 23.9 MB (23873314 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5d0bf554aae594cb164f8bdbe786f08d998ed9d347a3cdc63918bb308805ae0`  
		Last Modified: Sat, 19 Dec 2026 03:33:15 GMT  
		Size: 54.1 MB (54072579 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3de87a24f3b1a643e86d6375c98d9ca6483c30d6d65138154bf8ef477597c1bf`  
		Last Modified: Sat, 19 Dec 2026 03:33:14 GMT  
		Size: 242.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f21f5cc47e5ad785dd1290fe79aaa0c8954bfa74931c8c2509fa37cdb8a2012d`  
		Last Modified: Sat, 19 Dec 2026 03:33:14 GMT  
		Size: 251.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d7edf2e7de14a72fad7c9c3b9824fda60ad3c50ece6bb9c9b46d817f96dcc109`  
		Last Modified: Sat, 19 Dec 2026 03:33:14 GMT  
		Size: 1.3 KB (1282 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:1.12-data` - unknown; unknown

```console
$ docker pull influxdb@sha256:99cd15206bd1ef37d46904dd82ca636ede4215504a9e010e6a6bdfac249636cc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5150160 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:380309d09e99eb32a73c68a3b5a0ee886a29d1abf0f91f48b0544edfb0a9f02a`

```dockerfile
```

-	Layers:
	-	`sha256:6a4acb8af0cbb10994a8a29fb045967ecff092ac26f8f9a435998c53c569f4da`  
		Last Modified: Sat, 19 Dec 2026 03:33:14 GMT  
		Size: 5.1 MB (5136006 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9840d5fdb4b4f76c2378ef357042d9a0d2c3c2558c14aacf8935937da7f9362c`  
		Last Modified: Sat, 19 Dec 2026 03:33:14 GMT  
		Size: 14.2 KB (14154 bytes)  
		MIME: application/vnd.in-toto+json

## `influxdb:1.12-data-alpine`

```console
$ docker pull influxdb@sha256:c60d7821f359eb2bece86a373c841689762a22e44b20b719e9626fb74be7f769
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `influxdb:1.12-data-alpine` - linux; amd64

```console
$ docker pull influxdb@sha256:ad9836bc4789dfd1534a07b3572c13586a822a5ebc6b30a75627e1452e0cfb7a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **62.0 MB (61992781 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2426c5e66db2dbb89e37c753a09bcd8fa60b39f1051b46abd6a4ea9afd1e462c`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:51 GMT
ADD alpine-minirootfs-3.23.8-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:51 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 21:03:44 GMT
RUN apk add --no-cache tzdata bash ca-certificates &&     update-ca-certificates # buildkit
# Tue, 08 Dec 2026 21:03:49 GMT
ENV INFLUXDB_VERSION=1.12.5-c1.12.5
# Tue, 08 Dec 2026 21:03:49 GMT
ENV INFLUXDB_PR=
# Tue, 08 Dec 2026 21:03:49 GMT
ENV INFLUXDB_PV=1.12.5-c1.12.5
# Tue, 08 Dec 2026 21:03:49 GMT
RUN apk add --no-cache --virtual .build-deps curl gnupg tar &&     curl -fsSLO "https://dl.influxdata.com/enterprise/releases/influxdb-data-${INFLUXDB_PV}_linux_amd64.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/enterprise/releases/influxdb-data-${INFLUXDB_PV}_linux_amd64.tar.gz" &&     gpg --batch --keyserver hkp://keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb-data-${INFLUXDB_PV}_linux_amd64.tar.gz.asc"         "influxdb-data-${INFLUXDB_PV}_linux_amd64.tar.gz" &&     tar -xvf "influxdb-data-${INFLUXDB_PV}_linux_amd64.tar.gz"         -C /usr/bin --strip-components 1 --wildcards             'influxdb-*/influx'             'influxdb-*/influx_inspect'             'influxdb-*/influxd' &&     rm "influxdb-data-${INFLUXDB_PV}_linux_amd64.tar.gz.asc"        "influxdb-data-${INFLUXDB_PV}_linux_amd64.tar.gz" &&     apk del .build-deps # buildkit
# Tue, 08 Dec 2026 21:03:49 GMT
COPY influxdb.conf /etc/influxdb/influxdb.conf # buildkit
# Tue, 08 Dec 2026 21:03:49 GMT
EXPOSE map[8086/tcp:{}]
# Tue, 08 Dec 2026 21:03:49 GMT
VOLUME [/var/lib/influxdb]
# Tue, 08 Dec 2026 21:03:49 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 08 Dec 2026 21:03:49 GMT
COPY init-influxdb.sh /init-influxdb.sh # buildkit
# Tue, 08 Dec 2026 21:03:49 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 08 Dec 2026 21:03:49 GMT
CMD ["influxd"]
```

-	Layers:
	-	`sha256:74c614fb2c68574f50c582dcc9c18c46618bd6ff2019768190aacfb861ce51d2`  
		Last Modified: Thu, 05 Nov 2026 18:00:58 GMT  
		Size: 3.9 MB (3852589 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1a066a7e1f3d00856fabb579f52757d19dd63678e898f5d885bd1fd775a5be13`  
		Last Modified: Tue, 08 Dec 2026 21:04:01 GMT  
		Size: 1.2 MB (1225124 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7472dcde958b571f589ba8b5c40cefe6f7e7868748cca459ca273d8b984767f8`  
		Last Modified: Tue, 08 Dec 2026 21:04:03 GMT  
		Size: 56.9 MB (56913295 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e5908eb9c6aaf3f822867326909b4205fe059bb0bfc20b195e0de50c9762f31`  
		Last Modified: Tue, 08 Dec 2026 21:04:01 GMT  
		Size: 241.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:beb5f4571b3cf4096c3c337595c9f911041b029b2b139702eeea0efe69b67c3e`  
		Last Modified: Tue, 08 Dec 2026 21:04:01 GMT  
		Size: 251.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:993860be2c6d57aacb10dc1f6835f2eb7d51891a1ac38f847cb3e85dfdf601f5`  
		Last Modified: Tue, 08 Dec 2026 21:04:02 GMT  
		Size: 1.3 KB (1281 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:1.12-data-alpine` - unknown; unknown

```console
$ docker pull influxdb@sha256:434a3629aad9b86a2bf4d303b67063dbf03e2ff83a6c744f46e3502efbf87e6d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **790.3 KB (790273 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:600975f3607926a57ff650e6817c662fa2bbeed4c5081733a4c9765215262ee0`

```dockerfile
```

-	Layers:
	-	`sha256:fb14e33628ae3a587bbc47de00b2e795357468b88cb9b65a1aa9f8e48056db54`  
		Last Modified: Tue, 08 Dec 2026 21:04:01 GMT  
		Size: 774.7 KB (774743 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e445b4f54e3caa791261e18ff714dec227a8bc51f8893623fe4c775c5af35121`  
		Last Modified: Tue, 08 Dec 2026 21:04:01 GMT  
		Size: 15.5 KB (15530 bytes)  
		MIME: application/vnd.in-toto+json

## `influxdb:1.12-meta`

```console
$ docker pull influxdb@sha256:e351aeb7eaf47245987f01e2a6c4752cfe2b0c711ae49e0609467fc355684f97
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `influxdb:1.12-meta` - linux; amd64

```console
$ docker pull influxdb@sha256:0ed4bff7d211dc5a96434df818d4c5a7bdce7b8407ee06797214f8de4a676ea7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **96.0 MB (96029192 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ac61283f64125c82ad085c21996b97fee0dde2a7eb19f3cc61011c358dcc2e66`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd-meta"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:40:42 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:33:12 GMT
ENV INFLUXDB_VERSION=1.12.5-c1.12.5
# Sat, 19 Dec 2026 03:33:12 GMT
ENV INFLUXDB_PR=
# Sat, 19 Dec 2026 03:33:12 GMT
ENV INFLUXDB_PV=1.12.5-c1.12.5
# Sat, 19 Dec 2026 03:33:12 GMT
RUN curl -fsSLO "https://dl.influxdata.com/enterprise/releases/influxdb-meta_${INFLUXDB_PV}_amd64.deb.asc"          -fsSLO "https://dl.influxdata.com/enterprise/releases/influxdb-meta_${INFLUXDB_PV}_amd64.deb" &&     gpg --batch --keyserver hkp://keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb-meta_${INFLUXDB_PV}_amd64.deb.asc"         "influxdb-meta_${INFLUXDB_PV}_amd64.deb" &&     export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         "/influxdb-meta_${INFLUXDB_PV}_amd64.deb" &&     rm -r "influxdb-meta_${INFLUXDB_PV}_amd64.deb.asc"           "influxdb-meta_${INFLUXDB_PV}_amd64.deb"           /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:33:12 GMT
COPY influxdb-meta.conf /etc/influxdb/influxdb-meta.conf # buildkit
# Sat, 19 Dec 2026 03:33:12 GMT
EXPOSE map[8091/tcp:{}]
# Sat, 19 Dec 2026 03:33:12 GMT
VOLUME [/var/lib/influxdb]
# Sat, 19 Dec 2026 03:33:12 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Sat, 19 Dec 2026 03:33:12 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 19 Dec 2026 03:33:12 GMT
CMD ["influxd-meta"]
```

-	Layers:
	-	`sha256:7a0f09ed50fc45b7720dfd8e71b473402e44de0efabdc9f035e153a488a19033`  
		Last Modified: Sat, 19 Dec 2026 01:15:57 GMT  
		Size: 48.5 MB (48533776 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:947a1ddac05962828b377dd99187238e77dba9c240bdc36c788f0b9d61ad614d`  
		Last Modified: Sat, 19 Dec 2026 02:40:51 GMT  
		Size: 23.9 MB (23873314 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bcb5545b0627b3b5f7cfdb75f24a30a9151b562e528228165cd9da5378672096`  
		Last Modified: Sat, 19 Dec 2026 03:33:22 GMT  
		Size: 23.6 MB (23621530 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef2c68918cc6e31333e54aa2755a247756e4f304ea5ac54dd4d289ee519fc422`  
		Last Modified: Sat, 19 Dec 2026 03:33:21 GMT  
		Size: 199.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fe518994059cd2568e030484587d279950833d4d066fe37767ff7f7e8e38f823`  
		Last Modified: Sat, 19 Dec 2026 03:33:21 GMT  
		Size: 373.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:1.12-meta` - unknown; unknown

```console
$ docker pull influxdb@sha256:1f860ec916e7ccc5756e985c9c889c674b84f9b108e8744f7f3b293df155ca17
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.8 MB (4829495 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f0a348ca93e88e7e38ea5e858719dd8fe1ebcec03e491b65f68d84febbbc27e8`

```dockerfile
```

-	Layers:
	-	`sha256:969a0325e6788b2e97dd30ff8c436fde3c0365ec650efab6e484e524520a52d6`  
		Last Modified: Sat, 19 Dec 2026 03:33:21 GMT  
		Size: 4.8 MB (4816831 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:69e4b63fc91cf4427fecbfb06b1c387ddddd6a764f4cc2d8c6bb63b32354b009`  
		Last Modified: Sat, 19 Dec 2026 03:33:22 GMT  
		Size: 12.7 KB (12664 bytes)  
		MIME: application/vnd.in-toto+json

## `influxdb:1.12-meta-alpine`

```console
$ docker pull influxdb@sha256:b0d320f89e58913527b9d545e74074fbabc8f636bb497b0d7fd1c2a4f390e9c8
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `influxdb:1.12-meta-alpine` - linux; amd64

```console
$ docker pull influxdb@sha256:57e9cf2334b8259bda178ecfcf6f8660a17a000c1c4f8788cc39b7a6ef231d6e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **31.6 MB (31550121 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b78704d1c226b5a57276a2ce2feca4105435da352ff14d3d2eba77d0e5e0e3aa`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd-meta"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:51 GMT
ADD alpine-minirootfs-3.23.8-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:51 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 21:04:04 GMT
RUN apk add --no-cache tzdata bash ca-certificates &&     update-ca-certificates # buildkit
# Tue, 08 Dec 2026 21:04:08 GMT
ENV INFLUXDB_VERSION=1.12.5-c1.12.5
# Tue, 08 Dec 2026 21:04:08 GMT
ENV INFLUXDB_PR=
# Tue, 08 Dec 2026 21:04:08 GMT
ENV INFLUXDB_PV=1.12.5-c1.12.5
# Tue, 08 Dec 2026 21:04:08 GMT
RUN apk add --no-cache --virtual .build-deps curl gnupg tar &&     curl -fsSLO "https://dl.influxdata.com/enterprise/releases/influxdb-meta-${INFLUXDB_PV}_linux_amd64.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/enterprise/releases/influxdb-meta-${INFLUXDB_PV}_linux_amd64.tar.gz" &&     gpg --batch --keyserver hkp://keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb-meta-${INFLUXDB_PV}_linux_amd64.tar.gz.asc"         "influxdb-meta-${INFLUXDB_PV}_linux_amd64.tar.gz" &&     tar -xvf "influxdb-meta-${INFLUXDB_PV}_linux_amd64.tar.gz"         -C /usr/bin --strip-components 1 --wildcards             'influxdb-*/influxd-ctl'             'influxdb-*/influxd-meta' &&     rm "influxdb-meta-${INFLUXDB_PV}_linux_amd64.tar.gz.asc"        "influxdb-meta-${INFLUXDB_PV}_linux_amd64.tar.gz" &&     apk del .build-deps # buildkit
# Tue, 08 Dec 2026 21:04:08 GMT
COPY influxdb-meta.conf /etc/influxdb/influxdb-meta.conf # buildkit
# Tue, 08 Dec 2026 21:04:08 GMT
EXPOSE map[8091/tcp:{}]
# Tue, 08 Dec 2026 21:04:08 GMT
VOLUME [/var/lib/influxdb]
# Tue, 08 Dec 2026 21:04:08 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 08 Dec 2026 21:04:08 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 08 Dec 2026 21:04:08 GMT
CMD ["influxd-meta"]
```

-	Layers:
	-	`sha256:74c614fb2c68574f50c582dcc9c18c46618bd6ff2019768190aacfb861ce51d2`  
		Last Modified: Thu, 05 Nov 2026 18:00:58 GMT  
		Size: 3.9 MB (3852589 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ada7b203d02c66cb523e8d2a6ed922c14b00616d98192dda68117937f88a897e`  
		Last Modified: Tue, 08 Dec 2026 21:04:15 GMT  
		Size: 1.2 MB (1225095 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f4fa7fb8432e4dfc4ee68ee0ebadf213a53af1c8400960b9d2b1c8fc33315e9`  
		Last Modified: Tue, 08 Dec 2026 21:04:16 GMT  
		Size: 26.5 MB (26471872 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba06a88bf1e78119c294f1a08fe103f4c5b2b33ec1d623fbca98211377d14d49`  
		Last Modified: Tue, 08 Dec 2026 21:04:15 GMT  
		Size: 193.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:468af013b97601d72627acc20bdf239b6df30f03013d188430306bdfa12eea7a`  
		Last Modified: Tue, 08 Dec 2026 21:04:15 GMT  
		Size: 372.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:1.12-meta-alpine` - unknown; unknown

```console
$ docker pull influxdb@sha256:72329f2f64e361dcc8e9b83969fc4dfa1b8c6610ba0f626835415cf1e1d24fbc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **682.5 KB (682513 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e131004034c452ce9aba5726242a2d704d6b17d51c3def5699bfa1a9c9cb5235`

```dockerfile
```

-	Layers:
	-	`sha256:39a7ff83e53c237f23d9f410d903d1bf98f973ed44d8e743ef46009b4b475d20`  
		Last Modified: Tue, 08 Dec 2026 21:04:15 GMT  
		Size: 668.6 KB (668581 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:993d5aff10ddc22b5d60c4c7b9afccbd1cb45b6ee9608413f4c49af9bc5c3b5e`  
		Last Modified: Tue, 08 Dec 2026 21:04:15 GMT  
		Size: 13.9 KB (13932 bytes)  
		MIME: application/vnd.in-toto+json

## `influxdb:1.12.5-data`

```console
$ docker pull influxdb@sha256:7928d307eff9201bd3c86915466eb3577f4272417640fac229302f0b5e5e9564
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `influxdb:1.12.5-data` - linux; amd64

```console
$ docker pull influxdb@sha256:775e3286100c63a88bbd43cba23953c269f265954f29973fb820eb51a7cf359a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **126.5 MB (126481444 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:88e212356ddc0d10d5c9ccae977bb95fd0cd83c9280def754b651fb999d03d05`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:40:42 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:33:00 GMT
ENV INFLUXDB_VERSION=1.12.5-c1.12.5
# Sat, 19 Dec 2026 03:33:00 GMT
ENV INFLUXDB_PR=
# Sat, 19 Dec 2026 03:33:00 GMT
ENV INFLUXDB_PV=1.12.5-c1.12.5
# Sat, 19 Dec 2026 03:33:00 GMT
RUN curl -fsSLO "https://dl.influxdata.com/enterprise/releases/influxdb-data_${INFLUXDB_PV}_amd64.deb.asc"          -fsSLO "https://dl.influxdata.com/enterprise/releases/influxdb-data_${INFLUXDB_PV}_amd64.deb" &&     gpg --batch --keyserver hkp://keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb-data_${INFLUXDB_PV}_amd64.deb.asc"         "influxdb-data_${INFLUXDB_PV}_amd64.deb" &&     export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         "/influxdb-data_${INFLUXDB_PV}_amd64.deb" &&     rm -r "influxdb-data_${INFLUXDB_PV}_amd64.deb.asc"           "influxdb-data_${INFLUXDB_PV}_amd64.deb"           /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:33:00 GMT
COPY influxdb.conf /etc/influxdb/influxdb.conf # buildkit
# Sat, 19 Dec 2026 03:33:00 GMT
EXPOSE map[8086/tcp:{}]
# Sat, 19 Dec 2026 03:33:00 GMT
VOLUME [/var/lib/influxdb]
# Sat, 19 Dec 2026 03:33:00 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Sat, 19 Dec 2026 03:33:00 GMT
COPY init-influxdb.sh /init-influxdb.sh # buildkit
# Sat, 19 Dec 2026 03:33:00 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 19 Dec 2026 03:33:00 GMT
CMD ["influxd"]
```

-	Layers:
	-	`sha256:7a0f09ed50fc45b7720dfd8e71b473402e44de0efabdc9f035e153a488a19033`  
		Last Modified: Sat, 19 Dec 2026 01:15:57 GMT  
		Size: 48.5 MB (48533776 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:947a1ddac05962828b377dd99187238e77dba9c240bdc36c788f0b9d61ad614d`  
		Last Modified: Sat, 19 Dec 2026 02:40:51 GMT  
		Size: 23.9 MB (23873314 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5d0bf554aae594cb164f8bdbe786f08d998ed9d347a3cdc63918bb308805ae0`  
		Last Modified: Sat, 19 Dec 2026 03:33:15 GMT  
		Size: 54.1 MB (54072579 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3de87a24f3b1a643e86d6375c98d9ca6483c30d6d65138154bf8ef477597c1bf`  
		Last Modified: Sat, 19 Dec 2026 03:33:14 GMT  
		Size: 242.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f21f5cc47e5ad785dd1290fe79aaa0c8954bfa74931c8c2509fa37cdb8a2012d`  
		Last Modified: Sat, 19 Dec 2026 03:33:14 GMT  
		Size: 251.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d7edf2e7de14a72fad7c9c3b9824fda60ad3c50ece6bb9c9b46d817f96dcc109`  
		Last Modified: Sat, 19 Dec 2026 03:33:14 GMT  
		Size: 1.3 KB (1282 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:1.12.5-data` - unknown; unknown

```console
$ docker pull influxdb@sha256:99cd15206bd1ef37d46904dd82ca636ede4215504a9e010e6a6bdfac249636cc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5150160 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:380309d09e99eb32a73c68a3b5a0ee886a29d1abf0f91f48b0544edfb0a9f02a`

```dockerfile
```

-	Layers:
	-	`sha256:6a4acb8af0cbb10994a8a29fb045967ecff092ac26f8f9a435998c53c569f4da`  
		Last Modified: Sat, 19 Dec 2026 03:33:14 GMT  
		Size: 5.1 MB (5136006 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9840d5fdb4b4f76c2378ef357042d9a0d2c3c2558c14aacf8935937da7f9362c`  
		Last Modified: Sat, 19 Dec 2026 03:33:14 GMT  
		Size: 14.2 KB (14154 bytes)  
		MIME: application/vnd.in-toto+json

## `influxdb:1.12.5-data-alpine`

```console
$ docker pull influxdb@sha256:c60d7821f359eb2bece86a373c841689762a22e44b20b719e9626fb74be7f769
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `influxdb:1.12.5-data-alpine` - linux; amd64

```console
$ docker pull influxdb@sha256:ad9836bc4789dfd1534a07b3572c13586a822a5ebc6b30a75627e1452e0cfb7a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **62.0 MB (61992781 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2426c5e66db2dbb89e37c753a09bcd8fa60b39f1051b46abd6a4ea9afd1e462c`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:51 GMT
ADD alpine-minirootfs-3.23.8-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:51 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 21:03:44 GMT
RUN apk add --no-cache tzdata bash ca-certificates &&     update-ca-certificates # buildkit
# Tue, 08 Dec 2026 21:03:49 GMT
ENV INFLUXDB_VERSION=1.12.5-c1.12.5
# Tue, 08 Dec 2026 21:03:49 GMT
ENV INFLUXDB_PR=
# Tue, 08 Dec 2026 21:03:49 GMT
ENV INFLUXDB_PV=1.12.5-c1.12.5
# Tue, 08 Dec 2026 21:03:49 GMT
RUN apk add --no-cache --virtual .build-deps curl gnupg tar &&     curl -fsSLO "https://dl.influxdata.com/enterprise/releases/influxdb-data-${INFLUXDB_PV}_linux_amd64.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/enterprise/releases/influxdb-data-${INFLUXDB_PV}_linux_amd64.tar.gz" &&     gpg --batch --keyserver hkp://keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb-data-${INFLUXDB_PV}_linux_amd64.tar.gz.asc"         "influxdb-data-${INFLUXDB_PV}_linux_amd64.tar.gz" &&     tar -xvf "influxdb-data-${INFLUXDB_PV}_linux_amd64.tar.gz"         -C /usr/bin --strip-components 1 --wildcards             'influxdb-*/influx'             'influxdb-*/influx_inspect'             'influxdb-*/influxd' &&     rm "influxdb-data-${INFLUXDB_PV}_linux_amd64.tar.gz.asc"        "influxdb-data-${INFLUXDB_PV}_linux_amd64.tar.gz" &&     apk del .build-deps # buildkit
# Tue, 08 Dec 2026 21:03:49 GMT
COPY influxdb.conf /etc/influxdb/influxdb.conf # buildkit
# Tue, 08 Dec 2026 21:03:49 GMT
EXPOSE map[8086/tcp:{}]
# Tue, 08 Dec 2026 21:03:49 GMT
VOLUME [/var/lib/influxdb]
# Tue, 08 Dec 2026 21:03:49 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 08 Dec 2026 21:03:49 GMT
COPY init-influxdb.sh /init-influxdb.sh # buildkit
# Tue, 08 Dec 2026 21:03:49 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 08 Dec 2026 21:03:49 GMT
CMD ["influxd"]
```

-	Layers:
	-	`sha256:74c614fb2c68574f50c582dcc9c18c46618bd6ff2019768190aacfb861ce51d2`  
		Last Modified: Thu, 05 Nov 2026 18:00:58 GMT  
		Size: 3.9 MB (3852589 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1a066a7e1f3d00856fabb579f52757d19dd63678e898f5d885bd1fd775a5be13`  
		Last Modified: Tue, 08 Dec 2026 21:04:01 GMT  
		Size: 1.2 MB (1225124 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7472dcde958b571f589ba8b5c40cefe6f7e7868748cca459ca273d8b984767f8`  
		Last Modified: Tue, 08 Dec 2026 21:04:03 GMT  
		Size: 56.9 MB (56913295 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e5908eb9c6aaf3f822867326909b4205fe059bb0bfc20b195e0de50c9762f31`  
		Last Modified: Tue, 08 Dec 2026 21:04:01 GMT  
		Size: 241.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:beb5f4571b3cf4096c3c337595c9f911041b029b2b139702eeea0efe69b67c3e`  
		Last Modified: Tue, 08 Dec 2026 21:04:01 GMT  
		Size: 251.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:993860be2c6d57aacb10dc1f6835f2eb7d51891a1ac38f847cb3e85dfdf601f5`  
		Last Modified: Tue, 08 Dec 2026 21:04:02 GMT  
		Size: 1.3 KB (1281 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:1.12.5-data-alpine` - unknown; unknown

```console
$ docker pull influxdb@sha256:434a3629aad9b86a2bf4d303b67063dbf03e2ff83a6c744f46e3502efbf87e6d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **790.3 KB (790273 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:600975f3607926a57ff650e6817c662fa2bbeed4c5081733a4c9765215262ee0`

```dockerfile
```

-	Layers:
	-	`sha256:fb14e33628ae3a587bbc47de00b2e795357468b88cb9b65a1aa9f8e48056db54`  
		Last Modified: Tue, 08 Dec 2026 21:04:01 GMT  
		Size: 774.7 KB (774743 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e445b4f54e3caa791261e18ff714dec227a8bc51f8893623fe4c775c5af35121`  
		Last Modified: Tue, 08 Dec 2026 21:04:01 GMT  
		Size: 15.5 KB (15530 bytes)  
		MIME: application/vnd.in-toto+json

## `influxdb:1.12.5-meta`

```console
$ docker pull influxdb@sha256:e351aeb7eaf47245987f01e2a6c4752cfe2b0c711ae49e0609467fc355684f97
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `influxdb:1.12.5-meta` - linux; amd64

```console
$ docker pull influxdb@sha256:0ed4bff7d211dc5a96434df818d4c5a7bdce7b8407ee06797214f8de4a676ea7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **96.0 MB (96029192 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ac61283f64125c82ad085c21996b97fee0dde2a7eb19f3cc61011c358dcc2e66`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd-meta"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:40:42 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:33:12 GMT
ENV INFLUXDB_VERSION=1.12.5-c1.12.5
# Sat, 19 Dec 2026 03:33:12 GMT
ENV INFLUXDB_PR=
# Sat, 19 Dec 2026 03:33:12 GMT
ENV INFLUXDB_PV=1.12.5-c1.12.5
# Sat, 19 Dec 2026 03:33:12 GMT
RUN curl -fsSLO "https://dl.influxdata.com/enterprise/releases/influxdb-meta_${INFLUXDB_PV}_amd64.deb.asc"          -fsSLO "https://dl.influxdata.com/enterprise/releases/influxdb-meta_${INFLUXDB_PV}_amd64.deb" &&     gpg --batch --keyserver hkp://keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb-meta_${INFLUXDB_PV}_amd64.deb.asc"         "influxdb-meta_${INFLUXDB_PV}_amd64.deb" &&     export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         "/influxdb-meta_${INFLUXDB_PV}_amd64.deb" &&     rm -r "influxdb-meta_${INFLUXDB_PV}_amd64.deb.asc"           "influxdb-meta_${INFLUXDB_PV}_amd64.deb"           /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:33:12 GMT
COPY influxdb-meta.conf /etc/influxdb/influxdb-meta.conf # buildkit
# Sat, 19 Dec 2026 03:33:12 GMT
EXPOSE map[8091/tcp:{}]
# Sat, 19 Dec 2026 03:33:12 GMT
VOLUME [/var/lib/influxdb]
# Sat, 19 Dec 2026 03:33:12 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Sat, 19 Dec 2026 03:33:12 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 19 Dec 2026 03:33:12 GMT
CMD ["influxd-meta"]
```

-	Layers:
	-	`sha256:7a0f09ed50fc45b7720dfd8e71b473402e44de0efabdc9f035e153a488a19033`  
		Last Modified: Sat, 19 Dec 2026 01:15:57 GMT  
		Size: 48.5 MB (48533776 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:947a1ddac05962828b377dd99187238e77dba9c240bdc36c788f0b9d61ad614d`  
		Last Modified: Sat, 19 Dec 2026 02:40:51 GMT  
		Size: 23.9 MB (23873314 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bcb5545b0627b3b5f7cfdb75f24a30a9151b562e528228165cd9da5378672096`  
		Last Modified: Sat, 19 Dec 2026 03:33:22 GMT  
		Size: 23.6 MB (23621530 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef2c68918cc6e31333e54aa2755a247756e4f304ea5ac54dd4d289ee519fc422`  
		Last Modified: Sat, 19 Dec 2026 03:33:21 GMT  
		Size: 199.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fe518994059cd2568e030484587d279950833d4d066fe37767ff7f7e8e38f823`  
		Last Modified: Sat, 19 Dec 2026 03:33:21 GMT  
		Size: 373.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:1.12.5-meta` - unknown; unknown

```console
$ docker pull influxdb@sha256:1f860ec916e7ccc5756e985c9c889c674b84f9b108e8744f7f3b293df155ca17
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.8 MB (4829495 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f0a348ca93e88e7e38ea5e858719dd8fe1ebcec03e491b65f68d84febbbc27e8`

```dockerfile
```

-	Layers:
	-	`sha256:969a0325e6788b2e97dd30ff8c436fde3c0365ec650efab6e484e524520a52d6`  
		Last Modified: Sat, 19 Dec 2026 03:33:21 GMT  
		Size: 4.8 MB (4816831 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:69e4b63fc91cf4427fecbfb06b1c387ddddd6a764f4cc2d8c6bb63b32354b009`  
		Last Modified: Sat, 19 Dec 2026 03:33:22 GMT  
		Size: 12.7 KB (12664 bytes)  
		MIME: application/vnd.in-toto+json

## `influxdb:1.12.5-meta-alpine`

```console
$ docker pull influxdb@sha256:b0d320f89e58913527b9d545e74074fbabc8f636bb497b0d7fd1c2a4f390e9c8
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `influxdb:1.12.5-meta-alpine` - linux; amd64

```console
$ docker pull influxdb@sha256:57e9cf2334b8259bda178ecfcf6f8660a17a000c1c4f8788cc39b7a6ef231d6e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **31.6 MB (31550121 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b78704d1c226b5a57276a2ce2feca4105435da352ff14d3d2eba77d0e5e0e3aa`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd-meta"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:51 GMT
ADD alpine-minirootfs-3.23.8-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:51 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 21:04:04 GMT
RUN apk add --no-cache tzdata bash ca-certificates &&     update-ca-certificates # buildkit
# Tue, 08 Dec 2026 21:04:08 GMT
ENV INFLUXDB_VERSION=1.12.5-c1.12.5
# Tue, 08 Dec 2026 21:04:08 GMT
ENV INFLUXDB_PR=
# Tue, 08 Dec 2026 21:04:08 GMT
ENV INFLUXDB_PV=1.12.5-c1.12.5
# Tue, 08 Dec 2026 21:04:08 GMT
RUN apk add --no-cache --virtual .build-deps curl gnupg tar &&     curl -fsSLO "https://dl.influxdata.com/enterprise/releases/influxdb-meta-${INFLUXDB_PV}_linux_amd64.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/enterprise/releases/influxdb-meta-${INFLUXDB_PV}_linux_amd64.tar.gz" &&     gpg --batch --keyserver hkp://keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb-meta-${INFLUXDB_PV}_linux_amd64.tar.gz.asc"         "influxdb-meta-${INFLUXDB_PV}_linux_amd64.tar.gz" &&     tar -xvf "influxdb-meta-${INFLUXDB_PV}_linux_amd64.tar.gz"         -C /usr/bin --strip-components 1 --wildcards             'influxdb-*/influxd-ctl'             'influxdb-*/influxd-meta' &&     rm "influxdb-meta-${INFLUXDB_PV}_linux_amd64.tar.gz.asc"        "influxdb-meta-${INFLUXDB_PV}_linux_amd64.tar.gz" &&     apk del .build-deps # buildkit
# Tue, 08 Dec 2026 21:04:08 GMT
COPY influxdb-meta.conf /etc/influxdb/influxdb-meta.conf # buildkit
# Tue, 08 Dec 2026 21:04:08 GMT
EXPOSE map[8091/tcp:{}]
# Tue, 08 Dec 2026 21:04:08 GMT
VOLUME [/var/lib/influxdb]
# Tue, 08 Dec 2026 21:04:08 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 08 Dec 2026 21:04:08 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 08 Dec 2026 21:04:08 GMT
CMD ["influxd-meta"]
```

-	Layers:
	-	`sha256:74c614fb2c68574f50c582dcc9c18c46618bd6ff2019768190aacfb861ce51d2`  
		Last Modified: Thu, 05 Nov 2026 18:00:58 GMT  
		Size: 3.9 MB (3852589 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ada7b203d02c66cb523e8d2a6ed922c14b00616d98192dda68117937f88a897e`  
		Last Modified: Tue, 08 Dec 2026 21:04:15 GMT  
		Size: 1.2 MB (1225095 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f4fa7fb8432e4dfc4ee68ee0ebadf213a53af1c8400960b9d2b1c8fc33315e9`  
		Last Modified: Tue, 08 Dec 2026 21:04:16 GMT  
		Size: 26.5 MB (26471872 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba06a88bf1e78119c294f1a08fe103f4c5b2b33ec1d623fbca98211377d14d49`  
		Last Modified: Tue, 08 Dec 2026 21:04:15 GMT  
		Size: 193.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:468af013b97601d72627acc20bdf239b6df30f03013d188430306bdfa12eea7a`  
		Last Modified: Tue, 08 Dec 2026 21:04:15 GMT  
		Size: 372.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:1.12.5-meta-alpine` - unknown; unknown

```console
$ docker pull influxdb@sha256:72329f2f64e361dcc8e9b83969fc4dfa1b8c6610ba0f626835415cf1e1d24fbc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **682.5 KB (682513 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e131004034c452ce9aba5726242a2d704d6b17d51c3def5699bfa1a9c9cb5235`

```dockerfile
```

-	Layers:
	-	`sha256:39a7ff83e53c237f23d9f410d903d1bf98f973ed44d8e743ef46009b4b475d20`  
		Last Modified: Tue, 08 Dec 2026 21:04:15 GMT  
		Size: 668.6 KB (668581 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:993d5aff10ddc22b5d60c4c7b9afccbd1cb45b6ee9608413f4c49af9bc5c3b5e`  
		Last Modified: Tue, 08 Dec 2026 21:04:15 GMT  
		Size: 13.9 KB (13932 bytes)  
		MIME: application/vnd.in-toto+json

## `influxdb:1.13`

```console
$ docker pull influxdb@sha256:7b414818d71c9dc71eef4338a86d1778535d55647489c35e3994fa4aa164c6a1
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `influxdb:1.13` - linux; amd64

```console
$ docker pull influxdb@sha256:0c8628188940eb3ee7b5a66bf8dc990a96a886751fb80bd8a80cab1314b4f198
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **125.7 MB (125658485 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cd4887efd6350bcbdd5e9289aef256c115eb484981975a7a82f5a3c57dde5d13`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:40:42 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:32:39 GMT
RUN addgroup --system --gid 1500 influxdb &&     adduser --system --uid 1500 --ingroup influxdb --home /var/lib/influxdb --shell /bin/false influxdb # buildkit
# Sat, 19 Dec 2026 03:32:44 GMT
ENV INFLUXDB_VERSION=1.13.2
# Sat, 19 Dec 2026 03:32:44 GMT
ENV INFLUXDB_PR=-1
# Sat, 19 Dec 2026 03:32:44 GMT
ENV INFLUXDB_PV=1.13.2-1
# Sat, 19 Dec 2026 03:32:44 GMT
RUN set -x &&     case "$(dpkg --print-architecture)" in         amd64) ARCH=amd64 ;;         arm64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/v${INFLUXDB_VERSION}/influxdb_${INFLUXDB_PV}_${ARCH}.deb.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/v${INFLUXDB_VERSION}/influxdb_${INFLUXDB_PV}_${ARCH}.deb" &&     gpg --batch --keyserver hkp://keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb_${INFLUXDB_PV}_${ARCH}.deb.asc"         "influxdb_${INFLUXDB_PV}_${ARCH}.deb" &&     export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         "/influxdb_${INFLUXDB_PV}_${ARCH}.deb" &&     rm -r "influxdb_${INFLUXDB_PV}_${ARCH}.deb.asc"           "influxdb_${INFLUXDB_PV}_${ARCH}.deb"           /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:32:44 GMT
COPY influxdb.conf /etc/influxdb/influxdb.conf # buildkit
# Sat, 19 Dec 2026 03:32:44 GMT
EXPOSE map[8086/tcp:{}]
# Sat, 19 Dec 2026 03:32:44 GMT
VOLUME [/var/lib/influxdb]
# Sat, 19 Dec 2026 03:32:45 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Sat, 19 Dec 2026 03:32:45 GMT
COPY init-influxdb.sh /init-influxdb.sh # buildkit
# Sat, 19 Dec 2026 03:32:45 GMT
USER influxdb
# Sat, 19 Dec 2026 03:32:45 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 19 Dec 2026 03:32:45 GMT
CMD ["influxd"]
```

-	Layers:
	-	`sha256:7a0f09ed50fc45b7720dfd8e71b473402e44de0efabdc9f035e153a488a19033`  
		Last Modified: Sat, 19 Dec 2026 01:15:57 GMT  
		Size: 48.5 MB (48533776 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:947a1ddac05962828b377dd99187238e77dba9c240bdc36c788f0b9d61ad614d`  
		Last Modified: Sat, 19 Dec 2026 02:40:51 GMT  
		Size: 23.9 MB (23873314 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:136db6dec6f3ee1b83888840018234921b7cecb650cb80abf2b95f339408b04d`  
		Last Modified: Sat, 19 Dec 2026 03:33:00 GMT  
		Size: 1.2 KB (1193 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:02f0596c1bd900b1a516883d170d2b3d42b9e5c91261da9629f6e145f4a8ac15`  
		Last Modified: Sat, 19 Dec 2026 03:33:02 GMT  
		Size: 53.2 MB (53248486 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:969ba96509fd9fc7c0e6d7bdd5012b28a126b4dde6a9ba7bd5ab433bde08557b`  
		Last Modified: Sat, 19 Dec 2026 03:33:00 GMT  
		Size: 227.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed3441fb2cc07ac7477139fc52370928a01801cab72b735ae764ec8513ec7b42`  
		Last Modified: Sat, 19 Dec 2026 03:33:00 GMT  
		Size: 209.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6374b5d96c831b92d050209edc82532f30980396e54670b6caf55d19e0b5e614`  
		Last Modified: Sat, 19 Dec 2026 03:33:01 GMT  
		Size: 1.3 KB (1280 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:1.13` - unknown; unknown

```console
$ docker pull influxdb@sha256:31416b7336b2e5b81e0497fdc5f7bfb37fb5a066eb21dc5be5cde8e71b6280f0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.1 MB (5130547 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a2a444c83c45d135c27fd02d8fa973b3b11ba7a54887ccf5b9b065cf2b14e278`

```dockerfile
```

-	Layers:
	-	`sha256:d40b32ce88f0c487fa375de72231d59170f69ae46d3d5737fb34fe6c3384083a`  
		Last Modified: Sat, 19 Dec 2026 03:33:00 GMT  
		Size: 5.1 MB (5114018 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:980fe2118ef134d52a2e8a14fb4c3a4abbfde795ef5273a3419e89b96d7ead97`  
		Last Modified: Sat, 19 Dec 2026 03:33:00 GMT  
		Size: 16.5 KB (16529 bytes)  
		MIME: application/vnd.in-toto+json

### `influxdb:1.13` - linux; arm64 variant v8

```console
$ docker pull influxdb@sha256:52c7fb56d6e697acafaef258de76df6b6eda8f521cf095d0610b1459a3c3da19
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **121.0 MB (121035836 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:824801fa3727474309ec3fb573c3aa178ec409f281e0e667a8cad5ac62e646bc`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:44:53 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:44:12 GMT
RUN addgroup --system --gid 1500 influxdb &&     adduser --system --uid 1500 --ingroup influxdb --home /var/lib/influxdb --shell /bin/false influxdb # buildkit
# Sat, 19 Dec 2026 03:44:18 GMT
ENV INFLUXDB_VERSION=1.13.2
# Sat, 19 Dec 2026 03:44:18 GMT
ENV INFLUXDB_PR=-1
# Sat, 19 Dec 2026 03:44:18 GMT
ENV INFLUXDB_PV=1.13.2-1
# Sat, 19 Dec 2026 03:44:18 GMT
RUN set -x &&     case "$(dpkg --print-architecture)" in         amd64) ARCH=amd64 ;;         arm64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/v${INFLUXDB_VERSION}/influxdb_${INFLUXDB_PV}_${ARCH}.deb.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/v${INFLUXDB_VERSION}/influxdb_${INFLUXDB_PV}_${ARCH}.deb" &&     gpg --batch --keyserver hkp://keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb_${INFLUXDB_PV}_${ARCH}.deb.asc"         "influxdb_${INFLUXDB_PV}_${ARCH}.deb" &&     export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         "/influxdb_${INFLUXDB_PV}_${ARCH}.deb" &&     rm -r "influxdb_${INFLUXDB_PV}_${ARCH}.deb.asc"           "influxdb_${INFLUXDB_PV}_${ARCH}.deb"           /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:44:18 GMT
COPY influxdb.conf /etc/influxdb/influxdb.conf # buildkit
# Sat, 19 Dec 2026 03:44:18 GMT
EXPOSE map[8086/tcp:{}]
# Sat, 19 Dec 2026 03:44:18 GMT
VOLUME [/var/lib/influxdb]
# Sat, 19 Dec 2026 03:44:18 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Sat, 19 Dec 2026 03:44:18 GMT
COPY init-influxdb.sh /init-influxdb.sh # buildkit
# Sat, 19 Dec 2026 03:44:18 GMT
USER influxdb
# Sat, 19 Dec 2026 03:44:18 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 19 Dec 2026 03:44:18 GMT
CMD ["influxd"]
```

-	Layers:
	-	`sha256:100f19ce285856fb5d4ea208918929481fc18e73f4b87af515524504594d85d7`  
		Last Modified: Sat, 19 Dec 2026 01:15:51 GMT  
		Size: 48.4 MB (48431337 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e2dcdbb83190b2982a74ce37cdad0665e06f439777b45bcda1ad8ded3889116`  
		Last Modified: Sat, 19 Dec 2026 02:45:05 GMT  
		Size: 23.4 MB (23440423 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c1a669ec39cc1863f8695c58e93228bf44b462d1fb014c46c6cda138dacb0cc5`  
		Last Modified: Sat, 19 Dec 2026 03:44:35 GMT  
		Size: 1.2 KB (1194 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:330bfafd14db0caddb37a34374fcb79399d8ed4521ac00231a484eacf2abd760`  
		Last Modified: Sat, 19 Dec 2026 03:44:37 GMT  
		Size: 49.2 MB (49161168 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:295c83cf31991723c8e58220477ee80e634a3fed00fe19e30cd91ea93613be80`  
		Last Modified: Sat, 19 Dec 2026 03:44:36 GMT  
		Size: 226.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1c192d65b46a433a682f741b22888fc244f68edc065b9eed1b893cf91f975c93`  
		Last Modified: Sat, 19 Dec 2026 03:44:36 GMT  
		Size: 208.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:237c4b27a9f91de7bccdd1935d1465a4f135edce8b7f2aad1593162122b1fa93`  
		Last Modified: Sat, 19 Dec 2026 03:44:37 GMT  
		Size: 1.3 KB (1280 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:1.13` - unknown; unknown

```console
$ docker pull influxdb@sha256:adfd8216bafd186c6cf856975b5080817b169a172039c4e1cdf6cf3739f55995
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.1 MB (5124843 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8181a53abfbeba475e2105d659189212e63d168414a0e22e989490689848cd00`

```dockerfile
```

-	Layers:
	-	`sha256:e2b57322817ace8cee597b5ec0f4b9220dcdf66eabc03f605d8a282c441468db`  
		Last Modified: Sat, 19 Dec 2026 03:44:36 GMT  
		Size: 5.1 MB (5108219 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:53cded7bfa55b4a6bbf1411f5223eba289d07c638b5b6e6fb50ca5236a56f034`  
		Last Modified: Sat, 19 Dec 2026 03:44:35 GMT  
		Size: 16.6 KB (16624 bytes)  
		MIME: application/vnd.in-toto+json

## `influxdb:1.13-alpine`

```console
$ docker pull influxdb@sha256:4c5a9e4c2178365839e41c9d11dccd9690615873ee289127a07297a09884e91a
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `influxdb:1.13-alpine` - linux; amd64

```console
$ docker pull influxdb@sha256:650e36a96554c675e5d80cd596de9e3a149d1a7a38ed781bc87de04f0821fd14
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **61.2 MB (61157378 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bdd415e1cdfa07420c3e46388aa3431e24ff495315813d4f624a4125f6637529`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:51 GMT
ADD alpine-minirootfs-3.23.8-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:51 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 19:23:17 GMT
RUN apk add --no-cache bash ca-certificates tzdata &&     update-ca-certificates # buildkit
# Thu, 05 Nov 2026 19:23:22 GMT
ENV INFLUXDB_VERSION=1.13.2
# Thu, 05 Nov 2026 19:23:22 GMT
ENV INFLUXDB_PR=
# Thu, 05 Nov 2026 19:23:22 GMT
ENV INFLUXDB_PV=1.13.2
# Thu, 05 Nov 2026 19:23:22 GMT
RUN apk add --no-cache --virtual .build-deps curl gnupg tar &&     case "$(apk --print-arch)" in         x86_64)  ARCH=amd64 ;;         aarch64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/v${INFLUXDB_VERSION}/influxdb-${INFLUXDB_PV}_linux_${ARCH}.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/v${INFLUXDB_VERSION}/influxdb-${INFLUXDB_PV}_linux_${ARCH}.tar.gz" &&     gpg --batch --keyserver hkp://keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb-${INFLUXDB_PV}_linux_${ARCH}.tar.gz.asc"         "influxdb-${INFLUXDB_PV}_linux_${ARCH}.tar.gz" &&     tar -xvf "influxdb-${INFLUXDB_PV}_linux_${ARCH}.tar.gz"         -C /usr/bin --strip-components 1 --wildcards             'influxdb-*/influx'             'influxdb-*/influx_inspect'             'influxdb-*/influxd' &&     rm "influxdb-${INFLUXDB_PV}_linux_${ARCH}.tar.gz.asc"        "influxdb-${INFLUXDB_PV}_linux_${ARCH}.tar.gz" &&     apk del .build-deps # buildkit
# Thu, 05 Nov 2026 19:23:22 GMT
COPY influxdb.conf /etc/influxdb/influxdb.conf # buildkit
# Thu, 05 Nov 2026 19:23:22 GMT
RUN addgroup --system --gid 1500 influxdb &&     adduser --system --uid 1500 --ingroup influxdb --home /var/lib/influxdb --shell /bin/false influxdb &&     mkdir -p /var/lib/influxdb &&     mkdir -p /var/log/influxdb &&     chown influxdb:influxdb /var/lib/influxdb &&     chown influxdb:influxdb /var/log/influxdb &&     chmod 0750 /var/lib/influxdb &&     chmod 0750 /var/log/influxdb # buildkit
# Thu, 05 Nov 2026 19:23:22 GMT
EXPOSE map[8086/tcp:{}]
# Thu, 05 Nov 2026 19:23:22 GMT
VOLUME [/var/lib/influxdb]
# Thu, 05 Nov 2026 19:23:22 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Thu, 05 Nov 2026 19:23:22 GMT
COPY init-influxdb.sh /init-influxdb.sh # buildkit
# Thu, 05 Nov 2026 19:23:22 GMT
USER influxdb
# Thu, 05 Nov 2026 19:23:22 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 05 Nov 2026 19:23:22 GMT
CMD ["influxd"]
```

-	Layers:
	-	`sha256:74c614fb2c68574f50c582dcc9c18c46618bd6ff2019768190aacfb861ce51d2`  
		Last Modified: Thu, 05 Nov 2026 18:00:58 GMT  
		Size: 3.9 MB (3852589 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d2a6dce7add7dde683e481c851abe02b5a1529209ebface18f0987ebb70c8ea4`  
		Last Modified: Thu, 05 Nov 2026 19:23:34 GMT  
		Size: 1.2 MB (1225086 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:136e225acc40ca0a4dc76d18bb95202a094427efba7fb2aac26c2aaac6c9416b`  
		Last Modified: Thu, 05 Nov 2026 19:23:35 GMT  
		Size: 56.1 MB (56076995 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7533c3b780fd623fa7199b380208f932e25619ee2bc786e7bdffc0a4b1ee7900`  
		Last Modified: Thu, 05 Nov 2026 19:23:33 GMT  
		Size: 222.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e9110763cd965bbbd8894903d88b62876070b87a52d84856a668b795c44b2856`  
		Last Modified: Thu, 05 Nov 2026 19:23:33 GMT  
		Size: 992.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4818d2393a81f71b39471c9f2ad26457fa420a14c46d18e2621d0f0fc83709b1`  
		Last Modified: Thu, 05 Nov 2026 19:23:34 GMT  
		Size: 212.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dfa10c6957577ece7bd9f83a8f4860873d9e2abe14c9d71d3cb2f1741f3e1dc5`  
		Last Modified: Thu, 05 Nov 2026 19:23:35 GMT  
		Size: 1.3 KB (1282 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:1.13-alpine` - unknown; unknown

```console
$ docker pull influxdb@sha256:59b992e1460fec6c1ff85895418c443c225c7112eb52090414e3d9de62d419fc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **779.9 KB (779928 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b7a17d1446807be449e6cfd3eb649360cacb9c379e59286466f154c5b9cefee6`

```dockerfile
```

-	Layers:
	-	`sha256:bef0fe22c739283d52292cd46dce1b1b211ddf6a94376a15f83f383117f73c2e`  
		Last Modified: Thu, 05 Nov 2026 19:23:33 GMT  
		Size: 761.2 KB (761210 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fc115088d823810d3f84f08305e5d7664bcb07d3520933209c9aee57267585e1`  
		Last Modified: Thu, 05 Nov 2026 19:23:34 GMT  
		Size: 18.7 KB (18718 bytes)  
		MIME: application/vnd.in-toto+json

### `influxdb:1.13-alpine` - linux; arm64 variant v8

```console
$ docker pull influxdb@sha256:8c5ad70b88bb0a4f15ee96102b8af47587ba334ee091867e1b07f9b17f3b0b28
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **57.5 MB (57473425 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:519565f71767df17cd96da08ba9b85d4e7d10e61d90224ad9060833719a12eaf`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:48 GMT
ADD alpine-minirootfs-3.23.8-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:48 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 19:18:03 GMT
RUN apk add --no-cache bash ca-certificates tzdata &&     update-ca-certificates # buildkit
# Thu, 05 Nov 2026 19:18:08 GMT
ENV INFLUXDB_VERSION=1.13.2
# Thu, 05 Nov 2026 19:18:08 GMT
ENV INFLUXDB_PR=
# Thu, 05 Nov 2026 19:18:08 GMT
ENV INFLUXDB_PV=1.13.2
# Thu, 05 Nov 2026 19:18:08 GMT
RUN apk add --no-cache --virtual .build-deps curl gnupg tar &&     case "$(apk --print-arch)" in         x86_64)  ARCH=amd64 ;;         aarch64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/v${INFLUXDB_VERSION}/influxdb-${INFLUXDB_PV}_linux_${ARCH}.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/v${INFLUXDB_VERSION}/influxdb-${INFLUXDB_PV}_linux_${ARCH}.tar.gz" &&     gpg --batch --keyserver hkp://keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb-${INFLUXDB_PV}_linux_${ARCH}.tar.gz.asc"         "influxdb-${INFLUXDB_PV}_linux_${ARCH}.tar.gz" &&     tar -xvf "influxdb-${INFLUXDB_PV}_linux_${ARCH}.tar.gz"         -C /usr/bin --strip-components 1 --wildcards             'influxdb-*/influx'             'influxdb-*/influx_inspect'             'influxdb-*/influxd' &&     rm "influxdb-${INFLUXDB_PV}_linux_${ARCH}.tar.gz.asc"        "influxdb-${INFLUXDB_PV}_linux_${ARCH}.tar.gz" &&     apk del .build-deps # buildkit
# Thu, 05 Nov 2026 19:18:08 GMT
COPY influxdb.conf /etc/influxdb/influxdb.conf # buildkit
# Thu, 05 Nov 2026 19:18:08 GMT
RUN addgroup --system --gid 1500 influxdb &&     adduser --system --uid 1500 --ingroup influxdb --home /var/lib/influxdb --shell /bin/false influxdb &&     mkdir -p /var/lib/influxdb &&     mkdir -p /var/log/influxdb &&     chown influxdb:influxdb /var/lib/influxdb &&     chown influxdb:influxdb /var/log/influxdb &&     chmod 0750 /var/lib/influxdb &&     chmod 0750 /var/log/influxdb # buildkit
# Thu, 05 Nov 2026 19:18:08 GMT
EXPOSE map[8086/tcp:{}]
# Thu, 05 Nov 2026 19:18:08 GMT
VOLUME [/var/lib/influxdb]
# Thu, 05 Nov 2026 19:18:08 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Thu, 05 Nov 2026 19:18:08 GMT
COPY init-influxdb.sh /init-influxdb.sh # buildkit
# Thu, 05 Nov 2026 19:18:08 GMT
USER influxdb
# Thu, 05 Nov 2026 19:18:08 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 05 Nov 2026 19:18:08 GMT
CMD ["influxd"]
```

-	Layers:
	-	`sha256:0aeae9e5c96856ad8a51ac2a81bf4ce73766c2199992b92fd9302dd7ec7a38de`  
		Last Modified: Thu, 05 Nov 2026 18:00:56 GMT  
		Size: 4.2 MB (4190221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:96175c09c2621ebc8ab5bd8f5c3d4b35e5028a6220f8d4bc0436f8362f04366c`  
		Last Modified: Thu, 05 Nov 2026 19:18:19 GMT  
		Size: 1.3 MB (1296499 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b8e6ce688e228120156dd8643cb46ae94f9284edaebc77361e85f161e2a8c96b`  
		Last Modified: Thu, 05 Nov 2026 19:18:20 GMT  
		Size: 52.0 MB (51984002 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ecea4cfc6562c2b187a532053e876b8f55682250e2a6ceb44aafce188e47185f`  
		Last Modified: Thu, 05 Nov 2026 19:18:18 GMT  
		Size: 223.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:49f0c4726eae1cc6a3e176a7f6e2fc98cfd42d186151496e4697f7d176ae3ad1`  
		Last Modified: Thu, 05 Nov 2026 19:18:19 GMT  
		Size: 990.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b8dd61a6e87b1700ff790f4a9f5ac21487131b1ad024aa5dfb2968e92237c3f7`  
		Last Modified: Thu, 05 Nov 2026 19:18:20 GMT  
		Size: 209.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c5ec3e7d3781787a0d46dba5e34cbefd2102dccb613cef8daf90350135d8e1b9`  
		Last Modified: Thu, 05 Nov 2026 19:18:20 GMT  
		Size: 1.3 KB (1281 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:1.13-alpine` - unknown; unknown

```console
$ docker pull influxdb@sha256:4d2cc79d85523a672d48bce174a8f9d63690a2704a99b20d7d534ef6e237ab90
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **778.1 KB (778109 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:43ca8af0c9b94ea767661cc8d4a6f3b07092b24619f46dcecc879d18e0a27b73`

```dockerfile
```

-	Layers:
	-	`sha256:a7bbeaa9502e56db8d63823dfdae8c271abd09dcbc4a00f933c0450e5fa3e5c9`  
		Last Modified: Thu, 05 Nov 2026 19:18:19 GMT  
		Size: 759.3 KB (759281 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b4332ab4589f23b0b010fee0fcee8e2d3e18c1b047fa39d3f74e8bcb6f905652`  
		Last Modified: Thu, 05 Nov 2026 19:18:19 GMT  
		Size: 18.8 KB (18828 bytes)  
		MIME: application/vnd.in-toto+json

## `influxdb:1.13-data`

```console
$ docker pull influxdb@sha256:1a653ec2e48c6f70eb3d11c3bb583dee8be9a2ae7732e7450d24039416552ffe
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `influxdb:1.13-data` - linux; amd64

```console
$ docker pull influxdb@sha256:45e73be15e03ef552d3735381cf8ecc660d191784f36e6d14c7a156abe200f89
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **126.8 MB (126750702 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:18d9daf40a0d3558d938e1c99401ddf660becedefaee12ce821a7d62c8b511cd`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:40:42 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:33:02 GMT
ENV INFLUXDB_VERSION=1.13.2-c1.13.2
# Sat, 19 Dec 2026 03:33:02 GMT
ENV INFLUXDB_PR=
# Sat, 19 Dec 2026 03:33:02 GMT
ENV INFLUXDB_PV=1.13.2-c1.13.2
# Sat, 19 Dec 2026 03:33:02 GMT
RUN curl -fsSLO "https://dl.influxdata.com/enterprise/releases/influxdb-data_${INFLUXDB_PV}_amd64.deb.asc"          -fsSLO "https://dl.influxdata.com/enterprise/releases/influxdb-data_${INFLUXDB_PV}_amd64.deb" &&     gpg --batch --keyserver hkp://keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb-data_${INFLUXDB_PV}_amd64.deb.asc"         "influxdb-data_${INFLUXDB_PV}_amd64.deb" &&     export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         "/influxdb-data_${INFLUXDB_PV}_amd64.deb" &&     rm -r "influxdb-data_${INFLUXDB_PV}_amd64.deb.asc"           "influxdb-data_${INFLUXDB_PV}_amd64.deb"           /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:33:02 GMT
COPY influxdb.conf /etc/influxdb/influxdb.conf # buildkit
# Sat, 19 Dec 2026 03:33:02 GMT
EXPOSE map[8086/tcp:{}]
# Sat, 19 Dec 2026 03:33:02 GMT
VOLUME [/var/lib/influxdb]
# Sat, 19 Dec 2026 03:33:02 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Sat, 19 Dec 2026 03:33:02 GMT
COPY init-influxdb.sh /init-influxdb.sh # buildkit
# Sat, 19 Dec 2026 03:33:02 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 19 Dec 2026 03:33:02 GMT
CMD ["influxd"]
```

-	Layers:
	-	`sha256:7a0f09ed50fc45b7720dfd8e71b473402e44de0efabdc9f035e153a488a19033`  
		Last Modified: Sat, 19 Dec 2026 01:15:57 GMT  
		Size: 48.5 MB (48533776 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:947a1ddac05962828b377dd99187238e77dba9c240bdc36c788f0b9d61ad614d`  
		Last Modified: Sat, 19 Dec 2026 02:40:51 GMT  
		Size: 23.9 MB (23873314 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6e15e1f926c65ca764b7af495db911b9519d2b09d19b1c91026caa6e6e53d57e`  
		Last Modified: Sat, 19 Dec 2026 03:33:20 GMT  
		Size: 54.3 MB (54341838 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c22562caeb99ffa638f67b5cd41e19605e2b6f1ace4ff1f6fcfdd6f19366fb49`  
		Last Modified: Sat, 19 Dec 2026 03:33:18 GMT  
		Size: 242.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:940a806a84c1b1dbfb356c45f714f9de2b51a0ebfb598fd7102e264c25ce0c60`  
		Last Modified: Sat, 19 Dec 2026 03:33:18 GMT  
		Size: 251.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bfb6bcc521b1fd6b20858eee9c40ea283046845f292aea7ef7ae8d7c051589dc`  
		Last Modified: Sat, 19 Dec 2026 03:33:18 GMT  
		Size: 1.3 KB (1281 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:1.13-data` - unknown; unknown

```console
$ docker pull influxdb@sha256:80a3e75b6ea7eccca3a46a13380d3926a3e802706b474af024625ee041f867ca
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5165778 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d23e117e80261fea167477a168fb3b7ab3e1c5521403824aa606fe8e1fb03c63`

```dockerfile
```

-	Layers:
	-	`sha256:d93433dba30fd591e6695c31f27b854df9c73a6bbbbfba01e5df4e6b7ab89c83`  
		Last Modified: Sat, 19 Dec 2026 03:33:18 GMT  
		Size: 5.2 MB (5151922 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f49bb1720f43274dcd7c9fb579015ec42ddb4563243dc0bd62d783f3ddaba193`  
		Last Modified: Sat, 19 Dec 2026 03:33:18 GMT  
		Size: 13.9 KB (13856 bytes)  
		MIME: application/vnd.in-toto+json

## `influxdb:1.13-data-alpine`

```console
$ docker pull influxdb@sha256:9454055f264be4a97d90e8c27b5035c294841af6527e7294553bbe60d91cb922
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `influxdb:1.13-data-alpine` - linux; amd64

```console
$ docker pull influxdb@sha256:5d635d169f3ab10557bf28bbef0c6d43ac9840f63154df31a915cf9de0bded17
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **62.3 MB (62262620 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:84b03aaf776b1cfc326f4a778b252012a5530b3150b480f5032cfc3d7a52ac47`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:51 GMT
ADD alpine-minirootfs-3.23.8-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:51 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 19:23:22 GMT
RUN apk add --no-cache tzdata bash ca-certificates &&     update-ca-certificates # buildkit
# Thu, 05 Nov 2026 19:23:29 GMT
ENV INFLUXDB_VERSION=1.13.2-c1.13.2
# Thu, 05 Nov 2026 19:23:29 GMT
ENV INFLUXDB_PR=
# Thu, 05 Nov 2026 19:23:29 GMT
ENV INFLUXDB_PV=1.13.2-c1.13.2
# Thu, 05 Nov 2026 19:23:29 GMT
RUN apk add --no-cache --virtual .build-deps curl gnupg tar &&     curl -fsSLO "https://dl.influxdata.com/enterprise/releases/influxdb-data-${INFLUXDB_PV}_linux_amd64.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/enterprise/releases/influxdb-data-${INFLUXDB_PV}_linux_amd64.tar.gz" &&     gpg --batch --keyserver hkp://keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb-data-${INFLUXDB_PV}_linux_amd64.tar.gz.asc"         "influxdb-data-${INFLUXDB_PV}_linux_amd64.tar.gz" &&     tar -xvf "influxdb-data-${INFLUXDB_PV}_linux_amd64.tar.gz"         -C /usr/bin --strip-components 1 --wildcards             'influxdb-*/influx'             'influxdb-*/influx_inspect'             'influxdb-*/influxd' &&     rm "influxdb-data-${INFLUXDB_PV}_linux_amd64.tar.gz.asc"        "influxdb-data-${INFLUXDB_PV}_linux_amd64.tar.gz" &&     apk del .build-deps # buildkit
# Thu, 05 Nov 2026 19:23:29 GMT
COPY influxdb.conf /etc/influxdb/influxdb.conf # buildkit
# Thu, 05 Nov 2026 19:23:29 GMT
EXPOSE map[8086/tcp:{}]
# Thu, 05 Nov 2026 19:23:29 GMT
VOLUME [/var/lib/influxdb]
# Thu, 05 Nov 2026 19:23:29 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Thu, 05 Nov 2026 19:23:29 GMT
COPY init-influxdb.sh /init-influxdb.sh # buildkit
# Thu, 05 Nov 2026 19:23:29 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 05 Nov 2026 19:23:29 GMT
CMD ["influxd"]
```

-	Layers:
	-	`sha256:74c614fb2c68574f50c582dcc9c18c46618bd6ff2019768190aacfb861ce51d2`  
		Last Modified: Thu, 05 Nov 2026 18:00:58 GMT  
		Size: 3.9 MB (3852589 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a1a8ecea5a5df485465449955a829ad9d0b825a10aba635a594725c98c1f9b47`  
		Last Modified: Thu, 05 Nov 2026 19:23:41 GMT  
		Size: 1.2 MB (1225084 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0a83f5f682c2450994d3a91b64ea9050fcd5c2625b9bb06096f264da82ba9e82`  
		Last Modified: Thu, 05 Nov 2026 19:23:43 GMT  
		Size: 57.2 MB (57183175 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a32708025a66c60ff73ef86df4c4154059bf53c77709fa118416f2dbf7d59d8a`  
		Last Modified: Thu, 05 Nov 2026 19:23:41 GMT  
		Size: 240.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1fa8b1da18b388218e6868ee34ab0ba16e7794bd0b5d191cca4fc3b790a0b135`  
		Last Modified: Thu, 05 Nov 2026 19:23:41 GMT  
		Size: 251.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:45eb0bfeac154d9d9da82a91d1367654bb3669aef53f1071f577e700b74b13d9`  
		Last Modified: Thu, 05 Nov 2026 19:23:42 GMT  
		Size: 1.3 KB (1281 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:1.13-data-alpine` - unknown; unknown

```console
$ docker pull influxdb@sha256:bfe61caa7f6549e76bf6d952cd0189ffdb0121fb299def4d7f315e738e3cbc3f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **792.8 KB (792775 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:689b851b8c6f5064745031c50299553d9263bf42920e59256f7058fea6ef2fdf`

```dockerfile
```

-	Layers:
	-	`sha256:a147202085d6a8649d3c32d4d844ea2aac655c8dea0ca87d46ce61da527cab79`  
		Last Modified: Thu, 05 Nov 2026 19:23:41 GMT  
		Size: 777.6 KB (777557 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ca55fa28c4b981b906be6b4fdfc28b30f8aba60dc581447a7c25dd68d4247a9e`  
		Last Modified: Thu, 05 Nov 2026 19:23:41 GMT  
		Size: 15.2 KB (15218 bytes)  
		MIME: application/vnd.in-toto+json

## `influxdb:1.13-meta`

```console
$ docker pull influxdb@sha256:0432618baaa9fbb80166369e982a4cc0c6c17f0a1cb5d1c0873145bb0a7b55c7
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `influxdb:1.13-meta` - linux; amd64

```console
$ docker pull influxdb@sha256:ef2506e788f9b50b4b234fab75b226e7e61f0dcc1014a9ae82b2d250493a9465
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **96.1 MB (96149824 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bab0f7cda93e86d8a68becabed0617ae82a543efb473a016bb10e800c8d80633`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd-meta"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:40:42 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:32:57 GMT
ENV INFLUXDB_VERSION=1.13.2-c1.13.2
# Sat, 19 Dec 2026 03:32:57 GMT
ENV INFLUXDB_PR=
# Sat, 19 Dec 2026 03:32:57 GMT
ENV INFLUXDB_PV=1.13.2-c1.13.2
# Sat, 19 Dec 2026 03:32:57 GMT
RUN curl -fsSLO "https://dl.influxdata.com/enterprise/releases/influxdb-meta_${INFLUXDB_PV}_amd64.deb.asc"          -fsSLO "https://dl.influxdata.com/enterprise/releases/influxdb-meta_${INFLUXDB_PV}_amd64.deb" &&     gpg --batch --keyserver hkp://keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb-meta_${INFLUXDB_PV}_amd64.deb.asc"         "influxdb-meta_${INFLUXDB_PV}_amd64.deb" &&     export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         "/influxdb-meta_${INFLUXDB_PV}_amd64.deb" &&     rm -r "influxdb-meta_${INFLUXDB_PV}_amd64.deb.asc"           "influxdb-meta_${INFLUXDB_PV}_amd64.deb"           /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:32:57 GMT
COPY influxdb-meta.conf /etc/influxdb/influxdb-meta.conf # buildkit
# Sat, 19 Dec 2026 03:32:57 GMT
EXPOSE map[8091/tcp:{}]
# Sat, 19 Dec 2026 03:32:57 GMT
VOLUME [/var/lib/influxdb]
# Sat, 19 Dec 2026 03:32:57 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Sat, 19 Dec 2026 03:32:57 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 19 Dec 2026 03:32:57 GMT
CMD ["influxd-meta"]
```

-	Layers:
	-	`sha256:7a0f09ed50fc45b7720dfd8e71b473402e44de0efabdc9f035e153a488a19033`  
		Last Modified: Sat, 19 Dec 2026 01:15:57 GMT  
		Size: 48.5 MB (48533776 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:947a1ddac05962828b377dd99187238e77dba9c240bdc36c788f0b9d61ad614d`  
		Last Modified: Sat, 19 Dec 2026 02:40:51 GMT  
		Size: 23.9 MB (23873314 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f792ad6967239966d57e8bb65ea6ca28ced950e9459c1397bf9afcd73d34c5c2`  
		Last Modified: Sat, 19 Dec 2026 03:33:08 GMT  
		Size: 23.7 MB (23742168 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dfaf670a7d6f3c4704f95f79f582dd6b06bc869933ce2e698032acb470a0856a`  
		Last Modified: Sat, 19 Dec 2026 03:33:07 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d66f57e43e4898bb9b61826c649519d26ddcafa462e4d39a0df23791ef74b573`  
		Last Modified: Sat, 19 Dec 2026 03:33:07 GMT  
		Size: 371.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:1.13-meta` - unknown; unknown

```console
$ docker pull influxdb@sha256:20609a17a060e66279cd9f38994f31fd80f55b30823fc0bb8445cf0004b78caf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.8 MB (4836971 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2354fd6ce9c52689dc7a85a400f0ade4716e9b520e5a6c67a3499f06f53d45b1`

```dockerfile
```

-	Layers:
	-	`sha256:61c5848e0a920baa487c6d8f7d2f72bcb5009eb6db160f943572aa2c103a835a`  
		Last Modified: Sat, 19 Dec 2026 03:33:07 GMT  
		Size: 4.8 MB (4824605 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8133b94655685b3142006e4bdccf9db391435cd1240afd9003ccec33edd74ae6`  
		Last Modified: Sat, 19 Dec 2026 03:33:07 GMT  
		Size: 12.4 KB (12366 bytes)  
		MIME: application/vnd.in-toto+json

## `influxdb:1.13-meta-alpine`

```console
$ docker pull influxdb@sha256:f29dbc40d9956b3f59f12fe3ef86da1d2722271c64a048badc74c3624c87efb8
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `influxdb:1.13-meta-alpine` - linux; amd64

```console
$ docker pull influxdb@sha256:e760f38d484de796f531bf4693ef6917b8640ab501f536cb6016a7c9c33feab2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **31.7 MB (31669636 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0f063b1d9b76f5feb2e550614b615f796b203237a3378ea6bfe567efe5fdbfe5`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd-meta"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:51 GMT
ADD alpine-minirootfs-3.23.8-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:51 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 19:23:42 GMT
RUN apk add --no-cache tzdata bash ca-certificates &&     update-ca-certificates # buildkit
# Thu, 05 Nov 2026 19:23:46 GMT
ENV INFLUXDB_VERSION=1.13.2-c1.13.2
# Thu, 05 Nov 2026 19:23:46 GMT
ENV INFLUXDB_PR=
# Thu, 05 Nov 2026 19:23:46 GMT
ENV INFLUXDB_PV=1.13.2-c1.13.2
# Thu, 05 Nov 2026 19:23:46 GMT
RUN apk add --no-cache --virtual .build-deps curl gnupg tar &&     curl -fsSLO "https://dl.influxdata.com/enterprise/releases/influxdb-meta-${INFLUXDB_PV}_linux_amd64.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/enterprise/releases/influxdb-meta-${INFLUXDB_PV}_linux_amd64.tar.gz" &&     gpg --batch --keyserver hkp://keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb-meta-${INFLUXDB_PV}_linux_amd64.tar.gz.asc"         "influxdb-meta-${INFLUXDB_PV}_linux_amd64.tar.gz" &&     tar -xvf "influxdb-meta-${INFLUXDB_PV}_linux_amd64.tar.gz"         -C /usr/bin --strip-components 1 --wildcards             'influxdb-*/influxd-ctl'             'influxdb-*/influxd-meta' &&     rm "influxdb-meta-${INFLUXDB_PV}_linux_amd64.tar.gz.asc"        "influxdb-meta-${INFLUXDB_PV}_linux_amd64.tar.gz" &&     apk del .build-deps # buildkit
# Thu, 05 Nov 2026 19:23:46 GMT
COPY influxdb-meta.conf /etc/influxdb/influxdb-meta.conf # buildkit
# Thu, 05 Nov 2026 19:23:46 GMT
EXPOSE map[8091/tcp:{}]
# Thu, 05 Nov 2026 19:23:46 GMT
VOLUME [/var/lib/influxdb]
# Thu, 05 Nov 2026 19:23:46 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Thu, 05 Nov 2026 19:23:46 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 05 Nov 2026 19:23:46 GMT
CMD ["influxd-meta"]
```

-	Layers:
	-	`sha256:74c614fb2c68574f50c582dcc9c18c46618bd6ff2019768190aacfb861ce51d2`  
		Last Modified: Thu, 05 Nov 2026 18:00:58 GMT  
		Size: 3.9 MB (3852589 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48e64623bc14fc0face5f7ec48322a0d0d850031103931d97370f917cee8c002`  
		Last Modified: Thu, 05 Nov 2026 19:23:54 GMT  
		Size: 1.2 MB (1225093 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ee8b54d28f29b0b3b92e73a993abf4cbe27f362377003720ebb15ee0d43e282`  
		Last Modified: Thu, 05 Nov 2026 19:23:54 GMT  
		Size: 26.6 MB (26591388 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:654d4a596451e2820db9a71d9dc92b59de641360c2d52dbd9811f6d3588dbe77`  
		Last Modified: Thu, 05 Nov 2026 19:23:53 GMT  
		Size: 194.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:062f34c3739673d949e3fc8fcfe73d0e78d96b23de2df19195139d342efcecee`  
		Last Modified: Thu, 05 Nov 2026 19:23:54 GMT  
		Size: 372.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:1.13-meta-alpine` - unknown; unknown

```console
$ docker pull influxdb@sha256:46a5e45c4098217fc8ff26a006c1bcdf09d078f2e3d3365aa6e99e5c710267a5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **684.0 KB (684002 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e28c918b97c1fa743d4c79f09084de43cc888689a2a8f6942d1fb8cce95d163a`

```dockerfile
```

-	Layers:
	-	`sha256:87b5e0b3972e3683aec2d5b4bd2c5bacc9aac50af16e0fa54283593192aa1375`  
		Last Modified: Thu, 05 Nov 2026 19:23:54 GMT  
		Size: 670.4 KB (670383 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f1d4fcef03cdcaaf6527708fad6c4cf9485769322e5127b15f58f2bf3b0909c7`  
		Last Modified: Thu, 05 Nov 2026 19:23:54 GMT  
		Size: 13.6 KB (13619 bytes)  
		MIME: application/vnd.in-toto+json

## `influxdb:1.13.2`

```console
$ docker pull influxdb@sha256:7b414818d71c9dc71eef4338a86d1778535d55647489c35e3994fa4aa164c6a1
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `influxdb:1.13.2` - linux; amd64

```console
$ docker pull influxdb@sha256:0c8628188940eb3ee7b5a66bf8dc990a96a886751fb80bd8a80cab1314b4f198
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **125.7 MB (125658485 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cd4887efd6350bcbdd5e9289aef256c115eb484981975a7a82f5a3c57dde5d13`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:40:42 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:32:39 GMT
RUN addgroup --system --gid 1500 influxdb &&     adduser --system --uid 1500 --ingroup influxdb --home /var/lib/influxdb --shell /bin/false influxdb # buildkit
# Sat, 19 Dec 2026 03:32:44 GMT
ENV INFLUXDB_VERSION=1.13.2
# Sat, 19 Dec 2026 03:32:44 GMT
ENV INFLUXDB_PR=-1
# Sat, 19 Dec 2026 03:32:44 GMT
ENV INFLUXDB_PV=1.13.2-1
# Sat, 19 Dec 2026 03:32:44 GMT
RUN set -x &&     case "$(dpkg --print-architecture)" in         amd64) ARCH=amd64 ;;         arm64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/v${INFLUXDB_VERSION}/influxdb_${INFLUXDB_PV}_${ARCH}.deb.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/v${INFLUXDB_VERSION}/influxdb_${INFLUXDB_PV}_${ARCH}.deb" &&     gpg --batch --keyserver hkp://keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb_${INFLUXDB_PV}_${ARCH}.deb.asc"         "influxdb_${INFLUXDB_PV}_${ARCH}.deb" &&     export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         "/influxdb_${INFLUXDB_PV}_${ARCH}.deb" &&     rm -r "influxdb_${INFLUXDB_PV}_${ARCH}.deb.asc"           "influxdb_${INFLUXDB_PV}_${ARCH}.deb"           /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:32:44 GMT
COPY influxdb.conf /etc/influxdb/influxdb.conf # buildkit
# Sat, 19 Dec 2026 03:32:44 GMT
EXPOSE map[8086/tcp:{}]
# Sat, 19 Dec 2026 03:32:44 GMT
VOLUME [/var/lib/influxdb]
# Sat, 19 Dec 2026 03:32:45 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Sat, 19 Dec 2026 03:32:45 GMT
COPY init-influxdb.sh /init-influxdb.sh # buildkit
# Sat, 19 Dec 2026 03:32:45 GMT
USER influxdb
# Sat, 19 Dec 2026 03:32:45 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 19 Dec 2026 03:32:45 GMT
CMD ["influxd"]
```

-	Layers:
	-	`sha256:7a0f09ed50fc45b7720dfd8e71b473402e44de0efabdc9f035e153a488a19033`  
		Last Modified: Sat, 19 Dec 2026 01:15:57 GMT  
		Size: 48.5 MB (48533776 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:947a1ddac05962828b377dd99187238e77dba9c240bdc36c788f0b9d61ad614d`  
		Last Modified: Sat, 19 Dec 2026 02:40:51 GMT  
		Size: 23.9 MB (23873314 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:136db6dec6f3ee1b83888840018234921b7cecb650cb80abf2b95f339408b04d`  
		Last Modified: Sat, 19 Dec 2026 03:33:00 GMT  
		Size: 1.2 KB (1193 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:02f0596c1bd900b1a516883d170d2b3d42b9e5c91261da9629f6e145f4a8ac15`  
		Last Modified: Sat, 19 Dec 2026 03:33:02 GMT  
		Size: 53.2 MB (53248486 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:969ba96509fd9fc7c0e6d7bdd5012b28a126b4dde6a9ba7bd5ab433bde08557b`  
		Last Modified: Sat, 19 Dec 2026 03:33:00 GMT  
		Size: 227.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed3441fb2cc07ac7477139fc52370928a01801cab72b735ae764ec8513ec7b42`  
		Last Modified: Sat, 19 Dec 2026 03:33:00 GMT  
		Size: 209.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6374b5d96c831b92d050209edc82532f30980396e54670b6caf55d19e0b5e614`  
		Last Modified: Sat, 19 Dec 2026 03:33:01 GMT  
		Size: 1.3 KB (1280 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:1.13.2` - unknown; unknown

```console
$ docker pull influxdb@sha256:31416b7336b2e5b81e0497fdc5f7bfb37fb5a066eb21dc5be5cde8e71b6280f0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.1 MB (5130547 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a2a444c83c45d135c27fd02d8fa973b3b11ba7a54887ccf5b9b065cf2b14e278`

```dockerfile
```

-	Layers:
	-	`sha256:d40b32ce88f0c487fa375de72231d59170f69ae46d3d5737fb34fe6c3384083a`  
		Last Modified: Sat, 19 Dec 2026 03:33:00 GMT  
		Size: 5.1 MB (5114018 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:980fe2118ef134d52a2e8a14fb4c3a4abbfde795ef5273a3419e89b96d7ead97`  
		Last Modified: Sat, 19 Dec 2026 03:33:00 GMT  
		Size: 16.5 KB (16529 bytes)  
		MIME: application/vnd.in-toto+json

### `influxdb:1.13.2` - linux; arm64 variant v8

```console
$ docker pull influxdb@sha256:52c7fb56d6e697acafaef258de76df6b6eda8f521cf095d0610b1459a3c3da19
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **121.0 MB (121035836 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:824801fa3727474309ec3fb573c3aa178ec409f281e0e667a8cad5ac62e646bc`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:44:53 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:44:12 GMT
RUN addgroup --system --gid 1500 influxdb &&     adduser --system --uid 1500 --ingroup influxdb --home /var/lib/influxdb --shell /bin/false influxdb # buildkit
# Sat, 19 Dec 2026 03:44:18 GMT
ENV INFLUXDB_VERSION=1.13.2
# Sat, 19 Dec 2026 03:44:18 GMT
ENV INFLUXDB_PR=-1
# Sat, 19 Dec 2026 03:44:18 GMT
ENV INFLUXDB_PV=1.13.2-1
# Sat, 19 Dec 2026 03:44:18 GMT
RUN set -x &&     case "$(dpkg --print-architecture)" in         amd64) ARCH=amd64 ;;         arm64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/v${INFLUXDB_VERSION}/influxdb_${INFLUXDB_PV}_${ARCH}.deb.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/v${INFLUXDB_VERSION}/influxdb_${INFLUXDB_PV}_${ARCH}.deb" &&     gpg --batch --keyserver hkp://keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb_${INFLUXDB_PV}_${ARCH}.deb.asc"         "influxdb_${INFLUXDB_PV}_${ARCH}.deb" &&     export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         "/influxdb_${INFLUXDB_PV}_${ARCH}.deb" &&     rm -r "influxdb_${INFLUXDB_PV}_${ARCH}.deb.asc"           "influxdb_${INFLUXDB_PV}_${ARCH}.deb"           /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:44:18 GMT
COPY influxdb.conf /etc/influxdb/influxdb.conf # buildkit
# Sat, 19 Dec 2026 03:44:18 GMT
EXPOSE map[8086/tcp:{}]
# Sat, 19 Dec 2026 03:44:18 GMT
VOLUME [/var/lib/influxdb]
# Sat, 19 Dec 2026 03:44:18 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Sat, 19 Dec 2026 03:44:18 GMT
COPY init-influxdb.sh /init-influxdb.sh # buildkit
# Sat, 19 Dec 2026 03:44:18 GMT
USER influxdb
# Sat, 19 Dec 2026 03:44:18 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 19 Dec 2026 03:44:18 GMT
CMD ["influxd"]
```

-	Layers:
	-	`sha256:100f19ce285856fb5d4ea208918929481fc18e73f4b87af515524504594d85d7`  
		Last Modified: Sat, 19 Dec 2026 01:15:51 GMT  
		Size: 48.4 MB (48431337 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e2dcdbb83190b2982a74ce37cdad0665e06f439777b45bcda1ad8ded3889116`  
		Last Modified: Sat, 19 Dec 2026 02:45:05 GMT  
		Size: 23.4 MB (23440423 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c1a669ec39cc1863f8695c58e93228bf44b462d1fb014c46c6cda138dacb0cc5`  
		Last Modified: Sat, 19 Dec 2026 03:44:35 GMT  
		Size: 1.2 KB (1194 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:330bfafd14db0caddb37a34374fcb79399d8ed4521ac00231a484eacf2abd760`  
		Last Modified: Sat, 19 Dec 2026 03:44:37 GMT  
		Size: 49.2 MB (49161168 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:295c83cf31991723c8e58220477ee80e634a3fed00fe19e30cd91ea93613be80`  
		Last Modified: Sat, 19 Dec 2026 03:44:36 GMT  
		Size: 226.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1c192d65b46a433a682f741b22888fc244f68edc065b9eed1b893cf91f975c93`  
		Last Modified: Sat, 19 Dec 2026 03:44:36 GMT  
		Size: 208.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:237c4b27a9f91de7bccdd1935d1465a4f135edce8b7f2aad1593162122b1fa93`  
		Last Modified: Sat, 19 Dec 2026 03:44:37 GMT  
		Size: 1.3 KB (1280 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:1.13.2` - unknown; unknown

```console
$ docker pull influxdb@sha256:adfd8216bafd186c6cf856975b5080817b169a172039c4e1cdf6cf3739f55995
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.1 MB (5124843 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8181a53abfbeba475e2105d659189212e63d168414a0e22e989490689848cd00`

```dockerfile
```

-	Layers:
	-	`sha256:e2b57322817ace8cee597b5ec0f4b9220dcdf66eabc03f605d8a282c441468db`  
		Last Modified: Sat, 19 Dec 2026 03:44:36 GMT  
		Size: 5.1 MB (5108219 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:53cded7bfa55b4a6bbf1411f5223eba289d07c638b5b6e6fb50ca5236a56f034`  
		Last Modified: Sat, 19 Dec 2026 03:44:35 GMT  
		Size: 16.6 KB (16624 bytes)  
		MIME: application/vnd.in-toto+json

## `influxdb:1.13.2-alpine`

```console
$ docker pull influxdb@sha256:4c5a9e4c2178365839e41c9d11dccd9690615873ee289127a07297a09884e91a
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `influxdb:1.13.2-alpine` - linux; amd64

```console
$ docker pull influxdb@sha256:650e36a96554c675e5d80cd596de9e3a149d1a7a38ed781bc87de04f0821fd14
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **61.2 MB (61157378 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bdd415e1cdfa07420c3e46388aa3431e24ff495315813d4f624a4125f6637529`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:51 GMT
ADD alpine-minirootfs-3.23.8-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:51 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 19:23:17 GMT
RUN apk add --no-cache bash ca-certificates tzdata &&     update-ca-certificates # buildkit
# Thu, 05 Nov 2026 19:23:22 GMT
ENV INFLUXDB_VERSION=1.13.2
# Thu, 05 Nov 2026 19:23:22 GMT
ENV INFLUXDB_PR=
# Thu, 05 Nov 2026 19:23:22 GMT
ENV INFLUXDB_PV=1.13.2
# Thu, 05 Nov 2026 19:23:22 GMT
RUN apk add --no-cache --virtual .build-deps curl gnupg tar &&     case "$(apk --print-arch)" in         x86_64)  ARCH=amd64 ;;         aarch64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/v${INFLUXDB_VERSION}/influxdb-${INFLUXDB_PV}_linux_${ARCH}.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/v${INFLUXDB_VERSION}/influxdb-${INFLUXDB_PV}_linux_${ARCH}.tar.gz" &&     gpg --batch --keyserver hkp://keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb-${INFLUXDB_PV}_linux_${ARCH}.tar.gz.asc"         "influxdb-${INFLUXDB_PV}_linux_${ARCH}.tar.gz" &&     tar -xvf "influxdb-${INFLUXDB_PV}_linux_${ARCH}.tar.gz"         -C /usr/bin --strip-components 1 --wildcards             'influxdb-*/influx'             'influxdb-*/influx_inspect'             'influxdb-*/influxd' &&     rm "influxdb-${INFLUXDB_PV}_linux_${ARCH}.tar.gz.asc"        "influxdb-${INFLUXDB_PV}_linux_${ARCH}.tar.gz" &&     apk del .build-deps # buildkit
# Thu, 05 Nov 2026 19:23:22 GMT
COPY influxdb.conf /etc/influxdb/influxdb.conf # buildkit
# Thu, 05 Nov 2026 19:23:22 GMT
RUN addgroup --system --gid 1500 influxdb &&     adduser --system --uid 1500 --ingroup influxdb --home /var/lib/influxdb --shell /bin/false influxdb &&     mkdir -p /var/lib/influxdb &&     mkdir -p /var/log/influxdb &&     chown influxdb:influxdb /var/lib/influxdb &&     chown influxdb:influxdb /var/log/influxdb &&     chmod 0750 /var/lib/influxdb &&     chmod 0750 /var/log/influxdb # buildkit
# Thu, 05 Nov 2026 19:23:22 GMT
EXPOSE map[8086/tcp:{}]
# Thu, 05 Nov 2026 19:23:22 GMT
VOLUME [/var/lib/influxdb]
# Thu, 05 Nov 2026 19:23:22 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Thu, 05 Nov 2026 19:23:22 GMT
COPY init-influxdb.sh /init-influxdb.sh # buildkit
# Thu, 05 Nov 2026 19:23:22 GMT
USER influxdb
# Thu, 05 Nov 2026 19:23:22 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 05 Nov 2026 19:23:22 GMT
CMD ["influxd"]
```

-	Layers:
	-	`sha256:74c614fb2c68574f50c582dcc9c18c46618bd6ff2019768190aacfb861ce51d2`  
		Last Modified: Thu, 05 Nov 2026 18:00:58 GMT  
		Size: 3.9 MB (3852589 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d2a6dce7add7dde683e481c851abe02b5a1529209ebface18f0987ebb70c8ea4`  
		Last Modified: Thu, 05 Nov 2026 19:23:34 GMT  
		Size: 1.2 MB (1225086 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:136e225acc40ca0a4dc76d18bb95202a094427efba7fb2aac26c2aaac6c9416b`  
		Last Modified: Thu, 05 Nov 2026 19:23:35 GMT  
		Size: 56.1 MB (56076995 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7533c3b780fd623fa7199b380208f932e25619ee2bc786e7bdffc0a4b1ee7900`  
		Last Modified: Thu, 05 Nov 2026 19:23:33 GMT  
		Size: 222.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e9110763cd965bbbd8894903d88b62876070b87a52d84856a668b795c44b2856`  
		Last Modified: Thu, 05 Nov 2026 19:23:33 GMT  
		Size: 992.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4818d2393a81f71b39471c9f2ad26457fa420a14c46d18e2621d0f0fc83709b1`  
		Last Modified: Thu, 05 Nov 2026 19:23:34 GMT  
		Size: 212.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dfa10c6957577ece7bd9f83a8f4860873d9e2abe14c9d71d3cb2f1741f3e1dc5`  
		Last Modified: Thu, 05 Nov 2026 19:23:35 GMT  
		Size: 1.3 KB (1282 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:1.13.2-alpine` - unknown; unknown

```console
$ docker pull influxdb@sha256:59b992e1460fec6c1ff85895418c443c225c7112eb52090414e3d9de62d419fc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **779.9 KB (779928 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b7a17d1446807be449e6cfd3eb649360cacb9c379e59286466f154c5b9cefee6`

```dockerfile
```

-	Layers:
	-	`sha256:bef0fe22c739283d52292cd46dce1b1b211ddf6a94376a15f83f383117f73c2e`  
		Last Modified: Thu, 05 Nov 2026 19:23:33 GMT  
		Size: 761.2 KB (761210 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fc115088d823810d3f84f08305e5d7664bcb07d3520933209c9aee57267585e1`  
		Last Modified: Thu, 05 Nov 2026 19:23:34 GMT  
		Size: 18.7 KB (18718 bytes)  
		MIME: application/vnd.in-toto+json

### `influxdb:1.13.2-alpine` - linux; arm64 variant v8

```console
$ docker pull influxdb@sha256:8c5ad70b88bb0a4f15ee96102b8af47587ba334ee091867e1b07f9b17f3b0b28
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **57.5 MB (57473425 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:519565f71767df17cd96da08ba9b85d4e7d10e61d90224ad9060833719a12eaf`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:48 GMT
ADD alpine-minirootfs-3.23.8-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:48 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 19:18:03 GMT
RUN apk add --no-cache bash ca-certificates tzdata &&     update-ca-certificates # buildkit
# Thu, 05 Nov 2026 19:18:08 GMT
ENV INFLUXDB_VERSION=1.13.2
# Thu, 05 Nov 2026 19:18:08 GMT
ENV INFLUXDB_PR=
# Thu, 05 Nov 2026 19:18:08 GMT
ENV INFLUXDB_PV=1.13.2
# Thu, 05 Nov 2026 19:18:08 GMT
RUN apk add --no-cache --virtual .build-deps curl gnupg tar &&     case "$(apk --print-arch)" in         x86_64)  ARCH=amd64 ;;         aarch64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/v${INFLUXDB_VERSION}/influxdb-${INFLUXDB_PV}_linux_${ARCH}.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/v${INFLUXDB_VERSION}/influxdb-${INFLUXDB_PV}_linux_${ARCH}.tar.gz" &&     gpg --batch --keyserver hkp://keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb-${INFLUXDB_PV}_linux_${ARCH}.tar.gz.asc"         "influxdb-${INFLUXDB_PV}_linux_${ARCH}.tar.gz" &&     tar -xvf "influxdb-${INFLUXDB_PV}_linux_${ARCH}.tar.gz"         -C /usr/bin --strip-components 1 --wildcards             'influxdb-*/influx'             'influxdb-*/influx_inspect'             'influxdb-*/influxd' &&     rm "influxdb-${INFLUXDB_PV}_linux_${ARCH}.tar.gz.asc"        "influxdb-${INFLUXDB_PV}_linux_${ARCH}.tar.gz" &&     apk del .build-deps # buildkit
# Thu, 05 Nov 2026 19:18:08 GMT
COPY influxdb.conf /etc/influxdb/influxdb.conf # buildkit
# Thu, 05 Nov 2026 19:18:08 GMT
RUN addgroup --system --gid 1500 influxdb &&     adduser --system --uid 1500 --ingroup influxdb --home /var/lib/influxdb --shell /bin/false influxdb &&     mkdir -p /var/lib/influxdb &&     mkdir -p /var/log/influxdb &&     chown influxdb:influxdb /var/lib/influxdb &&     chown influxdb:influxdb /var/log/influxdb &&     chmod 0750 /var/lib/influxdb &&     chmod 0750 /var/log/influxdb # buildkit
# Thu, 05 Nov 2026 19:18:08 GMT
EXPOSE map[8086/tcp:{}]
# Thu, 05 Nov 2026 19:18:08 GMT
VOLUME [/var/lib/influxdb]
# Thu, 05 Nov 2026 19:18:08 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Thu, 05 Nov 2026 19:18:08 GMT
COPY init-influxdb.sh /init-influxdb.sh # buildkit
# Thu, 05 Nov 2026 19:18:08 GMT
USER influxdb
# Thu, 05 Nov 2026 19:18:08 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 05 Nov 2026 19:18:08 GMT
CMD ["influxd"]
```

-	Layers:
	-	`sha256:0aeae9e5c96856ad8a51ac2a81bf4ce73766c2199992b92fd9302dd7ec7a38de`  
		Last Modified: Thu, 05 Nov 2026 18:00:56 GMT  
		Size: 4.2 MB (4190221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:96175c09c2621ebc8ab5bd8f5c3d4b35e5028a6220f8d4bc0436f8362f04366c`  
		Last Modified: Thu, 05 Nov 2026 19:18:19 GMT  
		Size: 1.3 MB (1296499 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b8e6ce688e228120156dd8643cb46ae94f9284edaebc77361e85f161e2a8c96b`  
		Last Modified: Thu, 05 Nov 2026 19:18:20 GMT  
		Size: 52.0 MB (51984002 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ecea4cfc6562c2b187a532053e876b8f55682250e2a6ceb44aafce188e47185f`  
		Last Modified: Thu, 05 Nov 2026 19:18:18 GMT  
		Size: 223.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:49f0c4726eae1cc6a3e176a7f6e2fc98cfd42d186151496e4697f7d176ae3ad1`  
		Last Modified: Thu, 05 Nov 2026 19:18:19 GMT  
		Size: 990.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b8dd61a6e87b1700ff790f4a9f5ac21487131b1ad024aa5dfb2968e92237c3f7`  
		Last Modified: Thu, 05 Nov 2026 19:18:20 GMT  
		Size: 209.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c5ec3e7d3781787a0d46dba5e34cbefd2102dccb613cef8daf90350135d8e1b9`  
		Last Modified: Thu, 05 Nov 2026 19:18:20 GMT  
		Size: 1.3 KB (1281 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:1.13.2-alpine` - unknown; unknown

```console
$ docker pull influxdb@sha256:4d2cc79d85523a672d48bce174a8f9d63690a2704a99b20d7d534ef6e237ab90
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **778.1 KB (778109 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:43ca8af0c9b94ea767661cc8d4a6f3b07092b24619f46dcecc879d18e0a27b73`

```dockerfile
```

-	Layers:
	-	`sha256:a7bbeaa9502e56db8d63823dfdae8c271abd09dcbc4a00f933c0450e5fa3e5c9`  
		Last Modified: Thu, 05 Nov 2026 19:18:19 GMT  
		Size: 759.3 KB (759281 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b4332ab4589f23b0b010fee0fcee8e2d3e18c1b047fa39d3f74e8bcb6f905652`  
		Last Modified: Thu, 05 Nov 2026 19:18:19 GMT  
		Size: 18.8 KB (18828 bytes)  
		MIME: application/vnd.in-toto+json

## `influxdb:1.13.2-data`

```console
$ docker pull influxdb@sha256:1a653ec2e48c6f70eb3d11c3bb583dee8be9a2ae7732e7450d24039416552ffe
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `influxdb:1.13.2-data` - linux; amd64

```console
$ docker pull influxdb@sha256:45e73be15e03ef552d3735381cf8ecc660d191784f36e6d14c7a156abe200f89
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **126.8 MB (126750702 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:18d9daf40a0d3558d938e1c99401ddf660becedefaee12ce821a7d62c8b511cd`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:40:42 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:33:02 GMT
ENV INFLUXDB_VERSION=1.13.2-c1.13.2
# Sat, 19 Dec 2026 03:33:02 GMT
ENV INFLUXDB_PR=
# Sat, 19 Dec 2026 03:33:02 GMT
ENV INFLUXDB_PV=1.13.2-c1.13.2
# Sat, 19 Dec 2026 03:33:02 GMT
RUN curl -fsSLO "https://dl.influxdata.com/enterprise/releases/influxdb-data_${INFLUXDB_PV}_amd64.deb.asc"          -fsSLO "https://dl.influxdata.com/enterprise/releases/influxdb-data_${INFLUXDB_PV}_amd64.deb" &&     gpg --batch --keyserver hkp://keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb-data_${INFLUXDB_PV}_amd64.deb.asc"         "influxdb-data_${INFLUXDB_PV}_amd64.deb" &&     export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         "/influxdb-data_${INFLUXDB_PV}_amd64.deb" &&     rm -r "influxdb-data_${INFLUXDB_PV}_amd64.deb.asc"           "influxdb-data_${INFLUXDB_PV}_amd64.deb"           /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:33:02 GMT
COPY influxdb.conf /etc/influxdb/influxdb.conf # buildkit
# Sat, 19 Dec 2026 03:33:02 GMT
EXPOSE map[8086/tcp:{}]
# Sat, 19 Dec 2026 03:33:02 GMT
VOLUME [/var/lib/influxdb]
# Sat, 19 Dec 2026 03:33:02 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Sat, 19 Dec 2026 03:33:02 GMT
COPY init-influxdb.sh /init-influxdb.sh # buildkit
# Sat, 19 Dec 2026 03:33:02 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 19 Dec 2026 03:33:02 GMT
CMD ["influxd"]
```

-	Layers:
	-	`sha256:7a0f09ed50fc45b7720dfd8e71b473402e44de0efabdc9f035e153a488a19033`  
		Last Modified: Sat, 19 Dec 2026 01:15:57 GMT  
		Size: 48.5 MB (48533776 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:947a1ddac05962828b377dd99187238e77dba9c240bdc36c788f0b9d61ad614d`  
		Last Modified: Sat, 19 Dec 2026 02:40:51 GMT  
		Size: 23.9 MB (23873314 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6e15e1f926c65ca764b7af495db911b9519d2b09d19b1c91026caa6e6e53d57e`  
		Last Modified: Sat, 19 Dec 2026 03:33:20 GMT  
		Size: 54.3 MB (54341838 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c22562caeb99ffa638f67b5cd41e19605e2b6f1ace4ff1f6fcfdd6f19366fb49`  
		Last Modified: Sat, 19 Dec 2026 03:33:18 GMT  
		Size: 242.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:940a806a84c1b1dbfb356c45f714f9de2b51a0ebfb598fd7102e264c25ce0c60`  
		Last Modified: Sat, 19 Dec 2026 03:33:18 GMT  
		Size: 251.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bfb6bcc521b1fd6b20858eee9c40ea283046845f292aea7ef7ae8d7c051589dc`  
		Last Modified: Sat, 19 Dec 2026 03:33:18 GMT  
		Size: 1.3 KB (1281 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:1.13.2-data` - unknown; unknown

```console
$ docker pull influxdb@sha256:80a3e75b6ea7eccca3a46a13380d3926a3e802706b474af024625ee041f867ca
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5165778 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d23e117e80261fea167477a168fb3b7ab3e1c5521403824aa606fe8e1fb03c63`

```dockerfile
```

-	Layers:
	-	`sha256:d93433dba30fd591e6695c31f27b854df9c73a6bbbbfba01e5df4e6b7ab89c83`  
		Last Modified: Sat, 19 Dec 2026 03:33:18 GMT  
		Size: 5.2 MB (5151922 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f49bb1720f43274dcd7c9fb579015ec42ddb4563243dc0bd62d783f3ddaba193`  
		Last Modified: Sat, 19 Dec 2026 03:33:18 GMT  
		Size: 13.9 KB (13856 bytes)  
		MIME: application/vnd.in-toto+json

## `influxdb:1.13.2-data-alpine`

```console
$ docker pull influxdb@sha256:9454055f264be4a97d90e8c27b5035c294841af6527e7294553bbe60d91cb922
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `influxdb:1.13.2-data-alpine` - linux; amd64

```console
$ docker pull influxdb@sha256:5d635d169f3ab10557bf28bbef0c6d43ac9840f63154df31a915cf9de0bded17
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **62.3 MB (62262620 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:84b03aaf776b1cfc326f4a778b252012a5530b3150b480f5032cfc3d7a52ac47`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:51 GMT
ADD alpine-minirootfs-3.23.8-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:51 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 19:23:22 GMT
RUN apk add --no-cache tzdata bash ca-certificates &&     update-ca-certificates # buildkit
# Thu, 05 Nov 2026 19:23:29 GMT
ENV INFLUXDB_VERSION=1.13.2-c1.13.2
# Thu, 05 Nov 2026 19:23:29 GMT
ENV INFLUXDB_PR=
# Thu, 05 Nov 2026 19:23:29 GMT
ENV INFLUXDB_PV=1.13.2-c1.13.2
# Thu, 05 Nov 2026 19:23:29 GMT
RUN apk add --no-cache --virtual .build-deps curl gnupg tar &&     curl -fsSLO "https://dl.influxdata.com/enterprise/releases/influxdb-data-${INFLUXDB_PV}_linux_amd64.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/enterprise/releases/influxdb-data-${INFLUXDB_PV}_linux_amd64.tar.gz" &&     gpg --batch --keyserver hkp://keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb-data-${INFLUXDB_PV}_linux_amd64.tar.gz.asc"         "influxdb-data-${INFLUXDB_PV}_linux_amd64.tar.gz" &&     tar -xvf "influxdb-data-${INFLUXDB_PV}_linux_amd64.tar.gz"         -C /usr/bin --strip-components 1 --wildcards             'influxdb-*/influx'             'influxdb-*/influx_inspect'             'influxdb-*/influxd' &&     rm "influxdb-data-${INFLUXDB_PV}_linux_amd64.tar.gz.asc"        "influxdb-data-${INFLUXDB_PV}_linux_amd64.tar.gz" &&     apk del .build-deps # buildkit
# Thu, 05 Nov 2026 19:23:29 GMT
COPY influxdb.conf /etc/influxdb/influxdb.conf # buildkit
# Thu, 05 Nov 2026 19:23:29 GMT
EXPOSE map[8086/tcp:{}]
# Thu, 05 Nov 2026 19:23:29 GMT
VOLUME [/var/lib/influxdb]
# Thu, 05 Nov 2026 19:23:29 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Thu, 05 Nov 2026 19:23:29 GMT
COPY init-influxdb.sh /init-influxdb.sh # buildkit
# Thu, 05 Nov 2026 19:23:29 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 05 Nov 2026 19:23:29 GMT
CMD ["influxd"]
```

-	Layers:
	-	`sha256:74c614fb2c68574f50c582dcc9c18c46618bd6ff2019768190aacfb861ce51d2`  
		Last Modified: Thu, 05 Nov 2026 18:00:58 GMT  
		Size: 3.9 MB (3852589 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a1a8ecea5a5df485465449955a829ad9d0b825a10aba635a594725c98c1f9b47`  
		Last Modified: Thu, 05 Nov 2026 19:23:41 GMT  
		Size: 1.2 MB (1225084 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0a83f5f682c2450994d3a91b64ea9050fcd5c2625b9bb06096f264da82ba9e82`  
		Last Modified: Thu, 05 Nov 2026 19:23:43 GMT  
		Size: 57.2 MB (57183175 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a32708025a66c60ff73ef86df4c4154059bf53c77709fa118416f2dbf7d59d8a`  
		Last Modified: Thu, 05 Nov 2026 19:23:41 GMT  
		Size: 240.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1fa8b1da18b388218e6868ee34ab0ba16e7794bd0b5d191cca4fc3b790a0b135`  
		Last Modified: Thu, 05 Nov 2026 19:23:41 GMT  
		Size: 251.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:45eb0bfeac154d9d9da82a91d1367654bb3669aef53f1071f577e700b74b13d9`  
		Last Modified: Thu, 05 Nov 2026 19:23:42 GMT  
		Size: 1.3 KB (1281 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:1.13.2-data-alpine` - unknown; unknown

```console
$ docker pull influxdb@sha256:bfe61caa7f6549e76bf6d952cd0189ffdb0121fb299def4d7f315e738e3cbc3f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **792.8 KB (792775 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:689b851b8c6f5064745031c50299553d9263bf42920e59256f7058fea6ef2fdf`

```dockerfile
```

-	Layers:
	-	`sha256:a147202085d6a8649d3c32d4d844ea2aac655c8dea0ca87d46ce61da527cab79`  
		Last Modified: Thu, 05 Nov 2026 19:23:41 GMT  
		Size: 777.6 KB (777557 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ca55fa28c4b981b906be6b4fdfc28b30f8aba60dc581447a7c25dd68d4247a9e`  
		Last Modified: Thu, 05 Nov 2026 19:23:41 GMT  
		Size: 15.2 KB (15218 bytes)  
		MIME: application/vnd.in-toto+json

## `influxdb:1.13.2-meta`

```console
$ docker pull influxdb@sha256:0432618baaa9fbb80166369e982a4cc0c6c17f0a1cb5d1c0873145bb0a7b55c7
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `influxdb:1.13.2-meta` - linux; amd64

```console
$ docker pull influxdb@sha256:ef2506e788f9b50b4b234fab75b226e7e61f0dcc1014a9ae82b2d250493a9465
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **96.1 MB (96149824 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bab0f7cda93e86d8a68becabed0617ae82a543efb473a016bb10e800c8d80633`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd-meta"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:40:42 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:32:57 GMT
ENV INFLUXDB_VERSION=1.13.2-c1.13.2
# Sat, 19 Dec 2026 03:32:57 GMT
ENV INFLUXDB_PR=
# Sat, 19 Dec 2026 03:32:57 GMT
ENV INFLUXDB_PV=1.13.2-c1.13.2
# Sat, 19 Dec 2026 03:32:57 GMT
RUN curl -fsSLO "https://dl.influxdata.com/enterprise/releases/influxdb-meta_${INFLUXDB_PV}_amd64.deb.asc"          -fsSLO "https://dl.influxdata.com/enterprise/releases/influxdb-meta_${INFLUXDB_PV}_amd64.deb" &&     gpg --batch --keyserver hkp://keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb-meta_${INFLUXDB_PV}_amd64.deb.asc"         "influxdb-meta_${INFLUXDB_PV}_amd64.deb" &&     export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         "/influxdb-meta_${INFLUXDB_PV}_amd64.deb" &&     rm -r "influxdb-meta_${INFLUXDB_PV}_amd64.deb.asc"           "influxdb-meta_${INFLUXDB_PV}_amd64.deb"           /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:32:57 GMT
COPY influxdb-meta.conf /etc/influxdb/influxdb-meta.conf # buildkit
# Sat, 19 Dec 2026 03:32:57 GMT
EXPOSE map[8091/tcp:{}]
# Sat, 19 Dec 2026 03:32:57 GMT
VOLUME [/var/lib/influxdb]
# Sat, 19 Dec 2026 03:32:57 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Sat, 19 Dec 2026 03:32:57 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 19 Dec 2026 03:32:57 GMT
CMD ["influxd-meta"]
```

-	Layers:
	-	`sha256:7a0f09ed50fc45b7720dfd8e71b473402e44de0efabdc9f035e153a488a19033`  
		Last Modified: Sat, 19 Dec 2026 01:15:57 GMT  
		Size: 48.5 MB (48533776 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:947a1ddac05962828b377dd99187238e77dba9c240bdc36c788f0b9d61ad614d`  
		Last Modified: Sat, 19 Dec 2026 02:40:51 GMT  
		Size: 23.9 MB (23873314 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f792ad6967239966d57e8bb65ea6ca28ced950e9459c1397bf9afcd73d34c5c2`  
		Last Modified: Sat, 19 Dec 2026 03:33:08 GMT  
		Size: 23.7 MB (23742168 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dfaf670a7d6f3c4704f95f79f582dd6b06bc869933ce2e698032acb470a0856a`  
		Last Modified: Sat, 19 Dec 2026 03:33:07 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d66f57e43e4898bb9b61826c649519d26ddcafa462e4d39a0df23791ef74b573`  
		Last Modified: Sat, 19 Dec 2026 03:33:07 GMT  
		Size: 371.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:1.13.2-meta` - unknown; unknown

```console
$ docker pull influxdb@sha256:20609a17a060e66279cd9f38994f31fd80f55b30823fc0bb8445cf0004b78caf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.8 MB (4836971 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2354fd6ce9c52689dc7a85a400f0ade4716e9b520e5a6c67a3499f06f53d45b1`

```dockerfile
```

-	Layers:
	-	`sha256:61c5848e0a920baa487c6d8f7d2f72bcb5009eb6db160f943572aa2c103a835a`  
		Last Modified: Sat, 19 Dec 2026 03:33:07 GMT  
		Size: 4.8 MB (4824605 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8133b94655685b3142006e4bdccf9db391435cd1240afd9003ccec33edd74ae6`  
		Last Modified: Sat, 19 Dec 2026 03:33:07 GMT  
		Size: 12.4 KB (12366 bytes)  
		MIME: application/vnd.in-toto+json

## `influxdb:1.13.2-meta-alpine`

```console
$ docker pull influxdb@sha256:f29dbc40d9956b3f59f12fe3ef86da1d2722271c64a048badc74c3624c87efb8
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `influxdb:1.13.2-meta-alpine` - linux; amd64

```console
$ docker pull influxdb@sha256:e760f38d484de796f531bf4693ef6917b8640ab501f536cb6016a7c9c33feab2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **31.7 MB (31669636 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0f063b1d9b76f5feb2e550614b615f796b203237a3378ea6bfe567efe5fdbfe5`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd-meta"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:51 GMT
ADD alpine-minirootfs-3.23.8-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:51 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 19:23:42 GMT
RUN apk add --no-cache tzdata bash ca-certificates &&     update-ca-certificates # buildkit
# Thu, 05 Nov 2026 19:23:46 GMT
ENV INFLUXDB_VERSION=1.13.2-c1.13.2
# Thu, 05 Nov 2026 19:23:46 GMT
ENV INFLUXDB_PR=
# Thu, 05 Nov 2026 19:23:46 GMT
ENV INFLUXDB_PV=1.13.2-c1.13.2
# Thu, 05 Nov 2026 19:23:46 GMT
RUN apk add --no-cache --virtual .build-deps curl gnupg tar &&     curl -fsSLO "https://dl.influxdata.com/enterprise/releases/influxdb-meta-${INFLUXDB_PV}_linux_amd64.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/enterprise/releases/influxdb-meta-${INFLUXDB_PV}_linux_amd64.tar.gz" &&     gpg --batch --keyserver hkp://keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb-meta-${INFLUXDB_PV}_linux_amd64.tar.gz.asc"         "influxdb-meta-${INFLUXDB_PV}_linux_amd64.tar.gz" &&     tar -xvf "influxdb-meta-${INFLUXDB_PV}_linux_amd64.tar.gz"         -C /usr/bin --strip-components 1 --wildcards             'influxdb-*/influxd-ctl'             'influxdb-*/influxd-meta' &&     rm "influxdb-meta-${INFLUXDB_PV}_linux_amd64.tar.gz.asc"        "influxdb-meta-${INFLUXDB_PV}_linux_amd64.tar.gz" &&     apk del .build-deps # buildkit
# Thu, 05 Nov 2026 19:23:46 GMT
COPY influxdb-meta.conf /etc/influxdb/influxdb-meta.conf # buildkit
# Thu, 05 Nov 2026 19:23:46 GMT
EXPOSE map[8091/tcp:{}]
# Thu, 05 Nov 2026 19:23:46 GMT
VOLUME [/var/lib/influxdb]
# Thu, 05 Nov 2026 19:23:46 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Thu, 05 Nov 2026 19:23:46 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 05 Nov 2026 19:23:46 GMT
CMD ["influxd-meta"]
```

-	Layers:
	-	`sha256:74c614fb2c68574f50c582dcc9c18c46618bd6ff2019768190aacfb861ce51d2`  
		Last Modified: Thu, 05 Nov 2026 18:00:58 GMT  
		Size: 3.9 MB (3852589 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48e64623bc14fc0face5f7ec48322a0d0d850031103931d97370f917cee8c002`  
		Last Modified: Thu, 05 Nov 2026 19:23:54 GMT  
		Size: 1.2 MB (1225093 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ee8b54d28f29b0b3b92e73a993abf4cbe27f362377003720ebb15ee0d43e282`  
		Last Modified: Thu, 05 Nov 2026 19:23:54 GMT  
		Size: 26.6 MB (26591388 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:654d4a596451e2820db9a71d9dc92b59de641360c2d52dbd9811f6d3588dbe77`  
		Last Modified: Thu, 05 Nov 2026 19:23:53 GMT  
		Size: 194.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:062f34c3739673d949e3fc8fcfe73d0e78d96b23de2df19195139d342efcecee`  
		Last Modified: Thu, 05 Nov 2026 19:23:54 GMT  
		Size: 372.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:1.13.2-meta-alpine` - unknown; unknown

```console
$ docker pull influxdb@sha256:46a5e45c4098217fc8ff26a006c1bcdf09d078f2e3d3365aa6e99e5c710267a5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **684.0 KB (684002 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e28c918b97c1fa743d4c79f09084de43cc888689a2a8f6942d1fb8cce95d163a`

```dockerfile
```

-	Layers:
	-	`sha256:87b5e0b3972e3683aec2d5b4bd2c5bacc9aac50af16e0fa54283593192aa1375`  
		Last Modified: Thu, 05 Nov 2026 19:23:54 GMT  
		Size: 670.4 KB (670383 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f1d4fcef03cdcaaf6527708fad6c4cf9485769322e5127b15f58f2bf3b0909c7`  
		Last Modified: Thu, 05 Nov 2026 19:23:54 GMT  
		Size: 13.6 KB (13619 bytes)  
		MIME: application/vnd.in-toto+json

## `influxdb:2`

```console
$ docker pull influxdb@sha256:31744e294887be53884d2f1dc4b933d652c6be0517f3334171ca3be2d945b065
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `influxdb:2` - linux; amd64

```console
$ docker pull influxdb@sha256:0c5c7d24cbf62dc9240077eacce29903b409f0d36a22c8913d513436b112dd0d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **112.8 MB (112795732 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cc93ec49a64c7efed0044974ae508bfd835712d95b52ec4bb9f8224e7a692aea`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:42:07 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update -y &&     apt-get install -y --no-install-recommends       ca-certificates       curl       gnupg       util-linux &&     apt-get clean &&     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:42:07 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     curl -fL "https://github.com/TomWright/dasel/releases/download/v3.4.1/dasel_linux_${arch}.gz" | gzip -d > /usr/local/bin/dasel &&     case ${arch} in       amd64) echo '3c947a8dcd88856a32c172081db091c38059394fb57a15fa43871f6d046427e1  /usr/local/bin/dasel' ;;       arm64) echo 'a128c5554c53e6e4af880700adba1d212ce651db208da1592fb1cae0e959cbc6  /usr/local/bin/dasel' ;;     esac | sha256sum -c - &&     chmod +x /usr/local/bin/dasel &&     dasel version # buildkit
# Sat, 19 Dec 2026 02:42:07 GMT
RUN groupadd -r influxdb --gid=1000 &&     useradd -r -g influxdb --uid=1000 --create-home --home-dir=/home/influxdb --shell=/bin/bash influxdb # buildkit
# Sat, 19 Dec 2026 02:42:11 GMT
ENV INFLUXDB_VERSION=2.10.3
# Sat, 19 Dec 2026 02:42:11 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys       24C975CBA61A024EE1B631787C3D57159FC2F927 &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz"          -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc" &&     gpg --batch --verify "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc"                          "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz" &&     tar xzf "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz" &&     cp "influxdb2-${INFLUXDB_VERSION}/influxd" /usr/local/bin/influxd &&     rm -rf "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz"            "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc"            "influxdb2-${INFLUXDB_VERSION}" &&     influxd version # buildkit
# Sat, 19 Dec 2026 02:42:11 GMT
ENV INFLUX_CLI_VERSION=2.9.1
# Sat, 19 Dec 2026 02:42:12 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys       24C975CBA61A024EE1B631787C3D57159FC2F927 &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz"          -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc" &&     gpg --batch --verify "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc"                          "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz" &&     tar xzf "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz" -C /usr/local/bin ./influx &&     rm -rf "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz"            "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc" &&     influx version # buildkit
# Sat, 19 Dec 2026 02:42:12 GMT
RUN mkdir /docker-entrypoint-initdb.d &&     mkdir -p /var/lib/influxdb2 &&     chown -R influxdb:influxdb /var/lib/influxdb2 &&     mkdir -p /etc/influxdb2 &&     chown -R influxdb:influxdb /etc/influxdb2 # buildkit
# Sat, 19 Dec 2026 02:42:12 GMT
VOLUME [/var/lib/influxdb2 /etc/influxdb2]
# Sat, 19 Dec 2026 02:42:12 GMT
COPY default-config.yml /etc/defaults/influxdb2/config.yml # buildkit
# Sat, 19 Dec 2026 02:42:12 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Sat, 19 Dec 2026 02:42:12 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 19 Dec 2026 02:42:12 GMT
CMD ["influxd"]
# Sat, 19 Dec 2026 02:42:12 GMT
EXPOSE map[8086/tcp:{}]
# Sat, 19 Dec 2026 02:42:12 GMT
ENV INFLUX_CONFIGS_PATH=/etc/influxdb2/influx-configs
# Sat, 19 Dec 2026 02:42:12 GMT
ENV INFLUXD_INIT_PORT=9999
# Sat, 19 Dec 2026 02:42:12 GMT
ENV INFLUXD_INIT_PING_ATTEMPTS=600
# Sat, 19 Dec 2026 02:42:12 GMT
ENV DOCKER_INFLUXDB_INIT_CLI_CONFIG_NAME=default
```

-	Layers:
	-	`sha256:4f533ded413922a274cb1da49863b31e97ccade8007d1238b7644a7534bc3200`  
		Last Modified: Sat, 19 Dec 2026 01:16:14 GMT  
		Size: 28.3 MB (28253783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:889268a8e8d7ad32482cfc1486b05432a8fa5bd641b35aa17d4ee1f1edffee9e`  
		Last Modified: Sat, 19 Dec 2026 02:42:24 GMT  
		Size: 9.6 MB (9624816 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:92a8872dd1bfea1b1b65505547da9b17220145618eaf2774e150a4718182af95`  
		Last Modified: Sat, 19 Dec 2026 02:42:23 GMT  
		Size: 3.8 MB (3822782 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7993f5231bf59a0d43373d96d3bca6a2300e787607d211231deacb0224899613`  
		Last Modified: Sat, 19 Dec 2026 02:42:22 GMT  
		Size: 3.2 KB (3229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5ad85aade8912b81d7ff8ab82da6799a77b8efd18d459ca041bd19ae32adfd18`  
		Last Modified: Sat, 19 Dec 2026 02:42:25 GMT  
		Size: 57.6 MB (57607027 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8924e85f2616bbe864e7dee07f8d90bf7448eae1bcc9bf5618b1bf3143ab5c5`  
		Last Modified: Sat, 19 Dec 2026 02:42:24 GMT  
		Size: 13.5 MB (13476851 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6caceeb7a29a40d97961571b60918bd9332ebb3ce8cb42c1022592a8f5df344e`  
		Last Modified: Sat, 19 Dec 2026 02:42:25 GMT  
		Size: 209.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d05b2f1fc1bb4ac99b6e51441b70f32a4fa079c6dafa01f71a909194ce9545b8`  
		Last Modified: Sat, 19 Dec 2026 02:42:25 GMT  
		Size: 234.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c5edf4e6f0c089d7a0bf5f2b205e144bb1a28d690be59b17ccafd704af54b868`  
		Last Modified: Sat, 19 Dec 2026 02:42:25 GMT  
		Size: 6.8 KB (6801 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:2` - unknown; unknown

```console
$ docker pull influxdb@sha256:a0bad6d73e1f8eeab532b47626246fa97486c1309f66ce4bf741c5a06c2e7aea
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.3 MB (3338315 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7b390cb677a96554bf772d5be3450a6f531edda5313176d6455f1c95a30b75d0`

```dockerfile
```

-	Layers:
	-	`sha256:63be4d5750ae0ff9fd8b41eb1773c480fd5a6ea70ea07934e3b86787a80d85a5`  
		Last Modified: Sat, 19 Dec 2026 02:42:23 GMT  
		Size: 3.3 MB (3309691 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:28f8bef4e90b0c04fc16b8d89ef47cdb139e7a84f6d0c9f0d0b9b00fdfbf8a2f`  
		Last Modified: Sat, 19 Dec 2026 02:42:23 GMT  
		Size: 28.6 KB (28624 bytes)  
		MIME: application/vnd.in-toto+json

### `influxdb:2` - linux; arm64 variant v8

```console
$ docker pull influxdb@sha256:86edd5802ed6e84712ccc38b947e190399dd21369023d5276c1b710c66eabd98
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **108.1 MB (108129049 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3e320bad7f971ec6e2bc1bc1954a3e4288a244aac093819b804b04fce5c50683`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:46:25 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update -y &&     apt-get install -y --no-install-recommends       ca-certificates       curl       gnupg       util-linux &&     apt-get clean &&     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:46:26 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     curl -fL "https://github.com/TomWright/dasel/releases/download/v3.4.1/dasel_linux_${arch}.gz" | gzip -d > /usr/local/bin/dasel &&     case ${arch} in       amd64) echo '3c947a8dcd88856a32c172081db091c38059394fb57a15fa43871f6d046427e1  /usr/local/bin/dasel' ;;       arm64) echo 'a128c5554c53e6e4af880700adba1d212ce651db208da1592fb1cae0e959cbc6  /usr/local/bin/dasel' ;;     esac | sha256sum -c - &&     chmod +x /usr/local/bin/dasel &&     dasel version # buildkit
# Sat, 19 Dec 2026 02:46:26 GMT
RUN groupadd -r influxdb --gid=1000 &&     useradd -r -g influxdb --uid=1000 --create-home --home-dir=/home/influxdb --shell=/bin/bash influxdb # buildkit
# Sat, 19 Dec 2026 02:46:29 GMT
ENV INFLUXDB_VERSION=2.10.3
# Sat, 19 Dec 2026 02:46:29 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys       24C975CBA61A024EE1B631787C3D57159FC2F927 &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz"          -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc" &&     gpg --batch --verify "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc"                          "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz" &&     tar xzf "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz" &&     cp "influxdb2-${INFLUXDB_VERSION}/influxd" /usr/local/bin/influxd &&     rm -rf "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz"            "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc"            "influxdb2-${INFLUXDB_VERSION}" &&     influxd version # buildkit
# Sat, 19 Dec 2026 02:46:29 GMT
ENV INFLUX_CLI_VERSION=2.9.1
# Sat, 19 Dec 2026 02:46:31 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys       24C975CBA61A024EE1B631787C3D57159FC2F927 &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz"          -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc" &&     gpg --batch --verify "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc"                          "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz" &&     tar xzf "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz" -C /usr/local/bin ./influx &&     rm -rf "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz"            "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc" &&     influx version # buildkit
# Sat, 19 Dec 2026 02:46:31 GMT
RUN mkdir /docker-entrypoint-initdb.d &&     mkdir -p /var/lib/influxdb2 &&     chown -R influxdb:influxdb /var/lib/influxdb2 &&     mkdir -p /etc/influxdb2 &&     chown -R influxdb:influxdb /etc/influxdb2 # buildkit
# Sat, 19 Dec 2026 02:46:31 GMT
VOLUME [/var/lib/influxdb2 /etc/influxdb2]
# Sat, 19 Dec 2026 02:46:31 GMT
COPY default-config.yml /etc/defaults/influxdb2/config.yml # buildkit
# Sat, 19 Dec 2026 02:46:31 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Sat, 19 Dec 2026 02:46:31 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 19 Dec 2026 02:46:31 GMT
CMD ["influxd"]
# Sat, 19 Dec 2026 02:46:31 GMT
EXPOSE map[8086/tcp:{}]
# Sat, 19 Dec 2026 02:46:31 GMT
ENV INFLUX_CONFIGS_PATH=/etc/influxdb2/influx-configs
# Sat, 19 Dec 2026 02:46:31 GMT
ENV INFLUXD_INIT_PORT=9999
# Sat, 19 Dec 2026 02:46:31 GMT
ENV INFLUXD_INIT_PING_ATTEMPTS=600
# Sat, 19 Dec 2026 02:46:31 GMT
ENV DOCKER_INFLUXDB_INIT_CLI_CONFIG_NAME=default
```

-	Layers:
	-	`sha256:e8aec582d9747d2837a39db4c7b4a443b1e28562159b1ad600f6237f25b83900`  
		Last Modified: Sat, 19 Dec 2026 01:15:56 GMT  
		Size: 28.2 MB (28154115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f8f31ae2d1aaf3ee4ebdde35acad143e21b39ba4e9c8bb048eac4f51be1e0e47`  
		Last Modified: Sat, 19 Dec 2026 02:46:44 GMT  
		Size: 9.4 MB (9448995 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd0a1cd54d84342ae1bb3b6b8b1be04395b1d6c9d0d8c38ab4e96b2d1f61ce98`  
		Last Modified: Sat, 19 Dec 2026 02:46:43 GMT  
		Size: 3.5 MB (3459176 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee8816544af9df3b67489b08aaf5855f02031e039b6b9ab6fbbaedb6a918c915`  
		Last Modified: Sat, 19 Dec 2026 02:46:42 GMT  
		Size: 3.2 KB (3227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d57c4553b80fc5370358e8756cab5ea06259236573d938bb5326a0db9d99b256`  
		Last Modified: Sat, 19 Dec 2026 02:46:51 GMT  
		Size: 54.7 MB (54675413 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7998d3b9236d0197ed55b390862e4d973d1bce195e3bda58e2f1995b4c468d90`  
		Last Modified: Sat, 19 Dec 2026 02:46:48 GMT  
		Size: 12.4 MB (12380881 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b0be662cc609acd64c8efb09f634405fd72e7ad57606633dac0be9ca6768687`  
		Last Modified: Sat, 19 Dec 2026 02:46:46 GMT  
		Size: 208.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61aa49f136b2e9591acfabf68537e175ee73ead97d641a9737313e7f8012b32b`  
		Last Modified: Sat, 19 Dec 2026 02:46:47 GMT  
		Size: 234.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:30291cd7973464422acd57bf60919cc30374772cccde43927d19d3ad8ba2fc4e`  
		Last Modified: Sat, 19 Dec 2026 02:46:48 GMT  
		Size: 6.8 KB (6800 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:2` - unknown; unknown

```console
$ docker pull influxdb@sha256:fc1eaa0b29d7a98de9e47173a97bd0dc6da2acdcee8c073b951f0769b5dedf88
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.3 MB (3336888 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:901b9bb8d0de6886ab19fa4b1efca0d1f0ffa3c42c08c32ffff0289782efdeab`

```dockerfile
```

-	Layers:
	-	`sha256:77534171e4e56f474fab3a1a4d30dc1553a62e5a7f3062abedd3112fc1ae6032`  
		Last Modified: Sat, 19 Dec 2026 02:46:43 GMT  
		Size: 3.3 MB (3308085 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b642cebf242c144c7e5269bc41e2625a142de739417cacb4f89589f22cfaf06c`  
		Last Modified: Sat, 19 Dec 2026 02:46:42 GMT  
		Size: 28.8 KB (28803 bytes)  
		MIME: application/vnd.in-toto+json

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

## `influxdb:2.10`

```console
$ docker pull influxdb@sha256:31744e294887be53884d2f1dc4b933d652c6be0517f3334171ca3be2d945b065
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `influxdb:2.10` - linux; amd64

```console
$ docker pull influxdb@sha256:0c5c7d24cbf62dc9240077eacce29903b409f0d36a22c8913d513436b112dd0d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **112.8 MB (112795732 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cc93ec49a64c7efed0044974ae508bfd835712d95b52ec4bb9f8224e7a692aea`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:42:07 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update -y &&     apt-get install -y --no-install-recommends       ca-certificates       curl       gnupg       util-linux &&     apt-get clean &&     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:42:07 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     curl -fL "https://github.com/TomWright/dasel/releases/download/v3.4.1/dasel_linux_${arch}.gz" | gzip -d > /usr/local/bin/dasel &&     case ${arch} in       amd64) echo '3c947a8dcd88856a32c172081db091c38059394fb57a15fa43871f6d046427e1  /usr/local/bin/dasel' ;;       arm64) echo 'a128c5554c53e6e4af880700adba1d212ce651db208da1592fb1cae0e959cbc6  /usr/local/bin/dasel' ;;     esac | sha256sum -c - &&     chmod +x /usr/local/bin/dasel &&     dasel version # buildkit
# Sat, 19 Dec 2026 02:42:07 GMT
RUN groupadd -r influxdb --gid=1000 &&     useradd -r -g influxdb --uid=1000 --create-home --home-dir=/home/influxdb --shell=/bin/bash influxdb # buildkit
# Sat, 19 Dec 2026 02:42:11 GMT
ENV INFLUXDB_VERSION=2.10.3
# Sat, 19 Dec 2026 02:42:11 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys       24C975CBA61A024EE1B631787C3D57159FC2F927 &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz"          -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc" &&     gpg --batch --verify "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc"                          "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz" &&     tar xzf "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz" &&     cp "influxdb2-${INFLUXDB_VERSION}/influxd" /usr/local/bin/influxd &&     rm -rf "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz"            "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc"            "influxdb2-${INFLUXDB_VERSION}" &&     influxd version # buildkit
# Sat, 19 Dec 2026 02:42:11 GMT
ENV INFLUX_CLI_VERSION=2.9.1
# Sat, 19 Dec 2026 02:42:12 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys       24C975CBA61A024EE1B631787C3D57159FC2F927 &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz"          -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc" &&     gpg --batch --verify "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc"                          "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz" &&     tar xzf "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz" -C /usr/local/bin ./influx &&     rm -rf "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz"            "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc" &&     influx version # buildkit
# Sat, 19 Dec 2026 02:42:12 GMT
RUN mkdir /docker-entrypoint-initdb.d &&     mkdir -p /var/lib/influxdb2 &&     chown -R influxdb:influxdb /var/lib/influxdb2 &&     mkdir -p /etc/influxdb2 &&     chown -R influxdb:influxdb /etc/influxdb2 # buildkit
# Sat, 19 Dec 2026 02:42:12 GMT
VOLUME [/var/lib/influxdb2 /etc/influxdb2]
# Sat, 19 Dec 2026 02:42:12 GMT
COPY default-config.yml /etc/defaults/influxdb2/config.yml # buildkit
# Sat, 19 Dec 2026 02:42:12 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Sat, 19 Dec 2026 02:42:12 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 19 Dec 2026 02:42:12 GMT
CMD ["influxd"]
# Sat, 19 Dec 2026 02:42:12 GMT
EXPOSE map[8086/tcp:{}]
# Sat, 19 Dec 2026 02:42:12 GMT
ENV INFLUX_CONFIGS_PATH=/etc/influxdb2/influx-configs
# Sat, 19 Dec 2026 02:42:12 GMT
ENV INFLUXD_INIT_PORT=9999
# Sat, 19 Dec 2026 02:42:12 GMT
ENV INFLUXD_INIT_PING_ATTEMPTS=600
# Sat, 19 Dec 2026 02:42:12 GMT
ENV DOCKER_INFLUXDB_INIT_CLI_CONFIG_NAME=default
```

-	Layers:
	-	`sha256:4f533ded413922a274cb1da49863b31e97ccade8007d1238b7644a7534bc3200`  
		Last Modified: Sat, 19 Dec 2026 01:16:14 GMT  
		Size: 28.3 MB (28253783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:889268a8e8d7ad32482cfc1486b05432a8fa5bd641b35aa17d4ee1f1edffee9e`  
		Last Modified: Sat, 19 Dec 2026 02:42:24 GMT  
		Size: 9.6 MB (9624816 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:92a8872dd1bfea1b1b65505547da9b17220145618eaf2774e150a4718182af95`  
		Last Modified: Sat, 19 Dec 2026 02:42:23 GMT  
		Size: 3.8 MB (3822782 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7993f5231bf59a0d43373d96d3bca6a2300e787607d211231deacb0224899613`  
		Last Modified: Sat, 19 Dec 2026 02:42:22 GMT  
		Size: 3.2 KB (3229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5ad85aade8912b81d7ff8ab82da6799a77b8efd18d459ca041bd19ae32adfd18`  
		Last Modified: Sat, 19 Dec 2026 02:42:25 GMT  
		Size: 57.6 MB (57607027 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8924e85f2616bbe864e7dee07f8d90bf7448eae1bcc9bf5618b1bf3143ab5c5`  
		Last Modified: Sat, 19 Dec 2026 02:42:24 GMT  
		Size: 13.5 MB (13476851 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6caceeb7a29a40d97961571b60918bd9332ebb3ce8cb42c1022592a8f5df344e`  
		Last Modified: Sat, 19 Dec 2026 02:42:25 GMT  
		Size: 209.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d05b2f1fc1bb4ac99b6e51441b70f32a4fa079c6dafa01f71a909194ce9545b8`  
		Last Modified: Sat, 19 Dec 2026 02:42:25 GMT  
		Size: 234.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c5edf4e6f0c089d7a0bf5f2b205e144bb1a28d690be59b17ccafd704af54b868`  
		Last Modified: Sat, 19 Dec 2026 02:42:25 GMT  
		Size: 6.8 KB (6801 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:2.10` - unknown; unknown

```console
$ docker pull influxdb@sha256:a0bad6d73e1f8eeab532b47626246fa97486c1309f66ce4bf741c5a06c2e7aea
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.3 MB (3338315 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7b390cb677a96554bf772d5be3450a6f531edda5313176d6455f1c95a30b75d0`

```dockerfile
```

-	Layers:
	-	`sha256:63be4d5750ae0ff9fd8b41eb1773c480fd5a6ea70ea07934e3b86787a80d85a5`  
		Last Modified: Sat, 19 Dec 2026 02:42:23 GMT  
		Size: 3.3 MB (3309691 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:28f8bef4e90b0c04fc16b8d89ef47cdb139e7a84f6d0c9f0d0b9b00fdfbf8a2f`  
		Last Modified: Sat, 19 Dec 2026 02:42:23 GMT  
		Size: 28.6 KB (28624 bytes)  
		MIME: application/vnd.in-toto+json

### `influxdb:2.10` - linux; arm64 variant v8

```console
$ docker pull influxdb@sha256:86edd5802ed6e84712ccc38b947e190399dd21369023d5276c1b710c66eabd98
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **108.1 MB (108129049 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3e320bad7f971ec6e2bc1bc1954a3e4288a244aac093819b804b04fce5c50683`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:46:25 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update -y &&     apt-get install -y --no-install-recommends       ca-certificates       curl       gnupg       util-linux &&     apt-get clean &&     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:46:26 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     curl -fL "https://github.com/TomWright/dasel/releases/download/v3.4.1/dasel_linux_${arch}.gz" | gzip -d > /usr/local/bin/dasel &&     case ${arch} in       amd64) echo '3c947a8dcd88856a32c172081db091c38059394fb57a15fa43871f6d046427e1  /usr/local/bin/dasel' ;;       arm64) echo 'a128c5554c53e6e4af880700adba1d212ce651db208da1592fb1cae0e959cbc6  /usr/local/bin/dasel' ;;     esac | sha256sum -c - &&     chmod +x /usr/local/bin/dasel &&     dasel version # buildkit
# Sat, 19 Dec 2026 02:46:26 GMT
RUN groupadd -r influxdb --gid=1000 &&     useradd -r -g influxdb --uid=1000 --create-home --home-dir=/home/influxdb --shell=/bin/bash influxdb # buildkit
# Sat, 19 Dec 2026 02:46:29 GMT
ENV INFLUXDB_VERSION=2.10.3
# Sat, 19 Dec 2026 02:46:29 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys       24C975CBA61A024EE1B631787C3D57159FC2F927 &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz"          -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc" &&     gpg --batch --verify "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc"                          "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz" &&     tar xzf "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz" &&     cp "influxdb2-${INFLUXDB_VERSION}/influxd" /usr/local/bin/influxd &&     rm -rf "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz"            "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc"            "influxdb2-${INFLUXDB_VERSION}" &&     influxd version # buildkit
# Sat, 19 Dec 2026 02:46:29 GMT
ENV INFLUX_CLI_VERSION=2.9.1
# Sat, 19 Dec 2026 02:46:31 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys       24C975CBA61A024EE1B631787C3D57159FC2F927 &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz"          -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc" &&     gpg --batch --verify "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc"                          "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz" &&     tar xzf "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz" -C /usr/local/bin ./influx &&     rm -rf "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz"            "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc" &&     influx version # buildkit
# Sat, 19 Dec 2026 02:46:31 GMT
RUN mkdir /docker-entrypoint-initdb.d &&     mkdir -p /var/lib/influxdb2 &&     chown -R influxdb:influxdb /var/lib/influxdb2 &&     mkdir -p /etc/influxdb2 &&     chown -R influxdb:influxdb /etc/influxdb2 # buildkit
# Sat, 19 Dec 2026 02:46:31 GMT
VOLUME [/var/lib/influxdb2 /etc/influxdb2]
# Sat, 19 Dec 2026 02:46:31 GMT
COPY default-config.yml /etc/defaults/influxdb2/config.yml # buildkit
# Sat, 19 Dec 2026 02:46:31 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Sat, 19 Dec 2026 02:46:31 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 19 Dec 2026 02:46:31 GMT
CMD ["influxd"]
# Sat, 19 Dec 2026 02:46:31 GMT
EXPOSE map[8086/tcp:{}]
# Sat, 19 Dec 2026 02:46:31 GMT
ENV INFLUX_CONFIGS_PATH=/etc/influxdb2/influx-configs
# Sat, 19 Dec 2026 02:46:31 GMT
ENV INFLUXD_INIT_PORT=9999
# Sat, 19 Dec 2026 02:46:31 GMT
ENV INFLUXD_INIT_PING_ATTEMPTS=600
# Sat, 19 Dec 2026 02:46:31 GMT
ENV DOCKER_INFLUXDB_INIT_CLI_CONFIG_NAME=default
```

-	Layers:
	-	`sha256:e8aec582d9747d2837a39db4c7b4a443b1e28562159b1ad600f6237f25b83900`  
		Last Modified: Sat, 19 Dec 2026 01:15:56 GMT  
		Size: 28.2 MB (28154115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f8f31ae2d1aaf3ee4ebdde35acad143e21b39ba4e9c8bb048eac4f51be1e0e47`  
		Last Modified: Sat, 19 Dec 2026 02:46:44 GMT  
		Size: 9.4 MB (9448995 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd0a1cd54d84342ae1bb3b6b8b1be04395b1d6c9d0d8c38ab4e96b2d1f61ce98`  
		Last Modified: Sat, 19 Dec 2026 02:46:43 GMT  
		Size: 3.5 MB (3459176 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee8816544af9df3b67489b08aaf5855f02031e039b6b9ab6fbbaedb6a918c915`  
		Last Modified: Sat, 19 Dec 2026 02:46:42 GMT  
		Size: 3.2 KB (3227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d57c4553b80fc5370358e8756cab5ea06259236573d938bb5326a0db9d99b256`  
		Last Modified: Sat, 19 Dec 2026 02:46:51 GMT  
		Size: 54.7 MB (54675413 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7998d3b9236d0197ed55b390862e4d973d1bce195e3bda58e2f1995b4c468d90`  
		Last Modified: Sat, 19 Dec 2026 02:46:48 GMT  
		Size: 12.4 MB (12380881 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b0be662cc609acd64c8efb09f634405fd72e7ad57606633dac0be9ca6768687`  
		Last Modified: Sat, 19 Dec 2026 02:46:46 GMT  
		Size: 208.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61aa49f136b2e9591acfabf68537e175ee73ead97d641a9737313e7f8012b32b`  
		Last Modified: Sat, 19 Dec 2026 02:46:47 GMT  
		Size: 234.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:30291cd7973464422acd57bf60919cc30374772cccde43927d19d3ad8ba2fc4e`  
		Last Modified: Sat, 19 Dec 2026 02:46:48 GMT  
		Size: 6.8 KB (6800 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:2.10` - unknown; unknown

```console
$ docker pull influxdb@sha256:fc1eaa0b29d7a98de9e47173a97bd0dc6da2acdcee8c073b951f0769b5dedf88
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.3 MB (3336888 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:901b9bb8d0de6886ab19fa4b1efca0d1f0ffa3c42c08c32ffff0289782efdeab`

```dockerfile
```

-	Layers:
	-	`sha256:77534171e4e56f474fab3a1a4d30dc1553a62e5a7f3062abedd3112fc1ae6032`  
		Last Modified: Sat, 19 Dec 2026 02:46:43 GMT  
		Size: 3.3 MB (3308085 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b642cebf242c144c7e5269bc41e2625a142de739417cacb4f89589f22cfaf06c`  
		Last Modified: Sat, 19 Dec 2026 02:46:42 GMT  
		Size: 28.8 KB (28803 bytes)  
		MIME: application/vnd.in-toto+json

## `influxdb:2.10-alpine`

```console
$ docker pull influxdb@sha256:cc97594eb3ee5543f1d3a7cd86f77cb3e9eac03247d4f1ef4d9a150a65bcaf38
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `influxdb:2.10-alpine` - linux; amd64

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

### `influxdb:2.10-alpine` - unknown; unknown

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

### `influxdb:2.10-alpine` - linux; arm64 variant v8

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

### `influxdb:2.10-alpine` - unknown; unknown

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

## `influxdb:2.10.3`

```console
$ docker pull influxdb@sha256:31744e294887be53884d2f1dc4b933d652c6be0517f3334171ca3be2d945b065
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `influxdb:2.10.3` - linux; amd64

```console
$ docker pull influxdb@sha256:0c5c7d24cbf62dc9240077eacce29903b409f0d36a22c8913d513436b112dd0d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **112.8 MB (112795732 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cc93ec49a64c7efed0044974ae508bfd835712d95b52ec4bb9f8224e7a692aea`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:42:07 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update -y &&     apt-get install -y --no-install-recommends       ca-certificates       curl       gnupg       util-linux &&     apt-get clean &&     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:42:07 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     curl -fL "https://github.com/TomWright/dasel/releases/download/v3.4.1/dasel_linux_${arch}.gz" | gzip -d > /usr/local/bin/dasel &&     case ${arch} in       amd64) echo '3c947a8dcd88856a32c172081db091c38059394fb57a15fa43871f6d046427e1  /usr/local/bin/dasel' ;;       arm64) echo 'a128c5554c53e6e4af880700adba1d212ce651db208da1592fb1cae0e959cbc6  /usr/local/bin/dasel' ;;     esac | sha256sum -c - &&     chmod +x /usr/local/bin/dasel &&     dasel version # buildkit
# Sat, 19 Dec 2026 02:42:07 GMT
RUN groupadd -r influxdb --gid=1000 &&     useradd -r -g influxdb --uid=1000 --create-home --home-dir=/home/influxdb --shell=/bin/bash influxdb # buildkit
# Sat, 19 Dec 2026 02:42:11 GMT
ENV INFLUXDB_VERSION=2.10.3
# Sat, 19 Dec 2026 02:42:11 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys       24C975CBA61A024EE1B631787C3D57159FC2F927 &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz"          -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc" &&     gpg --batch --verify "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc"                          "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz" &&     tar xzf "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz" &&     cp "influxdb2-${INFLUXDB_VERSION}/influxd" /usr/local/bin/influxd &&     rm -rf "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz"            "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc"            "influxdb2-${INFLUXDB_VERSION}" &&     influxd version # buildkit
# Sat, 19 Dec 2026 02:42:11 GMT
ENV INFLUX_CLI_VERSION=2.9.1
# Sat, 19 Dec 2026 02:42:12 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys       24C975CBA61A024EE1B631787C3D57159FC2F927 &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz"          -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc" &&     gpg --batch --verify "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc"                          "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz" &&     tar xzf "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz" -C /usr/local/bin ./influx &&     rm -rf "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz"            "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc" &&     influx version # buildkit
# Sat, 19 Dec 2026 02:42:12 GMT
RUN mkdir /docker-entrypoint-initdb.d &&     mkdir -p /var/lib/influxdb2 &&     chown -R influxdb:influxdb /var/lib/influxdb2 &&     mkdir -p /etc/influxdb2 &&     chown -R influxdb:influxdb /etc/influxdb2 # buildkit
# Sat, 19 Dec 2026 02:42:12 GMT
VOLUME [/var/lib/influxdb2 /etc/influxdb2]
# Sat, 19 Dec 2026 02:42:12 GMT
COPY default-config.yml /etc/defaults/influxdb2/config.yml # buildkit
# Sat, 19 Dec 2026 02:42:12 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Sat, 19 Dec 2026 02:42:12 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 19 Dec 2026 02:42:12 GMT
CMD ["influxd"]
# Sat, 19 Dec 2026 02:42:12 GMT
EXPOSE map[8086/tcp:{}]
# Sat, 19 Dec 2026 02:42:12 GMT
ENV INFLUX_CONFIGS_PATH=/etc/influxdb2/influx-configs
# Sat, 19 Dec 2026 02:42:12 GMT
ENV INFLUXD_INIT_PORT=9999
# Sat, 19 Dec 2026 02:42:12 GMT
ENV INFLUXD_INIT_PING_ATTEMPTS=600
# Sat, 19 Dec 2026 02:42:12 GMT
ENV DOCKER_INFLUXDB_INIT_CLI_CONFIG_NAME=default
```

-	Layers:
	-	`sha256:4f533ded413922a274cb1da49863b31e97ccade8007d1238b7644a7534bc3200`  
		Last Modified: Sat, 19 Dec 2026 01:16:14 GMT  
		Size: 28.3 MB (28253783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:889268a8e8d7ad32482cfc1486b05432a8fa5bd641b35aa17d4ee1f1edffee9e`  
		Last Modified: Sat, 19 Dec 2026 02:42:24 GMT  
		Size: 9.6 MB (9624816 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:92a8872dd1bfea1b1b65505547da9b17220145618eaf2774e150a4718182af95`  
		Last Modified: Sat, 19 Dec 2026 02:42:23 GMT  
		Size: 3.8 MB (3822782 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7993f5231bf59a0d43373d96d3bca6a2300e787607d211231deacb0224899613`  
		Last Modified: Sat, 19 Dec 2026 02:42:22 GMT  
		Size: 3.2 KB (3229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5ad85aade8912b81d7ff8ab82da6799a77b8efd18d459ca041bd19ae32adfd18`  
		Last Modified: Sat, 19 Dec 2026 02:42:25 GMT  
		Size: 57.6 MB (57607027 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8924e85f2616bbe864e7dee07f8d90bf7448eae1bcc9bf5618b1bf3143ab5c5`  
		Last Modified: Sat, 19 Dec 2026 02:42:24 GMT  
		Size: 13.5 MB (13476851 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6caceeb7a29a40d97961571b60918bd9332ebb3ce8cb42c1022592a8f5df344e`  
		Last Modified: Sat, 19 Dec 2026 02:42:25 GMT  
		Size: 209.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d05b2f1fc1bb4ac99b6e51441b70f32a4fa079c6dafa01f71a909194ce9545b8`  
		Last Modified: Sat, 19 Dec 2026 02:42:25 GMT  
		Size: 234.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c5edf4e6f0c089d7a0bf5f2b205e144bb1a28d690be59b17ccafd704af54b868`  
		Last Modified: Sat, 19 Dec 2026 02:42:25 GMT  
		Size: 6.8 KB (6801 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:2.10.3` - unknown; unknown

```console
$ docker pull influxdb@sha256:a0bad6d73e1f8eeab532b47626246fa97486c1309f66ce4bf741c5a06c2e7aea
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.3 MB (3338315 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7b390cb677a96554bf772d5be3450a6f531edda5313176d6455f1c95a30b75d0`

```dockerfile
```

-	Layers:
	-	`sha256:63be4d5750ae0ff9fd8b41eb1773c480fd5a6ea70ea07934e3b86787a80d85a5`  
		Last Modified: Sat, 19 Dec 2026 02:42:23 GMT  
		Size: 3.3 MB (3309691 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:28f8bef4e90b0c04fc16b8d89ef47cdb139e7a84f6d0c9f0d0b9b00fdfbf8a2f`  
		Last Modified: Sat, 19 Dec 2026 02:42:23 GMT  
		Size: 28.6 KB (28624 bytes)  
		MIME: application/vnd.in-toto+json

### `influxdb:2.10.3` - linux; arm64 variant v8

```console
$ docker pull influxdb@sha256:86edd5802ed6e84712ccc38b947e190399dd21369023d5276c1b710c66eabd98
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **108.1 MB (108129049 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3e320bad7f971ec6e2bc1bc1954a3e4288a244aac093819b804b04fce5c50683`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:46:25 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update -y &&     apt-get install -y --no-install-recommends       ca-certificates       curl       gnupg       util-linux &&     apt-get clean &&     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:46:26 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     curl -fL "https://github.com/TomWright/dasel/releases/download/v3.4.1/dasel_linux_${arch}.gz" | gzip -d > /usr/local/bin/dasel &&     case ${arch} in       amd64) echo '3c947a8dcd88856a32c172081db091c38059394fb57a15fa43871f6d046427e1  /usr/local/bin/dasel' ;;       arm64) echo 'a128c5554c53e6e4af880700adba1d212ce651db208da1592fb1cae0e959cbc6  /usr/local/bin/dasel' ;;     esac | sha256sum -c - &&     chmod +x /usr/local/bin/dasel &&     dasel version # buildkit
# Sat, 19 Dec 2026 02:46:26 GMT
RUN groupadd -r influxdb --gid=1000 &&     useradd -r -g influxdb --uid=1000 --create-home --home-dir=/home/influxdb --shell=/bin/bash influxdb # buildkit
# Sat, 19 Dec 2026 02:46:29 GMT
ENV INFLUXDB_VERSION=2.10.3
# Sat, 19 Dec 2026 02:46:29 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys       24C975CBA61A024EE1B631787C3D57159FC2F927 &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz"          -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc" &&     gpg --batch --verify "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc"                          "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz" &&     tar xzf "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz" &&     cp "influxdb2-${INFLUXDB_VERSION}/influxd" /usr/local/bin/influxd &&     rm -rf "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz"            "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc"            "influxdb2-${INFLUXDB_VERSION}" &&     influxd version # buildkit
# Sat, 19 Dec 2026 02:46:29 GMT
ENV INFLUX_CLI_VERSION=2.9.1
# Sat, 19 Dec 2026 02:46:31 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys       24C975CBA61A024EE1B631787C3D57159FC2F927 &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz"          -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc" &&     gpg --batch --verify "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc"                          "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz" &&     tar xzf "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz" -C /usr/local/bin ./influx &&     rm -rf "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz"            "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc" &&     influx version # buildkit
# Sat, 19 Dec 2026 02:46:31 GMT
RUN mkdir /docker-entrypoint-initdb.d &&     mkdir -p /var/lib/influxdb2 &&     chown -R influxdb:influxdb /var/lib/influxdb2 &&     mkdir -p /etc/influxdb2 &&     chown -R influxdb:influxdb /etc/influxdb2 # buildkit
# Sat, 19 Dec 2026 02:46:31 GMT
VOLUME [/var/lib/influxdb2 /etc/influxdb2]
# Sat, 19 Dec 2026 02:46:31 GMT
COPY default-config.yml /etc/defaults/influxdb2/config.yml # buildkit
# Sat, 19 Dec 2026 02:46:31 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Sat, 19 Dec 2026 02:46:31 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 19 Dec 2026 02:46:31 GMT
CMD ["influxd"]
# Sat, 19 Dec 2026 02:46:31 GMT
EXPOSE map[8086/tcp:{}]
# Sat, 19 Dec 2026 02:46:31 GMT
ENV INFLUX_CONFIGS_PATH=/etc/influxdb2/influx-configs
# Sat, 19 Dec 2026 02:46:31 GMT
ENV INFLUXD_INIT_PORT=9999
# Sat, 19 Dec 2026 02:46:31 GMT
ENV INFLUXD_INIT_PING_ATTEMPTS=600
# Sat, 19 Dec 2026 02:46:31 GMT
ENV DOCKER_INFLUXDB_INIT_CLI_CONFIG_NAME=default
```

-	Layers:
	-	`sha256:e8aec582d9747d2837a39db4c7b4a443b1e28562159b1ad600f6237f25b83900`  
		Last Modified: Sat, 19 Dec 2026 01:15:56 GMT  
		Size: 28.2 MB (28154115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f8f31ae2d1aaf3ee4ebdde35acad143e21b39ba4e9c8bb048eac4f51be1e0e47`  
		Last Modified: Sat, 19 Dec 2026 02:46:44 GMT  
		Size: 9.4 MB (9448995 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd0a1cd54d84342ae1bb3b6b8b1be04395b1d6c9d0d8c38ab4e96b2d1f61ce98`  
		Last Modified: Sat, 19 Dec 2026 02:46:43 GMT  
		Size: 3.5 MB (3459176 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee8816544af9df3b67489b08aaf5855f02031e039b6b9ab6fbbaedb6a918c915`  
		Last Modified: Sat, 19 Dec 2026 02:46:42 GMT  
		Size: 3.2 KB (3227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d57c4553b80fc5370358e8756cab5ea06259236573d938bb5326a0db9d99b256`  
		Last Modified: Sat, 19 Dec 2026 02:46:51 GMT  
		Size: 54.7 MB (54675413 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7998d3b9236d0197ed55b390862e4d973d1bce195e3bda58e2f1995b4c468d90`  
		Last Modified: Sat, 19 Dec 2026 02:46:48 GMT  
		Size: 12.4 MB (12380881 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b0be662cc609acd64c8efb09f634405fd72e7ad57606633dac0be9ca6768687`  
		Last Modified: Sat, 19 Dec 2026 02:46:46 GMT  
		Size: 208.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61aa49f136b2e9591acfabf68537e175ee73ead97d641a9737313e7f8012b32b`  
		Last Modified: Sat, 19 Dec 2026 02:46:47 GMT  
		Size: 234.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:30291cd7973464422acd57bf60919cc30374772cccde43927d19d3ad8ba2fc4e`  
		Last Modified: Sat, 19 Dec 2026 02:46:48 GMT  
		Size: 6.8 KB (6800 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:2.10.3` - unknown; unknown

```console
$ docker pull influxdb@sha256:fc1eaa0b29d7a98de9e47173a97bd0dc6da2acdcee8c073b951f0769b5dedf88
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.3 MB (3336888 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:901b9bb8d0de6886ab19fa4b1efca0d1f0ffa3c42c08c32ffff0289782efdeab`

```dockerfile
```

-	Layers:
	-	`sha256:77534171e4e56f474fab3a1a4d30dc1553a62e5a7f3062abedd3112fc1ae6032`  
		Last Modified: Sat, 19 Dec 2026 02:46:43 GMT  
		Size: 3.3 MB (3308085 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b642cebf242c144c7e5269bc41e2625a142de739417cacb4f89589f22cfaf06c`  
		Last Modified: Sat, 19 Dec 2026 02:46:42 GMT  
		Size: 28.8 KB (28803 bytes)  
		MIME: application/vnd.in-toto+json

## `influxdb:2.10.3-alpine`

```console
$ docker pull influxdb@sha256:cc97594eb3ee5543f1d3a7cd86f77cb3e9eac03247d4f1ef4d9a150a65bcaf38
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `influxdb:2.10.3-alpine` - linux; amd64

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

### `influxdb:2.10.3-alpine` - unknown; unknown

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

### `influxdb:2.10.3-alpine` - linux; arm64 variant v8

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

### `influxdb:2.10.3-alpine` - unknown; unknown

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

## `influxdb:2.9`

```console
$ docker pull influxdb@sha256:9409bf2e53996db28d5ef10273ff781aa29ce2feb5f72db43cf199a3a93ba5b7
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `influxdb:2.9` - linux; amd64

```console
$ docker pull influxdb@sha256:a4464e0026a5bad00d5fcb6a7c40e9ce34e5eeb8843ac7c448a653b5c3b308ce
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **110.6 MB (110644290 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:68ae800a473f3fd5947de4084c7e22b4a033c44b81d285cb48e9a8f091a039da`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:42:06 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update -y &&     apt-get install -y --no-install-recommends       ca-certificates       curl       gnupg       util-linux &&     apt-get clean &&     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:42:07 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     curl -fL "https://github.com/TomWright/dasel/releases/download/v3.4.1/dasel_linux_${arch}.gz" | gzip -d > /usr/local/bin/dasel &&     case ${arch} in       amd64) echo '3c947a8dcd88856a32c172081db091c38059394fb57a15fa43871f6d046427e1  /usr/local/bin/dasel' ;;       arm64) echo 'a128c5554c53e6e4af880700adba1d212ce651db208da1592fb1cae0e959cbc6  /usr/local/bin/dasel' ;;     esac | sha256sum -c - &&     chmod +x /usr/local/bin/dasel &&     dasel version # buildkit
# Sat, 19 Dec 2026 02:42:07 GMT
RUN groupadd -r influxdb --gid=1000 &&     useradd -r -g influxdb --uid=1000 --create-home --home-dir=/home/influxdb --shell=/bin/bash influxdb # buildkit
# Sat, 19 Dec 2026 02:42:10 GMT
ENV INFLUXDB_VERSION=2.9.1
# Sat, 19 Dec 2026 02:42:10 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys       24C975CBA61A024EE1B631787C3D57159FC2F927 &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz"          -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc" &&     gpg --batch --verify "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc"                          "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz" &&     tar xzf "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz" &&     cp "influxdb2-${INFLUXDB_VERSION}/influxd" /usr/local/bin/influxd &&     rm -rf "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz"            "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc"            "influxdb2-${INFLUXDB_VERSION}" &&     influxd version # buildkit
# Sat, 19 Dec 2026 02:42:10 GMT
ENV INFLUX_CLI_VERSION=2.8.0
# Sat, 19 Dec 2026 02:42:11 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys       24C975CBA61A024EE1B631787C3D57159FC2F927 &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz"          -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc" &&     gpg --batch --verify "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc"                          "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz" &&     tar xzf "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz" -C /usr/local/bin ./influx &&     rm -rf "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz"            "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc" &&     influx version # buildkit
# Sat, 19 Dec 2026 02:42:11 GMT
RUN mkdir /docker-entrypoint-initdb.d &&     mkdir -p /var/lib/influxdb2 &&     chown -R influxdb:influxdb /var/lib/influxdb2 &&     mkdir -p /etc/influxdb2 &&     chown -R influxdb:influxdb /etc/influxdb2 # buildkit
# Sat, 19 Dec 2026 02:42:11 GMT
VOLUME [/var/lib/influxdb2 /etc/influxdb2]
# Sat, 19 Dec 2026 02:42:11 GMT
COPY default-config.yml /etc/defaults/influxdb2/config.yml # buildkit
# Sat, 19 Dec 2026 02:42:11 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Sat, 19 Dec 2026 02:42:11 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 19 Dec 2026 02:42:11 GMT
CMD ["influxd"]
# Sat, 19 Dec 2026 02:42:11 GMT
EXPOSE map[8086/tcp:{}]
# Sat, 19 Dec 2026 02:42:11 GMT
ENV INFLUX_CONFIGS_PATH=/etc/influxdb2/influx-configs
# Sat, 19 Dec 2026 02:42:11 GMT
ENV INFLUXD_INIT_PORT=9999
# Sat, 19 Dec 2026 02:42:11 GMT
ENV INFLUXD_INIT_PING_ATTEMPTS=600
# Sat, 19 Dec 2026 02:42:11 GMT
ENV DOCKER_INFLUXDB_INIT_CLI_CONFIG_NAME=default
```

-	Layers:
	-	`sha256:4f533ded413922a274cb1da49863b31e97ccade8007d1238b7644a7534bc3200`  
		Last Modified: Sat, 19 Dec 2026 01:16:14 GMT  
		Size: 28.3 MB (28253783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a2a28e4a928ff86e0ab9baa3b0c5a452e722783cf27ad56b930f9dfabaeeb00f`  
		Last Modified: Sat, 19 Dec 2026 02:42:22 GMT  
		Size: 9.6 MB (9624837 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3f87469f62f1393af2a169aa28374e31ebb8665b1300e01db0468e63634c50d9`  
		Last Modified: Sat, 19 Dec 2026 02:42:22 GMT  
		Size: 3.8 MB (3822784 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7993f5231bf59a0d43373d96d3bca6a2300e787607d211231deacb0224899613`  
		Last Modified: Sat, 19 Dec 2026 02:42:22 GMT  
		Size: 3.2 KB (3229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ba679b0c90efb21bcaef614a046777c3e64c33bb75a2a6e63734ef538d0af24`  
		Last Modified: Sat, 19 Dec 2026 02:42:24 GMT  
		Size: 56.5 MB (56510599 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c9acb569df91cd1726a5cb5353ce232ef6b785c62bedca4b0446d500ec98a884`  
		Last Modified: Sat, 19 Dec 2026 02:42:23 GMT  
		Size: 12.4 MB (12421824 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3e080f0a08324709a98bbb1fa741d7503011d97e4b1ada2e5113c199fc24933d`  
		Last Modified: Sat, 19 Dec 2026 02:42:23 GMT  
		Size: 209.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d86f3d8b2d904feafaf431f7b4d364bea92e6e8de09cdaf7d7b720161d127040`  
		Last Modified: Sat, 19 Dec 2026 02:42:24 GMT  
		Size: 234.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2c796c188883f96f1facce58e7462ea618ad5eae166aa7f4d7fb6b16dddb4fbf`  
		Last Modified: Sat, 19 Dec 2026 02:42:25 GMT  
		Size: 6.8 KB (6791 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:2.9` - unknown; unknown

```console
$ docker pull influxdb@sha256:3e8c6fa476b6ab012be184236088e7ecc8823862a8d045d05aa0a7a1fff80224
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.3 MB (3328803 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f9550b2a480377bb221c385f9c2862a6241b293e384e5fb5b42f870e81b28766`

```dockerfile
```

-	Layers:
	-	`sha256:93e12d7562242638c4dfcfea4ed6ad0b654de365e4932c4bb2f68dbfe773d13e`  
		Last Modified: Sat, 19 Dec 2026 02:42:22 GMT  
		Size: 3.3 MB (3300783 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:dcf8ecace4736212df35b4642d4b74645c0be67e7b8ab8bea302b033d4884286`  
		Last Modified: Sat, 19 Dec 2026 02:42:22 GMT  
		Size: 28.0 KB (28020 bytes)  
		MIME: application/vnd.in-toto+json

### `influxdb:2.9` - linux; arm64 variant v8

```console
$ docker pull influxdb@sha256:80009ccd52b3ffba0c3561bf2b1ede9c71a96f9fa39aa7d4aecd7cc267a39143
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **106.2 MB (106189896 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3a372271e3633d2a7084d48553f705323a0c4fd383af88aae6045504e1f5997e`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:46:08 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update -y &&     apt-get install -y --no-install-recommends       ca-certificates       curl       gnupg       util-linux &&     apt-get clean &&     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:46:09 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     curl -fL "https://github.com/TomWright/dasel/releases/download/v3.4.1/dasel_linux_${arch}.gz" | gzip -d > /usr/local/bin/dasel &&     case ${arch} in       amd64) echo '3c947a8dcd88856a32c172081db091c38059394fb57a15fa43871f6d046427e1  /usr/local/bin/dasel' ;;       arm64) echo 'a128c5554c53e6e4af880700adba1d212ce651db208da1592fb1cae0e959cbc6  /usr/local/bin/dasel' ;;     esac | sha256sum -c - &&     chmod +x /usr/local/bin/dasel &&     dasel version # buildkit
# Sat, 19 Dec 2026 02:46:09 GMT
RUN groupadd -r influxdb --gid=1000 &&     useradd -r -g influxdb --uid=1000 --create-home --home-dir=/home/influxdb --shell=/bin/bash influxdb # buildkit
# Sat, 19 Dec 2026 02:46:13 GMT
ENV INFLUXDB_VERSION=2.9.1
# Sat, 19 Dec 2026 02:46:13 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys       24C975CBA61A024EE1B631787C3D57159FC2F927 &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz"          -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc" &&     gpg --batch --verify "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc"                          "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz" &&     tar xzf "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz" &&     cp "influxdb2-${INFLUXDB_VERSION}/influxd" /usr/local/bin/influxd &&     rm -rf "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz"            "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc"            "influxdb2-${INFLUXDB_VERSION}" &&     influxd version # buildkit
# Sat, 19 Dec 2026 02:46:13 GMT
ENV INFLUX_CLI_VERSION=2.8.0
# Sat, 19 Dec 2026 02:46:14 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys       24C975CBA61A024EE1B631787C3D57159FC2F927 &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz"          -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc" &&     gpg --batch --verify "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc"                          "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz" &&     tar xzf "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz" -C /usr/local/bin ./influx &&     rm -rf "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz"            "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc" &&     influx version # buildkit
# Sat, 19 Dec 2026 02:46:14 GMT
RUN mkdir /docker-entrypoint-initdb.d &&     mkdir -p /var/lib/influxdb2 &&     chown -R influxdb:influxdb /var/lib/influxdb2 &&     mkdir -p /etc/influxdb2 &&     chown -R influxdb:influxdb /etc/influxdb2 # buildkit
# Sat, 19 Dec 2026 02:46:14 GMT
VOLUME [/var/lib/influxdb2 /etc/influxdb2]
# Sat, 19 Dec 2026 02:46:14 GMT
COPY default-config.yml /etc/defaults/influxdb2/config.yml # buildkit
# Sat, 19 Dec 2026 02:46:14 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Sat, 19 Dec 2026 02:46:14 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 19 Dec 2026 02:46:14 GMT
CMD ["influxd"]
# Sat, 19 Dec 2026 02:46:14 GMT
EXPOSE map[8086/tcp:{}]
# Sat, 19 Dec 2026 02:46:14 GMT
ENV INFLUX_CONFIGS_PATH=/etc/influxdb2/influx-configs
# Sat, 19 Dec 2026 02:46:14 GMT
ENV INFLUXD_INIT_PORT=9999
# Sat, 19 Dec 2026 02:46:14 GMT
ENV INFLUXD_INIT_PING_ATTEMPTS=600
# Sat, 19 Dec 2026 02:46:14 GMT
ENV DOCKER_INFLUXDB_INIT_CLI_CONFIG_NAME=default
```

-	Layers:
	-	`sha256:e8aec582d9747d2837a39db4c7b4a443b1e28562159b1ad600f6237f25b83900`  
		Last Modified: Sat, 19 Dec 2026 01:15:56 GMT  
		Size: 28.2 MB (28154115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:70c3e9db8e6123ecfa76b15baab87803290b84819c21a17e4e5600f63abb5958`  
		Last Modified: Sat, 19 Dec 2026 02:46:25 GMT  
		Size: 9.4 MB (9449033 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:716e48e7abec57563bab50bf4d7d78f09ab5a11d798bd9eca89b49d695a5fdb6`  
		Last Modified: Sat, 19 Dec 2026 02:46:25 GMT  
		Size: 3.5 MB (3459171 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5baa3bce9b4852041d460cd4393b2fcb440bdbc26cb23c156c59a9c3643e1679`  
		Last Modified: Sat, 19 Dec 2026 02:46:25 GMT  
		Size: 3.2 KB (3228 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c6a360445b4c6842e4198ccff89f1afd0ae031869eba1a9efa66d8afed8c3470`  
		Last Modified: Sat, 19 Dec 2026 02:46:27 GMT  
		Size: 53.6 MB (53636830 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25a4d03aa517c7c318b5becd371936468f0d5fe07098fa39f99103c028efe182`  
		Last Modified: Sat, 19 Dec 2026 02:46:26 GMT  
		Size: 11.5 MB (11480286 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7e76846aae85578d354096c8e929f05f6ee1b7bf3e0087584ce37f72566045ea`  
		Last Modified: Sat, 19 Dec 2026 02:46:26 GMT  
		Size: 210.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3224946ed7d5c9a4f0d20ba775894735a853f094391d06fec7f4089beddb02c6`  
		Last Modified: Sat, 19 Dec 2026 02:46:27 GMT  
		Size: 232.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:49b6dfc1dd97d15fe26f480f2ba5819abb1c5d4c7ca72ede467251a2821e784e`  
		Last Modified: Sat, 19 Dec 2026 02:46:27 GMT  
		Size: 6.8 KB (6791 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:2.9` - unknown; unknown

```console
$ docker pull influxdb@sha256:7ec7a420f213f0c26220c0a2f578b9606c23fb6e6fdd6618f2065e7524d0fcfa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.3 MB (3327328 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1dcd799def5c8c1a91da0fd334360b59248a096d8e610353e1349cac25df8d00`

```dockerfile
```

-	Layers:
	-	`sha256:9a71e897f142b83c8c4b866a7a5c68d7155b710849c24430d15a37622d296c34`  
		Last Modified: Sat, 19 Dec 2026 02:46:25 GMT  
		Size: 3.3 MB (3299153 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d0c96e19c5415c971f6ba29f4132f0e928b469ee727831bca1ae8b7d0c778a43`  
		Last Modified: Sat, 19 Dec 2026 02:46:25 GMT  
		Size: 28.2 KB (28175 bytes)  
		MIME: application/vnd.in-toto+json

## `influxdb:2.9-alpine`

```console
$ docker pull influxdb@sha256:cc8083573dc3969c191d1bfb768954eaf7a4c615af12e661034fd4f63c7b5570
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `influxdb:2.9-alpine` - linux; amd64

```console
$ docker pull influxdb@sha256:18a6c04b8ae425493c896ea26e953a6a5e00519469c5885358d91f63f04a3ce5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **86.9 MB (86874393 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:66bb69761dff3376a60a8a4164d2888ea9b7d8f0fd790fac0e2d3945d9fd457d`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:51 GMT
ADD alpine-minirootfs-3.23.8-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:51 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 19:24:30 GMT
RUN echo 'hosts: files dns' >> /etc/nsswitch.conf # buildkit
# Thu, 05 Nov 2026 19:24:32 GMT
RUN apk add --no-cache       bash       ca-certificates       curl       gnupg       run-parts       setpriv       tzdata &&     update-ca-certificates # buildkit
# Thu, 05 Nov 2026 19:24:32 GMT
RUN case "$(apk --print-arch)" in       x86_64)  arch=amd64 ;;       aarch64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     curl -fL "https://github.com/TomWright/dasel/releases/download/v3.4.1/dasel_linux_${arch}.gz" | gzip -d > /usr/local/bin/dasel &&     case ${arch} in       amd64) echo '3c947a8dcd88856a32c172081db091c38059394fb57a15fa43871f6d046427e1  /usr/local/bin/dasel' ;;       arm64) echo 'a128c5554c53e6e4af880700adba1d212ce651db208da1592fb1cae0e959cbc6  /usr/local/bin/dasel' ;;     esac | sha256sum -c - &&     chmod +x /usr/local/bin/dasel &&     dasel version # buildkit
# Thu, 05 Nov 2026 19:24:32 GMT
RUN addgroup -S -g 1000 influxdb &&     adduser -S -G influxdb -u 1000 -h /home/influxdb -s /bin/sh influxdb &&     mkdir -p /home/influxdb &&     chown -R influxdb:influxdb /home/influxdb # buildkit
# Thu, 05 Nov 2026 19:24:35 GMT
ENV INFLUXDB_VERSION=2.9.1
# Thu, 05 Nov 2026 19:24:35 GMT
RUN case "$(apk --print-arch)" in       x86_64)  arch=amd64 ;;       aarch64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys       24C975CBA61A024EE1B631787C3D57159FC2F927 &&    curl -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz"          -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc" &&     gpg --batch --verify "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc"                          "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz" &&     tar xzf "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz" &&     cp "influxdb2-${INFLUXDB_VERSION}/influxd" /usr/local/bin/influxd &&     rm -rf "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz"            "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc"            "influxdb2-${INFLUXDB_VERSION}" &&     influxd version # buildkit
# Thu, 05 Nov 2026 19:24:35 GMT
ENV INFLUX_CLI_VERSION=2.8.0
# Thu, 05 Nov 2026 19:24:36 GMT
RUN case "$(apk --print-arch)" in       x86_64)  arch=amd64 ;;       aarch64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys       24C975CBA61A024EE1B631787C3D57159FC2F927 &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz"          -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc" &&     gpg --batch --verify "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc"                          "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz" &&     tar xzf "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz" -C /usr/local/bin ./influx &&     rm -rf "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz"            "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc" &&     influx version # buildkit
# Thu, 05 Nov 2026 19:24:37 GMT
RUN mkdir /docker-entrypoint-initdb.d &&     mkdir -p /var/lib/influxdb2 &&     chown -R influxdb:influxdb /var/lib/influxdb2 &&     mkdir -p /etc/influxdb2 &&     chown -R influxdb:influxdb /etc/influxdb2 # buildkit
# Thu, 05 Nov 2026 19:24:37 GMT
VOLUME [/var/lib/influxdb2 /etc/influxdb2]
# Thu, 05 Nov 2026 19:24:37 GMT
COPY default-config.yml /etc/defaults/influxdb2/config.yml # buildkit
# Thu, 05 Nov 2026 19:24:37 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Thu, 05 Nov 2026 19:24:37 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 05 Nov 2026 19:24:37 GMT
CMD ["influxd"]
# Thu, 05 Nov 2026 19:24:37 GMT
EXPOSE map[8086/tcp:{}]
# Thu, 05 Nov 2026 19:24:37 GMT
ENV INFLUX_CONFIGS_PATH=/etc/influxdb2/influx-configs
# Thu, 05 Nov 2026 19:24:37 GMT
ENV INFLUXD_INIT_PORT=9999
# Thu, 05 Nov 2026 19:24:37 GMT
ENV INFLUXD_INIT_PING_ATTEMPTS=600
# Thu, 05 Nov 2026 19:24:37 GMT
ENV DOCKER_INFLUXDB_INIT_CLI_CONFIG_NAME=default
```

-	Layers:
	-	`sha256:74c614fb2c68574f50c582dcc9c18c46618bd6ff2019768190aacfb861ce51d2`  
		Last Modified: Thu, 05 Nov 2026 18:00:58 GMT  
		Size: 3.9 MB (3852589 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bf3298cac18da9385ecbe842e68b32f3b82f124275b69e0ba053076eda4c66ed`  
		Last Modified: Thu, 05 Nov 2026 19:24:47 GMT  
		Size: 279.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e641742f8c25b5f7419f48eb8bf24630a691e99ecf8f1557030868512a611f9`  
		Last Modified: Thu, 05 Nov 2026 19:24:47 GMT  
		Size: 10.3 MB (10258121 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24fc5effe77863ccafbe99f78d0cf3ab5669589d0aa252ab14eada0ddfdac27e`  
		Last Modified: Thu, 05 Nov 2026 19:24:47 GMT  
		Size: 3.8 MB (3822787 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:da79c4f73de58b843459de83b0da871863426d1c3d908e1b88bfa5171215a0a7`  
		Last Modified: Thu, 05 Nov 2026 19:24:47 GMT  
		Size: 949.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2c69fff51b38cffb21824895cf1e71c7adfcc7f22c84fee995221b441cfd48bb`  
		Last Modified: Thu, 05 Nov 2026 19:24:50 GMT  
		Size: 56.5 MB (56510622 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:701da68c7305c9689dec7be3dfcf765cde55bd7a7cc50f8cac6fbc6d21f0de2b`  
		Last Modified: Thu, 05 Nov 2026 19:24:49 GMT  
		Size: 12.4 MB (12421827 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c47dfd15a2bbcdd114ef9d28be937890a03c84b31aa33d3f3ac916010cb5b639`  
		Last Modified: Thu, 05 Nov 2026 19:24:49 GMT  
		Size: 209.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8cf57d4a24fb1dcf3c685e1bf57e6a15286e5ad027ae82fad183529af1569bac`  
		Last Modified: Thu, 05 Nov 2026 19:24:49 GMT  
		Size: 233.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d20739b1e62360375053a95ccc80ea5d3c943e06e2abb4bd9d5ebf51d64b19fb`  
		Last Modified: Thu, 05 Nov 2026 19:24:50 GMT  
		Size: 6.8 KB (6777 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:2.9-alpine` - unknown; unknown

```console
$ docker pull influxdb@sha256:3d230ce75dd7fac49502ec76f92377aa4080c342c752e5d5e736852d51e6ff4b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **963.4 KB (963434 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9662382b9a4e7b86273efc7666ddf041f31207c26d873b09356e6f27bcf123dc`

```dockerfile
```

-	Layers:
	-	`sha256:0751a16120da177f745312b5bab75e90a7babda7cc32110f59bc11e6076b80d0`  
		Last Modified: Thu, 05 Nov 2026 19:24:47 GMT  
		Size: 932.8 KB (932825 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:17e28270beae9ef2332bdbd271443c2353d539010244e42a030cdeaff7cc78bd`  
		Last Modified: Thu, 05 Nov 2026 19:24:47 GMT  
		Size: 30.6 KB (30609 bytes)  
		MIME: application/vnd.in-toto+json

### `influxdb:2.9-alpine` - linux; arm64 variant v8

```console
$ docker pull influxdb@sha256:adf8dd0318cda2175257dda7df8a085ae4d90de61f8f7efb47fd1a8086dbd165
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **83.0 MB (82988449 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:be6132e70abb4d70b77a4f3e41ddcdc76c9486d26e47e82633bc4993710f8534`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:48 GMT
ADD alpine-minirootfs-3.23.8-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:48 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 19:18:48 GMT
RUN echo 'hosts: files dns' >> /etc/nsswitch.conf # buildkit
# Thu, 05 Nov 2026 19:18:49 GMT
RUN apk add --no-cache       bash       ca-certificates       curl       gnupg       run-parts       setpriv       tzdata &&     update-ca-certificates # buildkit
# Thu, 05 Nov 2026 19:18:50 GMT
RUN case "$(apk --print-arch)" in       x86_64)  arch=amd64 ;;       aarch64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     curl -fL "https://github.com/TomWright/dasel/releases/download/v3.4.1/dasel_linux_${arch}.gz" | gzip -d > /usr/local/bin/dasel &&     case ${arch} in       amd64) echo '3c947a8dcd88856a32c172081db091c38059394fb57a15fa43871f6d046427e1  /usr/local/bin/dasel' ;;       arm64) echo 'a128c5554c53e6e4af880700adba1d212ce651db208da1592fb1cae0e959cbc6  /usr/local/bin/dasel' ;;     esac | sha256sum -c - &&     chmod +x /usr/local/bin/dasel &&     dasel version # buildkit
# Thu, 05 Nov 2026 19:18:50 GMT
RUN addgroup -S -g 1000 influxdb &&     adduser -S -G influxdb -u 1000 -h /home/influxdb -s /bin/sh influxdb &&     mkdir -p /home/influxdb &&     chown -R influxdb:influxdb /home/influxdb # buildkit
# Thu, 05 Nov 2026 19:18:53 GMT
ENV INFLUXDB_VERSION=2.9.1
# Thu, 05 Nov 2026 19:18:53 GMT
RUN case "$(apk --print-arch)" in       x86_64)  arch=amd64 ;;       aarch64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys       24C975CBA61A024EE1B631787C3D57159FC2F927 &&    curl -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz"          -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc" &&     gpg --batch --verify "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc"                          "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz" &&     tar xzf "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz" &&     cp "influxdb2-${INFLUXDB_VERSION}/influxd" /usr/local/bin/influxd &&     rm -rf "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz"            "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc"            "influxdb2-${INFLUXDB_VERSION}" &&     influxd version # buildkit
# Thu, 05 Nov 2026 19:18:53 GMT
ENV INFLUX_CLI_VERSION=2.8.0
# Thu, 05 Nov 2026 19:18:54 GMT
RUN case "$(apk --print-arch)" in       x86_64)  arch=amd64 ;;       aarch64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys       24C975CBA61A024EE1B631787C3D57159FC2F927 &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz"          -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc" &&     gpg --batch --verify "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc"                          "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz" &&     tar xzf "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz" -C /usr/local/bin ./influx &&     rm -rf "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz"            "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc" &&     influx version # buildkit
# Thu, 05 Nov 2026 19:18:54 GMT
RUN mkdir /docker-entrypoint-initdb.d &&     mkdir -p /var/lib/influxdb2 &&     chown -R influxdb:influxdb /var/lib/influxdb2 &&     mkdir -p /etc/influxdb2 &&     chown -R influxdb:influxdb /etc/influxdb2 # buildkit
# Thu, 05 Nov 2026 19:18:54 GMT
VOLUME [/var/lib/influxdb2 /etc/influxdb2]
# Thu, 05 Nov 2026 19:18:54 GMT
COPY default-config.yml /etc/defaults/influxdb2/config.yml # buildkit
# Thu, 05 Nov 2026 19:18:54 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Thu, 05 Nov 2026 19:18:54 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 05 Nov 2026 19:18:54 GMT
CMD ["influxd"]
# Thu, 05 Nov 2026 19:18:54 GMT
EXPOSE map[8086/tcp:{}]
# Thu, 05 Nov 2026 19:18:54 GMT
ENV INFLUX_CONFIGS_PATH=/etc/influxdb2/influx-configs
# Thu, 05 Nov 2026 19:18:54 GMT
ENV INFLUXD_INIT_PORT=9999
# Thu, 05 Nov 2026 19:18:54 GMT
ENV INFLUXD_INIT_PING_ATTEMPTS=600
# Thu, 05 Nov 2026 19:18:54 GMT
ENV DOCKER_INFLUXDB_INIT_CLI_CONFIG_NAME=default
```

-	Layers:
	-	`sha256:0aeae9e5c96856ad8a51ac2a81bf4ce73766c2199992b92fd9302dd7ec7a38de`  
		Last Modified: Thu, 05 Nov 2026 18:00:56 GMT  
		Size: 4.2 MB (4190221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4131515c613f51890d159ce7afc89bcdab0ff3c24425ee15b8ab721433c66ce8`  
		Last Modified: Thu, 05 Nov 2026 19:19:04 GMT  
		Size: 279.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e88883a4569b67dce6e580860d777277da902fbac005c9fa8755d07d040d31f2`  
		Last Modified: Thu, 05 Nov 2026 19:19:05 GMT  
		Size: 10.2 MB (10213517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:10ec01abdb9e6b874c28b9c1a839ca592833f7fa23f3885c49f127a499b4102b`  
		Last Modified: Thu, 05 Nov 2026 19:19:04 GMT  
		Size: 3.5 MB (3459172 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0516eeb9e9a8ca7aa7413c6084fd2847f3b3e59042674a81236418f0f3c28a47`  
		Last Modified: Thu, 05 Nov 2026 19:19:04 GMT  
		Size: 949.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8250470809a0674f8f32315cb290a9a78fa3d7fced58fc915de78c6afd65589`  
		Last Modified: Thu, 05 Nov 2026 19:19:07 GMT  
		Size: 53.6 MB (53636800 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bdb300e4d92bba56c2fd325c58eba9673bf755149470f732da4d114c45bfdca0`  
		Last Modified: Thu, 05 Nov 2026 19:19:06 GMT  
		Size: 11.5 MB (11480291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9de5bb693d8299b099eb2f8d9f1615ca1f792918463e3f4b708f57307cf5a649`  
		Last Modified: Thu, 05 Nov 2026 19:19:06 GMT  
		Size: 210.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:414012db316a40fb0a80ca297360c7b43e28b88a270a4ff38dc1e431710a06ac`  
		Last Modified: Thu, 05 Nov 2026 19:19:06 GMT  
		Size: 233.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:547789af4b759cdf5a383f72f4aea27f35834473cef782e0c2e85b19fc509c81`  
		Last Modified: Thu, 05 Nov 2026 19:19:07 GMT  
		Size: 6.8 KB (6777 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:2.9-alpine` - unknown; unknown

```console
$ docker pull influxdb@sha256:cfb1b89aed1fcaafe5c656d9363ee067e0a3f1f4fe78857763eff6677e8f3638
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **962.2 KB (962227 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1670c1d669486e5cd54ab375d1ec119320dbab3b7119a5f7253716c7dd9466ac`

```dockerfile
```

-	Layers:
	-	`sha256:d3fc397a20aa64768003548b0a42327a80effa60b169c173d300d808db84c1a0`  
		Last Modified: Thu, 05 Nov 2026 19:19:04 GMT  
		Size: 931.4 KB (931424 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f298778c8aaf6519084dfe5cf144fb46af7a44daf1c373b97595d5de6b46a51f`  
		Last Modified: Thu, 05 Nov 2026 19:19:04 GMT  
		Size: 30.8 KB (30803 bytes)  
		MIME: application/vnd.in-toto+json

## `influxdb:2.9.1`

```console
$ docker pull influxdb@sha256:9409bf2e53996db28d5ef10273ff781aa29ce2feb5f72db43cf199a3a93ba5b7
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `influxdb:2.9.1` - linux; amd64

```console
$ docker pull influxdb@sha256:a4464e0026a5bad00d5fcb6a7c40e9ce34e5eeb8843ac7c448a653b5c3b308ce
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **110.6 MB (110644290 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:68ae800a473f3fd5947de4084c7e22b4a033c44b81d285cb48e9a8f091a039da`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:42:06 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update -y &&     apt-get install -y --no-install-recommends       ca-certificates       curl       gnupg       util-linux &&     apt-get clean &&     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:42:07 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     curl -fL "https://github.com/TomWright/dasel/releases/download/v3.4.1/dasel_linux_${arch}.gz" | gzip -d > /usr/local/bin/dasel &&     case ${arch} in       amd64) echo '3c947a8dcd88856a32c172081db091c38059394fb57a15fa43871f6d046427e1  /usr/local/bin/dasel' ;;       arm64) echo 'a128c5554c53e6e4af880700adba1d212ce651db208da1592fb1cae0e959cbc6  /usr/local/bin/dasel' ;;     esac | sha256sum -c - &&     chmod +x /usr/local/bin/dasel &&     dasel version # buildkit
# Sat, 19 Dec 2026 02:42:07 GMT
RUN groupadd -r influxdb --gid=1000 &&     useradd -r -g influxdb --uid=1000 --create-home --home-dir=/home/influxdb --shell=/bin/bash influxdb # buildkit
# Sat, 19 Dec 2026 02:42:10 GMT
ENV INFLUXDB_VERSION=2.9.1
# Sat, 19 Dec 2026 02:42:10 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys       24C975CBA61A024EE1B631787C3D57159FC2F927 &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz"          -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc" &&     gpg --batch --verify "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc"                          "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz" &&     tar xzf "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz" &&     cp "influxdb2-${INFLUXDB_VERSION}/influxd" /usr/local/bin/influxd &&     rm -rf "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz"            "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc"            "influxdb2-${INFLUXDB_VERSION}" &&     influxd version # buildkit
# Sat, 19 Dec 2026 02:42:10 GMT
ENV INFLUX_CLI_VERSION=2.8.0
# Sat, 19 Dec 2026 02:42:11 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys       24C975CBA61A024EE1B631787C3D57159FC2F927 &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz"          -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc" &&     gpg --batch --verify "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc"                          "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz" &&     tar xzf "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz" -C /usr/local/bin ./influx &&     rm -rf "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz"            "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc" &&     influx version # buildkit
# Sat, 19 Dec 2026 02:42:11 GMT
RUN mkdir /docker-entrypoint-initdb.d &&     mkdir -p /var/lib/influxdb2 &&     chown -R influxdb:influxdb /var/lib/influxdb2 &&     mkdir -p /etc/influxdb2 &&     chown -R influxdb:influxdb /etc/influxdb2 # buildkit
# Sat, 19 Dec 2026 02:42:11 GMT
VOLUME [/var/lib/influxdb2 /etc/influxdb2]
# Sat, 19 Dec 2026 02:42:11 GMT
COPY default-config.yml /etc/defaults/influxdb2/config.yml # buildkit
# Sat, 19 Dec 2026 02:42:11 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Sat, 19 Dec 2026 02:42:11 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 19 Dec 2026 02:42:11 GMT
CMD ["influxd"]
# Sat, 19 Dec 2026 02:42:11 GMT
EXPOSE map[8086/tcp:{}]
# Sat, 19 Dec 2026 02:42:11 GMT
ENV INFLUX_CONFIGS_PATH=/etc/influxdb2/influx-configs
# Sat, 19 Dec 2026 02:42:11 GMT
ENV INFLUXD_INIT_PORT=9999
# Sat, 19 Dec 2026 02:42:11 GMT
ENV INFLUXD_INIT_PING_ATTEMPTS=600
# Sat, 19 Dec 2026 02:42:11 GMT
ENV DOCKER_INFLUXDB_INIT_CLI_CONFIG_NAME=default
```

-	Layers:
	-	`sha256:4f533ded413922a274cb1da49863b31e97ccade8007d1238b7644a7534bc3200`  
		Last Modified: Sat, 19 Dec 2026 01:16:14 GMT  
		Size: 28.3 MB (28253783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a2a28e4a928ff86e0ab9baa3b0c5a452e722783cf27ad56b930f9dfabaeeb00f`  
		Last Modified: Sat, 19 Dec 2026 02:42:22 GMT  
		Size: 9.6 MB (9624837 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3f87469f62f1393af2a169aa28374e31ebb8665b1300e01db0468e63634c50d9`  
		Last Modified: Sat, 19 Dec 2026 02:42:22 GMT  
		Size: 3.8 MB (3822784 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7993f5231bf59a0d43373d96d3bca6a2300e787607d211231deacb0224899613`  
		Last Modified: Sat, 19 Dec 2026 02:42:22 GMT  
		Size: 3.2 KB (3229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ba679b0c90efb21bcaef614a046777c3e64c33bb75a2a6e63734ef538d0af24`  
		Last Modified: Sat, 19 Dec 2026 02:42:24 GMT  
		Size: 56.5 MB (56510599 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c9acb569df91cd1726a5cb5353ce232ef6b785c62bedca4b0446d500ec98a884`  
		Last Modified: Sat, 19 Dec 2026 02:42:23 GMT  
		Size: 12.4 MB (12421824 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3e080f0a08324709a98bbb1fa741d7503011d97e4b1ada2e5113c199fc24933d`  
		Last Modified: Sat, 19 Dec 2026 02:42:23 GMT  
		Size: 209.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d86f3d8b2d904feafaf431f7b4d364bea92e6e8de09cdaf7d7b720161d127040`  
		Last Modified: Sat, 19 Dec 2026 02:42:24 GMT  
		Size: 234.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2c796c188883f96f1facce58e7462ea618ad5eae166aa7f4d7fb6b16dddb4fbf`  
		Last Modified: Sat, 19 Dec 2026 02:42:25 GMT  
		Size: 6.8 KB (6791 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:2.9.1` - unknown; unknown

```console
$ docker pull influxdb@sha256:3e8c6fa476b6ab012be184236088e7ecc8823862a8d045d05aa0a7a1fff80224
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.3 MB (3328803 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f9550b2a480377bb221c385f9c2862a6241b293e384e5fb5b42f870e81b28766`

```dockerfile
```

-	Layers:
	-	`sha256:93e12d7562242638c4dfcfea4ed6ad0b654de365e4932c4bb2f68dbfe773d13e`  
		Last Modified: Sat, 19 Dec 2026 02:42:22 GMT  
		Size: 3.3 MB (3300783 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:dcf8ecace4736212df35b4642d4b74645c0be67e7b8ab8bea302b033d4884286`  
		Last Modified: Sat, 19 Dec 2026 02:42:22 GMT  
		Size: 28.0 KB (28020 bytes)  
		MIME: application/vnd.in-toto+json

### `influxdb:2.9.1` - linux; arm64 variant v8

```console
$ docker pull influxdb@sha256:80009ccd52b3ffba0c3561bf2b1ede9c71a96f9fa39aa7d4aecd7cc267a39143
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **106.2 MB (106189896 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3a372271e3633d2a7084d48553f705323a0c4fd383af88aae6045504e1f5997e`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:46:08 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update -y &&     apt-get install -y --no-install-recommends       ca-certificates       curl       gnupg       util-linux &&     apt-get clean &&     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:46:09 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     curl -fL "https://github.com/TomWright/dasel/releases/download/v3.4.1/dasel_linux_${arch}.gz" | gzip -d > /usr/local/bin/dasel &&     case ${arch} in       amd64) echo '3c947a8dcd88856a32c172081db091c38059394fb57a15fa43871f6d046427e1  /usr/local/bin/dasel' ;;       arm64) echo 'a128c5554c53e6e4af880700adba1d212ce651db208da1592fb1cae0e959cbc6  /usr/local/bin/dasel' ;;     esac | sha256sum -c - &&     chmod +x /usr/local/bin/dasel &&     dasel version # buildkit
# Sat, 19 Dec 2026 02:46:09 GMT
RUN groupadd -r influxdb --gid=1000 &&     useradd -r -g influxdb --uid=1000 --create-home --home-dir=/home/influxdb --shell=/bin/bash influxdb # buildkit
# Sat, 19 Dec 2026 02:46:13 GMT
ENV INFLUXDB_VERSION=2.9.1
# Sat, 19 Dec 2026 02:46:13 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys       24C975CBA61A024EE1B631787C3D57159FC2F927 &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz"          -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc" &&     gpg --batch --verify "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc"                          "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz" &&     tar xzf "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz" &&     cp "influxdb2-${INFLUXDB_VERSION}/influxd" /usr/local/bin/influxd &&     rm -rf "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz"            "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc"            "influxdb2-${INFLUXDB_VERSION}" &&     influxd version # buildkit
# Sat, 19 Dec 2026 02:46:13 GMT
ENV INFLUX_CLI_VERSION=2.8.0
# Sat, 19 Dec 2026 02:46:14 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys       24C975CBA61A024EE1B631787C3D57159FC2F927 &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz"          -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc" &&     gpg --batch --verify "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc"                          "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz" &&     tar xzf "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz" -C /usr/local/bin ./influx &&     rm -rf "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz"            "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc" &&     influx version # buildkit
# Sat, 19 Dec 2026 02:46:14 GMT
RUN mkdir /docker-entrypoint-initdb.d &&     mkdir -p /var/lib/influxdb2 &&     chown -R influxdb:influxdb /var/lib/influxdb2 &&     mkdir -p /etc/influxdb2 &&     chown -R influxdb:influxdb /etc/influxdb2 # buildkit
# Sat, 19 Dec 2026 02:46:14 GMT
VOLUME [/var/lib/influxdb2 /etc/influxdb2]
# Sat, 19 Dec 2026 02:46:14 GMT
COPY default-config.yml /etc/defaults/influxdb2/config.yml # buildkit
# Sat, 19 Dec 2026 02:46:14 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Sat, 19 Dec 2026 02:46:14 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 19 Dec 2026 02:46:14 GMT
CMD ["influxd"]
# Sat, 19 Dec 2026 02:46:14 GMT
EXPOSE map[8086/tcp:{}]
# Sat, 19 Dec 2026 02:46:14 GMT
ENV INFLUX_CONFIGS_PATH=/etc/influxdb2/influx-configs
# Sat, 19 Dec 2026 02:46:14 GMT
ENV INFLUXD_INIT_PORT=9999
# Sat, 19 Dec 2026 02:46:14 GMT
ENV INFLUXD_INIT_PING_ATTEMPTS=600
# Sat, 19 Dec 2026 02:46:14 GMT
ENV DOCKER_INFLUXDB_INIT_CLI_CONFIG_NAME=default
```

-	Layers:
	-	`sha256:e8aec582d9747d2837a39db4c7b4a443b1e28562159b1ad600f6237f25b83900`  
		Last Modified: Sat, 19 Dec 2026 01:15:56 GMT  
		Size: 28.2 MB (28154115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:70c3e9db8e6123ecfa76b15baab87803290b84819c21a17e4e5600f63abb5958`  
		Last Modified: Sat, 19 Dec 2026 02:46:25 GMT  
		Size: 9.4 MB (9449033 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:716e48e7abec57563bab50bf4d7d78f09ab5a11d798bd9eca89b49d695a5fdb6`  
		Last Modified: Sat, 19 Dec 2026 02:46:25 GMT  
		Size: 3.5 MB (3459171 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5baa3bce9b4852041d460cd4393b2fcb440bdbc26cb23c156c59a9c3643e1679`  
		Last Modified: Sat, 19 Dec 2026 02:46:25 GMT  
		Size: 3.2 KB (3228 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c6a360445b4c6842e4198ccff89f1afd0ae031869eba1a9efa66d8afed8c3470`  
		Last Modified: Sat, 19 Dec 2026 02:46:27 GMT  
		Size: 53.6 MB (53636830 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25a4d03aa517c7c318b5becd371936468f0d5fe07098fa39f99103c028efe182`  
		Last Modified: Sat, 19 Dec 2026 02:46:26 GMT  
		Size: 11.5 MB (11480286 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7e76846aae85578d354096c8e929f05f6ee1b7bf3e0087584ce37f72566045ea`  
		Last Modified: Sat, 19 Dec 2026 02:46:26 GMT  
		Size: 210.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3224946ed7d5c9a4f0d20ba775894735a853f094391d06fec7f4089beddb02c6`  
		Last Modified: Sat, 19 Dec 2026 02:46:27 GMT  
		Size: 232.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:49b6dfc1dd97d15fe26f480f2ba5819abb1c5d4c7ca72ede467251a2821e784e`  
		Last Modified: Sat, 19 Dec 2026 02:46:27 GMT  
		Size: 6.8 KB (6791 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:2.9.1` - unknown; unknown

```console
$ docker pull influxdb@sha256:7ec7a420f213f0c26220c0a2f578b9606c23fb6e6fdd6618f2065e7524d0fcfa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.3 MB (3327328 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1dcd799def5c8c1a91da0fd334360b59248a096d8e610353e1349cac25df8d00`

```dockerfile
```

-	Layers:
	-	`sha256:9a71e897f142b83c8c4b866a7a5c68d7155b710849c24430d15a37622d296c34`  
		Last Modified: Sat, 19 Dec 2026 02:46:25 GMT  
		Size: 3.3 MB (3299153 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d0c96e19c5415c971f6ba29f4132f0e928b469ee727831bca1ae8b7d0c778a43`  
		Last Modified: Sat, 19 Dec 2026 02:46:25 GMT  
		Size: 28.2 KB (28175 bytes)  
		MIME: application/vnd.in-toto+json

## `influxdb:2.9.1-alpine`

```console
$ docker pull influxdb@sha256:cc8083573dc3969c191d1bfb768954eaf7a4c615af12e661034fd4f63c7b5570
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `influxdb:2.9.1-alpine` - linux; amd64

```console
$ docker pull influxdb@sha256:18a6c04b8ae425493c896ea26e953a6a5e00519469c5885358d91f63f04a3ce5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **86.9 MB (86874393 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:66bb69761dff3376a60a8a4164d2888ea9b7d8f0fd790fac0e2d3945d9fd457d`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:51 GMT
ADD alpine-minirootfs-3.23.8-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:51 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 19:24:30 GMT
RUN echo 'hosts: files dns' >> /etc/nsswitch.conf # buildkit
# Thu, 05 Nov 2026 19:24:32 GMT
RUN apk add --no-cache       bash       ca-certificates       curl       gnupg       run-parts       setpriv       tzdata &&     update-ca-certificates # buildkit
# Thu, 05 Nov 2026 19:24:32 GMT
RUN case "$(apk --print-arch)" in       x86_64)  arch=amd64 ;;       aarch64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     curl -fL "https://github.com/TomWright/dasel/releases/download/v3.4.1/dasel_linux_${arch}.gz" | gzip -d > /usr/local/bin/dasel &&     case ${arch} in       amd64) echo '3c947a8dcd88856a32c172081db091c38059394fb57a15fa43871f6d046427e1  /usr/local/bin/dasel' ;;       arm64) echo 'a128c5554c53e6e4af880700adba1d212ce651db208da1592fb1cae0e959cbc6  /usr/local/bin/dasel' ;;     esac | sha256sum -c - &&     chmod +x /usr/local/bin/dasel &&     dasel version # buildkit
# Thu, 05 Nov 2026 19:24:32 GMT
RUN addgroup -S -g 1000 influxdb &&     adduser -S -G influxdb -u 1000 -h /home/influxdb -s /bin/sh influxdb &&     mkdir -p /home/influxdb &&     chown -R influxdb:influxdb /home/influxdb # buildkit
# Thu, 05 Nov 2026 19:24:35 GMT
ENV INFLUXDB_VERSION=2.9.1
# Thu, 05 Nov 2026 19:24:35 GMT
RUN case "$(apk --print-arch)" in       x86_64)  arch=amd64 ;;       aarch64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys       24C975CBA61A024EE1B631787C3D57159FC2F927 &&    curl -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz"          -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc" &&     gpg --batch --verify "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc"                          "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz" &&     tar xzf "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz" &&     cp "influxdb2-${INFLUXDB_VERSION}/influxd" /usr/local/bin/influxd &&     rm -rf "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz"            "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc"            "influxdb2-${INFLUXDB_VERSION}" &&     influxd version # buildkit
# Thu, 05 Nov 2026 19:24:35 GMT
ENV INFLUX_CLI_VERSION=2.8.0
# Thu, 05 Nov 2026 19:24:36 GMT
RUN case "$(apk --print-arch)" in       x86_64)  arch=amd64 ;;       aarch64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys       24C975CBA61A024EE1B631787C3D57159FC2F927 &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz"          -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc" &&     gpg --batch --verify "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc"                          "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz" &&     tar xzf "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz" -C /usr/local/bin ./influx &&     rm -rf "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz"            "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc" &&     influx version # buildkit
# Thu, 05 Nov 2026 19:24:37 GMT
RUN mkdir /docker-entrypoint-initdb.d &&     mkdir -p /var/lib/influxdb2 &&     chown -R influxdb:influxdb /var/lib/influxdb2 &&     mkdir -p /etc/influxdb2 &&     chown -R influxdb:influxdb /etc/influxdb2 # buildkit
# Thu, 05 Nov 2026 19:24:37 GMT
VOLUME [/var/lib/influxdb2 /etc/influxdb2]
# Thu, 05 Nov 2026 19:24:37 GMT
COPY default-config.yml /etc/defaults/influxdb2/config.yml # buildkit
# Thu, 05 Nov 2026 19:24:37 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Thu, 05 Nov 2026 19:24:37 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 05 Nov 2026 19:24:37 GMT
CMD ["influxd"]
# Thu, 05 Nov 2026 19:24:37 GMT
EXPOSE map[8086/tcp:{}]
# Thu, 05 Nov 2026 19:24:37 GMT
ENV INFLUX_CONFIGS_PATH=/etc/influxdb2/influx-configs
# Thu, 05 Nov 2026 19:24:37 GMT
ENV INFLUXD_INIT_PORT=9999
# Thu, 05 Nov 2026 19:24:37 GMT
ENV INFLUXD_INIT_PING_ATTEMPTS=600
# Thu, 05 Nov 2026 19:24:37 GMT
ENV DOCKER_INFLUXDB_INIT_CLI_CONFIG_NAME=default
```

-	Layers:
	-	`sha256:74c614fb2c68574f50c582dcc9c18c46618bd6ff2019768190aacfb861ce51d2`  
		Last Modified: Thu, 05 Nov 2026 18:00:58 GMT  
		Size: 3.9 MB (3852589 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bf3298cac18da9385ecbe842e68b32f3b82f124275b69e0ba053076eda4c66ed`  
		Last Modified: Thu, 05 Nov 2026 19:24:47 GMT  
		Size: 279.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e641742f8c25b5f7419f48eb8bf24630a691e99ecf8f1557030868512a611f9`  
		Last Modified: Thu, 05 Nov 2026 19:24:47 GMT  
		Size: 10.3 MB (10258121 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24fc5effe77863ccafbe99f78d0cf3ab5669589d0aa252ab14eada0ddfdac27e`  
		Last Modified: Thu, 05 Nov 2026 19:24:47 GMT  
		Size: 3.8 MB (3822787 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:da79c4f73de58b843459de83b0da871863426d1c3d908e1b88bfa5171215a0a7`  
		Last Modified: Thu, 05 Nov 2026 19:24:47 GMT  
		Size: 949.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2c69fff51b38cffb21824895cf1e71c7adfcc7f22c84fee995221b441cfd48bb`  
		Last Modified: Thu, 05 Nov 2026 19:24:50 GMT  
		Size: 56.5 MB (56510622 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:701da68c7305c9689dec7be3dfcf765cde55bd7a7cc50f8cac6fbc6d21f0de2b`  
		Last Modified: Thu, 05 Nov 2026 19:24:49 GMT  
		Size: 12.4 MB (12421827 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c47dfd15a2bbcdd114ef9d28be937890a03c84b31aa33d3f3ac916010cb5b639`  
		Last Modified: Thu, 05 Nov 2026 19:24:49 GMT  
		Size: 209.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8cf57d4a24fb1dcf3c685e1bf57e6a15286e5ad027ae82fad183529af1569bac`  
		Last Modified: Thu, 05 Nov 2026 19:24:49 GMT  
		Size: 233.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d20739b1e62360375053a95ccc80ea5d3c943e06e2abb4bd9d5ebf51d64b19fb`  
		Last Modified: Thu, 05 Nov 2026 19:24:50 GMT  
		Size: 6.8 KB (6777 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:2.9.1-alpine` - unknown; unknown

```console
$ docker pull influxdb@sha256:3d230ce75dd7fac49502ec76f92377aa4080c342c752e5d5e736852d51e6ff4b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **963.4 KB (963434 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9662382b9a4e7b86273efc7666ddf041f31207c26d873b09356e6f27bcf123dc`

```dockerfile
```

-	Layers:
	-	`sha256:0751a16120da177f745312b5bab75e90a7babda7cc32110f59bc11e6076b80d0`  
		Last Modified: Thu, 05 Nov 2026 19:24:47 GMT  
		Size: 932.8 KB (932825 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:17e28270beae9ef2332bdbd271443c2353d539010244e42a030cdeaff7cc78bd`  
		Last Modified: Thu, 05 Nov 2026 19:24:47 GMT  
		Size: 30.6 KB (30609 bytes)  
		MIME: application/vnd.in-toto+json

### `influxdb:2.9.1-alpine` - linux; arm64 variant v8

```console
$ docker pull influxdb@sha256:adf8dd0318cda2175257dda7df8a085ae4d90de61f8f7efb47fd1a8086dbd165
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **83.0 MB (82988449 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:be6132e70abb4d70b77a4f3e41ddcdc76c9486d26e47e82633bc4993710f8534`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:48 GMT
ADD alpine-minirootfs-3.23.8-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:48 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 19:18:48 GMT
RUN echo 'hosts: files dns' >> /etc/nsswitch.conf # buildkit
# Thu, 05 Nov 2026 19:18:49 GMT
RUN apk add --no-cache       bash       ca-certificates       curl       gnupg       run-parts       setpriv       tzdata &&     update-ca-certificates # buildkit
# Thu, 05 Nov 2026 19:18:50 GMT
RUN case "$(apk --print-arch)" in       x86_64)  arch=amd64 ;;       aarch64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     curl -fL "https://github.com/TomWright/dasel/releases/download/v3.4.1/dasel_linux_${arch}.gz" | gzip -d > /usr/local/bin/dasel &&     case ${arch} in       amd64) echo '3c947a8dcd88856a32c172081db091c38059394fb57a15fa43871f6d046427e1  /usr/local/bin/dasel' ;;       arm64) echo 'a128c5554c53e6e4af880700adba1d212ce651db208da1592fb1cae0e959cbc6  /usr/local/bin/dasel' ;;     esac | sha256sum -c - &&     chmod +x /usr/local/bin/dasel &&     dasel version # buildkit
# Thu, 05 Nov 2026 19:18:50 GMT
RUN addgroup -S -g 1000 influxdb &&     adduser -S -G influxdb -u 1000 -h /home/influxdb -s /bin/sh influxdb &&     mkdir -p /home/influxdb &&     chown -R influxdb:influxdb /home/influxdb # buildkit
# Thu, 05 Nov 2026 19:18:53 GMT
ENV INFLUXDB_VERSION=2.9.1
# Thu, 05 Nov 2026 19:18:53 GMT
RUN case "$(apk --print-arch)" in       x86_64)  arch=amd64 ;;       aarch64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys       24C975CBA61A024EE1B631787C3D57159FC2F927 &&    curl -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz"          -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc" &&     gpg --batch --verify "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc"                          "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz" &&     tar xzf "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz" &&     cp "influxdb2-${INFLUXDB_VERSION}/influxd" /usr/local/bin/influxd &&     rm -rf "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz"            "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc"            "influxdb2-${INFLUXDB_VERSION}" &&     influxd version # buildkit
# Thu, 05 Nov 2026 19:18:53 GMT
ENV INFLUX_CLI_VERSION=2.8.0
# Thu, 05 Nov 2026 19:18:54 GMT
RUN case "$(apk --print-arch)" in       x86_64)  arch=amd64 ;;       aarch64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys       24C975CBA61A024EE1B631787C3D57159FC2F927 &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz"          -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc" &&     gpg --batch --verify "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc"                          "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz" &&     tar xzf "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz" -C /usr/local/bin ./influx &&     rm -rf "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz"            "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc" &&     influx version # buildkit
# Thu, 05 Nov 2026 19:18:54 GMT
RUN mkdir /docker-entrypoint-initdb.d &&     mkdir -p /var/lib/influxdb2 &&     chown -R influxdb:influxdb /var/lib/influxdb2 &&     mkdir -p /etc/influxdb2 &&     chown -R influxdb:influxdb /etc/influxdb2 # buildkit
# Thu, 05 Nov 2026 19:18:54 GMT
VOLUME [/var/lib/influxdb2 /etc/influxdb2]
# Thu, 05 Nov 2026 19:18:54 GMT
COPY default-config.yml /etc/defaults/influxdb2/config.yml # buildkit
# Thu, 05 Nov 2026 19:18:54 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Thu, 05 Nov 2026 19:18:54 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 05 Nov 2026 19:18:54 GMT
CMD ["influxd"]
# Thu, 05 Nov 2026 19:18:54 GMT
EXPOSE map[8086/tcp:{}]
# Thu, 05 Nov 2026 19:18:54 GMT
ENV INFLUX_CONFIGS_PATH=/etc/influxdb2/influx-configs
# Thu, 05 Nov 2026 19:18:54 GMT
ENV INFLUXD_INIT_PORT=9999
# Thu, 05 Nov 2026 19:18:54 GMT
ENV INFLUXD_INIT_PING_ATTEMPTS=600
# Thu, 05 Nov 2026 19:18:54 GMT
ENV DOCKER_INFLUXDB_INIT_CLI_CONFIG_NAME=default
```

-	Layers:
	-	`sha256:0aeae9e5c96856ad8a51ac2a81bf4ce73766c2199992b92fd9302dd7ec7a38de`  
		Last Modified: Thu, 05 Nov 2026 18:00:56 GMT  
		Size: 4.2 MB (4190221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4131515c613f51890d159ce7afc89bcdab0ff3c24425ee15b8ab721433c66ce8`  
		Last Modified: Thu, 05 Nov 2026 19:19:04 GMT  
		Size: 279.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e88883a4569b67dce6e580860d777277da902fbac005c9fa8755d07d040d31f2`  
		Last Modified: Thu, 05 Nov 2026 19:19:05 GMT  
		Size: 10.2 MB (10213517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:10ec01abdb9e6b874c28b9c1a839ca592833f7fa23f3885c49f127a499b4102b`  
		Last Modified: Thu, 05 Nov 2026 19:19:04 GMT  
		Size: 3.5 MB (3459172 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0516eeb9e9a8ca7aa7413c6084fd2847f3b3e59042674a81236418f0f3c28a47`  
		Last Modified: Thu, 05 Nov 2026 19:19:04 GMT  
		Size: 949.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8250470809a0674f8f32315cb290a9a78fa3d7fced58fc915de78c6afd65589`  
		Last Modified: Thu, 05 Nov 2026 19:19:07 GMT  
		Size: 53.6 MB (53636800 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bdb300e4d92bba56c2fd325c58eba9673bf755149470f732da4d114c45bfdca0`  
		Last Modified: Thu, 05 Nov 2026 19:19:06 GMT  
		Size: 11.5 MB (11480291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9de5bb693d8299b099eb2f8d9f1615ca1f792918463e3f4b708f57307cf5a649`  
		Last Modified: Thu, 05 Nov 2026 19:19:06 GMT  
		Size: 210.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:414012db316a40fb0a80ca297360c7b43e28b88a270a4ff38dc1e431710a06ac`  
		Last Modified: Thu, 05 Nov 2026 19:19:06 GMT  
		Size: 233.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:547789af4b759cdf5a383f72f4aea27f35834473cef782e0c2e85b19fc509c81`  
		Last Modified: Thu, 05 Nov 2026 19:19:07 GMT  
		Size: 6.8 KB (6777 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:2.9.1-alpine` - unknown; unknown

```console
$ docker pull influxdb@sha256:cfb1b89aed1fcaafe5c656d9363ee067e0a3f1f4fe78857763eff6677e8f3638
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **962.2 KB (962227 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1670c1d669486e5cd54ab375d1ec119320dbab3b7119a5f7253716c7dd9466ac`

```dockerfile
```

-	Layers:
	-	`sha256:d3fc397a20aa64768003548b0a42327a80effa60b169c173d300d808db84c1a0`  
		Last Modified: Thu, 05 Nov 2026 19:19:04 GMT  
		Size: 931.4 KB (931424 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f298778c8aaf6519084dfe5cf144fb46af7a44daf1c373b97595d5de6b46a51f`  
		Last Modified: Thu, 05 Nov 2026 19:19:04 GMT  
		Size: 30.8 KB (30803 bytes)  
		MIME: application/vnd.in-toto+json

## `influxdb:3-core`

```console
$ docker pull influxdb@sha256:99894fb21b9e988f24194a33801e375d94cd1c2fd9611ec248e76493eaed028f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `influxdb:3-core` - linux; amd64

```console
$ docker pull influxdb@sha256:54f7f3ea3d99dd56ebdbae05346dcfb2c9a7c551d74262cbfd67a2c18b0652aa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **156.7 MB (156741286 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:41c697ab1383f4ba18dc9d929f284e773982340c3963489019680e9043287d19`
-	Entrypoint: `["\/usr\/bin\/entrypoint.sh"]`
-	Default Command: `["influxdb3","serve"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:33 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:33 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:33 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:28:36 GMT
ADD file:386e8095830c34a79fdb0d6c794ef42edc41f22d265be423b66bf5f7812db703 in / 
# Mon, 14 Dec 2026 21:28:37 GMT
CMD ["/bin/bash"]
# Fri, 18 Dec 2026 00:00:35 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         ca-certificates         curl         gettext-base         gnupg         libssl3 &&     rm -rf /var/lib/apt/lists* # buildkit
# Fri, 18 Dec 2026 00:00:35 GMT
RUN groupadd --gid 1500 influxdb3 &&     useradd  --uid 1500 --gid influxdb3 --shell /bin/bash --create-home influxdb3 &&     mkdir -p /var/lib/influxdb3              /usr/lib/influxdb3              /plugins # buildkit
# Fri, 18 Dec 2026 00:00:42 GMT
ENV INFLUXDB_VERSION=3.12.4
# Fri, 18 Dec 2026 00:00:42 GMT
RUN case "$(dpkg --print-architecture)" in         amd64) ARCH=amd64 ;;         arm64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     tar --strip-components 1 -C /usr/lib/influxdb3 -xvf "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     mv /usr/lib/influxdb3/influxdb3 /usr/bin/influxdb3 &&     chown -R influxdb3:influxdb3 /var/lib/influxdb3 /plugins &&     chown -R root:root /usr/lib/influxdb3 &&     rm  "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" # buildkit
# Fri, 18 Dec 2026 00:00:42 GMT
COPY entrypoint.sh /usr/bin/entrypoint.sh # buildkit
# Fri, 18 Dec 2026 00:00:42 GMT
USER influxdb3
# Fri, 18 Dec 2026 00:00:42 GMT
RUN mkdir ~/.influxdb3 # buildkit
# Fri, 18 Dec 2026 00:00:42 GMT
ENV INFLUXDB3_PLUGIN_DIR=/plugins
# Fri, 18 Dec 2026 00:00:42 GMT
ENV INFLUXDB3_DATA_DIR=/home/influxdb3/.influxdb3
# Fri, 18 Dec 2026 00:00:42 GMT
ENV INFLUXDB3_SERVE_INVOCATION_METHOD=docker-hub
# Fri, 18 Dec 2026 00:00:42 GMT
ENV INFLUXDB_IOX_DB_DIR=/var/lib/influxdb3
# Fri, 18 Dec 2026 00:00:42 GMT
ENV INFLUXDB3_LOG_FILTER=info
# Fri, 18 Dec 2026 00:00:42 GMT
EXPOSE map[8181/tcp:{}]
# Fri, 18 Dec 2026 00:00:42 GMT
ENTRYPOINT ["/usr/bin/entrypoint.sh"]
# Fri, 18 Dec 2026 00:00:42 GMT
CMD ["influxdb3" "serve"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:35da7355b19c1a40d7ea8a2ae6b0b432672e501227c83a28bfb22b4fb177a336`  
		Last Modified: Fri, 18 Dec 2026 00:01:29 GMT  
		Size: 6.6 MB (6621817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d9bfc4816ab6ac4bb05cde174cb8bc39abce587b4c3c32811137a70f3256de42`  
		Last Modified: Fri, 18 Dec 2026 00:01:29 GMT  
		Size: 3.6 KB (3650 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d064dc51115128d84a650296bc543d0591579a91ca7e98eb3c0ffb468788e4e0`  
		Last Modified: Fri, 18 Dec 2026 00:01:32 GMT  
		Size: 120.3 MB (120319326 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:770f10276132b2b81f9de4e63bbc1078ebab4352cf7392e773da3583590a1f91`  
		Last Modified: Fri, 18 Dec 2026 00:01:29 GMT  
		Size: 519.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ec524016024e5531bcf4dd46ec857bd965599287b3648327b684eb139fd3bb8f`  
		Last Modified: Fri, 18 Dec 2026 00:01:30 GMT  
		Size: 149.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:3-core` - unknown; unknown

```console
$ docker pull influxdb@sha256:722a24cce178e7cb5de1aa2272fa8411444c9c54e2910f5353e5de90715a442f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2346934 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7ed7f9780b97839d7f1d7c39d140f4df3ca717a3b5f0873283e61b20cba6418a`

```dockerfile
```

-	Layers:
	-	`sha256:4af014a403da20341d476d6c44cf73189d99ed08d354b16f490380a566aed195`  
		Last Modified: Fri, 18 Dec 2026 00:01:29 GMT  
		Size: 2.3 MB (2329293 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1a7a981e8d193ef53d5072a765b6a3a61bf5b1b870987decbf5a6ee3372ef7ec`  
		Last Modified: Fri, 18 Dec 2026 00:01:29 GMT  
		Size: 17.6 KB (17641 bytes)  
		MIME: application/vnd.in-toto+json

### `influxdb:3-core` - linux; arm64 variant v8

```console
$ docker pull influxdb@sha256:d7f84d19ffb97dde74ed50e1671d1fe91113e7163f4bcee361dffdb207d80a29
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **146.3 MB (146274557 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8c4e83dcb5bff10549cd821f2db4e9df7e8698a7d3b4d58d327fdadef9631822`
-	Entrypoint: `["\/usr\/bin\/entrypoint.sh"]`
-	Default Command: `["influxdb3","serve"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:59 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:59 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:29:02 GMT
ADD file:4083c8fc46a7ac99a1dbd21c49b0aac6cbb5f4b22a18d9ea2e5006913a76784d in / 
# Mon, 14 Dec 2026 21:29:02 GMT
CMD ["/bin/bash"]
# Fri, 18 Dec 2026 00:00:35 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         ca-certificates         curl         gettext-base         gnupg         libssl3 &&     rm -rf /var/lib/apt/lists* # buildkit
# Fri, 18 Dec 2026 00:00:35 GMT
RUN groupadd --gid 1500 influxdb3 &&     useradd  --uid 1500 --gid influxdb3 --shell /bin/bash --create-home influxdb3 &&     mkdir -p /var/lib/influxdb3              /usr/lib/influxdb3              /plugins # buildkit
# Fri, 18 Dec 2026 00:00:42 GMT
ENV INFLUXDB_VERSION=3.12.4
# Fri, 18 Dec 2026 00:00:42 GMT
RUN case "$(dpkg --print-architecture)" in         amd64) ARCH=amd64 ;;         arm64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     tar --strip-components 1 -C /usr/lib/influxdb3 -xvf "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     mv /usr/lib/influxdb3/influxdb3 /usr/bin/influxdb3 &&     chown -R influxdb3:influxdb3 /var/lib/influxdb3 /plugins &&     chown -R root:root /usr/lib/influxdb3 &&     rm  "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" # buildkit
# Fri, 18 Dec 2026 00:00:42 GMT
COPY entrypoint.sh /usr/bin/entrypoint.sh # buildkit
# Fri, 18 Dec 2026 00:00:42 GMT
USER influxdb3
# Fri, 18 Dec 2026 00:00:43 GMT
RUN mkdir ~/.influxdb3 # buildkit
# Fri, 18 Dec 2026 00:00:43 GMT
ENV INFLUXDB3_PLUGIN_DIR=/plugins
# Fri, 18 Dec 2026 00:00:43 GMT
ENV INFLUXDB3_DATA_DIR=/home/influxdb3/.influxdb3
# Fri, 18 Dec 2026 00:00:43 GMT
ENV INFLUXDB3_SERVE_INVOCATION_METHOD=docker-hub
# Fri, 18 Dec 2026 00:00:43 GMT
ENV INFLUXDB_IOX_DB_DIR=/var/lib/influxdb3
# Fri, 18 Dec 2026 00:00:43 GMT
ENV INFLUXDB3_LOG_FILTER=info
# Fri, 18 Dec 2026 00:00:43 GMT
EXPOSE map[8181/tcp:{}]
# Fri, 18 Dec 2026 00:00:43 GMT
ENTRYPOINT ["/usr/bin/entrypoint.sh"]
# Fri, 18 Dec 2026 00:00:43 GMT
CMD ["influxdb3" "serve"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:75a49c3e3e62db16fc6bb89ec9895798644640cfd9e0d2568ccbc456fc62437a`  
		Last Modified: Fri, 18 Dec 2026 00:01:37 GMT  
		Size: 6.6 MB (6634010 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c25d0a958f949d9dd3facc516ac97e223522a16e0bc22649e55aa0ce954eea35`  
		Last Modified: Fri, 18 Dec 2026 00:01:36 GMT  
		Size: 3.7 KB (3651 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:814d2035fa03e014d9d0e50457dfb6bbae811ee9699fd02172eb12723106814c`  
		Last Modified: Fri, 18 Dec 2026 00:01:39 GMT  
		Size: 110.7 MB (110668512 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9c51cbbc9a47ea3c7f725b209acc41ef4da9b870ae2ac958a5e0acc1deba51f9`  
		Last Modified: Fri, 18 Dec 2026 00:01:36 GMT  
		Size: 519.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ec524016024e5531bcf4dd46ec857bd965599287b3648327b684eb139fd3bb8f`  
		Last Modified: Fri, 18 Dec 2026 00:01:30 GMT  
		Size: 149.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:3-core` - unknown; unknown

```console
$ docker pull influxdb@sha256:9c34dfcc7f352cfc11cf90c1ef8654f3335b624381146117b511f3fd07961510
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2348165 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0949f8c7be10d60f080877cfbeb077646948788ae974ed12e959ce07e7dd2bdf`

```dockerfile
```

-	Layers:
	-	`sha256:22a5ccc264281c75e7673b137018a67122b40cd0c5fdeed29ea6863307526945`  
		Last Modified: Fri, 18 Dec 2026 00:01:36 GMT  
		Size: 2.3 MB (2330375 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4d6f8d45216b1858eb7ba2ae02262d68fadbcf0709d10c3e2d45b79eb95c34ee`  
		Last Modified: Fri, 18 Dec 2026 00:01:36 GMT  
		Size: 17.8 KB (17790 bytes)  
		MIME: application/vnd.in-toto+json

## `influxdb:3-enterprise`

```console
$ docker pull influxdb@sha256:d221beef9ae181628c53fad858e7d619fc9fafd06d085f311b8c0e890d9f76b5
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `influxdb:3-enterprise` - linux; amd64

```console
$ docker pull influxdb@sha256:84eab979bbea75fd024ed9d8f78795b2aa8016ef351eaec1f1e5e3a3172d06f9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **205.4 MB (205374121 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6221bf5b63a9f724a9563698e4cdb566f1de3475bb1097106d989289a0eb7077`
-	Entrypoint: `["\/usr\/bin\/entrypoint.sh"]`
-	Default Command: `["influxdb3","serve"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:33 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:33 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:33 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:28:36 GMT
ADD file:386e8095830c34a79fdb0d6c794ef42edc41f22d265be423b66bf5f7812db703 in / 
# Mon, 14 Dec 2026 21:28:37 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 23:59:56 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         ca-certificates         curl         gettext-base         gnupg         libssl3 &&     rm -rf /var/lib/apt/lists* # buildkit
# Thu, 17 Dec 2026 23:59:56 GMT
RUN groupadd --gid 1500 influxdb3 &&     useradd  --uid 1500 --gid influxdb3 --shell /bin/bash --create-home influxdb3 &&     mkdir -p /var/lib/influxdb3              /usr/lib/influxdb3              /plugins # buildkit
# Fri, 18 Dec 2026 00:01:23 GMT
ENV INFLUXDB_VERSION=3.12.4
# Fri, 18 Dec 2026 00:01:23 GMT
RUN case "$(dpkg --print-architecture)" in         amd64) ARCH=amd64 ;;         arm64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     tar --strip-components 1 -C /usr/lib/influxdb3 -xvf "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     mv /usr/lib/influxdb3/influxdb3 /usr/bin/influxdb3 &&     chown -R influxdb3:influxdb3 /var/lib/influxdb3 /plugins &&     chown -R root:root /usr/lib/influxdb3 &&     rm  "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" # buildkit
# Fri, 18 Dec 2026 00:01:23 GMT
COPY entrypoint.sh /usr/bin/entrypoint.sh # buildkit
# Fri, 18 Dec 2026 00:01:23 GMT
USER influxdb3
# Fri, 18 Dec 2026 00:01:23 GMT
RUN mkdir ~/.influxdb3 # buildkit
# Fri, 18 Dec 2026 00:01:23 GMT
ENV INFLUXDB3_PLUGIN_DIR=/plugins
# Fri, 18 Dec 2026 00:01:23 GMT
ENV INFLUXDB3_DATA_DIR=/home/influxdb3/.influxdb3
# Fri, 18 Dec 2026 00:01:23 GMT
ENV INFLUXDB3_SERVE_INVOCATION_METHOD=docker-hub
# Fri, 18 Dec 2026 00:01:23 GMT
ENV INFLUXDB_IOX_DB_DIR=/var/lib/influxdb3
# Fri, 18 Dec 2026 00:01:23 GMT
ENV INFLUXDB3_LOG_FILTER=info
# Fri, 18 Dec 2026 00:01:23 GMT
EXPOSE map[8181/tcp:{}]
# Fri, 18 Dec 2026 00:01:23 GMT
ENTRYPOINT ["/usr/bin/entrypoint.sh"]
# Fri, 18 Dec 2026 00:01:23 GMT
CMD ["influxdb3" "serve"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c0299eb122e5a944987ba8c3400f9d072728a52e7f14e28e2ad54de8923b276b`  
		Last Modified: Fri, 18 Dec 2026 00:01:04 GMT  
		Size: 6.6 MB (6621770 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b64bf72d3f4c35f5269d788367f838baccda93d691bee146155365728a5e081e`  
		Last Modified: Fri, 18 Dec 2026 00:01:03 GMT  
		Size: 3.7 KB (3651 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d33519ea1463f94e778efe3212f55369d45f5a188995d53205aa52024eefdd4f`  
		Last Modified: Fri, 18 Dec 2026 00:02:16 GMT  
		Size: 169.0 MB (168952208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4779e8d6e867463d806bfd0b95f401db585addf7b43e434077d624d875303a2a`  
		Last Modified: Fri, 18 Dec 2026 00:02:13 GMT  
		Size: 518.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:658bfe03e0fb0f1ad182679947aa34d09bd6a74f01b8276b94e9fab5c147f1e4`  
		Last Modified: Fri, 18 Dec 2026 00:02:13 GMT  
		Size: 149.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:3-enterprise` - unknown; unknown

```console
$ docker pull influxdb@sha256:9bee8bcce9fbb9fed21d113ecc4cdcf0494b32d84ea6d38f4510a011d92cdd12
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2347161 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1984ac2e25384140d051730f6bef80748c1450fac6e136cfdf34db630b70f528`

```dockerfile
```

-	Layers:
	-	`sha256:69c1e5fce7eb433b8f38b88e4b6a371fa6217616fc10476763efae8dca4a94d1`  
		Last Modified: Fri, 18 Dec 2026 00:02:13 GMT  
		Size: 2.3 MB (2329341 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2f164afbe4a99166ec8ff16258d1a9f9ad4c139950fb06f381046e2dff6ae0ed`  
		Last Modified: Fri, 18 Dec 2026 00:02:13 GMT  
		Size: 17.8 KB (17820 bytes)  
		MIME: application/vnd.in-toto+json

### `influxdb:3-enterprise` - linux; arm64 variant v8

```console
$ docker pull influxdb@sha256:f593de10025f08854279f548bde3fd4d1fa452f6760c46f57591947ebb0c7c45
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **192.5 MB (192532300 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:69a27a660bd269965e4aae7a00e76baa14c6125fb30ffd581082723147dd65bb`
-	Entrypoint: `["\/usr\/bin\/entrypoint.sh"]`
-	Default Command: `["influxdb3","serve"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:59 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:59 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:29:02 GMT
ADD file:4083c8fc46a7ac99a1dbd21c49b0aac6cbb5f4b22a18d9ea2e5006913a76784d in / 
# Mon, 14 Dec 2026 21:29:02 GMT
CMD ["/bin/bash"]
# Fri, 18 Dec 2026 00:00:45 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         ca-certificates         curl         gettext-base         gnupg         libssl3 &&     rm -rf /var/lib/apt/lists* # buildkit
# Fri, 18 Dec 2026 00:00:45 GMT
RUN groupadd --gid 1500 influxdb3 &&     useradd  --uid 1500 --gid influxdb3 --shell /bin/bash --create-home influxdb3 &&     mkdir -p /var/lib/influxdb3              /usr/lib/influxdb3              /plugins # buildkit
# Fri, 18 Dec 2026 00:00:54 GMT
ENV INFLUXDB_VERSION=3.12.4
# Fri, 18 Dec 2026 00:00:54 GMT
RUN case "$(dpkg --print-architecture)" in         amd64) ARCH=amd64 ;;         arm64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     tar --strip-components 1 -C /usr/lib/influxdb3 -xvf "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     mv /usr/lib/influxdb3/influxdb3 /usr/bin/influxdb3 &&     chown -R influxdb3:influxdb3 /var/lib/influxdb3 /plugins &&     chown -R root:root /usr/lib/influxdb3 &&     rm  "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" # buildkit
# Fri, 18 Dec 2026 00:00:54 GMT
COPY entrypoint.sh /usr/bin/entrypoint.sh # buildkit
# Fri, 18 Dec 2026 00:00:54 GMT
USER influxdb3
# Fri, 18 Dec 2026 00:00:54 GMT
RUN mkdir ~/.influxdb3 # buildkit
# Fri, 18 Dec 2026 00:00:54 GMT
ENV INFLUXDB3_PLUGIN_DIR=/plugins
# Fri, 18 Dec 2026 00:00:54 GMT
ENV INFLUXDB3_DATA_DIR=/home/influxdb3/.influxdb3
# Fri, 18 Dec 2026 00:00:54 GMT
ENV INFLUXDB3_SERVE_INVOCATION_METHOD=docker-hub
# Fri, 18 Dec 2026 00:00:54 GMT
ENV INFLUXDB_IOX_DB_DIR=/var/lib/influxdb3
# Fri, 18 Dec 2026 00:00:54 GMT
ENV INFLUXDB3_LOG_FILTER=info
# Fri, 18 Dec 2026 00:00:54 GMT
EXPOSE map[8181/tcp:{}]
# Fri, 18 Dec 2026 00:00:54 GMT
ENTRYPOINT ["/usr/bin/entrypoint.sh"]
# Fri, 18 Dec 2026 00:00:54 GMT
CMD ["influxdb3" "serve"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:acf1a8e35b5d60d248ef99230efa2ddfaaa13f4923223518739a6b70a63d03b6`  
		Last Modified: Fri, 18 Dec 2026 00:01:42 GMT  
		Size: 6.6 MB (6633946 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61b4f56b75bc7d6fe495292aee75a1204bcd1ef09bea66ca261958bb8d5f30ba`  
		Last Modified: Fri, 18 Dec 2026 00:01:42 GMT  
		Size: 3.6 KB (3646 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:504492859fcf459374cc86fda521d0f9a2bbbf9b77220295b4b6b822368d7edc`  
		Last Modified: Fri, 18 Dec 2026 00:01:45 GMT  
		Size: 156.9 MB (156926322 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6ac1970c71de589418862d4d935e7197ff478aa3d340df9c8d9e80f5ea76556`  
		Last Modified: Fri, 18 Dec 2026 00:01:42 GMT  
		Size: 519.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e761422946b5b31bef1e79aa1bc4f9a45319d1866eadf828865e0e4973fb009`  
		Last Modified: Fri, 18 Dec 2026 00:01:43 GMT  
		Size: 151.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:3-enterprise` - unknown; unknown

```console
$ docker pull influxdb@sha256:89daf578315a294179683ffc36c903bb529b5504faaabf9c8eda021570300997
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2348393 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a6d34b51b3e300707556347db091d0211abef6ce6392b04944375dd299093ad6`

```dockerfile
```

-	Layers:
	-	`sha256:ea6fe5f97e5a7aba9c2628885c37d34223ad9d70b4299df587e2cdd6e0875451`  
		Last Modified: Fri, 18 Dec 2026 00:01:42 GMT  
		Size: 2.3 MB (2330423 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a4f19c9bd96c89ab16644ebd7db1e0dc4a855f6643b95c6175352abcc04d04d5`  
		Last Modified: Fri, 18 Dec 2026 00:01:42 GMT  
		Size: 18.0 KB (17970 bytes)  
		MIME: application/vnd.in-toto+json

## `influxdb:3.11-core`

```console
$ docker pull influxdb@sha256:4e2e800dd0f2de57d8e0683f70e95df8ddf5baffbcf790fb9368d63c2bec1b41
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `influxdb:3.11-core` - linux; amd64

```console
$ docker pull influxdb@sha256:4803ebfd7430c655d95fbe2f3770d0a00326086fc83316f8bcb73bfbaf538bfd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **141.8 MB (141806025 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:198bae034d1f8485bda8e0967471f312f5a09ba62d845e36ca55649d1afa9686`
-	Entrypoint: `["\/usr\/bin\/entrypoint.sh"]`
-	Default Command: `["influxdb3","serve"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:33 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:33 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:33 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:28:36 GMT
ADD file:386e8095830c34a79fdb0d6c794ef42edc41f22d265be423b66bf5f7812db703 in / 
# Mon, 14 Dec 2026 21:28:37 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 23:59:56 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         ca-certificates         curl         gettext-base         gnupg         libssl3 &&     rm -rf /var/lib/apt/lists* # buildkit
# Thu, 17 Dec 2026 23:59:56 GMT
RUN groupadd --gid 1500 influxdb3 &&     useradd  --uid 1500 --gid influxdb3 --shell /bin/bash --create-home influxdb3 &&     mkdir -p /var/lib/influxdb3              /usr/lib/influxdb3              /plugins # buildkit
# Fri, 18 Dec 2026 00:00:02 GMT
ENV INFLUXDB_VERSION=3.11.11
# Fri, 18 Dec 2026 00:00:02 GMT
RUN case "$(dpkg --print-architecture)" in         amd64) ARCH=amd64 ;;         arm64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     tar --strip-components 1 -C /usr/lib/influxdb3 -xvf "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     mv /usr/lib/influxdb3/influxdb3 /usr/bin/influxdb3 &&     chown -R influxdb3:influxdb3 /var/lib/influxdb3 /plugins &&     chown -R root:root /usr/lib/influxdb3 &&     rm  "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" # buildkit
# Fri, 18 Dec 2026 00:00:02 GMT
COPY entrypoint.sh /usr/bin/entrypoint.sh # buildkit
# Fri, 18 Dec 2026 00:00:02 GMT
USER influxdb3
# Fri, 18 Dec 2026 00:00:03 GMT
RUN mkdir ~/.influxdb3 # buildkit
# Fri, 18 Dec 2026 00:00:03 GMT
ENV INFLUXDB3_PLUGIN_DIR=/plugins
# Fri, 18 Dec 2026 00:00:03 GMT
ENV INFLUXDB3_DATA_DIR=/home/influxdb3/.influxdb3
# Fri, 18 Dec 2026 00:00:03 GMT
ENV INFLUXDB3_SERVE_INVOCATION_METHOD=docker-hub
# Fri, 18 Dec 2026 00:00:03 GMT
ENV INFLUXDB_IOX_DB_DIR=/var/lib/influxdb3
# Fri, 18 Dec 2026 00:00:03 GMT
ENV INFLUXDB3_LOG_FILTER=info
# Fri, 18 Dec 2026 00:00:03 GMT
EXPOSE map[8181/tcp:{}]
# Fri, 18 Dec 2026 00:00:03 GMT
ENTRYPOINT ["/usr/bin/entrypoint.sh"]
# Fri, 18 Dec 2026 00:00:03 GMT
CMD ["influxdb3" "serve"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c0299eb122e5a944987ba8c3400f9d072728a52e7f14e28e2ad54de8923b276b`  
		Last Modified: Fri, 18 Dec 2026 00:01:04 GMT  
		Size: 6.6 MB (6621770 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b64bf72d3f4c35f5269d788367f838baccda93d691bee146155365728a5e081e`  
		Last Modified: Fri, 18 Dec 2026 00:01:03 GMT  
		Size: 3.7 KB (3651 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55c60f68f7cdca0357ce58d36695b438b14d93a2d58b65da167b181e70805c79`  
		Last Modified: Fri, 18 Dec 2026 00:01:06 GMT  
		Size: 105.4 MB (105384109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:afc5d0f7e36bf7fd824d58c3babd3ba4e971ee74eab662c37e564a7c3f5a5e74`  
		Last Modified: Fri, 18 Dec 2026 00:01:03 GMT  
		Size: 521.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef439c002563ecf3cdf5f843dc3b08d9c7b48b7df66619c48284fc039075aa2d`  
		Last Modified: Fri, 18 Dec 2026 00:01:05 GMT  
		Size: 149.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:3.11-core` - unknown; unknown

```console
$ docker pull influxdb@sha256:508f0fb77e3ec34cd5cd0eba146b9e56706fff91c248e6bc6acb2bf303178d34
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2345742 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1f1806492e9e2949d26343b3eb0b7419a32dda07f453be9b640b0b409fcedca9`

```dockerfile
```

-	Layers:
	-	`sha256:cdeeb769307fea6700e7e16fa35a66ec8e2d03692c878d2e16e04b6feb7c5388`  
		Last Modified: Fri, 18 Dec 2026 00:01:04 GMT  
		Size: 2.3 MB (2328695 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a694caa46dbd79158ad0a59160a8e9e192d9da1cba9a6109a32a58746830e34c`  
		Last Modified: Fri, 18 Dec 2026 00:01:03 GMT  
		Size: 17.0 KB (17047 bytes)  
		MIME: application/vnd.in-toto+json

### `influxdb:3.11-core` - linux; arm64 variant v8

```console
$ docker pull influxdb@sha256:11fbcd3d36cff2ff058d970a4322537a89769064e2892183874f808686c8d433
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **132.0 MB (132006495 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:935525d75d7128dd5aa8b9ffb9c147fa8c42142d277ec66396a09e025ff0eaaf`
-	Entrypoint: `["\/usr\/bin\/entrypoint.sh"]`
-	Default Command: `["influxdb3","serve"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:59 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:59 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:29:02 GMT
ADD file:4083c8fc46a7ac99a1dbd21c49b0aac6cbb5f4b22a18d9ea2e5006913a76784d in / 
# Mon, 14 Dec 2026 21:29:02 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 23:59:42 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         ca-certificates         curl         gettext-base         gnupg         libssl3 &&     rm -rf /var/lib/apt/lists* # buildkit
# Thu, 17 Dec 2026 23:59:42 GMT
RUN groupadd --gid 1500 influxdb3 &&     useradd  --uid 1500 --gid influxdb3 --shell /bin/bash --create-home influxdb3 &&     mkdir -p /var/lib/influxdb3              /usr/lib/influxdb3              /plugins # buildkit
# Thu, 17 Dec 2026 23:59:48 GMT
ENV INFLUXDB_VERSION=3.11.11
# Thu, 17 Dec 2026 23:59:48 GMT
RUN case "$(dpkg --print-architecture)" in         amd64) ARCH=amd64 ;;         arm64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     tar --strip-components 1 -C /usr/lib/influxdb3 -xvf "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     mv /usr/lib/influxdb3/influxdb3 /usr/bin/influxdb3 &&     chown -R influxdb3:influxdb3 /var/lib/influxdb3 /plugins &&     chown -R root:root /usr/lib/influxdb3 &&     rm  "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" # buildkit
# Thu, 17 Dec 2026 23:59:48 GMT
COPY entrypoint.sh /usr/bin/entrypoint.sh # buildkit
# Thu, 17 Dec 2026 23:59:48 GMT
USER influxdb3
# Thu, 17 Dec 2026 23:59:48 GMT
RUN mkdir ~/.influxdb3 # buildkit
# Thu, 17 Dec 2026 23:59:48 GMT
ENV INFLUXDB3_PLUGIN_DIR=/plugins
# Thu, 17 Dec 2026 23:59:48 GMT
ENV INFLUXDB3_DATA_DIR=/home/influxdb3/.influxdb3
# Thu, 17 Dec 2026 23:59:48 GMT
ENV INFLUXDB3_SERVE_INVOCATION_METHOD=docker-hub
# Thu, 17 Dec 2026 23:59:48 GMT
ENV INFLUXDB_IOX_DB_DIR=/var/lib/influxdb3
# Thu, 17 Dec 2026 23:59:48 GMT
ENV INFLUXDB3_LOG_FILTER=info
# Thu, 17 Dec 2026 23:59:48 GMT
EXPOSE map[8181/tcp:{}]
# Thu, 17 Dec 2026 23:59:48 GMT
ENTRYPOINT ["/usr/bin/entrypoint.sh"]
# Thu, 17 Dec 2026 23:59:48 GMT
CMD ["influxdb3" "serve"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72f5a49b7210a74167b1fdf15549a9ec0951591b7d3134101ced3bd137e07a60`  
		Last Modified: Fri, 18 Dec 2026 00:00:32 GMT  
		Size: 6.6 MB (6633953 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:42c05888793f45af9d11914b7df2077582432be2322a7beb2f1514e510145633`  
		Last Modified: Fri, 18 Dec 2026 00:00:31 GMT  
		Size: 3.6 KB (3648 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9bf3843005ffa47892847b2d259d6c2c5a4a9f4ddb012c0ee0bfda49e4b8877e`  
		Last Modified: Fri, 18 Dec 2026 00:00:34 GMT  
		Size: 96.4 MB (96400510 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9f843ab37a999da28057c3f247850c764393bf0d52399f5d0b0157df17e3f911`  
		Last Modified: Fri, 18 Dec 2026 00:00:31 GMT  
		Size: 519.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:388d5f0dd367207f011c56394248e0a0ab8ac7dc5a8d76b6ed808d13e9ce30ac`  
		Last Modified: Fri, 18 Dec 2026 00:00:32 GMT  
		Size: 149.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:3.11-core` - unknown; unknown

```console
$ docker pull influxdb@sha256:4842fcd7087ba6c8a2203e50aa8c53316147b79c41db133dbaa091e37715e806
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2346924 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5520f6f6a5f1ec2249dc241051e78c3795dabe2f1311af7b590acf0e1fc8c996`

```dockerfile
```

-	Layers:
	-	`sha256:e4d755880ee711ac49791117418f92c8c046faa3751fc41fa8564d4efa1cec3a`  
		Last Modified: Fri, 18 Dec 2026 00:00:31 GMT  
		Size: 2.3 MB (2329753 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:29deb0c27e5b4fd768c2ae5dbd0457095e1d5cbc32b020a7b85ee6473ff88080`  
		Last Modified: Fri, 18 Dec 2026 00:00:31 GMT  
		Size: 17.2 KB (17171 bytes)  
		MIME: application/vnd.in-toto+json

## `influxdb:3.11-enterprise`

```console
$ docker pull influxdb@sha256:e53922580181c1e8ca204d3e4b6845887128e0f667455a959d61ab651d494d84
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `influxdb:3.11-enterprise` - linux; amd64

```console
$ docker pull influxdb@sha256:0de80dff57405812e96eb29d0362c6f896c18d5b7a5739b5c7b6ed55c426b969
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **176.6 MB (176617782 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b39dd6171e8084abef82aaeabcb000f131d34b8c6c0a6e5a5dcc5da96af92a81`
-	Entrypoint: `["\/usr\/bin\/entrypoint.sh"]`
-	Default Command: `["influxdb3","serve"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:33 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:33 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:33 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:28:36 GMT
ADD file:386e8095830c34a79fdb0d6c794ef42edc41f22d265be423b66bf5f7812db703 in / 
# Mon, 14 Dec 2026 21:28:37 GMT
CMD ["/bin/bash"]
# Fri, 18 Dec 2026 00:00:31 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         ca-certificates         curl         gettext-base         gnupg         libssl3 &&     rm -rf /var/lib/apt/lists* # buildkit
# Fri, 18 Dec 2026 00:00:31 GMT
RUN groupadd --gid 1500 influxdb3 &&     useradd  --uid 1500 --gid influxdb3 --shell /bin/bash --create-home influxdb3 &&     mkdir -p /var/lib/influxdb3              /usr/lib/influxdb3              /plugins # buildkit
# Fri, 18 Dec 2026 00:00:39 GMT
ENV INFLUXDB_VERSION=3.11.11
# Fri, 18 Dec 2026 00:00:39 GMT
RUN case "$(dpkg --print-architecture)" in         amd64) ARCH=amd64 ;;         arm64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     tar --strip-components 1 -C /usr/lib/influxdb3 -xvf "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     mv /usr/lib/influxdb3/influxdb3 /usr/bin/influxdb3 &&     chown -R influxdb3:influxdb3 /var/lib/influxdb3 /plugins &&     chown -R root:root /usr/lib/influxdb3 &&     rm  "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" # buildkit
# Fri, 18 Dec 2026 00:00:39 GMT
COPY entrypoint.sh /usr/bin/entrypoint.sh # buildkit
# Fri, 18 Dec 2026 00:00:39 GMT
USER influxdb3
# Fri, 18 Dec 2026 00:00:39 GMT
RUN mkdir ~/.influxdb3 # buildkit
# Fri, 18 Dec 2026 00:00:39 GMT
ENV INFLUXDB3_PLUGIN_DIR=/plugins
# Fri, 18 Dec 2026 00:00:39 GMT
ENV INFLUXDB3_DATA_DIR=/home/influxdb3/.influxdb3
# Fri, 18 Dec 2026 00:00:39 GMT
ENV INFLUXDB3_SERVE_INVOCATION_METHOD=docker-hub
# Fri, 18 Dec 2026 00:00:39 GMT
ENV INFLUXDB_IOX_DB_DIR=/var/lib/influxdb3
# Fri, 18 Dec 2026 00:00:39 GMT
ENV INFLUXDB3_LOG_FILTER=info
# Fri, 18 Dec 2026 00:00:39 GMT
EXPOSE map[8181/tcp:{}]
# Fri, 18 Dec 2026 00:00:39 GMT
ENTRYPOINT ["/usr/bin/entrypoint.sh"]
# Fri, 18 Dec 2026 00:00:39 GMT
CMD ["influxdb3" "serve"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d74d85f1213c216e2fbd071c06cf1738a7997469e1011522a0d5f22d9c80cadd`  
		Last Modified: Fri, 18 Dec 2026 00:01:30 GMT  
		Size: 6.6 MB (6621744 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0a76e2beabe7a54dab9e22ddbe66f9318c720df687f9160553bc242618e973c5`  
		Last Modified: Fri, 18 Dec 2026 00:01:30 GMT  
		Size: 3.6 KB (3648 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:770410cd429bcf76983cda81111496b80d74dcbd8692155c3c5166e865fceb42`  
		Last Modified: Fri, 18 Dec 2026 00:01:33 GMT  
		Size: 140.2 MB (140195897 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fee04e0880edc9aa0f63ce4fe3fb0cffe578292c469b7c15c5bc7ddc99b710d5`  
		Last Modified: Fri, 18 Dec 2026 00:01:30 GMT  
		Size: 519.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bdd14bea9c131783d38d43a19d749f20ec0cd7e2085190384631067f094b9564`  
		Last Modified: Fri, 18 Dec 2026 00:01:31 GMT  
		Size: 149.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:3.11-enterprise` - unknown; unknown

```console
$ docker pull influxdb@sha256:e66f2e051620be03772ea73447997a551374713ded941cc4ec4c576f7303358a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2345923 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bcaf73cf3bb2bf06a23c2389b6cbd58f11ae0af41a1fb6ceb2fef362e48a6579`

```dockerfile
```

-	Layers:
	-	`sha256:a8d6a275b3deb61057493036677c18e5ee0e7e8d219d29fb5010c497069ae458`  
		Last Modified: Fri, 18 Dec 2026 00:01:30 GMT  
		Size: 2.3 MB (2328719 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1a400009d45cfeb51b7519afb68d9a747f4b2cef0b3336a8b9946c99497fcd1b`  
		Last Modified: Fri, 18 Dec 2026 00:01:30 GMT  
		Size: 17.2 KB (17204 bytes)  
		MIME: application/vnd.in-toto+json

### `influxdb:3.11-enterprise` - linux; arm64 variant v8

```console
$ docker pull influxdb@sha256:c63dbb13d9124995a244575b9b95f8cdec9b9cd15c8da875ccaf3ccd067aca1d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **166.2 MB (166159721 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:72b9ed8c19d81b3005c75076b21d803d2250c213b4c9ad03342aadd8055407cf`
-	Entrypoint: `["\/usr\/bin\/entrypoint.sh"]`
-	Default Command: `["influxdb3","serve"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:59 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:59 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:29:02 GMT
ADD file:4083c8fc46a7ac99a1dbd21c49b0aac6cbb5f4b22a18d9ea2e5006913a76784d in / 
# Mon, 14 Dec 2026 21:29:02 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 23:59:54 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         ca-certificates         curl         gettext-base         gnupg         libssl3 &&     rm -rf /var/lib/apt/lists* # buildkit
# Thu, 17 Dec 2026 23:59:54 GMT
RUN groupadd --gid 1500 influxdb3 &&     useradd  --uid 1500 --gid influxdb3 --shell /bin/bash --create-home influxdb3 &&     mkdir -p /var/lib/influxdb3              /usr/lib/influxdb3              /plugins # buildkit
# Fri, 18 Dec 2026 00:00:02 GMT
ENV INFLUXDB_VERSION=3.11.11
# Fri, 18 Dec 2026 00:00:02 GMT
RUN case "$(dpkg --print-architecture)" in         amd64) ARCH=amd64 ;;         arm64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     tar --strip-components 1 -C /usr/lib/influxdb3 -xvf "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     mv /usr/lib/influxdb3/influxdb3 /usr/bin/influxdb3 &&     chown -R influxdb3:influxdb3 /var/lib/influxdb3 /plugins &&     chown -R root:root /usr/lib/influxdb3 &&     rm  "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" # buildkit
# Fri, 18 Dec 2026 00:00:02 GMT
COPY entrypoint.sh /usr/bin/entrypoint.sh # buildkit
# Fri, 18 Dec 2026 00:00:02 GMT
USER influxdb3
# Fri, 18 Dec 2026 00:00:02 GMT
RUN mkdir ~/.influxdb3 # buildkit
# Fri, 18 Dec 2026 00:00:02 GMT
ENV INFLUXDB3_PLUGIN_DIR=/plugins
# Fri, 18 Dec 2026 00:00:02 GMT
ENV INFLUXDB3_DATA_DIR=/home/influxdb3/.influxdb3
# Fri, 18 Dec 2026 00:00:02 GMT
ENV INFLUXDB3_SERVE_INVOCATION_METHOD=docker-hub
# Fri, 18 Dec 2026 00:00:02 GMT
ENV INFLUXDB_IOX_DB_DIR=/var/lib/influxdb3
# Fri, 18 Dec 2026 00:00:02 GMT
ENV INFLUXDB3_LOG_FILTER=info
# Fri, 18 Dec 2026 00:00:02 GMT
EXPOSE map[8181/tcp:{}]
# Fri, 18 Dec 2026 00:00:02 GMT
ENTRYPOINT ["/usr/bin/entrypoint.sh"]
# Fri, 18 Dec 2026 00:00:02 GMT
CMD ["influxdb3" "serve"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c100857aa38865447193334fb9a60da34a4c8f8c2da752ba699b0afa60a7821c`  
		Last Modified: Fri, 18 Dec 2026 00:01:06 GMT  
		Size: 6.6 MB (6633892 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:089ad69aa884b7660a0ecc38da5cc0056346cfe09f9d66c5882b5cc88c84b6a9`  
		Last Modified: Fri, 18 Dec 2026 00:01:06 GMT  
		Size: 3.6 KB (3646 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c9aa7001278723bec1ce58ad01f9877f0fe7d5592c8f8181f251a2058188bcc9`  
		Last Modified: Fri, 18 Dec 2026 00:01:09 GMT  
		Size: 130.6 MB (130553798 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7679eff910a9beacc16d22634c8150dc4d3c9c0c025d2fbc544c250275f96882`  
		Last Modified: Fri, 18 Dec 2026 00:01:06 GMT  
		Size: 519.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9cbd223405bac07d09100041d917d1adcbbf7204177ed012d856a2adfb2a4ec6`  
		Last Modified: Fri, 18 Dec 2026 00:01:07 GMT  
		Size: 150.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:3.11-enterprise` - unknown; unknown

```console
$ docker pull influxdb@sha256:903090371afc01dffc080eee64034457ce6d272e1bebc180a6d2bdbd402a9a23
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2347107 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d3dc0b6420b525f0695bb28d95e7da083881dd11ad883276ad0e65ae100d9ee9`

```dockerfile
```

-	Layers:
	-	`sha256:dfc7eabd10cffc2b8bdc44969ac565471da915666723684df65d71c099f51c57`  
		Last Modified: Fri, 18 Dec 2026 00:01:06 GMT  
		Size: 2.3 MB (2329777 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:58b383c71f7c021e33343321729f3ca1404afdccaf18fd64158faa9e035af1a1`  
		Last Modified: Fri, 18 Dec 2026 00:01:06 GMT  
		Size: 17.3 KB (17330 bytes)  
		MIME: application/vnd.in-toto+json

## `influxdb:3.11.11-core`

```console
$ docker pull influxdb@sha256:4e2e800dd0f2de57d8e0683f70e95df8ddf5baffbcf790fb9368d63c2bec1b41
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `influxdb:3.11.11-core` - linux; amd64

```console
$ docker pull influxdb@sha256:4803ebfd7430c655d95fbe2f3770d0a00326086fc83316f8bcb73bfbaf538bfd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **141.8 MB (141806025 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:198bae034d1f8485bda8e0967471f312f5a09ba62d845e36ca55649d1afa9686`
-	Entrypoint: `["\/usr\/bin\/entrypoint.sh"]`
-	Default Command: `["influxdb3","serve"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:33 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:33 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:33 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:28:36 GMT
ADD file:386e8095830c34a79fdb0d6c794ef42edc41f22d265be423b66bf5f7812db703 in / 
# Mon, 14 Dec 2026 21:28:37 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 23:59:56 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         ca-certificates         curl         gettext-base         gnupg         libssl3 &&     rm -rf /var/lib/apt/lists* # buildkit
# Thu, 17 Dec 2026 23:59:56 GMT
RUN groupadd --gid 1500 influxdb3 &&     useradd  --uid 1500 --gid influxdb3 --shell /bin/bash --create-home influxdb3 &&     mkdir -p /var/lib/influxdb3              /usr/lib/influxdb3              /plugins # buildkit
# Fri, 18 Dec 2026 00:00:02 GMT
ENV INFLUXDB_VERSION=3.11.11
# Fri, 18 Dec 2026 00:00:02 GMT
RUN case "$(dpkg --print-architecture)" in         amd64) ARCH=amd64 ;;         arm64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     tar --strip-components 1 -C /usr/lib/influxdb3 -xvf "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     mv /usr/lib/influxdb3/influxdb3 /usr/bin/influxdb3 &&     chown -R influxdb3:influxdb3 /var/lib/influxdb3 /plugins &&     chown -R root:root /usr/lib/influxdb3 &&     rm  "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" # buildkit
# Fri, 18 Dec 2026 00:00:02 GMT
COPY entrypoint.sh /usr/bin/entrypoint.sh # buildkit
# Fri, 18 Dec 2026 00:00:02 GMT
USER influxdb3
# Fri, 18 Dec 2026 00:00:03 GMT
RUN mkdir ~/.influxdb3 # buildkit
# Fri, 18 Dec 2026 00:00:03 GMT
ENV INFLUXDB3_PLUGIN_DIR=/plugins
# Fri, 18 Dec 2026 00:00:03 GMT
ENV INFLUXDB3_DATA_DIR=/home/influxdb3/.influxdb3
# Fri, 18 Dec 2026 00:00:03 GMT
ENV INFLUXDB3_SERVE_INVOCATION_METHOD=docker-hub
# Fri, 18 Dec 2026 00:00:03 GMT
ENV INFLUXDB_IOX_DB_DIR=/var/lib/influxdb3
# Fri, 18 Dec 2026 00:00:03 GMT
ENV INFLUXDB3_LOG_FILTER=info
# Fri, 18 Dec 2026 00:00:03 GMT
EXPOSE map[8181/tcp:{}]
# Fri, 18 Dec 2026 00:00:03 GMT
ENTRYPOINT ["/usr/bin/entrypoint.sh"]
# Fri, 18 Dec 2026 00:00:03 GMT
CMD ["influxdb3" "serve"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c0299eb122e5a944987ba8c3400f9d072728a52e7f14e28e2ad54de8923b276b`  
		Last Modified: Fri, 18 Dec 2026 00:01:04 GMT  
		Size: 6.6 MB (6621770 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b64bf72d3f4c35f5269d788367f838baccda93d691bee146155365728a5e081e`  
		Last Modified: Fri, 18 Dec 2026 00:01:03 GMT  
		Size: 3.7 KB (3651 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55c60f68f7cdca0357ce58d36695b438b14d93a2d58b65da167b181e70805c79`  
		Last Modified: Fri, 18 Dec 2026 00:01:06 GMT  
		Size: 105.4 MB (105384109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:afc5d0f7e36bf7fd824d58c3babd3ba4e971ee74eab662c37e564a7c3f5a5e74`  
		Last Modified: Fri, 18 Dec 2026 00:01:03 GMT  
		Size: 521.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef439c002563ecf3cdf5f843dc3b08d9c7b48b7df66619c48284fc039075aa2d`  
		Last Modified: Fri, 18 Dec 2026 00:01:05 GMT  
		Size: 149.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:3.11.11-core` - unknown; unknown

```console
$ docker pull influxdb@sha256:508f0fb77e3ec34cd5cd0eba146b9e56706fff91c248e6bc6acb2bf303178d34
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2345742 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1f1806492e9e2949d26343b3eb0b7419a32dda07f453be9b640b0b409fcedca9`

```dockerfile
```

-	Layers:
	-	`sha256:cdeeb769307fea6700e7e16fa35a66ec8e2d03692c878d2e16e04b6feb7c5388`  
		Last Modified: Fri, 18 Dec 2026 00:01:04 GMT  
		Size: 2.3 MB (2328695 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a694caa46dbd79158ad0a59160a8e9e192d9da1cba9a6109a32a58746830e34c`  
		Last Modified: Fri, 18 Dec 2026 00:01:03 GMT  
		Size: 17.0 KB (17047 bytes)  
		MIME: application/vnd.in-toto+json

### `influxdb:3.11.11-core` - linux; arm64 variant v8

```console
$ docker pull influxdb@sha256:11fbcd3d36cff2ff058d970a4322537a89769064e2892183874f808686c8d433
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **132.0 MB (132006495 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:935525d75d7128dd5aa8b9ffb9c147fa8c42142d277ec66396a09e025ff0eaaf`
-	Entrypoint: `["\/usr\/bin\/entrypoint.sh"]`
-	Default Command: `["influxdb3","serve"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:59 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:59 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:29:02 GMT
ADD file:4083c8fc46a7ac99a1dbd21c49b0aac6cbb5f4b22a18d9ea2e5006913a76784d in / 
# Mon, 14 Dec 2026 21:29:02 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 23:59:42 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         ca-certificates         curl         gettext-base         gnupg         libssl3 &&     rm -rf /var/lib/apt/lists* # buildkit
# Thu, 17 Dec 2026 23:59:42 GMT
RUN groupadd --gid 1500 influxdb3 &&     useradd  --uid 1500 --gid influxdb3 --shell /bin/bash --create-home influxdb3 &&     mkdir -p /var/lib/influxdb3              /usr/lib/influxdb3              /plugins # buildkit
# Thu, 17 Dec 2026 23:59:48 GMT
ENV INFLUXDB_VERSION=3.11.11
# Thu, 17 Dec 2026 23:59:48 GMT
RUN case "$(dpkg --print-architecture)" in         amd64) ARCH=amd64 ;;         arm64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     tar --strip-components 1 -C /usr/lib/influxdb3 -xvf "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     mv /usr/lib/influxdb3/influxdb3 /usr/bin/influxdb3 &&     chown -R influxdb3:influxdb3 /var/lib/influxdb3 /plugins &&     chown -R root:root /usr/lib/influxdb3 &&     rm  "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" # buildkit
# Thu, 17 Dec 2026 23:59:48 GMT
COPY entrypoint.sh /usr/bin/entrypoint.sh # buildkit
# Thu, 17 Dec 2026 23:59:48 GMT
USER influxdb3
# Thu, 17 Dec 2026 23:59:48 GMT
RUN mkdir ~/.influxdb3 # buildkit
# Thu, 17 Dec 2026 23:59:48 GMT
ENV INFLUXDB3_PLUGIN_DIR=/plugins
# Thu, 17 Dec 2026 23:59:48 GMT
ENV INFLUXDB3_DATA_DIR=/home/influxdb3/.influxdb3
# Thu, 17 Dec 2026 23:59:48 GMT
ENV INFLUXDB3_SERVE_INVOCATION_METHOD=docker-hub
# Thu, 17 Dec 2026 23:59:48 GMT
ENV INFLUXDB_IOX_DB_DIR=/var/lib/influxdb3
# Thu, 17 Dec 2026 23:59:48 GMT
ENV INFLUXDB3_LOG_FILTER=info
# Thu, 17 Dec 2026 23:59:48 GMT
EXPOSE map[8181/tcp:{}]
# Thu, 17 Dec 2026 23:59:48 GMT
ENTRYPOINT ["/usr/bin/entrypoint.sh"]
# Thu, 17 Dec 2026 23:59:48 GMT
CMD ["influxdb3" "serve"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72f5a49b7210a74167b1fdf15549a9ec0951591b7d3134101ced3bd137e07a60`  
		Last Modified: Fri, 18 Dec 2026 00:00:32 GMT  
		Size: 6.6 MB (6633953 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:42c05888793f45af9d11914b7df2077582432be2322a7beb2f1514e510145633`  
		Last Modified: Fri, 18 Dec 2026 00:00:31 GMT  
		Size: 3.6 KB (3648 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9bf3843005ffa47892847b2d259d6c2c5a4a9f4ddb012c0ee0bfda49e4b8877e`  
		Last Modified: Fri, 18 Dec 2026 00:00:34 GMT  
		Size: 96.4 MB (96400510 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9f843ab37a999da28057c3f247850c764393bf0d52399f5d0b0157df17e3f911`  
		Last Modified: Fri, 18 Dec 2026 00:00:31 GMT  
		Size: 519.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:388d5f0dd367207f011c56394248e0a0ab8ac7dc5a8d76b6ed808d13e9ce30ac`  
		Last Modified: Fri, 18 Dec 2026 00:00:32 GMT  
		Size: 149.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:3.11.11-core` - unknown; unknown

```console
$ docker pull influxdb@sha256:4842fcd7087ba6c8a2203e50aa8c53316147b79c41db133dbaa091e37715e806
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2346924 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5520f6f6a5f1ec2249dc241051e78c3795dabe2f1311af7b590acf0e1fc8c996`

```dockerfile
```

-	Layers:
	-	`sha256:e4d755880ee711ac49791117418f92c8c046faa3751fc41fa8564d4efa1cec3a`  
		Last Modified: Fri, 18 Dec 2026 00:00:31 GMT  
		Size: 2.3 MB (2329753 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:29deb0c27e5b4fd768c2ae5dbd0457095e1d5cbc32b020a7b85ee6473ff88080`  
		Last Modified: Fri, 18 Dec 2026 00:00:31 GMT  
		Size: 17.2 KB (17171 bytes)  
		MIME: application/vnd.in-toto+json

## `influxdb:3.11.11-enterprise`

```console
$ docker pull influxdb@sha256:e53922580181c1e8ca204d3e4b6845887128e0f667455a959d61ab651d494d84
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `influxdb:3.11.11-enterprise` - linux; amd64

```console
$ docker pull influxdb@sha256:0de80dff57405812e96eb29d0362c6f896c18d5b7a5739b5c7b6ed55c426b969
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **176.6 MB (176617782 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b39dd6171e8084abef82aaeabcb000f131d34b8c6c0a6e5a5dcc5da96af92a81`
-	Entrypoint: `["\/usr\/bin\/entrypoint.sh"]`
-	Default Command: `["influxdb3","serve"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:33 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:33 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:33 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:28:36 GMT
ADD file:386e8095830c34a79fdb0d6c794ef42edc41f22d265be423b66bf5f7812db703 in / 
# Mon, 14 Dec 2026 21:28:37 GMT
CMD ["/bin/bash"]
# Fri, 18 Dec 2026 00:00:31 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         ca-certificates         curl         gettext-base         gnupg         libssl3 &&     rm -rf /var/lib/apt/lists* # buildkit
# Fri, 18 Dec 2026 00:00:31 GMT
RUN groupadd --gid 1500 influxdb3 &&     useradd  --uid 1500 --gid influxdb3 --shell /bin/bash --create-home influxdb3 &&     mkdir -p /var/lib/influxdb3              /usr/lib/influxdb3              /plugins # buildkit
# Fri, 18 Dec 2026 00:00:39 GMT
ENV INFLUXDB_VERSION=3.11.11
# Fri, 18 Dec 2026 00:00:39 GMT
RUN case "$(dpkg --print-architecture)" in         amd64) ARCH=amd64 ;;         arm64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     tar --strip-components 1 -C /usr/lib/influxdb3 -xvf "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     mv /usr/lib/influxdb3/influxdb3 /usr/bin/influxdb3 &&     chown -R influxdb3:influxdb3 /var/lib/influxdb3 /plugins &&     chown -R root:root /usr/lib/influxdb3 &&     rm  "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" # buildkit
# Fri, 18 Dec 2026 00:00:39 GMT
COPY entrypoint.sh /usr/bin/entrypoint.sh # buildkit
# Fri, 18 Dec 2026 00:00:39 GMT
USER influxdb3
# Fri, 18 Dec 2026 00:00:39 GMT
RUN mkdir ~/.influxdb3 # buildkit
# Fri, 18 Dec 2026 00:00:39 GMT
ENV INFLUXDB3_PLUGIN_DIR=/plugins
# Fri, 18 Dec 2026 00:00:39 GMT
ENV INFLUXDB3_DATA_DIR=/home/influxdb3/.influxdb3
# Fri, 18 Dec 2026 00:00:39 GMT
ENV INFLUXDB3_SERVE_INVOCATION_METHOD=docker-hub
# Fri, 18 Dec 2026 00:00:39 GMT
ENV INFLUXDB_IOX_DB_DIR=/var/lib/influxdb3
# Fri, 18 Dec 2026 00:00:39 GMT
ENV INFLUXDB3_LOG_FILTER=info
# Fri, 18 Dec 2026 00:00:39 GMT
EXPOSE map[8181/tcp:{}]
# Fri, 18 Dec 2026 00:00:39 GMT
ENTRYPOINT ["/usr/bin/entrypoint.sh"]
# Fri, 18 Dec 2026 00:00:39 GMT
CMD ["influxdb3" "serve"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d74d85f1213c216e2fbd071c06cf1738a7997469e1011522a0d5f22d9c80cadd`  
		Last Modified: Fri, 18 Dec 2026 00:01:30 GMT  
		Size: 6.6 MB (6621744 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0a76e2beabe7a54dab9e22ddbe66f9318c720df687f9160553bc242618e973c5`  
		Last Modified: Fri, 18 Dec 2026 00:01:30 GMT  
		Size: 3.6 KB (3648 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:770410cd429bcf76983cda81111496b80d74dcbd8692155c3c5166e865fceb42`  
		Last Modified: Fri, 18 Dec 2026 00:01:33 GMT  
		Size: 140.2 MB (140195897 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fee04e0880edc9aa0f63ce4fe3fb0cffe578292c469b7c15c5bc7ddc99b710d5`  
		Last Modified: Fri, 18 Dec 2026 00:01:30 GMT  
		Size: 519.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bdd14bea9c131783d38d43a19d749f20ec0cd7e2085190384631067f094b9564`  
		Last Modified: Fri, 18 Dec 2026 00:01:31 GMT  
		Size: 149.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:3.11.11-enterprise` - unknown; unknown

```console
$ docker pull influxdb@sha256:e66f2e051620be03772ea73447997a551374713ded941cc4ec4c576f7303358a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2345923 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bcaf73cf3bb2bf06a23c2389b6cbd58f11ae0af41a1fb6ceb2fef362e48a6579`

```dockerfile
```

-	Layers:
	-	`sha256:a8d6a275b3deb61057493036677c18e5ee0e7e8d219d29fb5010c497069ae458`  
		Last Modified: Fri, 18 Dec 2026 00:01:30 GMT  
		Size: 2.3 MB (2328719 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1a400009d45cfeb51b7519afb68d9a747f4b2cef0b3336a8b9946c99497fcd1b`  
		Last Modified: Fri, 18 Dec 2026 00:01:30 GMT  
		Size: 17.2 KB (17204 bytes)  
		MIME: application/vnd.in-toto+json

### `influxdb:3.11.11-enterprise` - linux; arm64 variant v8

```console
$ docker pull influxdb@sha256:c63dbb13d9124995a244575b9b95f8cdec9b9cd15c8da875ccaf3ccd067aca1d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **166.2 MB (166159721 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:72b9ed8c19d81b3005c75076b21d803d2250c213b4c9ad03342aadd8055407cf`
-	Entrypoint: `["\/usr\/bin\/entrypoint.sh"]`
-	Default Command: `["influxdb3","serve"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:59 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:59 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:29:02 GMT
ADD file:4083c8fc46a7ac99a1dbd21c49b0aac6cbb5f4b22a18d9ea2e5006913a76784d in / 
# Mon, 14 Dec 2026 21:29:02 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 23:59:54 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         ca-certificates         curl         gettext-base         gnupg         libssl3 &&     rm -rf /var/lib/apt/lists* # buildkit
# Thu, 17 Dec 2026 23:59:54 GMT
RUN groupadd --gid 1500 influxdb3 &&     useradd  --uid 1500 --gid influxdb3 --shell /bin/bash --create-home influxdb3 &&     mkdir -p /var/lib/influxdb3              /usr/lib/influxdb3              /plugins # buildkit
# Fri, 18 Dec 2026 00:00:02 GMT
ENV INFLUXDB_VERSION=3.11.11
# Fri, 18 Dec 2026 00:00:02 GMT
RUN case "$(dpkg --print-architecture)" in         amd64) ARCH=amd64 ;;         arm64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     tar --strip-components 1 -C /usr/lib/influxdb3 -xvf "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     mv /usr/lib/influxdb3/influxdb3 /usr/bin/influxdb3 &&     chown -R influxdb3:influxdb3 /var/lib/influxdb3 /plugins &&     chown -R root:root /usr/lib/influxdb3 &&     rm  "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" # buildkit
# Fri, 18 Dec 2026 00:00:02 GMT
COPY entrypoint.sh /usr/bin/entrypoint.sh # buildkit
# Fri, 18 Dec 2026 00:00:02 GMT
USER influxdb3
# Fri, 18 Dec 2026 00:00:02 GMT
RUN mkdir ~/.influxdb3 # buildkit
# Fri, 18 Dec 2026 00:00:02 GMT
ENV INFLUXDB3_PLUGIN_DIR=/plugins
# Fri, 18 Dec 2026 00:00:02 GMT
ENV INFLUXDB3_DATA_DIR=/home/influxdb3/.influxdb3
# Fri, 18 Dec 2026 00:00:02 GMT
ENV INFLUXDB3_SERVE_INVOCATION_METHOD=docker-hub
# Fri, 18 Dec 2026 00:00:02 GMT
ENV INFLUXDB_IOX_DB_DIR=/var/lib/influxdb3
# Fri, 18 Dec 2026 00:00:02 GMT
ENV INFLUXDB3_LOG_FILTER=info
# Fri, 18 Dec 2026 00:00:02 GMT
EXPOSE map[8181/tcp:{}]
# Fri, 18 Dec 2026 00:00:02 GMT
ENTRYPOINT ["/usr/bin/entrypoint.sh"]
# Fri, 18 Dec 2026 00:00:02 GMT
CMD ["influxdb3" "serve"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c100857aa38865447193334fb9a60da34a4c8f8c2da752ba699b0afa60a7821c`  
		Last Modified: Fri, 18 Dec 2026 00:01:06 GMT  
		Size: 6.6 MB (6633892 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:089ad69aa884b7660a0ecc38da5cc0056346cfe09f9d66c5882b5cc88c84b6a9`  
		Last Modified: Fri, 18 Dec 2026 00:01:06 GMT  
		Size: 3.6 KB (3646 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c9aa7001278723bec1ce58ad01f9877f0fe7d5592c8f8181f251a2058188bcc9`  
		Last Modified: Fri, 18 Dec 2026 00:01:09 GMT  
		Size: 130.6 MB (130553798 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7679eff910a9beacc16d22634c8150dc4d3c9c0c025d2fbc544c250275f96882`  
		Last Modified: Fri, 18 Dec 2026 00:01:06 GMT  
		Size: 519.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9cbd223405bac07d09100041d917d1adcbbf7204177ed012d856a2adfb2a4ec6`  
		Last Modified: Fri, 18 Dec 2026 00:01:07 GMT  
		Size: 150.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:3.11.11-enterprise` - unknown; unknown

```console
$ docker pull influxdb@sha256:903090371afc01dffc080eee64034457ce6d272e1bebc180a6d2bdbd402a9a23
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2347107 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d3dc0b6420b525f0695bb28d95e7da083881dd11ad883276ad0e65ae100d9ee9`

```dockerfile
```

-	Layers:
	-	`sha256:dfc7eabd10cffc2b8bdc44969ac565471da915666723684df65d71c099f51c57`  
		Last Modified: Fri, 18 Dec 2026 00:01:06 GMT  
		Size: 2.3 MB (2329777 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:58b383c71f7c021e33343321729f3ca1404afdccaf18fd64158faa9e035af1a1`  
		Last Modified: Fri, 18 Dec 2026 00:01:06 GMT  
		Size: 17.3 KB (17330 bytes)  
		MIME: application/vnd.in-toto+json

## `influxdb:3.12-core`

```console
$ docker pull influxdb@sha256:99894fb21b9e988f24194a33801e375d94cd1c2fd9611ec248e76493eaed028f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `influxdb:3.12-core` - linux; amd64

```console
$ docker pull influxdb@sha256:54f7f3ea3d99dd56ebdbae05346dcfb2c9a7c551d74262cbfd67a2c18b0652aa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **156.7 MB (156741286 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:41c697ab1383f4ba18dc9d929f284e773982340c3963489019680e9043287d19`
-	Entrypoint: `["\/usr\/bin\/entrypoint.sh"]`
-	Default Command: `["influxdb3","serve"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:33 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:33 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:33 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:28:36 GMT
ADD file:386e8095830c34a79fdb0d6c794ef42edc41f22d265be423b66bf5f7812db703 in / 
# Mon, 14 Dec 2026 21:28:37 GMT
CMD ["/bin/bash"]
# Fri, 18 Dec 2026 00:00:35 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         ca-certificates         curl         gettext-base         gnupg         libssl3 &&     rm -rf /var/lib/apt/lists* # buildkit
# Fri, 18 Dec 2026 00:00:35 GMT
RUN groupadd --gid 1500 influxdb3 &&     useradd  --uid 1500 --gid influxdb3 --shell /bin/bash --create-home influxdb3 &&     mkdir -p /var/lib/influxdb3              /usr/lib/influxdb3              /plugins # buildkit
# Fri, 18 Dec 2026 00:00:42 GMT
ENV INFLUXDB_VERSION=3.12.4
# Fri, 18 Dec 2026 00:00:42 GMT
RUN case "$(dpkg --print-architecture)" in         amd64) ARCH=amd64 ;;         arm64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     tar --strip-components 1 -C /usr/lib/influxdb3 -xvf "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     mv /usr/lib/influxdb3/influxdb3 /usr/bin/influxdb3 &&     chown -R influxdb3:influxdb3 /var/lib/influxdb3 /plugins &&     chown -R root:root /usr/lib/influxdb3 &&     rm  "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" # buildkit
# Fri, 18 Dec 2026 00:00:42 GMT
COPY entrypoint.sh /usr/bin/entrypoint.sh # buildkit
# Fri, 18 Dec 2026 00:00:42 GMT
USER influxdb3
# Fri, 18 Dec 2026 00:00:42 GMT
RUN mkdir ~/.influxdb3 # buildkit
# Fri, 18 Dec 2026 00:00:42 GMT
ENV INFLUXDB3_PLUGIN_DIR=/plugins
# Fri, 18 Dec 2026 00:00:42 GMT
ENV INFLUXDB3_DATA_DIR=/home/influxdb3/.influxdb3
# Fri, 18 Dec 2026 00:00:42 GMT
ENV INFLUXDB3_SERVE_INVOCATION_METHOD=docker-hub
# Fri, 18 Dec 2026 00:00:42 GMT
ENV INFLUXDB_IOX_DB_DIR=/var/lib/influxdb3
# Fri, 18 Dec 2026 00:00:42 GMT
ENV INFLUXDB3_LOG_FILTER=info
# Fri, 18 Dec 2026 00:00:42 GMT
EXPOSE map[8181/tcp:{}]
# Fri, 18 Dec 2026 00:00:42 GMT
ENTRYPOINT ["/usr/bin/entrypoint.sh"]
# Fri, 18 Dec 2026 00:00:42 GMT
CMD ["influxdb3" "serve"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:35da7355b19c1a40d7ea8a2ae6b0b432672e501227c83a28bfb22b4fb177a336`  
		Last Modified: Fri, 18 Dec 2026 00:01:29 GMT  
		Size: 6.6 MB (6621817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d9bfc4816ab6ac4bb05cde174cb8bc39abce587b4c3c32811137a70f3256de42`  
		Last Modified: Fri, 18 Dec 2026 00:01:29 GMT  
		Size: 3.6 KB (3650 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d064dc51115128d84a650296bc543d0591579a91ca7e98eb3c0ffb468788e4e0`  
		Last Modified: Fri, 18 Dec 2026 00:01:32 GMT  
		Size: 120.3 MB (120319326 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:770f10276132b2b81f9de4e63bbc1078ebab4352cf7392e773da3583590a1f91`  
		Last Modified: Fri, 18 Dec 2026 00:01:29 GMT  
		Size: 519.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ec524016024e5531bcf4dd46ec857bd965599287b3648327b684eb139fd3bb8f`  
		Last Modified: Fri, 18 Dec 2026 00:01:30 GMT  
		Size: 149.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:3.12-core` - unknown; unknown

```console
$ docker pull influxdb@sha256:722a24cce178e7cb5de1aa2272fa8411444c9c54e2910f5353e5de90715a442f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2346934 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7ed7f9780b97839d7f1d7c39d140f4df3ca717a3b5f0873283e61b20cba6418a`

```dockerfile
```

-	Layers:
	-	`sha256:4af014a403da20341d476d6c44cf73189d99ed08d354b16f490380a566aed195`  
		Last Modified: Fri, 18 Dec 2026 00:01:29 GMT  
		Size: 2.3 MB (2329293 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1a7a981e8d193ef53d5072a765b6a3a61bf5b1b870987decbf5a6ee3372ef7ec`  
		Last Modified: Fri, 18 Dec 2026 00:01:29 GMT  
		Size: 17.6 KB (17641 bytes)  
		MIME: application/vnd.in-toto+json

### `influxdb:3.12-core` - linux; arm64 variant v8

```console
$ docker pull influxdb@sha256:d7f84d19ffb97dde74ed50e1671d1fe91113e7163f4bcee361dffdb207d80a29
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **146.3 MB (146274557 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8c4e83dcb5bff10549cd821f2db4e9df7e8698a7d3b4d58d327fdadef9631822`
-	Entrypoint: `["\/usr\/bin\/entrypoint.sh"]`
-	Default Command: `["influxdb3","serve"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:59 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:59 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:29:02 GMT
ADD file:4083c8fc46a7ac99a1dbd21c49b0aac6cbb5f4b22a18d9ea2e5006913a76784d in / 
# Mon, 14 Dec 2026 21:29:02 GMT
CMD ["/bin/bash"]
# Fri, 18 Dec 2026 00:00:35 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         ca-certificates         curl         gettext-base         gnupg         libssl3 &&     rm -rf /var/lib/apt/lists* # buildkit
# Fri, 18 Dec 2026 00:00:35 GMT
RUN groupadd --gid 1500 influxdb3 &&     useradd  --uid 1500 --gid influxdb3 --shell /bin/bash --create-home influxdb3 &&     mkdir -p /var/lib/influxdb3              /usr/lib/influxdb3              /plugins # buildkit
# Fri, 18 Dec 2026 00:00:42 GMT
ENV INFLUXDB_VERSION=3.12.4
# Fri, 18 Dec 2026 00:00:42 GMT
RUN case "$(dpkg --print-architecture)" in         amd64) ARCH=amd64 ;;         arm64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     tar --strip-components 1 -C /usr/lib/influxdb3 -xvf "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     mv /usr/lib/influxdb3/influxdb3 /usr/bin/influxdb3 &&     chown -R influxdb3:influxdb3 /var/lib/influxdb3 /plugins &&     chown -R root:root /usr/lib/influxdb3 &&     rm  "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" # buildkit
# Fri, 18 Dec 2026 00:00:42 GMT
COPY entrypoint.sh /usr/bin/entrypoint.sh # buildkit
# Fri, 18 Dec 2026 00:00:42 GMT
USER influxdb3
# Fri, 18 Dec 2026 00:00:43 GMT
RUN mkdir ~/.influxdb3 # buildkit
# Fri, 18 Dec 2026 00:00:43 GMT
ENV INFLUXDB3_PLUGIN_DIR=/plugins
# Fri, 18 Dec 2026 00:00:43 GMT
ENV INFLUXDB3_DATA_DIR=/home/influxdb3/.influxdb3
# Fri, 18 Dec 2026 00:00:43 GMT
ENV INFLUXDB3_SERVE_INVOCATION_METHOD=docker-hub
# Fri, 18 Dec 2026 00:00:43 GMT
ENV INFLUXDB_IOX_DB_DIR=/var/lib/influxdb3
# Fri, 18 Dec 2026 00:00:43 GMT
ENV INFLUXDB3_LOG_FILTER=info
# Fri, 18 Dec 2026 00:00:43 GMT
EXPOSE map[8181/tcp:{}]
# Fri, 18 Dec 2026 00:00:43 GMT
ENTRYPOINT ["/usr/bin/entrypoint.sh"]
# Fri, 18 Dec 2026 00:00:43 GMT
CMD ["influxdb3" "serve"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:75a49c3e3e62db16fc6bb89ec9895798644640cfd9e0d2568ccbc456fc62437a`  
		Last Modified: Fri, 18 Dec 2026 00:01:37 GMT  
		Size: 6.6 MB (6634010 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c25d0a958f949d9dd3facc516ac97e223522a16e0bc22649e55aa0ce954eea35`  
		Last Modified: Fri, 18 Dec 2026 00:01:36 GMT  
		Size: 3.7 KB (3651 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:814d2035fa03e014d9d0e50457dfb6bbae811ee9699fd02172eb12723106814c`  
		Last Modified: Fri, 18 Dec 2026 00:01:39 GMT  
		Size: 110.7 MB (110668512 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9c51cbbc9a47ea3c7f725b209acc41ef4da9b870ae2ac958a5e0acc1deba51f9`  
		Last Modified: Fri, 18 Dec 2026 00:01:36 GMT  
		Size: 519.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ec524016024e5531bcf4dd46ec857bd965599287b3648327b684eb139fd3bb8f`  
		Last Modified: Fri, 18 Dec 2026 00:01:30 GMT  
		Size: 149.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:3.12-core` - unknown; unknown

```console
$ docker pull influxdb@sha256:9c34dfcc7f352cfc11cf90c1ef8654f3335b624381146117b511f3fd07961510
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2348165 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0949f8c7be10d60f080877cfbeb077646948788ae974ed12e959ce07e7dd2bdf`

```dockerfile
```

-	Layers:
	-	`sha256:22a5ccc264281c75e7673b137018a67122b40cd0c5fdeed29ea6863307526945`  
		Last Modified: Fri, 18 Dec 2026 00:01:36 GMT  
		Size: 2.3 MB (2330375 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4d6f8d45216b1858eb7ba2ae02262d68fadbcf0709d10c3e2d45b79eb95c34ee`  
		Last Modified: Fri, 18 Dec 2026 00:01:36 GMT  
		Size: 17.8 KB (17790 bytes)  
		MIME: application/vnd.in-toto+json

## `influxdb:3.12-enterprise`

```console
$ docker pull influxdb@sha256:d221beef9ae181628c53fad858e7d619fc9fafd06d085f311b8c0e890d9f76b5
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `influxdb:3.12-enterprise` - linux; amd64

```console
$ docker pull influxdb@sha256:84eab979bbea75fd024ed9d8f78795b2aa8016ef351eaec1f1e5e3a3172d06f9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **205.4 MB (205374121 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6221bf5b63a9f724a9563698e4cdb566f1de3475bb1097106d989289a0eb7077`
-	Entrypoint: `["\/usr\/bin\/entrypoint.sh"]`
-	Default Command: `["influxdb3","serve"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:33 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:33 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:33 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:28:36 GMT
ADD file:386e8095830c34a79fdb0d6c794ef42edc41f22d265be423b66bf5f7812db703 in / 
# Mon, 14 Dec 2026 21:28:37 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 23:59:56 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         ca-certificates         curl         gettext-base         gnupg         libssl3 &&     rm -rf /var/lib/apt/lists* # buildkit
# Thu, 17 Dec 2026 23:59:56 GMT
RUN groupadd --gid 1500 influxdb3 &&     useradd  --uid 1500 --gid influxdb3 --shell /bin/bash --create-home influxdb3 &&     mkdir -p /var/lib/influxdb3              /usr/lib/influxdb3              /plugins # buildkit
# Fri, 18 Dec 2026 00:01:23 GMT
ENV INFLUXDB_VERSION=3.12.4
# Fri, 18 Dec 2026 00:01:23 GMT
RUN case "$(dpkg --print-architecture)" in         amd64) ARCH=amd64 ;;         arm64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     tar --strip-components 1 -C /usr/lib/influxdb3 -xvf "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     mv /usr/lib/influxdb3/influxdb3 /usr/bin/influxdb3 &&     chown -R influxdb3:influxdb3 /var/lib/influxdb3 /plugins &&     chown -R root:root /usr/lib/influxdb3 &&     rm  "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" # buildkit
# Fri, 18 Dec 2026 00:01:23 GMT
COPY entrypoint.sh /usr/bin/entrypoint.sh # buildkit
# Fri, 18 Dec 2026 00:01:23 GMT
USER influxdb3
# Fri, 18 Dec 2026 00:01:23 GMT
RUN mkdir ~/.influxdb3 # buildkit
# Fri, 18 Dec 2026 00:01:23 GMT
ENV INFLUXDB3_PLUGIN_DIR=/plugins
# Fri, 18 Dec 2026 00:01:23 GMT
ENV INFLUXDB3_DATA_DIR=/home/influxdb3/.influxdb3
# Fri, 18 Dec 2026 00:01:23 GMT
ENV INFLUXDB3_SERVE_INVOCATION_METHOD=docker-hub
# Fri, 18 Dec 2026 00:01:23 GMT
ENV INFLUXDB_IOX_DB_DIR=/var/lib/influxdb3
# Fri, 18 Dec 2026 00:01:23 GMT
ENV INFLUXDB3_LOG_FILTER=info
# Fri, 18 Dec 2026 00:01:23 GMT
EXPOSE map[8181/tcp:{}]
# Fri, 18 Dec 2026 00:01:23 GMT
ENTRYPOINT ["/usr/bin/entrypoint.sh"]
# Fri, 18 Dec 2026 00:01:23 GMT
CMD ["influxdb3" "serve"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c0299eb122e5a944987ba8c3400f9d072728a52e7f14e28e2ad54de8923b276b`  
		Last Modified: Fri, 18 Dec 2026 00:01:04 GMT  
		Size: 6.6 MB (6621770 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b64bf72d3f4c35f5269d788367f838baccda93d691bee146155365728a5e081e`  
		Last Modified: Fri, 18 Dec 2026 00:01:03 GMT  
		Size: 3.7 KB (3651 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d33519ea1463f94e778efe3212f55369d45f5a188995d53205aa52024eefdd4f`  
		Last Modified: Fri, 18 Dec 2026 00:02:16 GMT  
		Size: 169.0 MB (168952208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4779e8d6e867463d806bfd0b95f401db585addf7b43e434077d624d875303a2a`  
		Last Modified: Fri, 18 Dec 2026 00:02:13 GMT  
		Size: 518.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:658bfe03e0fb0f1ad182679947aa34d09bd6a74f01b8276b94e9fab5c147f1e4`  
		Last Modified: Fri, 18 Dec 2026 00:02:13 GMT  
		Size: 149.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:3.12-enterprise` - unknown; unknown

```console
$ docker pull influxdb@sha256:9bee8bcce9fbb9fed21d113ecc4cdcf0494b32d84ea6d38f4510a011d92cdd12
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2347161 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1984ac2e25384140d051730f6bef80748c1450fac6e136cfdf34db630b70f528`

```dockerfile
```

-	Layers:
	-	`sha256:69c1e5fce7eb433b8f38b88e4b6a371fa6217616fc10476763efae8dca4a94d1`  
		Last Modified: Fri, 18 Dec 2026 00:02:13 GMT  
		Size: 2.3 MB (2329341 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2f164afbe4a99166ec8ff16258d1a9f9ad4c139950fb06f381046e2dff6ae0ed`  
		Last Modified: Fri, 18 Dec 2026 00:02:13 GMT  
		Size: 17.8 KB (17820 bytes)  
		MIME: application/vnd.in-toto+json

### `influxdb:3.12-enterprise` - linux; arm64 variant v8

```console
$ docker pull influxdb@sha256:f593de10025f08854279f548bde3fd4d1fa452f6760c46f57591947ebb0c7c45
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **192.5 MB (192532300 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:69a27a660bd269965e4aae7a00e76baa14c6125fb30ffd581082723147dd65bb`
-	Entrypoint: `["\/usr\/bin\/entrypoint.sh"]`
-	Default Command: `["influxdb3","serve"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:59 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:59 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:29:02 GMT
ADD file:4083c8fc46a7ac99a1dbd21c49b0aac6cbb5f4b22a18d9ea2e5006913a76784d in / 
# Mon, 14 Dec 2026 21:29:02 GMT
CMD ["/bin/bash"]
# Fri, 18 Dec 2026 00:00:45 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         ca-certificates         curl         gettext-base         gnupg         libssl3 &&     rm -rf /var/lib/apt/lists* # buildkit
# Fri, 18 Dec 2026 00:00:45 GMT
RUN groupadd --gid 1500 influxdb3 &&     useradd  --uid 1500 --gid influxdb3 --shell /bin/bash --create-home influxdb3 &&     mkdir -p /var/lib/influxdb3              /usr/lib/influxdb3              /plugins # buildkit
# Fri, 18 Dec 2026 00:00:54 GMT
ENV INFLUXDB_VERSION=3.12.4
# Fri, 18 Dec 2026 00:00:54 GMT
RUN case "$(dpkg --print-architecture)" in         amd64) ARCH=amd64 ;;         arm64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     tar --strip-components 1 -C /usr/lib/influxdb3 -xvf "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     mv /usr/lib/influxdb3/influxdb3 /usr/bin/influxdb3 &&     chown -R influxdb3:influxdb3 /var/lib/influxdb3 /plugins &&     chown -R root:root /usr/lib/influxdb3 &&     rm  "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" # buildkit
# Fri, 18 Dec 2026 00:00:54 GMT
COPY entrypoint.sh /usr/bin/entrypoint.sh # buildkit
# Fri, 18 Dec 2026 00:00:54 GMT
USER influxdb3
# Fri, 18 Dec 2026 00:00:54 GMT
RUN mkdir ~/.influxdb3 # buildkit
# Fri, 18 Dec 2026 00:00:54 GMT
ENV INFLUXDB3_PLUGIN_DIR=/plugins
# Fri, 18 Dec 2026 00:00:54 GMT
ENV INFLUXDB3_DATA_DIR=/home/influxdb3/.influxdb3
# Fri, 18 Dec 2026 00:00:54 GMT
ENV INFLUXDB3_SERVE_INVOCATION_METHOD=docker-hub
# Fri, 18 Dec 2026 00:00:54 GMT
ENV INFLUXDB_IOX_DB_DIR=/var/lib/influxdb3
# Fri, 18 Dec 2026 00:00:54 GMT
ENV INFLUXDB3_LOG_FILTER=info
# Fri, 18 Dec 2026 00:00:54 GMT
EXPOSE map[8181/tcp:{}]
# Fri, 18 Dec 2026 00:00:54 GMT
ENTRYPOINT ["/usr/bin/entrypoint.sh"]
# Fri, 18 Dec 2026 00:00:54 GMT
CMD ["influxdb3" "serve"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:acf1a8e35b5d60d248ef99230efa2ddfaaa13f4923223518739a6b70a63d03b6`  
		Last Modified: Fri, 18 Dec 2026 00:01:42 GMT  
		Size: 6.6 MB (6633946 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61b4f56b75bc7d6fe495292aee75a1204bcd1ef09bea66ca261958bb8d5f30ba`  
		Last Modified: Fri, 18 Dec 2026 00:01:42 GMT  
		Size: 3.6 KB (3646 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:504492859fcf459374cc86fda521d0f9a2bbbf9b77220295b4b6b822368d7edc`  
		Last Modified: Fri, 18 Dec 2026 00:01:45 GMT  
		Size: 156.9 MB (156926322 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6ac1970c71de589418862d4d935e7197ff478aa3d340df9c8d9e80f5ea76556`  
		Last Modified: Fri, 18 Dec 2026 00:01:42 GMT  
		Size: 519.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e761422946b5b31bef1e79aa1bc4f9a45319d1866eadf828865e0e4973fb009`  
		Last Modified: Fri, 18 Dec 2026 00:01:43 GMT  
		Size: 151.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:3.12-enterprise` - unknown; unknown

```console
$ docker pull influxdb@sha256:89daf578315a294179683ffc36c903bb529b5504faaabf9c8eda021570300997
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2348393 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a6d34b51b3e300707556347db091d0211abef6ce6392b04944375dd299093ad6`

```dockerfile
```

-	Layers:
	-	`sha256:ea6fe5f97e5a7aba9c2628885c37d34223ad9d70b4299df587e2cdd6e0875451`  
		Last Modified: Fri, 18 Dec 2026 00:01:42 GMT  
		Size: 2.3 MB (2330423 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a4f19c9bd96c89ab16644ebd7db1e0dc4a855f6643b95c6175352abcc04d04d5`  
		Last Modified: Fri, 18 Dec 2026 00:01:42 GMT  
		Size: 18.0 KB (17970 bytes)  
		MIME: application/vnd.in-toto+json

## `influxdb:3.12.4-core`

```console
$ docker pull influxdb@sha256:99894fb21b9e988f24194a33801e375d94cd1c2fd9611ec248e76493eaed028f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `influxdb:3.12.4-core` - linux; amd64

```console
$ docker pull influxdb@sha256:54f7f3ea3d99dd56ebdbae05346dcfb2c9a7c551d74262cbfd67a2c18b0652aa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **156.7 MB (156741286 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:41c697ab1383f4ba18dc9d929f284e773982340c3963489019680e9043287d19`
-	Entrypoint: `["\/usr\/bin\/entrypoint.sh"]`
-	Default Command: `["influxdb3","serve"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:33 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:33 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:33 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:28:36 GMT
ADD file:386e8095830c34a79fdb0d6c794ef42edc41f22d265be423b66bf5f7812db703 in / 
# Mon, 14 Dec 2026 21:28:37 GMT
CMD ["/bin/bash"]
# Fri, 18 Dec 2026 00:00:35 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         ca-certificates         curl         gettext-base         gnupg         libssl3 &&     rm -rf /var/lib/apt/lists* # buildkit
# Fri, 18 Dec 2026 00:00:35 GMT
RUN groupadd --gid 1500 influxdb3 &&     useradd  --uid 1500 --gid influxdb3 --shell /bin/bash --create-home influxdb3 &&     mkdir -p /var/lib/influxdb3              /usr/lib/influxdb3              /plugins # buildkit
# Fri, 18 Dec 2026 00:00:42 GMT
ENV INFLUXDB_VERSION=3.12.4
# Fri, 18 Dec 2026 00:00:42 GMT
RUN case "$(dpkg --print-architecture)" in         amd64) ARCH=amd64 ;;         arm64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     tar --strip-components 1 -C /usr/lib/influxdb3 -xvf "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     mv /usr/lib/influxdb3/influxdb3 /usr/bin/influxdb3 &&     chown -R influxdb3:influxdb3 /var/lib/influxdb3 /plugins &&     chown -R root:root /usr/lib/influxdb3 &&     rm  "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" # buildkit
# Fri, 18 Dec 2026 00:00:42 GMT
COPY entrypoint.sh /usr/bin/entrypoint.sh # buildkit
# Fri, 18 Dec 2026 00:00:42 GMT
USER influxdb3
# Fri, 18 Dec 2026 00:00:42 GMT
RUN mkdir ~/.influxdb3 # buildkit
# Fri, 18 Dec 2026 00:00:42 GMT
ENV INFLUXDB3_PLUGIN_DIR=/plugins
# Fri, 18 Dec 2026 00:00:42 GMT
ENV INFLUXDB3_DATA_DIR=/home/influxdb3/.influxdb3
# Fri, 18 Dec 2026 00:00:42 GMT
ENV INFLUXDB3_SERVE_INVOCATION_METHOD=docker-hub
# Fri, 18 Dec 2026 00:00:42 GMT
ENV INFLUXDB_IOX_DB_DIR=/var/lib/influxdb3
# Fri, 18 Dec 2026 00:00:42 GMT
ENV INFLUXDB3_LOG_FILTER=info
# Fri, 18 Dec 2026 00:00:42 GMT
EXPOSE map[8181/tcp:{}]
# Fri, 18 Dec 2026 00:00:42 GMT
ENTRYPOINT ["/usr/bin/entrypoint.sh"]
# Fri, 18 Dec 2026 00:00:42 GMT
CMD ["influxdb3" "serve"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:35da7355b19c1a40d7ea8a2ae6b0b432672e501227c83a28bfb22b4fb177a336`  
		Last Modified: Fri, 18 Dec 2026 00:01:29 GMT  
		Size: 6.6 MB (6621817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d9bfc4816ab6ac4bb05cde174cb8bc39abce587b4c3c32811137a70f3256de42`  
		Last Modified: Fri, 18 Dec 2026 00:01:29 GMT  
		Size: 3.6 KB (3650 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d064dc51115128d84a650296bc543d0591579a91ca7e98eb3c0ffb468788e4e0`  
		Last Modified: Fri, 18 Dec 2026 00:01:32 GMT  
		Size: 120.3 MB (120319326 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:770f10276132b2b81f9de4e63bbc1078ebab4352cf7392e773da3583590a1f91`  
		Last Modified: Fri, 18 Dec 2026 00:01:29 GMT  
		Size: 519.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ec524016024e5531bcf4dd46ec857bd965599287b3648327b684eb139fd3bb8f`  
		Last Modified: Fri, 18 Dec 2026 00:01:30 GMT  
		Size: 149.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:3.12.4-core` - unknown; unknown

```console
$ docker pull influxdb@sha256:722a24cce178e7cb5de1aa2272fa8411444c9c54e2910f5353e5de90715a442f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2346934 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7ed7f9780b97839d7f1d7c39d140f4df3ca717a3b5f0873283e61b20cba6418a`

```dockerfile
```

-	Layers:
	-	`sha256:4af014a403da20341d476d6c44cf73189d99ed08d354b16f490380a566aed195`  
		Last Modified: Fri, 18 Dec 2026 00:01:29 GMT  
		Size: 2.3 MB (2329293 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1a7a981e8d193ef53d5072a765b6a3a61bf5b1b870987decbf5a6ee3372ef7ec`  
		Last Modified: Fri, 18 Dec 2026 00:01:29 GMT  
		Size: 17.6 KB (17641 bytes)  
		MIME: application/vnd.in-toto+json

### `influxdb:3.12.4-core` - linux; arm64 variant v8

```console
$ docker pull influxdb@sha256:d7f84d19ffb97dde74ed50e1671d1fe91113e7163f4bcee361dffdb207d80a29
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **146.3 MB (146274557 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8c4e83dcb5bff10549cd821f2db4e9df7e8698a7d3b4d58d327fdadef9631822`
-	Entrypoint: `["\/usr\/bin\/entrypoint.sh"]`
-	Default Command: `["influxdb3","serve"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:59 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:59 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:29:02 GMT
ADD file:4083c8fc46a7ac99a1dbd21c49b0aac6cbb5f4b22a18d9ea2e5006913a76784d in / 
# Mon, 14 Dec 2026 21:29:02 GMT
CMD ["/bin/bash"]
# Fri, 18 Dec 2026 00:00:35 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         ca-certificates         curl         gettext-base         gnupg         libssl3 &&     rm -rf /var/lib/apt/lists* # buildkit
# Fri, 18 Dec 2026 00:00:35 GMT
RUN groupadd --gid 1500 influxdb3 &&     useradd  --uid 1500 --gid influxdb3 --shell /bin/bash --create-home influxdb3 &&     mkdir -p /var/lib/influxdb3              /usr/lib/influxdb3              /plugins # buildkit
# Fri, 18 Dec 2026 00:00:42 GMT
ENV INFLUXDB_VERSION=3.12.4
# Fri, 18 Dec 2026 00:00:42 GMT
RUN case "$(dpkg --print-architecture)" in         amd64) ARCH=amd64 ;;         arm64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     tar --strip-components 1 -C /usr/lib/influxdb3 -xvf "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     mv /usr/lib/influxdb3/influxdb3 /usr/bin/influxdb3 &&     chown -R influxdb3:influxdb3 /var/lib/influxdb3 /plugins &&     chown -R root:root /usr/lib/influxdb3 &&     rm  "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" # buildkit
# Fri, 18 Dec 2026 00:00:42 GMT
COPY entrypoint.sh /usr/bin/entrypoint.sh # buildkit
# Fri, 18 Dec 2026 00:00:42 GMT
USER influxdb3
# Fri, 18 Dec 2026 00:00:43 GMT
RUN mkdir ~/.influxdb3 # buildkit
# Fri, 18 Dec 2026 00:00:43 GMT
ENV INFLUXDB3_PLUGIN_DIR=/plugins
# Fri, 18 Dec 2026 00:00:43 GMT
ENV INFLUXDB3_DATA_DIR=/home/influxdb3/.influxdb3
# Fri, 18 Dec 2026 00:00:43 GMT
ENV INFLUXDB3_SERVE_INVOCATION_METHOD=docker-hub
# Fri, 18 Dec 2026 00:00:43 GMT
ENV INFLUXDB_IOX_DB_DIR=/var/lib/influxdb3
# Fri, 18 Dec 2026 00:00:43 GMT
ENV INFLUXDB3_LOG_FILTER=info
# Fri, 18 Dec 2026 00:00:43 GMT
EXPOSE map[8181/tcp:{}]
# Fri, 18 Dec 2026 00:00:43 GMT
ENTRYPOINT ["/usr/bin/entrypoint.sh"]
# Fri, 18 Dec 2026 00:00:43 GMT
CMD ["influxdb3" "serve"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:75a49c3e3e62db16fc6bb89ec9895798644640cfd9e0d2568ccbc456fc62437a`  
		Last Modified: Fri, 18 Dec 2026 00:01:37 GMT  
		Size: 6.6 MB (6634010 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c25d0a958f949d9dd3facc516ac97e223522a16e0bc22649e55aa0ce954eea35`  
		Last Modified: Fri, 18 Dec 2026 00:01:36 GMT  
		Size: 3.7 KB (3651 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:814d2035fa03e014d9d0e50457dfb6bbae811ee9699fd02172eb12723106814c`  
		Last Modified: Fri, 18 Dec 2026 00:01:39 GMT  
		Size: 110.7 MB (110668512 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9c51cbbc9a47ea3c7f725b209acc41ef4da9b870ae2ac958a5e0acc1deba51f9`  
		Last Modified: Fri, 18 Dec 2026 00:01:36 GMT  
		Size: 519.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ec524016024e5531bcf4dd46ec857bd965599287b3648327b684eb139fd3bb8f`  
		Last Modified: Fri, 18 Dec 2026 00:01:30 GMT  
		Size: 149.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:3.12.4-core` - unknown; unknown

```console
$ docker pull influxdb@sha256:9c34dfcc7f352cfc11cf90c1ef8654f3335b624381146117b511f3fd07961510
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2348165 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0949f8c7be10d60f080877cfbeb077646948788ae974ed12e959ce07e7dd2bdf`

```dockerfile
```

-	Layers:
	-	`sha256:22a5ccc264281c75e7673b137018a67122b40cd0c5fdeed29ea6863307526945`  
		Last Modified: Fri, 18 Dec 2026 00:01:36 GMT  
		Size: 2.3 MB (2330375 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4d6f8d45216b1858eb7ba2ae02262d68fadbcf0709d10c3e2d45b79eb95c34ee`  
		Last Modified: Fri, 18 Dec 2026 00:01:36 GMT  
		Size: 17.8 KB (17790 bytes)  
		MIME: application/vnd.in-toto+json

## `influxdb:3.12.4-enterprise`

```console
$ docker pull influxdb@sha256:d221beef9ae181628c53fad858e7d619fc9fafd06d085f311b8c0e890d9f76b5
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `influxdb:3.12.4-enterprise` - linux; amd64

```console
$ docker pull influxdb@sha256:84eab979bbea75fd024ed9d8f78795b2aa8016ef351eaec1f1e5e3a3172d06f9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **205.4 MB (205374121 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6221bf5b63a9f724a9563698e4cdb566f1de3475bb1097106d989289a0eb7077`
-	Entrypoint: `["\/usr\/bin\/entrypoint.sh"]`
-	Default Command: `["influxdb3","serve"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:33 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:33 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:33 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:28:36 GMT
ADD file:386e8095830c34a79fdb0d6c794ef42edc41f22d265be423b66bf5f7812db703 in / 
# Mon, 14 Dec 2026 21:28:37 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 23:59:56 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         ca-certificates         curl         gettext-base         gnupg         libssl3 &&     rm -rf /var/lib/apt/lists* # buildkit
# Thu, 17 Dec 2026 23:59:56 GMT
RUN groupadd --gid 1500 influxdb3 &&     useradd  --uid 1500 --gid influxdb3 --shell /bin/bash --create-home influxdb3 &&     mkdir -p /var/lib/influxdb3              /usr/lib/influxdb3              /plugins # buildkit
# Fri, 18 Dec 2026 00:01:23 GMT
ENV INFLUXDB_VERSION=3.12.4
# Fri, 18 Dec 2026 00:01:23 GMT
RUN case "$(dpkg --print-architecture)" in         amd64) ARCH=amd64 ;;         arm64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     tar --strip-components 1 -C /usr/lib/influxdb3 -xvf "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     mv /usr/lib/influxdb3/influxdb3 /usr/bin/influxdb3 &&     chown -R influxdb3:influxdb3 /var/lib/influxdb3 /plugins &&     chown -R root:root /usr/lib/influxdb3 &&     rm  "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" # buildkit
# Fri, 18 Dec 2026 00:01:23 GMT
COPY entrypoint.sh /usr/bin/entrypoint.sh # buildkit
# Fri, 18 Dec 2026 00:01:23 GMT
USER influxdb3
# Fri, 18 Dec 2026 00:01:23 GMT
RUN mkdir ~/.influxdb3 # buildkit
# Fri, 18 Dec 2026 00:01:23 GMT
ENV INFLUXDB3_PLUGIN_DIR=/plugins
# Fri, 18 Dec 2026 00:01:23 GMT
ENV INFLUXDB3_DATA_DIR=/home/influxdb3/.influxdb3
# Fri, 18 Dec 2026 00:01:23 GMT
ENV INFLUXDB3_SERVE_INVOCATION_METHOD=docker-hub
# Fri, 18 Dec 2026 00:01:23 GMT
ENV INFLUXDB_IOX_DB_DIR=/var/lib/influxdb3
# Fri, 18 Dec 2026 00:01:23 GMT
ENV INFLUXDB3_LOG_FILTER=info
# Fri, 18 Dec 2026 00:01:23 GMT
EXPOSE map[8181/tcp:{}]
# Fri, 18 Dec 2026 00:01:23 GMT
ENTRYPOINT ["/usr/bin/entrypoint.sh"]
# Fri, 18 Dec 2026 00:01:23 GMT
CMD ["influxdb3" "serve"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c0299eb122e5a944987ba8c3400f9d072728a52e7f14e28e2ad54de8923b276b`  
		Last Modified: Fri, 18 Dec 2026 00:01:04 GMT  
		Size: 6.6 MB (6621770 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b64bf72d3f4c35f5269d788367f838baccda93d691bee146155365728a5e081e`  
		Last Modified: Fri, 18 Dec 2026 00:01:03 GMT  
		Size: 3.7 KB (3651 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d33519ea1463f94e778efe3212f55369d45f5a188995d53205aa52024eefdd4f`  
		Last Modified: Fri, 18 Dec 2026 00:02:16 GMT  
		Size: 169.0 MB (168952208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4779e8d6e867463d806bfd0b95f401db585addf7b43e434077d624d875303a2a`  
		Last Modified: Fri, 18 Dec 2026 00:02:13 GMT  
		Size: 518.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:658bfe03e0fb0f1ad182679947aa34d09bd6a74f01b8276b94e9fab5c147f1e4`  
		Last Modified: Fri, 18 Dec 2026 00:02:13 GMT  
		Size: 149.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:3.12.4-enterprise` - unknown; unknown

```console
$ docker pull influxdb@sha256:9bee8bcce9fbb9fed21d113ecc4cdcf0494b32d84ea6d38f4510a011d92cdd12
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2347161 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1984ac2e25384140d051730f6bef80748c1450fac6e136cfdf34db630b70f528`

```dockerfile
```

-	Layers:
	-	`sha256:69c1e5fce7eb433b8f38b88e4b6a371fa6217616fc10476763efae8dca4a94d1`  
		Last Modified: Fri, 18 Dec 2026 00:02:13 GMT  
		Size: 2.3 MB (2329341 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2f164afbe4a99166ec8ff16258d1a9f9ad4c139950fb06f381046e2dff6ae0ed`  
		Last Modified: Fri, 18 Dec 2026 00:02:13 GMT  
		Size: 17.8 KB (17820 bytes)  
		MIME: application/vnd.in-toto+json

### `influxdb:3.12.4-enterprise` - linux; arm64 variant v8

```console
$ docker pull influxdb@sha256:f593de10025f08854279f548bde3fd4d1fa452f6760c46f57591947ebb0c7c45
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **192.5 MB (192532300 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:69a27a660bd269965e4aae7a00e76baa14c6125fb30ffd581082723147dd65bb`
-	Entrypoint: `["\/usr\/bin\/entrypoint.sh"]`
-	Default Command: `["influxdb3","serve"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:59 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:59 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:29:02 GMT
ADD file:4083c8fc46a7ac99a1dbd21c49b0aac6cbb5f4b22a18d9ea2e5006913a76784d in / 
# Mon, 14 Dec 2026 21:29:02 GMT
CMD ["/bin/bash"]
# Fri, 18 Dec 2026 00:00:45 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         ca-certificates         curl         gettext-base         gnupg         libssl3 &&     rm -rf /var/lib/apt/lists* # buildkit
# Fri, 18 Dec 2026 00:00:45 GMT
RUN groupadd --gid 1500 influxdb3 &&     useradd  --uid 1500 --gid influxdb3 --shell /bin/bash --create-home influxdb3 &&     mkdir -p /var/lib/influxdb3              /usr/lib/influxdb3              /plugins # buildkit
# Fri, 18 Dec 2026 00:00:54 GMT
ENV INFLUXDB_VERSION=3.12.4
# Fri, 18 Dec 2026 00:00:54 GMT
RUN case "$(dpkg --print-architecture)" in         amd64) ARCH=amd64 ;;         arm64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     tar --strip-components 1 -C /usr/lib/influxdb3 -xvf "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     mv /usr/lib/influxdb3/influxdb3 /usr/bin/influxdb3 &&     chown -R influxdb3:influxdb3 /var/lib/influxdb3 /plugins &&     chown -R root:root /usr/lib/influxdb3 &&     rm  "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" # buildkit
# Fri, 18 Dec 2026 00:00:54 GMT
COPY entrypoint.sh /usr/bin/entrypoint.sh # buildkit
# Fri, 18 Dec 2026 00:00:54 GMT
USER influxdb3
# Fri, 18 Dec 2026 00:00:54 GMT
RUN mkdir ~/.influxdb3 # buildkit
# Fri, 18 Dec 2026 00:00:54 GMT
ENV INFLUXDB3_PLUGIN_DIR=/plugins
# Fri, 18 Dec 2026 00:00:54 GMT
ENV INFLUXDB3_DATA_DIR=/home/influxdb3/.influxdb3
# Fri, 18 Dec 2026 00:00:54 GMT
ENV INFLUXDB3_SERVE_INVOCATION_METHOD=docker-hub
# Fri, 18 Dec 2026 00:00:54 GMT
ENV INFLUXDB_IOX_DB_DIR=/var/lib/influxdb3
# Fri, 18 Dec 2026 00:00:54 GMT
ENV INFLUXDB3_LOG_FILTER=info
# Fri, 18 Dec 2026 00:00:54 GMT
EXPOSE map[8181/tcp:{}]
# Fri, 18 Dec 2026 00:00:54 GMT
ENTRYPOINT ["/usr/bin/entrypoint.sh"]
# Fri, 18 Dec 2026 00:00:54 GMT
CMD ["influxdb3" "serve"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:acf1a8e35b5d60d248ef99230efa2ddfaaa13f4923223518739a6b70a63d03b6`  
		Last Modified: Fri, 18 Dec 2026 00:01:42 GMT  
		Size: 6.6 MB (6633946 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61b4f56b75bc7d6fe495292aee75a1204bcd1ef09bea66ca261958bb8d5f30ba`  
		Last Modified: Fri, 18 Dec 2026 00:01:42 GMT  
		Size: 3.6 KB (3646 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:504492859fcf459374cc86fda521d0f9a2bbbf9b77220295b4b6b822368d7edc`  
		Last Modified: Fri, 18 Dec 2026 00:01:45 GMT  
		Size: 156.9 MB (156926322 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6ac1970c71de589418862d4d935e7197ff478aa3d340df9c8d9e80f5ea76556`  
		Last Modified: Fri, 18 Dec 2026 00:01:42 GMT  
		Size: 519.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e761422946b5b31bef1e79aa1bc4f9a45319d1866eadf828865e0e4973fb009`  
		Last Modified: Fri, 18 Dec 2026 00:01:43 GMT  
		Size: 151.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:3.12.4-enterprise` - unknown; unknown

```console
$ docker pull influxdb@sha256:89daf578315a294179683ffc36c903bb529b5504faaabf9c8eda021570300997
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2348393 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a6d34b51b3e300707556347db091d0211abef6ce6392b04944375dd299093ad6`

```dockerfile
```

-	Layers:
	-	`sha256:ea6fe5f97e5a7aba9c2628885c37d34223ad9d70b4299df587e2cdd6e0875451`  
		Last Modified: Fri, 18 Dec 2026 00:01:42 GMT  
		Size: 2.3 MB (2330423 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a4f19c9bd96c89ab16644ebd7db1e0dc4a855f6643b95c6175352abcc04d04d5`  
		Last Modified: Fri, 18 Dec 2026 00:01:42 GMT  
		Size: 18.0 KB (17970 bytes)  
		MIME: application/vnd.in-toto+json

## `influxdb:alpine`

```console
$ docker pull influxdb@sha256:cc97594eb3ee5543f1d3a7cd86f77cb3e9eac03247d4f1ef4d9a150a65bcaf38
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `influxdb:alpine` - linux; amd64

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

### `influxdb:alpine` - unknown; unknown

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

### `influxdb:alpine` - linux; arm64 variant v8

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

### `influxdb:alpine` - unknown; unknown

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

## `influxdb:core`

```console
$ docker pull influxdb@sha256:99894fb21b9e988f24194a33801e375d94cd1c2fd9611ec248e76493eaed028f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `influxdb:core` - linux; amd64

```console
$ docker pull influxdb@sha256:54f7f3ea3d99dd56ebdbae05346dcfb2c9a7c551d74262cbfd67a2c18b0652aa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **156.7 MB (156741286 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:41c697ab1383f4ba18dc9d929f284e773982340c3963489019680e9043287d19`
-	Entrypoint: `["\/usr\/bin\/entrypoint.sh"]`
-	Default Command: `["influxdb3","serve"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:33 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:33 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:33 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:28:36 GMT
ADD file:386e8095830c34a79fdb0d6c794ef42edc41f22d265be423b66bf5f7812db703 in / 
# Mon, 14 Dec 2026 21:28:37 GMT
CMD ["/bin/bash"]
# Fri, 18 Dec 2026 00:00:35 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         ca-certificates         curl         gettext-base         gnupg         libssl3 &&     rm -rf /var/lib/apt/lists* # buildkit
# Fri, 18 Dec 2026 00:00:35 GMT
RUN groupadd --gid 1500 influxdb3 &&     useradd  --uid 1500 --gid influxdb3 --shell /bin/bash --create-home influxdb3 &&     mkdir -p /var/lib/influxdb3              /usr/lib/influxdb3              /plugins # buildkit
# Fri, 18 Dec 2026 00:00:42 GMT
ENV INFLUXDB_VERSION=3.12.4
# Fri, 18 Dec 2026 00:00:42 GMT
RUN case "$(dpkg --print-architecture)" in         amd64) ARCH=amd64 ;;         arm64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     tar --strip-components 1 -C /usr/lib/influxdb3 -xvf "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     mv /usr/lib/influxdb3/influxdb3 /usr/bin/influxdb3 &&     chown -R influxdb3:influxdb3 /var/lib/influxdb3 /plugins &&     chown -R root:root /usr/lib/influxdb3 &&     rm  "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" # buildkit
# Fri, 18 Dec 2026 00:00:42 GMT
COPY entrypoint.sh /usr/bin/entrypoint.sh # buildkit
# Fri, 18 Dec 2026 00:00:42 GMT
USER influxdb3
# Fri, 18 Dec 2026 00:00:42 GMT
RUN mkdir ~/.influxdb3 # buildkit
# Fri, 18 Dec 2026 00:00:42 GMT
ENV INFLUXDB3_PLUGIN_DIR=/plugins
# Fri, 18 Dec 2026 00:00:42 GMT
ENV INFLUXDB3_DATA_DIR=/home/influxdb3/.influxdb3
# Fri, 18 Dec 2026 00:00:42 GMT
ENV INFLUXDB3_SERVE_INVOCATION_METHOD=docker-hub
# Fri, 18 Dec 2026 00:00:42 GMT
ENV INFLUXDB_IOX_DB_DIR=/var/lib/influxdb3
# Fri, 18 Dec 2026 00:00:42 GMT
ENV INFLUXDB3_LOG_FILTER=info
# Fri, 18 Dec 2026 00:00:42 GMT
EXPOSE map[8181/tcp:{}]
# Fri, 18 Dec 2026 00:00:42 GMT
ENTRYPOINT ["/usr/bin/entrypoint.sh"]
# Fri, 18 Dec 2026 00:00:42 GMT
CMD ["influxdb3" "serve"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:35da7355b19c1a40d7ea8a2ae6b0b432672e501227c83a28bfb22b4fb177a336`  
		Last Modified: Fri, 18 Dec 2026 00:01:29 GMT  
		Size: 6.6 MB (6621817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d9bfc4816ab6ac4bb05cde174cb8bc39abce587b4c3c32811137a70f3256de42`  
		Last Modified: Fri, 18 Dec 2026 00:01:29 GMT  
		Size: 3.6 KB (3650 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d064dc51115128d84a650296bc543d0591579a91ca7e98eb3c0ffb468788e4e0`  
		Last Modified: Fri, 18 Dec 2026 00:01:32 GMT  
		Size: 120.3 MB (120319326 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:770f10276132b2b81f9de4e63bbc1078ebab4352cf7392e773da3583590a1f91`  
		Last Modified: Fri, 18 Dec 2026 00:01:29 GMT  
		Size: 519.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ec524016024e5531bcf4dd46ec857bd965599287b3648327b684eb139fd3bb8f`  
		Last Modified: Fri, 18 Dec 2026 00:01:30 GMT  
		Size: 149.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:core` - unknown; unknown

```console
$ docker pull influxdb@sha256:722a24cce178e7cb5de1aa2272fa8411444c9c54e2910f5353e5de90715a442f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2346934 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7ed7f9780b97839d7f1d7c39d140f4df3ca717a3b5f0873283e61b20cba6418a`

```dockerfile
```

-	Layers:
	-	`sha256:4af014a403da20341d476d6c44cf73189d99ed08d354b16f490380a566aed195`  
		Last Modified: Fri, 18 Dec 2026 00:01:29 GMT  
		Size: 2.3 MB (2329293 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1a7a981e8d193ef53d5072a765b6a3a61bf5b1b870987decbf5a6ee3372ef7ec`  
		Last Modified: Fri, 18 Dec 2026 00:01:29 GMT  
		Size: 17.6 KB (17641 bytes)  
		MIME: application/vnd.in-toto+json

### `influxdb:core` - linux; arm64 variant v8

```console
$ docker pull influxdb@sha256:d7f84d19ffb97dde74ed50e1671d1fe91113e7163f4bcee361dffdb207d80a29
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **146.3 MB (146274557 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8c4e83dcb5bff10549cd821f2db4e9df7e8698a7d3b4d58d327fdadef9631822`
-	Entrypoint: `["\/usr\/bin\/entrypoint.sh"]`
-	Default Command: `["influxdb3","serve"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:59 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:59 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:29:02 GMT
ADD file:4083c8fc46a7ac99a1dbd21c49b0aac6cbb5f4b22a18d9ea2e5006913a76784d in / 
# Mon, 14 Dec 2026 21:29:02 GMT
CMD ["/bin/bash"]
# Fri, 18 Dec 2026 00:00:35 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         ca-certificates         curl         gettext-base         gnupg         libssl3 &&     rm -rf /var/lib/apt/lists* # buildkit
# Fri, 18 Dec 2026 00:00:35 GMT
RUN groupadd --gid 1500 influxdb3 &&     useradd  --uid 1500 --gid influxdb3 --shell /bin/bash --create-home influxdb3 &&     mkdir -p /var/lib/influxdb3              /usr/lib/influxdb3              /plugins # buildkit
# Fri, 18 Dec 2026 00:00:42 GMT
ENV INFLUXDB_VERSION=3.12.4
# Fri, 18 Dec 2026 00:00:42 GMT
RUN case "$(dpkg --print-architecture)" in         amd64) ARCH=amd64 ;;         arm64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     tar --strip-components 1 -C /usr/lib/influxdb3 -xvf "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     mv /usr/lib/influxdb3/influxdb3 /usr/bin/influxdb3 &&     chown -R influxdb3:influxdb3 /var/lib/influxdb3 /plugins &&     chown -R root:root /usr/lib/influxdb3 &&     rm  "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" # buildkit
# Fri, 18 Dec 2026 00:00:42 GMT
COPY entrypoint.sh /usr/bin/entrypoint.sh # buildkit
# Fri, 18 Dec 2026 00:00:42 GMT
USER influxdb3
# Fri, 18 Dec 2026 00:00:43 GMT
RUN mkdir ~/.influxdb3 # buildkit
# Fri, 18 Dec 2026 00:00:43 GMT
ENV INFLUXDB3_PLUGIN_DIR=/plugins
# Fri, 18 Dec 2026 00:00:43 GMT
ENV INFLUXDB3_DATA_DIR=/home/influxdb3/.influxdb3
# Fri, 18 Dec 2026 00:00:43 GMT
ENV INFLUXDB3_SERVE_INVOCATION_METHOD=docker-hub
# Fri, 18 Dec 2026 00:00:43 GMT
ENV INFLUXDB_IOX_DB_DIR=/var/lib/influxdb3
# Fri, 18 Dec 2026 00:00:43 GMT
ENV INFLUXDB3_LOG_FILTER=info
# Fri, 18 Dec 2026 00:00:43 GMT
EXPOSE map[8181/tcp:{}]
# Fri, 18 Dec 2026 00:00:43 GMT
ENTRYPOINT ["/usr/bin/entrypoint.sh"]
# Fri, 18 Dec 2026 00:00:43 GMT
CMD ["influxdb3" "serve"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:75a49c3e3e62db16fc6bb89ec9895798644640cfd9e0d2568ccbc456fc62437a`  
		Last Modified: Fri, 18 Dec 2026 00:01:37 GMT  
		Size: 6.6 MB (6634010 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c25d0a958f949d9dd3facc516ac97e223522a16e0bc22649e55aa0ce954eea35`  
		Last Modified: Fri, 18 Dec 2026 00:01:36 GMT  
		Size: 3.7 KB (3651 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:814d2035fa03e014d9d0e50457dfb6bbae811ee9699fd02172eb12723106814c`  
		Last Modified: Fri, 18 Dec 2026 00:01:39 GMT  
		Size: 110.7 MB (110668512 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9c51cbbc9a47ea3c7f725b209acc41ef4da9b870ae2ac958a5e0acc1deba51f9`  
		Last Modified: Fri, 18 Dec 2026 00:01:36 GMT  
		Size: 519.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ec524016024e5531bcf4dd46ec857bd965599287b3648327b684eb139fd3bb8f`  
		Last Modified: Fri, 18 Dec 2026 00:01:30 GMT  
		Size: 149.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:core` - unknown; unknown

```console
$ docker pull influxdb@sha256:9c34dfcc7f352cfc11cf90c1ef8654f3335b624381146117b511f3fd07961510
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2348165 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0949f8c7be10d60f080877cfbeb077646948788ae974ed12e959ce07e7dd2bdf`

```dockerfile
```

-	Layers:
	-	`sha256:22a5ccc264281c75e7673b137018a67122b40cd0c5fdeed29ea6863307526945`  
		Last Modified: Fri, 18 Dec 2026 00:01:36 GMT  
		Size: 2.3 MB (2330375 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4d6f8d45216b1858eb7ba2ae02262d68fadbcf0709d10c3e2d45b79eb95c34ee`  
		Last Modified: Fri, 18 Dec 2026 00:01:36 GMT  
		Size: 17.8 KB (17790 bytes)  
		MIME: application/vnd.in-toto+json

## `influxdb:data`

```console
$ docker pull influxdb@sha256:7928d307eff9201bd3c86915466eb3577f4272417640fac229302f0b5e5e9564
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `influxdb:data` - linux; amd64

```console
$ docker pull influxdb@sha256:775e3286100c63a88bbd43cba23953c269f265954f29973fb820eb51a7cf359a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **126.5 MB (126481444 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:88e212356ddc0d10d5c9ccae977bb95fd0cd83c9280def754b651fb999d03d05`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:40:42 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:33:00 GMT
ENV INFLUXDB_VERSION=1.12.5-c1.12.5
# Sat, 19 Dec 2026 03:33:00 GMT
ENV INFLUXDB_PR=
# Sat, 19 Dec 2026 03:33:00 GMT
ENV INFLUXDB_PV=1.12.5-c1.12.5
# Sat, 19 Dec 2026 03:33:00 GMT
RUN curl -fsSLO "https://dl.influxdata.com/enterprise/releases/influxdb-data_${INFLUXDB_PV}_amd64.deb.asc"          -fsSLO "https://dl.influxdata.com/enterprise/releases/influxdb-data_${INFLUXDB_PV}_amd64.deb" &&     gpg --batch --keyserver hkp://keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb-data_${INFLUXDB_PV}_amd64.deb.asc"         "influxdb-data_${INFLUXDB_PV}_amd64.deb" &&     export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         "/influxdb-data_${INFLUXDB_PV}_amd64.deb" &&     rm -r "influxdb-data_${INFLUXDB_PV}_amd64.deb.asc"           "influxdb-data_${INFLUXDB_PV}_amd64.deb"           /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:33:00 GMT
COPY influxdb.conf /etc/influxdb/influxdb.conf # buildkit
# Sat, 19 Dec 2026 03:33:00 GMT
EXPOSE map[8086/tcp:{}]
# Sat, 19 Dec 2026 03:33:00 GMT
VOLUME [/var/lib/influxdb]
# Sat, 19 Dec 2026 03:33:00 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Sat, 19 Dec 2026 03:33:00 GMT
COPY init-influxdb.sh /init-influxdb.sh # buildkit
# Sat, 19 Dec 2026 03:33:00 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 19 Dec 2026 03:33:00 GMT
CMD ["influxd"]
```

-	Layers:
	-	`sha256:7a0f09ed50fc45b7720dfd8e71b473402e44de0efabdc9f035e153a488a19033`  
		Last Modified: Sat, 19 Dec 2026 01:15:57 GMT  
		Size: 48.5 MB (48533776 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:947a1ddac05962828b377dd99187238e77dba9c240bdc36c788f0b9d61ad614d`  
		Last Modified: Sat, 19 Dec 2026 02:40:51 GMT  
		Size: 23.9 MB (23873314 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5d0bf554aae594cb164f8bdbe786f08d998ed9d347a3cdc63918bb308805ae0`  
		Last Modified: Sat, 19 Dec 2026 03:33:15 GMT  
		Size: 54.1 MB (54072579 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3de87a24f3b1a643e86d6375c98d9ca6483c30d6d65138154bf8ef477597c1bf`  
		Last Modified: Sat, 19 Dec 2026 03:33:14 GMT  
		Size: 242.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f21f5cc47e5ad785dd1290fe79aaa0c8954bfa74931c8c2509fa37cdb8a2012d`  
		Last Modified: Sat, 19 Dec 2026 03:33:14 GMT  
		Size: 251.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d7edf2e7de14a72fad7c9c3b9824fda60ad3c50ece6bb9c9b46d817f96dcc109`  
		Last Modified: Sat, 19 Dec 2026 03:33:14 GMT  
		Size: 1.3 KB (1282 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:data` - unknown; unknown

```console
$ docker pull influxdb@sha256:99cd15206bd1ef37d46904dd82ca636ede4215504a9e010e6a6bdfac249636cc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5150160 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:380309d09e99eb32a73c68a3b5a0ee886a29d1abf0f91f48b0544edfb0a9f02a`

```dockerfile
```

-	Layers:
	-	`sha256:6a4acb8af0cbb10994a8a29fb045967ecff092ac26f8f9a435998c53c569f4da`  
		Last Modified: Sat, 19 Dec 2026 03:33:14 GMT  
		Size: 5.1 MB (5136006 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9840d5fdb4b4f76c2378ef357042d9a0d2c3c2558c14aacf8935937da7f9362c`  
		Last Modified: Sat, 19 Dec 2026 03:33:14 GMT  
		Size: 14.2 KB (14154 bytes)  
		MIME: application/vnd.in-toto+json

## `influxdb:data-alpine`

```console
$ docker pull influxdb@sha256:c60d7821f359eb2bece86a373c841689762a22e44b20b719e9626fb74be7f769
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `influxdb:data-alpine` - linux; amd64

```console
$ docker pull influxdb@sha256:ad9836bc4789dfd1534a07b3572c13586a822a5ebc6b30a75627e1452e0cfb7a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **62.0 MB (61992781 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2426c5e66db2dbb89e37c753a09bcd8fa60b39f1051b46abd6a4ea9afd1e462c`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:51 GMT
ADD alpine-minirootfs-3.23.8-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:51 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 21:03:44 GMT
RUN apk add --no-cache tzdata bash ca-certificates &&     update-ca-certificates # buildkit
# Tue, 08 Dec 2026 21:03:49 GMT
ENV INFLUXDB_VERSION=1.12.5-c1.12.5
# Tue, 08 Dec 2026 21:03:49 GMT
ENV INFLUXDB_PR=
# Tue, 08 Dec 2026 21:03:49 GMT
ENV INFLUXDB_PV=1.12.5-c1.12.5
# Tue, 08 Dec 2026 21:03:49 GMT
RUN apk add --no-cache --virtual .build-deps curl gnupg tar &&     curl -fsSLO "https://dl.influxdata.com/enterprise/releases/influxdb-data-${INFLUXDB_PV}_linux_amd64.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/enterprise/releases/influxdb-data-${INFLUXDB_PV}_linux_amd64.tar.gz" &&     gpg --batch --keyserver hkp://keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb-data-${INFLUXDB_PV}_linux_amd64.tar.gz.asc"         "influxdb-data-${INFLUXDB_PV}_linux_amd64.tar.gz" &&     tar -xvf "influxdb-data-${INFLUXDB_PV}_linux_amd64.tar.gz"         -C /usr/bin --strip-components 1 --wildcards             'influxdb-*/influx'             'influxdb-*/influx_inspect'             'influxdb-*/influxd' &&     rm "influxdb-data-${INFLUXDB_PV}_linux_amd64.tar.gz.asc"        "influxdb-data-${INFLUXDB_PV}_linux_amd64.tar.gz" &&     apk del .build-deps # buildkit
# Tue, 08 Dec 2026 21:03:49 GMT
COPY influxdb.conf /etc/influxdb/influxdb.conf # buildkit
# Tue, 08 Dec 2026 21:03:49 GMT
EXPOSE map[8086/tcp:{}]
# Tue, 08 Dec 2026 21:03:49 GMT
VOLUME [/var/lib/influxdb]
# Tue, 08 Dec 2026 21:03:49 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 08 Dec 2026 21:03:49 GMT
COPY init-influxdb.sh /init-influxdb.sh # buildkit
# Tue, 08 Dec 2026 21:03:49 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 08 Dec 2026 21:03:49 GMT
CMD ["influxd"]
```

-	Layers:
	-	`sha256:74c614fb2c68574f50c582dcc9c18c46618bd6ff2019768190aacfb861ce51d2`  
		Last Modified: Thu, 05 Nov 2026 18:00:58 GMT  
		Size: 3.9 MB (3852589 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1a066a7e1f3d00856fabb579f52757d19dd63678e898f5d885bd1fd775a5be13`  
		Last Modified: Tue, 08 Dec 2026 21:04:01 GMT  
		Size: 1.2 MB (1225124 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7472dcde958b571f589ba8b5c40cefe6f7e7868748cca459ca273d8b984767f8`  
		Last Modified: Tue, 08 Dec 2026 21:04:03 GMT  
		Size: 56.9 MB (56913295 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e5908eb9c6aaf3f822867326909b4205fe059bb0bfc20b195e0de50c9762f31`  
		Last Modified: Tue, 08 Dec 2026 21:04:01 GMT  
		Size: 241.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:beb5f4571b3cf4096c3c337595c9f911041b029b2b139702eeea0efe69b67c3e`  
		Last Modified: Tue, 08 Dec 2026 21:04:01 GMT  
		Size: 251.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:993860be2c6d57aacb10dc1f6835f2eb7d51891a1ac38f847cb3e85dfdf601f5`  
		Last Modified: Tue, 08 Dec 2026 21:04:02 GMT  
		Size: 1.3 KB (1281 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:data-alpine` - unknown; unknown

```console
$ docker pull influxdb@sha256:434a3629aad9b86a2bf4d303b67063dbf03e2ff83a6c744f46e3502efbf87e6d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **790.3 KB (790273 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:600975f3607926a57ff650e6817c662fa2bbeed4c5081733a4c9765215262ee0`

```dockerfile
```

-	Layers:
	-	`sha256:fb14e33628ae3a587bbc47de00b2e795357468b88cb9b65a1aa9f8e48056db54`  
		Last Modified: Tue, 08 Dec 2026 21:04:01 GMT  
		Size: 774.7 KB (774743 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e445b4f54e3caa791261e18ff714dec227a8bc51f8893623fe4c775c5af35121`  
		Last Modified: Tue, 08 Dec 2026 21:04:01 GMT  
		Size: 15.5 KB (15530 bytes)  
		MIME: application/vnd.in-toto+json

## `influxdb:enterprise`

```console
$ docker pull influxdb@sha256:d221beef9ae181628c53fad858e7d619fc9fafd06d085f311b8c0e890d9f76b5
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `influxdb:enterprise` - linux; amd64

```console
$ docker pull influxdb@sha256:84eab979bbea75fd024ed9d8f78795b2aa8016ef351eaec1f1e5e3a3172d06f9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **205.4 MB (205374121 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6221bf5b63a9f724a9563698e4cdb566f1de3475bb1097106d989289a0eb7077`
-	Entrypoint: `["\/usr\/bin\/entrypoint.sh"]`
-	Default Command: `["influxdb3","serve"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:33 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:33 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:33 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:28:36 GMT
ADD file:386e8095830c34a79fdb0d6c794ef42edc41f22d265be423b66bf5f7812db703 in / 
# Mon, 14 Dec 2026 21:28:37 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 23:59:56 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         ca-certificates         curl         gettext-base         gnupg         libssl3 &&     rm -rf /var/lib/apt/lists* # buildkit
# Thu, 17 Dec 2026 23:59:56 GMT
RUN groupadd --gid 1500 influxdb3 &&     useradd  --uid 1500 --gid influxdb3 --shell /bin/bash --create-home influxdb3 &&     mkdir -p /var/lib/influxdb3              /usr/lib/influxdb3              /plugins # buildkit
# Fri, 18 Dec 2026 00:01:23 GMT
ENV INFLUXDB_VERSION=3.12.4
# Fri, 18 Dec 2026 00:01:23 GMT
RUN case "$(dpkg --print-architecture)" in         amd64) ARCH=amd64 ;;         arm64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     tar --strip-components 1 -C /usr/lib/influxdb3 -xvf "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     mv /usr/lib/influxdb3/influxdb3 /usr/bin/influxdb3 &&     chown -R influxdb3:influxdb3 /var/lib/influxdb3 /plugins &&     chown -R root:root /usr/lib/influxdb3 &&     rm  "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" # buildkit
# Fri, 18 Dec 2026 00:01:23 GMT
COPY entrypoint.sh /usr/bin/entrypoint.sh # buildkit
# Fri, 18 Dec 2026 00:01:23 GMT
USER influxdb3
# Fri, 18 Dec 2026 00:01:23 GMT
RUN mkdir ~/.influxdb3 # buildkit
# Fri, 18 Dec 2026 00:01:23 GMT
ENV INFLUXDB3_PLUGIN_DIR=/plugins
# Fri, 18 Dec 2026 00:01:23 GMT
ENV INFLUXDB3_DATA_DIR=/home/influxdb3/.influxdb3
# Fri, 18 Dec 2026 00:01:23 GMT
ENV INFLUXDB3_SERVE_INVOCATION_METHOD=docker-hub
# Fri, 18 Dec 2026 00:01:23 GMT
ENV INFLUXDB_IOX_DB_DIR=/var/lib/influxdb3
# Fri, 18 Dec 2026 00:01:23 GMT
ENV INFLUXDB3_LOG_FILTER=info
# Fri, 18 Dec 2026 00:01:23 GMT
EXPOSE map[8181/tcp:{}]
# Fri, 18 Dec 2026 00:01:23 GMT
ENTRYPOINT ["/usr/bin/entrypoint.sh"]
# Fri, 18 Dec 2026 00:01:23 GMT
CMD ["influxdb3" "serve"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c0299eb122e5a944987ba8c3400f9d072728a52e7f14e28e2ad54de8923b276b`  
		Last Modified: Fri, 18 Dec 2026 00:01:04 GMT  
		Size: 6.6 MB (6621770 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b64bf72d3f4c35f5269d788367f838baccda93d691bee146155365728a5e081e`  
		Last Modified: Fri, 18 Dec 2026 00:01:03 GMT  
		Size: 3.7 KB (3651 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d33519ea1463f94e778efe3212f55369d45f5a188995d53205aa52024eefdd4f`  
		Last Modified: Fri, 18 Dec 2026 00:02:16 GMT  
		Size: 169.0 MB (168952208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4779e8d6e867463d806bfd0b95f401db585addf7b43e434077d624d875303a2a`  
		Last Modified: Fri, 18 Dec 2026 00:02:13 GMT  
		Size: 518.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:658bfe03e0fb0f1ad182679947aa34d09bd6a74f01b8276b94e9fab5c147f1e4`  
		Last Modified: Fri, 18 Dec 2026 00:02:13 GMT  
		Size: 149.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:enterprise` - unknown; unknown

```console
$ docker pull influxdb@sha256:9bee8bcce9fbb9fed21d113ecc4cdcf0494b32d84ea6d38f4510a011d92cdd12
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2347161 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1984ac2e25384140d051730f6bef80748c1450fac6e136cfdf34db630b70f528`

```dockerfile
```

-	Layers:
	-	`sha256:69c1e5fce7eb433b8f38b88e4b6a371fa6217616fc10476763efae8dca4a94d1`  
		Last Modified: Fri, 18 Dec 2026 00:02:13 GMT  
		Size: 2.3 MB (2329341 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2f164afbe4a99166ec8ff16258d1a9f9ad4c139950fb06f381046e2dff6ae0ed`  
		Last Modified: Fri, 18 Dec 2026 00:02:13 GMT  
		Size: 17.8 KB (17820 bytes)  
		MIME: application/vnd.in-toto+json

### `influxdb:enterprise` - linux; arm64 variant v8

```console
$ docker pull influxdb@sha256:f593de10025f08854279f548bde3fd4d1fa452f6760c46f57591947ebb0c7c45
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **192.5 MB (192532300 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:69a27a660bd269965e4aae7a00e76baa14c6125fb30ffd581082723147dd65bb`
-	Entrypoint: `["\/usr\/bin\/entrypoint.sh"]`
-	Default Command: `["influxdb3","serve"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:59 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:59 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:29:02 GMT
ADD file:4083c8fc46a7ac99a1dbd21c49b0aac6cbb5f4b22a18d9ea2e5006913a76784d in / 
# Mon, 14 Dec 2026 21:29:02 GMT
CMD ["/bin/bash"]
# Fri, 18 Dec 2026 00:00:45 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         ca-certificates         curl         gettext-base         gnupg         libssl3 &&     rm -rf /var/lib/apt/lists* # buildkit
# Fri, 18 Dec 2026 00:00:45 GMT
RUN groupadd --gid 1500 influxdb3 &&     useradd  --uid 1500 --gid influxdb3 --shell /bin/bash --create-home influxdb3 &&     mkdir -p /var/lib/influxdb3              /usr/lib/influxdb3              /plugins # buildkit
# Fri, 18 Dec 2026 00:00:54 GMT
ENV INFLUXDB_VERSION=3.12.4
# Fri, 18 Dec 2026 00:00:54 GMT
RUN case "$(dpkg --print-architecture)" in         amd64) ARCH=amd64 ;;         arm64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     tar --strip-components 1 -C /usr/lib/influxdb3 -xvf "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     mv /usr/lib/influxdb3/influxdb3 /usr/bin/influxdb3 &&     chown -R influxdb3:influxdb3 /var/lib/influxdb3 /plugins &&     chown -R root:root /usr/lib/influxdb3 &&     rm  "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" # buildkit
# Fri, 18 Dec 2026 00:00:54 GMT
COPY entrypoint.sh /usr/bin/entrypoint.sh # buildkit
# Fri, 18 Dec 2026 00:00:54 GMT
USER influxdb3
# Fri, 18 Dec 2026 00:00:54 GMT
RUN mkdir ~/.influxdb3 # buildkit
# Fri, 18 Dec 2026 00:00:54 GMT
ENV INFLUXDB3_PLUGIN_DIR=/plugins
# Fri, 18 Dec 2026 00:00:54 GMT
ENV INFLUXDB3_DATA_DIR=/home/influxdb3/.influxdb3
# Fri, 18 Dec 2026 00:00:54 GMT
ENV INFLUXDB3_SERVE_INVOCATION_METHOD=docker-hub
# Fri, 18 Dec 2026 00:00:54 GMT
ENV INFLUXDB_IOX_DB_DIR=/var/lib/influxdb3
# Fri, 18 Dec 2026 00:00:54 GMT
ENV INFLUXDB3_LOG_FILTER=info
# Fri, 18 Dec 2026 00:00:54 GMT
EXPOSE map[8181/tcp:{}]
# Fri, 18 Dec 2026 00:00:54 GMT
ENTRYPOINT ["/usr/bin/entrypoint.sh"]
# Fri, 18 Dec 2026 00:00:54 GMT
CMD ["influxdb3" "serve"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:acf1a8e35b5d60d248ef99230efa2ddfaaa13f4923223518739a6b70a63d03b6`  
		Last Modified: Fri, 18 Dec 2026 00:01:42 GMT  
		Size: 6.6 MB (6633946 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61b4f56b75bc7d6fe495292aee75a1204bcd1ef09bea66ca261958bb8d5f30ba`  
		Last Modified: Fri, 18 Dec 2026 00:01:42 GMT  
		Size: 3.6 KB (3646 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:504492859fcf459374cc86fda521d0f9a2bbbf9b77220295b4b6b822368d7edc`  
		Last Modified: Fri, 18 Dec 2026 00:01:45 GMT  
		Size: 156.9 MB (156926322 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6ac1970c71de589418862d4d935e7197ff478aa3d340df9c8d9e80f5ea76556`  
		Last Modified: Fri, 18 Dec 2026 00:01:42 GMT  
		Size: 519.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e761422946b5b31bef1e79aa1bc4f9a45319d1866eadf828865e0e4973fb009`  
		Last Modified: Fri, 18 Dec 2026 00:01:43 GMT  
		Size: 151.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:enterprise` - unknown; unknown

```console
$ docker pull influxdb@sha256:89daf578315a294179683ffc36c903bb529b5504faaabf9c8eda021570300997
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2348393 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a6d34b51b3e300707556347db091d0211abef6ce6392b04944375dd299093ad6`

```dockerfile
```

-	Layers:
	-	`sha256:ea6fe5f97e5a7aba9c2628885c37d34223ad9d70b4299df587e2cdd6e0875451`  
		Last Modified: Fri, 18 Dec 2026 00:01:42 GMT  
		Size: 2.3 MB (2330423 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a4f19c9bd96c89ab16644ebd7db1e0dc4a855f6643b95c6175352abcc04d04d5`  
		Last Modified: Fri, 18 Dec 2026 00:01:42 GMT  
		Size: 18.0 KB (17970 bytes)  
		MIME: application/vnd.in-toto+json

## `influxdb:latest`

```console
$ docker pull influxdb@sha256:31744e294887be53884d2f1dc4b933d652c6be0517f3334171ca3be2d945b065
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `influxdb:latest` - linux; amd64

```console
$ docker pull influxdb@sha256:0c5c7d24cbf62dc9240077eacce29903b409f0d36a22c8913d513436b112dd0d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **112.8 MB (112795732 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cc93ec49a64c7efed0044974ae508bfd835712d95b52ec4bb9f8224e7a692aea`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:42:07 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update -y &&     apt-get install -y --no-install-recommends       ca-certificates       curl       gnupg       util-linux &&     apt-get clean &&     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:42:07 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     curl -fL "https://github.com/TomWright/dasel/releases/download/v3.4.1/dasel_linux_${arch}.gz" | gzip -d > /usr/local/bin/dasel &&     case ${arch} in       amd64) echo '3c947a8dcd88856a32c172081db091c38059394fb57a15fa43871f6d046427e1  /usr/local/bin/dasel' ;;       arm64) echo 'a128c5554c53e6e4af880700adba1d212ce651db208da1592fb1cae0e959cbc6  /usr/local/bin/dasel' ;;     esac | sha256sum -c - &&     chmod +x /usr/local/bin/dasel &&     dasel version # buildkit
# Sat, 19 Dec 2026 02:42:07 GMT
RUN groupadd -r influxdb --gid=1000 &&     useradd -r -g influxdb --uid=1000 --create-home --home-dir=/home/influxdb --shell=/bin/bash influxdb # buildkit
# Sat, 19 Dec 2026 02:42:11 GMT
ENV INFLUXDB_VERSION=2.10.3
# Sat, 19 Dec 2026 02:42:11 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys       24C975CBA61A024EE1B631787C3D57159FC2F927 &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz"          -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc" &&     gpg --batch --verify "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc"                          "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz" &&     tar xzf "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz" &&     cp "influxdb2-${INFLUXDB_VERSION}/influxd" /usr/local/bin/influxd &&     rm -rf "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz"            "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc"            "influxdb2-${INFLUXDB_VERSION}" &&     influxd version # buildkit
# Sat, 19 Dec 2026 02:42:11 GMT
ENV INFLUX_CLI_VERSION=2.9.1
# Sat, 19 Dec 2026 02:42:12 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys       24C975CBA61A024EE1B631787C3D57159FC2F927 &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz"          -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc" &&     gpg --batch --verify "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc"                          "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz" &&     tar xzf "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz" -C /usr/local/bin ./influx &&     rm -rf "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz"            "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc" &&     influx version # buildkit
# Sat, 19 Dec 2026 02:42:12 GMT
RUN mkdir /docker-entrypoint-initdb.d &&     mkdir -p /var/lib/influxdb2 &&     chown -R influxdb:influxdb /var/lib/influxdb2 &&     mkdir -p /etc/influxdb2 &&     chown -R influxdb:influxdb /etc/influxdb2 # buildkit
# Sat, 19 Dec 2026 02:42:12 GMT
VOLUME [/var/lib/influxdb2 /etc/influxdb2]
# Sat, 19 Dec 2026 02:42:12 GMT
COPY default-config.yml /etc/defaults/influxdb2/config.yml # buildkit
# Sat, 19 Dec 2026 02:42:12 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Sat, 19 Dec 2026 02:42:12 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 19 Dec 2026 02:42:12 GMT
CMD ["influxd"]
# Sat, 19 Dec 2026 02:42:12 GMT
EXPOSE map[8086/tcp:{}]
# Sat, 19 Dec 2026 02:42:12 GMT
ENV INFLUX_CONFIGS_PATH=/etc/influxdb2/influx-configs
# Sat, 19 Dec 2026 02:42:12 GMT
ENV INFLUXD_INIT_PORT=9999
# Sat, 19 Dec 2026 02:42:12 GMT
ENV INFLUXD_INIT_PING_ATTEMPTS=600
# Sat, 19 Dec 2026 02:42:12 GMT
ENV DOCKER_INFLUXDB_INIT_CLI_CONFIG_NAME=default
```

-	Layers:
	-	`sha256:4f533ded413922a274cb1da49863b31e97ccade8007d1238b7644a7534bc3200`  
		Last Modified: Sat, 19 Dec 2026 01:16:14 GMT  
		Size: 28.3 MB (28253783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:889268a8e8d7ad32482cfc1486b05432a8fa5bd641b35aa17d4ee1f1edffee9e`  
		Last Modified: Sat, 19 Dec 2026 02:42:24 GMT  
		Size: 9.6 MB (9624816 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:92a8872dd1bfea1b1b65505547da9b17220145618eaf2774e150a4718182af95`  
		Last Modified: Sat, 19 Dec 2026 02:42:23 GMT  
		Size: 3.8 MB (3822782 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7993f5231bf59a0d43373d96d3bca6a2300e787607d211231deacb0224899613`  
		Last Modified: Sat, 19 Dec 2026 02:42:22 GMT  
		Size: 3.2 KB (3229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5ad85aade8912b81d7ff8ab82da6799a77b8efd18d459ca041bd19ae32adfd18`  
		Last Modified: Sat, 19 Dec 2026 02:42:25 GMT  
		Size: 57.6 MB (57607027 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8924e85f2616bbe864e7dee07f8d90bf7448eae1bcc9bf5618b1bf3143ab5c5`  
		Last Modified: Sat, 19 Dec 2026 02:42:24 GMT  
		Size: 13.5 MB (13476851 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6caceeb7a29a40d97961571b60918bd9332ebb3ce8cb42c1022592a8f5df344e`  
		Last Modified: Sat, 19 Dec 2026 02:42:25 GMT  
		Size: 209.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d05b2f1fc1bb4ac99b6e51441b70f32a4fa079c6dafa01f71a909194ce9545b8`  
		Last Modified: Sat, 19 Dec 2026 02:42:25 GMT  
		Size: 234.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c5edf4e6f0c089d7a0bf5f2b205e144bb1a28d690be59b17ccafd704af54b868`  
		Last Modified: Sat, 19 Dec 2026 02:42:25 GMT  
		Size: 6.8 KB (6801 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:latest` - unknown; unknown

```console
$ docker pull influxdb@sha256:a0bad6d73e1f8eeab532b47626246fa97486c1309f66ce4bf741c5a06c2e7aea
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.3 MB (3338315 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7b390cb677a96554bf772d5be3450a6f531edda5313176d6455f1c95a30b75d0`

```dockerfile
```

-	Layers:
	-	`sha256:63be4d5750ae0ff9fd8b41eb1773c480fd5a6ea70ea07934e3b86787a80d85a5`  
		Last Modified: Sat, 19 Dec 2026 02:42:23 GMT  
		Size: 3.3 MB (3309691 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:28f8bef4e90b0c04fc16b8d89ef47cdb139e7a84f6d0c9f0d0b9b00fdfbf8a2f`  
		Last Modified: Sat, 19 Dec 2026 02:42:23 GMT  
		Size: 28.6 KB (28624 bytes)  
		MIME: application/vnd.in-toto+json

### `influxdb:latest` - linux; arm64 variant v8

```console
$ docker pull influxdb@sha256:86edd5802ed6e84712ccc38b947e190399dd21369023d5276c1b710c66eabd98
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **108.1 MB (108129049 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3e320bad7f971ec6e2bc1bc1954a3e4288a244aac093819b804b04fce5c50683`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:46:25 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update -y &&     apt-get install -y --no-install-recommends       ca-certificates       curl       gnupg       util-linux &&     apt-get clean &&     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:46:26 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     curl -fL "https://github.com/TomWright/dasel/releases/download/v3.4.1/dasel_linux_${arch}.gz" | gzip -d > /usr/local/bin/dasel &&     case ${arch} in       amd64) echo '3c947a8dcd88856a32c172081db091c38059394fb57a15fa43871f6d046427e1  /usr/local/bin/dasel' ;;       arm64) echo 'a128c5554c53e6e4af880700adba1d212ce651db208da1592fb1cae0e959cbc6  /usr/local/bin/dasel' ;;     esac | sha256sum -c - &&     chmod +x /usr/local/bin/dasel &&     dasel version # buildkit
# Sat, 19 Dec 2026 02:46:26 GMT
RUN groupadd -r influxdb --gid=1000 &&     useradd -r -g influxdb --uid=1000 --create-home --home-dir=/home/influxdb --shell=/bin/bash influxdb # buildkit
# Sat, 19 Dec 2026 02:46:29 GMT
ENV INFLUXDB_VERSION=2.10.3
# Sat, 19 Dec 2026 02:46:29 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys       24C975CBA61A024EE1B631787C3D57159FC2F927 &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz"          -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc" &&     gpg --batch --verify "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc"                          "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz" &&     tar xzf "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz" &&     cp "influxdb2-${INFLUXDB_VERSION}/influxd" /usr/local/bin/influxd &&     rm -rf "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz"            "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc"            "influxdb2-${INFLUXDB_VERSION}" &&     influxd version # buildkit
# Sat, 19 Dec 2026 02:46:29 GMT
ENV INFLUX_CLI_VERSION=2.9.1
# Sat, 19 Dec 2026 02:46:31 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys       24C975CBA61A024EE1B631787C3D57159FC2F927 &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz"          -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc" &&     gpg --batch --verify "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc"                          "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz" &&     tar xzf "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz" -C /usr/local/bin ./influx &&     rm -rf "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz"            "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc" &&     influx version # buildkit
# Sat, 19 Dec 2026 02:46:31 GMT
RUN mkdir /docker-entrypoint-initdb.d &&     mkdir -p /var/lib/influxdb2 &&     chown -R influxdb:influxdb /var/lib/influxdb2 &&     mkdir -p /etc/influxdb2 &&     chown -R influxdb:influxdb /etc/influxdb2 # buildkit
# Sat, 19 Dec 2026 02:46:31 GMT
VOLUME [/var/lib/influxdb2 /etc/influxdb2]
# Sat, 19 Dec 2026 02:46:31 GMT
COPY default-config.yml /etc/defaults/influxdb2/config.yml # buildkit
# Sat, 19 Dec 2026 02:46:31 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Sat, 19 Dec 2026 02:46:31 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 19 Dec 2026 02:46:31 GMT
CMD ["influxd"]
# Sat, 19 Dec 2026 02:46:31 GMT
EXPOSE map[8086/tcp:{}]
# Sat, 19 Dec 2026 02:46:31 GMT
ENV INFLUX_CONFIGS_PATH=/etc/influxdb2/influx-configs
# Sat, 19 Dec 2026 02:46:31 GMT
ENV INFLUXD_INIT_PORT=9999
# Sat, 19 Dec 2026 02:46:31 GMT
ENV INFLUXD_INIT_PING_ATTEMPTS=600
# Sat, 19 Dec 2026 02:46:31 GMT
ENV DOCKER_INFLUXDB_INIT_CLI_CONFIG_NAME=default
```

-	Layers:
	-	`sha256:e8aec582d9747d2837a39db4c7b4a443b1e28562159b1ad600f6237f25b83900`  
		Last Modified: Sat, 19 Dec 2026 01:15:56 GMT  
		Size: 28.2 MB (28154115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f8f31ae2d1aaf3ee4ebdde35acad143e21b39ba4e9c8bb048eac4f51be1e0e47`  
		Last Modified: Sat, 19 Dec 2026 02:46:44 GMT  
		Size: 9.4 MB (9448995 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd0a1cd54d84342ae1bb3b6b8b1be04395b1d6c9d0d8c38ab4e96b2d1f61ce98`  
		Last Modified: Sat, 19 Dec 2026 02:46:43 GMT  
		Size: 3.5 MB (3459176 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee8816544af9df3b67489b08aaf5855f02031e039b6b9ab6fbbaedb6a918c915`  
		Last Modified: Sat, 19 Dec 2026 02:46:42 GMT  
		Size: 3.2 KB (3227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d57c4553b80fc5370358e8756cab5ea06259236573d938bb5326a0db9d99b256`  
		Last Modified: Sat, 19 Dec 2026 02:46:51 GMT  
		Size: 54.7 MB (54675413 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7998d3b9236d0197ed55b390862e4d973d1bce195e3bda58e2f1995b4c468d90`  
		Last Modified: Sat, 19 Dec 2026 02:46:48 GMT  
		Size: 12.4 MB (12380881 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b0be662cc609acd64c8efb09f634405fd72e7ad57606633dac0be9ca6768687`  
		Last Modified: Sat, 19 Dec 2026 02:46:46 GMT  
		Size: 208.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61aa49f136b2e9591acfabf68537e175ee73ead97d641a9737313e7f8012b32b`  
		Last Modified: Sat, 19 Dec 2026 02:46:47 GMT  
		Size: 234.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:30291cd7973464422acd57bf60919cc30374772cccde43927d19d3ad8ba2fc4e`  
		Last Modified: Sat, 19 Dec 2026 02:46:48 GMT  
		Size: 6.8 KB (6800 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:latest` - unknown; unknown

```console
$ docker pull influxdb@sha256:fc1eaa0b29d7a98de9e47173a97bd0dc6da2acdcee8c073b951f0769b5dedf88
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.3 MB (3336888 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:901b9bb8d0de6886ab19fa4b1efca0d1f0ffa3c42c08c32ffff0289782efdeab`

```dockerfile
```

-	Layers:
	-	`sha256:77534171e4e56f474fab3a1a4d30dc1553a62e5a7f3062abedd3112fc1ae6032`  
		Last Modified: Sat, 19 Dec 2026 02:46:43 GMT  
		Size: 3.3 MB (3308085 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b642cebf242c144c7e5269bc41e2625a142de739417cacb4f89589f22cfaf06c`  
		Last Modified: Sat, 19 Dec 2026 02:46:42 GMT  
		Size: 28.8 KB (28803 bytes)  
		MIME: application/vnd.in-toto+json

## `influxdb:meta`

```console
$ docker pull influxdb@sha256:e351aeb7eaf47245987f01e2a6c4752cfe2b0c711ae49e0609467fc355684f97
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `influxdb:meta` - linux; amd64

```console
$ docker pull influxdb@sha256:0ed4bff7d211dc5a96434df818d4c5a7bdce7b8407ee06797214f8de4a676ea7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **96.0 MB (96029192 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ac61283f64125c82ad085c21996b97fee0dde2a7eb19f3cc61011c358dcc2e66`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd-meta"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:40:42 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:33:12 GMT
ENV INFLUXDB_VERSION=1.12.5-c1.12.5
# Sat, 19 Dec 2026 03:33:12 GMT
ENV INFLUXDB_PR=
# Sat, 19 Dec 2026 03:33:12 GMT
ENV INFLUXDB_PV=1.12.5-c1.12.5
# Sat, 19 Dec 2026 03:33:12 GMT
RUN curl -fsSLO "https://dl.influxdata.com/enterprise/releases/influxdb-meta_${INFLUXDB_PV}_amd64.deb.asc"          -fsSLO "https://dl.influxdata.com/enterprise/releases/influxdb-meta_${INFLUXDB_PV}_amd64.deb" &&     gpg --batch --keyserver hkp://keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb-meta_${INFLUXDB_PV}_amd64.deb.asc"         "influxdb-meta_${INFLUXDB_PV}_amd64.deb" &&     export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         "/influxdb-meta_${INFLUXDB_PV}_amd64.deb" &&     rm -r "influxdb-meta_${INFLUXDB_PV}_amd64.deb.asc"           "influxdb-meta_${INFLUXDB_PV}_amd64.deb"           /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:33:12 GMT
COPY influxdb-meta.conf /etc/influxdb/influxdb-meta.conf # buildkit
# Sat, 19 Dec 2026 03:33:12 GMT
EXPOSE map[8091/tcp:{}]
# Sat, 19 Dec 2026 03:33:12 GMT
VOLUME [/var/lib/influxdb]
# Sat, 19 Dec 2026 03:33:12 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Sat, 19 Dec 2026 03:33:12 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 19 Dec 2026 03:33:12 GMT
CMD ["influxd-meta"]
```

-	Layers:
	-	`sha256:7a0f09ed50fc45b7720dfd8e71b473402e44de0efabdc9f035e153a488a19033`  
		Last Modified: Sat, 19 Dec 2026 01:15:57 GMT  
		Size: 48.5 MB (48533776 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:947a1ddac05962828b377dd99187238e77dba9c240bdc36c788f0b9d61ad614d`  
		Last Modified: Sat, 19 Dec 2026 02:40:51 GMT  
		Size: 23.9 MB (23873314 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bcb5545b0627b3b5f7cfdb75f24a30a9151b562e528228165cd9da5378672096`  
		Last Modified: Sat, 19 Dec 2026 03:33:22 GMT  
		Size: 23.6 MB (23621530 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef2c68918cc6e31333e54aa2755a247756e4f304ea5ac54dd4d289ee519fc422`  
		Last Modified: Sat, 19 Dec 2026 03:33:21 GMT  
		Size: 199.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fe518994059cd2568e030484587d279950833d4d066fe37767ff7f7e8e38f823`  
		Last Modified: Sat, 19 Dec 2026 03:33:21 GMT  
		Size: 373.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:meta` - unknown; unknown

```console
$ docker pull influxdb@sha256:1f860ec916e7ccc5756e985c9c889c674b84f9b108e8744f7f3b293df155ca17
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.8 MB (4829495 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f0a348ca93e88e7e38ea5e858719dd8fe1ebcec03e491b65f68d84febbbc27e8`

```dockerfile
```

-	Layers:
	-	`sha256:969a0325e6788b2e97dd30ff8c436fde3c0365ec650efab6e484e524520a52d6`  
		Last Modified: Sat, 19 Dec 2026 03:33:21 GMT  
		Size: 4.8 MB (4816831 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:69e4b63fc91cf4427fecbfb06b1c387ddddd6a764f4cc2d8c6bb63b32354b009`  
		Last Modified: Sat, 19 Dec 2026 03:33:22 GMT  
		Size: 12.7 KB (12664 bytes)  
		MIME: application/vnd.in-toto+json

## `influxdb:meta-alpine`

```console
$ docker pull influxdb@sha256:b0d320f89e58913527b9d545e74074fbabc8f636bb497b0d7fd1c2a4f390e9c8
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `influxdb:meta-alpine` - linux; amd64

```console
$ docker pull influxdb@sha256:57e9cf2334b8259bda178ecfcf6f8660a17a000c1c4f8788cc39b7a6ef231d6e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **31.6 MB (31550121 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b78704d1c226b5a57276a2ce2feca4105435da352ff14d3d2eba77d0e5e0e3aa`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd-meta"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:51 GMT
ADD alpine-minirootfs-3.23.8-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:51 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 21:04:04 GMT
RUN apk add --no-cache tzdata bash ca-certificates &&     update-ca-certificates # buildkit
# Tue, 08 Dec 2026 21:04:08 GMT
ENV INFLUXDB_VERSION=1.12.5-c1.12.5
# Tue, 08 Dec 2026 21:04:08 GMT
ENV INFLUXDB_PR=
# Tue, 08 Dec 2026 21:04:08 GMT
ENV INFLUXDB_PV=1.12.5-c1.12.5
# Tue, 08 Dec 2026 21:04:08 GMT
RUN apk add --no-cache --virtual .build-deps curl gnupg tar &&     curl -fsSLO "https://dl.influxdata.com/enterprise/releases/influxdb-meta-${INFLUXDB_PV}_linux_amd64.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/enterprise/releases/influxdb-meta-${INFLUXDB_PV}_linux_amd64.tar.gz" &&     gpg --batch --keyserver hkp://keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb-meta-${INFLUXDB_PV}_linux_amd64.tar.gz.asc"         "influxdb-meta-${INFLUXDB_PV}_linux_amd64.tar.gz" &&     tar -xvf "influxdb-meta-${INFLUXDB_PV}_linux_amd64.tar.gz"         -C /usr/bin --strip-components 1 --wildcards             'influxdb-*/influxd-ctl'             'influxdb-*/influxd-meta' &&     rm "influxdb-meta-${INFLUXDB_PV}_linux_amd64.tar.gz.asc"        "influxdb-meta-${INFLUXDB_PV}_linux_amd64.tar.gz" &&     apk del .build-deps # buildkit
# Tue, 08 Dec 2026 21:04:08 GMT
COPY influxdb-meta.conf /etc/influxdb/influxdb-meta.conf # buildkit
# Tue, 08 Dec 2026 21:04:08 GMT
EXPOSE map[8091/tcp:{}]
# Tue, 08 Dec 2026 21:04:08 GMT
VOLUME [/var/lib/influxdb]
# Tue, 08 Dec 2026 21:04:08 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 08 Dec 2026 21:04:08 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 08 Dec 2026 21:04:08 GMT
CMD ["influxd-meta"]
```

-	Layers:
	-	`sha256:74c614fb2c68574f50c582dcc9c18c46618bd6ff2019768190aacfb861ce51d2`  
		Last Modified: Thu, 05 Nov 2026 18:00:58 GMT  
		Size: 3.9 MB (3852589 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ada7b203d02c66cb523e8d2a6ed922c14b00616d98192dda68117937f88a897e`  
		Last Modified: Tue, 08 Dec 2026 21:04:15 GMT  
		Size: 1.2 MB (1225095 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f4fa7fb8432e4dfc4ee68ee0ebadf213a53af1c8400960b9d2b1c8fc33315e9`  
		Last Modified: Tue, 08 Dec 2026 21:04:16 GMT  
		Size: 26.5 MB (26471872 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba06a88bf1e78119c294f1a08fe103f4c5b2b33ec1d623fbca98211377d14d49`  
		Last Modified: Tue, 08 Dec 2026 21:04:15 GMT  
		Size: 193.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:468af013b97601d72627acc20bdf239b6df30f03013d188430306bdfa12eea7a`  
		Last Modified: Tue, 08 Dec 2026 21:04:15 GMT  
		Size: 372.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:meta-alpine` - unknown; unknown

```console
$ docker pull influxdb@sha256:72329f2f64e361dcc8e9b83969fc4dfa1b8c6610ba0f626835415cf1e1d24fbc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **682.5 KB (682513 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e131004034c452ce9aba5726242a2d704d6b17d51c3def5699bfa1a9c9cb5235`

```dockerfile
```

-	Layers:
	-	`sha256:39a7ff83e53c237f23d9f410d903d1bf98f973ed44d8e743ef46009b4b475d20`  
		Last Modified: Tue, 08 Dec 2026 21:04:15 GMT  
		Size: 668.6 KB (668581 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:993d5aff10ddc22b5d60c4c7b9afccbd1cb45b6ee9608413f4c49af9bc5c3b5e`  
		Last Modified: Tue, 08 Dec 2026 21:04:15 GMT  
		Size: 13.9 KB (13932 bytes)  
		MIME: application/vnd.in-toto+json
