<!-- THIS FILE IS GENERATED VIA './update-remote.sh' -->

# Tags of `telegraf`

-	[`telegraf:1.39`](#telegraf139)
-	[`telegraf:1.39-alpine`](#telegraf139-alpine)
-	[`telegraf:1.39.3`](#telegraf1393)
-	[`telegraf:1.39.3-alpine`](#telegraf1393-alpine)
-	[`telegraf:1.40`](#telegraf140)
-	[`telegraf:1.40-alpine`](#telegraf140-alpine)
-	[`telegraf:1.40-scratch`](#telegraf140-scratch)
-	[`telegraf:1.40.4`](#telegraf1404)
-	[`telegraf:1.40.4-alpine`](#telegraf1404-alpine)
-	[`telegraf:1.40.4-scratch`](#telegraf1404-scratch)
-	[`telegraf:1.41`](#telegraf141)
-	[`telegraf:1.41-alpine`](#telegraf141-alpine)
-	[`telegraf:1.41-scratch`](#telegraf141-scratch)
-	[`telegraf:1.41.0`](#telegraf1410)
-	[`telegraf:1.41.0-alpine`](#telegraf1410-alpine)
-	[`telegraf:1.41.0-scratch`](#telegraf1410-scratch)
-	[`telegraf:alpine`](#telegrafalpine)
-	[`telegraf:latest`](#telegraflatest)
-	[`telegraf:scratch`](#telegrafscratch)

## `telegraf:1.39`

```console
$ docker pull telegraf@sha256:8c600821b86f78f62a91df2a976f0e762d4471685382f7743047cbc756de21fb
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `telegraf:1.39` - linux; amd64

```console
$ docker pull telegraf@sha256:f589e2103cf73f9d45613b588f8336c3791a0cd862bf1f98272cb229f76d04ac
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **177.6 MB (177618741 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fafc097a88b3e0055d93b7a05b559f8f7334813eafcf883d3154b2814a6f7f73`
-	Entrypoint: `["\/usr\/bin\/tini","--","\/entrypoint.sh"]`
-	Default Command: `["telegraf"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:40:42 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:44:03 GMT
RUN DEBIAN_FRONTEND=noninteractive apt-get update &&     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends iputils-ping snmp procps lm-sensors libcap2-bin tini &&     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:44:04 GMT
RUN set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done # buildkit
# Sat, 19 Dec 2026 03:44:09 GMT
ENV TELEGRAF_VERSION=1.39.3
# Sat, 19 Dec 2026 03:44:09 GMT
RUN ARCH= && dpkgArch="$(dpkg --print-architecture)" &&     case "${dpkgArch##*-}" in       amd64) ARCH='amd64';;       arm64) ARCH='arm64';;       armhf) ARCH='armhf';;       armel) ARCH='armel';;       *)     echo "Unsupported architecture: ${dpkgArch}"; exit 1;;     esac &&     wget --no-verbose https://dl.influxdata.com/telegraf/releases/telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb.asc &&     wget --no-verbose https://dl.influxdata.com/telegraf/releases/telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     gpg --batch --verify telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb.asc telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     dpkg -i telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     rm -f telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb* # buildkit
# Sat, 19 Dec 2026 03:44:09 GMT
EXPOSE map[8092/udp:{} 8094/tcp:{} 8125/udp:{}]
# Sat, 19 Dec 2026 03:44:09 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Sat, 19 Dec 2026 03:44:09 GMT
ENTRYPOINT ["/usr/bin/tini" "--" "/entrypoint.sh"]
# Sat, 19 Dec 2026 03:44:09 GMT
CMD ["telegraf"]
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
	-	`sha256:d7d0de505701b1938ca11fd92ee7c360143da381bf63bdeb9647ff878ad2ca3e`  
		Last Modified: Sat, 19 Dec 2026 03:44:31 GMT  
		Size: 19.3 MB (19290716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c6fd4a1d55e34e46ff10a239da3fb505c61e4a14510c4d019607232e6ff320b4`  
		Last Modified: Sat, 19 Dec 2026 03:44:30 GMT  
		Size: 5.1 KB (5055 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4aad749e52be3cbc00b3c163b99e2b17b03df1a1565b6eefdd2ef1ea8e746a03`  
		Last Modified: Sat, 19 Dec 2026 03:44:33 GMT  
		Size: 85.9 MB (85915239 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:755f67b9f371e77b309d6ec46e60629f516a9368ab64b9ec388ea312ee214ac2`  
		Last Modified: Sat, 19 Dec 2026 03:44:30 GMT  
		Size: 641.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `telegraf:1.39` - unknown; unknown

```console
$ docker pull telegraf@sha256:d5a5e7f74078ea5851dbde8d054f0163aeaa4f1fdcebc7ef0a0fc2884e31c754
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7532452 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:df293dc5131c47a7784199fd3e525c04f14eb4b4c5d2fcdac80de91df8625d11`

```dockerfile
```

-	Layers:
	-	`sha256:e896467e5409e07740055802a7db9fc8a0f527bd07566da3ac7e9cc067e68436`  
		Last Modified: Sat, 19 Dec 2026 03:44:30 GMT  
		Size: 7.5 MB (7517984 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e7ee078debd38eadb885bf8535556e2a7d6991a811a6bbe2e33c3838efc2731f`  
		Last Modified: Sat, 19 Dec 2026 03:44:30 GMT  
		Size: 14.5 KB (14468 bytes)  
		MIME: application/vnd.in-toto+json

### `telegraf:1.39` - linux; arm variant v7

```console
$ docker pull telegraf@sha256:91a5f790d1cca98f5eb9aafb7271a381d18fd1e7c4b58a6723df9da20d6ec426
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **163.8 MB (163822497 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:71ef419146afc7b46b035b2fa089982960dcf44adb2fc41d23661838d0ab3b9a`
-	Entrypoint: `["\/usr\/bin\/tini","--","\/entrypoint.sh"]`
-	Default Command: `["telegraf"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 05:15:57 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 06:42:01 GMT
RUN DEBIAN_FRONTEND=noninteractive apt-get update &&     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends iputils-ping snmp procps lm-sensors libcap2-bin tini &&     rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 06:42:02 GMT
RUN set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done # buildkit
# Tue, 24 Nov 2026 06:42:08 GMT
ENV TELEGRAF_VERSION=1.39.3
# Tue, 24 Nov 2026 06:42:08 GMT
RUN ARCH= && dpkgArch="$(dpkg --print-architecture)" &&     case "${dpkgArch##*-}" in       amd64) ARCH='amd64';;       arm64) ARCH='arm64';;       armhf) ARCH='armhf';;       armel) ARCH='armel';;       *)     echo "Unsupported architecture: ${dpkgArch}"; exit 1;;     esac &&     wget --no-verbose https://dl.influxdata.com/telegraf/releases/telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb.asc &&     wget --no-verbose https://dl.influxdata.com/telegraf/releases/telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     gpg --batch --verify telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb.asc telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     dpkg -i telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     rm -f telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb* # buildkit
# Tue, 24 Nov 2026 06:42:08 GMT
EXPOSE map[8092/udp:{} 8094/tcp:{} 8125/udp:{}]
# Tue, 24 Nov 2026 06:42:08 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 24 Nov 2026 06:42:08 GMT
ENTRYPOINT ["/usr/bin/tini" "--" "/entrypoint.sh"]
# Tue, 24 Nov 2026 06:42:08 GMT
CMD ["telegraf"]
```

-	Layers:
	-	`sha256:bf46e8a44ab51f3c808ab48aaf11399ad2da7d0966cd41620337234ab118fa7f`  
		Last Modified: Tue, 24 Nov 2026 03:39:44 GMT  
		Size: 44.2 MB (44223203 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dfd6ac0d814892f590af7533060e7d411f4b069b41846d6b77643c1ec671212d`  
		Last Modified: Tue, 24 Nov 2026 05:16:06 GMT  
		Size: 21.8 MB (21769445 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7246f1e192d90c8b687edb592f839ca06a4dcf7701eaed11404d01f4fe3e399d`  
		Last Modified: Tue, 24 Nov 2026 06:42:29 GMT  
		Size: 18.0 MB (17961295 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:73b52051ed1788c214e39af3856ff773a0974e344231f45f2bba250b8e60b2d8`  
		Last Modified: Tue, 24 Nov 2026 06:42:28 GMT  
		Size: 5.1 KB (5069 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bb789f90ed37e3fa60e36988255d7c751c4080b25d640a6d9e9212da145dd5ad`  
		Last Modified: Tue, 24 Nov 2026 06:42:31 GMT  
		Size: 79.9 MB (79862844 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:294af9f978f1fcf7053e6e51af8b557e5323d16b744e5f615bffdc36d752e290`  
		Last Modified: Tue, 24 Nov 2026 06:42:28 GMT  
		Size: 641.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `telegraf:1.39` - unknown; unknown

```console
$ docker pull telegraf@sha256:e666dad079f730f048894012fcc9829c744c580f866464bd3378ed3571adb5c8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.7 MB (6696625 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d1657a8640277c98d376cdd554d0e96c798cc6573a7698a2bdce6cf24b3ccebc`

```dockerfile
```

-	Layers:
	-	`sha256:8e1b2e8fd708d331487ac2ac8fbd362c62ce27af75799a321c331bc6a328046c`  
		Last Modified: Tue, 24 Nov 2026 06:42:29 GMT  
		Size: 6.7 MB (6682067 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0c59c3a92efc418edba444730202397e5d66dcecf26438f708d0a7957a5bc442`  
		Last Modified: Tue, 24 Nov 2026 06:42:28 GMT  
		Size: 14.6 KB (14558 bytes)  
		MIME: application/vnd.in-toto+json

### `telegraf:1.39` - linux; arm64 variant v8

```console
$ docker pull telegraf@sha256:d5f209e28bf5bea5035c6f9d004f5279565b6421809ff030a56778716b2b8c57
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **167.8 MB (167825190 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d4f2d17e4bc3c0c3d4bc898b940163adfd71d946b1495302c3109854294ebf70`
-	Entrypoint: `["\/usr\/bin\/tini","--","\/entrypoint.sh"]`
-	Default Command: `["telegraf"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:44:53 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:56:13 GMT
RUN DEBIAN_FRONTEND=noninteractive apt-get update &&     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends iputils-ping snmp procps lm-sensors libcap2-bin tini &&     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:56:14 GMT
RUN set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done # buildkit
# Sat, 19 Dec 2026 03:56:19 GMT
ENV TELEGRAF_VERSION=1.39.3
# Sat, 19 Dec 2026 03:56:19 GMT
RUN ARCH= && dpkgArch="$(dpkg --print-architecture)" &&     case "${dpkgArch##*-}" in       amd64) ARCH='amd64';;       arm64) ARCH='arm64';;       armhf) ARCH='armhf';;       armel) ARCH='armel';;       *)     echo "Unsupported architecture: ${dpkgArch}"; exit 1;;     esac &&     wget --no-verbose https://dl.influxdata.com/telegraf/releases/telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb.asc &&     wget --no-verbose https://dl.influxdata.com/telegraf/releases/telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     gpg --batch --verify telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb.asc telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     dpkg -i telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     rm -f telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb* # buildkit
# Sat, 19 Dec 2026 03:56:19 GMT
EXPOSE map[8092/udp:{} 8094/tcp:{} 8125/udp:{}]
# Sat, 19 Dec 2026 03:56:19 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Sat, 19 Dec 2026 03:56:19 GMT
ENTRYPOINT ["/usr/bin/tini" "--" "/entrypoint.sh"]
# Sat, 19 Dec 2026 03:56:19 GMT
CMD ["telegraf"]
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
	-	`sha256:7ff55a6483b4bbf069aed091dc34520be8ce5afb91a5d259e8d0b2ff8908323e`  
		Last Modified: Sat, 19 Dec 2026 03:56:40 GMT  
		Size: 19.2 MB (19194035 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8da4088eb13e092a9d1727e68b8d01615e90ce16e533b37971c5605b17e8e027`  
		Last Modified: Sat, 19 Dec 2026 03:56:39 GMT  
		Size: 5.1 KB (5055 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:42dc1274f5db6cb9c277c818e2dd7c3884cfd4506211968c97eed061cee29630`  
		Last Modified: Sat, 19 Dec 2026 03:56:42 GMT  
		Size: 76.8 MB (76753699 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5dc11b584ba5ce46af4a5c777d5b5959c9e7bd88245814e925fe2249e48f9ccd`  
		Last Modified: Sat, 19 Dec 2026 03:56:39 GMT  
		Size: 641.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `telegraf:1.39` - unknown; unknown

```console
$ docker pull telegraf@sha256:2de2e4474c3fad275f2504924073a8eedfbb496409e105afb1c10837e951bbfc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7527385 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4844856aa034709dfb6e046e52b38c1218b4a8e6875773427c7ea90b9274fc85`

```dockerfile
```

-	Layers:
	-	`sha256:9c896a9b5680e795f6276c62676f9b4a3dd5e0db7da9943f9ab56c3422b703b9`  
		Last Modified: Sat, 19 Dec 2026 03:56:40 GMT  
		Size: 7.5 MB (7512808 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:06798c5b03ca0c819d7dc2604be8f4bf8b92ffc444f28bc98154c0a737f8874a`  
		Last Modified: Sat, 19 Dec 2026 03:56:39 GMT  
		Size: 14.6 KB (14577 bytes)  
		MIME: application/vnd.in-toto+json

## `telegraf:1.39-alpine`

```console
$ docker pull telegraf@sha256:1d2c91ae422e3c739b34437467b70648ea9f6c1a4da4f3bd0c30197e8bb751a9
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `telegraf:1.39-alpine` - linux; amd64

```console
$ docker pull telegraf@sha256:56672090c8e4e020fe1c1e70dc0863496e97fce3fc4fb31802bd08ab4d307473
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **95.0 MB (95036785 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bcfdbd2b26499bcad8b4a7405fa203055c63a694f35eff70a37c553c4c7a22f8`
-	Entrypoint: `["\/sbin\/tini","--","\/entrypoint.sh"]`
-	Default Command: `["telegraf"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:51 GMT
ADD alpine-minirootfs-3.23.8-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:51 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 19:36:54 GMT
RUN echo 'hosts: files dns' >> /etc/nsswitch.conf # buildkit
# Thu, 05 Nov 2026 19:36:55 GMT
RUN apk add --no-cache iputils ca-certificates net-snmp-tools procps lm_sensors tzdata setpriv libcap tini &&     update-ca-certificates # buildkit
# Thu, 05 Nov 2026 19:37:03 GMT
ENV TELEGRAF_VERSION=1.39.3
# Thu, 05 Nov 2026 19:37:03 GMT
RUN ARCH= &&     case "$(apk --print-arch)" in         x86_64) ARCH='amd64';;         aarch64) ARCH='arm64';;         *) echo "Unsupported architecture: $(apk --print-arch)"; exit 1;;     esac &&     set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     apk add --no-cache --virtual .build-deps wget gnupg tar &&     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done &&     wget --no-verbose https://dl.influxdata.com/telegraf/releases/telegraf-${TELEGRAF_VERSION}_linux_${ARCH}.tar.gz.asc &&     wget --no-verbose https://dl.influxdata.com/telegraf/releases/telegraf-${TELEGRAF_VERSION}_linux_${ARCH}.tar.gz &&     gpg --batch --verify telegraf-${TELEGRAF_VERSION}_linux_${ARCH}.tar.gz.asc telegraf-${TELEGRAF_VERSION}_linux_${ARCH}.tar.gz &&     mkdir -p /usr/src /etc/telegraf &&     tar -C /usr/src -xzf telegraf-${TELEGRAF_VERSION}_linux_${ARCH}.tar.gz &&     mv /usr/src/telegraf*/etc/telegraf/telegraf.conf /etc/telegraf/ &&     mkdir /etc/telegraf/telegraf.d &&     cp -a /usr/src/telegraf*/usr/bin/telegraf /usr/bin/ &&     gpgconf --kill all &&     rm -rf *.tar.gz* /usr/src /root/.gnupg &&     apk del .build-deps &&     addgroup -S telegraf &&     adduser -S telegraf -G telegraf &&     chown -R telegraf:telegraf /etc/telegraf &&     for g in $(id -Gn root); do [ "$g" = 'root' ] || delgroup root "$g"; done # buildkit
# Thu, 05 Nov 2026 19:37:03 GMT
EXPOSE map[8092/udp:{} 8094/tcp:{} 8125/udp:{}]
# Thu, 05 Nov 2026 19:37:03 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Thu, 05 Nov 2026 19:37:03 GMT
ENTRYPOINT ["/sbin/tini" "--" "/entrypoint.sh"]
# Thu, 05 Nov 2026 19:37:03 GMT
CMD ["telegraf"]
```

-	Layers:
	-	`sha256:74c614fb2c68574f50c582dcc9c18c46618bd6ff2019768190aacfb861ce51d2`  
		Last Modified: Thu, 05 Nov 2026 18:00:58 GMT  
		Size: 3.9 MB (3852589 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc77a4a6168dd1009ee3bf3704924f2ca96a2717e15c4b259f07757e786f9c47`  
		Last Modified: Thu, 05 Nov 2026 19:37:17 GMT  
		Size: 280.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:60eff330c2b4c7513ca7f2d1fecc9a305ee1b1b49156c4dcbc5f31bfcec5d9ad`  
		Last Modified: Thu, 05 Nov 2026 19:37:18 GMT  
		Size: 2.6 MB (2578254 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e5671c2e30c4212b7dedd7c041adaef29608e8782cd182715f09287efd13fdb0`  
		Last Modified: Thu, 05 Nov 2026 19:37:20 GMT  
		Size: 88.6 MB (88605027 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5db6e7a4dc6af0651176a73fb7674d9ac227a93f471e02217e306db102d57812`  
		Last Modified: Thu, 05 Nov 2026 19:37:17 GMT  
		Size: 635.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `telegraf:1.39-alpine` - unknown; unknown

```console
$ docker pull telegraf@sha256:e21a018b2e40468332f03cd693b834b8f97b23bdd1b49a482aa6839252fe19f6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.2 MB (1162597 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7c0b727479b028dab3fca93b11a411f3a9a1fa7e07b5b9472353207f21456d69`

```dockerfile
```

-	Layers:
	-	`sha256:5f9a38cd36fb97a4e25e51e386dc2d9ce0dfa49a7bdca0ff6349a1b108576201`  
		Last Modified: Thu, 05 Nov 2026 19:37:18 GMT  
		Size: 1.1 MB (1147111 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ca2ecc0fa0f80954fb1ff165618805f0e940ed28ac9c912173c2f9f4ad1ac0c0`  
		Last Modified: Thu, 05 Nov 2026 19:37:17 GMT  
		Size: 15.5 KB (15486 bytes)  
		MIME: application/vnd.in-toto+json

### `telegraf:1.39-alpine` - linux; arm64 variant v8

```console
$ docker pull telegraf@sha256:eaec54f9e7bb4ca56e8a8062edc46f6bab09e64d2dd730fd606ab6f7117a443f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **86.3 MB (86257490 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b73ceb5d914870ffe6e8ee272040e9cc4a5f3702668a45525cbfcf2d48293f4d`
-	Entrypoint: `["\/sbin\/tini","--","\/entrypoint.sh"]`
-	Default Command: `["telegraf"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:48 GMT
ADD alpine-minirootfs-3.23.8-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:48 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 19:40:27 GMT
RUN echo 'hosts: files dns' >> /etc/nsswitch.conf # buildkit
# Thu, 05 Nov 2026 19:40:28 GMT
RUN apk add --no-cache iputils ca-certificates net-snmp-tools procps lm_sensors tzdata setpriv libcap tini &&     update-ca-certificates # buildkit
# Thu, 05 Nov 2026 19:40:35 GMT
ENV TELEGRAF_VERSION=1.39.3
# Thu, 05 Nov 2026 19:40:35 GMT
RUN ARCH= &&     case "$(apk --print-arch)" in         x86_64) ARCH='amd64';;         aarch64) ARCH='arm64';;         *) echo "Unsupported architecture: $(apk --print-arch)"; exit 1;;     esac &&     set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     apk add --no-cache --virtual .build-deps wget gnupg tar &&     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done &&     wget --no-verbose https://dl.influxdata.com/telegraf/releases/telegraf-${TELEGRAF_VERSION}_linux_${ARCH}.tar.gz.asc &&     wget --no-verbose https://dl.influxdata.com/telegraf/releases/telegraf-${TELEGRAF_VERSION}_linux_${ARCH}.tar.gz &&     gpg --batch --verify telegraf-${TELEGRAF_VERSION}_linux_${ARCH}.tar.gz.asc telegraf-${TELEGRAF_VERSION}_linux_${ARCH}.tar.gz &&     mkdir -p /usr/src /etc/telegraf &&     tar -C /usr/src -xzf telegraf-${TELEGRAF_VERSION}_linux_${ARCH}.tar.gz &&     mv /usr/src/telegraf*/etc/telegraf/telegraf.conf /etc/telegraf/ &&     mkdir /etc/telegraf/telegraf.d &&     cp -a /usr/src/telegraf*/usr/bin/telegraf /usr/bin/ &&     gpgconf --kill all &&     rm -rf *.tar.gz* /usr/src /root/.gnupg &&     apk del .build-deps &&     addgroup -S telegraf &&     adduser -S telegraf -G telegraf &&     chown -R telegraf:telegraf /etc/telegraf &&     for g in $(id -Gn root); do [ "$g" = 'root' ] || delgroup root "$g"; done # buildkit
# Thu, 05 Nov 2026 19:40:35 GMT
EXPOSE map[8092/udp:{} 8094/tcp:{} 8125/udp:{}]
# Thu, 05 Nov 2026 19:40:35 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Thu, 05 Nov 2026 19:40:35 GMT
ENTRYPOINT ["/sbin/tini" "--" "/entrypoint.sh"]
# Thu, 05 Nov 2026 19:40:35 GMT
CMD ["telegraf"]
```

-	Layers:
	-	`sha256:0aeae9e5c96856ad8a51ac2a81bf4ce73766c2199992b92fd9302dd7ec7a38de`  
		Last Modified: Thu, 05 Nov 2026 18:00:56 GMT  
		Size: 4.2 MB (4190221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:06b8f7c1fb245835c220718893938b9516fb338ad8fd641c9a56f542641f1467`  
		Last Modified: Thu, 05 Nov 2026 19:40:49 GMT  
		Size: 280.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:78b649863ab558701ab4396ffae6dbc954f6c59ab3d5b2e28a9eb7f762519843`  
		Last Modified: Thu, 05 Nov 2026 19:40:49 GMT  
		Size: 2.6 MB (2628517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:afbe70d91ae7da4576ad49cf387717920f8b894e392f625b2a1877c1205691a1`  
		Last Modified: Thu, 05 Nov 2026 19:40:51 GMT  
		Size: 79.4 MB (79437836 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d0aa91b2a417c2cd1659c16a975dd5d904ceafbc14c145357b41ecf7c35d6ea5`  
		Last Modified: Thu, 05 Nov 2026 19:40:49 GMT  
		Size: 636.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `telegraf:1.39-alpine` - unknown; unknown

```console
$ docker pull telegraf@sha256:b7d7c79b441526eea4d538bc6f73383460404477d02935ed8313a561ada3ef27
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.2 MB (1157684 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b558db8b80deeed0d20abd743aa7db7f04f201f839e24ac590168f1dc3a45415`

```dockerfile
```

-	Layers:
	-	`sha256:e574ab679df0039c1c0032046967d322f0dfe1e4a458b8c906bcd6028bccd774`  
		Last Modified: Thu, 05 Nov 2026 19:40:49 GMT  
		Size: 1.1 MB (1142088 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fb912e5ac5a04d5ab1f4959abe6c5fff047b21ca417a37d4cf392bd1e09711e6`  
		Last Modified: Thu, 05 Nov 2026 19:40:49 GMT  
		Size: 15.6 KB (15596 bytes)  
		MIME: application/vnd.in-toto+json

## `telegraf:1.39.3`

```console
$ docker pull telegraf@sha256:8c600821b86f78f62a91df2a976f0e762d4471685382f7743047cbc756de21fb
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `telegraf:1.39.3` - linux; amd64

```console
$ docker pull telegraf@sha256:f589e2103cf73f9d45613b588f8336c3791a0cd862bf1f98272cb229f76d04ac
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **177.6 MB (177618741 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fafc097a88b3e0055d93b7a05b559f8f7334813eafcf883d3154b2814a6f7f73`
-	Entrypoint: `["\/usr\/bin\/tini","--","\/entrypoint.sh"]`
-	Default Command: `["telegraf"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:40:42 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:44:03 GMT
RUN DEBIAN_FRONTEND=noninteractive apt-get update &&     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends iputils-ping snmp procps lm-sensors libcap2-bin tini &&     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:44:04 GMT
RUN set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done # buildkit
# Sat, 19 Dec 2026 03:44:09 GMT
ENV TELEGRAF_VERSION=1.39.3
# Sat, 19 Dec 2026 03:44:09 GMT
RUN ARCH= && dpkgArch="$(dpkg --print-architecture)" &&     case "${dpkgArch##*-}" in       amd64) ARCH='amd64';;       arm64) ARCH='arm64';;       armhf) ARCH='armhf';;       armel) ARCH='armel';;       *)     echo "Unsupported architecture: ${dpkgArch}"; exit 1;;     esac &&     wget --no-verbose https://dl.influxdata.com/telegraf/releases/telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb.asc &&     wget --no-verbose https://dl.influxdata.com/telegraf/releases/telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     gpg --batch --verify telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb.asc telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     dpkg -i telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     rm -f telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb* # buildkit
# Sat, 19 Dec 2026 03:44:09 GMT
EXPOSE map[8092/udp:{} 8094/tcp:{} 8125/udp:{}]
# Sat, 19 Dec 2026 03:44:09 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Sat, 19 Dec 2026 03:44:09 GMT
ENTRYPOINT ["/usr/bin/tini" "--" "/entrypoint.sh"]
# Sat, 19 Dec 2026 03:44:09 GMT
CMD ["telegraf"]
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
	-	`sha256:d7d0de505701b1938ca11fd92ee7c360143da381bf63bdeb9647ff878ad2ca3e`  
		Last Modified: Sat, 19 Dec 2026 03:44:31 GMT  
		Size: 19.3 MB (19290716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c6fd4a1d55e34e46ff10a239da3fb505c61e4a14510c4d019607232e6ff320b4`  
		Last Modified: Sat, 19 Dec 2026 03:44:30 GMT  
		Size: 5.1 KB (5055 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4aad749e52be3cbc00b3c163b99e2b17b03df1a1565b6eefdd2ef1ea8e746a03`  
		Last Modified: Sat, 19 Dec 2026 03:44:33 GMT  
		Size: 85.9 MB (85915239 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:755f67b9f371e77b309d6ec46e60629f516a9368ab64b9ec388ea312ee214ac2`  
		Last Modified: Sat, 19 Dec 2026 03:44:30 GMT  
		Size: 641.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `telegraf:1.39.3` - unknown; unknown

```console
$ docker pull telegraf@sha256:d5a5e7f74078ea5851dbde8d054f0163aeaa4f1fdcebc7ef0a0fc2884e31c754
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7532452 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:df293dc5131c47a7784199fd3e525c04f14eb4b4c5d2fcdac80de91df8625d11`

```dockerfile
```

-	Layers:
	-	`sha256:e896467e5409e07740055802a7db9fc8a0f527bd07566da3ac7e9cc067e68436`  
		Last Modified: Sat, 19 Dec 2026 03:44:30 GMT  
		Size: 7.5 MB (7517984 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e7ee078debd38eadb885bf8535556e2a7d6991a811a6bbe2e33c3838efc2731f`  
		Last Modified: Sat, 19 Dec 2026 03:44:30 GMT  
		Size: 14.5 KB (14468 bytes)  
		MIME: application/vnd.in-toto+json

### `telegraf:1.39.3` - linux; arm variant v7

```console
$ docker pull telegraf@sha256:91a5f790d1cca98f5eb9aafb7271a381d18fd1e7c4b58a6723df9da20d6ec426
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **163.8 MB (163822497 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:71ef419146afc7b46b035b2fa089982960dcf44adb2fc41d23661838d0ab3b9a`
-	Entrypoint: `["\/usr\/bin\/tini","--","\/entrypoint.sh"]`
-	Default Command: `["telegraf"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 05:15:57 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 06:42:01 GMT
RUN DEBIAN_FRONTEND=noninteractive apt-get update &&     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends iputils-ping snmp procps lm-sensors libcap2-bin tini &&     rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 06:42:02 GMT
RUN set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done # buildkit
# Tue, 24 Nov 2026 06:42:08 GMT
ENV TELEGRAF_VERSION=1.39.3
# Tue, 24 Nov 2026 06:42:08 GMT
RUN ARCH= && dpkgArch="$(dpkg --print-architecture)" &&     case "${dpkgArch##*-}" in       amd64) ARCH='amd64';;       arm64) ARCH='arm64';;       armhf) ARCH='armhf';;       armel) ARCH='armel';;       *)     echo "Unsupported architecture: ${dpkgArch}"; exit 1;;     esac &&     wget --no-verbose https://dl.influxdata.com/telegraf/releases/telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb.asc &&     wget --no-verbose https://dl.influxdata.com/telegraf/releases/telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     gpg --batch --verify telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb.asc telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     dpkg -i telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     rm -f telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb* # buildkit
# Tue, 24 Nov 2026 06:42:08 GMT
EXPOSE map[8092/udp:{} 8094/tcp:{} 8125/udp:{}]
# Tue, 24 Nov 2026 06:42:08 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 24 Nov 2026 06:42:08 GMT
ENTRYPOINT ["/usr/bin/tini" "--" "/entrypoint.sh"]
# Tue, 24 Nov 2026 06:42:08 GMT
CMD ["telegraf"]
```

-	Layers:
	-	`sha256:bf46e8a44ab51f3c808ab48aaf11399ad2da7d0966cd41620337234ab118fa7f`  
		Last Modified: Tue, 24 Nov 2026 03:39:44 GMT  
		Size: 44.2 MB (44223203 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dfd6ac0d814892f590af7533060e7d411f4b069b41846d6b77643c1ec671212d`  
		Last Modified: Tue, 24 Nov 2026 05:16:06 GMT  
		Size: 21.8 MB (21769445 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7246f1e192d90c8b687edb592f839ca06a4dcf7701eaed11404d01f4fe3e399d`  
		Last Modified: Tue, 24 Nov 2026 06:42:29 GMT  
		Size: 18.0 MB (17961295 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:73b52051ed1788c214e39af3856ff773a0974e344231f45f2bba250b8e60b2d8`  
		Last Modified: Tue, 24 Nov 2026 06:42:28 GMT  
		Size: 5.1 KB (5069 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bb789f90ed37e3fa60e36988255d7c751c4080b25d640a6d9e9212da145dd5ad`  
		Last Modified: Tue, 24 Nov 2026 06:42:31 GMT  
		Size: 79.9 MB (79862844 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:294af9f978f1fcf7053e6e51af8b557e5323d16b744e5f615bffdc36d752e290`  
		Last Modified: Tue, 24 Nov 2026 06:42:28 GMT  
		Size: 641.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `telegraf:1.39.3` - unknown; unknown

```console
$ docker pull telegraf@sha256:e666dad079f730f048894012fcc9829c744c580f866464bd3378ed3571adb5c8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.7 MB (6696625 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d1657a8640277c98d376cdd554d0e96c798cc6573a7698a2bdce6cf24b3ccebc`

```dockerfile
```

-	Layers:
	-	`sha256:8e1b2e8fd708d331487ac2ac8fbd362c62ce27af75799a321c331bc6a328046c`  
		Last Modified: Tue, 24 Nov 2026 06:42:29 GMT  
		Size: 6.7 MB (6682067 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0c59c3a92efc418edba444730202397e5d66dcecf26438f708d0a7957a5bc442`  
		Last Modified: Tue, 24 Nov 2026 06:42:28 GMT  
		Size: 14.6 KB (14558 bytes)  
		MIME: application/vnd.in-toto+json

### `telegraf:1.39.3` - linux; arm64 variant v8

```console
$ docker pull telegraf@sha256:d5f209e28bf5bea5035c6f9d004f5279565b6421809ff030a56778716b2b8c57
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **167.8 MB (167825190 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d4f2d17e4bc3c0c3d4bc898b940163adfd71d946b1495302c3109854294ebf70`
-	Entrypoint: `["\/usr\/bin\/tini","--","\/entrypoint.sh"]`
-	Default Command: `["telegraf"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:44:53 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:56:13 GMT
RUN DEBIAN_FRONTEND=noninteractive apt-get update &&     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends iputils-ping snmp procps lm-sensors libcap2-bin tini &&     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:56:14 GMT
RUN set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done # buildkit
# Sat, 19 Dec 2026 03:56:19 GMT
ENV TELEGRAF_VERSION=1.39.3
# Sat, 19 Dec 2026 03:56:19 GMT
RUN ARCH= && dpkgArch="$(dpkg --print-architecture)" &&     case "${dpkgArch##*-}" in       amd64) ARCH='amd64';;       arm64) ARCH='arm64';;       armhf) ARCH='armhf';;       armel) ARCH='armel';;       *)     echo "Unsupported architecture: ${dpkgArch}"; exit 1;;     esac &&     wget --no-verbose https://dl.influxdata.com/telegraf/releases/telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb.asc &&     wget --no-verbose https://dl.influxdata.com/telegraf/releases/telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     gpg --batch --verify telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb.asc telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     dpkg -i telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     rm -f telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb* # buildkit
# Sat, 19 Dec 2026 03:56:19 GMT
EXPOSE map[8092/udp:{} 8094/tcp:{} 8125/udp:{}]
# Sat, 19 Dec 2026 03:56:19 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Sat, 19 Dec 2026 03:56:19 GMT
ENTRYPOINT ["/usr/bin/tini" "--" "/entrypoint.sh"]
# Sat, 19 Dec 2026 03:56:19 GMT
CMD ["telegraf"]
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
	-	`sha256:7ff55a6483b4bbf069aed091dc34520be8ce5afb91a5d259e8d0b2ff8908323e`  
		Last Modified: Sat, 19 Dec 2026 03:56:40 GMT  
		Size: 19.2 MB (19194035 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8da4088eb13e092a9d1727e68b8d01615e90ce16e533b37971c5605b17e8e027`  
		Last Modified: Sat, 19 Dec 2026 03:56:39 GMT  
		Size: 5.1 KB (5055 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:42dc1274f5db6cb9c277c818e2dd7c3884cfd4506211968c97eed061cee29630`  
		Last Modified: Sat, 19 Dec 2026 03:56:42 GMT  
		Size: 76.8 MB (76753699 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5dc11b584ba5ce46af4a5c777d5b5959c9e7bd88245814e925fe2249e48f9ccd`  
		Last Modified: Sat, 19 Dec 2026 03:56:39 GMT  
		Size: 641.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `telegraf:1.39.3` - unknown; unknown

```console
$ docker pull telegraf@sha256:2de2e4474c3fad275f2504924073a8eedfbb496409e105afb1c10837e951bbfc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7527385 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4844856aa034709dfb6e046e52b38c1218b4a8e6875773427c7ea90b9274fc85`

```dockerfile
```

-	Layers:
	-	`sha256:9c896a9b5680e795f6276c62676f9b4a3dd5e0db7da9943f9ab56c3422b703b9`  
		Last Modified: Sat, 19 Dec 2026 03:56:40 GMT  
		Size: 7.5 MB (7512808 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:06798c5b03ca0c819d7dc2604be8f4bf8b92ffc444f28bc98154c0a737f8874a`  
		Last Modified: Sat, 19 Dec 2026 03:56:39 GMT  
		Size: 14.6 KB (14577 bytes)  
		MIME: application/vnd.in-toto+json

## `telegraf:1.39.3-alpine`

```console
$ docker pull telegraf@sha256:1d2c91ae422e3c739b34437467b70648ea9f6c1a4da4f3bd0c30197e8bb751a9
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `telegraf:1.39.3-alpine` - linux; amd64

```console
$ docker pull telegraf@sha256:56672090c8e4e020fe1c1e70dc0863496e97fce3fc4fb31802bd08ab4d307473
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **95.0 MB (95036785 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bcfdbd2b26499bcad8b4a7405fa203055c63a694f35eff70a37c553c4c7a22f8`
-	Entrypoint: `["\/sbin\/tini","--","\/entrypoint.sh"]`
-	Default Command: `["telegraf"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:51 GMT
ADD alpine-minirootfs-3.23.8-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:51 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 19:36:54 GMT
RUN echo 'hosts: files dns' >> /etc/nsswitch.conf # buildkit
# Thu, 05 Nov 2026 19:36:55 GMT
RUN apk add --no-cache iputils ca-certificates net-snmp-tools procps lm_sensors tzdata setpriv libcap tini &&     update-ca-certificates # buildkit
# Thu, 05 Nov 2026 19:37:03 GMT
ENV TELEGRAF_VERSION=1.39.3
# Thu, 05 Nov 2026 19:37:03 GMT
RUN ARCH= &&     case "$(apk --print-arch)" in         x86_64) ARCH='amd64';;         aarch64) ARCH='arm64';;         *) echo "Unsupported architecture: $(apk --print-arch)"; exit 1;;     esac &&     set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     apk add --no-cache --virtual .build-deps wget gnupg tar &&     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done &&     wget --no-verbose https://dl.influxdata.com/telegraf/releases/telegraf-${TELEGRAF_VERSION}_linux_${ARCH}.tar.gz.asc &&     wget --no-verbose https://dl.influxdata.com/telegraf/releases/telegraf-${TELEGRAF_VERSION}_linux_${ARCH}.tar.gz &&     gpg --batch --verify telegraf-${TELEGRAF_VERSION}_linux_${ARCH}.tar.gz.asc telegraf-${TELEGRAF_VERSION}_linux_${ARCH}.tar.gz &&     mkdir -p /usr/src /etc/telegraf &&     tar -C /usr/src -xzf telegraf-${TELEGRAF_VERSION}_linux_${ARCH}.tar.gz &&     mv /usr/src/telegraf*/etc/telegraf/telegraf.conf /etc/telegraf/ &&     mkdir /etc/telegraf/telegraf.d &&     cp -a /usr/src/telegraf*/usr/bin/telegraf /usr/bin/ &&     gpgconf --kill all &&     rm -rf *.tar.gz* /usr/src /root/.gnupg &&     apk del .build-deps &&     addgroup -S telegraf &&     adduser -S telegraf -G telegraf &&     chown -R telegraf:telegraf /etc/telegraf &&     for g in $(id -Gn root); do [ "$g" = 'root' ] || delgroup root "$g"; done # buildkit
# Thu, 05 Nov 2026 19:37:03 GMT
EXPOSE map[8092/udp:{} 8094/tcp:{} 8125/udp:{}]
# Thu, 05 Nov 2026 19:37:03 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Thu, 05 Nov 2026 19:37:03 GMT
ENTRYPOINT ["/sbin/tini" "--" "/entrypoint.sh"]
# Thu, 05 Nov 2026 19:37:03 GMT
CMD ["telegraf"]
```

-	Layers:
	-	`sha256:74c614fb2c68574f50c582dcc9c18c46618bd6ff2019768190aacfb861ce51d2`  
		Last Modified: Thu, 05 Nov 2026 18:00:58 GMT  
		Size: 3.9 MB (3852589 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc77a4a6168dd1009ee3bf3704924f2ca96a2717e15c4b259f07757e786f9c47`  
		Last Modified: Thu, 05 Nov 2026 19:37:17 GMT  
		Size: 280.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:60eff330c2b4c7513ca7f2d1fecc9a305ee1b1b49156c4dcbc5f31bfcec5d9ad`  
		Last Modified: Thu, 05 Nov 2026 19:37:18 GMT  
		Size: 2.6 MB (2578254 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e5671c2e30c4212b7dedd7c041adaef29608e8782cd182715f09287efd13fdb0`  
		Last Modified: Thu, 05 Nov 2026 19:37:20 GMT  
		Size: 88.6 MB (88605027 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5db6e7a4dc6af0651176a73fb7674d9ac227a93f471e02217e306db102d57812`  
		Last Modified: Thu, 05 Nov 2026 19:37:17 GMT  
		Size: 635.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `telegraf:1.39.3-alpine` - unknown; unknown

```console
$ docker pull telegraf@sha256:e21a018b2e40468332f03cd693b834b8f97b23bdd1b49a482aa6839252fe19f6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.2 MB (1162597 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7c0b727479b028dab3fca93b11a411f3a9a1fa7e07b5b9472353207f21456d69`

```dockerfile
```

-	Layers:
	-	`sha256:5f9a38cd36fb97a4e25e51e386dc2d9ce0dfa49a7bdca0ff6349a1b108576201`  
		Last Modified: Thu, 05 Nov 2026 19:37:18 GMT  
		Size: 1.1 MB (1147111 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ca2ecc0fa0f80954fb1ff165618805f0e940ed28ac9c912173c2f9f4ad1ac0c0`  
		Last Modified: Thu, 05 Nov 2026 19:37:17 GMT  
		Size: 15.5 KB (15486 bytes)  
		MIME: application/vnd.in-toto+json

### `telegraf:1.39.3-alpine` - linux; arm64 variant v8

```console
$ docker pull telegraf@sha256:eaec54f9e7bb4ca56e8a8062edc46f6bab09e64d2dd730fd606ab6f7117a443f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **86.3 MB (86257490 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b73ceb5d914870ffe6e8ee272040e9cc4a5f3702668a45525cbfcf2d48293f4d`
-	Entrypoint: `["\/sbin\/tini","--","\/entrypoint.sh"]`
-	Default Command: `["telegraf"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:48 GMT
ADD alpine-minirootfs-3.23.8-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:48 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 19:40:27 GMT
RUN echo 'hosts: files dns' >> /etc/nsswitch.conf # buildkit
# Thu, 05 Nov 2026 19:40:28 GMT
RUN apk add --no-cache iputils ca-certificates net-snmp-tools procps lm_sensors tzdata setpriv libcap tini &&     update-ca-certificates # buildkit
# Thu, 05 Nov 2026 19:40:35 GMT
ENV TELEGRAF_VERSION=1.39.3
# Thu, 05 Nov 2026 19:40:35 GMT
RUN ARCH= &&     case "$(apk --print-arch)" in         x86_64) ARCH='amd64';;         aarch64) ARCH='arm64';;         *) echo "Unsupported architecture: $(apk --print-arch)"; exit 1;;     esac &&     set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     apk add --no-cache --virtual .build-deps wget gnupg tar &&     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done &&     wget --no-verbose https://dl.influxdata.com/telegraf/releases/telegraf-${TELEGRAF_VERSION}_linux_${ARCH}.tar.gz.asc &&     wget --no-verbose https://dl.influxdata.com/telegraf/releases/telegraf-${TELEGRAF_VERSION}_linux_${ARCH}.tar.gz &&     gpg --batch --verify telegraf-${TELEGRAF_VERSION}_linux_${ARCH}.tar.gz.asc telegraf-${TELEGRAF_VERSION}_linux_${ARCH}.tar.gz &&     mkdir -p /usr/src /etc/telegraf &&     tar -C /usr/src -xzf telegraf-${TELEGRAF_VERSION}_linux_${ARCH}.tar.gz &&     mv /usr/src/telegraf*/etc/telegraf/telegraf.conf /etc/telegraf/ &&     mkdir /etc/telegraf/telegraf.d &&     cp -a /usr/src/telegraf*/usr/bin/telegraf /usr/bin/ &&     gpgconf --kill all &&     rm -rf *.tar.gz* /usr/src /root/.gnupg &&     apk del .build-deps &&     addgroup -S telegraf &&     adduser -S telegraf -G telegraf &&     chown -R telegraf:telegraf /etc/telegraf &&     for g in $(id -Gn root); do [ "$g" = 'root' ] || delgroup root "$g"; done # buildkit
# Thu, 05 Nov 2026 19:40:35 GMT
EXPOSE map[8092/udp:{} 8094/tcp:{} 8125/udp:{}]
# Thu, 05 Nov 2026 19:40:35 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Thu, 05 Nov 2026 19:40:35 GMT
ENTRYPOINT ["/sbin/tini" "--" "/entrypoint.sh"]
# Thu, 05 Nov 2026 19:40:35 GMT
CMD ["telegraf"]
```

-	Layers:
	-	`sha256:0aeae9e5c96856ad8a51ac2a81bf4ce73766c2199992b92fd9302dd7ec7a38de`  
		Last Modified: Thu, 05 Nov 2026 18:00:56 GMT  
		Size: 4.2 MB (4190221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:06b8f7c1fb245835c220718893938b9516fb338ad8fd641c9a56f542641f1467`  
		Last Modified: Thu, 05 Nov 2026 19:40:49 GMT  
		Size: 280.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:78b649863ab558701ab4396ffae6dbc954f6c59ab3d5b2e28a9eb7f762519843`  
		Last Modified: Thu, 05 Nov 2026 19:40:49 GMT  
		Size: 2.6 MB (2628517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:afbe70d91ae7da4576ad49cf387717920f8b894e392f625b2a1877c1205691a1`  
		Last Modified: Thu, 05 Nov 2026 19:40:51 GMT  
		Size: 79.4 MB (79437836 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d0aa91b2a417c2cd1659c16a975dd5d904ceafbc14c145357b41ecf7c35d6ea5`  
		Last Modified: Thu, 05 Nov 2026 19:40:49 GMT  
		Size: 636.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `telegraf:1.39.3-alpine` - unknown; unknown

```console
$ docker pull telegraf@sha256:b7d7c79b441526eea4d538bc6f73383460404477d02935ed8313a561ada3ef27
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.2 MB (1157684 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b558db8b80deeed0d20abd743aa7db7f04f201f839e24ac590168f1dc3a45415`

```dockerfile
```

-	Layers:
	-	`sha256:e574ab679df0039c1c0032046967d322f0dfe1e4a458b8c906bcd6028bccd774`  
		Last Modified: Thu, 05 Nov 2026 19:40:49 GMT  
		Size: 1.1 MB (1142088 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fb912e5ac5a04d5ab1f4959abe6c5fff047b21ca417a37d4cf392bd1e09711e6`  
		Last Modified: Thu, 05 Nov 2026 19:40:49 GMT  
		Size: 15.6 KB (15596 bytes)  
		MIME: application/vnd.in-toto+json

## `telegraf:1.40`

```console
$ docker pull telegraf@sha256:62bc54723fa8e07ca66fa3c178bc922ad8585aecdae9768cc86299fa5db8913a
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `telegraf:1.40` - linux; amd64

```console
$ docker pull telegraf@sha256:7a9a560b63e1ead74d9ebdd08d8617d8ea0558e43cf6d5ccce24fc7262ad7794
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **182.8 MB (182814824 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c59a3b7a5e2b49ebf66531f602157ff25f839e42a841f9b06c0be58a3f455d0a`
-	Entrypoint: `["\/usr\/bin\/tini","--","\/entrypoint.sh"]`
-	Default Command: `["telegraf"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:40:42 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:44:04 GMT
RUN DEBIAN_FRONTEND=noninteractive apt-get update &&     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends iputils-ping snmp procps lm-sensors libcap2-bin tini &&     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:44:05 GMT
RUN set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done # buildkit
# Sat, 19 Dec 2026 03:44:10 GMT
ENV TELEGRAF_VERSION=1.40.4
# Sat, 19 Dec 2026 03:44:10 GMT
RUN ARCH= && dpkgArch="$(dpkg --print-architecture)" &&     case "${dpkgArch##*-}" in       amd64) ARCH='amd64';;       arm64) ARCH='arm64';;       armhf) ARCH='armhf';;       armel) ARCH='armel';;       *)     echo "Unsupported architecture: ${dpkgArch}"; exit 1;;     esac &&     wget --no-verbose https://dl.influxdata.com/telegraf/releases/telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb.asc &&     wget --no-verbose https://dl.influxdata.com/telegraf/releases/telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     gpg --batch --verify telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb.asc telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     dpkg -i telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     rm -f telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb* # buildkit
# Sat, 19 Dec 2026 03:44:10 GMT
EXPOSE map[8092/udp:{} 8094/tcp:{} 8125/udp:{}]
# Sat, 19 Dec 2026 03:44:10 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Sat, 19 Dec 2026 03:44:10 GMT
ENTRYPOINT ["/usr/bin/tini" "--" "/entrypoint.sh"]
# Sat, 19 Dec 2026 03:44:10 GMT
CMD ["telegraf"]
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
	-	`sha256:290710c11f90c9651128faaa2680ce73dcb38440965b1fa4a0cc66505b839785`  
		Last Modified: Sat, 19 Dec 2026 03:44:35 GMT  
		Size: 19.3 MB (19290688 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:27e92b562870c15f7b94fbc53cab396a4a9f5aa73e44126a4a87bc7a07ecc5cc`  
		Last Modified: Sat, 19 Dec 2026 03:44:34 GMT  
		Size: 5.1 KB (5055 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9f0cda6b3d403b39257ed5ac7e1312e5140a4c1734b2ed46e5e408e9ef40e41b`  
		Last Modified: Sat, 19 Dec 2026 03:44:37 GMT  
		Size: 91.1 MB (91111350 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b70c29dac28f7140bf89926a21f94484753204899b494ab2332d2bf21464f1a5`  
		Last Modified: Sat, 19 Dec 2026 03:44:35 GMT  
		Size: 641.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `telegraf:1.40` - unknown; unknown

```console
$ docker pull telegraf@sha256:67cbdcd8d52ca2301c8a2ec45e60d38139feda3ed4583150f2b29606e9ab3332
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7546024 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7e1a431d79b4326b0b79f014b3ef9480fdf49952c14a078e087155dd07f0977d`

```dockerfile
```

-	Layers:
	-	`sha256:9721b9fc9955fcd3de49a477ff48f3eecf3ad8acc1cdf90982e72b966d3bab1e`  
		Last Modified: Sat, 19 Dec 2026 03:44:35 GMT  
		Size: 7.5 MB (7531556 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a297a106cba54c9db26168e053aa047aa446fd528c2167f8fb03b38d35cda090`  
		Last Modified: Sat, 19 Dec 2026 03:44:35 GMT  
		Size: 14.5 KB (14468 bytes)  
		MIME: application/vnd.in-toto+json

### `telegraf:1.40` - linux; arm variant v7

```console
$ docker pull telegraf@sha256:58bd27270aa6e04f5a3a4e39a4bedcb9f90e135cd1875bcd5f039ccf9dbc001e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **168.7 MB (168658873 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:66ac5837eca26e2a45d29969b05ff35bf8ebc8ca1d7aa67784c9aff2b24617c0`
-	Entrypoint: `["\/usr\/bin\/tini","--","\/entrypoint.sh"]`
-	Default Command: `["telegraf"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 05:15:57 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 26 Nov 2026 01:16:41 GMT
RUN DEBIAN_FRONTEND=noninteractive apt-get update &&     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends iputils-ping snmp procps lm-sensors libcap2-bin tini &&     rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 26 Nov 2026 01:16:42 GMT
RUN set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done # buildkit
# Thu, 26 Nov 2026 01:16:48 GMT
ENV TELEGRAF_VERSION=1.40.4
# Thu, 26 Nov 2026 01:16:48 GMT
RUN ARCH= && dpkgArch="$(dpkg --print-architecture)" &&     case "${dpkgArch##*-}" in       amd64) ARCH='amd64';;       arm64) ARCH='arm64';;       armhf) ARCH='armhf';;       armel) ARCH='armel';;       *)     echo "Unsupported architecture: ${dpkgArch}"; exit 1;;     esac &&     wget --no-verbose https://dl.influxdata.com/telegraf/releases/telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb.asc &&     wget --no-verbose https://dl.influxdata.com/telegraf/releases/telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     gpg --batch --verify telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb.asc telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     dpkg -i telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     rm -f telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb* # buildkit
# Thu, 26 Nov 2026 01:16:48 GMT
EXPOSE map[8092/udp:{} 8094/tcp:{} 8125/udp:{}]
# Thu, 26 Nov 2026 01:16:48 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Thu, 26 Nov 2026 01:16:48 GMT
ENTRYPOINT ["/usr/bin/tini" "--" "/entrypoint.sh"]
# Thu, 26 Nov 2026 01:16:48 GMT
CMD ["telegraf"]
```

-	Layers:
	-	`sha256:bf46e8a44ab51f3c808ab48aaf11399ad2da7d0966cd41620337234ab118fa7f`  
		Last Modified: Tue, 24 Nov 2026 03:39:44 GMT  
		Size: 44.2 MB (44223203 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dfd6ac0d814892f590af7533060e7d411f4b069b41846d6b77643c1ec671212d`  
		Last Modified: Tue, 24 Nov 2026 05:16:06 GMT  
		Size: 21.8 MB (21769445 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e7f6fe5571a5ce487d851c3d23dd6dcf3d5a6143f9093018e5476f59f5777aac`  
		Last Modified: Thu, 26 Nov 2026 01:17:06 GMT  
		Size: 18.0 MB (17961281 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a981299e2b9e48f3d8a5239f952bc1d0b6d6735ef2d6e278868eab3fae7d4b5`  
		Last Modified: Thu, 26 Nov 2026 01:17:05 GMT  
		Size: 5.1 KB (5070 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a78b325565c13db87047177465053b6db0fed529c2e1a32727a9606741cf2c8c`  
		Last Modified: Thu, 26 Nov 2026 01:17:08 GMT  
		Size: 84.7 MB (84699233 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e706d4ac5af8bb353fe7ba731b503810730195d95c90100fb51814e0d6a0377`  
		Last Modified: Thu, 26 Nov 2026 01:17:06 GMT  
		Size: 641.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `telegraf:1.40` - unknown; unknown

```console
$ docker pull telegraf@sha256:217cda5c576efeb7f43deb74a7ae93f5c6dd3b99a71a6a3705b15fe4be084c17
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.7 MB (6702039 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:58edb0efaf43e96e7958cff155cf56d8ccaa1b34a1e8e103a03adb610fade22a`

```dockerfile
```

-	Layers:
	-	`sha256:7ed802181e61e9178b6d6f21228af620cf2fabd99d80f4921d57aa0cd751d782`  
		Last Modified: Thu, 26 Nov 2026 01:17:06 GMT  
		Size: 6.7 MB (6687171 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a3ea08824cff3ab60681643108cb12c3bd36f69ccf79c70acfb8f6d933388e35`  
		Last Modified: Thu, 26 Nov 2026 01:17:05 GMT  
		Size: 14.9 KB (14868 bytes)  
		MIME: application/vnd.in-toto+json

### `telegraf:1.40` - linux; arm64 variant v8

```console
$ docker pull telegraf@sha256:4ca75733aab4b218cfa5cb90c2c529fbf38380fec2d20658c9cc48b2a9bb4548
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **172.4 MB (172363956 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:57b1af08d22da6b6525f5849f706b0bfc7aa78fecf069d6e6922f088367e0900`
-	Entrypoint: `["\/usr\/bin\/tini","--","\/entrypoint.sh"]`
-	Default Command: `["telegraf"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:44:53 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:56:26 GMT
RUN DEBIAN_FRONTEND=noninteractive apt-get update &&     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends iputils-ping snmp procps lm-sensors libcap2-bin tini &&     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:56:27 GMT
RUN set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done # buildkit
# Sat, 19 Dec 2026 03:56:32 GMT
ENV TELEGRAF_VERSION=1.40.4
# Sat, 19 Dec 2026 03:56:32 GMT
RUN ARCH= && dpkgArch="$(dpkg --print-architecture)" &&     case "${dpkgArch##*-}" in       amd64) ARCH='amd64';;       arm64) ARCH='arm64';;       armhf) ARCH='armhf';;       armel) ARCH='armel';;       *)     echo "Unsupported architecture: ${dpkgArch}"; exit 1;;     esac &&     wget --no-verbose https://dl.influxdata.com/telegraf/releases/telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb.asc &&     wget --no-verbose https://dl.influxdata.com/telegraf/releases/telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     gpg --batch --verify telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb.asc telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     dpkg -i telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     rm -f telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb* # buildkit
# Sat, 19 Dec 2026 03:56:32 GMT
EXPOSE map[8092/udp:{} 8094/tcp:{} 8125/udp:{}]
# Sat, 19 Dec 2026 03:56:32 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Sat, 19 Dec 2026 03:56:32 GMT
ENTRYPOINT ["/usr/bin/tini" "--" "/entrypoint.sh"]
# Sat, 19 Dec 2026 03:56:32 GMT
CMD ["telegraf"]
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
	-	`sha256:312990cb09135733df0116329fa6050e96af1eed79d85d1f975ff23900e7b674`  
		Last Modified: Sat, 19 Dec 2026 03:56:54 GMT  
		Size: 19.2 MB (19194074 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:35212e71580afdcf635979c4722b95fc24f16ece9541b2b400a92e22937266a7`  
		Last Modified: Sat, 19 Dec 2026 03:56:53 GMT  
		Size: 5.1 KB (5069 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9fb4653c3ae766613e05dfa1405d63676f9c3ab9285033d3a5abab8d1e6a0a7c`  
		Last Modified: Sat, 19 Dec 2026 03:56:55 GMT  
		Size: 81.3 MB (81292411 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e9b635bb67efc63e78d2b1e3307a38bb036e95aa81b048fbb936d11bacad478a`  
		Last Modified: Sat, 19 Dec 2026 03:56:53 GMT  
		Size: 642.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `telegraf:1.40` - unknown; unknown

```console
$ docker pull telegraf@sha256:627287bfbadccd39cff18612f9ddcfb2889164f3e0af42f444df54b19c05449f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7540958 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:389c2a563204fcea43386938e2815609815a65760458ca6eea55b30b6a6959fa`

```dockerfile
```

-	Layers:
	-	`sha256:e488192b2fa08108d63488fc43a310e582ac39b03e5e77ab9353fbb078086885`  
		Last Modified: Sat, 19 Dec 2026 03:56:53 GMT  
		Size: 7.5 MB (7526380 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:596670fd91199e804a49e939d8155f424e250c113a0fc33fcbd09bc6bc8cfab1`  
		Last Modified: Sat, 19 Dec 2026 03:56:53 GMT  
		Size: 14.6 KB (14578 bytes)  
		MIME: application/vnd.in-toto+json

## `telegraf:1.40-alpine`

```console
$ docker pull telegraf@sha256:cf86d98a43dc341ef551f0ed9e7d0e77363ef8be1de2fb6de4fb4103fb415da1
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `telegraf:1.40-alpine` - linux; amd64

```console
$ docker pull telegraf@sha256:163962394c005d474173ac3743a117464024177d4be4778c0b99dd3cb6568f51
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **100.2 MB (100236490 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b3d91f0915e75697cc4d972f947a7edae7c80bcd59b5c0b88983b4508ad671f1`
-	Entrypoint: `["\/sbin\/tini","--","\/entrypoint.sh"]`
-	Default Command: `["telegraf"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:51 GMT
ADD alpine-minirootfs-3.23.8-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:51 GMT
CMD ["/bin/sh"]
# Thu, 26 Nov 2026 01:17:52 GMT
RUN echo 'hosts: files dns' >> /etc/nsswitch.conf # buildkit
# Thu, 26 Nov 2026 01:17:53 GMT
RUN apk add --no-cache iputils ca-certificates net-snmp-tools procps lm_sensors tzdata setpriv libcap tini &&     update-ca-certificates # buildkit
# Thu, 26 Nov 2026 01:17:59 GMT
ENV TELEGRAF_VERSION=1.40.4
# Thu, 26 Nov 2026 01:17:59 GMT
RUN ARCH= &&     case "$(apk --print-arch)" in         x86_64) ARCH='amd64';;         aarch64) ARCH='arm64';;         *) echo "Unsupported architecture: $(apk --print-arch)"; exit 1;;     esac &&     set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     apk add --no-cache --virtual .build-deps wget gnupg tar &&     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done &&     wget --no-verbose https://dl.influxdata.com/telegraf/releases/telegraf-${TELEGRAF_VERSION}_linux_${ARCH}.tar.gz.asc &&     wget --no-verbose https://dl.influxdata.com/telegraf/releases/telegraf-${TELEGRAF_VERSION}_linux_${ARCH}.tar.gz &&     gpg --batch --verify telegraf-${TELEGRAF_VERSION}_linux_${ARCH}.tar.gz.asc telegraf-${TELEGRAF_VERSION}_linux_${ARCH}.tar.gz &&     mkdir -p /usr/src /etc/telegraf &&     tar -C /usr/src -xzf telegraf-${TELEGRAF_VERSION}_linux_${ARCH}.tar.gz &&     mv /usr/src/telegraf*/etc/telegraf/telegraf.conf /etc/telegraf/ &&     mkdir /etc/telegraf/telegraf.d &&     cp -a /usr/src/telegraf*/usr/bin/telegraf /usr/bin/ &&     gpgconf --kill all &&     rm -rf *.tar.gz* /usr/src /root/.gnupg &&     apk del .build-deps &&     addgroup -S telegraf &&     adduser -S telegraf -G telegraf &&     chown -R telegraf:telegraf /etc/telegraf &&     for g in $(id -Gn root); do [ "$g" = 'root' ] || delgroup root "$g"; done # buildkit
# Thu, 26 Nov 2026 01:17:59 GMT
EXPOSE map[8092/udp:{} 8094/tcp:{} 8125/udp:{}]
# Thu, 26 Nov 2026 01:17:59 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Thu, 26 Nov 2026 01:17:59 GMT
ENTRYPOINT ["/sbin/tini" "--" "/entrypoint.sh"]
# Thu, 26 Nov 2026 01:17:59 GMT
CMD ["telegraf"]
```

-	Layers:
	-	`sha256:74c614fb2c68574f50c582dcc9c18c46618bd6ff2019768190aacfb861ce51d2`  
		Last Modified: Thu, 05 Nov 2026 18:00:58 GMT  
		Size: 3.9 MB (3852589 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ea71ecc28e2246479d51d85df260d06d5a7be86898a2f3b6314f859a4bee18fd`  
		Last Modified: Thu, 26 Nov 2026 01:18:15 GMT  
		Size: 277.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ea7177a24e99dd7e633dca610f2e13db444c9a88bc6fc0721f495e65cbf98931`  
		Last Modified: Thu, 26 Nov 2026 01:18:15 GMT  
		Size: 2.6 MB (2578267 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:253faddaaa5199e7e712ac3db162b7088b1ab47ef3872f7c02cf322cb9c73164`  
		Last Modified: Thu, 26 Nov 2026 01:18:18 GMT  
		Size: 93.8 MB (93804722 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c913c9d8fbbd66982d2c218605c26728eec7c64f2f16747ad5e19bdb402e16d3`  
		Last Modified: Thu, 26 Nov 2026 01:18:15 GMT  
		Size: 635.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `telegraf:1.40-alpine` - unknown; unknown

```console
$ docker pull telegraf@sha256:79b7699dc8a25309b0837452e36c5d4d66f564161abc318f6f1eac7498483ef9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.2 MB (1167994 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c827ef29551d66ba75cf3644e473927ff50442149d01ac6856f73eb168566024`

```dockerfile
```

-	Layers:
	-	`sha256:52aae5db9f64b7c5d55b4f5d4be823060a9780fcffc62ac18024ffeabb19d299`  
		Last Modified: Thu, 26 Nov 2026 01:18:15 GMT  
		Size: 1.2 MB (1152207 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fca1df27dccb6070b0c688b66251788996accb8f282366bc5413e37299af1a9f`  
		Last Modified: Thu, 26 Nov 2026 01:18:15 GMT  
		Size: 15.8 KB (15787 bytes)  
		MIME: application/vnd.in-toto+json

### `telegraf:1.40-alpine` - linux; arm64 variant v8

```console
$ docker pull telegraf@sha256:5d9b524df2d3092ef4b6739d7a109ba86bf52d904f4ae1a744218d27260cd6e3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **90.8 MB (90786558 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ccb66234022102dd47910d6be2b14aa15b74008f9c2276a8d10cfd9732d496a6`
-	Entrypoint: `["\/sbin\/tini","--","\/entrypoint.sh"]`
-	Default Command: `["telegraf"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:48 GMT
ADD alpine-minirootfs-3.23.8-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:48 GMT
CMD ["/bin/sh"]
# Thu, 26 Nov 2026 01:17:01 GMT
RUN echo 'hosts: files dns' >> /etc/nsswitch.conf # buildkit
# Thu, 26 Nov 2026 01:17:02 GMT
RUN apk add --no-cache iputils ca-certificates net-snmp-tools procps lm_sensors tzdata setpriv libcap tini &&     update-ca-certificates # buildkit
# Thu, 26 Nov 2026 01:17:09 GMT
ENV TELEGRAF_VERSION=1.40.4
# Thu, 26 Nov 2026 01:17:09 GMT
RUN ARCH= &&     case "$(apk --print-arch)" in         x86_64) ARCH='amd64';;         aarch64) ARCH='arm64';;         *) echo "Unsupported architecture: $(apk --print-arch)"; exit 1;;     esac &&     set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     apk add --no-cache --virtual .build-deps wget gnupg tar &&     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done &&     wget --no-verbose https://dl.influxdata.com/telegraf/releases/telegraf-${TELEGRAF_VERSION}_linux_${ARCH}.tar.gz.asc &&     wget --no-verbose https://dl.influxdata.com/telegraf/releases/telegraf-${TELEGRAF_VERSION}_linux_${ARCH}.tar.gz &&     gpg --batch --verify telegraf-${TELEGRAF_VERSION}_linux_${ARCH}.tar.gz.asc telegraf-${TELEGRAF_VERSION}_linux_${ARCH}.tar.gz &&     mkdir -p /usr/src /etc/telegraf &&     tar -C /usr/src -xzf telegraf-${TELEGRAF_VERSION}_linux_${ARCH}.tar.gz &&     mv /usr/src/telegraf*/etc/telegraf/telegraf.conf /etc/telegraf/ &&     mkdir /etc/telegraf/telegraf.d &&     cp -a /usr/src/telegraf*/usr/bin/telegraf /usr/bin/ &&     gpgconf --kill all &&     rm -rf *.tar.gz* /usr/src /root/.gnupg &&     apk del .build-deps &&     addgroup -S telegraf &&     adduser -S telegraf -G telegraf &&     chown -R telegraf:telegraf /etc/telegraf &&     for g in $(id -Gn root); do [ "$g" = 'root' ] || delgroup root "$g"; done # buildkit
# Thu, 26 Nov 2026 01:17:09 GMT
EXPOSE map[8092/udp:{} 8094/tcp:{} 8125/udp:{}]
# Thu, 26 Nov 2026 01:17:09 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Thu, 26 Nov 2026 01:17:09 GMT
ENTRYPOINT ["/sbin/tini" "--" "/entrypoint.sh"]
# Thu, 26 Nov 2026 01:17:09 GMT
CMD ["telegraf"]
```

-	Layers:
	-	`sha256:0aeae9e5c96856ad8a51ac2a81bf4ce73766c2199992b92fd9302dd7ec7a38de`  
		Last Modified: Thu, 05 Nov 2026 18:00:56 GMT  
		Size: 4.2 MB (4190221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f667698a437cc48e67f6c6d6f3370356f4a050c967245c170640fecfe23c80d`  
		Last Modified: Thu, 26 Nov 2026 01:17:24 GMT  
		Size: 279.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:474b5674178f8b7688b4acdf6c148f76896b5bde78800e0c13f36aeefef75752`  
		Last Modified: Thu, 26 Nov 2026 01:17:24 GMT  
		Size: 2.6 MB (2628532 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:16496fb1e3acd948f8e6eba94920c62f9af1cbc5f18c02be7bbbd7d74e216b5c`  
		Last Modified: Thu, 26 Nov 2026 01:17:26 GMT  
		Size: 84.0 MB (83966891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3ad9743b21ebbda7c27052d8e22f2686e83ffd59d943b181a4b5d50411cf4810`  
		Last Modified: Thu, 26 Nov 2026 01:17:24 GMT  
		Size: 635.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `telegraf:1.40-alpine` - unknown; unknown

```console
$ docker pull telegraf@sha256:2712211b599a31299347db9e38e663e724072ed558bea16ab5a274d868e3e1e3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.2 MB (1163106 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f98183e5c7a246d9eea19a52832ebf3d9ca63433683f068b90b0c917725d7e59`

```dockerfile
```

-	Layers:
	-	`sha256:8639b611a0aa7af03f058bd9c7324131c5fdeaaacc133cd07ebaa18ae300b39c`  
		Last Modified: Thu, 26 Nov 2026 01:17:24 GMT  
		Size: 1.1 MB (1147196 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8ba1752fe0a02b7ec6616a51f521558ff2f28fbc4c457e258667942d8c53c092`  
		Last Modified: Thu, 26 Nov 2026 01:17:24 GMT  
		Size: 15.9 KB (15910 bytes)  
		MIME: application/vnd.in-toto+json

## `telegraf:1.40-scratch`

```console
$ docker pull telegraf@sha256:997349df727e56fb66f569d5947191e1a1a3fa637d94eae589cdb3b0cd68c5df
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `telegraf:1.40-scratch` - linux; amd64

```console
$ docker pull telegraf@sha256:416ae3cbff02a98e1932f83c2f38fff76149668cd94c435f9a75f0b8d8dce27f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **91.1 MB (91128567 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c1dbfc2fecd0fb214efbdfb8f73baa3c491e2ce8eef0189d65fc65e7c3048b4f`
-	Entrypoint: `["\/usr\/bin\/telegraf"]`
-	Default Command: `["--config","\/etc\/telegraf\/telegraf.conf","--config-directory","\/etc\/telegraf\/telegraf.d"]`

```dockerfile
# Thu, 26 Nov 2026 01:32:42 GMT
COPY /rootfs/ / # buildkit
# Thu, 26 Nov 2026 01:32:42 GMT
ENV HOME=/home/telegraf
# Thu, 26 Nov 2026 01:32:42 GMT
USER 65532:65532
# Thu, 26 Nov 2026 01:32:42 GMT
ENTRYPOINT ["/usr/bin/telegraf"]
# Thu, 26 Nov 2026 01:32:42 GMT
CMD ["--config" "/etc/telegraf/telegraf.conf" "--config-directory" "/etc/telegraf/telegraf.d"]
```

-	Layers:
	-	`sha256:a14197fc6ee1f086c0066089ecfb3fafd76b44798a60568e7c1108f5b7dd8bd8`  
		Last Modified: Thu, 26 Nov 2026 01:33:02 GMT  
		Size: 91.1 MB (91128567 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `telegraf:1.40-scratch` - unknown; unknown

```console
$ docker pull telegraf@sha256:f07ce057a94fcf84ef313a2b58e901be5def0e302660ced3d88b3dcd5709e1b8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **466.3 KB (466264 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bf0b86f75140bcf2b00af6e3fe55445c245701a8303ef6aaa2792577d92fe0b4`

```dockerfile
```

-	Layers:
	-	`sha256:bac4edae9733e3c34fea2d8b856922409aa53af54c8bd979cf4101c2d1a98192`  
		Last Modified: Thu, 26 Nov 2026 01:33:00 GMT  
		Size: 451.4 KB (451421 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5d291b1a803f1682b1ee17cf36e5cabfe0e8f5eac6352a4304382d2864a5c30f`  
		Last Modified: Thu, 26 Nov 2026 01:33:00 GMT  
		Size: 14.8 KB (14843 bytes)  
		MIME: application/vnd.in-toto+json

### `telegraf:1.40-scratch` - linux; arm64 variant v8

```console
$ docker pull telegraf@sha256:f1d1874543a344bc0cfb6f0c4df26c8f63dfb8844867b563e59e485dd77f05c1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **81.3 MB (81301223 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:82a8d3e63288399a4dc160af4439caafc05d26a6e4214f077e1c5acf6e1622eb`
-	Entrypoint: `["\/usr\/bin\/telegraf"]`
-	Default Command: `["--config","\/etc\/telegraf\/telegraf.conf","--config-directory","\/etc\/telegraf\/telegraf.d"]`

```dockerfile
# Thu, 26 Nov 2026 01:18:47 GMT
COPY /rootfs/ / # buildkit
# Thu, 26 Nov 2026 01:18:47 GMT
ENV HOME=/home/telegraf
# Thu, 26 Nov 2026 01:18:47 GMT
USER 65532:65532
# Thu, 26 Nov 2026 01:18:47 GMT
ENTRYPOINT ["/usr/bin/telegraf"]
# Thu, 26 Nov 2026 01:18:47 GMT
CMD ["--config" "/etc/telegraf/telegraf.conf" "--config-directory" "/etc/telegraf/telegraf.d"]
```

-	Layers:
	-	`sha256:fe3b6683687e8899d3038efd5fbec4d2db352294c89c27254ad53cb6dff536b5`  
		Last Modified: Thu, 26 Nov 2026 01:19:04 GMT  
		Size: 81.3 MB (81301223 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `telegraf:1.40-scratch` - unknown; unknown

```console
$ docker pull telegraf@sha256:ad2b328cee4955648b78dd86bfa5a9b12a2c0b328838e56e8e4dff76156344ae
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **463.2 KB (463196 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6287a9d36177370944fb75234b23aad1d45c6d7e6e8d3190bb038d6c38669f72`

```dockerfile
```

-	Layers:
	-	`sha256:cca888cdab24abd91b5284f2c1ef1e41924c5b4a5313215dc9eac9a699fd8854`  
		Last Modified: Thu, 26 Nov 2026 01:19:03 GMT  
		Size: 448.3 KB (448262 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8ded75948c39fbc42910961c548df14d6e47a0e40e4b7067215925bfa8dc96c3`  
		Last Modified: Thu, 26 Nov 2026 01:19:03 GMT  
		Size: 14.9 KB (14934 bytes)  
		MIME: application/vnd.in-toto+json

## `telegraf:1.40.4`

```console
$ docker pull telegraf@sha256:62bc54723fa8e07ca66fa3c178bc922ad8585aecdae9768cc86299fa5db8913a
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `telegraf:1.40.4` - linux; amd64

```console
$ docker pull telegraf@sha256:7a9a560b63e1ead74d9ebdd08d8617d8ea0558e43cf6d5ccce24fc7262ad7794
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **182.8 MB (182814824 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c59a3b7a5e2b49ebf66531f602157ff25f839e42a841f9b06c0be58a3f455d0a`
-	Entrypoint: `["\/usr\/bin\/tini","--","\/entrypoint.sh"]`
-	Default Command: `["telegraf"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:40:42 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:44:04 GMT
RUN DEBIAN_FRONTEND=noninteractive apt-get update &&     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends iputils-ping snmp procps lm-sensors libcap2-bin tini &&     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:44:05 GMT
RUN set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done # buildkit
# Sat, 19 Dec 2026 03:44:10 GMT
ENV TELEGRAF_VERSION=1.40.4
# Sat, 19 Dec 2026 03:44:10 GMT
RUN ARCH= && dpkgArch="$(dpkg --print-architecture)" &&     case "${dpkgArch##*-}" in       amd64) ARCH='amd64';;       arm64) ARCH='arm64';;       armhf) ARCH='armhf';;       armel) ARCH='armel';;       *)     echo "Unsupported architecture: ${dpkgArch}"; exit 1;;     esac &&     wget --no-verbose https://dl.influxdata.com/telegraf/releases/telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb.asc &&     wget --no-verbose https://dl.influxdata.com/telegraf/releases/telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     gpg --batch --verify telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb.asc telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     dpkg -i telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     rm -f telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb* # buildkit
# Sat, 19 Dec 2026 03:44:10 GMT
EXPOSE map[8092/udp:{} 8094/tcp:{} 8125/udp:{}]
# Sat, 19 Dec 2026 03:44:10 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Sat, 19 Dec 2026 03:44:10 GMT
ENTRYPOINT ["/usr/bin/tini" "--" "/entrypoint.sh"]
# Sat, 19 Dec 2026 03:44:10 GMT
CMD ["telegraf"]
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
	-	`sha256:290710c11f90c9651128faaa2680ce73dcb38440965b1fa4a0cc66505b839785`  
		Last Modified: Sat, 19 Dec 2026 03:44:35 GMT  
		Size: 19.3 MB (19290688 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:27e92b562870c15f7b94fbc53cab396a4a9f5aa73e44126a4a87bc7a07ecc5cc`  
		Last Modified: Sat, 19 Dec 2026 03:44:34 GMT  
		Size: 5.1 KB (5055 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9f0cda6b3d403b39257ed5ac7e1312e5140a4c1734b2ed46e5e408e9ef40e41b`  
		Last Modified: Sat, 19 Dec 2026 03:44:37 GMT  
		Size: 91.1 MB (91111350 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b70c29dac28f7140bf89926a21f94484753204899b494ab2332d2bf21464f1a5`  
		Last Modified: Sat, 19 Dec 2026 03:44:35 GMT  
		Size: 641.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `telegraf:1.40.4` - unknown; unknown

```console
$ docker pull telegraf@sha256:67cbdcd8d52ca2301c8a2ec45e60d38139feda3ed4583150f2b29606e9ab3332
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7546024 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7e1a431d79b4326b0b79f014b3ef9480fdf49952c14a078e087155dd07f0977d`

```dockerfile
```

-	Layers:
	-	`sha256:9721b9fc9955fcd3de49a477ff48f3eecf3ad8acc1cdf90982e72b966d3bab1e`  
		Last Modified: Sat, 19 Dec 2026 03:44:35 GMT  
		Size: 7.5 MB (7531556 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a297a106cba54c9db26168e053aa047aa446fd528c2167f8fb03b38d35cda090`  
		Last Modified: Sat, 19 Dec 2026 03:44:35 GMT  
		Size: 14.5 KB (14468 bytes)  
		MIME: application/vnd.in-toto+json

### `telegraf:1.40.4` - linux; arm variant v7

```console
$ docker pull telegraf@sha256:58bd27270aa6e04f5a3a4e39a4bedcb9f90e135cd1875bcd5f039ccf9dbc001e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **168.7 MB (168658873 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:66ac5837eca26e2a45d29969b05ff35bf8ebc8ca1d7aa67784c9aff2b24617c0`
-	Entrypoint: `["\/usr\/bin\/tini","--","\/entrypoint.sh"]`
-	Default Command: `["telegraf"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 05:15:57 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 26 Nov 2026 01:16:41 GMT
RUN DEBIAN_FRONTEND=noninteractive apt-get update &&     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends iputils-ping snmp procps lm-sensors libcap2-bin tini &&     rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 26 Nov 2026 01:16:42 GMT
RUN set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done # buildkit
# Thu, 26 Nov 2026 01:16:48 GMT
ENV TELEGRAF_VERSION=1.40.4
# Thu, 26 Nov 2026 01:16:48 GMT
RUN ARCH= && dpkgArch="$(dpkg --print-architecture)" &&     case "${dpkgArch##*-}" in       amd64) ARCH='amd64';;       arm64) ARCH='arm64';;       armhf) ARCH='armhf';;       armel) ARCH='armel';;       *)     echo "Unsupported architecture: ${dpkgArch}"; exit 1;;     esac &&     wget --no-verbose https://dl.influxdata.com/telegraf/releases/telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb.asc &&     wget --no-verbose https://dl.influxdata.com/telegraf/releases/telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     gpg --batch --verify telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb.asc telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     dpkg -i telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     rm -f telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb* # buildkit
# Thu, 26 Nov 2026 01:16:48 GMT
EXPOSE map[8092/udp:{} 8094/tcp:{} 8125/udp:{}]
# Thu, 26 Nov 2026 01:16:48 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Thu, 26 Nov 2026 01:16:48 GMT
ENTRYPOINT ["/usr/bin/tini" "--" "/entrypoint.sh"]
# Thu, 26 Nov 2026 01:16:48 GMT
CMD ["telegraf"]
```

-	Layers:
	-	`sha256:bf46e8a44ab51f3c808ab48aaf11399ad2da7d0966cd41620337234ab118fa7f`  
		Last Modified: Tue, 24 Nov 2026 03:39:44 GMT  
		Size: 44.2 MB (44223203 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dfd6ac0d814892f590af7533060e7d411f4b069b41846d6b77643c1ec671212d`  
		Last Modified: Tue, 24 Nov 2026 05:16:06 GMT  
		Size: 21.8 MB (21769445 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e7f6fe5571a5ce487d851c3d23dd6dcf3d5a6143f9093018e5476f59f5777aac`  
		Last Modified: Thu, 26 Nov 2026 01:17:06 GMT  
		Size: 18.0 MB (17961281 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a981299e2b9e48f3d8a5239f952bc1d0b6d6735ef2d6e278868eab3fae7d4b5`  
		Last Modified: Thu, 26 Nov 2026 01:17:05 GMT  
		Size: 5.1 KB (5070 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a78b325565c13db87047177465053b6db0fed529c2e1a32727a9606741cf2c8c`  
		Last Modified: Thu, 26 Nov 2026 01:17:08 GMT  
		Size: 84.7 MB (84699233 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e706d4ac5af8bb353fe7ba731b503810730195d95c90100fb51814e0d6a0377`  
		Last Modified: Thu, 26 Nov 2026 01:17:06 GMT  
		Size: 641.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `telegraf:1.40.4` - unknown; unknown

```console
$ docker pull telegraf@sha256:217cda5c576efeb7f43deb74a7ae93f5c6dd3b99a71a6a3705b15fe4be084c17
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.7 MB (6702039 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:58edb0efaf43e96e7958cff155cf56d8ccaa1b34a1e8e103a03adb610fade22a`

```dockerfile
```

-	Layers:
	-	`sha256:7ed802181e61e9178b6d6f21228af620cf2fabd99d80f4921d57aa0cd751d782`  
		Last Modified: Thu, 26 Nov 2026 01:17:06 GMT  
		Size: 6.7 MB (6687171 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a3ea08824cff3ab60681643108cb12c3bd36f69ccf79c70acfb8f6d933388e35`  
		Last Modified: Thu, 26 Nov 2026 01:17:05 GMT  
		Size: 14.9 KB (14868 bytes)  
		MIME: application/vnd.in-toto+json

### `telegraf:1.40.4` - linux; arm64 variant v8

```console
$ docker pull telegraf@sha256:4ca75733aab4b218cfa5cb90c2c529fbf38380fec2d20658c9cc48b2a9bb4548
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **172.4 MB (172363956 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:57b1af08d22da6b6525f5849f706b0bfc7aa78fecf069d6e6922f088367e0900`
-	Entrypoint: `["\/usr\/bin\/tini","--","\/entrypoint.sh"]`
-	Default Command: `["telegraf"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:44:53 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:56:26 GMT
RUN DEBIAN_FRONTEND=noninteractive apt-get update &&     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends iputils-ping snmp procps lm-sensors libcap2-bin tini &&     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:56:27 GMT
RUN set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done # buildkit
# Sat, 19 Dec 2026 03:56:32 GMT
ENV TELEGRAF_VERSION=1.40.4
# Sat, 19 Dec 2026 03:56:32 GMT
RUN ARCH= && dpkgArch="$(dpkg --print-architecture)" &&     case "${dpkgArch##*-}" in       amd64) ARCH='amd64';;       arm64) ARCH='arm64';;       armhf) ARCH='armhf';;       armel) ARCH='armel';;       *)     echo "Unsupported architecture: ${dpkgArch}"; exit 1;;     esac &&     wget --no-verbose https://dl.influxdata.com/telegraf/releases/telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb.asc &&     wget --no-verbose https://dl.influxdata.com/telegraf/releases/telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     gpg --batch --verify telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb.asc telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     dpkg -i telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     rm -f telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb* # buildkit
# Sat, 19 Dec 2026 03:56:32 GMT
EXPOSE map[8092/udp:{} 8094/tcp:{} 8125/udp:{}]
# Sat, 19 Dec 2026 03:56:32 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Sat, 19 Dec 2026 03:56:32 GMT
ENTRYPOINT ["/usr/bin/tini" "--" "/entrypoint.sh"]
# Sat, 19 Dec 2026 03:56:32 GMT
CMD ["telegraf"]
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
	-	`sha256:312990cb09135733df0116329fa6050e96af1eed79d85d1f975ff23900e7b674`  
		Last Modified: Sat, 19 Dec 2026 03:56:54 GMT  
		Size: 19.2 MB (19194074 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:35212e71580afdcf635979c4722b95fc24f16ece9541b2b400a92e22937266a7`  
		Last Modified: Sat, 19 Dec 2026 03:56:53 GMT  
		Size: 5.1 KB (5069 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9fb4653c3ae766613e05dfa1405d63676f9c3ab9285033d3a5abab8d1e6a0a7c`  
		Last Modified: Sat, 19 Dec 2026 03:56:55 GMT  
		Size: 81.3 MB (81292411 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e9b635bb67efc63e78d2b1e3307a38bb036e95aa81b048fbb936d11bacad478a`  
		Last Modified: Sat, 19 Dec 2026 03:56:53 GMT  
		Size: 642.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `telegraf:1.40.4` - unknown; unknown

```console
$ docker pull telegraf@sha256:627287bfbadccd39cff18612f9ddcfb2889164f3e0af42f444df54b19c05449f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7540958 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:389c2a563204fcea43386938e2815609815a65760458ca6eea55b30b6a6959fa`

```dockerfile
```

-	Layers:
	-	`sha256:e488192b2fa08108d63488fc43a310e582ac39b03e5e77ab9353fbb078086885`  
		Last Modified: Sat, 19 Dec 2026 03:56:53 GMT  
		Size: 7.5 MB (7526380 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:596670fd91199e804a49e939d8155f424e250c113a0fc33fcbd09bc6bc8cfab1`  
		Last Modified: Sat, 19 Dec 2026 03:56:53 GMT  
		Size: 14.6 KB (14578 bytes)  
		MIME: application/vnd.in-toto+json

## `telegraf:1.40.4-alpine`

```console
$ docker pull telegraf@sha256:cf86d98a43dc341ef551f0ed9e7d0e77363ef8be1de2fb6de4fb4103fb415da1
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `telegraf:1.40.4-alpine` - linux; amd64

```console
$ docker pull telegraf@sha256:163962394c005d474173ac3743a117464024177d4be4778c0b99dd3cb6568f51
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **100.2 MB (100236490 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b3d91f0915e75697cc4d972f947a7edae7c80bcd59b5c0b88983b4508ad671f1`
-	Entrypoint: `["\/sbin\/tini","--","\/entrypoint.sh"]`
-	Default Command: `["telegraf"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:51 GMT
ADD alpine-minirootfs-3.23.8-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:51 GMT
CMD ["/bin/sh"]
# Thu, 26 Nov 2026 01:17:52 GMT
RUN echo 'hosts: files dns' >> /etc/nsswitch.conf # buildkit
# Thu, 26 Nov 2026 01:17:53 GMT
RUN apk add --no-cache iputils ca-certificates net-snmp-tools procps lm_sensors tzdata setpriv libcap tini &&     update-ca-certificates # buildkit
# Thu, 26 Nov 2026 01:17:59 GMT
ENV TELEGRAF_VERSION=1.40.4
# Thu, 26 Nov 2026 01:17:59 GMT
RUN ARCH= &&     case "$(apk --print-arch)" in         x86_64) ARCH='amd64';;         aarch64) ARCH='arm64';;         *) echo "Unsupported architecture: $(apk --print-arch)"; exit 1;;     esac &&     set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     apk add --no-cache --virtual .build-deps wget gnupg tar &&     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done &&     wget --no-verbose https://dl.influxdata.com/telegraf/releases/telegraf-${TELEGRAF_VERSION}_linux_${ARCH}.tar.gz.asc &&     wget --no-verbose https://dl.influxdata.com/telegraf/releases/telegraf-${TELEGRAF_VERSION}_linux_${ARCH}.tar.gz &&     gpg --batch --verify telegraf-${TELEGRAF_VERSION}_linux_${ARCH}.tar.gz.asc telegraf-${TELEGRAF_VERSION}_linux_${ARCH}.tar.gz &&     mkdir -p /usr/src /etc/telegraf &&     tar -C /usr/src -xzf telegraf-${TELEGRAF_VERSION}_linux_${ARCH}.tar.gz &&     mv /usr/src/telegraf*/etc/telegraf/telegraf.conf /etc/telegraf/ &&     mkdir /etc/telegraf/telegraf.d &&     cp -a /usr/src/telegraf*/usr/bin/telegraf /usr/bin/ &&     gpgconf --kill all &&     rm -rf *.tar.gz* /usr/src /root/.gnupg &&     apk del .build-deps &&     addgroup -S telegraf &&     adduser -S telegraf -G telegraf &&     chown -R telegraf:telegraf /etc/telegraf &&     for g in $(id -Gn root); do [ "$g" = 'root' ] || delgroup root "$g"; done # buildkit
# Thu, 26 Nov 2026 01:17:59 GMT
EXPOSE map[8092/udp:{} 8094/tcp:{} 8125/udp:{}]
# Thu, 26 Nov 2026 01:17:59 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Thu, 26 Nov 2026 01:17:59 GMT
ENTRYPOINT ["/sbin/tini" "--" "/entrypoint.sh"]
# Thu, 26 Nov 2026 01:17:59 GMT
CMD ["telegraf"]
```

-	Layers:
	-	`sha256:74c614fb2c68574f50c582dcc9c18c46618bd6ff2019768190aacfb861ce51d2`  
		Last Modified: Thu, 05 Nov 2026 18:00:58 GMT  
		Size: 3.9 MB (3852589 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ea71ecc28e2246479d51d85df260d06d5a7be86898a2f3b6314f859a4bee18fd`  
		Last Modified: Thu, 26 Nov 2026 01:18:15 GMT  
		Size: 277.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ea7177a24e99dd7e633dca610f2e13db444c9a88bc6fc0721f495e65cbf98931`  
		Last Modified: Thu, 26 Nov 2026 01:18:15 GMT  
		Size: 2.6 MB (2578267 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:253faddaaa5199e7e712ac3db162b7088b1ab47ef3872f7c02cf322cb9c73164`  
		Last Modified: Thu, 26 Nov 2026 01:18:18 GMT  
		Size: 93.8 MB (93804722 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c913c9d8fbbd66982d2c218605c26728eec7c64f2f16747ad5e19bdb402e16d3`  
		Last Modified: Thu, 26 Nov 2026 01:18:15 GMT  
		Size: 635.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `telegraf:1.40.4-alpine` - unknown; unknown

```console
$ docker pull telegraf@sha256:79b7699dc8a25309b0837452e36c5d4d66f564161abc318f6f1eac7498483ef9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.2 MB (1167994 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c827ef29551d66ba75cf3644e473927ff50442149d01ac6856f73eb168566024`

```dockerfile
```

-	Layers:
	-	`sha256:52aae5db9f64b7c5d55b4f5d4be823060a9780fcffc62ac18024ffeabb19d299`  
		Last Modified: Thu, 26 Nov 2026 01:18:15 GMT  
		Size: 1.2 MB (1152207 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fca1df27dccb6070b0c688b66251788996accb8f282366bc5413e37299af1a9f`  
		Last Modified: Thu, 26 Nov 2026 01:18:15 GMT  
		Size: 15.8 KB (15787 bytes)  
		MIME: application/vnd.in-toto+json

### `telegraf:1.40.4-alpine` - linux; arm64 variant v8

```console
$ docker pull telegraf@sha256:5d9b524df2d3092ef4b6739d7a109ba86bf52d904f4ae1a744218d27260cd6e3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **90.8 MB (90786558 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ccb66234022102dd47910d6be2b14aa15b74008f9c2276a8d10cfd9732d496a6`
-	Entrypoint: `["\/sbin\/tini","--","\/entrypoint.sh"]`
-	Default Command: `["telegraf"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:48 GMT
ADD alpine-minirootfs-3.23.8-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:48 GMT
CMD ["/bin/sh"]
# Thu, 26 Nov 2026 01:17:01 GMT
RUN echo 'hosts: files dns' >> /etc/nsswitch.conf # buildkit
# Thu, 26 Nov 2026 01:17:02 GMT
RUN apk add --no-cache iputils ca-certificates net-snmp-tools procps lm_sensors tzdata setpriv libcap tini &&     update-ca-certificates # buildkit
# Thu, 26 Nov 2026 01:17:09 GMT
ENV TELEGRAF_VERSION=1.40.4
# Thu, 26 Nov 2026 01:17:09 GMT
RUN ARCH= &&     case "$(apk --print-arch)" in         x86_64) ARCH='amd64';;         aarch64) ARCH='arm64';;         *) echo "Unsupported architecture: $(apk --print-arch)"; exit 1;;     esac &&     set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     apk add --no-cache --virtual .build-deps wget gnupg tar &&     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done &&     wget --no-verbose https://dl.influxdata.com/telegraf/releases/telegraf-${TELEGRAF_VERSION}_linux_${ARCH}.tar.gz.asc &&     wget --no-verbose https://dl.influxdata.com/telegraf/releases/telegraf-${TELEGRAF_VERSION}_linux_${ARCH}.tar.gz &&     gpg --batch --verify telegraf-${TELEGRAF_VERSION}_linux_${ARCH}.tar.gz.asc telegraf-${TELEGRAF_VERSION}_linux_${ARCH}.tar.gz &&     mkdir -p /usr/src /etc/telegraf &&     tar -C /usr/src -xzf telegraf-${TELEGRAF_VERSION}_linux_${ARCH}.tar.gz &&     mv /usr/src/telegraf*/etc/telegraf/telegraf.conf /etc/telegraf/ &&     mkdir /etc/telegraf/telegraf.d &&     cp -a /usr/src/telegraf*/usr/bin/telegraf /usr/bin/ &&     gpgconf --kill all &&     rm -rf *.tar.gz* /usr/src /root/.gnupg &&     apk del .build-deps &&     addgroup -S telegraf &&     adduser -S telegraf -G telegraf &&     chown -R telegraf:telegraf /etc/telegraf &&     for g in $(id -Gn root); do [ "$g" = 'root' ] || delgroup root "$g"; done # buildkit
# Thu, 26 Nov 2026 01:17:09 GMT
EXPOSE map[8092/udp:{} 8094/tcp:{} 8125/udp:{}]
# Thu, 26 Nov 2026 01:17:09 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Thu, 26 Nov 2026 01:17:09 GMT
ENTRYPOINT ["/sbin/tini" "--" "/entrypoint.sh"]
# Thu, 26 Nov 2026 01:17:09 GMT
CMD ["telegraf"]
```

-	Layers:
	-	`sha256:0aeae9e5c96856ad8a51ac2a81bf4ce73766c2199992b92fd9302dd7ec7a38de`  
		Last Modified: Thu, 05 Nov 2026 18:00:56 GMT  
		Size: 4.2 MB (4190221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f667698a437cc48e67f6c6d6f3370356f4a050c967245c170640fecfe23c80d`  
		Last Modified: Thu, 26 Nov 2026 01:17:24 GMT  
		Size: 279.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:474b5674178f8b7688b4acdf6c148f76896b5bde78800e0c13f36aeefef75752`  
		Last Modified: Thu, 26 Nov 2026 01:17:24 GMT  
		Size: 2.6 MB (2628532 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:16496fb1e3acd948f8e6eba94920c62f9af1cbc5f18c02be7bbbd7d74e216b5c`  
		Last Modified: Thu, 26 Nov 2026 01:17:26 GMT  
		Size: 84.0 MB (83966891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3ad9743b21ebbda7c27052d8e22f2686e83ffd59d943b181a4b5d50411cf4810`  
		Last Modified: Thu, 26 Nov 2026 01:17:24 GMT  
		Size: 635.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `telegraf:1.40.4-alpine` - unknown; unknown

```console
$ docker pull telegraf@sha256:2712211b599a31299347db9e38e663e724072ed558bea16ab5a274d868e3e1e3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.2 MB (1163106 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f98183e5c7a246d9eea19a52832ebf3d9ca63433683f068b90b0c917725d7e59`

```dockerfile
```

-	Layers:
	-	`sha256:8639b611a0aa7af03f058bd9c7324131c5fdeaaacc133cd07ebaa18ae300b39c`  
		Last Modified: Thu, 26 Nov 2026 01:17:24 GMT  
		Size: 1.1 MB (1147196 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8ba1752fe0a02b7ec6616a51f521558ff2f28fbc4c457e258667942d8c53c092`  
		Last Modified: Thu, 26 Nov 2026 01:17:24 GMT  
		Size: 15.9 KB (15910 bytes)  
		MIME: application/vnd.in-toto+json

## `telegraf:1.40.4-scratch`

```console
$ docker pull telegraf@sha256:997349df727e56fb66f569d5947191e1a1a3fa637d94eae589cdb3b0cd68c5df
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `telegraf:1.40.4-scratch` - linux; amd64

```console
$ docker pull telegraf@sha256:416ae3cbff02a98e1932f83c2f38fff76149668cd94c435f9a75f0b8d8dce27f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **91.1 MB (91128567 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c1dbfc2fecd0fb214efbdfb8f73baa3c491e2ce8eef0189d65fc65e7c3048b4f`
-	Entrypoint: `["\/usr\/bin\/telegraf"]`
-	Default Command: `["--config","\/etc\/telegraf\/telegraf.conf","--config-directory","\/etc\/telegraf\/telegraf.d"]`

```dockerfile
# Thu, 26 Nov 2026 01:32:42 GMT
COPY /rootfs/ / # buildkit
# Thu, 26 Nov 2026 01:32:42 GMT
ENV HOME=/home/telegraf
# Thu, 26 Nov 2026 01:32:42 GMT
USER 65532:65532
# Thu, 26 Nov 2026 01:32:42 GMT
ENTRYPOINT ["/usr/bin/telegraf"]
# Thu, 26 Nov 2026 01:32:42 GMT
CMD ["--config" "/etc/telegraf/telegraf.conf" "--config-directory" "/etc/telegraf/telegraf.d"]
```

-	Layers:
	-	`sha256:a14197fc6ee1f086c0066089ecfb3fafd76b44798a60568e7c1108f5b7dd8bd8`  
		Last Modified: Thu, 26 Nov 2026 01:33:02 GMT  
		Size: 91.1 MB (91128567 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `telegraf:1.40.4-scratch` - unknown; unknown

```console
$ docker pull telegraf@sha256:f07ce057a94fcf84ef313a2b58e901be5def0e302660ced3d88b3dcd5709e1b8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **466.3 KB (466264 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bf0b86f75140bcf2b00af6e3fe55445c245701a8303ef6aaa2792577d92fe0b4`

```dockerfile
```

-	Layers:
	-	`sha256:bac4edae9733e3c34fea2d8b856922409aa53af54c8bd979cf4101c2d1a98192`  
		Last Modified: Thu, 26 Nov 2026 01:33:00 GMT  
		Size: 451.4 KB (451421 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5d291b1a803f1682b1ee17cf36e5cabfe0e8f5eac6352a4304382d2864a5c30f`  
		Last Modified: Thu, 26 Nov 2026 01:33:00 GMT  
		Size: 14.8 KB (14843 bytes)  
		MIME: application/vnd.in-toto+json

### `telegraf:1.40.4-scratch` - linux; arm64 variant v8

```console
$ docker pull telegraf@sha256:f1d1874543a344bc0cfb6f0c4df26c8f63dfb8844867b563e59e485dd77f05c1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **81.3 MB (81301223 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:82a8d3e63288399a4dc160af4439caafc05d26a6e4214f077e1c5acf6e1622eb`
-	Entrypoint: `["\/usr\/bin\/telegraf"]`
-	Default Command: `["--config","\/etc\/telegraf\/telegraf.conf","--config-directory","\/etc\/telegraf\/telegraf.d"]`

```dockerfile
# Thu, 26 Nov 2026 01:18:47 GMT
COPY /rootfs/ / # buildkit
# Thu, 26 Nov 2026 01:18:47 GMT
ENV HOME=/home/telegraf
# Thu, 26 Nov 2026 01:18:47 GMT
USER 65532:65532
# Thu, 26 Nov 2026 01:18:47 GMT
ENTRYPOINT ["/usr/bin/telegraf"]
# Thu, 26 Nov 2026 01:18:47 GMT
CMD ["--config" "/etc/telegraf/telegraf.conf" "--config-directory" "/etc/telegraf/telegraf.d"]
```

-	Layers:
	-	`sha256:fe3b6683687e8899d3038efd5fbec4d2db352294c89c27254ad53cb6dff536b5`  
		Last Modified: Thu, 26 Nov 2026 01:19:04 GMT  
		Size: 81.3 MB (81301223 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `telegraf:1.40.4-scratch` - unknown; unknown

```console
$ docker pull telegraf@sha256:ad2b328cee4955648b78dd86bfa5a9b12a2c0b328838e56e8e4dff76156344ae
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **463.2 KB (463196 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6287a9d36177370944fb75234b23aad1d45c6d7e6e8d3190bb038d6c38669f72`

```dockerfile
```

-	Layers:
	-	`sha256:cca888cdab24abd91b5284f2c1ef1e41924c5b4a5313215dc9eac9a699fd8854`  
		Last Modified: Thu, 26 Nov 2026 01:19:03 GMT  
		Size: 448.3 KB (448262 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8ded75948c39fbc42910961c548df14d6e47a0e40e4b7067215925bfa8dc96c3`  
		Last Modified: Thu, 26 Nov 2026 01:19:03 GMT  
		Size: 14.9 KB (14934 bytes)  
		MIME: application/vnd.in-toto+json

## `telegraf:1.41`

```console
$ docker pull telegraf@sha256:7dd1776ee762973340f6ef6f1aaaa07164e160795e59d5f6a5389edb9fed2f3b
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `telegraf:1.41` - linux; amd64

```console
$ docker pull telegraf@sha256:f3b7daac8bab37ee375181d33da63a19cdd61e330816a45cdf45898192c04bb7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **185.6 MB (185646167 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:377858c2e704c72da2d24f40ad130b87d313f8313d688f8efc8de00ad891878b`
-	Entrypoint: `["\/usr\/bin\/tini","--","\/entrypoint.sh"]`
-	Default Command: `["telegraf"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:40:42 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:44:14 GMT
RUN DEBIAN_FRONTEND=noninteractive apt-get update &&     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends iputils-ping snmp procps lm-sensors libcap2-bin tini &&     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:44:15 GMT
RUN set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done # buildkit
# Sat, 19 Dec 2026 03:44:20 GMT
ENV TELEGRAF_VERSION=1.41.0
# Sat, 19 Dec 2026 03:44:20 GMT
RUN ARCH= && dpkgArch="$(dpkg --print-architecture)" &&     case "${dpkgArch##*-}" in       amd64) ARCH='amd64';;       arm64) ARCH='arm64';;       armhf) ARCH='armhf';;       armel) ARCH='armel';;       *)     echo "Unsupported architecture: ${dpkgArch}"; exit 1;;     esac &&     wget --no-verbose https://dl.influxdata.com/telegraf/releases/telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb.asc &&     wget --no-verbose https://dl.influxdata.com/telegraf/releases/telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     gpg --batch --verify telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb.asc telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     dpkg -i telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     rm -f telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb* # buildkit
# Sat, 19 Dec 2026 03:44:20 GMT
EXPOSE map[8092/udp:{} 8094/tcp:{} 8125/udp:{}]
# Sat, 19 Dec 2026 03:44:20 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Sat, 19 Dec 2026 03:44:20 GMT
ENTRYPOINT ["/usr/bin/tini" "--" "/entrypoint.sh"]
# Sat, 19 Dec 2026 03:44:20 GMT
CMD ["telegraf"]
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
	-	`sha256:b1c487b06f057da97fe097ea2271943cf6465ad9f212015c057d822f9d2562d9`  
		Last Modified: Sat, 19 Dec 2026 03:44:43 GMT  
		Size: 19.3 MB (19290683 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e2b37049750823b33b614d95d5feb0809f43ee5ec89cd6f000d16ff65899c7ed`  
		Last Modified: Sat, 19 Dec 2026 03:44:42 GMT  
		Size: 5.1 KB (5059 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fee9a5fc27281767d47a805af483acbe90d6d0fc9f4b53d173c2a714bde2b0f2`  
		Last Modified: Sat, 19 Dec 2026 03:44:45 GMT  
		Size: 93.9 MB (93942695 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b4c0734fbcf534a2a6f1d482a8b2d6212732dd7c296bba647f3a710f4361b3e3`  
		Last Modified: Sat, 19 Dec 2026 03:44:42 GMT  
		Size: 640.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `telegraf:1.41` - unknown; unknown

```console
$ docker pull telegraf@sha256:0c2cabc28d766c2682984fe9ca3cddcd1130502a8349ffc2e6f4b0709c59c999
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7544158 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:508053c9ba9b84ec78204ba958c6a29f3556ab1b48d5f177f1c87d2e717101d3`

```dockerfile
```

-	Layers:
	-	`sha256:577dc92f2a30f160b7fb867d04ff1d28dfa8efb2280df8bc1b989253c1d01eda`  
		Last Modified: Sat, 19 Dec 2026 03:44:43 GMT  
		Size: 7.5 MB (7529388 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c655a0a4959aaddd8f504c1cd14982f4b0e79efa458e5c707a84b1aaa51cadf7`  
		Last Modified: Sat, 19 Dec 2026 03:44:42 GMT  
		Size: 14.8 KB (14770 bytes)  
		MIME: application/vnd.in-toto+json

### `telegraf:1.41` - linux; arm variant v7

```console
$ docker pull telegraf@sha256:3ee454003d89dc39a249b4bc0253346442d70e896c159b7a9d9345076c42ec97
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **171.4 MB (171382310 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e22ccd887f24bc61ef51fc9d8be8ee08b16ca245d216b6e3186e5223dad04263`
-	Entrypoint: `["\/usr\/bin\/tini","--","\/entrypoint.sh"]`
-	Default Command: `["telegraf"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 05:15:57 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 18:17:46 GMT
RUN DEBIAN_FRONTEND=noninteractive apt-get update &&     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends iputils-ping snmp procps lm-sensors libcap2-bin tini &&     rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 18:17:46 GMT
RUN set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done # buildkit
# Tue, 15 Dec 2026 18:17:53 GMT
ENV TELEGRAF_VERSION=1.41.0
# Tue, 15 Dec 2026 18:17:53 GMT
RUN ARCH= && dpkgArch="$(dpkg --print-architecture)" &&     case "${dpkgArch##*-}" in       amd64) ARCH='amd64';;       arm64) ARCH='arm64';;       armhf) ARCH='armhf';;       armel) ARCH='armel';;       *)     echo "Unsupported architecture: ${dpkgArch}"; exit 1;;     esac &&     wget --no-verbose https://dl.influxdata.com/telegraf/releases/telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb.asc &&     wget --no-verbose https://dl.influxdata.com/telegraf/releases/telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     gpg --batch --verify telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb.asc telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     dpkg -i telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     rm -f telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb* # buildkit
# Tue, 15 Dec 2026 18:17:53 GMT
EXPOSE map[8092/udp:{} 8094/tcp:{} 8125/udp:{}]
# Tue, 15 Dec 2026 18:17:53 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 15 Dec 2026 18:17:53 GMT
ENTRYPOINT ["/usr/bin/tini" "--" "/entrypoint.sh"]
# Tue, 15 Dec 2026 18:17:53 GMT
CMD ["telegraf"]
```

-	Layers:
	-	`sha256:bf46e8a44ab51f3c808ab48aaf11399ad2da7d0966cd41620337234ab118fa7f`  
		Last Modified: Tue, 24 Nov 2026 03:39:44 GMT  
		Size: 44.2 MB (44223203 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dfd6ac0d814892f590af7533060e7d411f4b069b41846d6b77643c1ec671212d`  
		Last Modified: Tue, 24 Nov 2026 05:16:06 GMT  
		Size: 21.8 MB (21769445 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3413120486b222b4408ebd2900fb130203b9a60fa6a0f9991f02e6c186e4c1eb`  
		Last Modified: Tue, 15 Dec 2026 18:18:13 GMT  
		Size: 18.0 MB (17961291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2952ca3b2d61c3ab10b4ff10ab7eee168c0eaa4c8d3edac79857c46d88c36217`  
		Last Modified: Tue, 15 Dec 2026 18:18:12 GMT  
		Size: 5.1 KB (5053 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:10d457864d464b1d15b428a3902782881757a2197908340f6caed04ba20f3de5`  
		Last Modified: Tue, 15 Dec 2026 18:18:14 GMT  
		Size: 87.4 MB (87422677 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:945ae2ab8d5e0457dd792707b991d8b11757ea4aa7d52e6026da4fe60f33dbb4`  
		Last Modified: Tue, 15 Dec 2026 18:18:12 GMT  
		Size: 641.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `telegraf:1.41` - unknown; unknown

```console
$ docker pull telegraf@sha256:7764ae169fda18bc1889a69c59d6872d1b6ee2457bc69eab6da4c0e688f39bcb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.7 MB (6701032 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9ac1445f137044b784c033bb9ab3a6a8b1edeaf9320c412f4aaad843c093711a`

```dockerfile
```

-	Layers:
	-	`sha256:3e68a09864692228bd9dcaa572027d30059366760ebeb831de5dc4dcc07d71a8`  
		Last Modified: Tue, 15 Dec 2026 18:18:12 GMT  
		Size: 6.7 MB (6686164 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:dae597738480a66bd278519c330564cc21dce099c4e0af6a8f0f054f5cd0446a`  
		Last Modified: Tue, 15 Dec 2026 18:18:12 GMT  
		Size: 14.9 KB (14868 bytes)  
		MIME: application/vnd.in-toto+json

### `telegraf:1.41` - linux; arm64 variant v8

```console
$ docker pull telegraf@sha256:0e45cb704dcb55c43543ee392f8349ff82f5c0b05d1f82bc9dbda83410eeac1f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **174.9 MB (174942590 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9c7b53d114057eb8b2aba1300c031e9d8bf77aeb73de23cf179c7f9415bfdbbf`
-	Entrypoint: `["\/usr\/bin\/tini","--","\/entrypoint.sh"]`
-	Default Command: `["telegraf"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:44:53 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:56:50 GMT
RUN DEBIAN_FRONTEND=noninteractive apt-get update &&     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends iputils-ping snmp procps lm-sensors libcap2-bin tini &&     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:56:51 GMT
RUN set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done # buildkit
# Sat, 19 Dec 2026 03:56:56 GMT
ENV TELEGRAF_VERSION=1.41.0
# Sat, 19 Dec 2026 03:56:56 GMT
RUN ARCH= && dpkgArch="$(dpkg --print-architecture)" &&     case "${dpkgArch##*-}" in       amd64) ARCH='amd64';;       arm64) ARCH='arm64';;       armhf) ARCH='armhf';;       armel) ARCH='armel';;       *)     echo "Unsupported architecture: ${dpkgArch}"; exit 1;;     esac &&     wget --no-verbose https://dl.influxdata.com/telegraf/releases/telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb.asc &&     wget --no-verbose https://dl.influxdata.com/telegraf/releases/telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     gpg --batch --verify telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb.asc telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     dpkg -i telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     rm -f telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb* # buildkit
# Sat, 19 Dec 2026 03:56:56 GMT
EXPOSE map[8092/udp:{} 8094/tcp:{} 8125/udp:{}]
# Sat, 19 Dec 2026 03:56:56 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Sat, 19 Dec 2026 03:56:56 GMT
ENTRYPOINT ["/usr/bin/tini" "--" "/entrypoint.sh"]
# Sat, 19 Dec 2026 03:56:56 GMT
CMD ["telegraf"]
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
	-	`sha256:287903b49027984bfa45a9fd5cf8bf05d603bf0b881763dd222d6c029dc1a9e1`  
		Last Modified: Sat, 19 Dec 2026 03:57:20 GMT  
		Size: 19.2 MB (19194123 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2505c39b89890c83ba0f06cfd561831023e68c007539d51fb9f78ea0dc1d69c4`  
		Last Modified: Sat, 19 Dec 2026 03:57:19 GMT  
		Size: 5.1 KB (5068 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:392d1ffc175d7ba5a3883ab961999eb870c2a8079545fc786478a202a447ac77`  
		Last Modified: Sat, 19 Dec 2026 03:57:21 GMT  
		Size: 83.9 MB (83870999 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5cdd204b9350456b8e99039bf6b0be7ce914f3432fdb67ff7872020c9230ce98`  
		Last Modified: Sat, 19 Dec 2026 03:57:19 GMT  
		Size: 640.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `telegraf:1.41` - unknown; unknown

```console
$ docker pull telegraf@sha256:b79648a2ac9839d7359f20d73e1dc1f80c0c5879a97c787b63f186af7aecd420
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7539116 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3f6cf651acf710e36dc3ffd277a4f99573358117bfe0003d2cb8ce29bbaec293`

```dockerfile
```

-	Layers:
	-	`sha256:e51f69c812b6c1e0d0e50afaff7f82bf96777369d73a12468f5ae458cfb64028`  
		Last Modified: Sat, 19 Dec 2026 03:57:19 GMT  
		Size: 7.5 MB (7524224 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ece6607d6a86af43880a8297373a74a33fce6bc9f94136928c47d141e8783aff`  
		Last Modified: Sat, 19 Dec 2026 03:57:18 GMT  
		Size: 14.9 KB (14892 bytes)  
		MIME: application/vnd.in-toto+json

## `telegraf:1.41-alpine`

```console
$ docker pull telegraf@sha256:f25ea28084d19bf15374caa21efbe165c2a14f0916ccc09a61fc7a1889311c25
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `telegraf:1.41-alpine` - linux; amd64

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

### `telegraf:1.41-alpine` - unknown; unknown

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

### `telegraf:1.41-alpine` - linux; arm64 variant v8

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

### `telegraf:1.41-alpine` - unknown; unknown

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

## `telegraf:1.41-scratch`

```console
$ docker pull telegraf@sha256:16316efd31f4fcb12d8323eec6b80e607c5e9b2c194aa831536359315e75290e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `telegraf:1.41-scratch` - linux; amd64

```console
$ docker pull telegraf@sha256:79b55fe3d26e15441f2cfe81bcaade9a0fc9add41034fbcb3ca6157f3ad8486a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **94.0 MB (93968754 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:925b9536f029dec60c7d51d2f7d9b23ad3fa4e322ca1210a1f051278f8149c1d`
-	Entrypoint: `["\/usr\/bin\/telegraf"]`

```dockerfile
# Tue, 15 Dec 2026 19:11:23 GMT
COPY /rootfs/ / # buildkit
# Tue, 15 Dec 2026 19:11:23 GMT
ENV HOME=/home/telegraf
# Tue, 15 Dec 2026 19:11:23 GMT
USER 65532:65532
# Tue, 15 Dec 2026 19:11:23 GMT
ENTRYPOINT ["/usr/bin/telegraf"]
```

-	Layers:
	-	`sha256:b8ee9c3a3e114562cdde03bba9257f3d1b4c2813fbe5583461cc209c5a6895ce`  
		Last Modified: Tue, 15 Dec 2026 19:11:43 GMT  
		Size: 94.0 MB (93968754 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `telegraf:1.41-scratch` - unknown; unknown

```console
$ docker pull telegraf@sha256:88b517d07f39682d20d3dc1685b195d8962ea60ebd1b9a38a414d539aff7de23
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **465.1 KB (465129 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0fd304281bfa313422263ca04e0ae3ae71b173deb5e3ab970482521094ada3f9`

```dockerfile
```

-	Layers:
	-	`sha256:920fb98569a18af3842e48c4b2819f713fbb0b1e001c0918cfcbe258395327b4`  
		Last Modified: Tue, 15 Dec 2026 19:11:41 GMT  
		Size: 450.4 KB (450414 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b5c150a60f43abb23c5900da6b21ab625ff6306a7c0f67232939459f09e5ca7a`  
		Last Modified: Tue, 15 Dec 2026 19:11:41 GMT  
		Size: 14.7 KB (14715 bytes)  
		MIME: application/vnd.in-toto+json

### `telegraf:1.41-scratch` - linux; arm64 variant v8

```console
$ docker pull telegraf@sha256:e85329ef3b92767680d34616f974a52fdf5fb5bc9034df05aceb27aa492bfdd5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **83.9 MB (83885486 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f00cf26c48d4c0f5c041a3adc1fa475aba0a3834b3083eb4adc641408ace68d4`
-	Entrypoint: `["\/usr\/bin\/telegraf"]`

```dockerfile
# Tue, 15 Dec 2026 19:11:43 GMT
COPY /rootfs/ / # buildkit
# Tue, 15 Dec 2026 19:11:43 GMT
ENV HOME=/home/telegraf
# Tue, 15 Dec 2026 19:11:43 GMT
USER 65532:65532
# Tue, 15 Dec 2026 19:11:43 GMT
ENTRYPOINT ["/usr/bin/telegraf"]
```

-	Layers:
	-	`sha256:be0e55b4332b2b4e1099f7a63e922683d1a7b8cb6d70331f1305293c6045ee99`  
		Last Modified: Tue, 15 Dec 2026 19:12:02 GMT  
		Size: 83.9 MB (83885486 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `telegraf:1.41-scratch` - unknown; unknown

```console
$ docker pull telegraf@sha256:74973ecf75289d42704f31488176420cb4f9114386233a880c9acd619251fc83
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **462.1 KB (462062 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9e8b04be3528e41226187934d7806c62ed57beaae8c663862be9e844b1fbee4f`

```dockerfile
```

-	Layers:
	-	`sha256:63fd59ddfd51ad0dfadd2dab59b2462709eee3f2aa4eb7d7858144454fd9b2fa`  
		Last Modified: Tue, 15 Dec 2026 19:11:59 GMT  
		Size: 447.3 KB (447255 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:22ccf8aaab817962c360728a7a465117c216f921e36872d997babedcef23b951`  
		Last Modified: Tue, 15 Dec 2026 19:11:59 GMT  
		Size: 14.8 KB (14807 bytes)  
		MIME: application/vnd.in-toto+json

## `telegraf:1.41.0`

```console
$ docker pull telegraf@sha256:7dd1776ee762973340f6ef6f1aaaa07164e160795e59d5f6a5389edb9fed2f3b
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `telegraf:1.41.0` - linux; amd64

```console
$ docker pull telegraf@sha256:f3b7daac8bab37ee375181d33da63a19cdd61e330816a45cdf45898192c04bb7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **185.6 MB (185646167 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:377858c2e704c72da2d24f40ad130b87d313f8313d688f8efc8de00ad891878b`
-	Entrypoint: `["\/usr\/bin\/tini","--","\/entrypoint.sh"]`
-	Default Command: `["telegraf"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:40:42 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:44:14 GMT
RUN DEBIAN_FRONTEND=noninteractive apt-get update &&     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends iputils-ping snmp procps lm-sensors libcap2-bin tini &&     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:44:15 GMT
RUN set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done # buildkit
# Sat, 19 Dec 2026 03:44:20 GMT
ENV TELEGRAF_VERSION=1.41.0
# Sat, 19 Dec 2026 03:44:20 GMT
RUN ARCH= && dpkgArch="$(dpkg --print-architecture)" &&     case "${dpkgArch##*-}" in       amd64) ARCH='amd64';;       arm64) ARCH='arm64';;       armhf) ARCH='armhf';;       armel) ARCH='armel';;       *)     echo "Unsupported architecture: ${dpkgArch}"; exit 1;;     esac &&     wget --no-verbose https://dl.influxdata.com/telegraf/releases/telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb.asc &&     wget --no-verbose https://dl.influxdata.com/telegraf/releases/telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     gpg --batch --verify telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb.asc telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     dpkg -i telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     rm -f telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb* # buildkit
# Sat, 19 Dec 2026 03:44:20 GMT
EXPOSE map[8092/udp:{} 8094/tcp:{} 8125/udp:{}]
# Sat, 19 Dec 2026 03:44:20 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Sat, 19 Dec 2026 03:44:20 GMT
ENTRYPOINT ["/usr/bin/tini" "--" "/entrypoint.sh"]
# Sat, 19 Dec 2026 03:44:20 GMT
CMD ["telegraf"]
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
	-	`sha256:b1c487b06f057da97fe097ea2271943cf6465ad9f212015c057d822f9d2562d9`  
		Last Modified: Sat, 19 Dec 2026 03:44:43 GMT  
		Size: 19.3 MB (19290683 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e2b37049750823b33b614d95d5feb0809f43ee5ec89cd6f000d16ff65899c7ed`  
		Last Modified: Sat, 19 Dec 2026 03:44:42 GMT  
		Size: 5.1 KB (5059 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fee9a5fc27281767d47a805af483acbe90d6d0fc9f4b53d173c2a714bde2b0f2`  
		Last Modified: Sat, 19 Dec 2026 03:44:45 GMT  
		Size: 93.9 MB (93942695 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b4c0734fbcf534a2a6f1d482a8b2d6212732dd7c296bba647f3a710f4361b3e3`  
		Last Modified: Sat, 19 Dec 2026 03:44:42 GMT  
		Size: 640.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `telegraf:1.41.0` - unknown; unknown

```console
$ docker pull telegraf@sha256:0c2cabc28d766c2682984fe9ca3cddcd1130502a8349ffc2e6f4b0709c59c999
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7544158 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:508053c9ba9b84ec78204ba958c6a29f3556ab1b48d5f177f1c87d2e717101d3`

```dockerfile
```

-	Layers:
	-	`sha256:577dc92f2a30f160b7fb867d04ff1d28dfa8efb2280df8bc1b989253c1d01eda`  
		Last Modified: Sat, 19 Dec 2026 03:44:43 GMT  
		Size: 7.5 MB (7529388 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c655a0a4959aaddd8f504c1cd14982f4b0e79efa458e5c707a84b1aaa51cadf7`  
		Last Modified: Sat, 19 Dec 2026 03:44:42 GMT  
		Size: 14.8 KB (14770 bytes)  
		MIME: application/vnd.in-toto+json

### `telegraf:1.41.0` - linux; arm variant v7

```console
$ docker pull telegraf@sha256:3ee454003d89dc39a249b4bc0253346442d70e896c159b7a9d9345076c42ec97
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **171.4 MB (171382310 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e22ccd887f24bc61ef51fc9d8be8ee08b16ca245d216b6e3186e5223dad04263`
-	Entrypoint: `["\/usr\/bin\/tini","--","\/entrypoint.sh"]`
-	Default Command: `["telegraf"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 05:15:57 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 18:17:46 GMT
RUN DEBIAN_FRONTEND=noninteractive apt-get update &&     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends iputils-ping snmp procps lm-sensors libcap2-bin tini &&     rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 18:17:46 GMT
RUN set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done # buildkit
# Tue, 15 Dec 2026 18:17:53 GMT
ENV TELEGRAF_VERSION=1.41.0
# Tue, 15 Dec 2026 18:17:53 GMT
RUN ARCH= && dpkgArch="$(dpkg --print-architecture)" &&     case "${dpkgArch##*-}" in       amd64) ARCH='amd64';;       arm64) ARCH='arm64';;       armhf) ARCH='armhf';;       armel) ARCH='armel';;       *)     echo "Unsupported architecture: ${dpkgArch}"; exit 1;;     esac &&     wget --no-verbose https://dl.influxdata.com/telegraf/releases/telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb.asc &&     wget --no-verbose https://dl.influxdata.com/telegraf/releases/telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     gpg --batch --verify telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb.asc telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     dpkg -i telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     rm -f telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb* # buildkit
# Tue, 15 Dec 2026 18:17:53 GMT
EXPOSE map[8092/udp:{} 8094/tcp:{} 8125/udp:{}]
# Tue, 15 Dec 2026 18:17:53 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 15 Dec 2026 18:17:53 GMT
ENTRYPOINT ["/usr/bin/tini" "--" "/entrypoint.sh"]
# Tue, 15 Dec 2026 18:17:53 GMT
CMD ["telegraf"]
```

-	Layers:
	-	`sha256:bf46e8a44ab51f3c808ab48aaf11399ad2da7d0966cd41620337234ab118fa7f`  
		Last Modified: Tue, 24 Nov 2026 03:39:44 GMT  
		Size: 44.2 MB (44223203 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dfd6ac0d814892f590af7533060e7d411f4b069b41846d6b77643c1ec671212d`  
		Last Modified: Tue, 24 Nov 2026 05:16:06 GMT  
		Size: 21.8 MB (21769445 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3413120486b222b4408ebd2900fb130203b9a60fa6a0f9991f02e6c186e4c1eb`  
		Last Modified: Tue, 15 Dec 2026 18:18:13 GMT  
		Size: 18.0 MB (17961291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2952ca3b2d61c3ab10b4ff10ab7eee168c0eaa4c8d3edac79857c46d88c36217`  
		Last Modified: Tue, 15 Dec 2026 18:18:12 GMT  
		Size: 5.1 KB (5053 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:10d457864d464b1d15b428a3902782881757a2197908340f6caed04ba20f3de5`  
		Last Modified: Tue, 15 Dec 2026 18:18:14 GMT  
		Size: 87.4 MB (87422677 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:945ae2ab8d5e0457dd792707b991d8b11757ea4aa7d52e6026da4fe60f33dbb4`  
		Last Modified: Tue, 15 Dec 2026 18:18:12 GMT  
		Size: 641.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `telegraf:1.41.0` - unknown; unknown

```console
$ docker pull telegraf@sha256:7764ae169fda18bc1889a69c59d6872d1b6ee2457bc69eab6da4c0e688f39bcb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.7 MB (6701032 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9ac1445f137044b784c033bb9ab3a6a8b1edeaf9320c412f4aaad843c093711a`

```dockerfile
```

-	Layers:
	-	`sha256:3e68a09864692228bd9dcaa572027d30059366760ebeb831de5dc4dcc07d71a8`  
		Last Modified: Tue, 15 Dec 2026 18:18:12 GMT  
		Size: 6.7 MB (6686164 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:dae597738480a66bd278519c330564cc21dce099c4e0af6a8f0f054f5cd0446a`  
		Last Modified: Tue, 15 Dec 2026 18:18:12 GMT  
		Size: 14.9 KB (14868 bytes)  
		MIME: application/vnd.in-toto+json

### `telegraf:1.41.0` - linux; arm64 variant v8

```console
$ docker pull telegraf@sha256:0e45cb704dcb55c43543ee392f8349ff82f5c0b05d1f82bc9dbda83410eeac1f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **174.9 MB (174942590 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9c7b53d114057eb8b2aba1300c031e9d8bf77aeb73de23cf179c7f9415bfdbbf`
-	Entrypoint: `["\/usr\/bin\/tini","--","\/entrypoint.sh"]`
-	Default Command: `["telegraf"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:44:53 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:56:50 GMT
RUN DEBIAN_FRONTEND=noninteractive apt-get update &&     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends iputils-ping snmp procps lm-sensors libcap2-bin tini &&     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:56:51 GMT
RUN set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done # buildkit
# Sat, 19 Dec 2026 03:56:56 GMT
ENV TELEGRAF_VERSION=1.41.0
# Sat, 19 Dec 2026 03:56:56 GMT
RUN ARCH= && dpkgArch="$(dpkg --print-architecture)" &&     case "${dpkgArch##*-}" in       amd64) ARCH='amd64';;       arm64) ARCH='arm64';;       armhf) ARCH='armhf';;       armel) ARCH='armel';;       *)     echo "Unsupported architecture: ${dpkgArch}"; exit 1;;     esac &&     wget --no-verbose https://dl.influxdata.com/telegraf/releases/telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb.asc &&     wget --no-verbose https://dl.influxdata.com/telegraf/releases/telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     gpg --batch --verify telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb.asc telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     dpkg -i telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     rm -f telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb* # buildkit
# Sat, 19 Dec 2026 03:56:56 GMT
EXPOSE map[8092/udp:{} 8094/tcp:{} 8125/udp:{}]
# Sat, 19 Dec 2026 03:56:56 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Sat, 19 Dec 2026 03:56:56 GMT
ENTRYPOINT ["/usr/bin/tini" "--" "/entrypoint.sh"]
# Sat, 19 Dec 2026 03:56:56 GMT
CMD ["telegraf"]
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
	-	`sha256:287903b49027984bfa45a9fd5cf8bf05d603bf0b881763dd222d6c029dc1a9e1`  
		Last Modified: Sat, 19 Dec 2026 03:57:20 GMT  
		Size: 19.2 MB (19194123 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2505c39b89890c83ba0f06cfd561831023e68c007539d51fb9f78ea0dc1d69c4`  
		Last Modified: Sat, 19 Dec 2026 03:57:19 GMT  
		Size: 5.1 KB (5068 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:392d1ffc175d7ba5a3883ab961999eb870c2a8079545fc786478a202a447ac77`  
		Last Modified: Sat, 19 Dec 2026 03:57:21 GMT  
		Size: 83.9 MB (83870999 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5cdd204b9350456b8e99039bf6b0be7ce914f3432fdb67ff7872020c9230ce98`  
		Last Modified: Sat, 19 Dec 2026 03:57:19 GMT  
		Size: 640.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `telegraf:1.41.0` - unknown; unknown

```console
$ docker pull telegraf@sha256:b79648a2ac9839d7359f20d73e1dc1f80c0c5879a97c787b63f186af7aecd420
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7539116 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3f6cf651acf710e36dc3ffd277a4f99573358117bfe0003d2cb8ce29bbaec293`

```dockerfile
```

-	Layers:
	-	`sha256:e51f69c812b6c1e0d0e50afaff7f82bf96777369d73a12468f5ae458cfb64028`  
		Last Modified: Sat, 19 Dec 2026 03:57:19 GMT  
		Size: 7.5 MB (7524224 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ece6607d6a86af43880a8297373a74a33fce6bc9f94136928c47d141e8783aff`  
		Last Modified: Sat, 19 Dec 2026 03:57:18 GMT  
		Size: 14.9 KB (14892 bytes)  
		MIME: application/vnd.in-toto+json

## `telegraf:1.41.0-alpine`

```console
$ docker pull telegraf@sha256:f25ea28084d19bf15374caa21efbe165c2a14f0916ccc09a61fc7a1889311c25
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `telegraf:1.41.0-alpine` - linux; amd64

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

### `telegraf:1.41.0-alpine` - unknown; unknown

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

### `telegraf:1.41.0-alpine` - linux; arm64 variant v8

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

### `telegraf:1.41.0-alpine` - unknown; unknown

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

## `telegraf:1.41.0-scratch`

```console
$ docker pull telegraf@sha256:16316efd31f4fcb12d8323eec6b80e607c5e9b2c194aa831536359315e75290e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `telegraf:1.41.0-scratch` - linux; amd64

```console
$ docker pull telegraf@sha256:79b55fe3d26e15441f2cfe81bcaade9a0fc9add41034fbcb3ca6157f3ad8486a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **94.0 MB (93968754 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:925b9536f029dec60c7d51d2f7d9b23ad3fa4e322ca1210a1f051278f8149c1d`
-	Entrypoint: `["\/usr\/bin\/telegraf"]`

```dockerfile
# Tue, 15 Dec 2026 19:11:23 GMT
COPY /rootfs/ / # buildkit
# Tue, 15 Dec 2026 19:11:23 GMT
ENV HOME=/home/telegraf
# Tue, 15 Dec 2026 19:11:23 GMT
USER 65532:65532
# Tue, 15 Dec 2026 19:11:23 GMT
ENTRYPOINT ["/usr/bin/telegraf"]
```

-	Layers:
	-	`sha256:b8ee9c3a3e114562cdde03bba9257f3d1b4c2813fbe5583461cc209c5a6895ce`  
		Last Modified: Tue, 15 Dec 2026 19:11:43 GMT  
		Size: 94.0 MB (93968754 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `telegraf:1.41.0-scratch` - unknown; unknown

```console
$ docker pull telegraf@sha256:88b517d07f39682d20d3dc1685b195d8962ea60ebd1b9a38a414d539aff7de23
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **465.1 KB (465129 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0fd304281bfa313422263ca04e0ae3ae71b173deb5e3ab970482521094ada3f9`

```dockerfile
```

-	Layers:
	-	`sha256:920fb98569a18af3842e48c4b2819f713fbb0b1e001c0918cfcbe258395327b4`  
		Last Modified: Tue, 15 Dec 2026 19:11:41 GMT  
		Size: 450.4 KB (450414 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b5c150a60f43abb23c5900da6b21ab625ff6306a7c0f67232939459f09e5ca7a`  
		Last Modified: Tue, 15 Dec 2026 19:11:41 GMT  
		Size: 14.7 KB (14715 bytes)  
		MIME: application/vnd.in-toto+json

### `telegraf:1.41.0-scratch` - linux; arm64 variant v8

```console
$ docker pull telegraf@sha256:e85329ef3b92767680d34616f974a52fdf5fb5bc9034df05aceb27aa492bfdd5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **83.9 MB (83885486 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f00cf26c48d4c0f5c041a3adc1fa475aba0a3834b3083eb4adc641408ace68d4`
-	Entrypoint: `["\/usr\/bin\/telegraf"]`

```dockerfile
# Tue, 15 Dec 2026 19:11:43 GMT
COPY /rootfs/ / # buildkit
# Tue, 15 Dec 2026 19:11:43 GMT
ENV HOME=/home/telegraf
# Tue, 15 Dec 2026 19:11:43 GMT
USER 65532:65532
# Tue, 15 Dec 2026 19:11:43 GMT
ENTRYPOINT ["/usr/bin/telegraf"]
```

-	Layers:
	-	`sha256:be0e55b4332b2b4e1099f7a63e922683d1a7b8cb6d70331f1305293c6045ee99`  
		Last Modified: Tue, 15 Dec 2026 19:12:02 GMT  
		Size: 83.9 MB (83885486 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `telegraf:1.41.0-scratch` - unknown; unknown

```console
$ docker pull telegraf@sha256:74973ecf75289d42704f31488176420cb4f9114386233a880c9acd619251fc83
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **462.1 KB (462062 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9e8b04be3528e41226187934d7806c62ed57beaae8c663862be9e844b1fbee4f`

```dockerfile
```

-	Layers:
	-	`sha256:63fd59ddfd51ad0dfadd2dab59b2462709eee3f2aa4eb7d7858144454fd9b2fa`  
		Last Modified: Tue, 15 Dec 2026 19:11:59 GMT  
		Size: 447.3 KB (447255 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:22ccf8aaab817962c360728a7a465117c216f921e36872d997babedcef23b951`  
		Last Modified: Tue, 15 Dec 2026 19:11:59 GMT  
		Size: 14.8 KB (14807 bytes)  
		MIME: application/vnd.in-toto+json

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

## `telegraf:latest`

```console
$ docker pull telegraf@sha256:7dd1776ee762973340f6ef6f1aaaa07164e160795e59d5f6a5389edb9fed2f3b
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `telegraf:latest` - linux; amd64

```console
$ docker pull telegraf@sha256:f3b7daac8bab37ee375181d33da63a19cdd61e330816a45cdf45898192c04bb7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **185.6 MB (185646167 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:377858c2e704c72da2d24f40ad130b87d313f8313d688f8efc8de00ad891878b`
-	Entrypoint: `["\/usr\/bin\/tini","--","\/entrypoint.sh"]`
-	Default Command: `["telegraf"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:40:42 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:44:14 GMT
RUN DEBIAN_FRONTEND=noninteractive apt-get update &&     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends iputils-ping snmp procps lm-sensors libcap2-bin tini &&     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:44:15 GMT
RUN set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done # buildkit
# Sat, 19 Dec 2026 03:44:20 GMT
ENV TELEGRAF_VERSION=1.41.0
# Sat, 19 Dec 2026 03:44:20 GMT
RUN ARCH= && dpkgArch="$(dpkg --print-architecture)" &&     case "${dpkgArch##*-}" in       amd64) ARCH='amd64';;       arm64) ARCH='arm64';;       armhf) ARCH='armhf';;       armel) ARCH='armel';;       *)     echo "Unsupported architecture: ${dpkgArch}"; exit 1;;     esac &&     wget --no-verbose https://dl.influxdata.com/telegraf/releases/telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb.asc &&     wget --no-verbose https://dl.influxdata.com/telegraf/releases/telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     gpg --batch --verify telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb.asc telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     dpkg -i telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     rm -f telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb* # buildkit
# Sat, 19 Dec 2026 03:44:20 GMT
EXPOSE map[8092/udp:{} 8094/tcp:{} 8125/udp:{}]
# Sat, 19 Dec 2026 03:44:20 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Sat, 19 Dec 2026 03:44:20 GMT
ENTRYPOINT ["/usr/bin/tini" "--" "/entrypoint.sh"]
# Sat, 19 Dec 2026 03:44:20 GMT
CMD ["telegraf"]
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
	-	`sha256:b1c487b06f057da97fe097ea2271943cf6465ad9f212015c057d822f9d2562d9`  
		Last Modified: Sat, 19 Dec 2026 03:44:43 GMT  
		Size: 19.3 MB (19290683 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e2b37049750823b33b614d95d5feb0809f43ee5ec89cd6f000d16ff65899c7ed`  
		Last Modified: Sat, 19 Dec 2026 03:44:42 GMT  
		Size: 5.1 KB (5059 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fee9a5fc27281767d47a805af483acbe90d6d0fc9f4b53d173c2a714bde2b0f2`  
		Last Modified: Sat, 19 Dec 2026 03:44:45 GMT  
		Size: 93.9 MB (93942695 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b4c0734fbcf534a2a6f1d482a8b2d6212732dd7c296bba647f3a710f4361b3e3`  
		Last Modified: Sat, 19 Dec 2026 03:44:42 GMT  
		Size: 640.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `telegraf:latest` - unknown; unknown

```console
$ docker pull telegraf@sha256:0c2cabc28d766c2682984fe9ca3cddcd1130502a8349ffc2e6f4b0709c59c999
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7544158 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:508053c9ba9b84ec78204ba958c6a29f3556ab1b48d5f177f1c87d2e717101d3`

```dockerfile
```

-	Layers:
	-	`sha256:577dc92f2a30f160b7fb867d04ff1d28dfa8efb2280df8bc1b989253c1d01eda`  
		Last Modified: Sat, 19 Dec 2026 03:44:43 GMT  
		Size: 7.5 MB (7529388 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c655a0a4959aaddd8f504c1cd14982f4b0e79efa458e5c707a84b1aaa51cadf7`  
		Last Modified: Sat, 19 Dec 2026 03:44:42 GMT  
		Size: 14.8 KB (14770 bytes)  
		MIME: application/vnd.in-toto+json

### `telegraf:latest` - linux; arm variant v7

```console
$ docker pull telegraf@sha256:3ee454003d89dc39a249b4bc0253346442d70e896c159b7a9d9345076c42ec97
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **171.4 MB (171382310 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e22ccd887f24bc61ef51fc9d8be8ee08b16ca245d216b6e3186e5223dad04263`
-	Entrypoint: `["\/usr\/bin\/tini","--","\/entrypoint.sh"]`
-	Default Command: `["telegraf"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 05:15:57 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 18:17:46 GMT
RUN DEBIAN_FRONTEND=noninteractive apt-get update &&     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends iputils-ping snmp procps lm-sensors libcap2-bin tini &&     rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 18:17:46 GMT
RUN set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done # buildkit
# Tue, 15 Dec 2026 18:17:53 GMT
ENV TELEGRAF_VERSION=1.41.0
# Tue, 15 Dec 2026 18:17:53 GMT
RUN ARCH= && dpkgArch="$(dpkg --print-architecture)" &&     case "${dpkgArch##*-}" in       amd64) ARCH='amd64';;       arm64) ARCH='arm64';;       armhf) ARCH='armhf';;       armel) ARCH='armel';;       *)     echo "Unsupported architecture: ${dpkgArch}"; exit 1;;     esac &&     wget --no-verbose https://dl.influxdata.com/telegraf/releases/telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb.asc &&     wget --no-verbose https://dl.influxdata.com/telegraf/releases/telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     gpg --batch --verify telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb.asc telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     dpkg -i telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     rm -f telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb* # buildkit
# Tue, 15 Dec 2026 18:17:53 GMT
EXPOSE map[8092/udp:{} 8094/tcp:{} 8125/udp:{}]
# Tue, 15 Dec 2026 18:17:53 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 15 Dec 2026 18:17:53 GMT
ENTRYPOINT ["/usr/bin/tini" "--" "/entrypoint.sh"]
# Tue, 15 Dec 2026 18:17:53 GMT
CMD ["telegraf"]
```

-	Layers:
	-	`sha256:bf46e8a44ab51f3c808ab48aaf11399ad2da7d0966cd41620337234ab118fa7f`  
		Last Modified: Tue, 24 Nov 2026 03:39:44 GMT  
		Size: 44.2 MB (44223203 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dfd6ac0d814892f590af7533060e7d411f4b069b41846d6b77643c1ec671212d`  
		Last Modified: Tue, 24 Nov 2026 05:16:06 GMT  
		Size: 21.8 MB (21769445 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3413120486b222b4408ebd2900fb130203b9a60fa6a0f9991f02e6c186e4c1eb`  
		Last Modified: Tue, 15 Dec 2026 18:18:13 GMT  
		Size: 18.0 MB (17961291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2952ca3b2d61c3ab10b4ff10ab7eee168c0eaa4c8d3edac79857c46d88c36217`  
		Last Modified: Tue, 15 Dec 2026 18:18:12 GMT  
		Size: 5.1 KB (5053 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:10d457864d464b1d15b428a3902782881757a2197908340f6caed04ba20f3de5`  
		Last Modified: Tue, 15 Dec 2026 18:18:14 GMT  
		Size: 87.4 MB (87422677 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:945ae2ab8d5e0457dd792707b991d8b11757ea4aa7d52e6026da4fe60f33dbb4`  
		Last Modified: Tue, 15 Dec 2026 18:18:12 GMT  
		Size: 641.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `telegraf:latest` - unknown; unknown

```console
$ docker pull telegraf@sha256:7764ae169fda18bc1889a69c59d6872d1b6ee2457bc69eab6da4c0e688f39bcb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.7 MB (6701032 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9ac1445f137044b784c033bb9ab3a6a8b1edeaf9320c412f4aaad843c093711a`

```dockerfile
```

-	Layers:
	-	`sha256:3e68a09864692228bd9dcaa572027d30059366760ebeb831de5dc4dcc07d71a8`  
		Last Modified: Tue, 15 Dec 2026 18:18:12 GMT  
		Size: 6.7 MB (6686164 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:dae597738480a66bd278519c330564cc21dce099c4e0af6a8f0f054f5cd0446a`  
		Last Modified: Tue, 15 Dec 2026 18:18:12 GMT  
		Size: 14.9 KB (14868 bytes)  
		MIME: application/vnd.in-toto+json

### `telegraf:latest` - linux; arm64 variant v8

```console
$ docker pull telegraf@sha256:0e45cb704dcb55c43543ee392f8349ff82f5c0b05d1f82bc9dbda83410eeac1f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **174.9 MB (174942590 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9c7b53d114057eb8b2aba1300c031e9d8bf77aeb73de23cf179c7f9415bfdbbf`
-	Entrypoint: `["\/usr\/bin\/tini","--","\/entrypoint.sh"]`
-	Default Command: `["telegraf"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:44:53 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:56:50 GMT
RUN DEBIAN_FRONTEND=noninteractive apt-get update &&     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends iputils-ping snmp procps lm-sensors libcap2-bin tini &&     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:56:51 GMT
RUN set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done # buildkit
# Sat, 19 Dec 2026 03:56:56 GMT
ENV TELEGRAF_VERSION=1.41.0
# Sat, 19 Dec 2026 03:56:56 GMT
RUN ARCH= && dpkgArch="$(dpkg --print-architecture)" &&     case "${dpkgArch##*-}" in       amd64) ARCH='amd64';;       arm64) ARCH='arm64';;       armhf) ARCH='armhf';;       armel) ARCH='armel';;       *)     echo "Unsupported architecture: ${dpkgArch}"; exit 1;;     esac &&     wget --no-verbose https://dl.influxdata.com/telegraf/releases/telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb.asc &&     wget --no-verbose https://dl.influxdata.com/telegraf/releases/telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     gpg --batch --verify telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb.asc telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     dpkg -i telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     rm -f telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb* # buildkit
# Sat, 19 Dec 2026 03:56:56 GMT
EXPOSE map[8092/udp:{} 8094/tcp:{} 8125/udp:{}]
# Sat, 19 Dec 2026 03:56:56 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Sat, 19 Dec 2026 03:56:56 GMT
ENTRYPOINT ["/usr/bin/tini" "--" "/entrypoint.sh"]
# Sat, 19 Dec 2026 03:56:56 GMT
CMD ["telegraf"]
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
	-	`sha256:287903b49027984bfa45a9fd5cf8bf05d603bf0b881763dd222d6c029dc1a9e1`  
		Last Modified: Sat, 19 Dec 2026 03:57:20 GMT  
		Size: 19.2 MB (19194123 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2505c39b89890c83ba0f06cfd561831023e68c007539d51fb9f78ea0dc1d69c4`  
		Last Modified: Sat, 19 Dec 2026 03:57:19 GMT  
		Size: 5.1 KB (5068 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:392d1ffc175d7ba5a3883ab961999eb870c2a8079545fc786478a202a447ac77`  
		Last Modified: Sat, 19 Dec 2026 03:57:21 GMT  
		Size: 83.9 MB (83870999 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5cdd204b9350456b8e99039bf6b0be7ce914f3432fdb67ff7872020c9230ce98`  
		Last Modified: Sat, 19 Dec 2026 03:57:19 GMT  
		Size: 640.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `telegraf:latest` - unknown; unknown

```console
$ docker pull telegraf@sha256:b79648a2ac9839d7359f20d73e1dc1f80c0c5879a97c787b63f186af7aecd420
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.5 MB (7539116 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3f6cf651acf710e36dc3ffd277a4f99573358117bfe0003d2cb8ce29bbaec293`

```dockerfile
```

-	Layers:
	-	`sha256:e51f69c812b6c1e0d0e50afaff7f82bf96777369d73a12468f5ae458cfb64028`  
		Last Modified: Sat, 19 Dec 2026 03:57:19 GMT  
		Size: 7.5 MB (7524224 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ece6607d6a86af43880a8297373a74a33fce6bc9f94136928c47d141e8783aff`  
		Last Modified: Sat, 19 Dec 2026 03:57:18 GMT  
		Size: 14.9 KB (14892 bytes)  
		MIME: application/vnd.in-toto+json

## `telegraf:scratch`

```console
$ docker pull telegraf@sha256:16316efd31f4fcb12d8323eec6b80e607c5e9b2c194aa831536359315e75290e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `telegraf:scratch` - linux; amd64

```console
$ docker pull telegraf@sha256:79b55fe3d26e15441f2cfe81bcaade9a0fc9add41034fbcb3ca6157f3ad8486a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **94.0 MB (93968754 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:925b9536f029dec60c7d51d2f7d9b23ad3fa4e322ca1210a1f051278f8149c1d`
-	Entrypoint: `["\/usr\/bin\/telegraf"]`

```dockerfile
# Tue, 15 Dec 2026 19:11:23 GMT
COPY /rootfs/ / # buildkit
# Tue, 15 Dec 2026 19:11:23 GMT
ENV HOME=/home/telegraf
# Tue, 15 Dec 2026 19:11:23 GMT
USER 65532:65532
# Tue, 15 Dec 2026 19:11:23 GMT
ENTRYPOINT ["/usr/bin/telegraf"]
```

-	Layers:
	-	`sha256:b8ee9c3a3e114562cdde03bba9257f3d1b4c2813fbe5583461cc209c5a6895ce`  
		Last Modified: Tue, 15 Dec 2026 19:11:43 GMT  
		Size: 94.0 MB (93968754 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `telegraf:scratch` - unknown; unknown

```console
$ docker pull telegraf@sha256:88b517d07f39682d20d3dc1685b195d8962ea60ebd1b9a38a414d539aff7de23
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **465.1 KB (465129 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0fd304281bfa313422263ca04e0ae3ae71b173deb5e3ab970482521094ada3f9`

```dockerfile
```

-	Layers:
	-	`sha256:920fb98569a18af3842e48c4b2819f713fbb0b1e001c0918cfcbe258395327b4`  
		Last Modified: Tue, 15 Dec 2026 19:11:41 GMT  
		Size: 450.4 KB (450414 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b5c150a60f43abb23c5900da6b21ab625ff6306a7c0f67232939459f09e5ca7a`  
		Last Modified: Tue, 15 Dec 2026 19:11:41 GMT  
		Size: 14.7 KB (14715 bytes)  
		MIME: application/vnd.in-toto+json

### `telegraf:scratch` - linux; arm64 variant v8

```console
$ docker pull telegraf@sha256:e85329ef3b92767680d34616f974a52fdf5fb5bc9034df05aceb27aa492bfdd5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **83.9 MB (83885486 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f00cf26c48d4c0f5c041a3adc1fa475aba0a3834b3083eb4adc641408ace68d4`
-	Entrypoint: `["\/usr\/bin\/telegraf"]`

```dockerfile
# Tue, 15 Dec 2026 19:11:43 GMT
COPY /rootfs/ / # buildkit
# Tue, 15 Dec 2026 19:11:43 GMT
ENV HOME=/home/telegraf
# Tue, 15 Dec 2026 19:11:43 GMT
USER 65532:65532
# Tue, 15 Dec 2026 19:11:43 GMT
ENTRYPOINT ["/usr/bin/telegraf"]
```

-	Layers:
	-	`sha256:be0e55b4332b2b4e1099f7a63e922683d1a7b8cb6d70331f1305293c6045ee99`  
		Last Modified: Tue, 15 Dec 2026 19:12:02 GMT  
		Size: 83.9 MB (83885486 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `telegraf:scratch` - unknown; unknown

```console
$ docker pull telegraf@sha256:74973ecf75289d42704f31488176420cb4f9114386233a880c9acd619251fc83
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **462.1 KB (462062 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9e8b04be3528e41226187934d7806c62ed57beaae8c663862be9e844b1fbee4f`

```dockerfile
```

-	Layers:
	-	`sha256:63fd59ddfd51ad0dfadd2dab59b2462709eee3f2aa4eb7d7858144454fd9b2fa`  
		Last Modified: Tue, 15 Dec 2026 19:11:59 GMT  
		Size: 447.3 KB (447255 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:22ccf8aaab817962c360728a7a465117c216f921e36872d997babedcef23b951`  
		Last Modified: Tue, 15 Dec 2026 19:11:59 GMT  
		Size: 14.8 KB (14807 bytes)  
		MIME: application/vnd.in-toto+json
