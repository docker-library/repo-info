<!-- THIS FILE IS GENERATED VIA './update-remote.sh' -->

# Tags of `influxdb`

-	[`influxdb:1.11`](#influxdb111)
-	[`influxdb:1.11-alpine`](#influxdb111-alpine)
-	[`influxdb:1.11-data`](#influxdb111-data)
-	[`influxdb:1.11-data-alpine`](#influxdb111-data-alpine)
-	[`influxdb:1.11-meta`](#influxdb111-meta)
-	[`influxdb:1.11-meta-alpine`](#influxdb111-meta-alpine)
-	[`influxdb:1.11.10-data`](#influxdb11110-data)
-	[`influxdb:1.11.10-data-alpine`](#influxdb11110-data-alpine)
-	[`influxdb:1.11.10-meta`](#influxdb11110-meta)
-	[`influxdb:1.11.10-meta-alpine`](#influxdb11110-meta-alpine)
-	[`influxdb:1.11.8`](#influxdb1118)
-	[`influxdb:1.11.8-alpine`](#influxdb1118-alpine)
-	[`influxdb:1.12`](#influxdb112)
-	[`influxdb:1.12-alpine`](#influxdb112-alpine)
-	[`influxdb:1.12-data`](#influxdb112-data)
-	[`influxdb:1.12-data-alpine`](#influxdb112-data-alpine)
-	[`influxdb:1.12-meta`](#influxdb112-meta)
-	[`influxdb:1.12-meta-alpine`](#influxdb112-meta-alpine)
-	[`influxdb:1.12.4`](#influxdb1124)
-	[`influxdb:1.12.4-alpine`](#influxdb1124-alpine)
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
-	[`influxdb:3.11.10-core`](#influxdb31110-core)
-	[`influxdb:3.11.10-enterprise`](#influxdb31110-enterprise)
-	[`influxdb:3.12-core`](#influxdb312-core)
-	[`influxdb:3.12-enterprise`](#influxdb312-enterprise)
-	[`influxdb:3.12.3-core`](#influxdb3123-core)
-	[`influxdb:3.12.3-enterprise`](#influxdb3123-enterprise)
-	[`influxdb:alpine`](#influxdbalpine)
-	[`influxdb:core`](#influxdbcore)
-	[`influxdb:data`](#influxdbdata)
-	[`influxdb:data-alpine`](#influxdbdata-alpine)
-	[`influxdb:enterprise`](#influxdbenterprise)
-	[`influxdb:latest`](#influxdblatest)
-	[`influxdb:meta`](#influxdbmeta)
-	[`influxdb:meta-alpine`](#influxdbmeta-alpine)

## `influxdb:1.11`

```console
$ docker pull influxdb@sha256:3670ce2ab47add911034b4399509d7ac4610783d142ccaeebc0167e0f8eda962
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `influxdb:1.11` - linux; amd64

```console
$ docker pull influxdb@sha256:efec8fce4c25cbc244061c9eeae64b69bb8af4ca64fece607888d50c48197e16
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **116.1 MB (116063081 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:95a09ae2f41ff802677ea631f52542d835d6f482841cabd1ea036d2d61408081`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:39:14 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 21:03:42 GMT
RUN addgroup --system --gid 1500 influxdb &&     adduser --system --uid 1500 --ingroup influxdb --home /var/lib/influxdb --shell /bin/false influxdb # buildkit
# Tue, 08 Dec 2026 21:04:15 GMT
ARG INFLUXDB_VERSION=1.11.8
# Tue, 08 Dec 2026 21:04:15 GMT
# ARGS: INFLUXDB_VERSION=1.11.8
RUN gpg --batch --keyserver hkp://keyserver.ubuntu.com --recv-keys 24C975CBA61A024EE1B631787C3D57159FC2F927 &&     export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     case "$(dpkg --print-architecture)" in       *amd64) ARCH=amd64 ;;       *arm64) ARCH=arm64 ;;       *) exit 1 ;;     esac &&     export INFLUXDB_DEB=influxdb-${INFLUXDB_VERSION}-${ARCH}.deb &&     export INFLUXDB_ASC=influxdb-${INFLUXDB_VERSION}-${ARCH}.deb.asc &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/${INFLUXDB_DEB}" &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/${INFLUXDB_ASC}" &&     gpg --batch --verify "${INFLUXDB_ASC}" "${INFLUXDB_DEB}" &&     apt-get install -y "./${INFLUXDB_DEB}" &&     rm -rf "${INFLUXDB_DEB}"            "${INFLUXDB_ASC}" 	   /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 21:04:15 GMT
COPY influxdb.conf /etc/influxdb/influxdb.conf # buildkit
# Tue, 08 Dec 2026 21:04:15 GMT
EXPOSE map[8086/tcp:{}]
# Tue, 08 Dec 2026 21:04:15 GMT
VOLUME [/var/lib/influxdb]
# Tue, 08 Dec 2026 21:04:15 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 08 Dec 2026 21:04:15 GMT
COPY init-influxdb.sh /init-influxdb.sh # buildkit
# Tue, 08 Dec 2026 21:04:15 GMT
USER influxdb
# Tue, 08 Dec 2026 21:04:15 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 08 Dec 2026 21:04:15 GMT
CMD ["influxd"]
```

-	Layers:
	-	`sha256:1e6e7ca511b93bafc42241ad75a24d3a61d0ff7191dfcd2337b8c61b142d978b`  
		Last Modified: Tue, 24 Nov 2026 03:39:45 GMT  
		Size: 48.5 MB (48526379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bdae095a5e1967682906bd4de72089b39695c9f840e0639c2cae2c959288ec67`  
		Last Modified: Tue, 24 Nov 2026 04:39:23 GMT  
		Size: 23.9 MB (23873253 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d642e398581f16726ee7f458f336c61ca3ffecf19e8ee9f415ec70fed1b637a`  
		Last Modified: Tue, 08 Dec 2026 21:04:00 GMT  
		Size: 1.2 KB (1195 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9c4990a5f44658b1ceeb9284b29e2775daec5f2633652a581f5ae8c4e1127c6e`  
		Last Modified: Tue, 08 Dec 2026 21:04:28 GMT  
		Size: 43.7 MB (43660540 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1c4d5dc1f0d80adde6359453d83ea61c24756e05fd5d40674fe8cac381db3d60`  
		Last Modified: Tue, 08 Dec 2026 21:04:27 GMT  
		Size: 223.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b7846549b65433e78974304a6a2cc6fff489531fcb23e27394fedee6ad9837e4`  
		Last Modified: Tue, 08 Dec 2026 21:04:26 GMT  
		Size: 209.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8bba9e501332839344998678ccb8d170eb9563256a5c463122b55274b98118e3`  
		Last Modified: Tue, 08 Dec 2026 21:04:26 GMT  
		Size: 1.3 KB (1282 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:1.11` - unknown; unknown

```console
$ docker pull influxdb@sha256:6c2f30a776c6d24cca681edda2290fc073f521053a2a4ce251d0be98f64a726b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.1 MB (5097312 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:12eab70e971f366ee40ccb38fcb202462180433c3f324c736e28b46d20e0e0b5`

```dockerfile
```

-	Layers:
	-	`sha256:b309ba37d2fa34d27072b12d825cd496072ce40a3cb1c1c64fb81dc7686b318d`  
		Last Modified: Tue, 08 Dec 2026 21:04:27 GMT  
		Size: 5.1 MB (5081826 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:77ce07e56ad139804af3842958a585210cc4d79cfa0f5bee203dd2b68d6f0106`  
		Last Modified: Tue, 08 Dec 2026 21:04:26 GMT  
		Size: 15.5 KB (15486 bytes)  
		MIME: application/vnd.in-toto+json

### `influxdb:1.11` - linux; arm64 variant v8

```console
$ docker pull influxdb@sha256:d4bb8f5ae816893b3877787fb74a0180ea67f3139e945763ec845c29366ded28
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **113.0 MB (112988129 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:883b80ffe2c642c70b41cc3f7d370484dbf8e047eafd6e4b438aedb968cea040`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:43:24 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 21:03:59 GMT
RUN addgroup --system --gid 1500 influxdb &&     adduser --system --uid 1500 --ingroup influxdb --home /var/lib/influxdb --shell /bin/false influxdb # buildkit
# Tue, 08 Dec 2026 21:04:08 GMT
ARG INFLUXDB_VERSION=1.11.8
# Tue, 08 Dec 2026 21:04:08 GMT
# ARGS: INFLUXDB_VERSION=1.11.8
RUN gpg --batch --keyserver hkp://keyserver.ubuntu.com --recv-keys 24C975CBA61A024EE1B631787C3D57159FC2F927 &&     export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     case "$(dpkg --print-architecture)" in       *amd64) ARCH=amd64 ;;       *arm64) ARCH=arm64 ;;       *) exit 1 ;;     esac &&     export INFLUXDB_DEB=influxdb-${INFLUXDB_VERSION}-${ARCH}.deb &&     export INFLUXDB_ASC=influxdb-${INFLUXDB_VERSION}-${ARCH}.deb.asc &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/${INFLUXDB_DEB}" &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/${INFLUXDB_ASC}" &&     gpg --batch --verify "${INFLUXDB_ASC}" "${INFLUXDB_DEB}" &&     apt-get install -y "./${INFLUXDB_DEB}" &&     rm -rf "${INFLUXDB_DEB}"            "${INFLUXDB_ASC}" 	   /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 21:04:08 GMT
COPY influxdb.conf /etc/influxdb/influxdb.conf # buildkit
# Tue, 08 Dec 2026 21:04:08 GMT
EXPOSE map[8086/tcp:{}]
# Tue, 08 Dec 2026 21:04:08 GMT
VOLUME [/var/lib/influxdb]
# Tue, 08 Dec 2026 21:04:08 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 08 Dec 2026 21:04:08 GMT
COPY init-influxdb.sh /init-influxdb.sh # buildkit
# Tue, 08 Dec 2026 21:04:08 GMT
USER influxdb
# Tue, 08 Dec 2026 21:04:08 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 08 Dec 2026 21:04:08 GMT
CMD ["influxd"]
```

-	Layers:
	-	`sha256:5253071eb43403aa847239c81e354ab7f008a222e5f909eb323f9db555504a95`  
		Last Modified: Tue, 24 Nov 2026 03:39:43 GMT  
		Size: 48.4 MB (48412261 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:41e80db409d5b905f3c0d8228a2f82637b923bf2af30b11e87cb3b42e5e070d7`  
		Last Modified: Tue, 24 Nov 2026 04:43:36 GMT  
		Size: 23.4 MB (23440379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:393a4935bf236d6faa12c883f2d54b398cc2a336bf4606062c5da62b0f78f729`  
		Last Modified: Tue, 08 Dec 2026 21:04:20 GMT  
		Size: 1.2 KB (1195 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9be845344db23a26008dcb15ce2cd669c87dc8965e7b8dce1c6af7de4903e325`  
		Last Modified: Tue, 08 Dec 2026 21:04:21 GMT  
		Size: 41.1 MB (41132575 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6bf85fc6aca8a10d3b19b6bfc41bf4712832b245d26ed264a0f7374b82da647d`  
		Last Modified: Tue, 08 Dec 2026 21:04:20 GMT  
		Size: 227.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9805a2daa9d493d3f1d09da35b2659d1c6ce27865e8e35bd27d50851e19556b5`  
		Last Modified: Tue, 08 Dec 2026 21:04:20 GMT  
		Size: 210.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:34bef62b037519bebb6020e074e7f87b8314d26fdb62c52337306871ff3e9caf`  
		Last Modified: Tue, 08 Dec 2026 21:04:21 GMT  
		Size: 1.3 KB (1282 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:1.11` - unknown; unknown

```console
$ docker pull influxdb@sha256:42d3a31bf613885b0d120de6aa80721cc47be4f581c6b93bac722a3babc6834c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.1 MB (5096872 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bc3b241352b6d070d66e03cd988faad5a59d13cfc7da98c0461e0748b1a37375`

```dockerfile
```

-	Layers:
	-	`sha256:e043098167ced889200ca14c13d5488bf7745ad7ddc4e80ba56c2efc9d2aba13`  
		Last Modified: Tue, 08 Dec 2026 21:04:20 GMT  
		Size: 5.1 MB (5081291 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f8a2120c2cf070480674e8e04870bd647659d8605719d4ee28033a64ce537dc6`  
		Last Modified: Tue, 08 Dec 2026 21:04:20 GMT  
		Size: 15.6 KB (15581 bytes)  
		MIME: application/vnd.in-toto+json

## `influxdb:1.11-alpine`

```console
$ docker pull influxdb@sha256:09ec3f849a8d4a7e4c0f4fc013f95c0abe54106c12def5a2047316d437457a34
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `influxdb:1.11-alpine` - linux; amd64

```console
$ docker pull influxdb@sha256:a96658b17ab17b23cbed4fafce84c2c2a753dcaaa1ec1cc13ddbe48204a77556
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **46.1 MB (46067588 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9abaa3a75088a282bb1bb9544007c6d362d0f45b99140f6668a865e4cc1a4e7f`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:51 GMT
ADD alpine-minirootfs-3.23.8-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:51 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 21:04:09 GMT
RUN apk add --no-cache       bash       ca-certificates       tzdata &&     update-ca-certificates # buildkit
# Tue, 08 Dec 2026 21:04:15 GMT
ARG INFLUXDB_VERSION=1.11.8
# Tue, 08 Dec 2026 21:04:15 GMT
# ARGS: INFLUXDB_VERSION=1.11.8
RUN apk add --no-cache --virtual .build-deps       curl       gnupg       tar &&     gpg --batch --keyserver hkp://keyserver.ubuntu.com --recv-keys 24C975CBA61A024EE1B631787C3D57159FC2F927 &&     case "$(apk --print-arch)" in       x86_64)  ARCH=amd64 ;;       aarch64) ARCH=arm64 ;;       *) exit 1 ;;     esac &&     export INFLUXDB_TAR=influxdb-${INFLUXDB_VERSION}-linux-${ARCH}.tar.gz &&     export INFLUXDB_ASC=influxdb-${INFLUXDB_VERSION}-linux-${ARCH}.tar.gz.asc &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/${INFLUXDB_TAR}" &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/${INFLUXDB_ASC}" &&     gpg --batch --verify "${INFLUXDB_ASC}" "${INFLUXDB_TAR}" &&     tar -xf "${INFLUXDB_TAR}" -C /usr/bin       influx       influx_inspect       influxd &&     rm -rf "${INFLUXDB_TAR}"            "${INFLUXDB_ASC}" &&     apk del .build-deps # buildkit
# Tue, 08 Dec 2026 21:04:15 GMT
COPY influxdb.conf /etc/influxdb/influxdb.conf # buildkit
# Tue, 08 Dec 2026 21:04:15 GMT
# ARGS: INFLUXDB_VERSION=1.11.8
RUN addgroup --system --gid 1500 influxdb &&     adduser --system --uid 1500 --ingroup influxdb --home /var/lib/influxdb --shell /bin/false influxdb &&     mkdir -p /var/lib/influxdb &&     mkdir -p /var/log/influxdb &&     chown influxdb:influxdb /var/lib/influxdb &&     chown influxdb:influxdb /var/log/influxdb &&     chmod 0750 /var/lib/influxdb &&     chmod 0750 /var/log/influxdb # buildkit
# Tue, 08 Dec 2026 21:04:15 GMT
EXPOSE map[8086/tcp:{}]
# Tue, 08 Dec 2026 21:04:15 GMT
VOLUME [/var/lib/influxdb]
# Tue, 08 Dec 2026 21:04:15 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 08 Dec 2026 21:04:15 GMT
COPY init-influxdb.sh /init-influxdb.sh # buildkit
# Tue, 08 Dec 2026 21:04:15 GMT
USER influxdb
# Tue, 08 Dec 2026 21:04:15 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 08 Dec 2026 21:04:15 GMT
CMD ["influxd"]
```

-	Layers:
	-	`sha256:74c614fb2c68574f50c582dcc9c18c46618bd6ff2019768190aacfb861ce51d2`  
		Last Modified: Thu, 05 Nov 2026 18:00:58 GMT  
		Size: 3.9 MB (3852589 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fa05707f6a8414b5c820fa9b7c36d743404c42aeaaf78a3ab99dde2c559888ab`  
		Last Modified: Tue, 08 Dec 2026 21:04:24 GMT  
		Size: 1.2 MB (1225112 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8de2f19700380d174a2e97b7d73851a97d0841f815188ddb0c33a0a5dfa10dd1`  
		Last Modified: Tue, 08 Dec 2026 21:04:25 GMT  
		Size: 41.0 MB (40987176 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d34c9fb76f519a8c681b5298e9888a7704b66aef4da899794d4d255b38e93dec`  
		Last Modified: Tue, 08 Dec 2026 21:04:24 GMT  
		Size: 223.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:492f45d23f7bb9ddfd7a2b0562da06292511fce1a005508807fbb5a468133c6e`  
		Last Modified: Tue, 08 Dec 2026 21:04:24 GMT  
		Size: 995.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b7e347544f0c92ecdde4b96ffa8ba79ad493c936a3e7f379f69e3b4c8f9e0716`  
		Last Modified: Tue, 08 Dec 2026 21:04:25 GMT  
		Size: 211.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fdced8486acb499f67af4f3651fe7b796ec006267f41dcf65b3fbd50cfa9ab62`  
		Last Modified: Tue, 08 Dec 2026 21:04:25 GMT  
		Size: 1.3 KB (1282 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:1.11-alpine` - unknown; unknown

```console
$ docker pull influxdb@sha256:73e1d16403c98d61045735df0c7cdc6a11637a7153eaa35a55177b7fe1858e99
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **749.9 KB (749900 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5ef77e9aff8a9efc8c501d06b2d11bb14adf746b35fe8f2dff2385b53134e192`

```dockerfile
```

-	Layers:
	-	`sha256:53c362a6cbccd84fd70765277573e5c26dbbb26cc7bcd05a716752e76a352e81`  
		Last Modified: Tue, 08 Dec 2026 21:04:24 GMT  
		Size: 732.1 KB (732069 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c76124df943ec58109d033e0ee741095359e28d95108fcf4ee6e76a1a989a40c`  
		Last Modified: Tue, 08 Dec 2026 21:04:24 GMT  
		Size: 17.8 KB (17831 bytes)  
		MIME: application/vnd.in-toto+json

### `influxdb:1.11-alpine` - linux; arm64 variant v8

```console
$ docker pull influxdb@sha256:37e16b06e142e4bd7ef32547c1dda6b15c8191caf54d877bc565a6f31a06ae51
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **43.9 MB (43928044 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:870196b48977b79ec106973b0ab2f7087040d994eb53d2d1b9d9fd928d0894b6`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:48 GMT
ADD alpine-minirootfs-3.23.8-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:48 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 21:04:17 GMT
RUN apk add --no-cache       bash       ca-certificates       tzdata &&     update-ca-certificates # buildkit
# Tue, 08 Dec 2026 21:04:22 GMT
ARG INFLUXDB_VERSION=1.11.8
# Tue, 08 Dec 2026 21:04:22 GMT
# ARGS: INFLUXDB_VERSION=1.11.8
RUN apk add --no-cache --virtual .build-deps       curl       gnupg       tar &&     gpg --batch --keyserver hkp://keyserver.ubuntu.com --recv-keys 24C975CBA61A024EE1B631787C3D57159FC2F927 &&     case "$(apk --print-arch)" in       x86_64)  ARCH=amd64 ;;       aarch64) ARCH=arm64 ;;       *) exit 1 ;;     esac &&     export INFLUXDB_TAR=influxdb-${INFLUXDB_VERSION}-linux-${ARCH}.tar.gz &&     export INFLUXDB_ASC=influxdb-${INFLUXDB_VERSION}-linux-${ARCH}.tar.gz.asc &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/${INFLUXDB_TAR}" &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/${INFLUXDB_ASC}" &&     gpg --batch --verify "${INFLUXDB_ASC}" "${INFLUXDB_TAR}" &&     tar -xf "${INFLUXDB_TAR}" -C /usr/bin       influx       influx_inspect       influxd &&     rm -rf "${INFLUXDB_TAR}"            "${INFLUXDB_ASC}" &&     apk del .build-deps # buildkit
# Tue, 08 Dec 2026 21:04:23 GMT
COPY influxdb.conf /etc/influxdb/influxdb.conf # buildkit
# Tue, 08 Dec 2026 21:04:23 GMT
# ARGS: INFLUXDB_VERSION=1.11.8
RUN addgroup --system --gid 1500 influxdb &&     adduser --system --uid 1500 --ingroup influxdb --home /var/lib/influxdb --shell /bin/false influxdb &&     mkdir -p /var/lib/influxdb &&     mkdir -p /var/log/influxdb &&     chown influxdb:influxdb /var/lib/influxdb &&     chown influxdb:influxdb /var/log/influxdb &&     chmod 0750 /var/lib/influxdb &&     chmod 0750 /var/log/influxdb # buildkit
# Tue, 08 Dec 2026 21:04:23 GMT
EXPOSE map[8086/tcp:{}]
# Tue, 08 Dec 2026 21:04:23 GMT
VOLUME [/var/lib/influxdb]
# Tue, 08 Dec 2026 21:04:23 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 08 Dec 2026 21:04:23 GMT
COPY init-influxdb.sh /init-influxdb.sh # buildkit
# Tue, 08 Dec 2026 21:04:23 GMT
USER influxdb
# Tue, 08 Dec 2026 21:04:23 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 08 Dec 2026 21:04:23 GMT
CMD ["influxd"]
```

-	Layers:
	-	`sha256:0aeae9e5c96856ad8a51ac2a81bf4ce73766c2199992b92fd9302dd7ec7a38de`  
		Last Modified: Thu, 05 Nov 2026 18:00:56 GMT  
		Size: 4.2 MB (4190221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6549e8562082ce8c45eaeb9a54427633bdfafedd74a193bc8efc767b99483059`  
		Last Modified: Tue, 08 Dec 2026 21:04:32 GMT  
		Size: 1.3 MB (1296550 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e47e7645f0c5b3e6e87be2d4f1a1f36df8e069842880b2508b632e50a0f52d5`  
		Last Modified: Tue, 08 Dec 2026 21:04:33 GMT  
		Size: 38.4 MB (38438565 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:354674e10d4c765dcf81c439fcbdfec59953625636a8390e400a0a3b45d95fa5`  
		Last Modified: Tue, 08 Dec 2026 21:04:32 GMT  
		Size: 224.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fb8ff906dd8a4a12ecc241ad5f2a70723a4cbe7340f43a5fd1976c4776e9fc78`  
		Last Modified: Tue, 08 Dec 2026 21:04:32 GMT  
		Size: 992.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc662571a63df34ca279b08985d2f3635b855cd258d3a465fae03ff8d925716c`  
		Last Modified: Tue, 08 Dec 2026 21:04:33 GMT  
		Size: 211.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b7dfc110014980d6aab0a40b44881f55aadfbeca0fcf7059f3ff1a2d965d20ad`  
		Last Modified: Tue, 08 Dec 2026 21:04:33 GMT  
		Size: 1.3 KB (1281 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:1.11-alpine` - unknown; unknown

```console
$ docker pull influxdb@sha256:3aa23778d945714b50794dceea2f36cbd9b44e623ad40157d01f84d949f109ce
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **748.6 KB (748587 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2d24fab709df0cb36955f71003a939a056760d9eee4296fd9b685af12de63b55`

```dockerfile
```

-	Layers:
	-	`sha256:06744e54c3b0e57df6e1ab7d93a3f7c65a42e4bdc9750b8178a4cce240eb9fe8`  
		Last Modified: Tue, 08 Dec 2026 21:04:32 GMT  
		Size: 730.6 KB (730646 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e36cfee68a7b01435d8eea2e8037c6d0f5010f4bf8fd7791a44809b17b405ec4`  
		Last Modified: Tue, 08 Dec 2026 21:04:32 GMT  
		Size: 17.9 KB (17941 bytes)  
		MIME: application/vnd.in-toto+json

## `influxdb:1.11-data`

```console
$ docker pull influxdb@sha256:306e9228b8cd657b25030ce81bddf9dbade2ee3d6fa62810a46f932553d108b5
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `influxdb:1.11-data` - linux; amd64

```console
$ docker pull influxdb@sha256:da021b3ff76cd7ba505dae05adeb4fa50b2349b390539d1d333d0f4e7c22bd3a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **118.3 MB (118323751 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:07de7c3d90d130973ec250a1d9cb9df72fe13530bc6ba03c2494a0299adf63c2`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:39:14 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 05:26:21 GMT
RUN set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done # buildkit
# Tue, 24 Nov 2026 05:26:24 GMT
ENV INFLUXDB_VERSION=1.11.10-c1.11.10
# Tue, 24 Nov 2026 05:26:24 GMT
RUN wget --no-verbose https://dl.influxdata.com/enterprise/releases/influxdb-data_${INFLUXDB_VERSION}_amd64.deb.asc &&     wget --no-verbose https://dl.influxdata.com/enterprise/releases/influxdb-data_${INFLUXDB_VERSION}_amd64.deb &&     gpg --batch --verify influxdb-data_${INFLUXDB_VERSION}_amd64.deb.asc influxdb-data_${INFLUXDB_VERSION}_amd64.deb &&     dpkg -i influxdb-data_${INFLUXDB_VERSION}_amd64.deb &&     rm -f influxdb-data_${INFLUXDB_VERSION}_amd64.deb* # buildkit
# Tue, 24 Nov 2026 05:26:24 GMT
COPY influxdb.conf /etc/influxdb/influxdb.conf # buildkit
# Tue, 24 Nov 2026 05:26:24 GMT
EXPOSE map[8086/tcp:{}]
# Tue, 24 Nov 2026 05:26:24 GMT
VOLUME [/var/lib/influxdb]
# Tue, 24 Nov 2026 05:26:24 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 24 Nov 2026 05:26:24 GMT
COPY init-influxdb.sh /init-influxdb.sh # buildkit
# Tue, 24 Nov 2026 05:26:24 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 24 Nov 2026 05:26:24 GMT
CMD ["influxd"]
```

-	Layers:
	-	`sha256:1e6e7ca511b93bafc42241ad75a24d3a61d0ff7191dfcd2337b8c61b142d978b`  
		Last Modified: Tue, 24 Nov 2026 03:39:45 GMT  
		Size: 48.5 MB (48526379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bdae095a5e1967682906bd4de72089b39695c9f840e0639c2cae2c959288ec67`  
		Last Modified: Tue, 24 Nov 2026 04:39:23 GMT  
		Size: 23.9 MB (23873253 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:96c43e832963883db4dc88616d39d1925f54d49732e5cb7adb69f4867c73f517`  
		Last Modified: Tue, 24 Nov 2026 05:26:36 GMT  
		Size: 5.1 KB (5055 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:71e7a7d3d2310af96cde7fcf3a5f9ba76809fa2f096891be73b92a3644855b1b`  
		Last Modified: Tue, 24 Nov 2026 05:26:37 GMT  
		Size: 45.9 MB (45917290 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:83d56e879edcaf311392b590357ab81309814391b37bce0d0ebbe68ac9bfdf58`  
		Last Modified: Tue, 24 Nov 2026 05:26:35 GMT  
		Size: 243.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:026f318937185fb7dff888e350015b9afb5015dd7876516d34a90b3aebfb5cc9`  
		Last Modified: Tue, 24 Nov 2026 05:26:36 GMT  
		Size: 251.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8231dc3cc9384e29073fc9bcf651fe9c6ba46e42583d28f0318dd05a6accae44`  
		Last Modified: Tue, 24 Nov 2026 05:26:37 GMT  
		Size: 1.3 KB (1280 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:1.11-data` - unknown; unknown

```console
$ docker pull influxdb@sha256:823f14b24e40eb06a7d29f115235edbff6562150e0b3787ec5568f6b36d32491
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.7 MB (4703154 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f001b6731cda87b45373317f2031bfcd769cb8dd4fcfe7d6f26713a8b9792b0f`

```dockerfile
```

-	Layers:
	-	`sha256:15bf2a17c7a66e11a10855f54e7b2e58d8742edc2e605b9a1f225d7b485a1a22`  
		Last Modified: Tue, 24 Nov 2026 05:26:36 GMT  
		Size: 4.7 MB (4688509 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e6f6d98b7ae5b52e44eb7dc5d0cdcda01bb45f89d63e4a109087d9a67e27218c`  
		Last Modified: Tue, 24 Nov 2026 05:26:35 GMT  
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
$ docker pull influxdb@sha256:87ca7f0cbf9f94241c4ca88522cf885fc80cfd5005009d940facc767194c31aa
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `influxdb:1.11-meta` - linux; amd64

```console
$ docker pull influxdb@sha256:dcacc9988cb57c72539e8c13986c38d854c72e71d8cdcc20cc1d298202cf4cb9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **93.7 MB (93735081 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:98711bb7b1ac8f3eb8b54bec9d0925f5378707a26904266ca11cac4b839d2e86`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd-meta"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:39:14 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 05:26:25 GMT
RUN set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done # buildkit
# Tue, 24 Nov 2026 05:26:26 GMT
ENV INFLUXDB_VERSION=1.11.10-c1.11.10
# Tue, 24 Nov 2026 05:26:26 GMT
RUN wget --no-verbose https://dl.influxdata.com/enterprise/releases/influxdb-meta_${INFLUXDB_VERSION}_amd64.deb.asc &&     wget --no-verbose https://dl.influxdata.com/enterprise/releases/influxdb-meta_${INFLUXDB_VERSION}_amd64.deb &&     gpg --batch --verify influxdb-meta_${INFLUXDB_VERSION}_amd64.deb.asc influxdb-meta_${INFLUXDB_VERSION}_amd64.deb &&     dpkg -i influxdb-meta_${INFLUXDB_VERSION}_amd64.deb &&     rm -f influxdb-meta_${INFLUXDB_VERSION}_amd64.deb* # buildkit
# Tue, 24 Nov 2026 05:26:26 GMT
COPY influxdb-meta.conf /etc/influxdb/influxdb-meta.conf # buildkit
# Tue, 24 Nov 2026 05:26:26 GMT
EXPOSE map[8091/tcp:{}]
# Tue, 24 Nov 2026 05:26:26 GMT
VOLUME [/var/lib/influxdb]
# Tue, 24 Nov 2026 05:26:26 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 24 Nov 2026 05:26:26 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 24 Nov 2026 05:26:26 GMT
CMD ["influxd-meta"]
```

-	Layers:
	-	`sha256:1e6e7ca511b93bafc42241ad75a24d3a61d0ff7191dfcd2337b8c61b142d978b`  
		Last Modified: Tue, 24 Nov 2026 03:39:45 GMT  
		Size: 48.5 MB (48526379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bdae095a5e1967682906bd4de72089b39695c9f840e0639c2cae2c959288ec67`  
		Last Modified: Tue, 24 Nov 2026 04:39:23 GMT  
		Size: 23.9 MB (23873253 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98e61202e25d6ac58415b838b5e59bee4009cf2b82b01d3a8ecdd201b3caf2f8`  
		Last Modified: Tue, 24 Nov 2026 05:26:35 GMT  
		Size: 5.1 KB (5064 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ffbad76c5b03d7efb1cb7fd454ea664a10ac0870aa4c34c79998783f36fbd1d5`  
		Last Modified: Tue, 24 Nov 2026 05:26:36 GMT  
		Size: 21.3 MB (21329824 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99058f2d4c5ebbb6c0085719e2d1caad607caf9c91640511f5310106773e8a14`  
		Last Modified: Tue, 24 Nov 2026 05:26:35 GMT  
		Size: 192.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b57b6b3f35901671fbbf1b364652d2affa7e1087e45bcd4afeb06b67fd040813`  
		Last Modified: Tue, 24 Nov 2026 05:26:35 GMT  
		Size: 369.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:1.11-meta` - unknown; unknown

```console
$ docker pull influxdb@sha256:49a2ba6a6f4c1c0ad8abbb80ecaaefd9651b9a06ca403a8a705e03e25fe22495
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.6 MB (4608356 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2eb27254953f371d9e8425d6dc334b9e4a1cfaf42cdce43ed48277f4b4c5bdb5`

```dockerfile
```

-	Layers:
	-	`sha256:1efa476021b7d6f721f861e94a309dc20c3dc810a6d4635b690dfb4cf8a74e5b`  
		Last Modified: Tue, 24 Nov 2026 05:26:36 GMT  
		Size: 4.6 MB (4595352 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:375e1448461b0621a2d5a74f8bc3f4816c535570623bf69a0e46505782c4f1cc`  
		Last Modified: Tue, 24 Nov 2026 05:26:35 GMT  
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
$ docker pull influxdb@sha256:306e9228b8cd657b25030ce81bddf9dbade2ee3d6fa62810a46f932553d108b5
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `influxdb:1.11.10-data` - linux; amd64

```console
$ docker pull influxdb@sha256:da021b3ff76cd7ba505dae05adeb4fa50b2349b390539d1d333d0f4e7c22bd3a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **118.3 MB (118323751 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:07de7c3d90d130973ec250a1d9cb9df72fe13530bc6ba03c2494a0299adf63c2`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:39:14 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 05:26:21 GMT
RUN set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done # buildkit
# Tue, 24 Nov 2026 05:26:24 GMT
ENV INFLUXDB_VERSION=1.11.10-c1.11.10
# Tue, 24 Nov 2026 05:26:24 GMT
RUN wget --no-verbose https://dl.influxdata.com/enterprise/releases/influxdb-data_${INFLUXDB_VERSION}_amd64.deb.asc &&     wget --no-verbose https://dl.influxdata.com/enterprise/releases/influxdb-data_${INFLUXDB_VERSION}_amd64.deb &&     gpg --batch --verify influxdb-data_${INFLUXDB_VERSION}_amd64.deb.asc influxdb-data_${INFLUXDB_VERSION}_amd64.deb &&     dpkg -i influxdb-data_${INFLUXDB_VERSION}_amd64.deb &&     rm -f influxdb-data_${INFLUXDB_VERSION}_amd64.deb* # buildkit
# Tue, 24 Nov 2026 05:26:24 GMT
COPY influxdb.conf /etc/influxdb/influxdb.conf # buildkit
# Tue, 24 Nov 2026 05:26:24 GMT
EXPOSE map[8086/tcp:{}]
# Tue, 24 Nov 2026 05:26:24 GMT
VOLUME [/var/lib/influxdb]
# Tue, 24 Nov 2026 05:26:24 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 24 Nov 2026 05:26:24 GMT
COPY init-influxdb.sh /init-influxdb.sh # buildkit
# Tue, 24 Nov 2026 05:26:24 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 24 Nov 2026 05:26:24 GMT
CMD ["influxd"]
```

-	Layers:
	-	`sha256:1e6e7ca511b93bafc42241ad75a24d3a61d0ff7191dfcd2337b8c61b142d978b`  
		Last Modified: Tue, 24 Nov 2026 03:39:45 GMT  
		Size: 48.5 MB (48526379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bdae095a5e1967682906bd4de72089b39695c9f840e0639c2cae2c959288ec67`  
		Last Modified: Tue, 24 Nov 2026 04:39:23 GMT  
		Size: 23.9 MB (23873253 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:96c43e832963883db4dc88616d39d1925f54d49732e5cb7adb69f4867c73f517`  
		Last Modified: Tue, 24 Nov 2026 05:26:36 GMT  
		Size: 5.1 KB (5055 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:71e7a7d3d2310af96cde7fcf3a5f9ba76809fa2f096891be73b92a3644855b1b`  
		Last Modified: Tue, 24 Nov 2026 05:26:37 GMT  
		Size: 45.9 MB (45917290 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:83d56e879edcaf311392b590357ab81309814391b37bce0d0ebbe68ac9bfdf58`  
		Last Modified: Tue, 24 Nov 2026 05:26:35 GMT  
		Size: 243.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:026f318937185fb7dff888e350015b9afb5015dd7876516d34a90b3aebfb5cc9`  
		Last Modified: Tue, 24 Nov 2026 05:26:36 GMT  
		Size: 251.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8231dc3cc9384e29073fc9bcf651fe9c6ba46e42583d28f0318dd05a6accae44`  
		Last Modified: Tue, 24 Nov 2026 05:26:37 GMT  
		Size: 1.3 KB (1280 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:1.11.10-data` - unknown; unknown

```console
$ docker pull influxdb@sha256:823f14b24e40eb06a7d29f115235edbff6562150e0b3787ec5568f6b36d32491
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.7 MB (4703154 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f001b6731cda87b45373317f2031bfcd769cb8dd4fcfe7d6f26713a8b9792b0f`

```dockerfile
```

-	Layers:
	-	`sha256:15bf2a17c7a66e11a10855f54e7b2e58d8742edc2e605b9a1f225d7b485a1a22`  
		Last Modified: Tue, 24 Nov 2026 05:26:36 GMT  
		Size: 4.7 MB (4688509 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e6f6d98b7ae5b52e44eb7dc5d0cdcda01bb45f89d63e4a109087d9a67e27218c`  
		Last Modified: Tue, 24 Nov 2026 05:26:35 GMT  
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
$ docker pull influxdb@sha256:87ca7f0cbf9f94241c4ca88522cf885fc80cfd5005009d940facc767194c31aa
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `influxdb:1.11.10-meta` - linux; amd64

```console
$ docker pull influxdb@sha256:dcacc9988cb57c72539e8c13986c38d854c72e71d8cdcc20cc1d298202cf4cb9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **93.7 MB (93735081 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:98711bb7b1ac8f3eb8b54bec9d0925f5378707a26904266ca11cac4b839d2e86`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd-meta"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:39:14 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 05:26:25 GMT
RUN set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done # buildkit
# Tue, 24 Nov 2026 05:26:26 GMT
ENV INFLUXDB_VERSION=1.11.10-c1.11.10
# Tue, 24 Nov 2026 05:26:26 GMT
RUN wget --no-verbose https://dl.influxdata.com/enterprise/releases/influxdb-meta_${INFLUXDB_VERSION}_amd64.deb.asc &&     wget --no-verbose https://dl.influxdata.com/enterprise/releases/influxdb-meta_${INFLUXDB_VERSION}_amd64.deb &&     gpg --batch --verify influxdb-meta_${INFLUXDB_VERSION}_amd64.deb.asc influxdb-meta_${INFLUXDB_VERSION}_amd64.deb &&     dpkg -i influxdb-meta_${INFLUXDB_VERSION}_amd64.deb &&     rm -f influxdb-meta_${INFLUXDB_VERSION}_amd64.deb* # buildkit
# Tue, 24 Nov 2026 05:26:26 GMT
COPY influxdb-meta.conf /etc/influxdb/influxdb-meta.conf # buildkit
# Tue, 24 Nov 2026 05:26:26 GMT
EXPOSE map[8091/tcp:{}]
# Tue, 24 Nov 2026 05:26:26 GMT
VOLUME [/var/lib/influxdb]
# Tue, 24 Nov 2026 05:26:26 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 24 Nov 2026 05:26:26 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 24 Nov 2026 05:26:26 GMT
CMD ["influxd-meta"]
```

-	Layers:
	-	`sha256:1e6e7ca511b93bafc42241ad75a24d3a61d0ff7191dfcd2337b8c61b142d978b`  
		Last Modified: Tue, 24 Nov 2026 03:39:45 GMT  
		Size: 48.5 MB (48526379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bdae095a5e1967682906bd4de72089b39695c9f840e0639c2cae2c959288ec67`  
		Last Modified: Tue, 24 Nov 2026 04:39:23 GMT  
		Size: 23.9 MB (23873253 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98e61202e25d6ac58415b838b5e59bee4009cf2b82b01d3a8ecdd201b3caf2f8`  
		Last Modified: Tue, 24 Nov 2026 05:26:35 GMT  
		Size: 5.1 KB (5064 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ffbad76c5b03d7efb1cb7fd454ea664a10ac0870aa4c34c79998783f36fbd1d5`  
		Last Modified: Tue, 24 Nov 2026 05:26:36 GMT  
		Size: 21.3 MB (21329824 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99058f2d4c5ebbb6c0085719e2d1caad607caf9c91640511f5310106773e8a14`  
		Last Modified: Tue, 24 Nov 2026 05:26:35 GMT  
		Size: 192.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b57b6b3f35901671fbbf1b364652d2affa7e1087e45bcd4afeb06b67fd040813`  
		Last Modified: Tue, 24 Nov 2026 05:26:35 GMT  
		Size: 369.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:1.11.10-meta` - unknown; unknown

```console
$ docker pull influxdb@sha256:49a2ba6a6f4c1c0ad8abbb80ecaaefd9651b9a06ca403a8a705e03e25fe22495
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.6 MB (4608356 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2eb27254953f371d9e8425d6dc334b9e4a1cfaf42cdce43ed48277f4b4c5bdb5`

```dockerfile
```

-	Layers:
	-	`sha256:1efa476021b7d6f721f861e94a309dc20c3dc810a6d4635b690dfb4cf8a74e5b`  
		Last Modified: Tue, 24 Nov 2026 05:26:36 GMT  
		Size: 4.6 MB (4595352 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:375e1448461b0621a2d5a74f8bc3f4816c535570623bf69a0e46505782c4f1cc`  
		Last Modified: Tue, 24 Nov 2026 05:26:35 GMT  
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

## `influxdb:1.11.8`

```console
$ docker pull influxdb@sha256:3670ce2ab47add911034b4399509d7ac4610783d142ccaeebc0167e0f8eda962
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `influxdb:1.11.8` - linux; amd64

```console
$ docker pull influxdb@sha256:efec8fce4c25cbc244061c9eeae64b69bb8af4ca64fece607888d50c48197e16
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **116.1 MB (116063081 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:95a09ae2f41ff802677ea631f52542d835d6f482841cabd1ea036d2d61408081`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:39:14 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 21:03:42 GMT
RUN addgroup --system --gid 1500 influxdb &&     adduser --system --uid 1500 --ingroup influxdb --home /var/lib/influxdb --shell /bin/false influxdb # buildkit
# Tue, 08 Dec 2026 21:04:15 GMT
ARG INFLUXDB_VERSION=1.11.8
# Tue, 08 Dec 2026 21:04:15 GMT
# ARGS: INFLUXDB_VERSION=1.11.8
RUN gpg --batch --keyserver hkp://keyserver.ubuntu.com --recv-keys 24C975CBA61A024EE1B631787C3D57159FC2F927 &&     export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     case "$(dpkg --print-architecture)" in       *amd64) ARCH=amd64 ;;       *arm64) ARCH=arm64 ;;       *) exit 1 ;;     esac &&     export INFLUXDB_DEB=influxdb-${INFLUXDB_VERSION}-${ARCH}.deb &&     export INFLUXDB_ASC=influxdb-${INFLUXDB_VERSION}-${ARCH}.deb.asc &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/${INFLUXDB_DEB}" &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/${INFLUXDB_ASC}" &&     gpg --batch --verify "${INFLUXDB_ASC}" "${INFLUXDB_DEB}" &&     apt-get install -y "./${INFLUXDB_DEB}" &&     rm -rf "${INFLUXDB_DEB}"            "${INFLUXDB_ASC}" 	   /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 21:04:15 GMT
COPY influxdb.conf /etc/influxdb/influxdb.conf # buildkit
# Tue, 08 Dec 2026 21:04:15 GMT
EXPOSE map[8086/tcp:{}]
# Tue, 08 Dec 2026 21:04:15 GMT
VOLUME [/var/lib/influxdb]
# Tue, 08 Dec 2026 21:04:15 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 08 Dec 2026 21:04:15 GMT
COPY init-influxdb.sh /init-influxdb.sh # buildkit
# Tue, 08 Dec 2026 21:04:15 GMT
USER influxdb
# Tue, 08 Dec 2026 21:04:15 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 08 Dec 2026 21:04:15 GMT
CMD ["influxd"]
```

-	Layers:
	-	`sha256:1e6e7ca511b93bafc42241ad75a24d3a61d0ff7191dfcd2337b8c61b142d978b`  
		Last Modified: Tue, 24 Nov 2026 03:39:45 GMT  
		Size: 48.5 MB (48526379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bdae095a5e1967682906bd4de72089b39695c9f840e0639c2cae2c959288ec67`  
		Last Modified: Tue, 24 Nov 2026 04:39:23 GMT  
		Size: 23.9 MB (23873253 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d642e398581f16726ee7f458f336c61ca3ffecf19e8ee9f415ec70fed1b637a`  
		Last Modified: Tue, 08 Dec 2026 21:04:00 GMT  
		Size: 1.2 KB (1195 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9c4990a5f44658b1ceeb9284b29e2775daec5f2633652a581f5ae8c4e1127c6e`  
		Last Modified: Tue, 08 Dec 2026 21:04:28 GMT  
		Size: 43.7 MB (43660540 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1c4d5dc1f0d80adde6359453d83ea61c24756e05fd5d40674fe8cac381db3d60`  
		Last Modified: Tue, 08 Dec 2026 21:04:27 GMT  
		Size: 223.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b7846549b65433e78974304a6a2cc6fff489531fcb23e27394fedee6ad9837e4`  
		Last Modified: Tue, 08 Dec 2026 21:04:26 GMT  
		Size: 209.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8bba9e501332839344998678ccb8d170eb9563256a5c463122b55274b98118e3`  
		Last Modified: Tue, 08 Dec 2026 21:04:26 GMT  
		Size: 1.3 KB (1282 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:1.11.8` - unknown; unknown

```console
$ docker pull influxdb@sha256:6c2f30a776c6d24cca681edda2290fc073f521053a2a4ce251d0be98f64a726b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.1 MB (5097312 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:12eab70e971f366ee40ccb38fcb202462180433c3f324c736e28b46d20e0e0b5`

```dockerfile
```

-	Layers:
	-	`sha256:b309ba37d2fa34d27072b12d825cd496072ce40a3cb1c1c64fb81dc7686b318d`  
		Last Modified: Tue, 08 Dec 2026 21:04:27 GMT  
		Size: 5.1 MB (5081826 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:77ce07e56ad139804af3842958a585210cc4d79cfa0f5bee203dd2b68d6f0106`  
		Last Modified: Tue, 08 Dec 2026 21:04:26 GMT  
		Size: 15.5 KB (15486 bytes)  
		MIME: application/vnd.in-toto+json

### `influxdb:1.11.8` - linux; arm64 variant v8

```console
$ docker pull influxdb@sha256:d4bb8f5ae816893b3877787fb74a0180ea67f3139e945763ec845c29366ded28
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **113.0 MB (112988129 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:883b80ffe2c642c70b41cc3f7d370484dbf8e047eafd6e4b438aedb968cea040`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:43:24 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 21:03:59 GMT
RUN addgroup --system --gid 1500 influxdb &&     adduser --system --uid 1500 --ingroup influxdb --home /var/lib/influxdb --shell /bin/false influxdb # buildkit
# Tue, 08 Dec 2026 21:04:08 GMT
ARG INFLUXDB_VERSION=1.11.8
# Tue, 08 Dec 2026 21:04:08 GMT
# ARGS: INFLUXDB_VERSION=1.11.8
RUN gpg --batch --keyserver hkp://keyserver.ubuntu.com --recv-keys 24C975CBA61A024EE1B631787C3D57159FC2F927 &&     export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     case "$(dpkg --print-architecture)" in       *amd64) ARCH=amd64 ;;       *arm64) ARCH=arm64 ;;       *) exit 1 ;;     esac &&     export INFLUXDB_DEB=influxdb-${INFLUXDB_VERSION}-${ARCH}.deb &&     export INFLUXDB_ASC=influxdb-${INFLUXDB_VERSION}-${ARCH}.deb.asc &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/${INFLUXDB_DEB}" &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/${INFLUXDB_ASC}" &&     gpg --batch --verify "${INFLUXDB_ASC}" "${INFLUXDB_DEB}" &&     apt-get install -y "./${INFLUXDB_DEB}" &&     rm -rf "${INFLUXDB_DEB}"            "${INFLUXDB_ASC}" 	   /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 21:04:08 GMT
COPY influxdb.conf /etc/influxdb/influxdb.conf # buildkit
# Tue, 08 Dec 2026 21:04:08 GMT
EXPOSE map[8086/tcp:{}]
# Tue, 08 Dec 2026 21:04:08 GMT
VOLUME [/var/lib/influxdb]
# Tue, 08 Dec 2026 21:04:08 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 08 Dec 2026 21:04:08 GMT
COPY init-influxdb.sh /init-influxdb.sh # buildkit
# Tue, 08 Dec 2026 21:04:08 GMT
USER influxdb
# Tue, 08 Dec 2026 21:04:08 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 08 Dec 2026 21:04:08 GMT
CMD ["influxd"]
```

-	Layers:
	-	`sha256:5253071eb43403aa847239c81e354ab7f008a222e5f909eb323f9db555504a95`  
		Last Modified: Tue, 24 Nov 2026 03:39:43 GMT  
		Size: 48.4 MB (48412261 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:41e80db409d5b905f3c0d8228a2f82637b923bf2af30b11e87cb3b42e5e070d7`  
		Last Modified: Tue, 24 Nov 2026 04:43:36 GMT  
		Size: 23.4 MB (23440379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:393a4935bf236d6faa12c883f2d54b398cc2a336bf4606062c5da62b0f78f729`  
		Last Modified: Tue, 08 Dec 2026 21:04:20 GMT  
		Size: 1.2 KB (1195 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9be845344db23a26008dcb15ce2cd669c87dc8965e7b8dce1c6af7de4903e325`  
		Last Modified: Tue, 08 Dec 2026 21:04:21 GMT  
		Size: 41.1 MB (41132575 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6bf85fc6aca8a10d3b19b6bfc41bf4712832b245d26ed264a0f7374b82da647d`  
		Last Modified: Tue, 08 Dec 2026 21:04:20 GMT  
		Size: 227.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9805a2daa9d493d3f1d09da35b2659d1c6ce27865e8e35bd27d50851e19556b5`  
		Last Modified: Tue, 08 Dec 2026 21:04:20 GMT  
		Size: 210.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:34bef62b037519bebb6020e074e7f87b8314d26fdb62c52337306871ff3e9caf`  
		Last Modified: Tue, 08 Dec 2026 21:04:21 GMT  
		Size: 1.3 KB (1282 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:1.11.8` - unknown; unknown

```console
$ docker pull influxdb@sha256:42d3a31bf613885b0d120de6aa80721cc47be4f581c6b93bac722a3babc6834c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.1 MB (5096872 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bc3b241352b6d070d66e03cd988faad5a59d13cfc7da98c0461e0748b1a37375`

```dockerfile
```

-	Layers:
	-	`sha256:e043098167ced889200ca14c13d5488bf7745ad7ddc4e80ba56c2efc9d2aba13`  
		Last Modified: Tue, 08 Dec 2026 21:04:20 GMT  
		Size: 5.1 MB (5081291 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f8a2120c2cf070480674e8e04870bd647659d8605719d4ee28033a64ce537dc6`  
		Last Modified: Tue, 08 Dec 2026 21:04:20 GMT  
		Size: 15.6 KB (15581 bytes)  
		MIME: application/vnd.in-toto+json

## `influxdb:1.11.8-alpine`

```console
$ docker pull influxdb@sha256:09ec3f849a8d4a7e4c0f4fc013f95c0abe54106c12def5a2047316d437457a34
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `influxdb:1.11.8-alpine` - linux; amd64

```console
$ docker pull influxdb@sha256:a96658b17ab17b23cbed4fafce84c2c2a753dcaaa1ec1cc13ddbe48204a77556
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **46.1 MB (46067588 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9abaa3a75088a282bb1bb9544007c6d362d0f45b99140f6668a865e4cc1a4e7f`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:51 GMT
ADD alpine-minirootfs-3.23.8-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:51 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 21:04:09 GMT
RUN apk add --no-cache       bash       ca-certificates       tzdata &&     update-ca-certificates # buildkit
# Tue, 08 Dec 2026 21:04:15 GMT
ARG INFLUXDB_VERSION=1.11.8
# Tue, 08 Dec 2026 21:04:15 GMT
# ARGS: INFLUXDB_VERSION=1.11.8
RUN apk add --no-cache --virtual .build-deps       curl       gnupg       tar &&     gpg --batch --keyserver hkp://keyserver.ubuntu.com --recv-keys 24C975CBA61A024EE1B631787C3D57159FC2F927 &&     case "$(apk --print-arch)" in       x86_64)  ARCH=amd64 ;;       aarch64) ARCH=arm64 ;;       *) exit 1 ;;     esac &&     export INFLUXDB_TAR=influxdb-${INFLUXDB_VERSION}-linux-${ARCH}.tar.gz &&     export INFLUXDB_ASC=influxdb-${INFLUXDB_VERSION}-linux-${ARCH}.tar.gz.asc &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/${INFLUXDB_TAR}" &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/${INFLUXDB_ASC}" &&     gpg --batch --verify "${INFLUXDB_ASC}" "${INFLUXDB_TAR}" &&     tar -xf "${INFLUXDB_TAR}" -C /usr/bin       influx       influx_inspect       influxd &&     rm -rf "${INFLUXDB_TAR}"            "${INFLUXDB_ASC}" &&     apk del .build-deps # buildkit
# Tue, 08 Dec 2026 21:04:15 GMT
COPY influxdb.conf /etc/influxdb/influxdb.conf # buildkit
# Tue, 08 Dec 2026 21:04:15 GMT
# ARGS: INFLUXDB_VERSION=1.11.8
RUN addgroup --system --gid 1500 influxdb &&     adduser --system --uid 1500 --ingroup influxdb --home /var/lib/influxdb --shell /bin/false influxdb &&     mkdir -p /var/lib/influxdb &&     mkdir -p /var/log/influxdb &&     chown influxdb:influxdb /var/lib/influxdb &&     chown influxdb:influxdb /var/log/influxdb &&     chmod 0750 /var/lib/influxdb &&     chmod 0750 /var/log/influxdb # buildkit
# Tue, 08 Dec 2026 21:04:15 GMT
EXPOSE map[8086/tcp:{}]
# Tue, 08 Dec 2026 21:04:15 GMT
VOLUME [/var/lib/influxdb]
# Tue, 08 Dec 2026 21:04:15 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 08 Dec 2026 21:04:15 GMT
COPY init-influxdb.sh /init-influxdb.sh # buildkit
# Tue, 08 Dec 2026 21:04:15 GMT
USER influxdb
# Tue, 08 Dec 2026 21:04:15 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 08 Dec 2026 21:04:15 GMT
CMD ["influxd"]
```

-	Layers:
	-	`sha256:74c614fb2c68574f50c582dcc9c18c46618bd6ff2019768190aacfb861ce51d2`  
		Last Modified: Thu, 05 Nov 2026 18:00:58 GMT  
		Size: 3.9 MB (3852589 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fa05707f6a8414b5c820fa9b7c36d743404c42aeaaf78a3ab99dde2c559888ab`  
		Last Modified: Tue, 08 Dec 2026 21:04:24 GMT  
		Size: 1.2 MB (1225112 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8de2f19700380d174a2e97b7d73851a97d0841f815188ddb0c33a0a5dfa10dd1`  
		Last Modified: Tue, 08 Dec 2026 21:04:25 GMT  
		Size: 41.0 MB (40987176 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d34c9fb76f519a8c681b5298e9888a7704b66aef4da899794d4d255b38e93dec`  
		Last Modified: Tue, 08 Dec 2026 21:04:24 GMT  
		Size: 223.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:492f45d23f7bb9ddfd7a2b0562da06292511fce1a005508807fbb5a468133c6e`  
		Last Modified: Tue, 08 Dec 2026 21:04:24 GMT  
		Size: 995.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b7e347544f0c92ecdde4b96ffa8ba79ad493c936a3e7f379f69e3b4c8f9e0716`  
		Last Modified: Tue, 08 Dec 2026 21:04:25 GMT  
		Size: 211.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fdced8486acb499f67af4f3651fe7b796ec006267f41dcf65b3fbd50cfa9ab62`  
		Last Modified: Tue, 08 Dec 2026 21:04:25 GMT  
		Size: 1.3 KB (1282 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:1.11.8-alpine` - unknown; unknown

```console
$ docker pull influxdb@sha256:73e1d16403c98d61045735df0c7cdc6a11637a7153eaa35a55177b7fe1858e99
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **749.9 KB (749900 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5ef77e9aff8a9efc8c501d06b2d11bb14adf746b35fe8f2dff2385b53134e192`

```dockerfile
```

-	Layers:
	-	`sha256:53c362a6cbccd84fd70765277573e5c26dbbb26cc7bcd05a716752e76a352e81`  
		Last Modified: Tue, 08 Dec 2026 21:04:24 GMT  
		Size: 732.1 KB (732069 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c76124df943ec58109d033e0ee741095359e28d95108fcf4ee6e76a1a989a40c`  
		Last Modified: Tue, 08 Dec 2026 21:04:24 GMT  
		Size: 17.8 KB (17831 bytes)  
		MIME: application/vnd.in-toto+json

### `influxdb:1.11.8-alpine` - linux; arm64 variant v8

```console
$ docker pull influxdb@sha256:37e16b06e142e4bd7ef32547c1dda6b15c8191caf54d877bc565a6f31a06ae51
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **43.9 MB (43928044 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:870196b48977b79ec106973b0ab2f7087040d994eb53d2d1b9d9fd928d0894b6`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:48 GMT
ADD alpine-minirootfs-3.23.8-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:48 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 21:04:17 GMT
RUN apk add --no-cache       bash       ca-certificates       tzdata &&     update-ca-certificates # buildkit
# Tue, 08 Dec 2026 21:04:22 GMT
ARG INFLUXDB_VERSION=1.11.8
# Tue, 08 Dec 2026 21:04:22 GMT
# ARGS: INFLUXDB_VERSION=1.11.8
RUN apk add --no-cache --virtual .build-deps       curl       gnupg       tar &&     gpg --batch --keyserver hkp://keyserver.ubuntu.com --recv-keys 24C975CBA61A024EE1B631787C3D57159FC2F927 &&     case "$(apk --print-arch)" in       x86_64)  ARCH=amd64 ;;       aarch64) ARCH=arm64 ;;       *) exit 1 ;;     esac &&     export INFLUXDB_TAR=influxdb-${INFLUXDB_VERSION}-linux-${ARCH}.tar.gz &&     export INFLUXDB_ASC=influxdb-${INFLUXDB_VERSION}-linux-${ARCH}.tar.gz.asc &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/${INFLUXDB_TAR}" &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/${INFLUXDB_ASC}" &&     gpg --batch --verify "${INFLUXDB_ASC}" "${INFLUXDB_TAR}" &&     tar -xf "${INFLUXDB_TAR}" -C /usr/bin       influx       influx_inspect       influxd &&     rm -rf "${INFLUXDB_TAR}"            "${INFLUXDB_ASC}" &&     apk del .build-deps # buildkit
# Tue, 08 Dec 2026 21:04:23 GMT
COPY influxdb.conf /etc/influxdb/influxdb.conf # buildkit
# Tue, 08 Dec 2026 21:04:23 GMT
# ARGS: INFLUXDB_VERSION=1.11.8
RUN addgroup --system --gid 1500 influxdb &&     adduser --system --uid 1500 --ingroup influxdb --home /var/lib/influxdb --shell /bin/false influxdb &&     mkdir -p /var/lib/influxdb &&     mkdir -p /var/log/influxdb &&     chown influxdb:influxdb /var/lib/influxdb &&     chown influxdb:influxdb /var/log/influxdb &&     chmod 0750 /var/lib/influxdb &&     chmod 0750 /var/log/influxdb # buildkit
# Tue, 08 Dec 2026 21:04:23 GMT
EXPOSE map[8086/tcp:{}]
# Tue, 08 Dec 2026 21:04:23 GMT
VOLUME [/var/lib/influxdb]
# Tue, 08 Dec 2026 21:04:23 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 08 Dec 2026 21:04:23 GMT
COPY init-influxdb.sh /init-influxdb.sh # buildkit
# Tue, 08 Dec 2026 21:04:23 GMT
USER influxdb
# Tue, 08 Dec 2026 21:04:23 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 08 Dec 2026 21:04:23 GMT
CMD ["influxd"]
```

-	Layers:
	-	`sha256:0aeae9e5c96856ad8a51ac2a81bf4ce73766c2199992b92fd9302dd7ec7a38de`  
		Last Modified: Thu, 05 Nov 2026 18:00:56 GMT  
		Size: 4.2 MB (4190221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6549e8562082ce8c45eaeb9a54427633bdfafedd74a193bc8efc767b99483059`  
		Last Modified: Tue, 08 Dec 2026 21:04:32 GMT  
		Size: 1.3 MB (1296550 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e47e7645f0c5b3e6e87be2d4f1a1f36df8e069842880b2508b632e50a0f52d5`  
		Last Modified: Tue, 08 Dec 2026 21:04:33 GMT  
		Size: 38.4 MB (38438565 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:354674e10d4c765dcf81c439fcbdfec59953625636a8390e400a0a3b45d95fa5`  
		Last Modified: Tue, 08 Dec 2026 21:04:32 GMT  
		Size: 224.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fb8ff906dd8a4a12ecc241ad5f2a70723a4cbe7340f43a5fd1976c4776e9fc78`  
		Last Modified: Tue, 08 Dec 2026 21:04:32 GMT  
		Size: 992.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc662571a63df34ca279b08985d2f3635b855cd258d3a465fae03ff8d925716c`  
		Last Modified: Tue, 08 Dec 2026 21:04:33 GMT  
		Size: 211.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b7dfc110014980d6aab0a40b44881f55aadfbeca0fcf7059f3ff1a2d965d20ad`  
		Last Modified: Tue, 08 Dec 2026 21:04:33 GMT  
		Size: 1.3 KB (1281 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:1.11.8-alpine` - unknown; unknown

```console
$ docker pull influxdb@sha256:3aa23778d945714b50794dceea2f36cbd9b44e623ad40157d01f84d949f109ce
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **748.6 KB (748587 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2d24fab709df0cb36955f71003a939a056760d9eee4296fd9b685af12de63b55`

```dockerfile
```

-	Layers:
	-	`sha256:06744e54c3b0e57df6e1ab7d93a3f7c65a42e4bdc9750b8178a4cce240eb9fe8`  
		Last Modified: Tue, 08 Dec 2026 21:04:32 GMT  
		Size: 730.6 KB (730646 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e36cfee68a7b01435d8eea2e8037c6d0f5010f4bf8fd7791a44809b17b405ec4`  
		Last Modified: Tue, 08 Dec 2026 21:04:32 GMT  
		Size: 17.9 KB (17941 bytes)  
		MIME: application/vnd.in-toto+json

## `influxdb:1.12`

```console
$ docker pull influxdb@sha256:1444e7fb9f73f41426cc8222ab8223382ff20f43487fa430ebbad39f0c582609
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `influxdb:1.12` - linux; amd64

```console
$ docker pull influxdb@sha256:464978bce74db34e41bb1b32654f44898a2eb89796c63dfb6d5c6406624f457f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **114.5 MB (114528934 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d171afdf1e1f990a422eb0c60632948fd128e794b711fc41cd80e877a019b49d`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:39:14 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 21:03:42 GMT
RUN addgroup --system --gid 1500 influxdb &&     adduser --system --uid 1500 --ingroup influxdb --home /var/lib/influxdb --shell /bin/false influxdb # buildkit
# Tue, 08 Dec 2026 21:03:48 GMT
ENV INFLUXDB_VERSION=1.12.4
# Tue, 08 Dec 2026 21:03:48 GMT
ENV INFLUXDB_PR=-1
# Tue, 08 Dec 2026 21:03:48 GMT
ENV INFLUXDB_PV=1.12.4-1
# Tue, 08 Dec 2026 21:03:48 GMT
RUN set -x &&     case "$(dpkg --print-architecture)" in         amd64) ARCH=amd64 ;;         arm64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/v${INFLUXDB_VERSION}/influxdb_${INFLUXDB_PV}_${ARCH}.deb.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/v${INFLUXDB_VERSION}/influxdb_${INFLUXDB_PV}_${ARCH}.deb" &&     gpg --batch --keyserver hkp://keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb_${INFLUXDB_PV}_${ARCH}.deb.asc"         "influxdb_${INFLUXDB_PV}_${ARCH}.deb" &&     export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         "/influxdb_${INFLUXDB_PV}_${ARCH}.deb" &&     rm -r "influxdb_${INFLUXDB_PV}_${ARCH}.deb.asc"           "influxdb_${INFLUXDB_PV}_${ARCH}.deb"           /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 21:03:48 GMT
COPY influxdb.conf /etc/influxdb/influxdb.conf # buildkit
# Tue, 08 Dec 2026 21:03:48 GMT
EXPOSE map[8086/tcp:{}]
# Tue, 08 Dec 2026 21:03:48 GMT
VOLUME [/var/lib/influxdb]
# Tue, 08 Dec 2026 21:03:48 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 08 Dec 2026 21:03:48 GMT
COPY init-influxdb.sh /init-influxdb.sh # buildkit
# Tue, 08 Dec 2026 21:03:48 GMT
USER influxdb
# Tue, 08 Dec 2026 21:03:48 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 08 Dec 2026 21:03:48 GMT
CMD ["influxd"]
```

-	Layers:
	-	`sha256:1e6e7ca511b93bafc42241ad75a24d3a61d0ff7191dfcd2337b8c61b142d978b`  
		Last Modified: Tue, 24 Nov 2026 03:39:45 GMT  
		Size: 48.5 MB (48526379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bdae095a5e1967682906bd4de72089b39695c9f840e0639c2cae2c959288ec67`  
		Last Modified: Tue, 24 Nov 2026 04:39:23 GMT  
		Size: 23.9 MB (23873253 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d642e398581f16726ee7f458f336c61ca3ffecf19e8ee9f415ec70fed1b637a`  
		Last Modified: Tue, 08 Dec 2026 21:04:00 GMT  
		Size: 1.2 KB (1195 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f0343994d8803fbaafa6d64f42a4bebaf6de8b205ab69b1e1692aa0bf5464d12`  
		Last Modified: Tue, 08 Dec 2026 21:04:01 GMT  
		Size: 42.1 MB (42126391 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa20818a7df0baa4800ac4d451946f1bac38de8ba99f1909d5d19684ce4e9278`  
		Last Modified: Tue, 08 Dec 2026 21:04:00 GMT  
		Size: 226.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6e72802dbb71fc564f7c16b53fbaacdb52aa294d55fda54979a8f85e041a97d3`  
		Last Modified: Tue, 08 Dec 2026 21:04:00 GMT  
		Size: 210.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7834f19b95aabd3db8ef81b362226fd6604456705dbb562d5efe3cc4185c3eac`  
		Last Modified: Tue, 08 Dec 2026 21:04:01 GMT  
		Size: 1.3 KB (1280 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:1.12` - unknown; unknown

```console
$ docker pull influxdb@sha256:5a8fe5700a746286a35a866aafa2698ddbd3c39b026fca3e3e3bb54fe340a082
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.7 MB (4697181 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8a7fdca5bd2fa0ba14bd42a284ddf8159e47629af2abaf6a5d56563d10f2b071`

```dockerfile
```

-	Layers:
	-	`sha256:7cd00c049c476594e3c2d2e8a664ab9726b2ad8955c949ae741754d099a3dedb`  
		Last Modified: Tue, 08 Dec 2026 21:04:00 GMT  
		Size: 4.7 MB (4680652 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e7123e8d9699e29d3a19adcbc54c37c4b26def022c5bad4c2787b53807c5b629`  
		Last Modified: Tue, 08 Dec 2026 21:04:00 GMT  
		Size: 16.5 KB (16529 bytes)  
		MIME: application/vnd.in-toto+json

### `influxdb:1.12` - linux; arm64 variant v8

```console
$ docker pull influxdb@sha256:5239f6e43ef9d33f09bd115177550bf7df85d7f3afc1d96be621a6d1542e78e9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **110.6 MB (110609956 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1654f378b3aadb75f4f831f9dcd02463c5a75ae9d788f5e7b79c776af91bba8d`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:43:24 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 21:03:51 GMT
RUN addgroup --system --gid 1500 influxdb &&     adduser --system --uid 1500 --ingroup influxdb --home /var/lib/influxdb --shell /bin/false influxdb # buildkit
# Tue, 08 Dec 2026 21:03:57 GMT
ENV INFLUXDB_VERSION=1.12.4
# Tue, 08 Dec 2026 21:03:57 GMT
ENV INFLUXDB_PR=-1
# Tue, 08 Dec 2026 21:03:57 GMT
ENV INFLUXDB_PV=1.12.4-1
# Tue, 08 Dec 2026 21:03:57 GMT
RUN set -x &&     case "$(dpkg --print-architecture)" in         amd64) ARCH=amd64 ;;         arm64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/v${INFLUXDB_VERSION}/influxdb_${INFLUXDB_PV}_${ARCH}.deb.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/v${INFLUXDB_VERSION}/influxdb_${INFLUXDB_PV}_${ARCH}.deb" &&     gpg --batch --keyserver hkp://keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb_${INFLUXDB_PV}_${ARCH}.deb.asc"         "influxdb_${INFLUXDB_PV}_${ARCH}.deb" &&     export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         "/influxdb_${INFLUXDB_PV}_${ARCH}.deb" &&     rm -r "influxdb_${INFLUXDB_PV}_${ARCH}.deb.asc"           "influxdb_${INFLUXDB_PV}_${ARCH}.deb"           /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 21:03:57 GMT
COPY influxdb.conf /etc/influxdb/influxdb.conf # buildkit
# Tue, 08 Dec 2026 21:03:57 GMT
EXPOSE map[8086/tcp:{}]
# Tue, 08 Dec 2026 21:03:57 GMT
VOLUME [/var/lib/influxdb]
# Tue, 08 Dec 2026 21:03:57 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 08 Dec 2026 21:03:57 GMT
COPY init-influxdb.sh /init-influxdb.sh # buildkit
# Tue, 08 Dec 2026 21:03:57 GMT
USER influxdb
# Tue, 08 Dec 2026 21:03:57 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 08 Dec 2026 21:03:57 GMT
CMD ["influxd"]
```

-	Layers:
	-	`sha256:5253071eb43403aa847239c81e354ab7f008a222e5f909eb323f9db555504a95`  
		Last Modified: Tue, 24 Nov 2026 03:39:43 GMT  
		Size: 48.4 MB (48412261 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:41e80db409d5b905f3c0d8228a2f82637b923bf2af30b11e87cb3b42e5e070d7`  
		Last Modified: Tue, 24 Nov 2026 04:43:36 GMT  
		Size: 23.4 MB (23440379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:17ebfaa59931bee3ceb4dcc2a577e5d0bdb1ef55c562dfe95e690578d5c6dd5f`  
		Last Modified: Tue, 08 Dec 2026 21:04:09 GMT  
		Size: 1.2 KB (1206 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a5f3d0fad0d5d4af4196588d0bc3443adf905b8cac6ad9c9d9e1b66174ce0bc4`  
		Last Modified: Tue, 08 Dec 2026 21:04:10 GMT  
		Size: 38.8 MB (38754393 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e26a1624438d8c1c491256664a08086f27d07d68ec7914ec236935072cf1ae9`  
		Last Modified: Tue, 08 Dec 2026 21:04:09 GMT  
		Size: 226.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:38baadf8d132f8f0e32bf066acf874e96760c93c7e6223032eab9b953d9b3f61`  
		Last Modified: Tue, 08 Dec 2026 21:04:08 GMT  
		Size: 211.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:75fa7dcb2b2f8d1f736a1387cdf53eecc8561ab9a0ecda2aa9c4ae02ea88e7fc`  
		Last Modified: Tue, 08 Dec 2026 21:04:10 GMT  
		Size: 1.3 KB (1280 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:1.12` - unknown; unknown

```console
$ docker pull influxdb@sha256:7e6daa1160e3513946f121f52207cab4de5fb358c2d4c5ef0c936f81e7ecc62e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.7 MB (4696732 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e7feca3b0248d62eab133ece3271087393ff129736dbfa0982a1f42f9ea07a65`

```dockerfile
```

-	Layers:
	-	`sha256:cb36b10bd160d196048b47aa303c7584b82cd7ab7509b5088893e71114597a2b`  
		Last Modified: Tue, 08 Dec 2026 21:04:09 GMT  
		Size: 4.7 MB (4680108 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f5bf2e8fb68cc46e78155f73701b437215e592e6da02242c608081d72a3905a5`  
		Last Modified: Tue, 08 Dec 2026 21:04:08 GMT  
		Size: 16.6 KB (16624 bytes)  
		MIME: application/vnd.in-toto+json

## `influxdb:1.12-alpine`

```console
$ docker pull influxdb@sha256:526a052cb00fe90d88baaa2c6b41797613c930dc6026a2d754e91d922c100e0f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `influxdb:1.12-alpine` - linux; amd64

```console
$ docker pull influxdb@sha256:8a826566b50aa57777467b4b6b3fe9c47efeaa08464e7085298fd757f5f33828
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **50.0 MB (50044826 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:25b975add6ca0fff40b0b133a72f3953d3057a706a6b6842530f4a6e3a34adf7`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:51 GMT
ADD alpine-minirootfs-3.23.8-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:51 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 21:03:43 GMT
RUN apk add --no-cache bash ca-certificates tzdata &&     update-ca-certificates # buildkit
# Tue, 08 Dec 2026 21:03:47 GMT
ENV INFLUXDB_VERSION=1.12.4
# Tue, 08 Dec 2026 21:03:47 GMT
ENV INFLUXDB_PR=
# Tue, 08 Dec 2026 21:03:47 GMT
ENV INFLUXDB_PV=1.12.4
# Tue, 08 Dec 2026 21:03:47 GMT
RUN apk add --no-cache --virtual .build-deps curl gnupg tar &&     case "$(apk --print-arch)" in         x86_64)  ARCH=amd64 ;;         aarch64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/v${INFLUXDB_VERSION}/influxdb-${INFLUXDB_PV}_linux_${ARCH}.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/v${INFLUXDB_VERSION}/influxdb-${INFLUXDB_PV}_linux_${ARCH}.tar.gz" &&     gpg --batch --keyserver hkp://keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb-${INFLUXDB_PV}_linux_${ARCH}.tar.gz.asc"         "influxdb-${INFLUXDB_PV}_linux_${ARCH}.tar.gz" &&     tar -xvf "influxdb-${INFLUXDB_PV}_linux_${ARCH}.tar.gz"         -C /usr/bin --strip-components 1 --wildcards             'influxdb-*/influx'             'influxdb-*/influx_inspect'             'influxdb-*/influxd' &&     rm "influxdb-${INFLUXDB_PV}_linux_${ARCH}.tar.gz.asc"        "influxdb-${INFLUXDB_PV}_linux_${ARCH}.tar.gz" &&     apk del .build-deps # buildkit
# Tue, 08 Dec 2026 21:03:47 GMT
COPY influxdb.conf /etc/influxdb/influxdb.conf # buildkit
# Tue, 08 Dec 2026 21:03:47 GMT
RUN addgroup --system --gid 1500 influxdb &&     adduser --system --uid 1500 --ingroup influxdb --home /var/lib/influxdb --shell /bin/false influxdb &&     mkdir -p /var/lib/influxdb &&     mkdir -p /var/log/influxdb &&     chown influxdb:influxdb /var/lib/influxdb &&     chown influxdb:influxdb /var/log/influxdb &&     chmod 0750 /var/lib/influxdb &&     chmod 0750 /var/log/influxdb # buildkit
# Tue, 08 Dec 2026 21:03:47 GMT
EXPOSE map[8086/tcp:{}]
# Tue, 08 Dec 2026 21:03:47 GMT
VOLUME [/var/lib/influxdb]
# Tue, 08 Dec 2026 21:03:47 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 08 Dec 2026 21:03:47 GMT
COPY init-influxdb.sh /init-influxdb.sh # buildkit
# Tue, 08 Dec 2026 21:03:47 GMT
USER influxdb
# Tue, 08 Dec 2026 21:03:47 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 08 Dec 2026 21:03:47 GMT
CMD ["influxd"]
```

-	Layers:
	-	`sha256:74c614fb2c68574f50c582dcc9c18c46618bd6ff2019768190aacfb861ce51d2`  
		Last Modified: Thu, 05 Nov 2026 18:00:58 GMT  
		Size: 3.9 MB (3852589 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6e36bc6ced142d8a4daf0105d35c84f915e96985f1c8c148ad906051253a60bf`  
		Last Modified: Tue, 08 Dec 2026 21:03:57 GMT  
		Size: 1.2 MB (1225103 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1de03c48c70e1b1cec17409e73e33c9fa04b5e8ae8de6d2de8b21bdba4fe3bfe`  
		Last Modified: Tue, 08 Dec 2026 21:03:58 GMT  
		Size: 45.0 MB (44964424 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fdc09e084b101e374ec738913bd2e40fd96226c879b9ff807899bd4afefb948e`  
		Last Modified: Tue, 08 Dec 2026 21:03:57 GMT  
		Size: 224.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6b123b6f46c41ccbda7452bcfaf5bb0b3769291b9a386f31fd4ddcfffd58926d`  
		Last Modified: Tue, 08 Dec 2026 21:03:57 GMT  
		Size: 995.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5dfe2ce0249282b4a7b1783c91262bdd404252ca8f0792208a18114341e608d7`  
		Last Modified: Tue, 08 Dec 2026 21:03:58 GMT  
		Size: 211.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d2524976c53541d17dd7e5677d244b166b9e366a6dcedc97ea869880804a02f`  
		Last Modified: Tue, 08 Dec 2026 21:03:58 GMT  
		Size: 1.3 KB (1280 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:1.12-alpine` - unknown; unknown

```console
$ docker pull influxdb@sha256:727861fc5d7c58fbc2deedb1789bab6d1b0161bac6f6a7c433d3b6165531fad5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **765.1 KB (765051 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:72da8e7a7ed71fd284527ed1c03770f5ea6360d49aa15f0076956573f8f6f1a8`

```dockerfile
```

-	Layers:
	-	`sha256:cb2224b1205ff2e0e3d82c9eea566baa4211364883d3299d375bbded6d5fa2d4`  
		Last Modified: Tue, 08 Dec 2026 21:03:57 GMT  
		Size: 746.3 KB (746333 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2be10951900d1b6bfa20a8dbdc0369412b29aa9729e989167953178d44aac2ac`  
		Last Modified: Tue, 08 Dec 2026 21:03:57 GMT  
		Size: 18.7 KB (18718 bytes)  
		MIME: application/vnd.in-toto+json

### `influxdb:1.12-alpine` - linux; arm64 variant v8

```console
$ docker pull influxdb@sha256:6eba9cc092f111d4623c9b525a5a122d8082461316c0aef88927c60ef3be4c53
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **47.1 MB (47060391 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f9663f313c22783b9f58daebd5c97509cae87b014851735bba55148d05b85cf4`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:48 GMT
ADD alpine-minirootfs-3.23.8-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:48 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 21:04:26 GMT
RUN apk add --no-cache bash ca-certificates tzdata &&     update-ca-certificates # buildkit
# Tue, 08 Dec 2026 21:04:32 GMT
ENV INFLUXDB_VERSION=1.12.4
# Tue, 08 Dec 2026 21:04:32 GMT
ENV INFLUXDB_PR=
# Tue, 08 Dec 2026 21:04:32 GMT
ENV INFLUXDB_PV=1.12.4
# Tue, 08 Dec 2026 21:04:32 GMT
RUN apk add --no-cache --virtual .build-deps curl gnupg tar &&     case "$(apk --print-arch)" in         x86_64)  ARCH=amd64 ;;         aarch64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/v${INFLUXDB_VERSION}/influxdb-${INFLUXDB_PV}_linux_${ARCH}.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/v${INFLUXDB_VERSION}/influxdb-${INFLUXDB_PV}_linux_${ARCH}.tar.gz" &&     gpg --batch --keyserver hkp://keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb-${INFLUXDB_PV}_linux_${ARCH}.tar.gz.asc"         "influxdb-${INFLUXDB_PV}_linux_${ARCH}.tar.gz" &&     tar -xvf "influxdb-${INFLUXDB_PV}_linux_${ARCH}.tar.gz"         -C /usr/bin --strip-components 1 --wildcards             'influxdb-*/influx'             'influxdb-*/influx_inspect'             'influxdb-*/influxd' &&     rm "influxdb-${INFLUXDB_PV}_linux_${ARCH}.tar.gz.asc"        "influxdb-${INFLUXDB_PV}_linux_${ARCH}.tar.gz" &&     apk del .build-deps # buildkit
# Tue, 08 Dec 2026 21:04:32 GMT
COPY influxdb.conf /etc/influxdb/influxdb.conf # buildkit
# Tue, 08 Dec 2026 21:04:32 GMT
RUN addgroup --system --gid 1500 influxdb &&     adduser --system --uid 1500 --ingroup influxdb --home /var/lib/influxdb --shell /bin/false influxdb &&     mkdir -p /var/lib/influxdb &&     mkdir -p /var/log/influxdb &&     chown influxdb:influxdb /var/lib/influxdb &&     chown influxdb:influxdb /var/log/influxdb &&     chmod 0750 /var/lib/influxdb &&     chmod 0750 /var/log/influxdb # buildkit
# Tue, 08 Dec 2026 21:04:32 GMT
EXPOSE map[8086/tcp:{}]
# Tue, 08 Dec 2026 21:04:32 GMT
VOLUME [/var/lib/influxdb]
# Tue, 08 Dec 2026 21:04:32 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 08 Dec 2026 21:04:32 GMT
COPY init-influxdb.sh /init-influxdb.sh # buildkit
# Tue, 08 Dec 2026 21:04:32 GMT
USER influxdb
# Tue, 08 Dec 2026 21:04:32 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 08 Dec 2026 21:04:32 GMT
CMD ["influxd"]
```

-	Layers:
	-	`sha256:0aeae9e5c96856ad8a51ac2a81bf4ce73766c2199992b92fd9302dd7ec7a38de`  
		Last Modified: Thu, 05 Nov 2026 18:00:56 GMT  
		Size: 4.2 MB (4190221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bdc0c8757e36e77a945799e3a490db54be8ae7018b0c09669aee9fe303e57b73`  
		Last Modified: Tue, 08 Dec 2026 21:04:42 GMT  
		Size: 1.3 MB (1296542 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1f74020069d0072ea4c27d56d5019a1b9ef0baeca5fa5b39c6499d0b8204168d`  
		Last Modified: Tue, 08 Dec 2026 21:04:43 GMT  
		Size: 41.6 MB (41570921 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9df43c065b4bacb40583159c0f8b025af01aec58b3d975d1436c83bbfb48920c`  
		Last Modified: Tue, 08 Dec 2026 21:04:42 GMT  
		Size: 222.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:29ffc971df44a0be228860025edd053bade157ce32862a1ca5020b43f17b9cb4`  
		Last Modified: Tue, 08 Dec 2026 21:04:42 GMT  
		Size: 993.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:50a7c55c27c2992e477da7c2cdb4066d4f61395ca93c717c3e3caaed3c783f19`  
		Last Modified: Tue, 08 Dec 2026 21:04:43 GMT  
		Size: 211.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b662c53eb142f2b10d643c620be31b24e551b87fb94327b026c27f6b6f5f98fb`  
		Last Modified: Tue, 08 Dec 2026 21:04:43 GMT  
		Size: 1.3 KB (1281 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:1.12-alpine` - unknown; unknown

```console
$ docker pull influxdb@sha256:663d0c376531b1907e381caf1501d6a5a6aa9710e90010f7ccbbde4a9b38883e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **763.7 KB (763738 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b2c674dfdbf588f9bf978748715b5b8f9f854179f513fc5247541605d844f2ed`

```dockerfile
```

-	Layers:
	-	`sha256:2024e9fef27795b9a9d350b02a8d2ae3156640307a7feee80fb82766a403eef0`  
		Last Modified: Tue, 08 Dec 2026 21:04:42 GMT  
		Size: 744.9 KB (744910 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:51e9099551c12f1f6fd1a2e47c4df2ff3dcbba25db67e7a980e84b7a3af4e7a0`  
		Last Modified: Tue, 08 Dec 2026 21:04:42 GMT  
		Size: 18.8 KB (18828 bytes)  
		MIME: application/vnd.in-toto+json

## `influxdb:1.12-data`

```console
$ docker pull influxdb@sha256:227dcf6602b985231ec7ca444c9682f62eb3df72373260b91f82793ab72f25a9
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `influxdb:1.12-data` - linux; amd64

```console
$ docker pull influxdb@sha256:6680dae7214e26364a59fa50bd006a13532461bc57eaa5ae1a52ab35fda3905a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **126.5 MB (126473954 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6be16b89b631328e6120018aebb1b445f24452070fea34fd06f752990d247b9d`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:39:14 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 05:26:04 GMT
ENV INFLUXDB_VERSION=1.12.5-c1.12.5
# Tue, 24 Nov 2026 05:26:04 GMT
ENV INFLUXDB_PR=
# Tue, 24 Nov 2026 05:26:04 GMT
ENV INFLUXDB_PV=1.12.5-c1.12.5
# Tue, 24 Nov 2026 05:26:04 GMT
RUN curl -fsSLO "https://dl.influxdata.com/enterprise/releases/influxdb-data_${INFLUXDB_PV}_amd64.deb.asc"          -fsSLO "https://dl.influxdata.com/enterprise/releases/influxdb-data_${INFLUXDB_PV}_amd64.deb" &&     gpg --batch --keyserver hkp://keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb-data_${INFLUXDB_PV}_amd64.deb.asc"         "influxdb-data_${INFLUXDB_PV}_amd64.deb" &&     export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         "/influxdb-data_${INFLUXDB_PV}_amd64.deb" &&     rm -r "influxdb-data_${INFLUXDB_PV}_amd64.deb.asc"           "influxdb-data_${INFLUXDB_PV}_amd64.deb"           /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 05:26:04 GMT
COPY influxdb.conf /etc/influxdb/influxdb.conf # buildkit
# Tue, 24 Nov 2026 05:26:04 GMT
EXPOSE map[8086/tcp:{}]
# Tue, 24 Nov 2026 05:26:04 GMT
VOLUME [/var/lib/influxdb]
# Tue, 24 Nov 2026 05:26:04 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 24 Nov 2026 05:26:04 GMT
COPY init-influxdb.sh /init-influxdb.sh # buildkit
# Tue, 24 Nov 2026 05:26:04 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 24 Nov 2026 05:26:04 GMT
CMD ["influxd"]
```

-	Layers:
	-	`sha256:1e6e7ca511b93bafc42241ad75a24d3a61d0ff7191dfcd2337b8c61b142d978b`  
		Last Modified: Tue, 24 Nov 2026 03:39:45 GMT  
		Size: 48.5 MB (48526379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bdae095a5e1967682906bd4de72089b39695c9f840e0639c2cae2c959288ec67`  
		Last Modified: Tue, 24 Nov 2026 04:39:23 GMT  
		Size: 23.9 MB (23873253 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:912919e963a171ad7f6d68e1c35eed94a146149d9ed0f61321710e02f370e3f8`  
		Last Modified: Tue, 24 Nov 2026 05:26:19 GMT  
		Size: 54.1 MB (54072545 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5b1cee16252fe63ccc373c0aa057a71690724bfbe7a993409e7bdd48c68ea77a`  
		Last Modified: Tue, 24 Nov 2026 05:26:17 GMT  
		Size: 243.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6601d31eaf9b4f603fd19a601985b432b215ec3209d542bb0f388ea17031f975`  
		Last Modified: Tue, 24 Nov 2026 05:26:17 GMT  
		Size: 252.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8437c47e018522a3b4335f2550e343c653d8d3c947083cb4402480f35ec1bfb8`  
		Last Modified: Tue, 24 Nov 2026 05:26:17 GMT  
		Size: 1.3 KB (1282 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:1.12-data` - unknown; unknown

```console
$ docker pull influxdb@sha256:0afd7f874301171488a081830157b16a7e95c9e37282d7d53a868f7cc37deff1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.7 MB (4718861 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3789939b090e6a625a5c3b004be121fa77e87c5d9fcb78b88d0b5488d80199a0`

```dockerfile
```

-	Layers:
	-	`sha256:4efe40380374d84c65deb12bdca41c0c706eee1cf3bbe0fe7606073c760713e3`  
		Last Modified: Tue, 24 Nov 2026 05:26:17 GMT  
		Size: 4.7 MB (4704708 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:84c31be7b03ffa1e60ef1eec7034c612b40901518203f67b5a89fa4e807cbb48`  
		Last Modified: Tue, 24 Nov 2026 05:26:17 GMT  
		Size: 14.2 KB (14153 bytes)  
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
$ docker pull influxdb@sha256:a8f805721d362c2b681c68d0e2bd5add4a9181bbb715984bebbd6201ec90eb0f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `influxdb:1.12-meta` - linux; amd64

```console
$ docker pull influxdb@sha256:1acf05c3a3f4989ee7b57a5b3e26264de91e7ea1c925660e4b44b10a58a76078
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **96.0 MB (96021691 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6b49ea68680b3e08f2cb606fdee4059fb64947463822ef63425f20f4e0b7c094`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd-meta"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:39:14 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 05:26:10 GMT
ENV INFLUXDB_VERSION=1.12.5-c1.12.5
# Tue, 24 Nov 2026 05:26:10 GMT
ENV INFLUXDB_PR=
# Tue, 24 Nov 2026 05:26:10 GMT
ENV INFLUXDB_PV=1.12.5-c1.12.5
# Tue, 24 Nov 2026 05:26:10 GMT
RUN curl -fsSLO "https://dl.influxdata.com/enterprise/releases/influxdb-meta_${INFLUXDB_PV}_amd64.deb.asc"          -fsSLO "https://dl.influxdata.com/enterprise/releases/influxdb-meta_${INFLUXDB_PV}_amd64.deb" &&     gpg --batch --keyserver hkp://keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb-meta_${INFLUXDB_PV}_amd64.deb.asc"         "influxdb-meta_${INFLUXDB_PV}_amd64.deb" &&     export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         "/influxdb-meta_${INFLUXDB_PV}_amd64.deb" &&     rm -r "influxdb-meta_${INFLUXDB_PV}_amd64.deb.asc"           "influxdb-meta_${INFLUXDB_PV}_amd64.deb"           /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 05:26:10 GMT
COPY influxdb-meta.conf /etc/influxdb/influxdb-meta.conf # buildkit
# Tue, 24 Nov 2026 05:26:10 GMT
EXPOSE map[8091/tcp:{}]
# Tue, 24 Nov 2026 05:26:10 GMT
VOLUME [/var/lib/influxdb]
# Tue, 24 Nov 2026 05:26:10 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 24 Nov 2026 05:26:10 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 24 Nov 2026 05:26:10 GMT
CMD ["influxd-meta"]
```

-	Layers:
	-	`sha256:1e6e7ca511b93bafc42241ad75a24d3a61d0ff7191dfcd2337b8c61b142d978b`  
		Last Modified: Tue, 24 Nov 2026 03:39:45 GMT  
		Size: 48.5 MB (48526379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bdae095a5e1967682906bd4de72089b39695c9f840e0639c2cae2c959288ec67`  
		Last Modified: Tue, 24 Nov 2026 04:39:23 GMT  
		Size: 23.9 MB (23873253 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39cd55a56b3eec6e6ae51ffc4fe67ca8a2e6686519b928126098f9e681f1cf40`  
		Last Modified: Tue, 24 Nov 2026 05:26:24 GMT  
		Size: 23.6 MB (23621492 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:699554ab956b144e433a80a4ba48b4abf9bedd0f65ab9537b25dc3c2d4ae5768`  
		Last Modified: Tue, 24 Nov 2026 05:26:24 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2bcf0892de9a64bc254007834e28b488e807f08c9d47eb12d1f801bb712d88d3`  
		Last Modified: Tue, 24 Nov 2026 05:26:24 GMT  
		Size: 372.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:1.12-meta` - unknown; unknown

```console
$ docker pull influxdb@sha256:71807407e8c7a8006b98e544d61f4f6b95cd4f2d939b8d83becbed6dc0638b5e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.6 MB (4610424 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0c0bf13171cfd50955c8e8a23962fb754d47ddeabc04f838fdc09994f90e0490`

```dockerfile
```

-	Layers:
	-	`sha256:e7ec27e3776e8f83a71d5098605da5e5f1f108a7f7a1c7ebd738c5dd29f6cde9`  
		Last Modified: Tue, 24 Nov 2026 05:26:24 GMT  
		Size: 4.6 MB (4597760 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:262b5daeaaed822f996232a022e7a4c7c40b06b81a62298b9678e7b76d059f28`  
		Last Modified: Tue, 24 Nov 2026 05:26:24 GMT  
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

## `influxdb:1.12.4`

```console
$ docker pull influxdb@sha256:1444e7fb9f73f41426cc8222ab8223382ff20f43487fa430ebbad39f0c582609
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `influxdb:1.12.4` - linux; amd64

```console
$ docker pull influxdb@sha256:464978bce74db34e41bb1b32654f44898a2eb89796c63dfb6d5c6406624f457f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **114.5 MB (114528934 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d171afdf1e1f990a422eb0c60632948fd128e794b711fc41cd80e877a019b49d`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:39:14 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 21:03:42 GMT
RUN addgroup --system --gid 1500 influxdb &&     adduser --system --uid 1500 --ingroup influxdb --home /var/lib/influxdb --shell /bin/false influxdb # buildkit
# Tue, 08 Dec 2026 21:03:48 GMT
ENV INFLUXDB_VERSION=1.12.4
# Tue, 08 Dec 2026 21:03:48 GMT
ENV INFLUXDB_PR=-1
# Tue, 08 Dec 2026 21:03:48 GMT
ENV INFLUXDB_PV=1.12.4-1
# Tue, 08 Dec 2026 21:03:48 GMT
RUN set -x &&     case "$(dpkg --print-architecture)" in         amd64) ARCH=amd64 ;;         arm64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/v${INFLUXDB_VERSION}/influxdb_${INFLUXDB_PV}_${ARCH}.deb.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/v${INFLUXDB_VERSION}/influxdb_${INFLUXDB_PV}_${ARCH}.deb" &&     gpg --batch --keyserver hkp://keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb_${INFLUXDB_PV}_${ARCH}.deb.asc"         "influxdb_${INFLUXDB_PV}_${ARCH}.deb" &&     export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         "/influxdb_${INFLUXDB_PV}_${ARCH}.deb" &&     rm -r "influxdb_${INFLUXDB_PV}_${ARCH}.deb.asc"           "influxdb_${INFLUXDB_PV}_${ARCH}.deb"           /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 21:03:48 GMT
COPY influxdb.conf /etc/influxdb/influxdb.conf # buildkit
# Tue, 08 Dec 2026 21:03:48 GMT
EXPOSE map[8086/tcp:{}]
# Tue, 08 Dec 2026 21:03:48 GMT
VOLUME [/var/lib/influxdb]
# Tue, 08 Dec 2026 21:03:48 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 08 Dec 2026 21:03:48 GMT
COPY init-influxdb.sh /init-influxdb.sh # buildkit
# Tue, 08 Dec 2026 21:03:48 GMT
USER influxdb
# Tue, 08 Dec 2026 21:03:48 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 08 Dec 2026 21:03:48 GMT
CMD ["influxd"]
```

-	Layers:
	-	`sha256:1e6e7ca511b93bafc42241ad75a24d3a61d0ff7191dfcd2337b8c61b142d978b`  
		Last Modified: Tue, 24 Nov 2026 03:39:45 GMT  
		Size: 48.5 MB (48526379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bdae095a5e1967682906bd4de72089b39695c9f840e0639c2cae2c959288ec67`  
		Last Modified: Tue, 24 Nov 2026 04:39:23 GMT  
		Size: 23.9 MB (23873253 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d642e398581f16726ee7f458f336c61ca3ffecf19e8ee9f415ec70fed1b637a`  
		Last Modified: Tue, 08 Dec 2026 21:04:00 GMT  
		Size: 1.2 KB (1195 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f0343994d8803fbaafa6d64f42a4bebaf6de8b205ab69b1e1692aa0bf5464d12`  
		Last Modified: Tue, 08 Dec 2026 21:04:01 GMT  
		Size: 42.1 MB (42126391 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa20818a7df0baa4800ac4d451946f1bac38de8ba99f1909d5d19684ce4e9278`  
		Last Modified: Tue, 08 Dec 2026 21:04:00 GMT  
		Size: 226.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6e72802dbb71fc564f7c16b53fbaacdb52aa294d55fda54979a8f85e041a97d3`  
		Last Modified: Tue, 08 Dec 2026 21:04:00 GMT  
		Size: 210.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7834f19b95aabd3db8ef81b362226fd6604456705dbb562d5efe3cc4185c3eac`  
		Last Modified: Tue, 08 Dec 2026 21:04:01 GMT  
		Size: 1.3 KB (1280 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:1.12.4` - unknown; unknown

```console
$ docker pull influxdb@sha256:5a8fe5700a746286a35a866aafa2698ddbd3c39b026fca3e3e3bb54fe340a082
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.7 MB (4697181 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8a7fdca5bd2fa0ba14bd42a284ddf8159e47629af2abaf6a5d56563d10f2b071`

```dockerfile
```

-	Layers:
	-	`sha256:7cd00c049c476594e3c2d2e8a664ab9726b2ad8955c949ae741754d099a3dedb`  
		Last Modified: Tue, 08 Dec 2026 21:04:00 GMT  
		Size: 4.7 MB (4680652 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e7123e8d9699e29d3a19adcbc54c37c4b26def022c5bad4c2787b53807c5b629`  
		Last Modified: Tue, 08 Dec 2026 21:04:00 GMT  
		Size: 16.5 KB (16529 bytes)  
		MIME: application/vnd.in-toto+json

### `influxdb:1.12.4` - linux; arm64 variant v8

```console
$ docker pull influxdb@sha256:5239f6e43ef9d33f09bd115177550bf7df85d7f3afc1d96be621a6d1542e78e9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **110.6 MB (110609956 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1654f378b3aadb75f4f831f9dcd02463c5a75ae9d788f5e7b79c776af91bba8d`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:43:24 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 21:03:51 GMT
RUN addgroup --system --gid 1500 influxdb &&     adduser --system --uid 1500 --ingroup influxdb --home /var/lib/influxdb --shell /bin/false influxdb # buildkit
# Tue, 08 Dec 2026 21:03:57 GMT
ENV INFLUXDB_VERSION=1.12.4
# Tue, 08 Dec 2026 21:03:57 GMT
ENV INFLUXDB_PR=-1
# Tue, 08 Dec 2026 21:03:57 GMT
ENV INFLUXDB_PV=1.12.4-1
# Tue, 08 Dec 2026 21:03:57 GMT
RUN set -x &&     case "$(dpkg --print-architecture)" in         amd64) ARCH=amd64 ;;         arm64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/v${INFLUXDB_VERSION}/influxdb_${INFLUXDB_PV}_${ARCH}.deb.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/v${INFLUXDB_VERSION}/influxdb_${INFLUXDB_PV}_${ARCH}.deb" &&     gpg --batch --keyserver hkp://keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb_${INFLUXDB_PV}_${ARCH}.deb.asc"         "influxdb_${INFLUXDB_PV}_${ARCH}.deb" &&     export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         "/influxdb_${INFLUXDB_PV}_${ARCH}.deb" &&     rm -r "influxdb_${INFLUXDB_PV}_${ARCH}.deb.asc"           "influxdb_${INFLUXDB_PV}_${ARCH}.deb"           /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 21:03:57 GMT
COPY influxdb.conf /etc/influxdb/influxdb.conf # buildkit
# Tue, 08 Dec 2026 21:03:57 GMT
EXPOSE map[8086/tcp:{}]
# Tue, 08 Dec 2026 21:03:57 GMT
VOLUME [/var/lib/influxdb]
# Tue, 08 Dec 2026 21:03:57 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 08 Dec 2026 21:03:57 GMT
COPY init-influxdb.sh /init-influxdb.sh # buildkit
# Tue, 08 Dec 2026 21:03:57 GMT
USER influxdb
# Tue, 08 Dec 2026 21:03:57 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 08 Dec 2026 21:03:57 GMT
CMD ["influxd"]
```

-	Layers:
	-	`sha256:5253071eb43403aa847239c81e354ab7f008a222e5f909eb323f9db555504a95`  
		Last Modified: Tue, 24 Nov 2026 03:39:43 GMT  
		Size: 48.4 MB (48412261 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:41e80db409d5b905f3c0d8228a2f82637b923bf2af30b11e87cb3b42e5e070d7`  
		Last Modified: Tue, 24 Nov 2026 04:43:36 GMT  
		Size: 23.4 MB (23440379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:17ebfaa59931bee3ceb4dcc2a577e5d0bdb1ef55c562dfe95e690578d5c6dd5f`  
		Last Modified: Tue, 08 Dec 2026 21:04:09 GMT  
		Size: 1.2 KB (1206 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a5f3d0fad0d5d4af4196588d0bc3443adf905b8cac6ad9c9d9e1b66174ce0bc4`  
		Last Modified: Tue, 08 Dec 2026 21:04:10 GMT  
		Size: 38.8 MB (38754393 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e26a1624438d8c1c491256664a08086f27d07d68ec7914ec236935072cf1ae9`  
		Last Modified: Tue, 08 Dec 2026 21:04:09 GMT  
		Size: 226.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:38baadf8d132f8f0e32bf066acf874e96760c93c7e6223032eab9b953d9b3f61`  
		Last Modified: Tue, 08 Dec 2026 21:04:08 GMT  
		Size: 211.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:75fa7dcb2b2f8d1f736a1387cdf53eecc8561ab9a0ecda2aa9c4ae02ea88e7fc`  
		Last Modified: Tue, 08 Dec 2026 21:04:10 GMT  
		Size: 1.3 KB (1280 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:1.12.4` - unknown; unknown

```console
$ docker pull influxdb@sha256:7e6daa1160e3513946f121f52207cab4de5fb358c2d4c5ef0c936f81e7ecc62e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.7 MB (4696732 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e7feca3b0248d62eab133ece3271087393ff129736dbfa0982a1f42f9ea07a65`

```dockerfile
```

-	Layers:
	-	`sha256:cb36b10bd160d196048b47aa303c7584b82cd7ab7509b5088893e71114597a2b`  
		Last Modified: Tue, 08 Dec 2026 21:04:09 GMT  
		Size: 4.7 MB (4680108 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f5bf2e8fb68cc46e78155f73701b437215e592e6da02242c608081d72a3905a5`  
		Last Modified: Tue, 08 Dec 2026 21:04:08 GMT  
		Size: 16.6 KB (16624 bytes)  
		MIME: application/vnd.in-toto+json

## `influxdb:1.12.4-alpine`

```console
$ docker pull influxdb@sha256:526a052cb00fe90d88baaa2c6b41797613c930dc6026a2d754e91d922c100e0f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `influxdb:1.12.4-alpine` - linux; amd64

```console
$ docker pull influxdb@sha256:8a826566b50aa57777467b4b6b3fe9c47efeaa08464e7085298fd757f5f33828
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **50.0 MB (50044826 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:25b975add6ca0fff40b0b133a72f3953d3057a706a6b6842530f4a6e3a34adf7`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:51 GMT
ADD alpine-minirootfs-3.23.8-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:51 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 21:03:43 GMT
RUN apk add --no-cache bash ca-certificates tzdata &&     update-ca-certificates # buildkit
# Tue, 08 Dec 2026 21:03:47 GMT
ENV INFLUXDB_VERSION=1.12.4
# Tue, 08 Dec 2026 21:03:47 GMT
ENV INFLUXDB_PR=
# Tue, 08 Dec 2026 21:03:47 GMT
ENV INFLUXDB_PV=1.12.4
# Tue, 08 Dec 2026 21:03:47 GMT
RUN apk add --no-cache --virtual .build-deps curl gnupg tar &&     case "$(apk --print-arch)" in         x86_64)  ARCH=amd64 ;;         aarch64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/v${INFLUXDB_VERSION}/influxdb-${INFLUXDB_PV}_linux_${ARCH}.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/v${INFLUXDB_VERSION}/influxdb-${INFLUXDB_PV}_linux_${ARCH}.tar.gz" &&     gpg --batch --keyserver hkp://keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb-${INFLUXDB_PV}_linux_${ARCH}.tar.gz.asc"         "influxdb-${INFLUXDB_PV}_linux_${ARCH}.tar.gz" &&     tar -xvf "influxdb-${INFLUXDB_PV}_linux_${ARCH}.tar.gz"         -C /usr/bin --strip-components 1 --wildcards             'influxdb-*/influx'             'influxdb-*/influx_inspect'             'influxdb-*/influxd' &&     rm "influxdb-${INFLUXDB_PV}_linux_${ARCH}.tar.gz.asc"        "influxdb-${INFLUXDB_PV}_linux_${ARCH}.tar.gz" &&     apk del .build-deps # buildkit
# Tue, 08 Dec 2026 21:03:47 GMT
COPY influxdb.conf /etc/influxdb/influxdb.conf # buildkit
# Tue, 08 Dec 2026 21:03:47 GMT
RUN addgroup --system --gid 1500 influxdb &&     adduser --system --uid 1500 --ingroup influxdb --home /var/lib/influxdb --shell /bin/false influxdb &&     mkdir -p /var/lib/influxdb &&     mkdir -p /var/log/influxdb &&     chown influxdb:influxdb /var/lib/influxdb &&     chown influxdb:influxdb /var/log/influxdb &&     chmod 0750 /var/lib/influxdb &&     chmod 0750 /var/log/influxdb # buildkit
# Tue, 08 Dec 2026 21:03:47 GMT
EXPOSE map[8086/tcp:{}]
# Tue, 08 Dec 2026 21:03:47 GMT
VOLUME [/var/lib/influxdb]
# Tue, 08 Dec 2026 21:03:47 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 08 Dec 2026 21:03:47 GMT
COPY init-influxdb.sh /init-influxdb.sh # buildkit
# Tue, 08 Dec 2026 21:03:47 GMT
USER influxdb
# Tue, 08 Dec 2026 21:03:47 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 08 Dec 2026 21:03:47 GMT
CMD ["influxd"]
```

-	Layers:
	-	`sha256:74c614fb2c68574f50c582dcc9c18c46618bd6ff2019768190aacfb861ce51d2`  
		Last Modified: Thu, 05 Nov 2026 18:00:58 GMT  
		Size: 3.9 MB (3852589 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6e36bc6ced142d8a4daf0105d35c84f915e96985f1c8c148ad906051253a60bf`  
		Last Modified: Tue, 08 Dec 2026 21:03:57 GMT  
		Size: 1.2 MB (1225103 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1de03c48c70e1b1cec17409e73e33c9fa04b5e8ae8de6d2de8b21bdba4fe3bfe`  
		Last Modified: Tue, 08 Dec 2026 21:03:58 GMT  
		Size: 45.0 MB (44964424 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fdc09e084b101e374ec738913bd2e40fd96226c879b9ff807899bd4afefb948e`  
		Last Modified: Tue, 08 Dec 2026 21:03:57 GMT  
		Size: 224.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6b123b6f46c41ccbda7452bcfaf5bb0b3769291b9a386f31fd4ddcfffd58926d`  
		Last Modified: Tue, 08 Dec 2026 21:03:57 GMT  
		Size: 995.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5dfe2ce0249282b4a7b1783c91262bdd404252ca8f0792208a18114341e608d7`  
		Last Modified: Tue, 08 Dec 2026 21:03:58 GMT  
		Size: 211.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d2524976c53541d17dd7e5677d244b166b9e366a6dcedc97ea869880804a02f`  
		Last Modified: Tue, 08 Dec 2026 21:03:58 GMT  
		Size: 1.3 KB (1280 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:1.12.4-alpine` - unknown; unknown

```console
$ docker pull influxdb@sha256:727861fc5d7c58fbc2deedb1789bab6d1b0161bac6f6a7c433d3b6165531fad5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **765.1 KB (765051 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:72da8e7a7ed71fd284527ed1c03770f5ea6360d49aa15f0076956573f8f6f1a8`

```dockerfile
```

-	Layers:
	-	`sha256:cb2224b1205ff2e0e3d82c9eea566baa4211364883d3299d375bbded6d5fa2d4`  
		Last Modified: Tue, 08 Dec 2026 21:03:57 GMT  
		Size: 746.3 KB (746333 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2be10951900d1b6bfa20a8dbdc0369412b29aa9729e989167953178d44aac2ac`  
		Last Modified: Tue, 08 Dec 2026 21:03:57 GMT  
		Size: 18.7 KB (18718 bytes)  
		MIME: application/vnd.in-toto+json

### `influxdb:1.12.4-alpine` - linux; arm64 variant v8

```console
$ docker pull influxdb@sha256:6eba9cc092f111d4623c9b525a5a122d8082461316c0aef88927c60ef3be4c53
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **47.1 MB (47060391 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f9663f313c22783b9f58daebd5c97509cae87b014851735bba55148d05b85cf4`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:48 GMT
ADD alpine-minirootfs-3.23.8-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:48 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 21:04:26 GMT
RUN apk add --no-cache bash ca-certificates tzdata &&     update-ca-certificates # buildkit
# Tue, 08 Dec 2026 21:04:32 GMT
ENV INFLUXDB_VERSION=1.12.4
# Tue, 08 Dec 2026 21:04:32 GMT
ENV INFLUXDB_PR=
# Tue, 08 Dec 2026 21:04:32 GMT
ENV INFLUXDB_PV=1.12.4
# Tue, 08 Dec 2026 21:04:32 GMT
RUN apk add --no-cache --virtual .build-deps curl gnupg tar &&     case "$(apk --print-arch)" in         x86_64)  ARCH=amd64 ;;         aarch64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/v${INFLUXDB_VERSION}/influxdb-${INFLUXDB_PV}_linux_${ARCH}.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/v${INFLUXDB_VERSION}/influxdb-${INFLUXDB_PV}_linux_${ARCH}.tar.gz" &&     gpg --batch --keyserver hkp://keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb-${INFLUXDB_PV}_linux_${ARCH}.tar.gz.asc"         "influxdb-${INFLUXDB_PV}_linux_${ARCH}.tar.gz" &&     tar -xvf "influxdb-${INFLUXDB_PV}_linux_${ARCH}.tar.gz"         -C /usr/bin --strip-components 1 --wildcards             'influxdb-*/influx'             'influxdb-*/influx_inspect'             'influxdb-*/influxd' &&     rm "influxdb-${INFLUXDB_PV}_linux_${ARCH}.tar.gz.asc"        "influxdb-${INFLUXDB_PV}_linux_${ARCH}.tar.gz" &&     apk del .build-deps # buildkit
# Tue, 08 Dec 2026 21:04:32 GMT
COPY influxdb.conf /etc/influxdb/influxdb.conf # buildkit
# Tue, 08 Dec 2026 21:04:32 GMT
RUN addgroup --system --gid 1500 influxdb &&     adduser --system --uid 1500 --ingroup influxdb --home /var/lib/influxdb --shell /bin/false influxdb &&     mkdir -p /var/lib/influxdb &&     mkdir -p /var/log/influxdb &&     chown influxdb:influxdb /var/lib/influxdb &&     chown influxdb:influxdb /var/log/influxdb &&     chmod 0750 /var/lib/influxdb &&     chmod 0750 /var/log/influxdb # buildkit
# Tue, 08 Dec 2026 21:04:32 GMT
EXPOSE map[8086/tcp:{}]
# Tue, 08 Dec 2026 21:04:32 GMT
VOLUME [/var/lib/influxdb]
# Tue, 08 Dec 2026 21:04:32 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 08 Dec 2026 21:04:32 GMT
COPY init-influxdb.sh /init-influxdb.sh # buildkit
# Tue, 08 Dec 2026 21:04:32 GMT
USER influxdb
# Tue, 08 Dec 2026 21:04:32 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 08 Dec 2026 21:04:32 GMT
CMD ["influxd"]
```

-	Layers:
	-	`sha256:0aeae9e5c96856ad8a51ac2a81bf4ce73766c2199992b92fd9302dd7ec7a38de`  
		Last Modified: Thu, 05 Nov 2026 18:00:56 GMT  
		Size: 4.2 MB (4190221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bdc0c8757e36e77a945799e3a490db54be8ae7018b0c09669aee9fe303e57b73`  
		Last Modified: Tue, 08 Dec 2026 21:04:42 GMT  
		Size: 1.3 MB (1296542 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1f74020069d0072ea4c27d56d5019a1b9ef0baeca5fa5b39c6499d0b8204168d`  
		Last Modified: Tue, 08 Dec 2026 21:04:43 GMT  
		Size: 41.6 MB (41570921 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9df43c065b4bacb40583159c0f8b025af01aec58b3d975d1436c83bbfb48920c`  
		Last Modified: Tue, 08 Dec 2026 21:04:42 GMT  
		Size: 222.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:29ffc971df44a0be228860025edd053bade157ce32862a1ca5020b43f17b9cb4`  
		Last Modified: Tue, 08 Dec 2026 21:04:42 GMT  
		Size: 993.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:50a7c55c27c2992e477da7c2cdb4066d4f61395ca93c717c3e3caaed3c783f19`  
		Last Modified: Tue, 08 Dec 2026 21:04:43 GMT  
		Size: 211.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b662c53eb142f2b10d643c620be31b24e551b87fb94327b026c27f6b6f5f98fb`  
		Last Modified: Tue, 08 Dec 2026 21:04:43 GMT  
		Size: 1.3 KB (1281 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:1.12.4-alpine` - unknown; unknown

```console
$ docker pull influxdb@sha256:663d0c376531b1907e381caf1501d6a5a6aa9710e90010f7ccbbde4a9b38883e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **763.7 KB (763738 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b2c674dfdbf588f9bf978748715b5b8f9f854179f513fc5247541605d844f2ed`

```dockerfile
```

-	Layers:
	-	`sha256:2024e9fef27795b9a9d350b02a8d2ae3156640307a7feee80fb82766a403eef0`  
		Last Modified: Tue, 08 Dec 2026 21:04:42 GMT  
		Size: 744.9 KB (744910 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:51e9099551c12f1f6fd1a2e47c4df2ff3dcbba25db67e7a980e84b7a3af4e7a0`  
		Last Modified: Tue, 08 Dec 2026 21:04:42 GMT  
		Size: 18.8 KB (18828 bytes)  
		MIME: application/vnd.in-toto+json

## `influxdb:1.12.5-data`

```console
$ docker pull influxdb@sha256:227dcf6602b985231ec7ca444c9682f62eb3df72373260b91f82793ab72f25a9
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `influxdb:1.12.5-data` - linux; amd64

```console
$ docker pull influxdb@sha256:6680dae7214e26364a59fa50bd006a13532461bc57eaa5ae1a52ab35fda3905a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **126.5 MB (126473954 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6be16b89b631328e6120018aebb1b445f24452070fea34fd06f752990d247b9d`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:39:14 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 05:26:04 GMT
ENV INFLUXDB_VERSION=1.12.5-c1.12.5
# Tue, 24 Nov 2026 05:26:04 GMT
ENV INFLUXDB_PR=
# Tue, 24 Nov 2026 05:26:04 GMT
ENV INFLUXDB_PV=1.12.5-c1.12.5
# Tue, 24 Nov 2026 05:26:04 GMT
RUN curl -fsSLO "https://dl.influxdata.com/enterprise/releases/influxdb-data_${INFLUXDB_PV}_amd64.deb.asc"          -fsSLO "https://dl.influxdata.com/enterprise/releases/influxdb-data_${INFLUXDB_PV}_amd64.deb" &&     gpg --batch --keyserver hkp://keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb-data_${INFLUXDB_PV}_amd64.deb.asc"         "influxdb-data_${INFLUXDB_PV}_amd64.deb" &&     export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         "/influxdb-data_${INFLUXDB_PV}_amd64.deb" &&     rm -r "influxdb-data_${INFLUXDB_PV}_amd64.deb.asc"           "influxdb-data_${INFLUXDB_PV}_amd64.deb"           /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 05:26:04 GMT
COPY influxdb.conf /etc/influxdb/influxdb.conf # buildkit
# Tue, 24 Nov 2026 05:26:04 GMT
EXPOSE map[8086/tcp:{}]
# Tue, 24 Nov 2026 05:26:04 GMT
VOLUME [/var/lib/influxdb]
# Tue, 24 Nov 2026 05:26:04 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 24 Nov 2026 05:26:04 GMT
COPY init-influxdb.sh /init-influxdb.sh # buildkit
# Tue, 24 Nov 2026 05:26:04 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 24 Nov 2026 05:26:04 GMT
CMD ["influxd"]
```

-	Layers:
	-	`sha256:1e6e7ca511b93bafc42241ad75a24d3a61d0ff7191dfcd2337b8c61b142d978b`  
		Last Modified: Tue, 24 Nov 2026 03:39:45 GMT  
		Size: 48.5 MB (48526379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bdae095a5e1967682906bd4de72089b39695c9f840e0639c2cae2c959288ec67`  
		Last Modified: Tue, 24 Nov 2026 04:39:23 GMT  
		Size: 23.9 MB (23873253 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:912919e963a171ad7f6d68e1c35eed94a146149d9ed0f61321710e02f370e3f8`  
		Last Modified: Tue, 24 Nov 2026 05:26:19 GMT  
		Size: 54.1 MB (54072545 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5b1cee16252fe63ccc373c0aa057a71690724bfbe7a993409e7bdd48c68ea77a`  
		Last Modified: Tue, 24 Nov 2026 05:26:17 GMT  
		Size: 243.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6601d31eaf9b4f603fd19a601985b432b215ec3209d542bb0f388ea17031f975`  
		Last Modified: Tue, 24 Nov 2026 05:26:17 GMT  
		Size: 252.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8437c47e018522a3b4335f2550e343c653d8d3c947083cb4402480f35ec1bfb8`  
		Last Modified: Tue, 24 Nov 2026 05:26:17 GMT  
		Size: 1.3 KB (1282 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:1.12.5-data` - unknown; unknown

```console
$ docker pull influxdb@sha256:0afd7f874301171488a081830157b16a7e95c9e37282d7d53a868f7cc37deff1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.7 MB (4718861 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3789939b090e6a625a5c3b004be121fa77e87c5d9fcb78b88d0b5488d80199a0`

```dockerfile
```

-	Layers:
	-	`sha256:4efe40380374d84c65deb12bdca41c0c706eee1cf3bbe0fe7606073c760713e3`  
		Last Modified: Tue, 24 Nov 2026 05:26:17 GMT  
		Size: 4.7 MB (4704708 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:84c31be7b03ffa1e60ef1eec7034c612b40901518203f67b5a89fa4e807cbb48`  
		Last Modified: Tue, 24 Nov 2026 05:26:17 GMT  
		Size: 14.2 KB (14153 bytes)  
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
$ docker pull influxdb@sha256:a8f805721d362c2b681c68d0e2bd5add4a9181bbb715984bebbd6201ec90eb0f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `influxdb:1.12.5-meta` - linux; amd64

```console
$ docker pull influxdb@sha256:1acf05c3a3f4989ee7b57a5b3e26264de91e7ea1c925660e4b44b10a58a76078
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **96.0 MB (96021691 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6b49ea68680b3e08f2cb606fdee4059fb64947463822ef63425f20f4e0b7c094`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd-meta"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:39:14 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 05:26:10 GMT
ENV INFLUXDB_VERSION=1.12.5-c1.12.5
# Tue, 24 Nov 2026 05:26:10 GMT
ENV INFLUXDB_PR=
# Tue, 24 Nov 2026 05:26:10 GMT
ENV INFLUXDB_PV=1.12.5-c1.12.5
# Tue, 24 Nov 2026 05:26:10 GMT
RUN curl -fsSLO "https://dl.influxdata.com/enterprise/releases/influxdb-meta_${INFLUXDB_PV}_amd64.deb.asc"          -fsSLO "https://dl.influxdata.com/enterprise/releases/influxdb-meta_${INFLUXDB_PV}_amd64.deb" &&     gpg --batch --keyserver hkp://keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb-meta_${INFLUXDB_PV}_amd64.deb.asc"         "influxdb-meta_${INFLUXDB_PV}_amd64.deb" &&     export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         "/influxdb-meta_${INFLUXDB_PV}_amd64.deb" &&     rm -r "influxdb-meta_${INFLUXDB_PV}_amd64.deb.asc"           "influxdb-meta_${INFLUXDB_PV}_amd64.deb"           /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 05:26:10 GMT
COPY influxdb-meta.conf /etc/influxdb/influxdb-meta.conf # buildkit
# Tue, 24 Nov 2026 05:26:10 GMT
EXPOSE map[8091/tcp:{}]
# Tue, 24 Nov 2026 05:26:10 GMT
VOLUME [/var/lib/influxdb]
# Tue, 24 Nov 2026 05:26:10 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 24 Nov 2026 05:26:10 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 24 Nov 2026 05:26:10 GMT
CMD ["influxd-meta"]
```

-	Layers:
	-	`sha256:1e6e7ca511b93bafc42241ad75a24d3a61d0ff7191dfcd2337b8c61b142d978b`  
		Last Modified: Tue, 24 Nov 2026 03:39:45 GMT  
		Size: 48.5 MB (48526379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bdae095a5e1967682906bd4de72089b39695c9f840e0639c2cae2c959288ec67`  
		Last Modified: Tue, 24 Nov 2026 04:39:23 GMT  
		Size: 23.9 MB (23873253 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39cd55a56b3eec6e6ae51ffc4fe67ca8a2e6686519b928126098f9e681f1cf40`  
		Last Modified: Tue, 24 Nov 2026 05:26:24 GMT  
		Size: 23.6 MB (23621492 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:699554ab956b144e433a80a4ba48b4abf9bedd0f65ab9537b25dc3c2d4ae5768`  
		Last Modified: Tue, 24 Nov 2026 05:26:24 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2bcf0892de9a64bc254007834e28b488e807f08c9d47eb12d1f801bb712d88d3`  
		Last Modified: Tue, 24 Nov 2026 05:26:24 GMT  
		Size: 372.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:1.12.5-meta` - unknown; unknown

```console
$ docker pull influxdb@sha256:71807407e8c7a8006b98e544d61f4f6b95cd4f2d939b8d83becbed6dc0638b5e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.6 MB (4610424 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0c0bf13171cfd50955c8e8a23962fb754d47ddeabc04f838fdc09994f90e0490`

```dockerfile
```

-	Layers:
	-	`sha256:e7ec27e3776e8f83a71d5098605da5e5f1f108a7f7a1c7ebd738c5dd29f6cde9`  
		Last Modified: Tue, 24 Nov 2026 05:26:24 GMT  
		Size: 4.6 MB (4597760 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:262b5daeaaed822f996232a022e7a4c7c40b06b81a62298b9678e7b76d059f28`  
		Last Modified: Tue, 24 Nov 2026 05:26:24 GMT  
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
$ docker pull influxdb@sha256:1af977b298d63558897aeab3533e4f4e4d31dc9755da0b9b625fb3a4e56da332
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `influxdb:1.13` - linux; amd64

```console
$ docker pull influxdb@sha256:4990ceea3f8ac321c79f1b1433725f57ef00914e7f9267efc70c13ef7abea338
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **125.7 MB (125651011 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ff0c7c9120373a45818e2f4508484c21cbdf71f23dd76308a2bb9a16da8fd390`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:39:14 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 05:25:20 GMT
RUN addgroup --system --gid 1500 influxdb &&     adduser --system --uid 1500 --ingroup influxdb --home /var/lib/influxdb --shell /bin/false influxdb # buildkit
# Tue, 24 Nov 2026 05:25:26 GMT
ENV INFLUXDB_VERSION=1.13.2
# Tue, 24 Nov 2026 05:25:26 GMT
ENV INFLUXDB_PR=-1
# Tue, 24 Nov 2026 05:25:26 GMT
ENV INFLUXDB_PV=1.13.2-1
# Tue, 24 Nov 2026 05:25:26 GMT
RUN set -x &&     case "$(dpkg --print-architecture)" in         amd64) ARCH=amd64 ;;         arm64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/v${INFLUXDB_VERSION}/influxdb_${INFLUXDB_PV}_${ARCH}.deb.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/v${INFLUXDB_VERSION}/influxdb_${INFLUXDB_PV}_${ARCH}.deb" &&     gpg --batch --keyserver hkp://keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb_${INFLUXDB_PV}_${ARCH}.deb.asc"         "influxdb_${INFLUXDB_PV}_${ARCH}.deb" &&     export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         "/influxdb_${INFLUXDB_PV}_${ARCH}.deb" &&     rm -r "influxdb_${INFLUXDB_PV}_${ARCH}.deb.asc"           "influxdb_${INFLUXDB_PV}_${ARCH}.deb"           /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 05:25:26 GMT
COPY influxdb.conf /etc/influxdb/influxdb.conf # buildkit
# Tue, 24 Nov 2026 05:25:26 GMT
EXPOSE map[8086/tcp:{}]
# Tue, 24 Nov 2026 05:25:26 GMT
VOLUME [/var/lib/influxdb]
# Tue, 24 Nov 2026 05:25:26 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 24 Nov 2026 05:25:26 GMT
COPY init-influxdb.sh /init-influxdb.sh # buildkit
# Tue, 24 Nov 2026 05:25:26 GMT
USER influxdb
# Tue, 24 Nov 2026 05:25:26 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 24 Nov 2026 05:25:26 GMT
CMD ["influxd"]
```

-	Layers:
	-	`sha256:1e6e7ca511b93bafc42241ad75a24d3a61d0ff7191dfcd2337b8c61b142d978b`  
		Last Modified: Tue, 24 Nov 2026 03:39:45 GMT  
		Size: 48.5 MB (48526379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bdae095a5e1967682906bd4de72089b39695c9f840e0639c2cae2c959288ec67`  
		Last Modified: Tue, 24 Nov 2026 04:39:23 GMT  
		Size: 23.9 MB (23873253 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2027e1f02fc742c1938e561e264810fef9ee135f2d697e9401130d69f439b558`  
		Last Modified: Tue, 24 Nov 2026 05:25:39 GMT  
		Size: 1.2 KB (1201 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bc6608338cb358e30088e530abc25d087f349b5b8a289cef82b9c6d01dcfbd7e`  
		Last Modified: Tue, 24 Nov 2026 05:25:41 GMT  
		Size: 53.2 MB (53248461 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c05227c25b7f944b36dcbb8d675e074a87ce059b70e2fb053bdbee31cbefe51e`  
		Last Modified: Tue, 24 Nov 2026 05:25:39 GMT  
		Size: 227.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24a2c5f03f55dad9b157c0b31fecea31b0122f4bc54999eb204f0324ef0d0c64`  
		Last Modified: Tue, 24 Nov 2026 05:25:39 GMT  
		Size: 209.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c71981d54538acdd293c4c39b2946310e3fbc7326eaee5bb8a1a4bb442398b93`  
		Last Modified: Tue, 24 Nov 2026 05:25:40 GMT  
		Size: 1.3 KB (1281 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:1.13` - unknown; unknown

```console
$ docker pull influxdb@sha256:a337be49b46e08d712ffb3416f307f2b6eb783f205d25c35c55b2c52aaaf7116
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.7 MB (4712058 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7334b0d43e12d900da02cb013508de2ccecbfa2056572e91db41be9c4c4007f4`

```dockerfile
```

-	Layers:
	-	`sha256:357aeba7911eb9cddb6fd20b65cdd1d6c5767c903f63af5aa536f81daee852ed`  
		Last Modified: Tue, 24 Nov 2026 05:25:39 GMT  
		Size: 4.7 MB (4695529 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:90d025145637294eee70c1b0670762c05f948f73c9939280cc68a59d23512b4e`  
		Last Modified: Tue, 24 Nov 2026 05:25:39 GMT  
		Size: 16.5 KB (16529 bytes)  
		MIME: application/vnd.in-toto+json

### `influxdb:1.13` - linux; arm64 variant v8

```console
$ docker pull influxdb@sha256:d33a8c7d214916cf1791ab155c721164f1c35c1aed9c478126719f9dc47c8ad5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **121.0 MB (121016665 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:edf1766d2db45af47f0dc0baca76feefa5cc7a46cdb62036732fb8230a44be59`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:43:24 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 05:37:24 GMT
RUN addgroup --system --gid 1500 influxdb &&     adduser --system --uid 1500 --ingroup influxdb --home /var/lib/influxdb --shell /bin/false influxdb # buildkit
# Tue, 24 Nov 2026 05:37:30 GMT
ENV INFLUXDB_VERSION=1.13.2
# Tue, 24 Nov 2026 05:37:30 GMT
ENV INFLUXDB_PR=-1
# Tue, 24 Nov 2026 05:37:30 GMT
ENV INFLUXDB_PV=1.13.2-1
# Tue, 24 Nov 2026 05:37:30 GMT
RUN set -x &&     case "$(dpkg --print-architecture)" in         amd64) ARCH=amd64 ;;         arm64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/v${INFLUXDB_VERSION}/influxdb_${INFLUXDB_PV}_${ARCH}.deb.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/v${INFLUXDB_VERSION}/influxdb_${INFLUXDB_PV}_${ARCH}.deb" &&     gpg --batch --keyserver hkp://keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb_${INFLUXDB_PV}_${ARCH}.deb.asc"         "influxdb_${INFLUXDB_PV}_${ARCH}.deb" &&     export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         "/influxdb_${INFLUXDB_PV}_${ARCH}.deb" &&     rm -r "influxdb_${INFLUXDB_PV}_${ARCH}.deb.asc"           "influxdb_${INFLUXDB_PV}_${ARCH}.deb"           /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 05:37:30 GMT
COPY influxdb.conf /etc/influxdb/influxdb.conf # buildkit
# Tue, 24 Nov 2026 05:37:30 GMT
EXPOSE map[8086/tcp:{}]
# Tue, 24 Nov 2026 05:37:30 GMT
VOLUME [/var/lib/influxdb]
# Tue, 24 Nov 2026 05:37:30 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 24 Nov 2026 05:37:30 GMT
COPY init-influxdb.sh /init-influxdb.sh # buildkit
# Tue, 24 Nov 2026 05:37:30 GMT
USER influxdb
# Tue, 24 Nov 2026 05:37:30 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 24 Nov 2026 05:37:30 GMT
CMD ["influxd"]
```

-	Layers:
	-	`sha256:5253071eb43403aa847239c81e354ab7f008a222e5f909eb323f9db555504a95`  
		Last Modified: Tue, 24 Nov 2026 03:39:43 GMT  
		Size: 48.4 MB (48412261 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:41e80db409d5b905f3c0d8228a2f82637b923bf2af30b11e87cb3b42e5e070d7`  
		Last Modified: Tue, 24 Nov 2026 04:43:36 GMT  
		Size: 23.4 MB (23440379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37ca35192a63d30a2851979d8479b087d232ef681af99374b1305b67aac980ab`  
		Last Modified: Tue, 24 Nov 2026 05:37:43 GMT  
		Size: 1.2 KB (1195 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:18c31385dad3bbee80d87765fcb087fb67bf802f743a7a69cf65c5174e04770e`  
		Last Modified: Tue, 24 Nov 2026 05:37:45 GMT  
		Size: 49.2 MB (49161117 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2a260853ecd99b20198f22999401b324adc30c2c709fccb5ffb0e66ddd2cfa3`  
		Last Modified: Tue, 24 Nov 2026 05:37:43 GMT  
		Size: 226.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e3c8533d2254f270ce12f8cfc1cee4e383c5c889603ef5609bd3f63e0d0ae20f`  
		Last Modified: Tue, 24 Nov 2026 05:37:43 GMT  
		Size: 208.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ba2e10a115c09b58f93c8a414320ca3c961f16b063be7d97eb7ec83126ed4b9`  
		Last Modified: Tue, 24 Nov 2026 05:37:44 GMT  
		Size: 1.3 KB (1279 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:1.13` - unknown; unknown

```console
$ docker pull influxdb@sha256:d3bd30d057f6928bc6ff7b3d8d4446c712702853fb36f9d5ed56b09ca7217cdb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.7 MB (4711103 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:36af51ec5d998e9513142053d3972d6e5f9f82e4ee8197dce7f3f57c77e79b6e`

```dockerfile
```

-	Layers:
	-	`sha256:0603c89c889be926c6151bf194e15e0cc86f936f001468fcbe8a7dde397ff52d`  
		Last Modified: Tue, 24 Nov 2026 05:37:43 GMT  
		Size: 4.7 MB (4694479 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:37ce61261fd26657f52491c32694dfd01ba4285440dac78d36d62c1e84e29c7e`  
		Last Modified: Tue, 24 Nov 2026 05:37:43 GMT  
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
$ docker pull influxdb@sha256:55b1f8e8d75252e6653fa96ff36292222f23f26af3aa42f2cb67db585b589fd7
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `influxdb:1.13-data` - linux; amd64

```console
$ docker pull influxdb@sha256:99156fae2b7ead520c529cabd56599bd59b01985b97d2d9899ca144492ece63b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **126.7 MB (126743143 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4542f3a43d3fb968d76d1f5a7e29b9ab20ab2d4996daf22d6afbf43363f4d9b3`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:39:14 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 05:25:29 GMT
ENV INFLUXDB_VERSION=1.13.2-c1.13.2
# Tue, 24 Nov 2026 05:25:29 GMT
ENV INFLUXDB_PR=
# Tue, 24 Nov 2026 05:25:29 GMT
ENV INFLUXDB_PV=1.13.2-c1.13.2
# Tue, 24 Nov 2026 05:25:29 GMT
RUN curl -fsSLO "https://dl.influxdata.com/enterprise/releases/influxdb-data_${INFLUXDB_PV}_amd64.deb.asc"          -fsSLO "https://dl.influxdata.com/enterprise/releases/influxdb-data_${INFLUXDB_PV}_amd64.deb" &&     gpg --batch --keyserver hkp://keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb-data_${INFLUXDB_PV}_amd64.deb.asc"         "influxdb-data_${INFLUXDB_PV}_amd64.deb" &&     export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         "/influxdb-data_${INFLUXDB_PV}_amd64.deb" &&     rm -r "influxdb-data_${INFLUXDB_PV}_amd64.deb.asc"           "influxdb-data_${INFLUXDB_PV}_amd64.deb"           /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 05:25:29 GMT
COPY influxdb.conf /etc/influxdb/influxdb.conf # buildkit
# Tue, 24 Nov 2026 05:25:29 GMT
EXPOSE map[8086/tcp:{}]
# Tue, 24 Nov 2026 05:25:29 GMT
VOLUME [/var/lib/influxdb]
# Tue, 24 Nov 2026 05:25:29 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 24 Nov 2026 05:25:29 GMT
COPY init-influxdb.sh /init-influxdb.sh # buildkit
# Tue, 24 Nov 2026 05:25:29 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 24 Nov 2026 05:25:29 GMT
CMD ["influxd"]
```

-	Layers:
	-	`sha256:1e6e7ca511b93bafc42241ad75a24d3a61d0ff7191dfcd2337b8c61b142d978b`  
		Last Modified: Tue, 24 Nov 2026 03:39:45 GMT  
		Size: 48.5 MB (48526379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bdae095a5e1967682906bd4de72089b39695c9f840e0639c2cae2c959288ec67`  
		Last Modified: Tue, 24 Nov 2026 04:39:23 GMT  
		Size: 23.9 MB (23873253 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ce765e0ce2b15693aa3eae79613bfe301f109dc7f16163c6c0b102e161d9db3`  
		Last Modified: Tue, 24 Nov 2026 05:25:43 GMT  
		Size: 54.3 MB (54341737 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25136fd0a0c04d48322ed2a1a766f5da061d214489b391cbe16751afbc60f735`  
		Last Modified: Tue, 24 Nov 2026 05:25:42 GMT  
		Size: 243.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:15ec36b1bdb8b872a1806e62fa015b88375f5c3d88fbd710d5dacf696b0fd26b`  
		Last Modified: Tue, 24 Nov 2026 05:25:42 GMT  
		Size: 250.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c5bfb56735b5f84d8845c8dd223469f3e13d7759e3d5e8fed66a065a423d2bed`  
		Last Modified: Tue, 24 Nov 2026 05:25:42 GMT  
		Size: 1.3 KB (1281 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:1.13-data` - unknown; unknown

```console
$ docker pull influxdb@sha256:4ce89a735f1d7b3d3c25cc3ecb228206285d64427e55b11d5b557df2f22614a4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.7 MB (4721392 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0b8bd2cfcc55667702e3a80037742c41d1965aa865ea7a4ceb08d83f9a2d7799`

```dockerfile
```

-	Layers:
	-	`sha256:d754674c82d70f15319f99bd132cc1ca3bab8533a7cd52ee1559d32bc1536213`  
		Last Modified: Tue, 24 Nov 2026 05:25:42 GMT  
		Size: 4.7 MB (4707536 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:26f9d5904d95021053d365f760eb0f4e4ea90b9adeda78b969f1475d1b51a95a`  
		Last Modified: Tue, 24 Nov 2026 05:25:42 GMT  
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
$ docker pull influxdb@sha256:0d886631f863b27ba4adf4bec144efc86e4737b30d2e434d8eb6cf47bf0bb352
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `influxdb:1.13-meta` - linux; amd64

```console
$ docker pull influxdb@sha256:0246dcfacf2378d79b283daaccb6bf64526d910743de51c66ecedcaf632e8296
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **96.1 MB (96142314 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:06552538dae490a58d287f9929eae32dff3b1c394c13c44cbf7688fbb4236527`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd-meta"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:39:14 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 05:25:51 GMT
ENV INFLUXDB_VERSION=1.13.2-c1.13.2
# Tue, 24 Nov 2026 05:25:51 GMT
ENV INFLUXDB_PR=
# Tue, 24 Nov 2026 05:25:51 GMT
ENV INFLUXDB_PV=1.13.2-c1.13.2
# Tue, 24 Nov 2026 05:25:51 GMT
RUN curl -fsSLO "https://dl.influxdata.com/enterprise/releases/influxdb-meta_${INFLUXDB_PV}_amd64.deb.asc"          -fsSLO "https://dl.influxdata.com/enterprise/releases/influxdb-meta_${INFLUXDB_PV}_amd64.deb" &&     gpg --batch --keyserver hkp://keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb-meta_${INFLUXDB_PV}_amd64.deb.asc"         "influxdb-meta_${INFLUXDB_PV}_amd64.deb" &&     export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         "/influxdb-meta_${INFLUXDB_PV}_amd64.deb" &&     rm -r "influxdb-meta_${INFLUXDB_PV}_amd64.deb.asc"           "influxdb-meta_${INFLUXDB_PV}_amd64.deb"           /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 05:25:51 GMT
COPY influxdb-meta.conf /etc/influxdb/influxdb-meta.conf # buildkit
# Tue, 24 Nov 2026 05:25:51 GMT
EXPOSE map[8091/tcp:{}]
# Tue, 24 Nov 2026 05:25:51 GMT
VOLUME [/var/lib/influxdb]
# Tue, 24 Nov 2026 05:25:51 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 24 Nov 2026 05:25:51 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 24 Nov 2026 05:25:51 GMT
CMD ["influxd-meta"]
```

-	Layers:
	-	`sha256:1e6e7ca511b93bafc42241ad75a24d3a61d0ff7191dfcd2337b8c61b142d978b`  
		Last Modified: Tue, 24 Nov 2026 03:39:45 GMT  
		Size: 48.5 MB (48526379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bdae095a5e1967682906bd4de72089b39695c9f840e0639c2cae2c959288ec67`  
		Last Modified: Tue, 24 Nov 2026 04:39:23 GMT  
		Size: 23.9 MB (23873253 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5cc4444de2129f27dc4bfd47b1a07d18366131519114b63e9c2e444298ca34a3`  
		Last Modified: Tue, 24 Nov 2026 05:26:01 GMT  
		Size: 23.7 MB (23742115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:92b364666e1fcca1549a96a3abc8b11b7fde79ef5c7a1fc5d4a7eee56ed6157d`  
		Last Modified: Tue, 24 Nov 2026 05:26:00 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7f109084fdf5aab4313941584d0d324611dde5fa4c63010629b3180ee8f00c75`  
		Last Modified: Tue, 24 Nov 2026 05:26:01 GMT  
		Size: 372.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:1.13-meta` - unknown; unknown

```console
$ docker pull influxdb@sha256:0393905c686cf953ea6c6beaa3a966bb82b536eecff282b281213be4813839d1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.6 MB (4611941 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5f5fb8cbaa7282ac048efa92f159345324af4da24dd96ff8e5c929fa6250e839`

```dockerfile
```

-	Layers:
	-	`sha256:95ccf990e72676d642e9b410ac30c580b43afc2a0617d5d1635728cd734fd25a`  
		Last Modified: Tue, 24 Nov 2026 05:26:01 GMT  
		Size: 4.6 MB (4599576 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:af17277854fcf1a4253cc0321a916be1493e587b52f84b1a6ea67cc340230e51`  
		Last Modified: Tue, 24 Nov 2026 05:26:00 GMT  
		Size: 12.4 KB (12365 bytes)  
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
$ docker pull influxdb@sha256:1af977b298d63558897aeab3533e4f4e4d31dc9755da0b9b625fb3a4e56da332
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `influxdb:1.13.2` - linux; amd64

```console
$ docker pull influxdb@sha256:4990ceea3f8ac321c79f1b1433725f57ef00914e7f9267efc70c13ef7abea338
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **125.7 MB (125651011 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ff0c7c9120373a45818e2f4508484c21cbdf71f23dd76308a2bb9a16da8fd390`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:39:14 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 05:25:20 GMT
RUN addgroup --system --gid 1500 influxdb &&     adduser --system --uid 1500 --ingroup influxdb --home /var/lib/influxdb --shell /bin/false influxdb # buildkit
# Tue, 24 Nov 2026 05:25:26 GMT
ENV INFLUXDB_VERSION=1.13.2
# Tue, 24 Nov 2026 05:25:26 GMT
ENV INFLUXDB_PR=-1
# Tue, 24 Nov 2026 05:25:26 GMT
ENV INFLUXDB_PV=1.13.2-1
# Tue, 24 Nov 2026 05:25:26 GMT
RUN set -x &&     case "$(dpkg --print-architecture)" in         amd64) ARCH=amd64 ;;         arm64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/v${INFLUXDB_VERSION}/influxdb_${INFLUXDB_PV}_${ARCH}.deb.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/v${INFLUXDB_VERSION}/influxdb_${INFLUXDB_PV}_${ARCH}.deb" &&     gpg --batch --keyserver hkp://keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb_${INFLUXDB_PV}_${ARCH}.deb.asc"         "influxdb_${INFLUXDB_PV}_${ARCH}.deb" &&     export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         "/influxdb_${INFLUXDB_PV}_${ARCH}.deb" &&     rm -r "influxdb_${INFLUXDB_PV}_${ARCH}.deb.asc"           "influxdb_${INFLUXDB_PV}_${ARCH}.deb"           /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 05:25:26 GMT
COPY influxdb.conf /etc/influxdb/influxdb.conf # buildkit
# Tue, 24 Nov 2026 05:25:26 GMT
EXPOSE map[8086/tcp:{}]
# Tue, 24 Nov 2026 05:25:26 GMT
VOLUME [/var/lib/influxdb]
# Tue, 24 Nov 2026 05:25:26 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 24 Nov 2026 05:25:26 GMT
COPY init-influxdb.sh /init-influxdb.sh # buildkit
# Tue, 24 Nov 2026 05:25:26 GMT
USER influxdb
# Tue, 24 Nov 2026 05:25:26 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 24 Nov 2026 05:25:26 GMT
CMD ["influxd"]
```

-	Layers:
	-	`sha256:1e6e7ca511b93bafc42241ad75a24d3a61d0ff7191dfcd2337b8c61b142d978b`  
		Last Modified: Tue, 24 Nov 2026 03:39:45 GMT  
		Size: 48.5 MB (48526379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bdae095a5e1967682906bd4de72089b39695c9f840e0639c2cae2c959288ec67`  
		Last Modified: Tue, 24 Nov 2026 04:39:23 GMT  
		Size: 23.9 MB (23873253 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2027e1f02fc742c1938e561e264810fef9ee135f2d697e9401130d69f439b558`  
		Last Modified: Tue, 24 Nov 2026 05:25:39 GMT  
		Size: 1.2 KB (1201 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bc6608338cb358e30088e530abc25d087f349b5b8a289cef82b9c6d01dcfbd7e`  
		Last Modified: Tue, 24 Nov 2026 05:25:41 GMT  
		Size: 53.2 MB (53248461 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c05227c25b7f944b36dcbb8d675e074a87ce059b70e2fb053bdbee31cbefe51e`  
		Last Modified: Tue, 24 Nov 2026 05:25:39 GMT  
		Size: 227.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24a2c5f03f55dad9b157c0b31fecea31b0122f4bc54999eb204f0324ef0d0c64`  
		Last Modified: Tue, 24 Nov 2026 05:25:39 GMT  
		Size: 209.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c71981d54538acdd293c4c39b2946310e3fbc7326eaee5bb8a1a4bb442398b93`  
		Last Modified: Tue, 24 Nov 2026 05:25:40 GMT  
		Size: 1.3 KB (1281 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:1.13.2` - unknown; unknown

```console
$ docker pull influxdb@sha256:a337be49b46e08d712ffb3416f307f2b6eb783f205d25c35c55b2c52aaaf7116
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.7 MB (4712058 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7334b0d43e12d900da02cb013508de2ccecbfa2056572e91db41be9c4c4007f4`

```dockerfile
```

-	Layers:
	-	`sha256:357aeba7911eb9cddb6fd20b65cdd1d6c5767c903f63af5aa536f81daee852ed`  
		Last Modified: Tue, 24 Nov 2026 05:25:39 GMT  
		Size: 4.7 MB (4695529 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:90d025145637294eee70c1b0670762c05f948f73c9939280cc68a59d23512b4e`  
		Last Modified: Tue, 24 Nov 2026 05:25:39 GMT  
		Size: 16.5 KB (16529 bytes)  
		MIME: application/vnd.in-toto+json

### `influxdb:1.13.2` - linux; arm64 variant v8

```console
$ docker pull influxdb@sha256:d33a8c7d214916cf1791ab155c721164f1c35c1aed9c478126719f9dc47c8ad5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **121.0 MB (121016665 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:edf1766d2db45af47f0dc0baca76feefa5cc7a46cdb62036732fb8230a44be59`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:43:24 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 05:37:24 GMT
RUN addgroup --system --gid 1500 influxdb &&     adduser --system --uid 1500 --ingroup influxdb --home /var/lib/influxdb --shell /bin/false influxdb # buildkit
# Tue, 24 Nov 2026 05:37:30 GMT
ENV INFLUXDB_VERSION=1.13.2
# Tue, 24 Nov 2026 05:37:30 GMT
ENV INFLUXDB_PR=-1
# Tue, 24 Nov 2026 05:37:30 GMT
ENV INFLUXDB_PV=1.13.2-1
# Tue, 24 Nov 2026 05:37:30 GMT
RUN set -x &&     case "$(dpkg --print-architecture)" in         amd64) ARCH=amd64 ;;         arm64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/v${INFLUXDB_VERSION}/influxdb_${INFLUXDB_PV}_${ARCH}.deb.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/v${INFLUXDB_VERSION}/influxdb_${INFLUXDB_PV}_${ARCH}.deb" &&     gpg --batch --keyserver hkp://keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb_${INFLUXDB_PV}_${ARCH}.deb.asc"         "influxdb_${INFLUXDB_PV}_${ARCH}.deb" &&     export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         "/influxdb_${INFLUXDB_PV}_${ARCH}.deb" &&     rm -r "influxdb_${INFLUXDB_PV}_${ARCH}.deb.asc"           "influxdb_${INFLUXDB_PV}_${ARCH}.deb"           /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 05:37:30 GMT
COPY influxdb.conf /etc/influxdb/influxdb.conf # buildkit
# Tue, 24 Nov 2026 05:37:30 GMT
EXPOSE map[8086/tcp:{}]
# Tue, 24 Nov 2026 05:37:30 GMT
VOLUME [/var/lib/influxdb]
# Tue, 24 Nov 2026 05:37:30 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 24 Nov 2026 05:37:30 GMT
COPY init-influxdb.sh /init-influxdb.sh # buildkit
# Tue, 24 Nov 2026 05:37:30 GMT
USER influxdb
# Tue, 24 Nov 2026 05:37:30 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 24 Nov 2026 05:37:30 GMT
CMD ["influxd"]
```

-	Layers:
	-	`sha256:5253071eb43403aa847239c81e354ab7f008a222e5f909eb323f9db555504a95`  
		Last Modified: Tue, 24 Nov 2026 03:39:43 GMT  
		Size: 48.4 MB (48412261 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:41e80db409d5b905f3c0d8228a2f82637b923bf2af30b11e87cb3b42e5e070d7`  
		Last Modified: Tue, 24 Nov 2026 04:43:36 GMT  
		Size: 23.4 MB (23440379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37ca35192a63d30a2851979d8479b087d232ef681af99374b1305b67aac980ab`  
		Last Modified: Tue, 24 Nov 2026 05:37:43 GMT  
		Size: 1.2 KB (1195 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:18c31385dad3bbee80d87765fcb087fb67bf802f743a7a69cf65c5174e04770e`  
		Last Modified: Tue, 24 Nov 2026 05:37:45 GMT  
		Size: 49.2 MB (49161117 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2a260853ecd99b20198f22999401b324adc30c2c709fccb5ffb0e66ddd2cfa3`  
		Last Modified: Tue, 24 Nov 2026 05:37:43 GMT  
		Size: 226.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e3c8533d2254f270ce12f8cfc1cee4e383c5c889603ef5609bd3f63e0d0ae20f`  
		Last Modified: Tue, 24 Nov 2026 05:37:43 GMT  
		Size: 208.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ba2e10a115c09b58f93c8a414320ca3c961f16b063be7d97eb7ec83126ed4b9`  
		Last Modified: Tue, 24 Nov 2026 05:37:44 GMT  
		Size: 1.3 KB (1279 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:1.13.2` - unknown; unknown

```console
$ docker pull influxdb@sha256:d3bd30d057f6928bc6ff7b3d8d4446c712702853fb36f9d5ed56b09ca7217cdb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.7 MB (4711103 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:36af51ec5d998e9513142053d3972d6e5f9f82e4ee8197dce7f3f57c77e79b6e`

```dockerfile
```

-	Layers:
	-	`sha256:0603c89c889be926c6151bf194e15e0cc86f936f001468fcbe8a7dde397ff52d`  
		Last Modified: Tue, 24 Nov 2026 05:37:43 GMT  
		Size: 4.7 MB (4694479 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:37ce61261fd26657f52491c32694dfd01ba4285440dac78d36d62c1e84e29c7e`  
		Last Modified: Tue, 24 Nov 2026 05:37:43 GMT  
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
$ docker pull influxdb@sha256:55b1f8e8d75252e6653fa96ff36292222f23f26af3aa42f2cb67db585b589fd7
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `influxdb:1.13.2-data` - linux; amd64

```console
$ docker pull influxdb@sha256:99156fae2b7ead520c529cabd56599bd59b01985b97d2d9899ca144492ece63b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **126.7 MB (126743143 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4542f3a43d3fb968d76d1f5a7e29b9ab20ab2d4996daf22d6afbf43363f4d9b3`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:39:14 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 05:25:29 GMT
ENV INFLUXDB_VERSION=1.13.2-c1.13.2
# Tue, 24 Nov 2026 05:25:29 GMT
ENV INFLUXDB_PR=
# Tue, 24 Nov 2026 05:25:29 GMT
ENV INFLUXDB_PV=1.13.2-c1.13.2
# Tue, 24 Nov 2026 05:25:29 GMT
RUN curl -fsSLO "https://dl.influxdata.com/enterprise/releases/influxdb-data_${INFLUXDB_PV}_amd64.deb.asc"          -fsSLO "https://dl.influxdata.com/enterprise/releases/influxdb-data_${INFLUXDB_PV}_amd64.deb" &&     gpg --batch --keyserver hkp://keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb-data_${INFLUXDB_PV}_amd64.deb.asc"         "influxdb-data_${INFLUXDB_PV}_amd64.deb" &&     export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         "/influxdb-data_${INFLUXDB_PV}_amd64.deb" &&     rm -r "influxdb-data_${INFLUXDB_PV}_amd64.deb.asc"           "influxdb-data_${INFLUXDB_PV}_amd64.deb"           /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 05:25:29 GMT
COPY influxdb.conf /etc/influxdb/influxdb.conf # buildkit
# Tue, 24 Nov 2026 05:25:29 GMT
EXPOSE map[8086/tcp:{}]
# Tue, 24 Nov 2026 05:25:29 GMT
VOLUME [/var/lib/influxdb]
# Tue, 24 Nov 2026 05:25:29 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 24 Nov 2026 05:25:29 GMT
COPY init-influxdb.sh /init-influxdb.sh # buildkit
# Tue, 24 Nov 2026 05:25:29 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 24 Nov 2026 05:25:29 GMT
CMD ["influxd"]
```

-	Layers:
	-	`sha256:1e6e7ca511b93bafc42241ad75a24d3a61d0ff7191dfcd2337b8c61b142d978b`  
		Last Modified: Tue, 24 Nov 2026 03:39:45 GMT  
		Size: 48.5 MB (48526379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bdae095a5e1967682906bd4de72089b39695c9f840e0639c2cae2c959288ec67`  
		Last Modified: Tue, 24 Nov 2026 04:39:23 GMT  
		Size: 23.9 MB (23873253 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ce765e0ce2b15693aa3eae79613bfe301f109dc7f16163c6c0b102e161d9db3`  
		Last Modified: Tue, 24 Nov 2026 05:25:43 GMT  
		Size: 54.3 MB (54341737 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25136fd0a0c04d48322ed2a1a766f5da061d214489b391cbe16751afbc60f735`  
		Last Modified: Tue, 24 Nov 2026 05:25:42 GMT  
		Size: 243.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:15ec36b1bdb8b872a1806e62fa015b88375f5c3d88fbd710d5dacf696b0fd26b`  
		Last Modified: Tue, 24 Nov 2026 05:25:42 GMT  
		Size: 250.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c5bfb56735b5f84d8845c8dd223469f3e13d7759e3d5e8fed66a065a423d2bed`  
		Last Modified: Tue, 24 Nov 2026 05:25:42 GMT  
		Size: 1.3 KB (1281 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:1.13.2-data` - unknown; unknown

```console
$ docker pull influxdb@sha256:4ce89a735f1d7b3d3c25cc3ecb228206285d64427e55b11d5b557df2f22614a4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.7 MB (4721392 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0b8bd2cfcc55667702e3a80037742c41d1965aa865ea7a4ceb08d83f9a2d7799`

```dockerfile
```

-	Layers:
	-	`sha256:d754674c82d70f15319f99bd132cc1ca3bab8533a7cd52ee1559d32bc1536213`  
		Last Modified: Tue, 24 Nov 2026 05:25:42 GMT  
		Size: 4.7 MB (4707536 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:26f9d5904d95021053d365f760eb0f4e4ea90b9adeda78b969f1475d1b51a95a`  
		Last Modified: Tue, 24 Nov 2026 05:25:42 GMT  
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
$ docker pull influxdb@sha256:0d886631f863b27ba4adf4bec144efc86e4737b30d2e434d8eb6cf47bf0bb352
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `influxdb:1.13.2-meta` - linux; amd64

```console
$ docker pull influxdb@sha256:0246dcfacf2378d79b283daaccb6bf64526d910743de51c66ecedcaf632e8296
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **96.1 MB (96142314 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:06552538dae490a58d287f9929eae32dff3b1c394c13c44cbf7688fbb4236527`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd-meta"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:39:14 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 05:25:51 GMT
ENV INFLUXDB_VERSION=1.13.2-c1.13.2
# Tue, 24 Nov 2026 05:25:51 GMT
ENV INFLUXDB_PR=
# Tue, 24 Nov 2026 05:25:51 GMT
ENV INFLUXDB_PV=1.13.2-c1.13.2
# Tue, 24 Nov 2026 05:25:51 GMT
RUN curl -fsSLO "https://dl.influxdata.com/enterprise/releases/influxdb-meta_${INFLUXDB_PV}_amd64.deb.asc"          -fsSLO "https://dl.influxdata.com/enterprise/releases/influxdb-meta_${INFLUXDB_PV}_amd64.deb" &&     gpg --batch --keyserver hkp://keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb-meta_${INFLUXDB_PV}_amd64.deb.asc"         "influxdb-meta_${INFLUXDB_PV}_amd64.deb" &&     export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         "/influxdb-meta_${INFLUXDB_PV}_amd64.deb" &&     rm -r "influxdb-meta_${INFLUXDB_PV}_amd64.deb.asc"           "influxdb-meta_${INFLUXDB_PV}_amd64.deb"           /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 05:25:51 GMT
COPY influxdb-meta.conf /etc/influxdb/influxdb-meta.conf # buildkit
# Tue, 24 Nov 2026 05:25:51 GMT
EXPOSE map[8091/tcp:{}]
# Tue, 24 Nov 2026 05:25:51 GMT
VOLUME [/var/lib/influxdb]
# Tue, 24 Nov 2026 05:25:51 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 24 Nov 2026 05:25:51 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 24 Nov 2026 05:25:51 GMT
CMD ["influxd-meta"]
```

-	Layers:
	-	`sha256:1e6e7ca511b93bafc42241ad75a24d3a61d0ff7191dfcd2337b8c61b142d978b`  
		Last Modified: Tue, 24 Nov 2026 03:39:45 GMT  
		Size: 48.5 MB (48526379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bdae095a5e1967682906bd4de72089b39695c9f840e0639c2cae2c959288ec67`  
		Last Modified: Tue, 24 Nov 2026 04:39:23 GMT  
		Size: 23.9 MB (23873253 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5cc4444de2129f27dc4bfd47b1a07d18366131519114b63e9c2e444298ca34a3`  
		Last Modified: Tue, 24 Nov 2026 05:26:01 GMT  
		Size: 23.7 MB (23742115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:92b364666e1fcca1549a96a3abc8b11b7fde79ef5c7a1fc5d4a7eee56ed6157d`  
		Last Modified: Tue, 24 Nov 2026 05:26:00 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7f109084fdf5aab4313941584d0d324611dde5fa4c63010629b3180ee8f00c75`  
		Last Modified: Tue, 24 Nov 2026 05:26:01 GMT  
		Size: 372.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:1.13.2-meta` - unknown; unknown

```console
$ docker pull influxdb@sha256:0393905c686cf953ea6c6beaa3a966bb82b536eecff282b281213be4813839d1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.6 MB (4611941 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5f5fb8cbaa7282ac048efa92f159345324af4da24dd96ff8e5c929fa6250e839`

```dockerfile
```

-	Layers:
	-	`sha256:95ccf990e72676d642e9b410ac30c580b43afc2a0617d5d1635728cd734fd25a`  
		Last Modified: Tue, 24 Nov 2026 05:26:01 GMT  
		Size: 4.6 MB (4599576 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:af17277854fcf1a4253cc0321a916be1493e587b52f84b1a6ea67cc340230e51`  
		Last Modified: Tue, 24 Nov 2026 05:26:00 GMT  
		Size: 12.4 KB (12365 bytes)  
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
$ docker pull influxdb@sha256:93e3e123c9253a72b57fa67f9bef24ed2705969fee860bbd72623f8750cc87df
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `influxdb:2` - linux; amd64

```console
$ docker pull influxdb@sha256:c7e221886adfc18fd1ef5add0b14048bdcc06384d6ca1a39bca5c2e53f668c2e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **112.8 MB (112789889 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f66f331651156f22621d3d404cf3472a49077b9bf8da1854fc26fceb9a959356`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Tue, 08 Dec 2026 21:04:42 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update -y &&     apt-get install -y --no-install-recommends       ca-certificates       curl       gnupg       util-linux &&     apt-get clean &&     rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 21:04:43 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     curl -fL "https://github.com/TomWright/dasel/releases/download/v3.4.1/dasel_linux_${arch}.gz" | gzip -d > /usr/local/bin/dasel &&     case ${arch} in       amd64) echo '3c947a8dcd88856a32c172081db091c38059394fb57a15fa43871f6d046427e1  /usr/local/bin/dasel' ;;       arm64) echo 'a128c5554c53e6e4af880700adba1d212ce651db208da1592fb1cae0e959cbc6  /usr/local/bin/dasel' ;;     esac | sha256sum -c - &&     chmod +x /usr/local/bin/dasel &&     dasel version # buildkit
# Tue, 08 Dec 2026 21:04:43 GMT
RUN groupadd -r influxdb --gid=1000 &&     useradd -r -g influxdb --uid=1000 --create-home --home-dir=/home/influxdb --shell=/bin/bash influxdb # buildkit
# Tue, 08 Dec 2026 21:04:47 GMT
ENV INFLUXDB_VERSION=2.10.3
# Tue, 08 Dec 2026 21:04:47 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys       24C975CBA61A024EE1B631787C3D57159FC2F927 &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz"          -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc" &&     gpg --batch --verify "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc"                          "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz" &&     tar xzf "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz" &&     cp "influxdb2-${INFLUXDB_VERSION}/influxd" /usr/local/bin/influxd &&     rm -rf "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz"            "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc"            "influxdb2-${INFLUXDB_VERSION}" &&     influxd version # buildkit
# Tue, 08 Dec 2026 21:04:47 GMT
ENV INFLUX_CLI_VERSION=2.9.1
# Tue, 08 Dec 2026 21:04:48 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys       24C975CBA61A024EE1B631787C3D57159FC2F927 &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz"          -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc" &&     gpg --batch --verify "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc"                          "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz" &&     tar xzf "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz" -C /usr/local/bin ./influx &&     rm -rf "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz"            "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc" &&     influx version # buildkit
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
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c4675b794699b865b7c2bea4112373e20693b74bf3cd97ac1ee2ffd58b4af650`  
		Last Modified: Tue, 08 Dec 2026 21:05:01 GMT  
		Size: 9.6 MB (9624781 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:77d624a1b36190f21662d66dcb86377edaa5c37d8efe6e8e608ca5c0ccdb526b`  
		Last Modified: Tue, 08 Dec 2026 21:05:01 GMT  
		Size: 3.8 MB (3822786 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:50b8fe85ddd9965d86a60885bd368c784f79407358b3a551080cd56838617ed2`  
		Last Modified: Tue, 08 Dec 2026 21:05:01 GMT  
		Size: 3.2 KB (3230 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:94a5ce94f7703efc0a396e8f58b86451a9a02f67145c4ca3934ef48d5117176c`  
		Last Modified: Tue, 08 Dec 2026 21:05:03 GMT  
		Size: 57.6 MB (57607020 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd75e75d00cf1c38844d436a63317b789bf9e311017128153c8bebc52481d218`  
		Last Modified: Tue, 08 Dec 2026 21:05:02 GMT  
		Size: 13.5 MB (13476872 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee59b62cfcccce9f8c4063ae0da0f83696ebb9a97d2e175fc2942664afff923c`  
		Last Modified: Tue, 08 Dec 2026 21:05:02 GMT  
		Size: 207.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2dd49db1d4f487ccd7450d78c3cd903fdffd28f32c15f717e8b29756cfcf95b4`  
		Last Modified: Tue, 08 Dec 2026 21:05:02 GMT  
		Size: 233.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98d3501e8b663849488dc69f683150192a53e70600efb1199d2eaaa65c248079`  
		Last Modified: Tue, 08 Dec 2026 21:05:04 GMT  
		Size: 6.8 KB (6800 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:2` - unknown; unknown

```console
$ docker pull influxdb@sha256:f4833498ceff2c1523a112bbf64624b4070db47ee31cf32b01d432997ff68eca
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2996084 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3a6b902973b59e225efdcbbdbeef8c4b7bb2585ae3d0d57e2094a9e14211d8eb`

```dockerfile
```

-	Layers:
	-	`sha256:89a02301148edfee1846094109409b2f460dfc1c62f44649fef8b21dadc0b1f3`  
		Last Modified: Tue, 08 Dec 2026 21:05:01 GMT  
		Size: 3.0 MB (2967460 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:39bca42958b49b3c4f463df543102e27ae618c06189a688c969cf105896f8f59`  
		Last Modified: Tue, 08 Dec 2026 21:05:01 GMT  
		Size: 28.6 KB (28624 bytes)  
		MIME: application/vnd.in-toto+json

### `influxdb:2` - linux; arm64 variant v8

```console
$ docker pull influxdb@sha256:6ea462e059fa3f86fcfe3e43fa7d0f4b00544765bb55a7c7008ccf9a18b8b4c1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **108.1 MB (108119282 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d06c97088944d4358c1875da1258d3b80335677da2f407428e495d8100c28480`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Tue, 08 Dec 2026 21:04:36 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update -y &&     apt-get install -y --no-install-recommends       ca-certificates       curl       gnupg       util-linux &&     apt-get clean &&     rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 21:04:36 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     curl -fL "https://github.com/TomWright/dasel/releases/download/v3.4.1/dasel_linux_${arch}.gz" | gzip -d > /usr/local/bin/dasel &&     case ${arch} in       amd64) echo '3c947a8dcd88856a32c172081db091c38059394fb57a15fa43871f6d046427e1  /usr/local/bin/dasel' ;;       arm64) echo 'a128c5554c53e6e4af880700adba1d212ce651db208da1592fb1cae0e959cbc6  /usr/local/bin/dasel' ;;     esac | sha256sum -c - &&     chmod +x /usr/local/bin/dasel &&     dasel version # buildkit
# Tue, 08 Dec 2026 21:04:36 GMT
RUN groupadd -r influxdb --gid=1000 &&     useradd -r -g influxdb --uid=1000 --create-home --home-dir=/home/influxdb --shell=/bin/bash influxdb # buildkit
# Tue, 08 Dec 2026 21:04:40 GMT
ENV INFLUXDB_VERSION=2.10.3
# Tue, 08 Dec 2026 21:04:40 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys       24C975CBA61A024EE1B631787C3D57159FC2F927 &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz"          -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc" &&     gpg --batch --verify "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc"                          "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz" &&     tar xzf "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz" &&     cp "influxdb2-${INFLUXDB_VERSION}/influxd" /usr/local/bin/influxd &&     rm -rf "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz"            "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc"            "influxdb2-${INFLUXDB_VERSION}" &&     influxd version # buildkit
# Tue, 08 Dec 2026 21:04:40 GMT
ENV INFLUX_CLI_VERSION=2.9.1
# Tue, 08 Dec 2026 21:04:42 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys       24C975CBA61A024EE1B631787C3D57159FC2F927 &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz"          -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc" &&     gpg --batch --verify "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc"                          "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz" &&     tar xzf "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz" -C /usr/local/bin ./influx &&     rm -rf "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz"            "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc" &&     influx version # buildkit
# Tue, 08 Dec 2026 21:04:42 GMT
RUN mkdir /docker-entrypoint-initdb.d &&     mkdir -p /var/lib/influxdb2 &&     chown -R influxdb:influxdb /var/lib/influxdb2 &&     mkdir -p /etc/influxdb2 &&     chown -R influxdb:influxdb /etc/influxdb2 # buildkit
# Tue, 08 Dec 2026 21:04:42 GMT
VOLUME [/var/lib/influxdb2 /etc/influxdb2]
# Tue, 08 Dec 2026 21:04:42 GMT
COPY default-config.yml /etc/defaults/influxdb2/config.yml # buildkit
# Tue, 08 Dec 2026 21:04:42 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 08 Dec 2026 21:04:42 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 08 Dec 2026 21:04:42 GMT
CMD ["influxd"]
# Tue, 08 Dec 2026 21:04:42 GMT
EXPOSE map[8086/tcp:{}]
# Tue, 08 Dec 2026 21:04:42 GMT
ENV INFLUX_CONFIGS_PATH=/etc/influxdb2/influx-configs
# Tue, 08 Dec 2026 21:04:42 GMT
ENV INFLUXD_INIT_PORT=9999
# Tue, 08 Dec 2026 21:04:42 GMT
ENV INFLUXD_INIT_PING_ATTEMPTS=600
# Tue, 08 Dec 2026 21:04:42 GMT
ENV DOCKER_INFLUXDB_INIT_CLI_CONFIG_NAME=default
```

-	Layers:
	-	`sha256:7f1aa0b5c351d0542b2066749ed47608e5873bcdd1fd14f4df6f0a05cac02f8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:09 GMT  
		Size: 28.1 MB (28144305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d7461af8d083e11c9741c694775468b83b954c31dc0a78a10e0d3bc1ee640ce`  
		Last Modified: Tue, 08 Dec 2026 21:04:54 GMT  
		Size: 9.4 MB (9449028 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7815da4638f9827d4eb9a6729d61196b61812545db092dc1b1be984fd7a7c833`  
		Last Modified: Tue, 08 Dec 2026 21:04:54 GMT  
		Size: 3.5 MB (3459166 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4a92d00933020e98b53dcc5ceb1ffcd95ebd56be94eb97283d8a781db3b44d31`  
		Last Modified: Tue, 08 Dec 2026 21:04:54 GMT  
		Size: 3.2 KB (3230 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a51353e2fcb6f82badb2c9fee2013986d672e3e226cd16bdad17aa6536b7a92`  
		Last Modified: Tue, 08 Dec 2026 21:04:56 GMT  
		Size: 54.7 MB (54675406 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67c9ff3f4500a5e566525663f790f569b092a6bcacde6fa7079c44d10b1632bf`  
		Last Modified: Tue, 08 Dec 2026 21:04:55 GMT  
		Size: 12.4 MB (12380905 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5d2e5f431eec3630210ecdc26e5b45075fb3241e5eba3bfb94a1c94a81c38e8a`  
		Last Modified: Tue, 08 Dec 2026 21:04:55 GMT  
		Size: 208.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:65ec5bc90cb6ad51c8165da07e337343695d0f4ce9c81b0ea82523ff4045a666`  
		Last Modified: Tue, 08 Dec 2026 21:04:56 GMT  
		Size: 234.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0ca4d2c590779d17b4e46d7ecbfbc534e85675482afc9301416a91e0c48ddc09`  
		Last Modified: Tue, 08 Dec 2026 21:04:56 GMT  
		Size: 6.8 KB (6800 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:2` - unknown; unknown

```console
$ docker pull influxdb@sha256:29bcb506a54564b07720d6d4e374fcc29d173eb3417f49a9e48b10a7531ecd02
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2995741 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6f312edc3b9c341a3cab8d5fab9d92be670ac039f94574551b85f737fc964d4f`

```dockerfile
```

-	Layers:
	-	`sha256:e54f63f9d01145a6b25044ce04798508f23bf6bb6794e446f5740801f250ef29`  
		Last Modified: Tue, 08 Dec 2026 21:04:54 GMT  
		Size: 3.0 MB (2966938 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0aa916a935bfea3b108dee5820cbbc6c425b5d5152ec721c72badffb8329bfc1`  
		Last Modified: Tue, 08 Dec 2026 21:04:54 GMT  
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
$ docker pull influxdb@sha256:93e3e123c9253a72b57fa67f9bef24ed2705969fee860bbd72623f8750cc87df
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `influxdb:2.10` - linux; amd64

```console
$ docker pull influxdb@sha256:c7e221886adfc18fd1ef5add0b14048bdcc06384d6ca1a39bca5c2e53f668c2e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **112.8 MB (112789889 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f66f331651156f22621d3d404cf3472a49077b9bf8da1854fc26fceb9a959356`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Tue, 08 Dec 2026 21:04:42 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update -y &&     apt-get install -y --no-install-recommends       ca-certificates       curl       gnupg       util-linux &&     apt-get clean &&     rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 21:04:43 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     curl -fL "https://github.com/TomWright/dasel/releases/download/v3.4.1/dasel_linux_${arch}.gz" | gzip -d > /usr/local/bin/dasel &&     case ${arch} in       amd64) echo '3c947a8dcd88856a32c172081db091c38059394fb57a15fa43871f6d046427e1  /usr/local/bin/dasel' ;;       arm64) echo 'a128c5554c53e6e4af880700adba1d212ce651db208da1592fb1cae0e959cbc6  /usr/local/bin/dasel' ;;     esac | sha256sum -c - &&     chmod +x /usr/local/bin/dasel &&     dasel version # buildkit
# Tue, 08 Dec 2026 21:04:43 GMT
RUN groupadd -r influxdb --gid=1000 &&     useradd -r -g influxdb --uid=1000 --create-home --home-dir=/home/influxdb --shell=/bin/bash influxdb # buildkit
# Tue, 08 Dec 2026 21:04:47 GMT
ENV INFLUXDB_VERSION=2.10.3
# Tue, 08 Dec 2026 21:04:47 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys       24C975CBA61A024EE1B631787C3D57159FC2F927 &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz"          -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc" &&     gpg --batch --verify "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc"                          "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz" &&     tar xzf "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz" &&     cp "influxdb2-${INFLUXDB_VERSION}/influxd" /usr/local/bin/influxd &&     rm -rf "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz"            "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc"            "influxdb2-${INFLUXDB_VERSION}" &&     influxd version # buildkit
# Tue, 08 Dec 2026 21:04:47 GMT
ENV INFLUX_CLI_VERSION=2.9.1
# Tue, 08 Dec 2026 21:04:48 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys       24C975CBA61A024EE1B631787C3D57159FC2F927 &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz"          -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc" &&     gpg --batch --verify "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc"                          "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz" &&     tar xzf "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz" -C /usr/local/bin ./influx &&     rm -rf "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz"            "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc" &&     influx version # buildkit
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
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c4675b794699b865b7c2bea4112373e20693b74bf3cd97ac1ee2ffd58b4af650`  
		Last Modified: Tue, 08 Dec 2026 21:05:01 GMT  
		Size: 9.6 MB (9624781 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:77d624a1b36190f21662d66dcb86377edaa5c37d8efe6e8e608ca5c0ccdb526b`  
		Last Modified: Tue, 08 Dec 2026 21:05:01 GMT  
		Size: 3.8 MB (3822786 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:50b8fe85ddd9965d86a60885bd368c784f79407358b3a551080cd56838617ed2`  
		Last Modified: Tue, 08 Dec 2026 21:05:01 GMT  
		Size: 3.2 KB (3230 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:94a5ce94f7703efc0a396e8f58b86451a9a02f67145c4ca3934ef48d5117176c`  
		Last Modified: Tue, 08 Dec 2026 21:05:03 GMT  
		Size: 57.6 MB (57607020 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd75e75d00cf1c38844d436a63317b789bf9e311017128153c8bebc52481d218`  
		Last Modified: Tue, 08 Dec 2026 21:05:02 GMT  
		Size: 13.5 MB (13476872 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee59b62cfcccce9f8c4063ae0da0f83696ebb9a97d2e175fc2942664afff923c`  
		Last Modified: Tue, 08 Dec 2026 21:05:02 GMT  
		Size: 207.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2dd49db1d4f487ccd7450d78c3cd903fdffd28f32c15f717e8b29756cfcf95b4`  
		Last Modified: Tue, 08 Dec 2026 21:05:02 GMT  
		Size: 233.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98d3501e8b663849488dc69f683150192a53e70600efb1199d2eaaa65c248079`  
		Last Modified: Tue, 08 Dec 2026 21:05:04 GMT  
		Size: 6.8 KB (6800 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:2.10` - unknown; unknown

```console
$ docker pull influxdb@sha256:f4833498ceff2c1523a112bbf64624b4070db47ee31cf32b01d432997ff68eca
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2996084 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3a6b902973b59e225efdcbbdbeef8c4b7bb2585ae3d0d57e2094a9e14211d8eb`

```dockerfile
```

-	Layers:
	-	`sha256:89a02301148edfee1846094109409b2f460dfc1c62f44649fef8b21dadc0b1f3`  
		Last Modified: Tue, 08 Dec 2026 21:05:01 GMT  
		Size: 3.0 MB (2967460 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:39bca42958b49b3c4f463df543102e27ae618c06189a688c969cf105896f8f59`  
		Last Modified: Tue, 08 Dec 2026 21:05:01 GMT  
		Size: 28.6 KB (28624 bytes)  
		MIME: application/vnd.in-toto+json

### `influxdb:2.10` - linux; arm64 variant v8

```console
$ docker pull influxdb@sha256:6ea462e059fa3f86fcfe3e43fa7d0f4b00544765bb55a7c7008ccf9a18b8b4c1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **108.1 MB (108119282 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d06c97088944d4358c1875da1258d3b80335677da2f407428e495d8100c28480`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Tue, 08 Dec 2026 21:04:36 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update -y &&     apt-get install -y --no-install-recommends       ca-certificates       curl       gnupg       util-linux &&     apt-get clean &&     rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 21:04:36 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     curl -fL "https://github.com/TomWright/dasel/releases/download/v3.4.1/dasel_linux_${arch}.gz" | gzip -d > /usr/local/bin/dasel &&     case ${arch} in       amd64) echo '3c947a8dcd88856a32c172081db091c38059394fb57a15fa43871f6d046427e1  /usr/local/bin/dasel' ;;       arm64) echo 'a128c5554c53e6e4af880700adba1d212ce651db208da1592fb1cae0e959cbc6  /usr/local/bin/dasel' ;;     esac | sha256sum -c - &&     chmod +x /usr/local/bin/dasel &&     dasel version # buildkit
# Tue, 08 Dec 2026 21:04:36 GMT
RUN groupadd -r influxdb --gid=1000 &&     useradd -r -g influxdb --uid=1000 --create-home --home-dir=/home/influxdb --shell=/bin/bash influxdb # buildkit
# Tue, 08 Dec 2026 21:04:40 GMT
ENV INFLUXDB_VERSION=2.10.3
# Tue, 08 Dec 2026 21:04:40 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys       24C975CBA61A024EE1B631787C3D57159FC2F927 &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz"          -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc" &&     gpg --batch --verify "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc"                          "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz" &&     tar xzf "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz" &&     cp "influxdb2-${INFLUXDB_VERSION}/influxd" /usr/local/bin/influxd &&     rm -rf "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz"            "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc"            "influxdb2-${INFLUXDB_VERSION}" &&     influxd version # buildkit
# Tue, 08 Dec 2026 21:04:40 GMT
ENV INFLUX_CLI_VERSION=2.9.1
# Tue, 08 Dec 2026 21:04:42 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys       24C975CBA61A024EE1B631787C3D57159FC2F927 &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz"          -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc" &&     gpg --batch --verify "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc"                          "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz" &&     tar xzf "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz" -C /usr/local/bin ./influx &&     rm -rf "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz"            "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc" &&     influx version # buildkit
# Tue, 08 Dec 2026 21:04:42 GMT
RUN mkdir /docker-entrypoint-initdb.d &&     mkdir -p /var/lib/influxdb2 &&     chown -R influxdb:influxdb /var/lib/influxdb2 &&     mkdir -p /etc/influxdb2 &&     chown -R influxdb:influxdb /etc/influxdb2 # buildkit
# Tue, 08 Dec 2026 21:04:42 GMT
VOLUME [/var/lib/influxdb2 /etc/influxdb2]
# Tue, 08 Dec 2026 21:04:42 GMT
COPY default-config.yml /etc/defaults/influxdb2/config.yml # buildkit
# Tue, 08 Dec 2026 21:04:42 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 08 Dec 2026 21:04:42 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 08 Dec 2026 21:04:42 GMT
CMD ["influxd"]
# Tue, 08 Dec 2026 21:04:42 GMT
EXPOSE map[8086/tcp:{}]
# Tue, 08 Dec 2026 21:04:42 GMT
ENV INFLUX_CONFIGS_PATH=/etc/influxdb2/influx-configs
# Tue, 08 Dec 2026 21:04:42 GMT
ENV INFLUXD_INIT_PORT=9999
# Tue, 08 Dec 2026 21:04:42 GMT
ENV INFLUXD_INIT_PING_ATTEMPTS=600
# Tue, 08 Dec 2026 21:04:42 GMT
ENV DOCKER_INFLUXDB_INIT_CLI_CONFIG_NAME=default
```

-	Layers:
	-	`sha256:7f1aa0b5c351d0542b2066749ed47608e5873bcdd1fd14f4df6f0a05cac02f8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:09 GMT  
		Size: 28.1 MB (28144305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d7461af8d083e11c9741c694775468b83b954c31dc0a78a10e0d3bc1ee640ce`  
		Last Modified: Tue, 08 Dec 2026 21:04:54 GMT  
		Size: 9.4 MB (9449028 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7815da4638f9827d4eb9a6729d61196b61812545db092dc1b1be984fd7a7c833`  
		Last Modified: Tue, 08 Dec 2026 21:04:54 GMT  
		Size: 3.5 MB (3459166 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4a92d00933020e98b53dcc5ceb1ffcd95ebd56be94eb97283d8a781db3b44d31`  
		Last Modified: Tue, 08 Dec 2026 21:04:54 GMT  
		Size: 3.2 KB (3230 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a51353e2fcb6f82badb2c9fee2013986d672e3e226cd16bdad17aa6536b7a92`  
		Last Modified: Tue, 08 Dec 2026 21:04:56 GMT  
		Size: 54.7 MB (54675406 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67c9ff3f4500a5e566525663f790f569b092a6bcacde6fa7079c44d10b1632bf`  
		Last Modified: Tue, 08 Dec 2026 21:04:55 GMT  
		Size: 12.4 MB (12380905 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5d2e5f431eec3630210ecdc26e5b45075fb3241e5eba3bfb94a1c94a81c38e8a`  
		Last Modified: Tue, 08 Dec 2026 21:04:55 GMT  
		Size: 208.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:65ec5bc90cb6ad51c8165da07e337343695d0f4ce9c81b0ea82523ff4045a666`  
		Last Modified: Tue, 08 Dec 2026 21:04:56 GMT  
		Size: 234.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0ca4d2c590779d17b4e46d7ecbfbc534e85675482afc9301416a91e0c48ddc09`  
		Last Modified: Tue, 08 Dec 2026 21:04:56 GMT  
		Size: 6.8 KB (6800 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:2.10` - unknown; unknown

```console
$ docker pull influxdb@sha256:29bcb506a54564b07720d6d4e374fcc29d173eb3417f49a9e48b10a7531ecd02
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2995741 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6f312edc3b9c341a3cab8d5fab9d92be670ac039f94574551b85f737fc964d4f`

```dockerfile
```

-	Layers:
	-	`sha256:e54f63f9d01145a6b25044ce04798508f23bf6bb6794e446f5740801f250ef29`  
		Last Modified: Tue, 08 Dec 2026 21:04:54 GMT  
		Size: 3.0 MB (2966938 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0aa916a935bfea3b108dee5820cbbc6c425b5d5152ec721c72badffb8329bfc1`  
		Last Modified: Tue, 08 Dec 2026 21:04:54 GMT  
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
$ docker pull influxdb@sha256:93e3e123c9253a72b57fa67f9bef24ed2705969fee860bbd72623f8750cc87df
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `influxdb:2.10.3` - linux; amd64

```console
$ docker pull influxdb@sha256:c7e221886adfc18fd1ef5add0b14048bdcc06384d6ca1a39bca5c2e53f668c2e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **112.8 MB (112789889 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f66f331651156f22621d3d404cf3472a49077b9bf8da1854fc26fceb9a959356`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Tue, 08 Dec 2026 21:04:42 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update -y &&     apt-get install -y --no-install-recommends       ca-certificates       curl       gnupg       util-linux &&     apt-get clean &&     rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 21:04:43 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     curl -fL "https://github.com/TomWright/dasel/releases/download/v3.4.1/dasel_linux_${arch}.gz" | gzip -d > /usr/local/bin/dasel &&     case ${arch} in       amd64) echo '3c947a8dcd88856a32c172081db091c38059394fb57a15fa43871f6d046427e1  /usr/local/bin/dasel' ;;       arm64) echo 'a128c5554c53e6e4af880700adba1d212ce651db208da1592fb1cae0e959cbc6  /usr/local/bin/dasel' ;;     esac | sha256sum -c - &&     chmod +x /usr/local/bin/dasel &&     dasel version # buildkit
# Tue, 08 Dec 2026 21:04:43 GMT
RUN groupadd -r influxdb --gid=1000 &&     useradd -r -g influxdb --uid=1000 --create-home --home-dir=/home/influxdb --shell=/bin/bash influxdb # buildkit
# Tue, 08 Dec 2026 21:04:47 GMT
ENV INFLUXDB_VERSION=2.10.3
# Tue, 08 Dec 2026 21:04:47 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys       24C975CBA61A024EE1B631787C3D57159FC2F927 &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz"          -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc" &&     gpg --batch --verify "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc"                          "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz" &&     tar xzf "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz" &&     cp "influxdb2-${INFLUXDB_VERSION}/influxd" /usr/local/bin/influxd &&     rm -rf "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz"            "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc"            "influxdb2-${INFLUXDB_VERSION}" &&     influxd version # buildkit
# Tue, 08 Dec 2026 21:04:47 GMT
ENV INFLUX_CLI_VERSION=2.9.1
# Tue, 08 Dec 2026 21:04:48 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys       24C975CBA61A024EE1B631787C3D57159FC2F927 &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz"          -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc" &&     gpg --batch --verify "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc"                          "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz" &&     tar xzf "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz" -C /usr/local/bin ./influx &&     rm -rf "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz"            "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc" &&     influx version # buildkit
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
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c4675b794699b865b7c2bea4112373e20693b74bf3cd97ac1ee2ffd58b4af650`  
		Last Modified: Tue, 08 Dec 2026 21:05:01 GMT  
		Size: 9.6 MB (9624781 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:77d624a1b36190f21662d66dcb86377edaa5c37d8efe6e8e608ca5c0ccdb526b`  
		Last Modified: Tue, 08 Dec 2026 21:05:01 GMT  
		Size: 3.8 MB (3822786 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:50b8fe85ddd9965d86a60885bd368c784f79407358b3a551080cd56838617ed2`  
		Last Modified: Tue, 08 Dec 2026 21:05:01 GMT  
		Size: 3.2 KB (3230 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:94a5ce94f7703efc0a396e8f58b86451a9a02f67145c4ca3934ef48d5117176c`  
		Last Modified: Tue, 08 Dec 2026 21:05:03 GMT  
		Size: 57.6 MB (57607020 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd75e75d00cf1c38844d436a63317b789bf9e311017128153c8bebc52481d218`  
		Last Modified: Tue, 08 Dec 2026 21:05:02 GMT  
		Size: 13.5 MB (13476872 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee59b62cfcccce9f8c4063ae0da0f83696ebb9a97d2e175fc2942664afff923c`  
		Last Modified: Tue, 08 Dec 2026 21:05:02 GMT  
		Size: 207.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2dd49db1d4f487ccd7450d78c3cd903fdffd28f32c15f717e8b29756cfcf95b4`  
		Last Modified: Tue, 08 Dec 2026 21:05:02 GMT  
		Size: 233.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98d3501e8b663849488dc69f683150192a53e70600efb1199d2eaaa65c248079`  
		Last Modified: Tue, 08 Dec 2026 21:05:04 GMT  
		Size: 6.8 KB (6800 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:2.10.3` - unknown; unknown

```console
$ docker pull influxdb@sha256:f4833498ceff2c1523a112bbf64624b4070db47ee31cf32b01d432997ff68eca
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2996084 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3a6b902973b59e225efdcbbdbeef8c4b7bb2585ae3d0d57e2094a9e14211d8eb`

```dockerfile
```

-	Layers:
	-	`sha256:89a02301148edfee1846094109409b2f460dfc1c62f44649fef8b21dadc0b1f3`  
		Last Modified: Tue, 08 Dec 2026 21:05:01 GMT  
		Size: 3.0 MB (2967460 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:39bca42958b49b3c4f463df543102e27ae618c06189a688c969cf105896f8f59`  
		Last Modified: Tue, 08 Dec 2026 21:05:01 GMT  
		Size: 28.6 KB (28624 bytes)  
		MIME: application/vnd.in-toto+json

### `influxdb:2.10.3` - linux; arm64 variant v8

```console
$ docker pull influxdb@sha256:6ea462e059fa3f86fcfe3e43fa7d0f4b00544765bb55a7c7008ccf9a18b8b4c1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **108.1 MB (108119282 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d06c97088944d4358c1875da1258d3b80335677da2f407428e495d8100c28480`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Tue, 08 Dec 2026 21:04:36 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update -y &&     apt-get install -y --no-install-recommends       ca-certificates       curl       gnupg       util-linux &&     apt-get clean &&     rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 21:04:36 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     curl -fL "https://github.com/TomWright/dasel/releases/download/v3.4.1/dasel_linux_${arch}.gz" | gzip -d > /usr/local/bin/dasel &&     case ${arch} in       amd64) echo '3c947a8dcd88856a32c172081db091c38059394fb57a15fa43871f6d046427e1  /usr/local/bin/dasel' ;;       arm64) echo 'a128c5554c53e6e4af880700adba1d212ce651db208da1592fb1cae0e959cbc6  /usr/local/bin/dasel' ;;     esac | sha256sum -c - &&     chmod +x /usr/local/bin/dasel &&     dasel version # buildkit
# Tue, 08 Dec 2026 21:04:36 GMT
RUN groupadd -r influxdb --gid=1000 &&     useradd -r -g influxdb --uid=1000 --create-home --home-dir=/home/influxdb --shell=/bin/bash influxdb # buildkit
# Tue, 08 Dec 2026 21:04:40 GMT
ENV INFLUXDB_VERSION=2.10.3
# Tue, 08 Dec 2026 21:04:40 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys       24C975CBA61A024EE1B631787C3D57159FC2F927 &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz"          -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc" &&     gpg --batch --verify "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc"                          "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz" &&     tar xzf "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz" &&     cp "influxdb2-${INFLUXDB_VERSION}/influxd" /usr/local/bin/influxd &&     rm -rf "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz"            "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc"            "influxdb2-${INFLUXDB_VERSION}" &&     influxd version # buildkit
# Tue, 08 Dec 2026 21:04:40 GMT
ENV INFLUX_CLI_VERSION=2.9.1
# Tue, 08 Dec 2026 21:04:42 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys       24C975CBA61A024EE1B631787C3D57159FC2F927 &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz"          -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc" &&     gpg --batch --verify "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc"                          "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz" &&     tar xzf "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz" -C /usr/local/bin ./influx &&     rm -rf "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz"            "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc" &&     influx version # buildkit
# Tue, 08 Dec 2026 21:04:42 GMT
RUN mkdir /docker-entrypoint-initdb.d &&     mkdir -p /var/lib/influxdb2 &&     chown -R influxdb:influxdb /var/lib/influxdb2 &&     mkdir -p /etc/influxdb2 &&     chown -R influxdb:influxdb /etc/influxdb2 # buildkit
# Tue, 08 Dec 2026 21:04:42 GMT
VOLUME [/var/lib/influxdb2 /etc/influxdb2]
# Tue, 08 Dec 2026 21:04:42 GMT
COPY default-config.yml /etc/defaults/influxdb2/config.yml # buildkit
# Tue, 08 Dec 2026 21:04:42 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 08 Dec 2026 21:04:42 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 08 Dec 2026 21:04:42 GMT
CMD ["influxd"]
# Tue, 08 Dec 2026 21:04:42 GMT
EXPOSE map[8086/tcp:{}]
# Tue, 08 Dec 2026 21:04:42 GMT
ENV INFLUX_CONFIGS_PATH=/etc/influxdb2/influx-configs
# Tue, 08 Dec 2026 21:04:42 GMT
ENV INFLUXD_INIT_PORT=9999
# Tue, 08 Dec 2026 21:04:42 GMT
ENV INFLUXD_INIT_PING_ATTEMPTS=600
# Tue, 08 Dec 2026 21:04:42 GMT
ENV DOCKER_INFLUXDB_INIT_CLI_CONFIG_NAME=default
```

-	Layers:
	-	`sha256:7f1aa0b5c351d0542b2066749ed47608e5873bcdd1fd14f4df6f0a05cac02f8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:09 GMT  
		Size: 28.1 MB (28144305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d7461af8d083e11c9741c694775468b83b954c31dc0a78a10e0d3bc1ee640ce`  
		Last Modified: Tue, 08 Dec 2026 21:04:54 GMT  
		Size: 9.4 MB (9449028 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7815da4638f9827d4eb9a6729d61196b61812545db092dc1b1be984fd7a7c833`  
		Last Modified: Tue, 08 Dec 2026 21:04:54 GMT  
		Size: 3.5 MB (3459166 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4a92d00933020e98b53dcc5ceb1ffcd95ebd56be94eb97283d8a781db3b44d31`  
		Last Modified: Tue, 08 Dec 2026 21:04:54 GMT  
		Size: 3.2 KB (3230 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a51353e2fcb6f82badb2c9fee2013986d672e3e226cd16bdad17aa6536b7a92`  
		Last Modified: Tue, 08 Dec 2026 21:04:56 GMT  
		Size: 54.7 MB (54675406 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67c9ff3f4500a5e566525663f790f569b092a6bcacde6fa7079c44d10b1632bf`  
		Last Modified: Tue, 08 Dec 2026 21:04:55 GMT  
		Size: 12.4 MB (12380905 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5d2e5f431eec3630210ecdc26e5b45075fb3241e5eba3bfb94a1c94a81c38e8a`  
		Last Modified: Tue, 08 Dec 2026 21:04:55 GMT  
		Size: 208.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:65ec5bc90cb6ad51c8165da07e337343695d0f4ce9c81b0ea82523ff4045a666`  
		Last Modified: Tue, 08 Dec 2026 21:04:56 GMT  
		Size: 234.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0ca4d2c590779d17b4e46d7ecbfbc534e85675482afc9301416a91e0c48ddc09`  
		Last Modified: Tue, 08 Dec 2026 21:04:56 GMT  
		Size: 6.8 KB (6800 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:2.10.3` - unknown; unknown

```console
$ docker pull influxdb@sha256:29bcb506a54564b07720d6d4e374fcc29d173eb3417f49a9e48b10a7531ecd02
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2995741 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6f312edc3b9c341a3cab8d5fab9d92be670ac039f94574551b85f737fc964d4f`

```dockerfile
```

-	Layers:
	-	`sha256:e54f63f9d01145a6b25044ce04798508f23bf6bb6794e446f5740801f250ef29`  
		Last Modified: Tue, 08 Dec 2026 21:04:54 GMT  
		Size: 3.0 MB (2966938 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0aa916a935bfea3b108dee5820cbbc6c425b5d5152ec721c72badffb8329bfc1`  
		Last Modified: Tue, 08 Dec 2026 21:04:54 GMT  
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
$ docker pull influxdb@sha256:6682b6e798b7a5ca8688af3bba576f136f21d022a0796c59a723fc98879f14fd
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `influxdb:2.9` - linux; amd64

```console
$ docker pull influxdb@sha256:0d6550f0f7630daec12870f00568d27e6a08e1f27905383667ed67751a685995
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **110.6 MB (110638424 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bbd2f7d80a9cef6787753f439a0ceb54dc0c2f8c94ccdecad44ae00e272d14fb`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:40:04 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update -y &&     apt-get install -y --no-install-recommends       ca-certificates       curl       gnupg       util-linux &&     apt-get clean &&     rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 04:40:04 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     curl -fL "https://github.com/TomWright/dasel/releases/download/v3.4.1/dasel_linux_${arch}.gz" | gzip -d > /usr/local/bin/dasel &&     case ${arch} in       amd64) echo '3c947a8dcd88856a32c172081db091c38059394fb57a15fa43871f6d046427e1  /usr/local/bin/dasel' ;;       arm64) echo 'a128c5554c53e6e4af880700adba1d212ce651db208da1592fb1cae0e959cbc6  /usr/local/bin/dasel' ;;     esac | sha256sum -c - &&     chmod +x /usr/local/bin/dasel &&     dasel version # buildkit
# Tue, 24 Nov 2026 04:40:04 GMT
RUN groupadd -r influxdb --gid=1000 &&     useradd -r -g influxdb --uid=1000 --create-home --home-dir=/home/influxdb --shell=/bin/bash influxdb # buildkit
# Tue, 24 Nov 2026 04:40:10 GMT
ENV INFLUXDB_VERSION=2.9.1
# Tue, 24 Nov 2026 04:40:10 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys       24C975CBA61A024EE1B631787C3D57159FC2F927 &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz"          -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc" &&     gpg --batch --verify "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc"                          "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz" &&     tar xzf "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz" &&     cp "influxdb2-${INFLUXDB_VERSION}/influxd" /usr/local/bin/influxd &&     rm -rf "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz"            "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc"            "influxdb2-${INFLUXDB_VERSION}" &&     influxd version # buildkit
# Tue, 24 Nov 2026 04:40:10 GMT
ENV INFLUX_CLI_VERSION=2.8.0
# Tue, 24 Nov 2026 04:40:11 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys       24C975CBA61A024EE1B631787C3D57159FC2F927 &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz"          -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc" &&     gpg --batch --verify "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc"                          "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz" &&     tar xzf "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz" -C /usr/local/bin ./influx &&     rm -rf "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz"            "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc" &&     influx version # buildkit
# Tue, 24 Nov 2026 04:40:11 GMT
RUN mkdir /docker-entrypoint-initdb.d &&     mkdir -p /var/lib/influxdb2 &&     chown -R influxdb:influxdb /var/lib/influxdb2 &&     mkdir -p /etc/influxdb2 &&     chown -R influxdb:influxdb /etc/influxdb2 # buildkit
# Tue, 24 Nov 2026 04:40:11 GMT
VOLUME [/var/lib/influxdb2 /etc/influxdb2]
# Tue, 24 Nov 2026 04:40:11 GMT
COPY default-config.yml /etc/defaults/influxdb2/config.yml # buildkit
# Tue, 24 Nov 2026 04:40:12 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 24 Nov 2026 04:40:12 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 24 Nov 2026 04:40:12 GMT
CMD ["influxd"]
# Tue, 24 Nov 2026 04:40:12 GMT
EXPOSE map[8086/tcp:{}]
# Tue, 24 Nov 2026 04:40:12 GMT
ENV INFLUX_CONFIGS_PATH=/etc/influxdb2/influx-configs
# Tue, 24 Nov 2026 04:40:12 GMT
ENV INFLUXD_INIT_PORT=9999
# Tue, 24 Nov 2026 04:40:12 GMT
ENV INFLUXD_INIT_PING_ATTEMPTS=600
# Tue, 24 Nov 2026 04:40:12 GMT
ENV DOCKER_INFLUXDB_INIT_CLI_CONFIG_NAME=default
```

-	Layers:
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:da461dbf7c59fee0ada131e3baa1214f0b4ffc85a089cfbe5d7ee75536a7db0e`  
		Last Modified: Tue, 24 Nov 2026 04:40:24 GMT  
		Size: 9.6 MB (9624791 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:071b59773b8f0ce9ad9dc7adb8582d8e6f51de22dce519882ca419e9bb994c95`  
		Last Modified: Tue, 24 Nov 2026 04:40:23 GMT  
		Size: 3.8 MB (3822780 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f108fddef55bd3329a0f1b5be71371921ab44e00771882f544fc987a4f09df8c`  
		Last Modified: Tue, 24 Nov 2026 04:40:23 GMT  
		Size: 3.2 KB (3229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ac34640c049b65292b497fb127776e39e4436ecf6f38be863d603673eda6f9e1`  
		Last Modified: Tue, 24 Nov 2026 04:40:25 GMT  
		Size: 56.5 MB (56510615 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:601317b3ab2d6ff123028679c6f488d2ec44595fa1293d0dde44761c0c6e4757`  
		Last Modified: Tue, 24 Nov 2026 04:40:25 GMT  
		Size: 12.4 MB (12421818 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c70ddeef76e7e9325327ead7c4a9ea8aea213ca2373a60f007b3e4692b93e757`  
		Last Modified: Tue, 24 Nov 2026 04:40:25 GMT  
		Size: 208.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24587b692b99c0859a305970d01e7ae78c45020239ec40a17308580cf967ded8`  
		Last Modified: Tue, 24 Nov 2026 04:40:25 GMT  
		Size: 233.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3646512d98088a461a602643b3aa53eb363f1a2a25c9dc69659745e92a67a7ac`  
		Last Modified: Tue, 24 Nov 2026 04:40:26 GMT  
		Size: 6.8 KB (6790 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:2.9` - unknown; unknown

```console
$ docker pull influxdb@sha256:917c7f6cd55e0417a1c847c7ff82c5261c7901e2513efa4e742219e7cdf28363
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2990963 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:95c115929bdb48ac7f4962ace38063009e9400d77d83386a619812d205bd534e`

```dockerfile
```

-	Layers:
	-	`sha256:bbcb9e580a50e02e01d69fda432931cf3f38098f0d87e67d0d4c4c1dff5b3d21`  
		Last Modified: Tue, 24 Nov 2026 04:40:23 GMT  
		Size: 3.0 MB (2962943 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7a01c94601d01c519f1f4df4557cb365b4a010df11f8f2f024eb72c677e28238`  
		Last Modified: Tue, 24 Nov 2026 04:40:23 GMT  
		Size: 28.0 KB (28020 bytes)  
		MIME: application/vnd.in-toto+json

### `influxdb:2.9` - linux; arm64 variant v8

```console
$ docker pull influxdb@sha256:8173dda938b71e8bad1906d60e4621bf1615ea92b7b2aaabe62096e2b6bcc581
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **106.2 MB (106180033 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cc08290e6cdcde4ae83cc0e11c4bf87c272fb8af53bfc9091c85c1f25dce84e6`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:44:42 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update -y &&     apt-get install -y --no-install-recommends       ca-certificates       curl       gnupg       util-linux &&     apt-get clean &&     rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 04:44:42 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     curl -fL "https://github.com/TomWright/dasel/releases/download/v3.4.1/dasel_linux_${arch}.gz" | gzip -d > /usr/local/bin/dasel &&     case ${arch} in       amd64) echo '3c947a8dcd88856a32c172081db091c38059394fb57a15fa43871f6d046427e1  /usr/local/bin/dasel' ;;       arm64) echo 'a128c5554c53e6e4af880700adba1d212ce651db208da1592fb1cae0e959cbc6  /usr/local/bin/dasel' ;;     esac | sha256sum -c - &&     chmod +x /usr/local/bin/dasel &&     dasel version # buildkit
# Tue, 24 Nov 2026 04:44:43 GMT
RUN groupadd -r influxdb --gid=1000 &&     useradd -r -g influxdb --uid=1000 --create-home --home-dir=/home/influxdb --shell=/bin/bash influxdb # buildkit
# Tue, 24 Nov 2026 04:44:46 GMT
ENV INFLUXDB_VERSION=2.9.1
# Tue, 24 Nov 2026 04:44:46 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys       24C975CBA61A024EE1B631787C3D57159FC2F927 &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz"          -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc" &&     gpg --batch --verify "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc"                          "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz" &&     tar xzf "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz" &&     cp "influxdb2-${INFLUXDB_VERSION}/influxd" /usr/local/bin/influxd &&     rm -rf "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz"            "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc"            "influxdb2-${INFLUXDB_VERSION}" &&     influxd version # buildkit
# Tue, 24 Nov 2026 04:44:46 GMT
ENV INFLUX_CLI_VERSION=2.8.0
# Tue, 24 Nov 2026 04:44:48 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys       24C975CBA61A024EE1B631787C3D57159FC2F927 &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz"          -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc" &&     gpg --batch --verify "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc"                          "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz" &&     tar xzf "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz" -C /usr/local/bin ./influx &&     rm -rf "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz"            "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc" &&     influx version # buildkit
# Tue, 24 Nov 2026 04:44:48 GMT
RUN mkdir /docker-entrypoint-initdb.d &&     mkdir -p /var/lib/influxdb2 &&     chown -R influxdb:influxdb /var/lib/influxdb2 &&     mkdir -p /etc/influxdb2 &&     chown -R influxdb:influxdb /etc/influxdb2 # buildkit
# Tue, 24 Nov 2026 04:44:48 GMT
VOLUME [/var/lib/influxdb2 /etc/influxdb2]
# Tue, 24 Nov 2026 04:44:48 GMT
COPY default-config.yml /etc/defaults/influxdb2/config.yml # buildkit
# Tue, 24 Nov 2026 04:44:48 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 24 Nov 2026 04:44:48 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 24 Nov 2026 04:44:48 GMT
CMD ["influxd"]
# Tue, 24 Nov 2026 04:44:48 GMT
EXPOSE map[8086/tcp:{}]
# Tue, 24 Nov 2026 04:44:48 GMT
ENV INFLUX_CONFIGS_PATH=/etc/influxdb2/influx-configs
# Tue, 24 Nov 2026 04:44:48 GMT
ENV INFLUXD_INIT_PORT=9999
# Tue, 24 Nov 2026 04:44:48 GMT
ENV INFLUXD_INIT_PING_ATTEMPTS=600
# Tue, 24 Nov 2026 04:44:48 GMT
ENV DOCKER_INFLUXDB_INIT_CLI_CONFIG_NAME=default
```

-	Layers:
	-	`sha256:7f1aa0b5c351d0542b2066749ed47608e5873bcdd1fd14f4df6f0a05cac02f8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:09 GMT  
		Size: 28.1 MB (28144305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:05d6e2542edb86401762f995e093f83a98113c68f769cb6ef51a4782ffd6524b`  
		Last Modified: Tue, 24 Nov 2026 04:45:00 GMT  
		Size: 9.4 MB (9449009 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0017a1fb79783beda9bf2531ca06e089619bbcdf5d7feb8d972a39083c30f9a4`  
		Last Modified: Tue, 24 Nov 2026 04:44:59 GMT  
		Size: 3.5 MB (3459165 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:83250df4d94cced7b52c0929ac704ad692375df9958a2b0c35bcbd014b170a80`  
		Last Modified: Tue, 24 Nov 2026 04:44:59 GMT  
		Size: 3.2 KB (3233 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e37968653e160d674691e2ec3ee6fcdde019ab58815439755db61b6939015797`  
		Last Modified: Tue, 24 Nov 2026 04:45:01 GMT  
		Size: 53.6 MB (53636797 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5df9845acb74aee221bd88ce244b6c10ef1ff5ad3458ee700e7fc66781ef742e`  
		Last Modified: Tue, 24 Nov 2026 04:45:01 GMT  
		Size: 11.5 MB (11480293 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e7a1b008c43e5313571113d93d4d94ed771a146822bebf223ad1a1c62657b63`  
		Last Modified: Tue, 24 Nov 2026 04:45:01 GMT  
		Size: 207.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba378b34275c6da5606e59aa80e77d7389c90d57ade9e37a7b2474ce72b63245`  
		Last Modified: Tue, 24 Nov 2026 04:45:01 GMT  
		Size: 233.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bb741d8db16717fb842d7aafec186557b6dc55a1d8debf437c33308990d99af2`  
		Last Modified: Tue, 24 Nov 2026 04:45:02 GMT  
		Size: 6.8 KB (6791 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:2.9` - unknown; unknown

```console
$ docker pull influxdb@sha256:b776b6422cb7a22d52eb84577d952d8c0078ee404b99972a7463fa8cfcd9901f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2990572 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7561c207111f090ea67a5369aee99a0922149884ec1b863048bda8cad54eab97`

```dockerfile
```

-	Layers:
	-	`sha256:9b9b7e5315c14af42ae044cf3202571f3690ff9e9e4439ae0eb05881f8c4560f`  
		Last Modified: Tue, 24 Nov 2026 04:44:59 GMT  
		Size: 3.0 MB (2962397 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b0fb2e94b19a255e3956d120a4995fb6ce6e5d52f6d56e92e4ec9a0751c4f935`  
		Last Modified: Tue, 24 Nov 2026 04:44:59 GMT  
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
$ docker pull influxdb@sha256:6682b6e798b7a5ca8688af3bba576f136f21d022a0796c59a723fc98879f14fd
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `influxdb:2.9.1` - linux; amd64

```console
$ docker pull influxdb@sha256:0d6550f0f7630daec12870f00568d27e6a08e1f27905383667ed67751a685995
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **110.6 MB (110638424 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bbd2f7d80a9cef6787753f439a0ceb54dc0c2f8c94ccdecad44ae00e272d14fb`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:40:04 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update -y &&     apt-get install -y --no-install-recommends       ca-certificates       curl       gnupg       util-linux &&     apt-get clean &&     rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 04:40:04 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     curl -fL "https://github.com/TomWright/dasel/releases/download/v3.4.1/dasel_linux_${arch}.gz" | gzip -d > /usr/local/bin/dasel &&     case ${arch} in       amd64) echo '3c947a8dcd88856a32c172081db091c38059394fb57a15fa43871f6d046427e1  /usr/local/bin/dasel' ;;       arm64) echo 'a128c5554c53e6e4af880700adba1d212ce651db208da1592fb1cae0e959cbc6  /usr/local/bin/dasel' ;;     esac | sha256sum -c - &&     chmod +x /usr/local/bin/dasel &&     dasel version # buildkit
# Tue, 24 Nov 2026 04:40:04 GMT
RUN groupadd -r influxdb --gid=1000 &&     useradd -r -g influxdb --uid=1000 --create-home --home-dir=/home/influxdb --shell=/bin/bash influxdb # buildkit
# Tue, 24 Nov 2026 04:40:10 GMT
ENV INFLUXDB_VERSION=2.9.1
# Tue, 24 Nov 2026 04:40:10 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys       24C975CBA61A024EE1B631787C3D57159FC2F927 &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz"          -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc" &&     gpg --batch --verify "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc"                          "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz" &&     tar xzf "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz" &&     cp "influxdb2-${INFLUXDB_VERSION}/influxd" /usr/local/bin/influxd &&     rm -rf "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz"            "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc"            "influxdb2-${INFLUXDB_VERSION}" &&     influxd version # buildkit
# Tue, 24 Nov 2026 04:40:10 GMT
ENV INFLUX_CLI_VERSION=2.8.0
# Tue, 24 Nov 2026 04:40:11 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys       24C975CBA61A024EE1B631787C3D57159FC2F927 &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz"          -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc" &&     gpg --batch --verify "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc"                          "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz" &&     tar xzf "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz" -C /usr/local/bin ./influx &&     rm -rf "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz"            "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc" &&     influx version # buildkit
# Tue, 24 Nov 2026 04:40:11 GMT
RUN mkdir /docker-entrypoint-initdb.d &&     mkdir -p /var/lib/influxdb2 &&     chown -R influxdb:influxdb /var/lib/influxdb2 &&     mkdir -p /etc/influxdb2 &&     chown -R influxdb:influxdb /etc/influxdb2 # buildkit
# Tue, 24 Nov 2026 04:40:11 GMT
VOLUME [/var/lib/influxdb2 /etc/influxdb2]
# Tue, 24 Nov 2026 04:40:11 GMT
COPY default-config.yml /etc/defaults/influxdb2/config.yml # buildkit
# Tue, 24 Nov 2026 04:40:12 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 24 Nov 2026 04:40:12 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 24 Nov 2026 04:40:12 GMT
CMD ["influxd"]
# Tue, 24 Nov 2026 04:40:12 GMT
EXPOSE map[8086/tcp:{}]
# Tue, 24 Nov 2026 04:40:12 GMT
ENV INFLUX_CONFIGS_PATH=/etc/influxdb2/influx-configs
# Tue, 24 Nov 2026 04:40:12 GMT
ENV INFLUXD_INIT_PORT=9999
# Tue, 24 Nov 2026 04:40:12 GMT
ENV INFLUXD_INIT_PING_ATTEMPTS=600
# Tue, 24 Nov 2026 04:40:12 GMT
ENV DOCKER_INFLUXDB_INIT_CLI_CONFIG_NAME=default
```

-	Layers:
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:da461dbf7c59fee0ada131e3baa1214f0b4ffc85a089cfbe5d7ee75536a7db0e`  
		Last Modified: Tue, 24 Nov 2026 04:40:24 GMT  
		Size: 9.6 MB (9624791 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:071b59773b8f0ce9ad9dc7adb8582d8e6f51de22dce519882ca419e9bb994c95`  
		Last Modified: Tue, 24 Nov 2026 04:40:23 GMT  
		Size: 3.8 MB (3822780 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f108fddef55bd3329a0f1b5be71371921ab44e00771882f544fc987a4f09df8c`  
		Last Modified: Tue, 24 Nov 2026 04:40:23 GMT  
		Size: 3.2 KB (3229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ac34640c049b65292b497fb127776e39e4436ecf6f38be863d603673eda6f9e1`  
		Last Modified: Tue, 24 Nov 2026 04:40:25 GMT  
		Size: 56.5 MB (56510615 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:601317b3ab2d6ff123028679c6f488d2ec44595fa1293d0dde44761c0c6e4757`  
		Last Modified: Tue, 24 Nov 2026 04:40:25 GMT  
		Size: 12.4 MB (12421818 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c70ddeef76e7e9325327ead7c4a9ea8aea213ca2373a60f007b3e4692b93e757`  
		Last Modified: Tue, 24 Nov 2026 04:40:25 GMT  
		Size: 208.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24587b692b99c0859a305970d01e7ae78c45020239ec40a17308580cf967ded8`  
		Last Modified: Tue, 24 Nov 2026 04:40:25 GMT  
		Size: 233.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3646512d98088a461a602643b3aa53eb363f1a2a25c9dc69659745e92a67a7ac`  
		Last Modified: Tue, 24 Nov 2026 04:40:26 GMT  
		Size: 6.8 KB (6790 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:2.9.1` - unknown; unknown

```console
$ docker pull influxdb@sha256:917c7f6cd55e0417a1c847c7ff82c5261c7901e2513efa4e742219e7cdf28363
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2990963 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:95c115929bdb48ac7f4962ace38063009e9400d77d83386a619812d205bd534e`

```dockerfile
```

-	Layers:
	-	`sha256:bbcb9e580a50e02e01d69fda432931cf3f38098f0d87e67d0d4c4c1dff5b3d21`  
		Last Modified: Tue, 24 Nov 2026 04:40:23 GMT  
		Size: 3.0 MB (2962943 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7a01c94601d01c519f1f4df4557cb365b4a010df11f8f2f024eb72c677e28238`  
		Last Modified: Tue, 24 Nov 2026 04:40:23 GMT  
		Size: 28.0 KB (28020 bytes)  
		MIME: application/vnd.in-toto+json

### `influxdb:2.9.1` - linux; arm64 variant v8

```console
$ docker pull influxdb@sha256:8173dda938b71e8bad1906d60e4621bf1615ea92b7b2aaabe62096e2b6bcc581
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **106.2 MB (106180033 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cc08290e6cdcde4ae83cc0e11c4bf87c272fb8af53bfc9091c85c1f25dce84e6`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:44:42 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update -y &&     apt-get install -y --no-install-recommends       ca-certificates       curl       gnupg       util-linux &&     apt-get clean &&     rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 04:44:42 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     curl -fL "https://github.com/TomWright/dasel/releases/download/v3.4.1/dasel_linux_${arch}.gz" | gzip -d > /usr/local/bin/dasel &&     case ${arch} in       amd64) echo '3c947a8dcd88856a32c172081db091c38059394fb57a15fa43871f6d046427e1  /usr/local/bin/dasel' ;;       arm64) echo 'a128c5554c53e6e4af880700adba1d212ce651db208da1592fb1cae0e959cbc6  /usr/local/bin/dasel' ;;     esac | sha256sum -c - &&     chmod +x /usr/local/bin/dasel &&     dasel version # buildkit
# Tue, 24 Nov 2026 04:44:43 GMT
RUN groupadd -r influxdb --gid=1000 &&     useradd -r -g influxdb --uid=1000 --create-home --home-dir=/home/influxdb --shell=/bin/bash influxdb # buildkit
# Tue, 24 Nov 2026 04:44:46 GMT
ENV INFLUXDB_VERSION=2.9.1
# Tue, 24 Nov 2026 04:44:46 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys       24C975CBA61A024EE1B631787C3D57159FC2F927 &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz"          -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc" &&     gpg --batch --verify "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc"                          "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz" &&     tar xzf "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz" &&     cp "influxdb2-${INFLUXDB_VERSION}/influxd" /usr/local/bin/influxd &&     rm -rf "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz"            "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc"            "influxdb2-${INFLUXDB_VERSION}" &&     influxd version # buildkit
# Tue, 24 Nov 2026 04:44:46 GMT
ENV INFLUX_CLI_VERSION=2.8.0
# Tue, 24 Nov 2026 04:44:48 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys       24C975CBA61A024EE1B631787C3D57159FC2F927 &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz"          -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc" &&     gpg --batch --verify "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc"                          "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz" &&     tar xzf "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz" -C /usr/local/bin ./influx &&     rm -rf "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz"            "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc" &&     influx version # buildkit
# Tue, 24 Nov 2026 04:44:48 GMT
RUN mkdir /docker-entrypoint-initdb.d &&     mkdir -p /var/lib/influxdb2 &&     chown -R influxdb:influxdb /var/lib/influxdb2 &&     mkdir -p /etc/influxdb2 &&     chown -R influxdb:influxdb /etc/influxdb2 # buildkit
# Tue, 24 Nov 2026 04:44:48 GMT
VOLUME [/var/lib/influxdb2 /etc/influxdb2]
# Tue, 24 Nov 2026 04:44:48 GMT
COPY default-config.yml /etc/defaults/influxdb2/config.yml # buildkit
# Tue, 24 Nov 2026 04:44:48 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 24 Nov 2026 04:44:48 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 24 Nov 2026 04:44:48 GMT
CMD ["influxd"]
# Tue, 24 Nov 2026 04:44:48 GMT
EXPOSE map[8086/tcp:{}]
# Tue, 24 Nov 2026 04:44:48 GMT
ENV INFLUX_CONFIGS_PATH=/etc/influxdb2/influx-configs
# Tue, 24 Nov 2026 04:44:48 GMT
ENV INFLUXD_INIT_PORT=9999
# Tue, 24 Nov 2026 04:44:48 GMT
ENV INFLUXD_INIT_PING_ATTEMPTS=600
# Tue, 24 Nov 2026 04:44:48 GMT
ENV DOCKER_INFLUXDB_INIT_CLI_CONFIG_NAME=default
```

-	Layers:
	-	`sha256:7f1aa0b5c351d0542b2066749ed47608e5873bcdd1fd14f4df6f0a05cac02f8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:09 GMT  
		Size: 28.1 MB (28144305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:05d6e2542edb86401762f995e093f83a98113c68f769cb6ef51a4782ffd6524b`  
		Last Modified: Tue, 24 Nov 2026 04:45:00 GMT  
		Size: 9.4 MB (9449009 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0017a1fb79783beda9bf2531ca06e089619bbcdf5d7feb8d972a39083c30f9a4`  
		Last Modified: Tue, 24 Nov 2026 04:44:59 GMT  
		Size: 3.5 MB (3459165 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:83250df4d94cced7b52c0929ac704ad692375df9958a2b0c35bcbd014b170a80`  
		Last Modified: Tue, 24 Nov 2026 04:44:59 GMT  
		Size: 3.2 KB (3233 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e37968653e160d674691e2ec3ee6fcdde019ab58815439755db61b6939015797`  
		Last Modified: Tue, 24 Nov 2026 04:45:01 GMT  
		Size: 53.6 MB (53636797 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5df9845acb74aee221bd88ce244b6c10ef1ff5ad3458ee700e7fc66781ef742e`  
		Last Modified: Tue, 24 Nov 2026 04:45:01 GMT  
		Size: 11.5 MB (11480293 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e7a1b008c43e5313571113d93d4d94ed771a146822bebf223ad1a1c62657b63`  
		Last Modified: Tue, 24 Nov 2026 04:45:01 GMT  
		Size: 207.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba378b34275c6da5606e59aa80e77d7389c90d57ade9e37a7b2474ce72b63245`  
		Last Modified: Tue, 24 Nov 2026 04:45:01 GMT  
		Size: 233.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bb741d8db16717fb842d7aafec186557b6dc55a1d8debf437c33308990d99af2`  
		Last Modified: Tue, 24 Nov 2026 04:45:02 GMT  
		Size: 6.8 KB (6791 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:2.9.1` - unknown; unknown

```console
$ docker pull influxdb@sha256:b776b6422cb7a22d52eb84577d952d8c0078ee404b99972a7463fa8cfcd9901f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2990572 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7561c207111f090ea67a5369aee99a0922149884ec1b863048bda8cad54eab97`

```dockerfile
```

-	Layers:
	-	`sha256:9b9b7e5315c14af42ae044cf3202571f3690ff9e9e4439ae0eb05881f8c4560f`  
		Last Modified: Tue, 24 Nov 2026 04:44:59 GMT  
		Size: 3.0 MB (2962397 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b0fb2e94b19a255e3956d120a4995fb6ce6e5d52f6d56e92e4ec9a0751c4f935`  
		Last Modified: Tue, 24 Nov 2026 04:44:59 GMT  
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
$ docker pull influxdb@sha256:f8cd424eff20b584ce41b1ee72959261c4d1b700d2a97c0d21ff1b173b9b1b81
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `influxdb:3-core` - linux; amd64

```console
$ docker pull influxdb@sha256:9788c9100e0b53a6510214f8891648a6e71b7e088810ba4aa7fda89e0cfc6004
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **158.7 MB (158748703 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9e152306936322fe91ba3cbd493cbbe8ffda984fb36c3cf908614fe1a8badfaf`
-	Entrypoint: `["\/usr\/bin\/entrypoint.sh"]`
-	Default Command: `["influxdb3","serve"]`

```dockerfile
# Mon, 23 Nov 2026 10:52:26 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:52:26 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:52:26 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:52:29 GMT
ADD file:99999b0090aa60eb32b002ac67315dd17be1a25f6e9314695ee8096a19cd8146 in / 
# Mon, 23 Nov 2026 10:52:29 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:16:01 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         ca-certificates         curl         gettext-base         gnupg         libssl3 &&     rm -rf /var/lib/apt/lists* # buildkit
# Wed, 02 Dec 2026 05:16:01 GMT
RUN groupadd --gid 1500 influxdb3 &&     useradd  --uid 1500 --gid influxdb3 --shell /bin/bash --create-home influxdb3 &&     mkdir -p /var/lib/influxdb3              /usr/lib/influxdb3              /plugins # buildkit
# Wed, 02 Dec 2026 05:16:07 GMT
ENV INFLUXDB_VERSION=3.12.3
# Wed, 02 Dec 2026 05:16:07 GMT
RUN case "$(dpkg --print-architecture)" in         amd64) ARCH=amd64 ;;         arm64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     tar --strip-components 1 -C /usr/lib/influxdb3 -xvf "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     mv /usr/lib/influxdb3/influxdb3 /usr/bin/influxdb3 &&     chown -R influxdb3:influxdb3 /var/lib/influxdb3 /plugins &&     chown -R root:root /usr/lib/influxdb3 &&     rm  "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" # buildkit
# Wed, 02 Dec 2026 05:16:07 GMT
COPY entrypoint.sh /usr/bin/entrypoint.sh # buildkit
# Wed, 02 Dec 2026 05:16:07 GMT
USER influxdb3
# Wed, 02 Dec 2026 05:16:07 GMT
RUN mkdir ~/.influxdb3 # buildkit
# Wed, 02 Dec 2026 05:16:07 GMT
ENV INFLUXDB3_PLUGIN_DIR=/plugins
# Wed, 02 Dec 2026 05:16:07 GMT
ENV INFLUXDB3_DATA_DIR=/home/influxdb3/.influxdb3
# Wed, 02 Dec 2026 05:16:07 GMT
ENV INFLUXDB3_SERVE_INVOCATION_METHOD=docker-hub
# Wed, 02 Dec 2026 05:16:07 GMT
ENV INFLUXDB_IOX_DB_DIR=/var/lib/influxdb3
# Wed, 02 Dec 2026 05:16:07 GMT
ENV INFLUXDB3_LOG_FILTER=info
# Wed, 02 Dec 2026 05:16:07 GMT
EXPOSE map[8181/tcp:{}]
# Wed, 02 Dec 2026 05:16:07 GMT
ENTRYPOINT ["/usr/bin/entrypoint.sh"]
# Wed, 02 Dec 2026 05:16:07 GMT
CMD ["influxdb3" "serve"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7510148516f448cf9596176bafda5b46b39a0c1eb744307d0bf7fce80002f15c`  
		Last Modified: Wed, 02 Dec 2026 05:16:26 GMT  
		Size: 9.0 MB (9028608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:891e6e2b1af31f941a9a46fb6a2f9d358d725a8827ca72ab3bb9469f36776924`  
		Last Modified: Wed, 02 Dec 2026 05:16:26 GMT  
		Size: 3.7 KB (3651 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a0bfb520693e295fe41ee99bad1b858046c688fee02bbb38ed5f792cd9f1ae67`  
		Last Modified: Wed, 02 Dec 2026 05:16:29 GMT  
		Size: 119.9 MB (119921954 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67e96a11bf0cc53eb4010ba88550675d20cf61a87a3ae50a9dc17551013e30f3`  
		Last Modified: Wed, 02 Dec 2026 05:16:25 GMT  
		Size: 519.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5c1854e89b93f6228168a88ecf8c3158d5fef5cdd9b18a36954e249233be9676`  
		Last Modified: Wed, 02 Dec 2026 05:16:27 GMT  
		Size: 150.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:3-core` - unknown; unknown

```console
$ docker pull influxdb@sha256:2e7a46befc444a372d8a4212a5c0d1d2ff06109906c4232cde34bb3a2ccb8109
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2321117 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a55a6bd9ade8c84bfa5fb66f511c31b44b5f8ddb3040a0c7886e6efa1476d8a3`

```dockerfile
```

-	Layers:
	-	`sha256:89ca30b16176f5583c18aaf174d7982b8811e6e3be765faf0ebe433cdad68e98`  
		Last Modified: Wed, 02 Dec 2026 05:16:26 GMT  
		Size: 2.3 MB (2303476 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ed00f7912d90ec36c10fdf23e0ea28664cf5a3eb242ca21ec40c626665861396`  
		Last Modified: Wed, 02 Dec 2026 05:16:25 GMT  
		Size: 17.6 KB (17641 bytes)  
		MIME: application/vnd.in-toto+json

### `influxdb:3-core` - linux; arm64 variant v8

```console
$ docker pull influxdb@sha256:d8547395d634f1146a7a031877853c6550ba05035f6305022c98af4ea3898a8a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **148.2 MB (148209945 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b357684b866b72215e7080111b65e32a7cd35b259e13cb38056b1e8c113716d3`
-	Entrypoint: `["\/usr\/bin\/entrypoint.sh"]`
-	Default Command: `["influxdb3","serve"]`

```dockerfile
# Mon, 23 Nov 2026 10:53:45 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:53:45 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:53:45 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:53:48 GMT
ADD file:5d9d432b7493eecc31fc5397e52d363328aa43879d40a60f39926d69b387e98a in / 
# Mon, 23 Nov 2026 10:53:48 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:15:54 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         ca-certificates         curl         gettext-base         gnupg         libssl3 &&     rm -rf /var/lib/apt/lists* # buildkit
# Wed, 02 Dec 2026 05:15:54 GMT
RUN groupadd --gid 1500 influxdb3 &&     useradd  --uid 1500 --gid influxdb3 --shell /bin/bash --create-home influxdb3 &&     mkdir -p /var/lib/influxdb3              /usr/lib/influxdb3              /plugins # buildkit
# Wed, 02 Dec 2026 05:16:01 GMT
ENV INFLUXDB_VERSION=3.12.3
# Wed, 02 Dec 2026 05:16:01 GMT
RUN case "$(dpkg --print-architecture)" in         amd64) ARCH=amd64 ;;         arm64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     tar --strip-components 1 -C /usr/lib/influxdb3 -xvf "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     mv /usr/lib/influxdb3/influxdb3 /usr/bin/influxdb3 &&     chown -R influxdb3:influxdb3 /var/lib/influxdb3 /plugins &&     chown -R root:root /usr/lib/influxdb3 &&     rm  "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" # buildkit
# Wed, 02 Dec 2026 05:16:01 GMT
COPY entrypoint.sh /usr/bin/entrypoint.sh # buildkit
# Wed, 02 Dec 2026 05:16:01 GMT
USER influxdb3
# Wed, 02 Dec 2026 05:16:01 GMT
RUN mkdir ~/.influxdb3 # buildkit
# Wed, 02 Dec 2026 05:16:01 GMT
ENV INFLUXDB3_PLUGIN_DIR=/plugins
# Wed, 02 Dec 2026 05:16:01 GMT
ENV INFLUXDB3_DATA_DIR=/home/influxdb3/.influxdb3
# Wed, 02 Dec 2026 05:16:01 GMT
ENV INFLUXDB3_SERVE_INVOCATION_METHOD=docker-hub
# Wed, 02 Dec 2026 05:16:01 GMT
ENV INFLUXDB_IOX_DB_DIR=/var/lib/influxdb3
# Wed, 02 Dec 2026 05:16:01 GMT
ENV INFLUXDB3_LOG_FILTER=info
# Wed, 02 Dec 2026 05:16:01 GMT
EXPOSE map[8181/tcp:{}]
# Wed, 02 Dec 2026 05:16:01 GMT
ENTRYPOINT ["/usr/bin/entrypoint.sh"]
# Wed, 02 Dec 2026 05:16:01 GMT
CMD ["influxdb3" "serve"]
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:91feeb04cc7ead04eb70c7d42532e1bd6df99c158c659b6969c09ffa5ed1ffd6`  
		Last Modified: Wed, 02 Dec 2026 05:16:19 GMT  
		Size: 8.9 MB (8897786 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:599e7d5aace1fe183ed1618ad3ae9bf23cfe49fa864c7ecc61c75e116e2d28af`  
		Last Modified: Wed, 02 Dec 2026 05:16:18 GMT  
		Size: 3.7 KB (3652 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:86f525d84b087666de4712c7971f36cbcbbfb983d1ce4916831440a28b18a3c5`  
		Last Modified: Wed, 02 Dec 2026 05:16:21 GMT  
		Size: 110.3 MB (110343463 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9c54ae4efe65f54fab1664a609165971c19af5d490d5d049d06d206fe4799308`  
		Last Modified: Wed, 02 Dec 2026 05:16:19 GMT  
		Size: 516.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:211cb845a8c6b7b4b0eb93b8972d9fa392172ea0b023899b45d6aad83af740ce`  
		Last Modified: Wed, 02 Dec 2026 05:16:20 GMT  
		Size: 149.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:3-core` - unknown; unknown

```console
$ docker pull influxdb@sha256:1028768b5e56a00ce229027cea90fd2206ea2c6a26f27b17e1ea2160290e9e6c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2322348 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8ca70f51cf6018daab35c3acf9a541faf3b1eaf159246614a68f9d735ed01c2b`

```dockerfile
```

-	Layers:
	-	`sha256:0d7b6bcd967f8a24f9d0cb5647287e5adbeeb3828f9f3aecf46d227be391efc5`  
		Last Modified: Wed, 02 Dec 2026 05:16:19 GMT  
		Size: 2.3 MB (2304558 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:909be11a0534968009ab6abe230aaa54fdf2ed46ff7503d49e8e1c0d65bfc297`  
		Last Modified: Wed, 02 Dec 2026 05:16:18 GMT  
		Size: 17.8 KB (17790 bytes)  
		MIME: application/vnd.in-toto+json

## `influxdb:3-enterprise`

```console
$ docker pull influxdb@sha256:b9cd87f594f259d0c06b0cc019285d5fa87e2833d9ed93fe7abc8e4fb45b03d2
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `influxdb:3-enterprise` - linux; amd64

```console
$ docker pull influxdb@sha256:8420a1f369f041dd17e5d846a4bb84767ffcd0aa558b8abe0d5087407b4c2530
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **207.1 MB (207065779 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fc4b71fb57d524a6aeaf266f2286a84cffe29d3b62af55273774fb9678d6f8a6`
-	Entrypoint: `["\/usr\/bin\/entrypoint.sh"]`
-	Default Command: `["influxdb3","serve"]`

```dockerfile
# Mon, 23 Nov 2026 10:52:26 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:52:26 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:52:26 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:52:29 GMT
ADD file:99999b0090aa60eb32b002ac67315dd17be1a25f6e9314695ee8096a19cd8146 in / 
# Mon, 23 Nov 2026 10:52:29 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:16:05 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         ca-certificates         curl         gettext-base         gnupg         libssl3 &&     rm -rf /var/lib/apt/lists* # buildkit
# Wed, 02 Dec 2026 05:16:05 GMT
RUN groupadd --gid 1500 influxdb3 &&     useradd  --uid 1500 --gid influxdb3 --shell /bin/bash --create-home influxdb3 &&     mkdir -p /var/lib/influxdb3              /usr/lib/influxdb3              /plugins # buildkit
# Wed, 02 Dec 2026 05:16:16 GMT
ENV INFLUXDB_VERSION=3.12.3
# Wed, 02 Dec 2026 05:16:16 GMT
RUN case "$(dpkg --print-architecture)" in         amd64) ARCH=amd64 ;;         arm64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     tar --strip-components 1 -C /usr/lib/influxdb3 -xvf "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     mv /usr/lib/influxdb3/influxdb3 /usr/bin/influxdb3 &&     chown -R influxdb3:influxdb3 /var/lib/influxdb3 /plugins &&     chown -R root:root /usr/lib/influxdb3 &&     rm  "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" # buildkit
# Wed, 02 Dec 2026 05:16:16 GMT
COPY entrypoint.sh /usr/bin/entrypoint.sh # buildkit
# Wed, 02 Dec 2026 05:16:16 GMT
USER influxdb3
# Wed, 02 Dec 2026 05:16:16 GMT
RUN mkdir ~/.influxdb3 # buildkit
# Wed, 02 Dec 2026 05:16:16 GMT
ENV INFLUXDB3_PLUGIN_DIR=/plugins
# Wed, 02 Dec 2026 05:16:16 GMT
ENV INFLUXDB3_DATA_DIR=/home/influxdb3/.influxdb3
# Wed, 02 Dec 2026 05:16:16 GMT
ENV INFLUXDB3_SERVE_INVOCATION_METHOD=docker-hub
# Wed, 02 Dec 2026 05:16:16 GMT
ENV INFLUXDB_IOX_DB_DIR=/var/lib/influxdb3
# Wed, 02 Dec 2026 05:16:16 GMT
ENV INFLUXDB3_LOG_FILTER=info
# Wed, 02 Dec 2026 05:16:16 GMT
EXPOSE map[8181/tcp:{}]
# Wed, 02 Dec 2026 05:16:16 GMT
ENTRYPOINT ["/usr/bin/entrypoint.sh"]
# Wed, 02 Dec 2026 05:16:16 GMT
CMD ["influxdb3" "serve"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eef416177e0ec7527665901986b1026395a74313f9b0ec71e49d3db55844d34a`  
		Last Modified: Wed, 02 Dec 2026 05:16:40 GMT  
		Size: 9.0 MB (9028611 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:26777ee32346301f59084435de9aafbf4e2f400b226580c15f9754f08e7ffe42`  
		Last Modified: Wed, 02 Dec 2026 05:16:39 GMT  
		Size: 3.7 KB (3651 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cc98c2dff63e4630033d64a636892f9bc15b9d116eca10feedc1c0f4458f5376`  
		Last Modified: Wed, 02 Dec 2026 05:16:43 GMT  
		Size: 168.2 MB (168239028 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ac1a6712068ef5f2197548e05c53dd3d0c35aa91deb0998abe9658938176b0de`  
		Last Modified: Wed, 02 Dec 2026 05:16:40 GMT  
		Size: 520.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c377acdc776fec5328b82827e68cb26d0d4bfcbcb744d0b4f46b7ccf629d4c0a`  
		Last Modified: Wed, 02 Dec 2026 05:16:41 GMT  
		Size: 148.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:3-enterprise` - unknown; unknown

```console
$ docker pull influxdb@sha256:83343216b739e5fc50507a79cad53b290d06cfd2d94761f69cef13675cb18195
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2321345 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:af9bd4ec96587e998606617999c1dac86a3547ebfbd52055931761983fdedeb2`

```dockerfile
```

-	Layers:
	-	`sha256:bec80fe78f7252c71d3ea6f1a962fbde9ffc958f6410a1a314bad144a8d94ca0`  
		Last Modified: Wed, 02 Dec 2026 05:16:40 GMT  
		Size: 2.3 MB (2303524 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e98b23bbbf4643e90e1e1f1de9163921815c9df654e318ad0f0a3b246f549e5c`  
		Last Modified: Wed, 02 Dec 2026 05:16:39 GMT  
		Size: 17.8 KB (17821 bytes)  
		MIME: application/vnd.in-toto+json

### `influxdb:3-enterprise` - linux; arm64 variant v8

```console
$ docker pull influxdb@sha256:f5e6d693e7a55762e165a4fe01e697919a473a6591cba1d87529be6d534e5b71
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **194.3 MB (194288932 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3901aa4aae8180e63fdbf09cff1f3cf5dfe5504fe0174f75d2aa0986e65f815c`
-	Entrypoint: `["\/usr\/bin\/entrypoint.sh"]`
-	Default Command: `["influxdb3","serve"]`

```dockerfile
# Mon, 23 Nov 2026 10:53:45 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:53:45 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:53:45 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:53:48 GMT
ADD file:5d9d432b7493eecc31fc5397e52d363328aa43879d40a60f39926d69b387e98a in / 
# Mon, 23 Nov 2026 10:53:48 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:16:07 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         ca-certificates         curl         gettext-base         gnupg         libssl3 &&     rm -rf /var/lib/apt/lists* # buildkit
# Wed, 02 Dec 2026 05:16:07 GMT
RUN groupadd --gid 1500 influxdb3 &&     useradd  --uid 1500 --gid influxdb3 --shell /bin/bash --create-home influxdb3 &&     mkdir -p /var/lib/influxdb3              /usr/lib/influxdb3              /plugins # buildkit
# Wed, 02 Dec 2026 05:16:17 GMT
ENV INFLUXDB_VERSION=3.12.3
# Wed, 02 Dec 2026 05:16:17 GMT
RUN case "$(dpkg --print-architecture)" in         amd64) ARCH=amd64 ;;         arm64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     tar --strip-components 1 -C /usr/lib/influxdb3 -xvf "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     mv /usr/lib/influxdb3/influxdb3 /usr/bin/influxdb3 &&     chown -R influxdb3:influxdb3 /var/lib/influxdb3 /plugins &&     chown -R root:root /usr/lib/influxdb3 &&     rm  "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" # buildkit
# Wed, 02 Dec 2026 05:16:17 GMT
COPY entrypoint.sh /usr/bin/entrypoint.sh # buildkit
# Wed, 02 Dec 2026 05:16:17 GMT
USER influxdb3
# Wed, 02 Dec 2026 05:16:17 GMT
RUN mkdir ~/.influxdb3 # buildkit
# Wed, 02 Dec 2026 05:16:17 GMT
ENV INFLUXDB3_PLUGIN_DIR=/plugins
# Wed, 02 Dec 2026 05:16:17 GMT
ENV INFLUXDB3_DATA_DIR=/home/influxdb3/.influxdb3
# Wed, 02 Dec 2026 05:16:17 GMT
ENV INFLUXDB3_SERVE_INVOCATION_METHOD=docker-hub
# Wed, 02 Dec 2026 05:16:17 GMT
ENV INFLUXDB_IOX_DB_DIR=/var/lib/influxdb3
# Wed, 02 Dec 2026 05:16:17 GMT
ENV INFLUXDB3_LOG_FILTER=info
# Wed, 02 Dec 2026 05:16:17 GMT
EXPOSE map[8181/tcp:{}]
# Wed, 02 Dec 2026 05:16:17 GMT
ENTRYPOINT ["/usr/bin/entrypoint.sh"]
# Wed, 02 Dec 2026 05:16:17 GMT
CMD ["influxdb3" "serve"]
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff220faaf8740b4daf457af6ff01f90ea04d126c9dd5ffc7c5b6f0d1b2a2056f`  
		Last Modified: Wed, 02 Dec 2026 05:16:39 GMT  
		Size: 8.9 MB (8897780 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e7bf19b5f6b9af999770a736790f85fab95ed87606dddbbc72d06ccbe7e3c92`  
		Last Modified: Wed, 02 Dec 2026 05:16:38 GMT  
		Size: 3.6 KB (3650 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:85eee001e377a8691d21feb8ab165d83aa5b37309f6a2296ff6501caf6a19385`  
		Last Modified: Wed, 02 Dec 2026 05:16:42 GMT  
		Size: 156.4 MB (156422457 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:36acf43c91318e75a1ffbe056452617302c2dca0d0eb27075f628e9bccc178d5`  
		Last Modified: Wed, 02 Dec 2026 05:16:38 GMT  
		Size: 517.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8bba347296e0cd33f6831d43a7c915555bc8da1243d3daab3e4dbe5c0fc8b58b`  
		Last Modified: Wed, 02 Dec 2026 05:16:39 GMT  
		Size: 149.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:3-enterprise` - unknown; unknown

```console
$ docker pull influxdb@sha256:4fbf6fe8bd47f4cb7f55e8be34f7d08c3969ce18189af67cdc7a0daa19bcb8ec
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2322576 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6341641908f3b7f3948c22f69ff2d2c7acab3d3ad2fe75342f045c6f1317f36b`

```dockerfile
```

-	Layers:
	-	`sha256:b79f07d8547e0b3d13427f4a629da9947875fd320fd9219126ebc3838fcaed05`  
		Last Modified: Wed, 02 Dec 2026 05:16:38 GMT  
		Size: 2.3 MB (2304606 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ab801446ef8b80389af659eedce1f967bd929c85932c72dc0e1fd6b06c03ee6d`  
		Last Modified: Wed, 02 Dec 2026 05:16:38 GMT  
		Size: 18.0 KB (17970 bytes)  
		MIME: application/vnd.in-toto+json

## `influxdb:3.11-core`

```console
$ docker pull influxdb@sha256:6ebc4b15fa3b18897a2c48c7a3b85b3af1b71327de305529ee2c11daf15789f1
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `influxdb:3.11-core` - linux; amd64

```console
$ docker pull influxdb@sha256:69d689050b3b43a9ae9a4c1c1a0e59d33598788f9eecab7cbaa676bc4a980eb3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **151.8 MB (151768954 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4ae4eb335b5a5d0c8d1720d9a1e2716781ff80f1402a2244e9a4b7b49898effe`
-	Entrypoint: `["\/usr\/bin\/entrypoint.sh"]`
-	Default Command: `["influxdb3","serve"]`

```dockerfile
# Mon, 23 Nov 2026 10:52:26 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:52:26 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:52:26 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:52:29 GMT
ADD file:99999b0090aa60eb32b002ac67315dd17be1a25f6e9314695ee8096a19cd8146 in / 
# Mon, 23 Nov 2026 10:52:29 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:15:52 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         ca-certificates         curl         gettext-base         gnupg         libssl3 &&     rm -rf /var/lib/apt/lists* # buildkit
# Wed, 02 Dec 2026 05:15:52 GMT
RUN groupadd --gid 1500 influxdb3 &&     useradd  --uid 1500 --gid influxdb3 --shell /bin/bash --create-home influxdb3 &&     mkdir -p /var/lib/influxdb3              /usr/lib/influxdb3              /plugins # buildkit
# Wed, 02 Dec 2026 05:16:01 GMT
ENV INFLUXDB_VERSION=3.11.10
# Wed, 02 Dec 2026 05:16:01 GMT
RUN case "$(dpkg --print-architecture)" in         amd64) ARCH=amd64 ;;         arm64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     tar --strip-components 1 -C /usr/lib/influxdb3 -xvf "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     mv /usr/lib/influxdb3/influxdb3 /usr/bin/influxdb3 &&     chown -R influxdb3:influxdb3 /var/lib/influxdb3 /plugins &&     chown -R root:root /usr/lib/influxdb3 &&     rm  "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" # buildkit
# Wed, 02 Dec 2026 05:16:01 GMT
COPY entrypoint.sh /usr/bin/entrypoint.sh # buildkit
# Wed, 02 Dec 2026 05:16:01 GMT
USER influxdb3
# Wed, 02 Dec 2026 05:16:02 GMT
RUN mkdir ~/.influxdb3 # buildkit
# Wed, 02 Dec 2026 05:16:02 GMT
ENV INFLUXDB3_PLUGIN_DIR=/plugins
# Wed, 02 Dec 2026 05:16:02 GMT
ENV INFLUXDB3_DATA_DIR=/home/influxdb3/.influxdb3
# Wed, 02 Dec 2026 05:16:02 GMT
ENV INFLUXDB3_SERVE_INVOCATION_METHOD=docker-hub
# Wed, 02 Dec 2026 05:16:02 GMT
ENV INFLUXDB_IOX_DB_DIR=/var/lib/influxdb3
# Wed, 02 Dec 2026 05:16:02 GMT
ENV INFLUXDB3_LOG_FILTER=info
# Wed, 02 Dec 2026 05:16:02 GMT
EXPOSE map[8181/tcp:{}]
# Wed, 02 Dec 2026 05:16:02 GMT
ENTRYPOINT ["/usr/bin/entrypoint.sh"]
# Wed, 02 Dec 2026 05:16:02 GMT
CMD ["influxdb3" "serve"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f9c38d47e05dc1ea7a6f9f4c14b6d88a10975053b147c02d3e0ea23e68707946`  
		Last Modified: Wed, 02 Dec 2026 05:16:20 GMT  
		Size: 9.0 MB (9028650 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:33766f9b2926bdff921d9f61eb1efea5671a3ad74e5d82d50434bd4803d0b3b9`  
		Last Modified: Wed, 02 Dec 2026 05:16:20 GMT  
		Size: 3.7 KB (3652 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:03f42a43ecbfb66b37b6d6c6a20352fcf5c5fa026d065a4b327affc961151e21`  
		Last Modified: Wed, 02 Dec 2026 05:16:22 GMT  
		Size: 112.9 MB (112942164 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:256eb354f5bdf077b1ba352ff48fad0b4ad4e2fcae22c5935f34912013b23eae`  
		Last Modified: Wed, 02 Dec 2026 05:16:20 GMT  
		Size: 518.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d7434dc3eb20d4d49902fa513242701ede7b8ef92e68deeea515fcf6c6269cdc`  
		Last Modified: Wed, 02 Dec 2026 05:16:21 GMT  
		Size: 149.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:3.11-core` - unknown; unknown

```console
$ docker pull influxdb@sha256:4242e2a65d6b964f8c5f386e80745324ee386e61c1eb22c40fd49f8336a613d6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2319926 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d64250a47d798433dcb1a7eb7b091c9dc592240abfe78f94df6dc9125a83b4be`

```dockerfile
```

-	Layers:
	-	`sha256:7940eb2c5e4997824a232de76ac48fe2301ef77fc940d162861ecebb32addffe`  
		Last Modified: Wed, 02 Dec 2026 05:16:20 GMT  
		Size: 2.3 MB (2302878 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:887396c2b044c194c2843b454b104d29aa637fcde8f6f206ef467a58233f859a`  
		Last Modified: Wed, 02 Dec 2026 05:16:19 GMT  
		Size: 17.0 KB (17048 bytes)  
		MIME: application/vnd.in-toto+json

### `influxdb:3.11-core` - linux; arm64 variant v8

```console
$ docker pull influxdb@sha256:53fbf25631d988e29a8b2e81ab969f7311e01a3724b66dc5831e4d4b822d866a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **142.7 MB (142701087 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3debb8cb9c4fc5f79a043e5b618d7e923f283e6e8dc3fb9f737029986abc3c17`
-	Entrypoint: `["\/usr\/bin\/entrypoint.sh"]`
-	Default Command: `["influxdb3","serve"]`

```dockerfile
# Mon, 23 Nov 2026 10:53:45 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:53:45 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:53:45 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:53:48 GMT
ADD file:5d9d432b7493eecc31fc5397e52d363328aa43879d40a60f39926d69b387e98a in / 
# Mon, 23 Nov 2026 10:53:48 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:15:42 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         ca-certificates         curl         gettext-base         gnupg         libssl3 &&     rm -rf /var/lib/apt/lists* # buildkit
# Wed, 02 Dec 2026 05:15:42 GMT
RUN groupadd --gid 1500 influxdb3 &&     useradd  --uid 1500 --gid influxdb3 --shell /bin/bash --create-home influxdb3 &&     mkdir -p /var/lib/influxdb3              /usr/lib/influxdb3              /plugins # buildkit
# Wed, 02 Dec 2026 05:15:49 GMT
ENV INFLUXDB_VERSION=3.11.10
# Wed, 02 Dec 2026 05:15:49 GMT
RUN case "$(dpkg --print-architecture)" in         amd64) ARCH=amd64 ;;         arm64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     tar --strip-components 1 -C /usr/lib/influxdb3 -xvf "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     mv /usr/lib/influxdb3/influxdb3 /usr/bin/influxdb3 &&     chown -R influxdb3:influxdb3 /var/lib/influxdb3 /plugins &&     chown -R root:root /usr/lib/influxdb3 &&     rm  "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" # buildkit
# Wed, 02 Dec 2026 05:15:49 GMT
COPY entrypoint.sh /usr/bin/entrypoint.sh # buildkit
# Wed, 02 Dec 2026 05:15:49 GMT
USER influxdb3
# Wed, 02 Dec 2026 05:15:49 GMT
RUN mkdir ~/.influxdb3 # buildkit
# Wed, 02 Dec 2026 05:15:49 GMT
ENV INFLUXDB3_PLUGIN_DIR=/plugins
# Wed, 02 Dec 2026 05:15:49 GMT
ENV INFLUXDB3_DATA_DIR=/home/influxdb3/.influxdb3
# Wed, 02 Dec 2026 05:15:49 GMT
ENV INFLUXDB3_SERVE_INVOCATION_METHOD=docker-hub
# Wed, 02 Dec 2026 05:15:49 GMT
ENV INFLUXDB_IOX_DB_DIR=/var/lib/influxdb3
# Wed, 02 Dec 2026 05:15:49 GMT
ENV INFLUXDB3_LOG_FILTER=info
# Wed, 02 Dec 2026 05:15:49 GMT
EXPOSE map[8181/tcp:{}]
# Wed, 02 Dec 2026 05:15:49 GMT
ENTRYPOINT ["/usr/bin/entrypoint.sh"]
# Wed, 02 Dec 2026 05:15:49 GMT
CMD ["influxdb3" "serve"]
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5d81fc0224a9e172820ebd3391137a4c41b3ab28a8a98479322bb47a248183f2`  
		Last Modified: Wed, 02 Dec 2026 05:16:06 GMT  
		Size: 8.9 MB (8897808 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9b5e18aa76eb9885b983df663d3a8708f1f2a3f0ee4834eaa37b16672df29c81`  
		Last Modified: Wed, 02 Dec 2026 05:16:05 GMT  
		Size: 3.6 KB (3648 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:66f3b295fa850c22c75a62ab8877e90b8845eb321ffcc91f32be99ae8b6de1b2`  
		Last Modified: Wed, 02 Dec 2026 05:16:09 GMT  
		Size: 104.8 MB (104834584 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ae27315ab19c7f4ff5e9f3be2cacb0501fd5e77b4b4722c758269699815feef`  
		Last Modified: Wed, 02 Dec 2026 05:16:06 GMT  
		Size: 518.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3d655427878b1d77ec01d57e7aaabcc174b1a4aa650d97da2b69e7eddd05c40e`  
		Last Modified: Wed, 02 Dec 2026 05:16:07 GMT  
		Size: 150.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:3.11-core` - unknown; unknown

```console
$ docker pull influxdb@sha256:87ea94122a39e1823a5342d7c4a112b9c4ee89c44a3ce93cf92d8283f0c97efa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2321110 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9cb465cffe444beb293fed55e98657df58e3607c3398a0ca9bfb8531dcb6aee4`

```dockerfile
```

-	Layers:
	-	`sha256:8eaaef711e60dafbf5ef7a9206967cce563249c12bcd268f6bbb48be3fdf9317`  
		Last Modified: Wed, 02 Dec 2026 05:16:06 GMT  
		Size: 2.3 MB (2303936 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bbd87b0837c5caf4a470abd73ae6d6579049f69b228e00cbac767e8a860299cf`  
		Last Modified: Wed, 02 Dec 2026 05:16:06 GMT  
		Size: 17.2 KB (17174 bytes)  
		MIME: application/vnd.in-toto+json

## `influxdb:3.11-enterprise`

```console
$ docker pull influxdb@sha256:dd54a22b7039d5f7489a3dada27c423da24a2ea862f43eb698217c8deb3b2a11
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `influxdb:3.11-enterprise` - linux; amd64

```console
$ docker pull influxdb@sha256:3118600e04f1b77c47737da2819211a86d5097263d097a3ee4728b411ed5a90f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **186.7 MB (186727211 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:388f16468e91774f1ff02be57c7e277f41bb94bd46e8d42d3cf1e491974586d0`
-	Entrypoint: `["\/usr\/bin\/entrypoint.sh"]`
-	Default Command: `["influxdb3","serve"]`

```dockerfile
# Mon, 23 Nov 2026 10:52:26 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:52:26 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:52:26 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:52:29 GMT
ADD file:99999b0090aa60eb32b002ac67315dd17be1a25f6e9314695ee8096a19cd8146 in / 
# Mon, 23 Nov 2026 10:52:29 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:15:55 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         ca-certificates         curl         gettext-base         gnupg         libssl3 &&     rm -rf /var/lib/apt/lists* # buildkit
# Wed, 02 Dec 2026 05:15:55 GMT
RUN groupadd --gid 1500 influxdb3 &&     useradd  --uid 1500 --gid influxdb3 --shell /bin/bash --create-home influxdb3 &&     mkdir -p /var/lib/influxdb3              /usr/lib/influxdb3              /plugins # buildkit
# Wed, 02 Dec 2026 05:16:06 GMT
ENV INFLUXDB_VERSION=3.11.10
# Wed, 02 Dec 2026 05:16:06 GMT
RUN case "$(dpkg --print-architecture)" in         amd64) ARCH=amd64 ;;         arm64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     tar --strip-components 1 -C /usr/lib/influxdb3 -xvf "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     mv /usr/lib/influxdb3/influxdb3 /usr/bin/influxdb3 &&     chown -R influxdb3:influxdb3 /var/lib/influxdb3 /plugins &&     chown -R root:root /usr/lib/influxdb3 &&     rm  "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" # buildkit
# Wed, 02 Dec 2026 05:16:06 GMT
COPY entrypoint.sh /usr/bin/entrypoint.sh # buildkit
# Wed, 02 Dec 2026 05:16:06 GMT
USER influxdb3
# Wed, 02 Dec 2026 05:16:06 GMT
RUN mkdir ~/.influxdb3 # buildkit
# Wed, 02 Dec 2026 05:16:06 GMT
ENV INFLUXDB3_PLUGIN_DIR=/plugins
# Wed, 02 Dec 2026 05:16:06 GMT
ENV INFLUXDB3_DATA_DIR=/home/influxdb3/.influxdb3
# Wed, 02 Dec 2026 05:16:06 GMT
ENV INFLUXDB3_SERVE_INVOCATION_METHOD=docker-hub
# Wed, 02 Dec 2026 05:16:06 GMT
ENV INFLUXDB_IOX_DB_DIR=/var/lib/influxdb3
# Wed, 02 Dec 2026 05:16:06 GMT
ENV INFLUXDB3_LOG_FILTER=info
# Wed, 02 Dec 2026 05:16:06 GMT
EXPOSE map[8181/tcp:{}]
# Wed, 02 Dec 2026 05:16:06 GMT
ENTRYPOINT ["/usr/bin/entrypoint.sh"]
# Wed, 02 Dec 2026 05:16:06 GMT
CMD ["influxdb3" "serve"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:461af43f6c1cf30156602b1b2cd491f841af555189564d3d89a7f7b176526fc4`  
		Last Modified: Wed, 02 Dec 2026 05:16:29 GMT  
		Size: 9.0 MB (9028581 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0487094873f4edb283fd55ee2dbda9ff05ef141e6d5ff7b708ee22714677eb88`  
		Last Modified: Wed, 02 Dec 2026 05:16:29 GMT  
		Size: 3.7 KB (3653 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d1acb40ed9fb6f46758f6fcd68d06260025608aefa3907283fa25fe212d12b10`  
		Last Modified: Wed, 02 Dec 2026 05:16:32 GMT  
		Size: 147.9 MB (147900487 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:54e5443a37118fd66068bed007ab3224b2c9e3a13679df8176e96cc09011bc1e`  
		Last Modified: Wed, 02 Dec 2026 05:16:29 GMT  
		Size: 520.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6f2799d5a47883b1e2256fcc978c81f2f09a617acb12cc0ad02b33af1f152e03`  
		Last Modified: Wed, 02 Dec 2026 05:16:30 GMT  
		Size: 149.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:3.11-enterprise` - unknown; unknown

```console
$ docker pull influxdb@sha256:1748fd04f35eb7109e96c11e98c1ac6336f26fbf11715689ce6d9b40dbe1d978
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2320106 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:119e7831685e2705762aac8ca96851ef01371756410418ea8d07892f9fdf6533`

```dockerfile
```

-	Layers:
	-	`sha256:f3806018f8a65d307592850555ca87c6831d8a4ced9054c5aa52230be9124b8f`  
		Last Modified: Wed, 02 Dec 2026 05:16:29 GMT  
		Size: 2.3 MB (2302902 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:19e5bed5a9074ecbe605bd96a78ef54b1dfe1fa4eaaba64bb6322263feaa9d9a`  
		Last Modified: Wed, 02 Dec 2026 05:16:29 GMT  
		Size: 17.2 KB (17204 bytes)  
		MIME: application/vnd.in-toto+json

### `influxdb:3.11-enterprise` - linux; arm64 variant v8

```console
$ docker pull influxdb@sha256:dee99fe95f0a4b1cc0dba782565fad67c32da835f9e95e367d18d49a3a619ccc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **177.0 MB (176956153 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:adbfba71e6a12e2f3b0982c456848c250577242a50d1d3ad57bd617d4b870d09`
-	Entrypoint: `["\/usr\/bin\/entrypoint.sh"]`
-	Default Command: `["influxdb3","serve"]`

```dockerfile
# Mon, 23 Nov 2026 10:53:45 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:53:45 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:53:45 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:53:48 GMT
ADD file:5d9d432b7493eecc31fc5397e52d363328aa43879d40a60f39926d69b387e98a in / 
# Mon, 23 Nov 2026 10:53:48 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:15:48 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         ca-certificates         curl         gettext-base         gnupg         libssl3 &&     rm -rf /var/lib/apt/lists* # buildkit
# Wed, 02 Dec 2026 05:15:49 GMT
RUN groupadd --gid 1500 influxdb3 &&     useradd  --uid 1500 --gid influxdb3 --shell /bin/bash --create-home influxdb3 &&     mkdir -p /var/lib/influxdb3              /usr/lib/influxdb3              /plugins # buildkit
# Wed, 02 Dec 2026 05:15:57 GMT
ENV INFLUXDB_VERSION=3.11.10
# Wed, 02 Dec 2026 05:15:57 GMT
RUN case "$(dpkg --print-architecture)" in         amd64) ARCH=amd64 ;;         arm64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     tar --strip-components 1 -C /usr/lib/influxdb3 -xvf "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     mv /usr/lib/influxdb3/influxdb3 /usr/bin/influxdb3 &&     chown -R influxdb3:influxdb3 /var/lib/influxdb3 /plugins &&     chown -R root:root /usr/lib/influxdb3 &&     rm  "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" # buildkit
# Wed, 02 Dec 2026 05:15:57 GMT
COPY entrypoint.sh /usr/bin/entrypoint.sh # buildkit
# Wed, 02 Dec 2026 05:15:57 GMT
USER influxdb3
# Wed, 02 Dec 2026 05:15:57 GMT
RUN mkdir ~/.influxdb3 # buildkit
# Wed, 02 Dec 2026 05:15:57 GMT
ENV INFLUXDB3_PLUGIN_DIR=/plugins
# Wed, 02 Dec 2026 05:15:57 GMT
ENV INFLUXDB3_DATA_DIR=/home/influxdb3/.influxdb3
# Wed, 02 Dec 2026 05:15:57 GMT
ENV INFLUXDB3_SERVE_INVOCATION_METHOD=docker-hub
# Wed, 02 Dec 2026 05:15:57 GMT
ENV INFLUXDB_IOX_DB_DIR=/var/lib/influxdb3
# Wed, 02 Dec 2026 05:15:57 GMT
ENV INFLUXDB3_LOG_FILTER=info
# Wed, 02 Dec 2026 05:15:57 GMT
EXPOSE map[8181/tcp:{}]
# Wed, 02 Dec 2026 05:15:57 GMT
ENTRYPOINT ["/usr/bin/entrypoint.sh"]
# Wed, 02 Dec 2026 05:15:57 GMT
CMD ["influxdb3" "serve"]
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5860c0d77524508bfccc35231f34aff6d4e5185e6fbf33c2c073eb02fdbff52c`  
		Last Modified: Wed, 02 Dec 2026 05:16:16 GMT  
		Size: 8.9 MB (8897796 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d36331d82382c29a0788242003a7a2ae03df65081304c15528efa1ce6a22bcb7`  
		Last Modified: Wed, 02 Dec 2026 05:16:16 GMT  
		Size: 3.6 KB (3650 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62966cda12990f5499fec870cf811b4c070a5664eafd8a88eee37a6ac61f843a`  
		Last Modified: Wed, 02 Dec 2026 05:16:19 GMT  
		Size: 139.1 MB (139089664 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:59e9b017a7519df561a05a82c9c0ed4a2e36e99dabd3fb1de059c360231e5800`  
		Last Modified: Wed, 02 Dec 2026 05:16:16 GMT  
		Size: 515.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:17d6551e4324e4692ff277f1218e4401741a612b9ab56d7f9e0fced2eb5481b4`  
		Last Modified: Wed, 02 Dec 2026 05:16:17 GMT  
		Size: 149.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:3.11-enterprise` - unknown; unknown

```console
$ docker pull influxdb@sha256:15168312c902945cf129fbe8fc13d638f0647cbe00675f5cd9d3c84caace9a8c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2321289 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c163ca96c890657e08b5ad418976819b6b3602a2473c51e0dff610a4122149cb`

```dockerfile
```

-	Layers:
	-	`sha256:d23b7266697e6d1a71852ed97f8dc24ef68ffa5b0b613f7873a1e5909bab6f3c`  
		Last Modified: Wed, 02 Dec 2026 05:16:16 GMT  
		Size: 2.3 MB (2303960 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2b44efe596ca6c96e9c1961a39f1b5168904d4bb2686925fbe5e00d6279e8c1d`  
		Last Modified: Wed, 02 Dec 2026 05:16:16 GMT  
		Size: 17.3 KB (17329 bytes)  
		MIME: application/vnd.in-toto+json

## `influxdb:3.11.10-core`

```console
$ docker pull influxdb@sha256:6ebc4b15fa3b18897a2c48c7a3b85b3af1b71327de305529ee2c11daf15789f1
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `influxdb:3.11.10-core` - linux; amd64

```console
$ docker pull influxdb@sha256:69d689050b3b43a9ae9a4c1c1a0e59d33598788f9eecab7cbaa676bc4a980eb3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **151.8 MB (151768954 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4ae4eb335b5a5d0c8d1720d9a1e2716781ff80f1402a2244e9a4b7b49898effe`
-	Entrypoint: `["\/usr\/bin\/entrypoint.sh"]`
-	Default Command: `["influxdb3","serve"]`

```dockerfile
# Mon, 23 Nov 2026 10:52:26 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:52:26 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:52:26 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:52:29 GMT
ADD file:99999b0090aa60eb32b002ac67315dd17be1a25f6e9314695ee8096a19cd8146 in / 
# Mon, 23 Nov 2026 10:52:29 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:15:52 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         ca-certificates         curl         gettext-base         gnupg         libssl3 &&     rm -rf /var/lib/apt/lists* # buildkit
# Wed, 02 Dec 2026 05:15:52 GMT
RUN groupadd --gid 1500 influxdb3 &&     useradd  --uid 1500 --gid influxdb3 --shell /bin/bash --create-home influxdb3 &&     mkdir -p /var/lib/influxdb3              /usr/lib/influxdb3              /plugins # buildkit
# Wed, 02 Dec 2026 05:16:01 GMT
ENV INFLUXDB_VERSION=3.11.10
# Wed, 02 Dec 2026 05:16:01 GMT
RUN case "$(dpkg --print-architecture)" in         amd64) ARCH=amd64 ;;         arm64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     tar --strip-components 1 -C /usr/lib/influxdb3 -xvf "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     mv /usr/lib/influxdb3/influxdb3 /usr/bin/influxdb3 &&     chown -R influxdb3:influxdb3 /var/lib/influxdb3 /plugins &&     chown -R root:root /usr/lib/influxdb3 &&     rm  "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" # buildkit
# Wed, 02 Dec 2026 05:16:01 GMT
COPY entrypoint.sh /usr/bin/entrypoint.sh # buildkit
# Wed, 02 Dec 2026 05:16:01 GMT
USER influxdb3
# Wed, 02 Dec 2026 05:16:02 GMT
RUN mkdir ~/.influxdb3 # buildkit
# Wed, 02 Dec 2026 05:16:02 GMT
ENV INFLUXDB3_PLUGIN_DIR=/plugins
# Wed, 02 Dec 2026 05:16:02 GMT
ENV INFLUXDB3_DATA_DIR=/home/influxdb3/.influxdb3
# Wed, 02 Dec 2026 05:16:02 GMT
ENV INFLUXDB3_SERVE_INVOCATION_METHOD=docker-hub
# Wed, 02 Dec 2026 05:16:02 GMT
ENV INFLUXDB_IOX_DB_DIR=/var/lib/influxdb3
# Wed, 02 Dec 2026 05:16:02 GMT
ENV INFLUXDB3_LOG_FILTER=info
# Wed, 02 Dec 2026 05:16:02 GMT
EXPOSE map[8181/tcp:{}]
# Wed, 02 Dec 2026 05:16:02 GMT
ENTRYPOINT ["/usr/bin/entrypoint.sh"]
# Wed, 02 Dec 2026 05:16:02 GMT
CMD ["influxdb3" "serve"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f9c38d47e05dc1ea7a6f9f4c14b6d88a10975053b147c02d3e0ea23e68707946`  
		Last Modified: Wed, 02 Dec 2026 05:16:20 GMT  
		Size: 9.0 MB (9028650 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:33766f9b2926bdff921d9f61eb1efea5671a3ad74e5d82d50434bd4803d0b3b9`  
		Last Modified: Wed, 02 Dec 2026 05:16:20 GMT  
		Size: 3.7 KB (3652 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:03f42a43ecbfb66b37b6d6c6a20352fcf5c5fa026d065a4b327affc961151e21`  
		Last Modified: Wed, 02 Dec 2026 05:16:22 GMT  
		Size: 112.9 MB (112942164 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:256eb354f5bdf077b1ba352ff48fad0b4ad4e2fcae22c5935f34912013b23eae`  
		Last Modified: Wed, 02 Dec 2026 05:16:20 GMT  
		Size: 518.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d7434dc3eb20d4d49902fa513242701ede7b8ef92e68deeea515fcf6c6269cdc`  
		Last Modified: Wed, 02 Dec 2026 05:16:21 GMT  
		Size: 149.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:3.11.10-core` - unknown; unknown

```console
$ docker pull influxdb@sha256:4242e2a65d6b964f8c5f386e80745324ee386e61c1eb22c40fd49f8336a613d6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2319926 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d64250a47d798433dcb1a7eb7b091c9dc592240abfe78f94df6dc9125a83b4be`

```dockerfile
```

-	Layers:
	-	`sha256:7940eb2c5e4997824a232de76ac48fe2301ef77fc940d162861ecebb32addffe`  
		Last Modified: Wed, 02 Dec 2026 05:16:20 GMT  
		Size: 2.3 MB (2302878 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:887396c2b044c194c2843b454b104d29aa637fcde8f6f206ef467a58233f859a`  
		Last Modified: Wed, 02 Dec 2026 05:16:19 GMT  
		Size: 17.0 KB (17048 bytes)  
		MIME: application/vnd.in-toto+json

### `influxdb:3.11.10-core` - linux; arm64 variant v8

```console
$ docker pull influxdb@sha256:53fbf25631d988e29a8b2e81ab969f7311e01a3724b66dc5831e4d4b822d866a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **142.7 MB (142701087 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3debb8cb9c4fc5f79a043e5b618d7e923f283e6e8dc3fb9f737029986abc3c17`
-	Entrypoint: `["\/usr\/bin\/entrypoint.sh"]`
-	Default Command: `["influxdb3","serve"]`

```dockerfile
# Mon, 23 Nov 2026 10:53:45 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:53:45 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:53:45 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:53:48 GMT
ADD file:5d9d432b7493eecc31fc5397e52d363328aa43879d40a60f39926d69b387e98a in / 
# Mon, 23 Nov 2026 10:53:48 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:15:42 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         ca-certificates         curl         gettext-base         gnupg         libssl3 &&     rm -rf /var/lib/apt/lists* # buildkit
# Wed, 02 Dec 2026 05:15:42 GMT
RUN groupadd --gid 1500 influxdb3 &&     useradd  --uid 1500 --gid influxdb3 --shell /bin/bash --create-home influxdb3 &&     mkdir -p /var/lib/influxdb3              /usr/lib/influxdb3              /plugins # buildkit
# Wed, 02 Dec 2026 05:15:49 GMT
ENV INFLUXDB_VERSION=3.11.10
# Wed, 02 Dec 2026 05:15:49 GMT
RUN case "$(dpkg --print-architecture)" in         amd64) ARCH=amd64 ;;         arm64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     tar --strip-components 1 -C /usr/lib/influxdb3 -xvf "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     mv /usr/lib/influxdb3/influxdb3 /usr/bin/influxdb3 &&     chown -R influxdb3:influxdb3 /var/lib/influxdb3 /plugins &&     chown -R root:root /usr/lib/influxdb3 &&     rm  "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" # buildkit
# Wed, 02 Dec 2026 05:15:49 GMT
COPY entrypoint.sh /usr/bin/entrypoint.sh # buildkit
# Wed, 02 Dec 2026 05:15:49 GMT
USER influxdb3
# Wed, 02 Dec 2026 05:15:49 GMT
RUN mkdir ~/.influxdb3 # buildkit
# Wed, 02 Dec 2026 05:15:49 GMT
ENV INFLUXDB3_PLUGIN_DIR=/plugins
# Wed, 02 Dec 2026 05:15:49 GMT
ENV INFLUXDB3_DATA_DIR=/home/influxdb3/.influxdb3
# Wed, 02 Dec 2026 05:15:49 GMT
ENV INFLUXDB3_SERVE_INVOCATION_METHOD=docker-hub
# Wed, 02 Dec 2026 05:15:49 GMT
ENV INFLUXDB_IOX_DB_DIR=/var/lib/influxdb3
# Wed, 02 Dec 2026 05:15:49 GMT
ENV INFLUXDB3_LOG_FILTER=info
# Wed, 02 Dec 2026 05:15:49 GMT
EXPOSE map[8181/tcp:{}]
# Wed, 02 Dec 2026 05:15:49 GMT
ENTRYPOINT ["/usr/bin/entrypoint.sh"]
# Wed, 02 Dec 2026 05:15:49 GMT
CMD ["influxdb3" "serve"]
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5d81fc0224a9e172820ebd3391137a4c41b3ab28a8a98479322bb47a248183f2`  
		Last Modified: Wed, 02 Dec 2026 05:16:06 GMT  
		Size: 8.9 MB (8897808 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9b5e18aa76eb9885b983df663d3a8708f1f2a3f0ee4834eaa37b16672df29c81`  
		Last Modified: Wed, 02 Dec 2026 05:16:05 GMT  
		Size: 3.6 KB (3648 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:66f3b295fa850c22c75a62ab8877e90b8845eb321ffcc91f32be99ae8b6de1b2`  
		Last Modified: Wed, 02 Dec 2026 05:16:09 GMT  
		Size: 104.8 MB (104834584 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ae27315ab19c7f4ff5e9f3be2cacb0501fd5e77b4b4722c758269699815feef`  
		Last Modified: Wed, 02 Dec 2026 05:16:06 GMT  
		Size: 518.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3d655427878b1d77ec01d57e7aaabcc174b1a4aa650d97da2b69e7eddd05c40e`  
		Last Modified: Wed, 02 Dec 2026 05:16:07 GMT  
		Size: 150.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:3.11.10-core` - unknown; unknown

```console
$ docker pull influxdb@sha256:87ea94122a39e1823a5342d7c4a112b9c4ee89c44a3ce93cf92d8283f0c97efa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2321110 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9cb465cffe444beb293fed55e98657df58e3607c3398a0ca9bfb8531dcb6aee4`

```dockerfile
```

-	Layers:
	-	`sha256:8eaaef711e60dafbf5ef7a9206967cce563249c12bcd268f6bbb48be3fdf9317`  
		Last Modified: Wed, 02 Dec 2026 05:16:06 GMT  
		Size: 2.3 MB (2303936 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bbd87b0837c5caf4a470abd73ae6d6579049f69b228e00cbac767e8a860299cf`  
		Last Modified: Wed, 02 Dec 2026 05:16:06 GMT  
		Size: 17.2 KB (17174 bytes)  
		MIME: application/vnd.in-toto+json

## `influxdb:3.11.10-enterprise`

```console
$ docker pull influxdb@sha256:dd54a22b7039d5f7489a3dada27c423da24a2ea862f43eb698217c8deb3b2a11
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `influxdb:3.11.10-enterprise` - linux; amd64

```console
$ docker pull influxdb@sha256:3118600e04f1b77c47737da2819211a86d5097263d097a3ee4728b411ed5a90f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **186.7 MB (186727211 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:388f16468e91774f1ff02be57c7e277f41bb94bd46e8d42d3cf1e491974586d0`
-	Entrypoint: `["\/usr\/bin\/entrypoint.sh"]`
-	Default Command: `["influxdb3","serve"]`

```dockerfile
# Mon, 23 Nov 2026 10:52:26 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:52:26 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:52:26 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:52:29 GMT
ADD file:99999b0090aa60eb32b002ac67315dd17be1a25f6e9314695ee8096a19cd8146 in / 
# Mon, 23 Nov 2026 10:52:29 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:15:55 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         ca-certificates         curl         gettext-base         gnupg         libssl3 &&     rm -rf /var/lib/apt/lists* # buildkit
# Wed, 02 Dec 2026 05:15:55 GMT
RUN groupadd --gid 1500 influxdb3 &&     useradd  --uid 1500 --gid influxdb3 --shell /bin/bash --create-home influxdb3 &&     mkdir -p /var/lib/influxdb3              /usr/lib/influxdb3              /plugins # buildkit
# Wed, 02 Dec 2026 05:16:06 GMT
ENV INFLUXDB_VERSION=3.11.10
# Wed, 02 Dec 2026 05:16:06 GMT
RUN case "$(dpkg --print-architecture)" in         amd64) ARCH=amd64 ;;         arm64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     tar --strip-components 1 -C /usr/lib/influxdb3 -xvf "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     mv /usr/lib/influxdb3/influxdb3 /usr/bin/influxdb3 &&     chown -R influxdb3:influxdb3 /var/lib/influxdb3 /plugins &&     chown -R root:root /usr/lib/influxdb3 &&     rm  "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" # buildkit
# Wed, 02 Dec 2026 05:16:06 GMT
COPY entrypoint.sh /usr/bin/entrypoint.sh # buildkit
# Wed, 02 Dec 2026 05:16:06 GMT
USER influxdb3
# Wed, 02 Dec 2026 05:16:06 GMT
RUN mkdir ~/.influxdb3 # buildkit
# Wed, 02 Dec 2026 05:16:06 GMT
ENV INFLUXDB3_PLUGIN_DIR=/plugins
# Wed, 02 Dec 2026 05:16:06 GMT
ENV INFLUXDB3_DATA_DIR=/home/influxdb3/.influxdb3
# Wed, 02 Dec 2026 05:16:06 GMT
ENV INFLUXDB3_SERVE_INVOCATION_METHOD=docker-hub
# Wed, 02 Dec 2026 05:16:06 GMT
ENV INFLUXDB_IOX_DB_DIR=/var/lib/influxdb3
# Wed, 02 Dec 2026 05:16:06 GMT
ENV INFLUXDB3_LOG_FILTER=info
# Wed, 02 Dec 2026 05:16:06 GMT
EXPOSE map[8181/tcp:{}]
# Wed, 02 Dec 2026 05:16:06 GMT
ENTRYPOINT ["/usr/bin/entrypoint.sh"]
# Wed, 02 Dec 2026 05:16:06 GMT
CMD ["influxdb3" "serve"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:461af43f6c1cf30156602b1b2cd491f841af555189564d3d89a7f7b176526fc4`  
		Last Modified: Wed, 02 Dec 2026 05:16:29 GMT  
		Size: 9.0 MB (9028581 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0487094873f4edb283fd55ee2dbda9ff05ef141e6d5ff7b708ee22714677eb88`  
		Last Modified: Wed, 02 Dec 2026 05:16:29 GMT  
		Size: 3.7 KB (3653 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d1acb40ed9fb6f46758f6fcd68d06260025608aefa3907283fa25fe212d12b10`  
		Last Modified: Wed, 02 Dec 2026 05:16:32 GMT  
		Size: 147.9 MB (147900487 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:54e5443a37118fd66068bed007ab3224b2c9e3a13679df8176e96cc09011bc1e`  
		Last Modified: Wed, 02 Dec 2026 05:16:29 GMT  
		Size: 520.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6f2799d5a47883b1e2256fcc978c81f2f09a617acb12cc0ad02b33af1f152e03`  
		Last Modified: Wed, 02 Dec 2026 05:16:30 GMT  
		Size: 149.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:3.11.10-enterprise` - unknown; unknown

```console
$ docker pull influxdb@sha256:1748fd04f35eb7109e96c11e98c1ac6336f26fbf11715689ce6d9b40dbe1d978
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2320106 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:119e7831685e2705762aac8ca96851ef01371756410418ea8d07892f9fdf6533`

```dockerfile
```

-	Layers:
	-	`sha256:f3806018f8a65d307592850555ca87c6831d8a4ced9054c5aa52230be9124b8f`  
		Last Modified: Wed, 02 Dec 2026 05:16:29 GMT  
		Size: 2.3 MB (2302902 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:19e5bed5a9074ecbe605bd96a78ef54b1dfe1fa4eaaba64bb6322263feaa9d9a`  
		Last Modified: Wed, 02 Dec 2026 05:16:29 GMT  
		Size: 17.2 KB (17204 bytes)  
		MIME: application/vnd.in-toto+json

### `influxdb:3.11.10-enterprise` - linux; arm64 variant v8

```console
$ docker pull influxdb@sha256:dee99fe95f0a4b1cc0dba782565fad67c32da835f9e95e367d18d49a3a619ccc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **177.0 MB (176956153 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:adbfba71e6a12e2f3b0982c456848c250577242a50d1d3ad57bd617d4b870d09`
-	Entrypoint: `["\/usr\/bin\/entrypoint.sh"]`
-	Default Command: `["influxdb3","serve"]`

```dockerfile
# Mon, 23 Nov 2026 10:53:45 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:53:45 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:53:45 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:53:48 GMT
ADD file:5d9d432b7493eecc31fc5397e52d363328aa43879d40a60f39926d69b387e98a in / 
# Mon, 23 Nov 2026 10:53:48 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:15:48 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         ca-certificates         curl         gettext-base         gnupg         libssl3 &&     rm -rf /var/lib/apt/lists* # buildkit
# Wed, 02 Dec 2026 05:15:49 GMT
RUN groupadd --gid 1500 influxdb3 &&     useradd  --uid 1500 --gid influxdb3 --shell /bin/bash --create-home influxdb3 &&     mkdir -p /var/lib/influxdb3              /usr/lib/influxdb3              /plugins # buildkit
# Wed, 02 Dec 2026 05:15:57 GMT
ENV INFLUXDB_VERSION=3.11.10
# Wed, 02 Dec 2026 05:15:57 GMT
RUN case "$(dpkg --print-architecture)" in         amd64) ARCH=amd64 ;;         arm64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     tar --strip-components 1 -C /usr/lib/influxdb3 -xvf "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     mv /usr/lib/influxdb3/influxdb3 /usr/bin/influxdb3 &&     chown -R influxdb3:influxdb3 /var/lib/influxdb3 /plugins &&     chown -R root:root /usr/lib/influxdb3 &&     rm  "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" # buildkit
# Wed, 02 Dec 2026 05:15:57 GMT
COPY entrypoint.sh /usr/bin/entrypoint.sh # buildkit
# Wed, 02 Dec 2026 05:15:57 GMT
USER influxdb3
# Wed, 02 Dec 2026 05:15:57 GMT
RUN mkdir ~/.influxdb3 # buildkit
# Wed, 02 Dec 2026 05:15:57 GMT
ENV INFLUXDB3_PLUGIN_DIR=/plugins
# Wed, 02 Dec 2026 05:15:57 GMT
ENV INFLUXDB3_DATA_DIR=/home/influxdb3/.influxdb3
# Wed, 02 Dec 2026 05:15:57 GMT
ENV INFLUXDB3_SERVE_INVOCATION_METHOD=docker-hub
# Wed, 02 Dec 2026 05:15:57 GMT
ENV INFLUXDB_IOX_DB_DIR=/var/lib/influxdb3
# Wed, 02 Dec 2026 05:15:57 GMT
ENV INFLUXDB3_LOG_FILTER=info
# Wed, 02 Dec 2026 05:15:57 GMT
EXPOSE map[8181/tcp:{}]
# Wed, 02 Dec 2026 05:15:57 GMT
ENTRYPOINT ["/usr/bin/entrypoint.sh"]
# Wed, 02 Dec 2026 05:15:57 GMT
CMD ["influxdb3" "serve"]
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5860c0d77524508bfccc35231f34aff6d4e5185e6fbf33c2c073eb02fdbff52c`  
		Last Modified: Wed, 02 Dec 2026 05:16:16 GMT  
		Size: 8.9 MB (8897796 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d36331d82382c29a0788242003a7a2ae03df65081304c15528efa1ce6a22bcb7`  
		Last Modified: Wed, 02 Dec 2026 05:16:16 GMT  
		Size: 3.6 KB (3650 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62966cda12990f5499fec870cf811b4c070a5664eafd8a88eee37a6ac61f843a`  
		Last Modified: Wed, 02 Dec 2026 05:16:19 GMT  
		Size: 139.1 MB (139089664 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:59e9b017a7519df561a05a82c9c0ed4a2e36e99dabd3fb1de059c360231e5800`  
		Last Modified: Wed, 02 Dec 2026 05:16:16 GMT  
		Size: 515.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:17d6551e4324e4692ff277f1218e4401741a612b9ab56d7f9e0fced2eb5481b4`  
		Last Modified: Wed, 02 Dec 2026 05:16:17 GMT  
		Size: 149.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:3.11.10-enterprise` - unknown; unknown

```console
$ docker pull influxdb@sha256:15168312c902945cf129fbe8fc13d638f0647cbe00675f5cd9d3c84caace9a8c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2321289 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c163ca96c890657e08b5ad418976819b6b3602a2473c51e0dff610a4122149cb`

```dockerfile
```

-	Layers:
	-	`sha256:d23b7266697e6d1a71852ed97f8dc24ef68ffa5b0b613f7873a1e5909bab6f3c`  
		Last Modified: Wed, 02 Dec 2026 05:16:16 GMT  
		Size: 2.3 MB (2303960 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2b44efe596ca6c96e9c1961a39f1b5168904d4bb2686925fbe5e00d6279e8c1d`  
		Last Modified: Wed, 02 Dec 2026 05:16:16 GMT  
		Size: 17.3 KB (17329 bytes)  
		MIME: application/vnd.in-toto+json

## `influxdb:3.12-core`

```console
$ docker pull influxdb@sha256:f8cd424eff20b584ce41b1ee72959261c4d1b700d2a97c0d21ff1b173b9b1b81
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `influxdb:3.12-core` - linux; amd64

```console
$ docker pull influxdb@sha256:9788c9100e0b53a6510214f8891648a6e71b7e088810ba4aa7fda89e0cfc6004
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **158.7 MB (158748703 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9e152306936322fe91ba3cbd493cbbe8ffda984fb36c3cf908614fe1a8badfaf`
-	Entrypoint: `["\/usr\/bin\/entrypoint.sh"]`
-	Default Command: `["influxdb3","serve"]`

```dockerfile
# Mon, 23 Nov 2026 10:52:26 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:52:26 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:52:26 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:52:29 GMT
ADD file:99999b0090aa60eb32b002ac67315dd17be1a25f6e9314695ee8096a19cd8146 in / 
# Mon, 23 Nov 2026 10:52:29 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:16:01 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         ca-certificates         curl         gettext-base         gnupg         libssl3 &&     rm -rf /var/lib/apt/lists* # buildkit
# Wed, 02 Dec 2026 05:16:01 GMT
RUN groupadd --gid 1500 influxdb3 &&     useradd  --uid 1500 --gid influxdb3 --shell /bin/bash --create-home influxdb3 &&     mkdir -p /var/lib/influxdb3              /usr/lib/influxdb3              /plugins # buildkit
# Wed, 02 Dec 2026 05:16:07 GMT
ENV INFLUXDB_VERSION=3.12.3
# Wed, 02 Dec 2026 05:16:07 GMT
RUN case "$(dpkg --print-architecture)" in         amd64) ARCH=amd64 ;;         arm64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     tar --strip-components 1 -C /usr/lib/influxdb3 -xvf "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     mv /usr/lib/influxdb3/influxdb3 /usr/bin/influxdb3 &&     chown -R influxdb3:influxdb3 /var/lib/influxdb3 /plugins &&     chown -R root:root /usr/lib/influxdb3 &&     rm  "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" # buildkit
# Wed, 02 Dec 2026 05:16:07 GMT
COPY entrypoint.sh /usr/bin/entrypoint.sh # buildkit
# Wed, 02 Dec 2026 05:16:07 GMT
USER influxdb3
# Wed, 02 Dec 2026 05:16:07 GMT
RUN mkdir ~/.influxdb3 # buildkit
# Wed, 02 Dec 2026 05:16:07 GMT
ENV INFLUXDB3_PLUGIN_DIR=/plugins
# Wed, 02 Dec 2026 05:16:07 GMT
ENV INFLUXDB3_DATA_DIR=/home/influxdb3/.influxdb3
# Wed, 02 Dec 2026 05:16:07 GMT
ENV INFLUXDB3_SERVE_INVOCATION_METHOD=docker-hub
# Wed, 02 Dec 2026 05:16:07 GMT
ENV INFLUXDB_IOX_DB_DIR=/var/lib/influxdb3
# Wed, 02 Dec 2026 05:16:07 GMT
ENV INFLUXDB3_LOG_FILTER=info
# Wed, 02 Dec 2026 05:16:07 GMT
EXPOSE map[8181/tcp:{}]
# Wed, 02 Dec 2026 05:16:07 GMT
ENTRYPOINT ["/usr/bin/entrypoint.sh"]
# Wed, 02 Dec 2026 05:16:07 GMT
CMD ["influxdb3" "serve"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7510148516f448cf9596176bafda5b46b39a0c1eb744307d0bf7fce80002f15c`  
		Last Modified: Wed, 02 Dec 2026 05:16:26 GMT  
		Size: 9.0 MB (9028608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:891e6e2b1af31f941a9a46fb6a2f9d358d725a8827ca72ab3bb9469f36776924`  
		Last Modified: Wed, 02 Dec 2026 05:16:26 GMT  
		Size: 3.7 KB (3651 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a0bfb520693e295fe41ee99bad1b858046c688fee02bbb38ed5f792cd9f1ae67`  
		Last Modified: Wed, 02 Dec 2026 05:16:29 GMT  
		Size: 119.9 MB (119921954 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67e96a11bf0cc53eb4010ba88550675d20cf61a87a3ae50a9dc17551013e30f3`  
		Last Modified: Wed, 02 Dec 2026 05:16:25 GMT  
		Size: 519.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5c1854e89b93f6228168a88ecf8c3158d5fef5cdd9b18a36954e249233be9676`  
		Last Modified: Wed, 02 Dec 2026 05:16:27 GMT  
		Size: 150.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:3.12-core` - unknown; unknown

```console
$ docker pull influxdb@sha256:2e7a46befc444a372d8a4212a5c0d1d2ff06109906c4232cde34bb3a2ccb8109
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2321117 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a55a6bd9ade8c84bfa5fb66f511c31b44b5f8ddb3040a0c7886e6efa1476d8a3`

```dockerfile
```

-	Layers:
	-	`sha256:89ca30b16176f5583c18aaf174d7982b8811e6e3be765faf0ebe433cdad68e98`  
		Last Modified: Wed, 02 Dec 2026 05:16:26 GMT  
		Size: 2.3 MB (2303476 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ed00f7912d90ec36c10fdf23e0ea28664cf5a3eb242ca21ec40c626665861396`  
		Last Modified: Wed, 02 Dec 2026 05:16:25 GMT  
		Size: 17.6 KB (17641 bytes)  
		MIME: application/vnd.in-toto+json

### `influxdb:3.12-core` - linux; arm64 variant v8

```console
$ docker pull influxdb@sha256:d8547395d634f1146a7a031877853c6550ba05035f6305022c98af4ea3898a8a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **148.2 MB (148209945 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b357684b866b72215e7080111b65e32a7cd35b259e13cb38056b1e8c113716d3`
-	Entrypoint: `["\/usr\/bin\/entrypoint.sh"]`
-	Default Command: `["influxdb3","serve"]`

```dockerfile
# Mon, 23 Nov 2026 10:53:45 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:53:45 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:53:45 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:53:48 GMT
ADD file:5d9d432b7493eecc31fc5397e52d363328aa43879d40a60f39926d69b387e98a in / 
# Mon, 23 Nov 2026 10:53:48 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:15:54 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         ca-certificates         curl         gettext-base         gnupg         libssl3 &&     rm -rf /var/lib/apt/lists* # buildkit
# Wed, 02 Dec 2026 05:15:54 GMT
RUN groupadd --gid 1500 influxdb3 &&     useradd  --uid 1500 --gid influxdb3 --shell /bin/bash --create-home influxdb3 &&     mkdir -p /var/lib/influxdb3              /usr/lib/influxdb3              /plugins # buildkit
# Wed, 02 Dec 2026 05:16:01 GMT
ENV INFLUXDB_VERSION=3.12.3
# Wed, 02 Dec 2026 05:16:01 GMT
RUN case "$(dpkg --print-architecture)" in         amd64) ARCH=amd64 ;;         arm64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     tar --strip-components 1 -C /usr/lib/influxdb3 -xvf "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     mv /usr/lib/influxdb3/influxdb3 /usr/bin/influxdb3 &&     chown -R influxdb3:influxdb3 /var/lib/influxdb3 /plugins &&     chown -R root:root /usr/lib/influxdb3 &&     rm  "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" # buildkit
# Wed, 02 Dec 2026 05:16:01 GMT
COPY entrypoint.sh /usr/bin/entrypoint.sh # buildkit
# Wed, 02 Dec 2026 05:16:01 GMT
USER influxdb3
# Wed, 02 Dec 2026 05:16:01 GMT
RUN mkdir ~/.influxdb3 # buildkit
# Wed, 02 Dec 2026 05:16:01 GMT
ENV INFLUXDB3_PLUGIN_DIR=/plugins
# Wed, 02 Dec 2026 05:16:01 GMT
ENV INFLUXDB3_DATA_DIR=/home/influxdb3/.influxdb3
# Wed, 02 Dec 2026 05:16:01 GMT
ENV INFLUXDB3_SERVE_INVOCATION_METHOD=docker-hub
# Wed, 02 Dec 2026 05:16:01 GMT
ENV INFLUXDB_IOX_DB_DIR=/var/lib/influxdb3
# Wed, 02 Dec 2026 05:16:01 GMT
ENV INFLUXDB3_LOG_FILTER=info
# Wed, 02 Dec 2026 05:16:01 GMT
EXPOSE map[8181/tcp:{}]
# Wed, 02 Dec 2026 05:16:01 GMT
ENTRYPOINT ["/usr/bin/entrypoint.sh"]
# Wed, 02 Dec 2026 05:16:01 GMT
CMD ["influxdb3" "serve"]
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:91feeb04cc7ead04eb70c7d42532e1bd6df99c158c659b6969c09ffa5ed1ffd6`  
		Last Modified: Wed, 02 Dec 2026 05:16:19 GMT  
		Size: 8.9 MB (8897786 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:599e7d5aace1fe183ed1618ad3ae9bf23cfe49fa864c7ecc61c75e116e2d28af`  
		Last Modified: Wed, 02 Dec 2026 05:16:18 GMT  
		Size: 3.7 KB (3652 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:86f525d84b087666de4712c7971f36cbcbbfb983d1ce4916831440a28b18a3c5`  
		Last Modified: Wed, 02 Dec 2026 05:16:21 GMT  
		Size: 110.3 MB (110343463 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9c54ae4efe65f54fab1664a609165971c19af5d490d5d049d06d206fe4799308`  
		Last Modified: Wed, 02 Dec 2026 05:16:19 GMT  
		Size: 516.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:211cb845a8c6b7b4b0eb93b8972d9fa392172ea0b023899b45d6aad83af740ce`  
		Last Modified: Wed, 02 Dec 2026 05:16:20 GMT  
		Size: 149.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:3.12-core` - unknown; unknown

```console
$ docker pull influxdb@sha256:1028768b5e56a00ce229027cea90fd2206ea2c6a26f27b17e1ea2160290e9e6c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2322348 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8ca70f51cf6018daab35c3acf9a541faf3b1eaf159246614a68f9d735ed01c2b`

```dockerfile
```

-	Layers:
	-	`sha256:0d7b6bcd967f8a24f9d0cb5647287e5adbeeb3828f9f3aecf46d227be391efc5`  
		Last Modified: Wed, 02 Dec 2026 05:16:19 GMT  
		Size: 2.3 MB (2304558 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:909be11a0534968009ab6abe230aaa54fdf2ed46ff7503d49e8e1c0d65bfc297`  
		Last Modified: Wed, 02 Dec 2026 05:16:18 GMT  
		Size: 17.8 KB (17790 bytes)  
		MIME: application/vnd.in-toto+json

## `influxdb:3.12-enterprise`

```console
$ docker pull influxdb@sha256:b9cd87f594f259d0c06b0cc019285d5fa87e2833d9ed93fe7abc8e4fb45b03d2
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `influxdb:3.12-enterprise` - linux; amd64

```console
$ docker pull influxdb@sha256:8420a1f369f041dd17e5d846a4bb84767ffcd0aa558b8abe0d5087407b4c2530
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **207.1 MB (207065779 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fc4b71fb57d524a6aeaf266f2286a84cffe29d3b62af55273774fb9678d6f8a6`
-	Entrypoint: `["\/usr\/bin\/entrypoint.sh"]`
-	Default Command: `["influxdb3","serve"]`

```dockerfile
# Mon, 23 Nov 2026 10:52:26 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:52:26 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:52:26 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:52:29 GMT
ADD file:99999b0090aa60eb32b002ac67315dd17be1a25f6e9314695ee8096a19cd8146 in / 
# Mon, 23 Nov 2026 10:52:29 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:16:05 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         ca-certificates         curl         gettext-base         gnupg         libssl3 &&     rm -rf /var/lib/apt/lists* # buildkit
# Wed, 02 Dec 2026 05:16:05 GMT
RUN groupadd --gid 1500 influxdb3 &&     useradd  --uid 1500 --gid influxdb3 --shell /bin/bash --create-home influxdb3 &&     mkdir -p /var/lib/influxdb3              /usr/lib/influxdb3              /plugins # buildkit
# Wed, 02 Dec 2026 05:16:16 GMT
ENV INFLUXDB_VERSION=3.12.3
# Wed, 02 Dec 2026 05:16:16 GMT
RUN case "$(dpkg --print-architecture)" in         amd64) ARCH=amd64 ;;         arm64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     tar --strip-components 1 -C /usr/lib/influxdb3 -xvf "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     mv /usr/lib/influxdb3/influxdb3 /usr/bin/influxdb3 &&     chown -R influxdb3:influxdb3 /var/lib/influxdb3 /plugins &&     chown -R root:root /usr/lib/influxdb3 &&     rm  "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" # buildkit
# Wed, 02 Dec 2026 05:16:16 GMT
COPY entrypoint.sh /usr/bin/entrypoint.sh # buildkit
# Wed, 02 Dec 2026 05:16:16 GMT
USER influxdb3
# Wed, 02 Dec 2026 05:16:16 GMT
RUN mkdir ~/.influxdb3 # buildkit
# Wed, 02 Dec 2026 05:16:16 GMT
ENV INFLUXDB3_PLUGIN_DIR=/plugins
# Wed, 02 Dec 2026 05:16:16 GMT
ENV INFLUXDB3_DATA_DIR=/home/influxdb3/.influxdb3
# Wed, 02 Dec 2026 05:16:16 GMT
ENV INFLUXDB3_SERVE_INVOCATION_METHOD=docker-hub
# Wed, 02 Dec 2026 05:16:16 GMT
ENV INFLUXDB_IOX_DB_DIR=/var/lib/influxdb3
# Wed, 02 Dec 2026 05:16:16 GMT
ENV INFLUXDB3_LOG_FILTER=info
# Wed, 02 Dec 2026 05:16:16 GMT
EXPOSE map[8181/tcp:{}]
# Wed, 02 Dec 2026 05:16:16 GMT
ENTRYPOINT ["/usr/bin/entrypoint.sh"]
# Wed, 02 Dec 2026 05:16:16 GMT
CMD ["influxdb3" "serve"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eef416177e0ec7527665901986b1026395a74313f9b0ec71e49d3db55844d34a`  
		Last Modified: Wed, 02 Dec 2026 05:16:40 GMT  
		Size: 9.0 MB (9028611 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:26777ee32346301f59084435de9aafbf4e2f400b226580c15f9754f08e7ffe42`  
		Last Modified: Wed, 02 Dec 2026 05:16:39 GMT  
		Size: 3.7 KB (3651 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cc98c2dff63e4630033d64a636892f9bc15b9d116eca10feedc1c0f4458f5376`  
		Last Modified: Wed, 02 Dec 2026 05:16:43 GMT  
		Size: 168.2 MB (168239028 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ac1a6712068ef5f2197548e05c53dd3d0c35aa91deb0998abe9658938176b0de`  
		Last Modified: Wed, 02 Dec 2026 05:16:40 GMT  
		Size: 520.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c377acdc776fec5328b82827e68cb26d0d4bfcbcb744d0b4f46b7ccf629d4c0a`  
		Last Modified: Wed, 02 Dec 2026 05:16:41 GMT  
		Size: 148.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:3.12-enterprise` - unknown; unknown

```console
$ docker pull influxdb@sha256:83343216b739e5fc50507a79cad53b290d06cfd2d94761f69cef13675cb18195
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2321345 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:af9bd4ec96587e998606617999c1dac86a3547ebfbd52055931761983fdedeb2`

```dockerfile
```

-	Layers:
	-	`sha256:bec80fe78f7252c71d3ea6f1a962fbde9ffc958f6410a1a314bad144a8d94ca0`  
		Last Modified: Wed, 02 Dec 2026 05:16:40 GMT  
		Size: 2.3 MB (2303524 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e98b23bbbf4643e90e1e1f1de9163921815c9df654e318ad0f0a3b246f549e5c`  
		Last Modified: Wed, 02 Dec 2026 05:16:39 GMT  
		Size: 17.8 KB (17821 bytes)  
		MIME: application/vnd.in-toto+json

### `influxdb:3.12-enterprise` - linux; arm64 variant v8

```console
$ docker pull influxdb@sha256:f5e6d693e7a55762e165a4fe01e697919a473a6591cba1d87529be6d534e5b71
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **194.3 MB (194288932 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3901aa4aae8180e63fdbf09cff1f3cf5dfe5504fe0174f75d2aa0986e65f815c`
-	Entrypoint: `["\/usr\/bin\/entrypoint.sh"]`
-	Default Command: `["influxdb3","serve"]`

```dockerfile
# Mon, 23 Nov 2026 10:53:45 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:53:45 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:53:45 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:53:48 GMT
ADD file:5d9d432b7493eecc31fc5397e52d363328aa43879d40a60f39926d69b387e98a in / 
# Mon, 23 Nov 2026 10:53:48 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:16:07 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         ca-certificates         curl         gettext-base         gnupg         libssl3 &&     rm -rf /var/lib/apt/lists* # buildkit
# Wed, 02 Dec 2026 05:16:07 GMT
RUN groupadd --gid 1500 influxdb3 &&     useradd  --uid 1500 --gid influxdb3 --shell /bin/bash --create-home influxdb3 &&     mkdir -p /var/lib/influxdb3              /usr/lib/influxdb3              /plugins # buildkit
# Wed, 02 Dec 2026 05:16:17 GMT
ENV INFLUXDB_VERSION=3.12.3
# Wed, 02 Dec 2026 05:16:17 GMT
RUN case "$(dpkg --print-architecture)" in         amd64) ARCH=amd64 ;;         arm64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     tar --strip-components 1 -C /usr/lib/influxdb3 -xvf "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     mv /usr/lib/influxdb3/influxdb3 /usr/bin/influxdb3 &&     chown -R influxdb3:influxdb3 /var/lib/influxdb3 /plugins &&     chown -R root:root /usr/lib/influxdb3 &&     rm  "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" # buildkit
# Wed, 02 Dec 2026 05:16:17 GMT
COPY entrypoint.sh /usr/bin/entrypoint.sh # buildkit
# Wed, 02 Dec 2026 05:16:17 GMT
USER influxdb3
# Wed, 02 Dec 2026 05:16:17 GMT
RUN mkdir ~/.influxdb3 # buildkit
# Wed, 02 Dec 2026 05:16:17 GMT
ENV INFLUXDB3_PLUGIN_DIR=/plugins
# Wed, 02 Dec 2026 05:16:17 GMT
ENV INFLUXDB3_DATA_DIR=/home/influxdb3/.influxdb3
# Wed, 02 Dec 2026 05:16:17 GMT
ENV INFLUXDB3_SERVE_INVOCATION_METHOD=docker-hub
# Wed, 02 Dec 2026 05:16:17 GMT
ENV INFLUXDB_IOX_DB_DIR=/var/lib/influxdb3
# Wed, 02 Dec 2026 05:16:17 GMT
ENV INFLUXDB3_LOG_FILTER=info
# Wed, 02 Dec 2026 05:16:17 GMT
EXPOSE map[8181/tcp:{}]
# Wed, 02 Dec 2026 05:16:17 GMT
ENTRYPOINT ["/usr/bin/entrypoint.sh"]
# Wed, 02 Dec 2026 05:16:17 GMT
CMD ["influxdb3" "serve"]
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff220faaf8740b4daf457af6ff01f90ea04d126c9dd5ffc7c5b6f0d1b2a2056f`  
		Last Modified: Wed, 02 Dec 2026 05:16:39 GMT  
		Size: 8.9 MB (8897780 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e7bf19b5f6b9af999770a736790f85fab95ed87606dddbbc72d06ccbe7e3c92`  
		Last Modified: Wed, 02 Dec 2026 05:16:38 GMT  
		Size: 3.6 KB (3650 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:85eee001e377a8691d21feb8ab165d83aa5b37309f6a2296ff6501caf6a19385`  
		Last Modified: Wed, 02 Dec 2026 05:16:42 GMT  
		Size: 156.4 MB (156422457 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:36acf43c91318e75a1ffbe056452617302c2dca0d0eb27075f628e9bccc178d5`  
		Last Modified: Wed, 02 Dec 2026 05:16:38 GMT  
		Size: 517.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8bba347296e0cd33f6831d43a7c915555bc8da1243d3daab3e4dbe5c0fc8b58b`  
		Last Modified: Wed, 02 Dec 2026 05:16:39 GMT  
		Size: 149.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:3.12-enterprise` - unknown; unknown

```console
$ docker pull influxdb@sha256:4fbf6fe8bd47f4cb7f55e8be34f7d08c3969ce18189af67cdc7a0daa19bcb8ec
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2322576 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6341641908f3b7f3948c22f69ff2d2c7acab3d3ad2fe75342f045c6f1317f36b`

```dockerfile
```

-	Layers:
	-	`sha256:b79f07d8547e0b3d13427f4a629da9947875fd320fd9219126ebc3838fcaed05`  
		Last Modified: Wed, 02 Dec 2026 05:16:38 GMT  
		Size: 2.3 MB (2304606 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ab801446ef8b80389af659eedce1f967bd929c85932c72dc0e1fd6b06c03ee6d`  
		Last Modified: Wed, 02 Dec 2026 05:16:38 GMT  
		Size: 18.0 KB (17970 bytes)  
		MIME: application/vnd.in-toto+json

## `influxdb:3.12.3-core`

```console
$ docker pull influxdb@sha256:f8cd424eff20b584ce41b1ee72959261c4d1b700d2a97c0d21ff1b173b9b1b81
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `influxdb:3.12.3-core` - linux; amd64

```console
$ docker pull influxdb@sha256:9788c9100e0b53a6510214f8891648a6e71b7e088810ba4aa7fda89e0cfc6004
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **158.7 MB (158748703 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9e152306936322fe91ba3cbd493cbbe8ffda984fb36c3cf908614fe1a8badfaf`
-	Entrypoint: `["\/usr\/bin\/entrypoint.sh"]`
-	Default Command: `["influxdb3","serve"]`

```dockerfile
# Mon, 23 Nov 2026 10:52:26 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:52:26 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:52:26 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:52:29 GMT
ADD file:99999b0090aa60eb32b002ac67315dd17be1a25f6e9314695ee8096a19cd8146 in / 
# Mon, 23 Nov 2026 10:52:29 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:16:01 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         ca-certificates         curl         gettext-base         gnupg         libssl3 &&     rm -rf /var/lib/apt/lists* # buildkit
# Wed, 02 Dec 2026 05:16:01 GMT
RUN groupadd --gid 1500 influxdb3 &&     useradd  --uid 1500 --gid influxdb3 --shell /bin/bash --create-home influxdb3 &&     mkdir -p /var/lib/influxdb3              /usr/lib/influxdb3              /plugins # buildkit
# Wed, 02 Dec 2026 05:16:07 GMT
ENV INFLUXDB_VERSION=3.12.3
# Wed, 02 Dec 2026 05:16:07 GMT
RUN case "$(dpkg --print-architecture)" in         amd64) ARCH=amd64 ;;         arm64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     tar --strip-components 1 -C /usr/lib/influxdb3 -xvf "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     mv /usr/lib/influxdb3/influxdb3 /usr/bin/influxdb3 &&     chown -R influxdb3:influxdb3 /var/lib/influxdb3 /plugins &&     chown -R root:root /usr/lib/influxdb3 &&     rm  "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" # buildkit
# Wed, 02 Dec 2026 05:16:07 GMT
COPY entrypoint.sh /usr/bin/entrypoint.sh # buildkit
# Wed, 02 Dec 2026 05:16:07 GMT
USER influxdb3
# Wed, 02 Dec 2026 05:16:07 GMT
RUN mkdir ~/.influxdb3 # buildkit
# Wed, 02 Dec 2026 05:16:07 GMT
ENV INFLUXDB3_PLUGIN_DIR=/plugins
# Wed, 02 Dec 2026 05:16:07 GMT
ENV INFLUXDB3_DATA_DIR=/home/influxdb3/.influxdb3
# Wed, 02 Dec 2026 05:16:07 GMT
ENV INFLUXDB3_SERVE_INVOCATION_METHOD=docker-hub
# Wed, 02 Dec 2026 05:16:07 GMT
ENV INFLUXDB_IOX_DB_DIR=/var/lib/influxdb3
# Wed, 02 Dec 2026 05:16:07 GMT
ENV INFLUXDB3_LOG_FILTER=info
# Wed, 02 Dec 2026 05:16:07 GMT
EXPOSE map[8181/tcp:{}]
# Wed, 02 Dec 2026 05:16:07 GMT
ENTRYPOINT ["/usr/bin/entrypoint.sh"]
# Wed, 02 Dec 2026 05:16:07 GMT
CMD ["influxdb3" "serve"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7510148516f448cf9596176bafda5b46b39a0c1eb744307d0bf7fce80002f15c`  
		Last Modified: Wed, 02 Dec 2026 05:16:26 GMT  
		Size: 9.0 MB (9028608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:891e6e2b1af31f941a9a46fb6a2f9d358d725a8827ca72ab3bb9469f36776924`  
		Last Modified: Wed, 02 Dec 2026 05:16:26 GMT  
		Size: 3.7 KB (3651 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a0bfb520693e295fe41ee99bad1b858046c688fee02bbb38ed5f792cd9f1ae67`  
		Last Modified: Wed, 02 Dec 2026 05:16:29 GMT  
		Size: 119.9 MB (119921954 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67e96a11bf0cc53eb4010ba88550675d20cf61a87a3ae50a9dc17551013e30f3`  
		Last Modified: Wed, 02 Dec 2026 05:16:25 GMT  
		Size: 519.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5c1854e89b93f6228168a88ecf8c3158d5fef5cdd9b18a36954e249233be9676`  
		Last Modified: Wed, 02 Dec 2026 05:16:27 GMT  
		Size: 150.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:3.12.3-core` - unknown; unknown

```console
$ docker pull influxdb@sha256:2e7a46befc444a372d8a4212a5c0d1d2ff06109906c4232cde34bb3a2ccb8109
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2321117 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a55a6bd9ade8c84bfa5fb66f511c31b44b5f8ddb3040a0c7886e6efa1476d8a3`

```dockerfile
```

-	Layers:
	-	`sha256:89ca30b16176f5583c18aaf174d7982b8811e6e3be765faf0ebe433cdad68e98`  
		Last Modified: Wed, 02 Dec 2026 05:16:26 GMT  
		Size: 2.3 MB (2303476 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ed00f7912d90ec36c10fdf23e0ea28664cf5a3eb242ca21ec40c626665861396`  
		Last Modified: Wed, 02 Dec 2026 05:16:25 GMT  
		Size: 17.6 KB (17641 bytes)  
		MIME: application/vnd.in-toto+json

### `influxdb:3.12.3-core` - linux; arm64 variant v8

```console
$ docker pull influxdb@sha256:d8547395d634f1146a7a031877853c6550ba05035f6305022c98af4ea3898a8a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **148.2 MB (148209945 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b357684b866b72215e7080111b65e32a7cd35b259e13cb38056b1e8c113716d3`
-	Entrypoint: `["\/usr\/bin\/entrypoint.sh"]`
-	Default Command: `["influxdb3","serve"]`

```dockerfile
# Mon, 23 Nov 2026 10:53:45 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:53:45 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:53:45 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:53:48 GMT
ADD file:5d9d432b7493eecc31fc5397e52d363328aa43879d40a60f39926d69b387e98a in / 
# Mon, 23 Nov 2026 10:53:48 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:15:54 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         ca-certificates         curl         gettext-base         gnupg         libssl3 &&     rm -rf /var/lib/apt/lists* # buildkit
# Wed, 02 Dec 2026 05:15:54 GMT
RUN groupadd --gid 1500 influxdb3 &&     useradd  --uid 1500 --gid influxdb3 --shell /bin/bash --create-home influxdb3 &&     mkdir -p /var/lib/influxdb3              /usr/lib/influxdb3              /plugins # buildkit
# Wed, 02 Dec 2026 05:16:01 GMT
ENV INFLUXDB_VERSION=3.12.3
# Wed, 02 Dec 2026 05:16:01 GMT
RUN case "$(dpkg --print-architecture)" in         amd64) ARCH=amd64 ;;         arm64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     tar --strip-components 1 -C /usr/lib/influxdb3 -xvf "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     mv /usr/lib/influxdb3/influxdb3 /usr/bin/influxdb3 &&     chown -R influxdb3:influxdb3 /var/lib/influxdb3 /plugins &&     chown -R root:root /usr/lib/influxdb3 &&     rm  "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" # buildkit
# Wed, 02 Dec 2026 05:16:01 GMT
COPY entrypoint.sh /usr/bin/entrypoint.sh # buildkit
# Wed, 02 Dec 2026 05:16:01 GMT
USER influxdb3
# Wed, 02 Dec 2026 05:16:01 GMT
RUN mkdir ~/.influxdb3 # buildkit
# Wed, 02 Dec 2026 05:16:01 GMT
ENV INFLUXDB3_PLUGIN_DIR=/plugins
# Wed, 02 Dec 2026 05:16:01 GMT
ENV INFLUXDB3_DATA_DIR=/home/influxdb3/.influxdb3
# Wed, 02 Dec 2026 05:16:01 GMT
ENV INFLUXDB3_SERVE_INVOCATION_METHOD=docker-hub
# Wed, 02 Dec 2026 05:16:01 GMT
ENV INFLUXDB_IOX_DB_DIR=/var/lib/influxdb3
# Wed, 02 Dec 2026 05:16:01 GMT
ENV INFLUXDB3_LOG_FILTER=info
# Wed, 02 Dec 2026 05:16:01 GMT
EXPOSE map[8181/tcp:{}]
# Wed, 02 Dec 2026 05:16:01 GMT
ENTRYPOINT ["/usr/bin/entrypoint.sh"]
# Wed, 02 Dec 2026 05:16:01 GMT
CMD ["influxdb3" "serve"]
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:91feeb04cc7ead04eb70c7d42532e1bd6df99c158c659b6969c09ffa5ed1ffd6`  
		Last Modified: Wed, 02 Dec 2026 05:16:19 GMT  
		Size: 8.9 MB (8897786 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:599e7d5aace1fe183ed1618ad3ae9bf23cfe49fa864c7ecc61c75e116e2d28af`  
		Last Modified: Wed, 02 Dec 2026 05:16:18 GMT  
		Size: 3.7 KB (3652 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:86f525d84b087666de4712c7971f36cbcbbfb983d1ce4916831440a28b18a3c5`  
		Last Modified: Wed, 02 Dec 2026 05:16:21 GMT  
		Size: 110.3 MB (110343463 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9c54ae4efe65f54fab1664a609165971c19af5d490d5d049d06d206fe4799308`  
		Last Modified: Wed, 02 Dec 2026 05:16:19 GMT  
		Size: 516.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:211cb845a8c6b7b4b0eb93b8972d9fa392172ea0b023899b45d6aad83af740ce`  
		Last Modified: Wed, 02 Dec 2026 05:16:20 GMT  
		Size: 149.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:3.12.3-core` - unknown; unknown

```console
$ docker pull influxdb@sha256:1028768b5e56a00ce229027cea90fd2206ea2c6a26f27b17e1ea2160290e9e6c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2322348 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8ca70f51cf6018daab35c3acf9a541faf3b1eaf159246614a68f9d735ed01c2b`

```dockerfile
```

-	Layers:
	-	`sha256:0d7b6bcd967f8a24f9d0cb5647287e5adbeeb3828f9f3aecf46d227be391efc5`  
		Last Modified: Wed, 02 Dec 2026 05:16:19 GMT  
		Size: 2.3 MB (2304558 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:909be11a0534968009ab6abe230aaa54fdf2ed46ff7503d49e8e1c0d65bfc297`  
		Last Modified: Wed, 02 Dec 2026 05:16:18 GMT  
		Size: 17.8 KB (17790 bytes)  
		MIME: application/vnd.in-toto+json

## `influxdb:3.12.3-enterprise`

```console
$ docker pull influxdb@sha256:b9cd87f594f259d0c06b0cc019285d5fa87e2833d9ed93fe7abc8e4fb45b03d2
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `influxdb:3.12.3-enterprise` - linux; amd64

```console
$ docker pull influxdb@sha256:8420a1f369f041dd17e5d846a4bb84767ffcd0aa558b8abe0d5087407b4c2530
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **207.1 MB (207065779 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fc4b71fb57d524a6aeaf266f2286a84cffe29d3b62af55273774fb9678d6f8a6`
-	Entrypoint: `["\/usr\/bin\/entrypoint.sh"]`
-	Default Command: `["influxdb3","serve"]`

```dockerfile
# Mon, 23 Nov 2026 10:52:26 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:52:26 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:52:26 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:52:29 GMT
ADD file:99999b0090aa60eb32b002ac67315dd17be1a25f6e9314695ee8096a19cd8146 in / 
# Mon, 23 Nov 2026 10:52:29 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:16:05 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         ca-certificates         curl         gettext-base         gnupg         libssl3 &&     rm -rf /var/lib/apt/lists* # buildkit
# Wed, 02 Dec 2026 05:16:05 GMT
RUN groupadd --gid 1500 influxdb3 &&     useradd  --uid 1500 --gid influxdb3 --shell /bin/bash --create-home influxdb3 &&     mkdir -p /var/lib/influxdb3              /usr/lib/influxdb3              /plugins # buildkit
# Wed, 02 Dec 2026 05:16:16 GMT
ENV INFLUXDB_VERSION=3.12.3
# Wed, 02 Dec 2026 05:16:16 GMT
RUN case "$(dpkg --print-architecture)" in         amd64) ARCH=amd64 ;;         arm64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     tar --strip-components 1 -C /usr/lib/influxdb3 -xvf "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     mv /usr/lib/influxdb3/influxdb3 /usr/bin/influxdb3 &&     chown -R influxdb3:influxdb3 /var/lib/influxdb3 /plugins &&     chown -R root:root /usr/lib/influxdb3 &&     rm  "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" # buildkit
# Wed, 02 Dec 2026 05:16:16 GMT
COPY entrypoint.sh /usr/bin/entrypoint.sh # buildkit
# Wed, 02 Dec 2026 05:16:16 GMT
USER influxdb3
# Wed, 02 Dec 2026 05:16:16 GMT
RUN mkdir ~/.influxdb3 # buildkit
# Wed, 02 Dec 2026 05:16:16 GMT
ENV INFLUXDB3_PLUGIN_DIR=/plugins
# Wed, 02 Dec 2026 05:16:16 GMT
ENV INFLUXDB3_DATA_DIR=/home/influxdb3/.influxdb3
# Wed, 02 Dec 2026 05:16:16 GMT
ENV INFLUXDB3_SERVE_INVOCATION_METHOD=docker-hub
# Wed, 02 Dec 2026 05:16:16 GMT
ENV INFLUXDB_IOX_DB_DIR=/var/lib/influxdb3
# Wed, 02 Dec 2026 05:16:16 GMT
ENV INFLUXDB3_LOG_FILTER=info
# Wed, 02 Dec 2026 05:16:16 GMT
EXPOSE map[8181/tcp:{}]
# Wed, 02 Dec 2026 05:16:16 GMT
ENTRYPOINT ["/usr/bin/entrypoint.sh"]
# Wed, 02 Dec 2026 05:16:16 GMT
CMD ["influxdb3" "serve"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eef416177e0ec7527665901986b1026395a74313f9b0ec71e49d3db55844d34a`  
		Last Modified: Wed, 02 Dec 2026 05:16:40 GMT  
		Size: 9.0 MB (9028611 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:26777ee32346301f59084435de9aafbf4e2f400b226580c15f9754f08e7ffe42`  
		Last Modified: Wed, 02 Dec 2026 05:16:39 GMT  
		Size: 3.7 KB (3651 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cc98c2dff63e4630033d64a636892f9bc15b9d116eca10feedc1c0f4458f5376`  
		Last Modified: Wed, 02 Dec 2026 05:16:43 GMT  
		Size: 168.2 MB (168239028 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ac1a6712068ef5f2197548e05c53dd3d0c35aa91deb0998abe9658938176b0de`  
		Last Modified: Wed, 02 Dec 2026 05:16:40 GMT  
		Size: 520.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c377acdc776fec5328b82827e68cb26d0d4bfcbcb744d0b4f46b7ccf629d4c0a`  
		Last Modified: Wed, 02 Dec 2026 05:16:41 GMT  
		Size: 148.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:3.12.3-enterprise` - unknown; unknown

```console
$ docker pull influxdb@sha256:83343216b739e5fc50507a79cad53b290d06cfd2d94761f69cef13675cb18195
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2321345 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:af9bd4ec96587e998606617999c1dac86a3547ebfbd52055931761983fdedeb2`

```dockerfile
```

-	Layers:
	-	`sha256:bec80fe78f7252c71d3ea6f1a962fbde9ffc958f6410a1a314bad144a8d94ca0`  
		Last Modified: Wed, 02 Dec 2026 05:16:40 GMT  
		Size: 2.3 MB (2303524 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e98b23bbbf4643e90e1e1f1de9163921815c9df654e318ad0f0a3b246f549e5c`  
		Last Modified: Wed, 02 Dec 2026 05:16:39 GMT  
		Size: 17.8 KB (17821 bytes)  
		MIME: application/vnd.in-toto+json

### `influxdb:3.12.3-enterprise` - linux; arm64 variant v8

```console
$ docker pull influxdb@sha256:f5e6d693e7a55762e165a4fe01e697919a473a6591cba1d87529be6d534e5b71
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **194.3 MB (194288932 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3901aa4aae8180e63fdbf09cff1f3cf5dfe5504fe0174f75d2aa0986e65f815c`
-	Entrypoint: `["\/usr\/bin\/entrypoint.sh"]`
-	Default Command: `["influxdb3","serve"]`

```dockerfile
# Mon, 23 Nov 2026 10:53:45 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:53:45 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:53:45 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:53:48 GMT
ADD file:5d9d432b7493eecc31fc5397e52d363328aa43879d40a60f39926d69b387e98a in / 
# Mon, 23 Nov 2026 10:53:48 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:16:07 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         ca-certificates         curl         gettext-base         gnupg         libssl3 &&     rm -rf /var/lib/apt/lists* # buildkit
# Wed, 02 Dec 2026 05:16:07 GMT
RUN groupadd --gid 1500 influxdb3 &&     useradd  --uid 1500 --gid influxdb3 --shell /bin/bash --create-home influxdb3 &&     mkdir -p /var/lib/influxdb3              /usr/lib/influxdb3              /plugins # buildkit
# Wed, 02 Dec 2026 05:16:17 GMT
ENV INFLUXDB_VERSION=3.12.3
# Wed, 02 Dec 2026 05:16:17 GMT
RUN case "$(dpkg --print-architecture)" in         amd64) ARCH=amd64 ;;         arm64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     tar --strip-components 1 -C /usr/lib/influxdb3 -xvf "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     mv /usr/lib/influxdb3/influxdb3 /usr/bin/influxdb3 &&     chown -R influxdb3:influxdb3 /var/lib/influxdb3 /plugins &&     chown -R root:root /usr/lib/influxdb3 &&     rm  "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" # buildkit
# Wed, 02 Dec 2026 05:16:17 GMT
COPY entrypoint.sh /usr/bin/entrypoint.sh # buildkit
# Wed, 02 Dec 2026 05:16:17 GMT
USER influxdb3
# Wed, 02 Dec 2026 05:16:17 GMT
RUN mkdir ~/.influxdb3 # buildkit
# Wed, 02 Dec 2026 05:16:17 GMT
ENV INFLUXDB3_PLUGIN_DIR=/plugins
# Wed, 02 Dec 2026 05:16:17 GMT
ENV INFLUXDB3_DATA_DIR=/home/influxdb3/.influxdb3
# Wed, 02 Dec 2026 05:16:17 GMT
ENV INFLUXDB3_SERVE_INVOCATION_METHOD=docker-hub
# Wed, 02 Dec 2026 05:16:17 GMT
ENV INFLUXDB_IOX_DB_DIR=/var/lib/influxdb3
# Wed, 02 Dec 2026 05:16:17 GMT
ENV INFLUXDB3_LOG_FILTER=info
# Wed, 02 Dec 2026 05:16:17 GMT
EXPOSE map[8181/tcp:{}]
# Wed, 02 Dec 2026 05:16:17 GMT
ENTRYPOINT ["/usr/bin/entrypoint.sh"]
# Wed, 02 Dec 2026 05:16:17 GMT
CMD ["influxdb3" "serve"]
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff220faaf8740b4daf457af6ff01f90ea04d126c9dd5ffc7c5b6f0d1b2a2056f`  
		Last Modified: Wed, 02 Dec 2026 05:16:39 GMT  
		Size: 8.9 MB (8897780 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e7bf19b5f6b9af999770a736790f85fab95ed87606dddbbc72d06ccbe7e3c92`  
		Last Modified: Wed, 02 Dec 2026 05:16:38 GMT  
		Size: 3.6 KB (3650 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:85eee001e377a8691d21feb8ab165d83aa5b37309f6a2296ff6501caf6a19385`  
		Last Modified: Wed, 02 Dec 2026 05:16:42 GMT  
		Size: 156.4 MB (156422457 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:36acf43c91318e75a1ffbe056452617302c2dca0d0eb27075f628e9bccc178d5`  
		Last Modified: Wed, 02 Dec 2026 05:16:38 GMT  
		Size: 517.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8bba347296e0cd33f6831d43a7c915555bc8da1243d3daab3e4dbe5c0fc8b58b`  
		Last Modified: Wed, 02 Dec 2026 05:16:39 GMT  
		Size: 149.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:3.12.3-enterprise` - unknown; unknown

```console
$ docker pull influxdb@sha256:4fbf6fe8bd47f4cb7f55e8be34f7d08c3969ce18189af67cdc7a0daa19bcb8ec
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2322576 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6341641908f3b7f3948c22f69ff2d2c7acab3d3ad2fe75342f045c6f1317f36b`

```dockerfile
```

-	Layers:
	-	`sha256:b79f07d8547e0b3d13427f4a629da9947875fd320fd9219126ebc3838fcaed05`  
		Last Modified: Wed, 02 Dec 2026 05:16:38 GMT  
		Size: 2.3 MB (2304606 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ab801446ef8b80389af659eedce1f967bd929c85932c72dc0e1fd6b06c03ee6d`  
		Last Modified: Wed, 02 Dec 2026 05:16:38 GMT  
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
$ docker pull influxdb@sha256:f8cd424eff20b584ce41b1ee72959261c4d1b700d2a97c0d21ff1b173b9b1b81
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `influxdb:core` - linux; amd64

```console
$ docker pull influxdb@sha256:9788c9100e0b53a6510214f8891648a6e71b7e088810ba4aa7fda89e0cfc6004
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **158.7 MB (158748703 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9e152306936322fe91ba3cbd493cbbe8ffda984fb36c3cf908614fe1a8badfaf`
-	Entrypoint: `["\/usr\/bin\/entrypoint.sh"]`
-	Default Command: `["influxdb3","serve"]`

```dockerfile
# Mon, 23 Nov 2026 10:52:26 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:52:26 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:52:26 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:52:29 GMT
ADD file:99999b0090aa60eb32b002ac67315dd17be1a25f6e9314695ee8096a19cd8146 in / 
# Mon, 23 Nov 2026 10:52:29 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:16:01 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         ca-certificates         curl         gettext-base         gnupg         libssl3 &&     rm -rf /var/lib/apt/lists* # buildkit
# Wed, 02 Dec 2026 05:16:01 GMT
RUN groupadd --gid 1500 influxdb3 &&     useradd  --uid 1500 --gid influxdb3 --shell /bin/bash --create-home influxdb3 &&     mkdir -p /var/lib/influxdb3              /usr/lib/influxdb3              /plugins # buildkit
# Wed, 02 Dec 2026 05:16:07 GMT
ENV INFLUXDB_VERSION=3.12.3
# Wed, 02 Dec 2026 05:16:07 GMT
RUN case "$(dpkg --print-architecture)" in         amd64) ARCH=amd64 ;;         arm64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     tar --strip-components 1 -C /usr/lib/influxdb3 -xvf "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     mv /usr/lib/influxdb3/influxdb3 /usr/bin/influxdb3 &&     chown -R influxdb3:influxdb3 /var/lib/influxdb3 /plugins &&     chown -R root:root /usr/lib/influxdb3 &&     rm  "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" # buildkit
# Wed, 02 Dec 2026 05:16:07 GMT
COPY entrypoint.sh /usr/bin/entrypoint.sh # buildkit
# Wed, 02 Dec 2026 05:16:07 GMT
USER influxdb3
# Wed, 02 Dec 2026 05:16:07 GMT
RUN mkdir ~/.influxdb3 # buildkit
# Wed, 02 Dec 2026 05:16:07 GMT
ENV INFLUXDB3_PLUGIN_DIR=/plugins
# Wed, 02 Dec 2026 05:16:07 GMT
ENV INFLUXDB3_DATA_DIR=/home/influxdb3/.influxdb3
# Wed, 02 Dec 2026 05:16:07 GMT
ENV INFLUXDB3_SERVE_INVOCATION_METHOD=docker-hub
# Wed, 02 Dec 2026 05:16:07 GMT
ENV INFLUXDB_IOX_DB_DIR=/var/lib/influxdb3
# Wed, 02 Dec 2026 05:16:07 GMT
ENV INFLUXDB3_LOG_FILTER=info
# Wed, 02 Dec 2026 05:16:07 GMT
EXPOSE map[8181/tcp:{}]
# Wed, 02 Dec 2026 05:16:07 GMT
ENTRYPOINT ["/usr/bin/entrypoint.sh"]
# Wed, 02 Dec 2026 05:16:07 GMT
CMD ["influxdb3" "serve"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7510148516f448cf9596176bafda5b46b39a0c1eb744307d0bf7fce80002f15c`  
		Last Modified: Wed, 02 Dec 2026 05:16:26 GMT  
		Size: 9.0 MB (9028608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:891e6e2b1af31f941a9a46fb6a2f9d358d725a8827ca72ab3bb9469f36776924`  
		Last Modified: Wed, 02 Dec 2026 05:16:26 GMT  
		Size: 3.7 KB (3651 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a0bfb520693e295fe41ee99bad1b858046c688fee02bbb38ed5f792cd9f1ae67`  
		Last Modified: Wed, 02 Dec 2026 05:16:29 GMT  
		Size: 119.9 MB (119921954 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67e96a11bf0cc53eb4010ba88550675d20cf61a87a3ae50a9dc17551013e30f3`  
		Last Modified: Wed, 02 Dec 2026 05:16:25 GMT  
		Size: 519.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5c1854e89b93f6228168a88ecf8c3158d5fef5cdd9b18a36954e249233be9676`  
		Last Modified: Wed, 02 Dec 2026 05:16:27 GMT  
		Size: 150.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:core` - unknown; unknown

```console
$ docker pull influxdb@sha256:2e7a46befc444a372d8a4212a5c0d1d2ff06109906c4232cde34bb3a2ccb8109
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2321117 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a55a6bd9ade8c84bfa5fb66f511c31b44b5f8ddb3040a0c7886e6efa1476d8a3`

```dockerfile
```

-	Layers:
	-	`sha256:89ca30b16176f5583c18aaf174d7982b8811e6e3be765faf0ebe433cdad68e98`  
		Last Modified: Wed, 02 Dec 2026 05:16:26 GMT  
		Size: 2.3 MB (2303476 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ed00f7912d90ec36c10fdf23e0ea28664cf5a3eb242ca21ec40c626665861396`  
		Last Modified: Wed, 02 Dec 2026 05:16:25 GMT  
		Size: 17.6 KB (17641 bytes)  
		MIME: application/vnd.in-toto+json

### `influxdb:core` - linux; arm64 variant v8

```console
$ docker pull influxdb@sha256:d8547395d634f1146a7a031877853c6550ba05035f6305022c98af4ea3898a8a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **148.2 MB (148209945 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b357684b866b72215e7080111b65e32a7cd35b259e13cb38056b1e8c113716d3`
-	Entrypoint: `["\/usr\/bin\/entrypoint.sh"]`
-	Default Command: `["influxdb3","serve"]`

```dockerfile
# Mon, 23 Nov 2026 10:53:45 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:53:45 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:53:45 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:53:48 GMT
ADD file:5d9d432b7493eecc31fc5397e52d363328aa43879d40a60f39926d69b387e98a in / 
# Mon, 23 Nov 2026 10:53:48 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:15:54 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         ca-certificates         curl         gettext-base         gnupg         libssl3 &&     rm -rf /var/lib/apt/lists* # buildkit
# Wed, 02 Dec 2026 05:15:54 GMT
RUN groupadd --gid 1500 influxdb3 &&     useradd  --uid 1500 --gid influxdb3 --shell /bin/bash --create-home influxdb3 &&     mkdir -p /var/lib/influxdb3              /usr/lib/influxdb3              /plugins # buildkit
# Wed, 02 Dec 2026 05:16:01 GMT
ENV INFLUXDB_VERSION=3.12.3
# Wed, 02 Dec 2026 05:16:01 GMT
RUN case "$(dpkg --print-architecture)" in         amd64) ARCH=amd64 ;;         arm64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     tar --strip-components 1 -C /usr/lib/influxdb3 -xvf "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     mv /usr/lib/influxdb3/influxdb3 /usr/bin/influxdb3 &&     chown -R influxdb3:influxdb3 /var/lib/influxdb3 /plugins &&     chown -R root:root /usr/lib/influxdb3 &&     rm  "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" # buildkit
# Wed, 02 Dec 2026 05:16:01 GMT
COPY entrypoint.sh /usr/bin/entrypoint.sh # buildkit
# Wed, 02 Dec 2026 05:16:01 GMT
USER influxdb3
# Wed, 02 Dec 2026 05:16:01 GMT
RUN mkdir ~/.influxdb3 # buildkit
# Wed, 02 Dec 2026 05:16:01 GMT
ENV INFLUXDB3_PLUGIN_DIR=/plugins
# Wed, 02 Dec 2026 05:16:01 GMT
ENV INFLUXDB3_DATA_DIR=/home/influxdb3/.influxdb3
# Wed, 02 Dec 2026 05:16:01 GMT
ENV INFLUXDB3_SERVE_INVOCATION_METHOD=docker-hub
# Wed, 02 Dec 2026 05:16:01 GMT
ENV INFLUXDB_IOX_DB_DIR=/var/lib/influxdb3
# Wed, 02 Dec 2026 05:16:01 GMT
ENV INFLUXDB3_LOG_FILTER=info
# Wed, 02 Dec 2026 05:16:01 GMT
EXPOSE map[8181/tcp:{}]
# Wed, 02 Dec 2026 05:16:01 GMT
ENTRYPOINT ["/usr/bin/entrypoint.sh"]
# Wed, 02 Dec 2026 05:16:01 GMT
CMD ["influxdb3" "serve"]
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:91feeb04cc7ead04eb70c7d42532e1bd6df99c158c659b6969c09ffa5ed1ffd6`  
		Last Modified: Wed, 02 Dec 2026 05:16:19 GMT  
		Size: 8.9 MB (8897786 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:599e7d5aace1fe183ed1618ad3ae9bf23cfe49fa864c7ecc61c75e116e2d28af`  
		Last Modified: Wed, 02 Dec 2026 05:16:18 GMT  
		Size: 3.7 KB (3652 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:86f525d84b087666de4712c7971f36cbcbbfb983d1ce4916831440a28b18a3c5`  
		Last Modified: Wed, 02 Dec 2026 05:16:21 GMT  
		Size: 110.3 MB (110343463 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9c54ae4efe65f54fab1664a609165971c19af5d490d5d049d06d206fe4799308`  
		Last Modified: Wed, 02 Dec 2026 05:16:19 GMT  
		Size: 516.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:211cb845a8c6b7b4b0eb93b8972d9fa392172ea0b023899b45d6aad83af740ce`  
		Last Modified: Wed, 02 Dec 2026 05:16:20 GMT  
		Size: 149.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:core` - unknown; unknown

```console
$ docker pull influxdb@sha256:1028768b5e56a00ce229027cea90fd2206ea2c6a26f27b17e1ea2160290e9e6c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2322348 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8ca70f51cf6018daab35c3acf9a541faf3b1eaf159246614a68f9d735ed01c2b`

```dockerfile
```

-	Layers:
	-	`sha256:0d7b6bcd967f8a24f9d0cb5647287e5adbeeb3828f9f3aecf46d227be391efc5`  
		Last Modified: Wed, 02 Dec 2026 05:16:19 GMT  
		Size: 2.3 MB (2304558 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:909be11a0534968009ab6abe230aaa54fdf2ed46ff7503d49e8e1c0d65bfc297`  
		Last Modified: Wed, 02 Dec 2026 05:16:18 GMT  
		Size: 17.8 KB (17790 bytes)  
		MIME: application/vnd.in-toto+json

## `influxdb:data`

```console
$ docker pull influxdb@sha256:227dcf6602b985231ec7ca444c9682f62eb3df72373260b91f82793ab72f25a9
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `influxdb:data` - linux; amd64

```console
$ docker pull influxdb@sha256:6680dae7214e26364a59fa50bd006a13532461bc57eaa5ae1a52ab35fda3905a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **126.5 MB (126473954 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6be16b89b631328e6120018aebb1b445f24452070fea34fd06f752990d247b9d`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:39:14 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 05:26:04 GMT
ENV INFLUXDB_VERSION=1.12.5-c1.12.5
# Tue, 24 Nov 2026 05:26:04 GMT
ENV INFLUXDB_PR=
# Tue, 24 Nov 2026 05:26:04 GMT
ENV INFLUXDB_PV=1.12.5-c1.12.5
# Tue, 24 Nov 2026 05:26:04 GMT
RUN curl -fsSLO "https://dl.influxdata.com/enterprise/releases/influxdb-data_${INFLUXDB_PV}_amd64.deb.asc"          -fsSLO "https://dl.influxdata.com/enterprise/releases/influxdb-data_${INFLUXDB_PV}_amd64.deb" &&     gpg --batch --keyserver hkp://keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb-data_${INFLUXDB_PV}_amd64.deb.asc"         "influxdb-data_${INFLUXDB_PV}_amd64.deb" &&     export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         "/influxdb-data_${INFLUXDB_PV}_amd64.deb" &&     rm -r "influxdb-data_${INFLUXDB_PV}_amd64.deb.asc"           "influxdb-data_${INFLUXDB_PV}_amd64.deb"           /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 05:26:04 GMT
COPY influxdb.conf /etc/influxdb/influxdb.conf # buildkit
# Tue, 24 Nov 2026 05:26:04 GMT
EXPOSE map[8086/tcp:{}]
# Tue, 24 Nov 2026 05:26:04 GMT
VOLUME [/var/lib/influxdb]
# Tue, 24 Nov 2026 05:26:04 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 24 Nov 2026 05:26:04 GMT
COPY init-influxdb.sh /init-influxdb.sh # buildkit
# Tue, 24 Nov 2026 05:26:04 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 24 Nov 2026 05:26:04 GMT
CMD ["influxd"]
```

-	Layers:
	-	`sha256:1e6e7ca511b93bafc42241ad75a24d3a61d0ff7191dfcd2337b8c61b142d978b`  
		Last Modified: Tue, 24 Nov 2026 03:39:45 GMT  
		Size: 48.5 MB (48526379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bdae095a5e1967682906bd4de72089b39695c9f840e0639c2cae2c959288ec67`  
		Last Modified: Tue, 24 Nov 2026 04:39:23 GMT  
		Size: 23.9 MB (23873253 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:912919e963a171ad7f6d68e1c35eed94a146149d9ed0f61321710e02f370e3f8`  
		Last Modified: Tue, 24 Nov 2026 05:26:19 GMT  
		Size: 54.1 MB (54072545 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5b1cee16252fe63ccc373c0aa057a71690724bfbe7a993409e7bdd48c68ea77a`  
		Last Modified: Tue, 24 Nov 2026 05:26:17 GMT  
		Size: 243.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6601d31eaf9b4f603fd19a601985b432b215ec3209d542bb0f388ea17031f975`  
		Last Modified: Tue, 24 Nov 2026 05:26:17 GMT  
		Size: 252.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8437c47e018522a3b4335f2550e343c653d8d3c947083cb4402480f35ec1bfb8`  
		Last Modified: Tue, 24 Nov 2026 05:26:17 GMT  
		Size: 1.3 KB (1282 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:data` - unknown; unknown

```console
$ docker pull influxdb@sha256:0afd7f874301171488a081830157b16a7e95c9e37282d7d53a868f7cc37deff1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.7 MB (4718861 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3789939b090e6a625a5c3b004be121fa77e87c5d9fcb78b88d0b5488d80199a0`

```dockerfile
```

-	Layers:
	-	`sha256:4efe40380374d84c65deb12bdca41c0c706eee1cf3bbe0fe7606073c760713e3`  
		Last Modified: Tue, 24 Nov 2026 05:26:17 GMT  
		Size: 4.7 MB (4704708 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:84c31be7b03ffa1e60ef1eec7034c612b40901518203f67b5a89fa4e807cbb48`  
		Last Modified: Tue, 24 Nov 2026 05:26:17 GMT  
		Size: 14.2 KB (14153 bytes)  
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
$ docker pull influxdb@sha256:b9cd87f594f259d0c06b0cc019285d5fa87e2833d9ed93fe7abc8e4fb45b03d2
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `influxdb:enterprise` - linux; amd64

```console
$ docker pull influxdb@sha256:8420a1f369f041dd17e5d846a4bb84767ffcd0aa558b8abe0d5087407b4c2530
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **207.1 MB (207065779 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fc4b71fb57d524a6aeaf266f2286a84cffe29d3b62af55273774fb9678d6f8a6`
-	Entrypoint: `["\/usr\/bin\/entrypoint.sh"]`
-	Default Command: `["influxdb3","serve"]`

```dockerfile
# Mon, 23 Nov 2026 10:52:26 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:52:26 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:52:26 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:52:29 GMT
ADD file:99999b0090aa60eb32b002ac67315dd17be1a25f6e9314695ee8096a19cd8146 in / 
# Mon, 23 Nov 2026 10:52:29 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:16:05 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         ca-certificates         curl         gettext-base         gnupg         libssl3 &&     rm -rf /var/lib/apt/lists* # buildkit
# Wed, 02 Dec 2026 05:16:05 GMT
RUN groupadd --gid 1500 influxdb3 &&     useradd  --uid 1500 --gid influxdb3 --shell /bin/bash --create-home influxdb3 &&     mkdir -p /var/lib/influxdb3              /usr/lib/influxdb3              /plugins # buildkit
# Wed, 02 Dec 2026 05:16:16 GMT
ENV INFLUXDB_VERSION=3.12.3
# Wed, 02 Dec 2026 05:16:16 GMT
RUN case "$(dpkg --print-architecture)" in         amd64) ARCH=amd64 ;;         arm64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     tar --strip-components 1 -C /usr/lib/influxdb3 -xvf "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     mv /usr/lib/influxdb3/influxdb3 /usr/bin/influxdb3 &&     chown -R influxdb3:influxdb3 /var/lib/influxdb3 /plugins &&     chown -R root:root /usr/lib/influxdb3 &&     rm  "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" # buildkit
# Wed, 02 Dec 2026 05:16:16 GMT
COPY entrypoint.sh /usr/bin/entrypoint.sh # buildkit
# Wed, 02 Dec 2026 05:16:16 GMT
USER influxdb3
# Wed, 02 Dec 2026 05:16:16 GMT
RUN mkdir ~/.influxdb3 # buildkit
# Wed, 02 Dec 2026 05:16:16 GMT
ENV INFLUXDB3_PLUGIN_DIR=/plugins
# Wed, 02 Dec 2026 05:16:16 GMT
ENV INFLUXDB3_DATA_DIR=/home/influxdb3/.influxdb3
# Wed, 02 Dec 2026 05:16:16 GMT
ENV INFLUXDB3_SERVE_INVOCATION_METHOD=docker-hub
# Wed, 02 Dec 2026 05:16:16 GMT
ENV INFLUXDB_IOX_DB_DIR=/var/lib/influxdb3
# Wed, 02 Dec 2026 05:16:16 GMT
ENV INFLUXDB3_LOG_FILTER=info
# Wed, 02 Dec 2026 05:16:16 GMT
EXPOSE map[8181/tcp:{}]
# Wed, 02 Dec 2026 05:16:16 GMT
ENTRYPOINT ["/usr/bin/entrypoint.sh"]
# Wed, 02 Dec 2026 05:16:16 GMT
CMD ["influxdb3" "serve"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eef416177e0ec7527665901986b1026395a74313f9b0ec71e49d3db55844d34a`  
		Last Modified: Wed, 02 Dec 2026 05:16:40 GMT  
		Size: 9.0 MB (9028611 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:26777ee32346301f59084435de9aafbf4e2f400b226580c15f9754f08e7ffe42`  
		Last Modified: Wed, 02 Dec 2026 05:16:39 GMT  
		Size: 3.7 KB (3651 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cc98c2dff63e4630033d64a636892f9bc15b9d116eca10feedc1c0f4458f5376`  
		Last Modified: Wed, 02 Dec 2026 05:16:43 GMT  
		Size: 168.2 MB (168239028 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ac1a6712068ef5f2197548e05c53dd3d0c35aa91deb0998abe9658938176b0de`  
		Last Modified: Wed, 02 Dec 2026 05:16:40 GMT  
		Size: 520.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c377acdc776fec5328b82827e68cb26d0d4bfcbcb744d0b4f46b7ccf629d4c0a`  
		Last Modified: Wed, 02 Dec 2026 05:16:41 GMT  
		Size: 148.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:enterprise` - unknown; unknown

```console
$ docker pull influxdb@sha256:83343216b739e5fc50507a79cad53b290d06cfd2d94761f69cef13675cb18195
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2321345 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:af9bd4ec96587e998606617999c1dac86a3547ebfbd52055931761983fdedeb2`

```dockerfile
```

-	Layers:
	-	`sha256:bec80fe78f7252c71d3ea6f1a962fbde9ffc958f6410a1a314bad144a8d94ca0`  
		Last Modified: Wed, 02 Dec 2026 05:16:40 GMT  
		Size: 2.3 MB (2303524 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e98b23bbbf4643e90e1e1f1de9163921815c9df654e318ad0f0a3b246f549e5c`  
		Last Modified: Wed, 02 Dec 2026 05:16:39 GMT  
		Size: 17.8 KB (17821 bytes)  
		MIME: application/vnd.in-toto+json

### `influxdb:enterprise` - linux; arm64 variant v8

```console
$ docker pull influxdb@sha256:f5e6d693e7a55762e165a4fe01e697919a473a6591cba1d87529be6d534e5b71
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **194.3 MB (194288932 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3901aa4aae8180e63fdbf09cff1f3cf5dfe5504fe0174f75d2aa0986e65f815c`
-	Entrypoint: `["\/usr\/bin\/entrypoint.sh"]`
-	Default Command: `["influxdb3","serve"]`

```dockerfile
# Mon, 23 Nov 2026 10:53:45 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:53:45 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:53:45 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:53:48 GMT
ADD file:5d9d432b7493eecc31fc5397e52d363328aa43879d40a60f39926d69b387e98a in / 
# Mon, 23 Nov 2026 10:53:48 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:16:07 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         ca-certificates         curl         gettext-base         gnupg         libssl3 &&     rm -rf /var/lib/apt/lists* # buildkit
# Wed, 02 Dec 2026 05:16:07 GMT
RUN groupadd --gid 1500 influxdb3 &&     useradd  --uid 1500 --gid influxdb3 --shell /bin/bash --create-home influxdb3 &&     mkdir -p /var/lib/influxdb3              /usr/lib/influxdb3              /plugins # buildkit
# Wed, 02 Dec 2026 05:16:17 GMT
ENV INFLUXDB_VERSION=3.12.3
# Wed, 02 Dec 2026 05:16:17 GMT
RUN case "$(dpkg --print-architecture)" in         amd64) ARCH=amd64 ;;         arm64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     tar --strip-components 1 -C /usr/lib/influxdb3 -xvf "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     mv /usr/lib/influxdb3/influxdb3 /usr/bin/influxdb3 &&     chown -R influxdb3:influxdb3 /var/lib/influxdb3 /plugins &&     chown -R root:root /usr/lib/influxdb3 &&     rm  "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" # buildkit
# Wed, 02 Dec 2026 05:16:17 GMT
COPY entrypoint.sh /usr/bin/entrypoint.sh # buildkit
# Wed, 02 Dec 2026 05:16:17 GMT
USER influxdb3
# Wed, 02 Dec 2026 05:16:17 GMT
RUN mkdir ~/.influxdb3 # buildkit
# Wed, 02 Dec 2026 05:16:17 GMT
ENV INFLUXDB3_PLUGIN_DIR=/plugins
# Wed, 02 Dec 2026 05:16:17 GMT
ENV INFLUXDB3_DATA_DIR=/home/influxdb3/.influxdb3
# Wed, 02 Dec 2026 05:16:17 GMT
ENV INFLUXDB3_SERVE_INVOCATION_METHOD=docker-hub
# Wed, 02 Dec 2026 05:16:17 GMT
ENV INFLUXDB_IOX_DB_DIR=/var/lib/influxdb3
# Wed, 02 Dec 2026 05:16:17 GMT
ENV INFLUXDB3_LOG_FILTER=info
# Wed, 02 Dec 2026 05:16:17 GMT
EXPOSE map[8181/tcp:{}]
# Wed, 02 Dec 2026 05:16:17 GMT
ENTRYPOINT ["/usr/bin/entrypoint.sh"]
# Wed, 02 Dec 2026 05:16:17 GMT
CMD ["influxdb3" "serve"]
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff220faaf8740b4daf457af6ff01f90ea04d126c9dd5ffc7c5b6f0d1b2a2056f`  
		Last Modified: Wed, 02 Dec 2026 05:16:39 GMT  
		Size: 8.9 MB (8897780 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e7bf19b5f6b9af999770a736790f85fab95ed87606dddbbc72d06ccbe7e3c92`  
		Last Modified: Wed, 02 Dec 2026 05:16:38 GMT  
		Size: 3.6 KB (3650 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:85eee001e377a8691d21feb8ab165d83aa5b37309f6a2296ff6501caf6a19385`  
		Last Modified: Wed, 02 Dec 2026 05:16:42 GMT  
		Size: 156.4 MB (156422457 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:36acf43c91318e75a1ffbe056452617302c2dca0d0eb27075f628e9bccc178d5`  
		Last Modified: Wed, 02 Dec 2026 05:16:38 GMT  
		Size: 517.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8bba347296e0cd33f6831d43a7c915555bc8da1243d3daab3e4dbe5c0fc8b58b`  
		Last Modified: Wed, 02 Dec 2026 05:16:39 GMT  
		Size: 149.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:enterprise` - unknown; unknown

```console
$ docker pull influxdb@sha256:4fbf6fe8bd47f4cb7f55e8be34f7d08c3969ce18189af67cdc7a0daa19bcb8ec
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2322576 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6341641908f3b7f3948c22f69ff2d2c7acab3d3ad2fe75342f045c6f1317f36b`

```dockerfile
```

-	Layers:
	-	`sha256:b79f07d8547e0b3d13427f4a629da9947875fd320fd9219126ebc3838fcaed05`  
		Last Modified: Wed, 02 Dec 2026 05:16:38 GMT  
		Size: 2.3 MB (2304606 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ab801446ef8b80389af659eedce1f967bd929c85932c72dc0e1fd6b06c03ee6d`  
		Last Modified: Wed, 02 Dec 2026 05:16:38 GMT  
		Size: 18.0 KB (17970 bytes)  
		MIME: application/vnd.in-toto+json

## `influxdb:latest`

```console
$ docker pull influxdb@sha256:93e3e123c9253a72b57fa67f9bef24ed2705969fee860bbd72623f8750cc87df
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `influxdb:latest` - linux; amd64

```console
$ docker pull influxdb@sha256:c7e221886adfc18fd1ef5add0b14048bdcc06384d6ca1a39bca5c2e53f668c2e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **112.8 MB (112789889 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f66f331651156f22621d3d404cf3472a49077b9bf8da1854fc26fceb9a959356`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Tue, 08 Dec 2026 21:04:42 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update -y &&     apt-get install -y --no-install-recommends       ca-certificates       curl       gnupg       util-linux &&     apt-get clean &&     rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 21:04:43 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     curl -fL "https://github.com/TomWright/dasel/releases/download/v3.4.1/dasel_linux_${arch}.gz" | gzip -d > /usr/local/bin/dasel &&     case ${arch} in       amd64) echo '3c947a8dcd88856a32c172081db091c38059394fb57a15fa43871f6d046427e1  /usr/local/bin/dasel' ;;       arm64) echo 'a128c5554c53e6e4af880700adba1d212ce651db208da1592fb1cae0e959cbc6  /usr/local/bin/dasel' ;;     esac | sha256sum -c - &&     chmod +x /usr/local/bin/dasel &&     dasel version # buildkit
# Tue, 08 Dec 2026 21:04:43 GMT
RUN groupadd -r influxdb --gid=1000 &&     useradd -r -g influxdb --uid=1000 --create-home --home-dir=/home/influxdb --shell=/bin/bash influxdb # buildkit
# Tue, 08 Dec 2026 21:04:47 GMT
ENV INFLUXDB_VERSION=2.10.3
# Tue, 08 Dec 2026 21:04:47 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys       24C975CBA61A024EE1B631787C3D57159FC2F927 &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz"          -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc" &&     gpg --batch --verify "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc"                          "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz" &&     tar xzf "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz" &&     cp "influxdb2-${INFLUXDB_VERSION}/influxd" /usr/local/bin/influxd &&     rm -rf "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz"            "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc"            "influxdb2-${INFLUXDB_VERSION}" &&     influxd version # buildkit
# Tue, 08 Dec 2026 21:04:47 GMT
ENV INFLUX_CLI_VERSION=2.9.1
# Tue, 08 Dec 2026 21:04:48 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys       24C975CBA61A024EE1B631787C3D57159FC2F927 &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz"          -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc" &&     gpg --batch --verify "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc"                          "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz" &&     tar xzf "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz" -C /usr/local/bin ./influx &&     rm -rf "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz"            "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc" &&     influx version # buildkit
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
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c4675b794699b865b7c2bea4112373e20693b74bf3cd97ac1ee2ffd58b4af650`  
		Last Modified: Tue, 08 Dec 2026 21:05:01 GMT  
		Size: 9.6 MB (9624781 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:77d624a1b36190f21662d66dcb86377edaa5c37d8efe6e8e608ca5c0ccdb526b`  
		Last Modified: Tue, 08 Dec 2026 21:05:01 GMT  
		Size: 3.8 MB (3822786 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:50b8fe85ddd9965d86a60885bd368c784f79407358b3a551080cd56838617ed2`  
		Last Modified: Tue, 08 Dec 2026 21:05:01 GMT  
		Size: 3.2 KB (3230 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:94a5ce94f7703efc0a396e8f58b86451a9a02f67145c4ca3934ef48d5117176c`  
		Last Modified: Tue, 08 Dec 2026 21:05:03 GMT  
		Size: 57.6 MB (57607020 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd75e75d00cf1c38844d436a63317b789bf9e311017128153c8bebc52481d218`  
		Last Modified: Tue, 08 Dec 2026 21:05:02 GMT  
		Size: 13.5 MB (13476872 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee59b62cfcccce9f8c4063ae0da0f83696ebb9a97d2e175fc2942664afff923c`  
		Last Modified: Tue, 08 Dec 2026 21:05:02 GMT  
		Size: 207.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2dd49db1d4f487ccd7450d78c3cd903fdffd28f32c15f717e8b29756cfcf95b4`  
		Last Modified: Tue, 08 Dec 2026 21:05:02 GMT  
		Size: 233.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98d3501e8b663849488dc69f683150192a53e70600efb1199d2eaaa65c248079`  
		Last Modified: Tue, 08 Dec 2026 21:05:04 GMT  
		Size: 6.8 KB (6800 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:latest` - unknown; unknown

```console
$ docker pull influxdb@sha256:f4833498ceff2c1523a112bbf64624b4070db47ee31cf32b01d432997ff68eca
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2996084 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3a6b902973b59e225efdcbbdbeef8c4b7bb2585ae3d0d57e2094a9e14211d8eb`

```dockerfile
```

-	Layers:
	-	`sha256:89a02301148edfee1846094109409b2f460dfc1c62f44649fef8b21dadc0b1f3`  
		Last Modified: Tue, 08 Dec 2026 21:05:01 GMT  
		Size: 3.0 MB (2967460 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:39bca42958b49b3c4f463df543102e27ae618c06189a688c969cf105896f8f59`  
		Last Modified: Tue, 08 Dec 2026 21:05:01 GMT  
		Size: 28.6 KB (28624 bytes)  
		MIME: application/vnd.in-toto+json

### `influxdb:latest` - linux; arm64 variant v8

```console
$ docker pull influxdb@sha256:6ea462e059fa3f86fcfe3e43fa7d0f4b00544765bb55a7c7008ccf9a18b8b4c1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **108.1 MB (108119282 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d06c97088944d4358c1875da1258d3b80335677da2f407428e495d8100c28480`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Tue, 08 Dec 2026 21:04:36 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update -y &&     apt-get install -y --no-install-recommends       ca-certificates       curl       gnupg       util-linux &&     apt-get clean &&     rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 21:04:36 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     curl -fL "https://github.com/TomWright/dasel/releases/download/v3.4.1/dasel_linux_${arch}.gz" | gzip -d > /usr/local/bin/dasel &&     case ${arch} in       amd64) echo '3c947a8dcd88856a32c172081db091c38059394fb57a15fa43871f6d046427e1  /usr/local/bin/dasel' ;;       arm64) echo 'a128c5554c53e6e4af880700adba1d212ce651db208da1592fb1cae0e959cbc6  /usr/local/bin/dasel' ;;     esac | sha256sum -c - &&     chmod +x /usr/local/bin/dasel &&     dasel version # buildkit
# Tue, 08 Dec 2026 21:04:36 GMT
RUN groupadd -r influxdb --gid=1000 &&     useradd -r -g influxdb --uid=1000 --create-home --home-dir=/home/influxdb --shell=/bin/bash influxdb # buildkit
# Tue, 08 Dec 2026 21:04:40 GMT
ENV INFLUXDB_VERSION=2.10.3
# Tue, 08 Dec 2026 21:04:40 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys       24C975CBA61A024EE1B631787C3D57159FC2F927 &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz"          -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc" &&     gpg --batch --verify "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc"                          "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz" &&     tar xzf "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz" &&     cp "influxdb2-${INFLUXDB_VERSION}/influxd" /usr/local/bin/influxd &&     rm -rf "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz"            "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc"            "influxdb2-${INFLUXDB_VERSION}" &&     influxd version # buildkit
# Tue, 08 Dec 2026 21:04:40 GMT
ENV INFLUX_CLI_VERSION=2.9.1
# Tue, 08 Dec 2026 21:04:42 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys       24C975CBA61A024EE1B631787C3D57159FC2F927 &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz"          -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc" &&     gpg --batch --verify "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc"                          "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz" &&     tar xzf "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz" -C /usr/local/bin ./influx &&     rm -rf "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz"            "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc" &&     influx version # buildkit
# Tue, 08 Dec 2026 21:04:42 GMT
RUN mkdir /docker-entrypoint-initdb.d &&     mkdir -p /var/lib/influxdb2 &&     chown -R influxdb:influxdb /var/lib/influxdb2 &&     mkdir -p /etc/influxdb2 &&     chown -R influxdb:influxdb /etc/influxdb2 # buildkit
# Tue, 08 Dec 2026 21:04:42 GMT
VOLUME [/var/lib/influxdb2 /etc/influxdb2]
# Tue, 08 Dec 2026 21:04:42 GMT
COPY default-config.yml /etc/defaults/influxdb2/config.yml # buildkit
# Tue, 08 Dec 2026 21:04:42 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 08 Dec 2026 21:04:42 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 08 Dec 2026 21:04:42 GMT
CMD ["influxd"]
# Tue, 08 Dec 2026 21:04:42 GMT
EXPOSE map[8086/tcp:{}]
# Tue, 08 Dec 2026 21:04:42 GMT
ENV INFLUX_CONFIGS_PATH=/etc/influxdb2/influx-configs
# Tue, 08 Dec 2026 21:04:42 GMT
ENV INFLUXD_INIT_PORT=9999
# Tue, 08 Dec 2026 21:04:42 GMT
ENV INFLUXD_INIT_PING_ATTEMPTS=600
# Tue, 08 Dec 2026 21:04:42 GMT
ENV DOCKER_INFLUXDB_INIT_CLI_CONFIG_NAME=default
```

-	Layers:
	-	`sha256:7f1aa0b5c351d0542b2066749ed47608e5873bcdd1fd14f4df6f0a05cac02f8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:09 GMT  
		Size: 28.1 MB (28144305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d7461af8d083e11c9741c694775468b83b954c31dc0a78a10e0d3bc1ee640ce`  
		Last Modified: Tue, 08 Dec 2026 21:04:54 GMT  
		Size: 9.4 MB (9449028 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7815da4638f9827d4eb9a6729d61196b61812545db092dc1b1be984fd7a7c833`  
		Last Modified: Tue, 08 Dec 2026 21:04:54 GMT  
		Size: 3.5 MB (3459166 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4a92d00933020e98b53dcc5ceb1ffcd95ebd56be94eb97283d8a781db3b44d31`  
		Last Modified: Tue, 08 Dec 2026 21:04:54 GMT  
		Size: 3.2 KB (3230 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a51353e2fcb6f82badb2c9fee2013986d672e3e226cd16bdad17aa6536b7a92`  
		Last Modified: Tue, 08 Dec 2026 21:04:56 GMT  
		Size: 54.7 MB (54675406 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67c9ff3f4500a5e566525663f790f569b092a6bcacde6fa7079c44d10b1632bf`  
		Last Modified: Tue, 08 Dec 2026 21:04:55 GMT  
		Size: 12.4 MB (12380905 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5d2e5f431eec3630210ecdc26e5b45075fb3241e5eba3bfb94a1c94a81c38e8a`  
		Last Modified: Tue, 08 Dec 2026 21:04:55 GMT  
		Size: 208.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:65ec5bc90cb6ad51c8165da07e337343695d0f4ce9c81b0ea82523ff4045a666`  
		Last Modified: Tue, 08 Dec 2026 21:04:56 GMT  
		Size: 234.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0ca4d2c590779d17b4e46d7ecbfbc534e85675482afc9301416a91e0c48ddc09`  
		Last Modified: Tue, 08 Dec 2026 21:04:56 GMT  
		Size: 6.8 KB (6800 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:latest` - unknown; unknown

```console
$ docker pull influxdb@sha256:29bcb506a54564b07720d6d4e374fcc29d173eb3417f49a9e48b10a7531ecd02
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2995741 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6f312edc3b9c341a3cab8d5fab9d92be670ac039f94574551b85f737fc964d4f`

```dockerfile
```

-	Layers:
	-	`sha256:e54f63f9d01145a6b25044ce04798508f23bf6bb6794e446f5740801f250ef29`  
		Last Modified: Tue, 08 Dec 2026 21:04:54 GMT  
		Size: 3.0 MB (2966938 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0aa916a935bfea3b108dee5820cbbc6c425b5d5152ec721c72badffb8329bfc1`  
		Last Modified: Tue, 08 Dec 2026 21:04:54 GMT  
		Size: 28.8 KB (28803 bytes)  
		MIME: application/vnd.in-toto+json

## `influxdb:meta`

```console
$ docker pull influxdb@sha256:a8f805721d362c2b681c68d0e2bd5add4a9181bbb715984bebbd6201ec90eb0f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `influxdb:meta` - linux; amd64

```console
$ docker pull influxdb@sha256:1acf05c3a3f4989ee7b57a5b3e26264de91e7ea1c925660e4b44b10a58a76078
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **96.0 MB (96021691 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6b49ea68680b3e08f2cb606fdee4059fb64947463822ef63425f20f4e0b7c094`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd-meta"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:39:14 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 05:26:10 GMT
ENV INFLUXDB_VERSION=1.12.5-c1.12.5
# Tue, 24 Nov 2026 05:26:10 GMT
ENV INFLUXDB_PR=
# Tue, 24 Nov 2026 05:26:10 GMT
ENV INFLUXDB_PV=1.12.5-c1.12.5
# Tue, 24 Nov 2026 05:26:10 GMT
RUN curl -fsSLO "https://dl.influxdata.com/enterprise/releases/influxdb-meta_${INFLUXDB_PV}_amd64.deb.asc"          -fsSLO "https://dl.influxdata.com/enterprise/releases/influxdb-meta_${INFLUXDB_PV}_amd64.deb" &&     gpg --batch --keyserver hkp://keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb-meta_${INFLUXDB_PV}_amd64.deb.asc"         "influxdb-meta_${INFLUXDB_PV}_amd64.deb" &&     export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         "/influxdb-meta_${INFLUXDB_PV}_amd64.deb" &&     rm -r "influxdb-meta_${INFLUXDB_PV}_amd64.deb.asc"           "influxdb-meta_${INFLUXDB_PV}_amd64.deb"           /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 05:26:10 GMT
COPY influxdb-meta.conf /etc/influxdb/influxdb-meta.conf # buildkit
# Tue, 24 Nov 2026 05:26:10 GMT
EXPOSE map[8091/tcp:{}]
# Tue, 24 Nov 2026 05:26:10 GMT
VOLUME [/var/lib/influxdb]
# Tue, 24 Nov 2026 05:26:10 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 24 Nov 2026 05:26:10 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 24 Nov 2026 05:26:10 GMT
CMD ["influxd-meta"]
```

-	Layers:
	-	`sha256:1e6e7ca511b93bafc42241ad75a24d3a61d0ff7191dfcd2337b8c61b142d978b`  
		Last Modified: Tue, 24 Nov 2026 03:39:45 GMT  
		Size: 48.5 MB (48526379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bdae095a5e1967682906bd4de72089b39695c9f840e0639c2cae2c959288ec67`  
		Last Modified: Tue, 24 Nov 2026 04:39:23 GMT  
		Size: 23.9 MB (23873253 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39cd55a56b3eec6e6ae51ffc4fe67ca8a2e6686519b928126098f9e681f1cf40`  
		Last Modified: Tue, 24 Nov 2026 05:26:24 GMT  
		Size: 23.6 MB (23621492 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:699554ab956b144e433a80a4ba48b4abf9bedd0f65ab9537b25dc3c2d4ae5768`  
		Last Modified: Tue, 24 Nov 2026 05:26:24 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2bcf0892de9a64bc254007834e28b488e807f08c9d47eb12d1f801bb712d88d3`  
		Last Modified: Tue, 24 Nov 2026 05:26:24 GMT  
		Size: 372.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:meta` - unknown; unknown

```console
$ docker pull influxdb@sha256:71807407e8c7a8006b98e544d61f4f6b95cd4f2d939b8d83becbed6dc0638b5e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.6 MB (4610424 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0c0bf13171cfd50955c8e8a23962fb754d47ddeabc04f838fdc09994f90e0490`

```dockerfile
```

-	Layers:
	-	`sha256:e7ec27e3776e8f83a71d5098605da5e5f1f108a7f7a1c7ebd738c5dd29f6cde9`  
		Last Modified: Tue, 24 Nov 2026 05:26:24 GMT  
		Size: 4.6 MB (4597760 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:262b5daeaaed822f996232a022e7a4c7c40b06b81a62298b9678e7b76d059f28`  
		Last Modified: Tue, 24 Nov 2026 05:26:24 GMT  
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
