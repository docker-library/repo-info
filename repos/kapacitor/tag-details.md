<!-- THIS FILE IS GENERATED VIA './update-remote.sh' -->

# Tags of `kapacitor`

-	[`kapacitor:1.7`](#kapacitor17)
-	[`kapacitor:1.7-alpine`](#kapacitor17-alpine)
-	[`kapacitor:1.7.7`](#kapacitor177)
-	[`kapacitor:1.7.7-alpine`](#kapacitor177-alpine)
-	[`kapacitor:1.8`](#kapacitor18)
-	[`kapacitor:1.8-alpine`](#kapacitor18-alpine)
-	[`kapacitor:1.8.9`](#kapacitor189)
-	[`kapacitor:1.8.9-alpine`](#kapacitor189-alpine)
-	[`kapacitor:alpine`](#kapacitoralpine)
-	[`kapacitor:latest`](#kapacitorlatest)

## `kapacitor:1.7`

```console
$ docker pull kapacitor@sha256:bd50e1e05e8a2d204fe6099385736499604afa31a689e0cb252576e8e04eb881
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `kapacitor:1.7` - linux; amd64

```console
$ docker pull kapacitor@sha256:5da80d20a1527733d00b0937d611123042f589ba01ba897ca3fc80af8039ac76
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **165.5 MB (165505785 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:902485832d71927e50d4f8574151ceb75f85037d18bdc5749cbc33238876382a`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["kapacitord"]`

```dockerfile
# Mon, 14 Dec 2026 20:14:08 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:14:08 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:14:08 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:14:13 GMT
ADD file:ce53e00103d03b64ec318929664474576ed41d42faedfc5e39176cabf8dedb07 in / 
# Mon, 14 Dec 2026 20:14:13 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:25:31 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		wget 		tzdata 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:23:23 GMT
RUN DEBIAN_FRONTEND=noninteractive apt-get update &&     DEBIAN_FRONTEND=noninteractive apt-get install -y bash-completion &&     awk 'f{if(sub(/^#/,"",$0)==0){f=0}};/^# enable bash completion/{f=1};{print;}' /etc/bash.bashrc > /etc/bash.bashrc.new &&     mv /etc/bash.bashrc.new /etc/bash.bashrc # buildkit
# Wed, 16 Dec 2026 03:23:28 GMT
ENV KAPACITOR_VERSION=1.7.7
# Wed, 16 Dec 2026 03:23:28 GMT
RUN set -eux &&     ARCH= && dpkgArch="$(dpkg --print-architecture)" &&     case "${dpkgArch##*-}" in         amd64) ARCH='amd64';;         arm64) ARCH='arm64';;         *)     echo "Unsupported architecture: ${dpkgArch}"; exit 1;;     esac &&     wget --no-verbose https://dl.influxdata.com/kapacitor/releases/kapacitor_${KAPACITOR_VERSION}-1_${ARCH}.deb.asc &&     wget --no-verbose https://dl.influxdata.com/kapacitor/releases/kapacitor_${KAPACITOR_VERSION}-1_${ARCH}.deb &&     export GNUPGHOME="$(mktemp -d)" &&     echo "disable-ipv6" >> $GNUPGHOME/dirmngr.conf &&     gpg --batch --keyserver hkp://keyserver.ubuntu.com --recv-keys 9D539D90D3328DC7D6C8D3B9D8FF8E1F7DF8B07E &&     gpg --batch --verify kapacitor_${KAPACITOR_VERSION}-1_${ARCH}.deb.asc kapacitor_${KAPACITOR_VERSION}-1_${ARCH}.deb &&     rm -rf "$GNUPGHOME" &&     dpkg -i kapacitor_${KAPACITOR_VERSION}-1_${ARCH}.deb &&     gpgconf --kill all &&     rm -f kapacitor_${KAPACITOR_VERSION}-1_${ARCH}.deb* # buildkit
# Wed, 16 Dec 2026 03:23:28 GMT
COPY kapacitor.conf /etc/kapacitor/kapacitor.conf # buildkit
# Wed, 16 Dec 2026 03:23:28 GMT
EXPOSE map[9092/tcp:{}]
# Wed, 16 Dec 2026 03:23:28 GMT
VOLUME [/var/lib/kapacitor]
# Wed, 16 Dec 2026 03:23:28 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 03:23:28 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 16 Dec 2026 03:23:28 GMT
CMD ["kapacitord"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d8d993b842210e98a809dcdd0407dd60267560e060849e737c1d6737254128c`  
		Last Modified: Wed, 16 Dec 2026 02:25:38 GMT  
		Size: 7.0 MB (7049704 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9bb2e2d9d96a2c75f4503ff4d3df85c209487227998b9d3c95a3cebbb4ee1871`  
		Last Modified: Wed, 16 Dec 2026 03:23:44 GMT  
		Size: 56.5 MB (56526632 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ec6f6c4a73b2d57ccf9eda0cc89df896db8a7dd0b874f32f65d1c07aa9c18284`  
		Last Modified: Wed, 16 Dec 2026 03:23:44 GMT  
		Size: 72.1 MB (72051721 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:068b06d91aab7a94f9cec98868fefc57e7b4e57d5c9bf0034e65623017b8ea62`  
		Last Modified: Wed, 16 Dec 2026 03:23:41 GMT  
		Size: 224.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:849ba5c37ed9a454ed1461f5caa29ce7bdd970f56fd0ed59e9b80a5e1feab7d5`  
		Last Modified: Wed, 16 Dec 2026 03:23:41 GMT  
		Size: 296.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kapacitor:1.7` - unknown; unknown

```console
$ docker pull kapacitor@sha256:6a98f5d22600e77b273ba1cad4719e614d5e5cb48ee8fcfcaa1aa4339e6a7b9e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4127722 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:da337e6adfbdac8a169fa07d9e1f4f9a03bc9590e26006c0e396b6b639aa6f57`

```dockerfile
```

-	Layers:
	-	`sha256:56bd50e9dc4d8a45d89318aef801b0c5bf40ee64882aaff509e889c87b1a853c`  
		Last Modified: Wed, 16 Dec 2026 03:23:41 GMT  
		Size: 4.1 MB (4113006 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fc6b56803bf08c5fdb0dc780985aef51948d24ad1fbbb12700942c0071074a64`  
		Last Modified: Wed, 16 Dec 2026 03:23:41 GMT  
		Size: 14.7 KB (14716 bytes)  
		MIME: application/vnd.in-toto+json

### `kapacitor:1.7` - linux; arm64 variant v8

```console
$ docker pull kapacitor@sha256:e2c09eb69f13a8ebcf391773b0eb7f277e01074ca96d924a115df8c7c919d791
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **158.7 MB (158718215 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9265d95d12cc10a745e3f84628da2055f78d6b0730b7a17cfa7d11b58a31992d`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["kapacitord"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:56 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:56 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:56 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:59 GMT
ADD file:99e6c8f4e8aecfe6da8f9637b2dae462ccb9c9596be91df01e01805e76a7057f in / 
# Mon, 14 Dec 2026 20:15:59 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:26:25 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		wget 		tzdata 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 04:07:31 GMT
RUN DEBIAN_FRONTEND=noninteractive apt-get update &&     DEBIAN_FRONTEND=noninteractive apt-get install -y bash-completion &&     awk 'f{if(sub(/^#/,"",$0)==0){f=0}};/^# enable bash completion/{f=1};{print;}' /etc/bash.bashrc > /etc/bash.bashrc.new &&     mv /etc/bash.bashrc.new /etc/bash.bashrc # buildkit
# Wed, 16 Dec 2026 04:07:36 GMT
ENV KAPACITOR_VERSION=1.7.7
# Wed, 16 Dec 2026 04:07:36 GMT
RUN set -eux &&     ARCH= && dpkgArch="$(dpkg --print-architecture)" &&     case "${dpkgArch##*-}" in         amd64) ARCH='amd64';;         arm64) ARCH='arm64';;         *)     echo "Unsupported architecture: ${dpkgArch}"; exit 1;;     esac &&     wget --no-verbose https://dl.influxdata.com/kapacitor/releases/kapacitor_${KAPACITOR_VERSION}-1_${ARCH}.deb.asc &&     wget --no-verbose https://dl.influxdata.com/kapacitor/releases/kapacitor_${KAPACITOR_VERSION}-1_${ARCH}.deb &&     export GNUPGHOME="$(mktemp -d)" &&     echo "disable-ipv6" >> $GNUPGHOME/dirmngr.conf &&     gpg --batch --keyserver hkp://keyserver.ubuntu.com --recv-keys 9D539D90D3328DC7D6C8D3B9D8FF8E1F7DF8B07E &&     gpg --batch --verify kapacitor_${KAPACITOR_VERSION}-1_${ARCH}.deb.asc kapacitor_${KAPACITOR_VERSION}-1_${ARCH}.deb &&     rm -rf "$GNUPGHOME" &&     dpkg -i kapacitor_${KAPACITOR_VERSION}-1_${ARCH}.deb &&     gpgconf --kill all &&     rm -f kapacitor_${KAPACITOR_VERSION}-1_${ARCH}.deb* # buildkit
# Wed, 16 Dec 2026 04:07:36 GMT
COPY kapacitor.conf /etc/kapacitor/kapacitor.conf # buildkit
# Wed, 16 Dec 2026 04:07:36 GMT
EXPOSE map[9092/tcp:{}]
# Wed, 16 Dec 2026 04:07:36 GMT
VOLUME [/var/lib/kapacitor]
# Wed, 16 Dec 2026 04:07:36 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 04:07:36 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 16 Dec 2026 04:07:36 GMT
CMD ["kapacitord"]
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa1b209c09818844fed1bb03d4b9e524d104a471d16fd82f0ba2a85998a72ceb`  
		Last Modified: Wed, 16 Dec 2026 02:26:33 GMT  
		Size: 7.0 MB (7007631 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c4c85d30ddd787359c0b90327945a6b0d579690252759065c656b24f79c08853`  
		Last Modified: Wed, 16 Dec 2026 04:07:51 GMT  
		Size: 56.1 MB (56085421 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e1cc58fe8896c86935abe7663b51a4c6aabb5f78d19a5eb2ddb38cf93016217`  
		Last Modified: Wed, 16 Dec 2026 04:07:51 GMT  
		Size: 67.8 MB (67814273 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:63b1e8a6469134f7ef27fcfb681befee6c9c6abf9626630f22037ac595be3588`  
		Last Modified: Wed, 16 Dec 2026 04:07:48 GMT  
		Size: 227.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d94907c37c4319ae61495aa82fd43b1432d15e797a96dabc86be94558714f1df`  
		Last Modified: Wed, 16 Dec 2026 04:07:48 GMT  
		Size: 296.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kapacitor:1.7` - unknown; unknown

```console
$ docker pull kapacitor@sha256:83f4e66bb7f6ac680cb7b90f6d7ea60c7052cc0e2dd13e69fc422d39cde79046
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4125813 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f6465fdb05778194ec936901966676b54cc8c44813d91d5d0e38327b91641006`

```dockerfile
```

-	Layers:
	-	`sha256:19bec0c514d8d8d1ccdd2def192c94005856c18171829a7335fafd8b59ddb1dd`  
		Last Modified: Wed, 16 Dec 2026 04:07:49 GMT  
		Size: 4.1 MB (4111003 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:59eeb0f6b61f1f15d98f1cce15268dd6c97c760221b0ad939cb277c143762d49`  
		Last Modified: Wed, 16 Dec 2026 04:07:48 GMT  
		Size: 14.8 KB (14810 bytes)  
		MIME: application/vnd.in-toto+json

## `kapacitor:1.7-alpine`

```console
$ docker pull kapacitor@sha256:b650005c82f715657f691c7e4242264d6ab52b0f0c4796cbf2a134793f1ec2fb
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `kapacitor:1.7-alpine` - linux; amd64

```console
$ docker pull kapacitor@sha256:de5f4a35faf77825b827229a6ac101895d6ac07698eeaeb79e1d0d36dcd22e8c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **79.1 MB (79135270 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:90ea590e909ef8eeb8d6d6beee631f807f3c8df8632f09605596541cb9f87b56`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["kapacitord"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 19:24:37 GMT
RUN echo 'hosts: files dns' >> /etc/nsswitch.conf # buildkit
# Thu, 05 Nov 2026 19:24:37 GMT
RUN apk add --no-cache ca-certificates su-exec &&     update-ca-certificates # buildkit
# Thu, 05 Nov 2026 19:24:43 GMT
ENV KAPACITOR_VERSION=1.7.7
# Thu, 05 Nov 2026 19:24:43 GMT
RUN set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     apk add --no-cache --virtual .build-deps wget gnupg tar &&     for key in         9D539D90D3328DC7D6C8D3B9D8FF8E1F7DF8B07E ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done &&     wget --no-verbose https://dl.influxdata.com/kapacitor/releases/kapacitor-${KAPACITOR_VERSION}_linux_amd64.tar.gz.asc &&     wget --no-verbose https://dl.influxdata.com/kapacitor/releases/kapacitor-${KAPACITOR_VERSION}_linux_amd64.tar.gz &&     gpg --batch --verify kapacitor-${KAPACITOR_VERSION}_linux_amd64.tar.gz.asc kapacitor-${KAPACITOR_VERSION}_linux_amd64.tar.gz &&     mkdir -p /usr/src &&     tar -C /usr/src -xzf kapacitor-${KAPACITOR_VERSION}_linux_amd64.tar.gz &&     cp -ar /usr/src/kapacitor-*/* / &&     gpgconf --kill all &&     rm -rf *.tar.gz* /usr/src /root/.gnupg &&     apk del .build-deps &&     addgroup -S kapacitor &&     adduser -S kapacitor -G kapacitor &&     mkdir -m 0750 -p /var/lib/kapacitor &&     chown kapacitor:kapacitor /var/lib/kapacitor # buildkit
# Thu, 05 Nov 2026 19:24:44 GMT
COPY kapacitor.conf /etc/kapacitor/kapacitor.conf # buildkit
# Thu, 05 Nov 2026 19:24:44 GMT
EXPOSE map[9092/tcp:{}]
# Thu, 05 Nov 2026 19:24:44 GMT
VOLUME [/var/lib/kapacitor]
# Thu, 05 Nov 2026 19:24:44 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Thu, 05 Nov 2026 19:24:44 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 05 Nov 2026 19:24:44 GMT
CMD ["kapacitord"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c29030ee4eb3051347643585d429c302df76223ba9356ed0acdda84b3ef80c57`  
		Last Modified: Thu, 05 Nov 2026 19:24:53 GMT  
		Size: 279.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b192bf3d200335439fff3547791aff6d76694d6c4edfa64e415b97fc78d6cb5`  
		Last Modified: Thu, 05 Nov 2026 19:24:53 GMT  
		Size: 246.3 KB (246292 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:03840ebf3d658a9aba6dffbfa21d674d3d078de33ec3a1f249b420b519b13813`  
		Last Modified: Thu, 05 Nov 2026 19:24:56 GMT  
		Size: 75.0 MB (75034526 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:53b98d4f5c95c091c54d94db87d7101af87572ebf65b9a9c6790d59a4bc87e1d`  
		Last Modified: Thu, 05 Nov 2026 19:24:53 GMT  
		Size: 224.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc4d7537f8985a466517fcf1bf1abbdadf61f4c2713be6aebd6ff90ace2ccbd9`  
		Last Modified: Thu, 05 Nov 2026 19:24:55 GMT  
		Size: 276.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kapacitor:1.7-alpine` - unknown; unknown

```console
$ docker pull kapacitor@sha256:96e0dc8c80c209857de1c63820cbf845fd3e215bbef18e136c79f6bf0d596d56
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **368.7 KB (368729 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:afd8ad8b3441aecfee156024057a3837905df27b2f6a7ea5e847e03d66548ff6`

```dockerfile
```

-	Layers:
	-	`sha256:56c2c34ae75109815b3fe5b5e62cf94bfb40bc2c0f7c75383633efa7d78280dd`  
		Last Modified: Thu, 05 Nov 2026 19:24:54 GMT  
		Size: 353.4 KB (353392 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9f450c4955f40506bbe0cddef187215fb0138f1609f99ee833ef46b0c1ebe7c5`  
		Last Modified: Thu, 05 Nov 2026 19:24:53 GMT  
		Size: 15.3 KB (15337 bytes)  
		MIME: application/vnd.in-toto+json

## `kapacitor:1.7.7`

```console
$ docker pull kapacitor@sha256:bd50e1e05e8a2d204fe6099385736499604afa31a689e0cb252576e8e04eb881
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `kapacitor:1.7.7` - linux; amd64

```console
$ docker pull kapacitor@sha256:5da80d20a1527733d00b0937d611123042f589ba01ba897ca3fc80af8039ac76
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **165.5 MB (165505785 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:902485832d71927e50d4f8574151ceb75f85037d18bdc5749cbc33238876382a`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["kapacitord"]`

```dockerfile
# Mon, 14 Dec 2026 20:14:08 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:14:08 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:14:08 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:14:13 GMT
ADD file:ce53e00103d03b64ec318929664474576ed41d42faedfc5e39176cabf8dedb07 in / 
# Mon, 14 Dec 2026 20:14:13 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:25:31 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		wget 		tzdata 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:23:23 GMT
RUN DEBIAN_FRONTEND=noninteractive apt-get update &&     DEBIAN_FRONTEND=noninteractive apt-get install -y bash-completion &&     awk 'f{if(sub(/^#/,"",$0)==0){f=0}};/^# enable bash completion/{f=1};{print;}' /etc/bash.bashrc > /etc/bash.bashrc.new &&     mv /etc/bash.bashrc.new /etc/bash.bashrc # buildkit
# Wed, 16 Dec 2026 03:23:28 GMT
ENV KAPACITOR_VERSION=1.7.7
# Wed, 16 Dec 2026 03:23:28 GMT
RUN set -eux &&     ARCH= && dpkgArch="$(dpkg --print-architecture)" &&     case "${dpkgArch##*-}" in         amd64) ARCH='amd64';;         arm64) ARCH='arm64';;         *)     echo "Unsupported architecture: ${dpkgArch}"; exit 1;;     esac &&     wget --no-verbose https://dl.influxdata.com/kapacitor/releases/kapacitor_${KAPACITOR_VERSION}-1_${ARCH}.deb.asc &&     wget --no-verbose https://dl.influxdata.com/kapacitor/releases/kapacitor_${KAPACITOR_VERSION}-1_${ARCH}.deb &&     export GNUPGHOME="$(mktemp -d)" &&     echo "disable-ipv6" >> $GNUPGHOME/dirmngr.conf &&     gpg --batch --keyserver hkp://keyserver.ubuntu.com --recv-keys 9D539D90D3328DC7D6C8D3B9D8FF8E1F7DF8B07E &&     gpg --batch --verify kapacitor_${KAPACITOR_VERSION}-1_${ARCH}.deb.asc kapacitor_${KAPACITOR_VERSION}-1_${ARCH}.deb &&     rm -rf "$GNUPGHOME" &&     dpkg -i kapacitor_${KAPACITOR_VERSION}-1_${ARCH}.deb &&     gpgconf --kill all &&     rm -f kapacitor_${KAPACITOR_VERSION}-1_${ARCH}.deb* # buildkit
# Wed, 16 Dec 2026 03:23:28 GMT
COPY kapacitor.conf /etc/kapacitor/kapacitor.conf # buildkit
# Wed, 16 Dec 2026 03:23:28 GMT
EXPOSE map[9092/tcp:{}]
# Wed, 16 Dec 2026 03:23:28 GMT
VOLUME [/var/lib/kapacitor]
# Wed, 16 Dec 2026 03:23:28 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 03:23:28 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 16 Dec 2026 03:23:28 GMT
CMD ["kapacitord"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d8d993b842210e98a809dcdd0407dd60267560e060849e737c1d6737254128c`  
		Last Modified: Wed, 16 Dec 2026 02:25:38 GMT  
		Size: 7.0 MB (7049704 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9bb2e2d9d96a2c75f4503ff4d3df85c209487227998b9d3c95a3cebbb4ee1871`  
		Last Modified: Wed, 16 Dec 2026 03:23:44 GMT  
		Size: 56.5 MB (56526632 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ec6f6c4a73b2d57ccf9eda0cc89df896db8a7dd0b874f32f65d1c07aa9c18284`  
		Last Modified: Wed, 16 Dec 2026 03:23:44 GMT  
		Size: 72.1 MB (72051721 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:068b06d91aab7a94f9cec98868fefc57e7b4e57d5c9bf0034e65623017b8ea62`  
		Last Modified: Wed, 16 Dec 2026 03:23:41 GMT  
		Size: 224.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:849ba5c37ed9a454ed1461f5caa29ce7bdd970f56fd0ed59e9b80a5e1feab7d5`  
		Last Modified: Wed, 16 Dec 2026 03:23:41 GMT  
		Size: 296.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kapacitor:1.7.7` - unknown; unknown

```console
$ docker pull kapacitor@sha256:6a98f5d22600e77b273ba1cad4719e614d5e5cb48ee8fcfcaa1aa4339e6a7b9e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4127722 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:da337e6adfbdac8a169fa07d9e1f4f9a03bc9590e26006c0e396b6b639aa6f57`

```dockerfile
```

-	Layers:
	-	`sha256:56bd50e9dc4d8a45d89318aef801b0c5bf40ee64882aaff509e889c87b1a853c`  
		Last Modified: Wed, 16 Dec 2026 03:23:41 GMT  
		Size: 4.1 MB (4113006 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fc6b56803bf08c5fdb0dc780985aef51948d24ad1fbbb12700942c0071074a64`  
		Last Modified: Wed, 16 Dec 2026 03:23:41 GMT  
		Size: 14.7 KB (14716 bytes)  
		MIME: application/vnd.in-toto+json

### `kapacitor:1.7.7` - linux; arm64 variant v8

```console
$ docker pull kapacitor@sha256:e2c09eb69f13a8ebcf391773b0eb7f277e01074ca96d924a115df8c7c919d791
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **158.7 MB (158718215 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9265d95d12cc10a745e3f84628da2055f78d6b0730b7a17cfa7d11b58a31992d`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["kapacitord"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:56 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:56 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:56 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:59 GMT
ADD file:99e6c8f4e8aecfe6da8f9637b2dae462ccb9c9596be91df01e01805e76a7057f in / 
# Mon, 14 Dec 2026 20:15:59 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:26:25 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		wget 		tzdata 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 04:07:31 GMT
RUN DEBIAN_FRONTEND=noninteractive apt-get update &&     DEBIAN_FRONTEND=noninteractive apt-get install -y bash-completion &&     awk 'f{if(sub(/^#/,"",$0)==0){f=0}};/^# enable bash completion/{f=1};{print;}' /etc/bash.bashrc > /etc/bash.bashrc.new &&     mv /etc/bash.bashrc.new /etc/bash.bashrc # buildkit
# Wed, 16 Dec 2026 04:07:36 GMT
ENV KAPACITOR_VERSION=1.7.7
# Wed, 16 Dec 2026 04:07:36 GMT
RUN set -eux &&     ARCH= && dpkgArch="$(dpkg --print-architecture)" &&     case "${dpkgArch##*-}" in         amd64) ARCH='amd64';;         arm64) ARCH='arm64';;         *)     echo "Unsupported architecture: ${dpkgArch}"; exit 1;;     esac &&     wget --no-verbose https://dl.influxdata.com/kapacitor/releases/kapacitor_${KAPACITOR_VERSION}-1_${ARCH}.deb.asc &&     wget --no-verbose https://dl.influxdata.com/kapacitor/releases/kapacitor_${KAPACITOR_VERSION}-1_${ARCH}.deb &&     export GNUPGHOME="$(mktemp -d)" &&     echo "disable-ipv6" >> $GNUPGHOME/dirmngr.conf &&     gpg --batch --keyserver hkp://keyserver.ubuntu.com --recv-keys 9D539D90D3328DC7D6C8D3B9D8FF8E1F7DF8B07E &&     gpg --batch --verify kapacitor_${KAPACITOR_VERSION}-1_${ARCH}.deb.asc kapacitor_${KAPACITOR_VERSION}-1_${ARCH}.deb &&     rm -rf "$GNUPGHOME" &&     dpkg -i kapacitor_${KAPACITOR_VERSION}-1_${ARCH}.deb &&     gpgconf --kill all &&     rm -f kapacitor_${KAPACITOR_VERSION}-1_${ARCH}.deb* # buildkit
# Wed, 16 Dec 2026 04:07:36 GMT
COPY kapacitor.conf /etc/kapacitor/kapacitor.conf # buildkit
# Wed, 16 Dec 2026 04:07:36 GMT
EXPOSE map[9092/tcp:{}]
# Wed, 16 Dec 2026 04:07:36 GMT
VOLUME [/var/lib/kapacitor]
# Wed, 16 Dec 2026 04:07:36 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 04:07:36 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 16 Dec 2026 04:07:36 GMT
CMD ["kapacitord"]
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa1b209c09818844fed1bb03d4b9e524d104a471d16fd82f0ba2a85998a72ceb`  
		Last Modified: Wed, 16 Dec 2026 02:26:33 GMT  
		Size: 7.0 MB (7007631 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c4c85d30ddd787359c0b90327945a6b0d579690252759065c656b24f79c08853`  
		Last Modified: Wed, 16 Dec 2026 04:07:51 GMT  
		Size: 56.1 MB (56085421 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e1cc58fe8896c86935abe7663b51a4c6aabb5f78d19a5eb2ddb38cf93016217`  
		Last Modified: Wed, 16 Dec 2026 04:07:51 GMT  
		Size: 67.8 MB (67814273 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:63b1e8a6469134f7ef27fcfb681befee6c9c6abf9626630f22037ac595be3588`  
		Last Modified: Wed, 16 Dec 2026 04:07:48 GMT  
		Size: 227.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d94907c37c4319ae61495aa82fd43b1432d15e797a96dabc86be94558714f1df`  
		Last Modified: Wed, 16 Dec 2026 04:07:48 GMT  
		Size: 296.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kapacitor:1.7.7` - unknown; unknown

```console
$ docker pull kapacitor@sha256:83f4e66bb7f6ac680cb7b90f6d7ea60c7052cc0e2dd13e69fc422d39cde79046
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4125813 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f6465fdb05778194ec936901966676b54cc8c44813d91d5d0e38327b91641006`

```dockerfile
```

-	Layers:
	-	`sha256:19bec0c514d8d8d1ccdd2def192c94005856c18171829a7335fafd8b59ddb1dd`  
		Last Modified: Wed, 16 Dec 2026 04:07:49 GMT  
		Size: 4.1 MB (4111003 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:59eeb0f6b61f1f15d98f1cce15268dd6c97c760221b0ad939cb277c143762d49`  
		Last Modified: Wed, 16 Dec 2026 04:07:48 GMT  
		Size: 14.8 KB (14810 bytes)  
		MIME: application/vnd.in-toto+json

## `kapacitor:1.7.7-alpine`

```console
$ docker pull kapacitor@sha256:b650005c82f715657f691c7e4242264d6ab52b0f0c4796cbf2a134793f1ec2fb
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `kapacitor:1.7.7-alpine` - linux; amd64

```console
$ docker pull kapacitor@sha256:de5f4a35faf77825b827229a6ac101895d6ac07698eeaeb79e1d0d36dcd22e8c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **79.1 MB (79135270 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:90ea590e909ef8eeb8d6d6beee631f807f3c8df8632f09605596541cb9f87b56`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["kapacitord"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 19:24:37 GMT
RUN echo 'hosts: files dns' >> /etc/nsswitch.conf # buildkit
# Thu, 05 Nov 2026 19:24:37 GMT
RUN apk add --no-cache ca-certificates su-exec &&     update-ca-certificates # buildkit
# Thu, 05 Nov 2026 19:24:43 GMT
ENV KAPACITOR_VERSION=1.7.7
# Thu, 05 Nov 2026 19:24:43 GMT
RUN set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     apk add --no-cache --virtual .build-deps wget gnupg tar &&     for key in         9D539D90D3328DC7D6C8D3B9D8FF8E1F7DF8B07E ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done &&     wget --no-verbose https://dl.influxdata.com/kapacitor/releases/kapacitor-${KAPACITOR_VERSION}_linux_amd64.tar.gz.asc &&     wget --no-verbose https://dl.influxdata.com/kapacitor/releases/kapacitor-${KAPACITOR_VERSION}_linux_amd64.tar.gz &&     gpg --batch --verify kapacitor-${KAPACITOR_VERSION}_linux_amd64.tar.gz.asc kapacitor-${KAPACITOR_VERSION}_linux_amd64.tar.gz &&     mkdir -p /usr/src &&     tar -C /usr/src -xzf kapacitor-${KAPACITOR_VERSION}_linux_amd64.tar.gz &&     cp -ar /usr/src/kapacitor-*/* / &&     gpgconf --kill all &&     rm -rf *.tar.gz* /usr/src /root/.gnupg &&     apk del .build-deps &&     addgroup -S kapacitor &&     adduser -S kapacitor -G kapacitor &&     mkdir -m 0750 -p /var/lib/kapacitor &&     chown kapacitor:kapacitor /var/lib/kapacitor # buildkit
# Thu, 05 Nov 2026 19:24:44 GMT
COPY kapacitor.conf /etc/kapacitor/kapacitor.conf # buildkit
# Thu, 05 Nov 2026 19:24:44 GMT
EXPOSE map[9092/tcp:{}]
# Thu, 05 Nov 2026 19:24:44 GMT
VOLUME [/var/lib/kapacitor]
# Thu, 05 Nov 2026 19:24:44 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Thu, 05 Nov 2026 19:24:44 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 05 Nov 2026 19:24:44 GMT
CMD ["kapacitord"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c29030ee4eb3051347643585d429c302df76223ba9356ed0acdda84b3ef80c57`  
		Last Modified: Thu, 05 Nov 2026 19:24:53 GMT  
		Size: 279.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b192bf3d200335439fff3547791aff6d76694d6c4edfa64e415b97fc78d6cb5`  
		Last Modified: Thu, 05 Nov 2026 19:24:53 GMT  
		Size: 246.3 KB (246292 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:03840ebf3d658a9aba6dffbfa21d674d3d078de33ec3a1f249b420b519b13813`  
		Last Modified: Thu, 05 Nov 2026 19:24:56 GMT  
		Size: 75.0 MB (75034526 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:53b98d4f5c95c091c54d94db87d7101af87572ebf65b9a9c6790d59a4bc87e1d`  
		Last Modified: Thu, 05 Nov 2026 19:24:53 GMT  
		Size: 224.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc4d7537f8985a466517fcf1bf1abbdadf61f4c2713be6aebd6ff90ace2ccbd9`  
		Last Modified: Thu, 05 Nov 2026 19:24:55 GMT  
		Size: 276.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kapacitor:1.7.7-alpine` - unknown; unknown

```console
$ docker pull kapacitor@sha256:96e0dc8c80c209857de1c63820cbf845fd3e215bbef18e136c79f6bf0d596d56
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **368.7 KB (368729 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:afd8ad8b3441aecfee156024057a3837905df27b2f6a7ea5e847e03d66548ff6`

```dockerfile
```

-	Layers:
	-	`sha256:56c2c34ae75109815b3fe5b5e62cf94bfb40bc2c0f7c75383633efa7d78280dd`  
		Last Modified: Thu, 05 Nov 2026 19:24:54 GMT  
		Size: 353.4 KB (353392 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9f450c4955f40506bbe0cddef187215fb0138f1609f99ee833ef46b0c1ebe7c5`  
		Last Modified: Thu, 05 Nov 2026 19:24:53 GMT  
		Size: 15.3 KB (15337 bytes)  
		MIME: application/vnd.in-toto+json

## `kapacitor:1.8`

```console
$ docker pull kapacitor@sha256:e89a4057b0b8ced3f15ed404f6ee38536a15abe03844dd7e0c570814436f9c9a
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `kapacitor:1.8` - linux; amd64

```console
$ docker pull kapacitor@sha256:c8c04c16ef594f396a2e5bc54d94b020eec89f5568fda86815ad5a87ac14343a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **199.3 MB (199263824 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f3a43b6d090170dcf5a75a3926e4402d0a6f17b698313b1b043f43437278e958`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["kapacitord"]`

```dockerfile
# Mon, 14 Dec 2026 20:14:08 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:14:08 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:14:08 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:14:13 GMT
ADD file:ce53e00103d03b64ec318929664474576ed41d42faedfc5e39176cabf8dedb07 in / 
# Mon, 14 Dec 2026 20:14:13 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:25:31 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		wget 		tzdata 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:37:47 GMT
RUN DEBIAN_FRONTEND=noninteractive apt-get update &&     DEBIAN_FRONTEND=noninteractive apt-get install -y bash-completion &&     awk 'f{if(sub(/^#/,"",$0)==0){f=0}};/^# enable bash completion/{f=1};{print;}' /etc/bash.bashrc > /etc/bash.bashrc.new &&     mv /etc/bash.bashrc.new /etc/bash.bashrc # buildkit
# Wed, 16 Dec 2026 03:37:55 GMT
ENV KAPACITOR_VERSION=1.8.9
# Wed, 16 Dec 2026 03:37:55 GMT
RUN set -eux &&     ARCH= && dpkgArch="$(dpkg --print-architecture)" &&     case "${dpkgArch##*-}" in         amd64) ARCH='amd64';;         arm64) ARCH='arm64';;         *)     echo "Unsupported architecture: ${dpkgArch}"; exit 1;;     esac &&     wget --no-verbose https://dl.influxdata.com/kapacitor/releases/kapacitor_${KAPACITOR_VERSION}-1_${ARCH}.deb.asc &&     wget --no-verbose https://dl.influxdata.com/kapacitor/releases/kapacitor_${KAPACITOR_VERSION}-1_${ARCH}.deb &&     export GNUPGHOME="$(mktemp -d)" &&     echo "disable-ipv6" >> $GNUPGHOME/dirmngr.conf &&     gpg --batch --keyserver hkp://keyserver.ubuntu.com --recv-keys 24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify kapacitor_${KAPACITOR_VERSION}-1_${ARCH}.deb.asc kapacitor_${KAPACITOR_VERSION}-1_${ARCH}.deb &&     rm -rf "$GNUPGHOME" &&     dpkg -i kapacitor_${KAPACITOR_VERSION}-1_${ARCH}.deb &&     gpgconf --kill all &&     rm -f kapacitor_${KAPACITOR_VERSION}-1_${ARCH}.deb* # buildkit
# Wed, 16 Dec 2026 03:37:55 GMT
COPY kapacitor.conf /etc/kapacitor/kapacitor.conf # buildkit
# Wed, 16 Dec 2026 03:37:55 GMT
EXPOSE map[9092/tcp:{}]
# Wed, 16 Dec 2026 03:37:55 GMT
VOLUME [/var/lib/kapacitor]
# Wed, 16 Dec 2026 03:37:55 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 03:37:55 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 16 Dec 2026 03:37:55 GMT
CMD ["kapacitord"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d8d993b842210e98a809dcdd0407dd60267560e060849e737c1d6737254128c`  
		Last Modified: Wed, 16 Dec 2026 02:25:38 GMT  
		Size: 7.0 MB (7049704 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:29a59badce7b64c5cdcb6c2065a48bfdebc4f1e7178976fc14b23bae616ea851`  
		Last Modified: Wed, 16 Dec 2026 03:38:18 GMT  
		Size: 56.5 MB (56526563 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f79c310ab5ae42eebd03c9af400aa0f0eaf6ee34516ad411cda6d4c45c1fd904`  
		Last Modified: Wed, 16 Dec 2026 03:38:19 GMT  
		Size: 105.8 MB (105809828 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99d8554f68c844775cd11c7540e0d6527f3470ddad3e09f6f0e68e9bec3f7693`  
		Last Modified: Wed, 16 Dec 2026 03:38:15 GMT  
		Size: 226.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f68cc1221af3bae0fb4cf260de2ab4965646520b8234e470c9e9b64892ec67c6`  
		Last Modified: Wed, 16 Dec 2026 03:38:15 GMT  
		Size: 295.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kapacitor:1.8` - unknown; unknown

```console
$ docker pull kapacitor@sha256:0ea3044f624e0063aa45162878f56d1e8e3b5ad0c4070a28b4236f165fa50e2b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.2 MB (4237028 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1b45d8d5587445aac3199408ea16205e9d06cb9c50d164299f27ac16ba5f9f1f`

```dockerfile
```

-	Layers:
	-	`sha256:ca612708aba9ea0302863cc60171a2cc0300947c763459c417fda8859f602ecc`  
		Last Modified: Wed, 16 Dec 2026 03:38:15 GMT  
		Size: 4.2 MB (4222006 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9fe84b0764c1a2fb2ccaeee1d9a39998173026c5f6b04e2b3273d64c4c320ce3`  
		Last Modified: Wed, 16 Dec 2026 03:38:15 GMT  
		Size: 15.0 KB (15022 bytes)  
		MIME: application/vnd.in-toto+json

### `kapacitor:1.8` - linux; arm64 variant v8

```console
$ docker pull kapacitor@sha256:5395052b7bf55c1e970cd30b1413ce8e128ba3314876bda4c4eaa1f4d5205318
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **189.3 MB (189294141 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e62192ccdc7aa2819d7bc120c8aa6112d839d96d8d17ef5396c734775097bf64`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["kapacitord"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:56 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:56 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:56 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:59 GMT
ADD file:99e6c8f4e8aecfe6da8f9637b2dae462ccb9c9596be91df01e01805e76a7057f in / 
# Mon, 14 Dec 2026 20:15:59 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:26:25 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		wget 		tzdata 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 04:07:32 GMT
RUN DEBIAN_FRONTEND=noninteractive apt-get update &&     DEBIAN_FRONTEND=noninteractive apt-get install -y bash-completion &&     awk 'f{if(sub(/^#/,"",$0)==0){f=0}};/^# enable bash completion/{f=1};{print;}' /etc/bash.bashrc > /etc/bash.bashrc.new &&     mv /etc/bash.bashrc.new /etc/bash.bashrc # buildkit
# Wed, 16 Dec 2026 04:07:38 GMT
ENV KAPACITOR_VERSION=1.8.9
# Wed, 16 Dec 2026 04:07:38 GMT
RUN set -eux &&     ARCH= && dpkgArch="$(dpkg --print-architecture)" &&     case "${dpkgArch##*-}" in         amd64) ARCH='amd64';;         arm64) ARCH='arm64';;         *)     echo "Unsupported architecture: ${dpkgArch}"; exit 1;;     esac &&     wget --no-verbose https://dl.influxdata.com/kapacitor/releases/kapacitor_${KAPACITOR_VERSION}-1_${ARCH}.deb.asc &&     wget --no-verbose https://dl.influxdata.com/kapacitor/releases/kapacitor_${KAPACITOR_VERSION}-1_${ARCH}.deb &&     export GNUPGHOME="$(mktemp -d)" &&     echo "disable-ipv6" >> $GNUPGHOME/dirmngr.conf &&     gpg --batch --keyserver hkp://keyserver.ubuntu.com --recv-keys 24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify kapacitor_${KAPACITOR_VERSION}-1_${ARCH}.deb.asc kapacitor_${KAPACITOR_VERSION}-1_${ARCH}.deb &&     rm -rf "$GNUPGHOME" &&     dpkg -i kapacitor_${KAPACITOR_VERSION}-1_${ARCH}.deb &&     gpgconf --kill all &&     rm -f kapacitor_${KAPACITOR_VERSION}-1_${ARCH}.deb* # buildkit
# Wed, 16 Dec 2026 04:07:38 GMT
COPY kapacitor.conf /etc/kapacitor/kapacitor.conf # buildkit
# Wed, 16 Dec 2026 04:07:38 GMT
EXPOSE map[9092/tcp:{}]
# Wed, 16 Dec 2026 04:07:38 GMT
VOLUME [/var/lib/kapacitor]
# Wed, 16 Dec 2026 04:07:38 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 04:07:38 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 16 Dec 2026 04:07:38 GMT
CMD ["kapacitord"]
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa1b209c09818844fed1bb03d4b9e524d104a471d16fd82f0ba2a85998a72ceb`  
		Last Modified: Wed, 16 Dec 2026 02:26:33 GMT  
		Size: 7.0 MB (7007631 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:43f09c874075e234e1b7da15c4ec517646ce5596ea18c6cadc82f3ff0b627a54`  
		Last Modified: Wed, 16 Dec 2026 04:08:01 GMT  
		Size: 56.1 MB (56085419 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8b7908dd7d236f5377a4174a1bc0d8f1696e2a8bc86e437e09f2773905ae7ba2`  
		Last Modified: Wed, 16 Dec 2026 04:08:01 GMT  
		Size: 98.4 MB (98390201 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a3eb1a68911068bab914f238862323da157ddb3918ef03d1ba03eb956182307e`  
		Last Modified: Wed, 16 Dec 2026 04:07:58 GMT  
		Size: 227.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d94907c37c4319ae61495aa82fd43b1432d15e797a96dabc86be94558714f1df`  
		Last Modified: Wed, 16 Dec 2026 04:07:48 GMT  
		Size: 296.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kapacitor:1.8` - unknown; unknown

```console
$ docker pull kapacitor@sha256:59af49c16fbf855e7209833855412ee25a8a93f10886c324a48e9f786419a51f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.2 MB (4233372 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ec49bc6108cb1c0afb5f95e12753c25c8e9af475d772f93c7f8ec322862b04d0`

```dockerfile
```

-	Layers:
	-	`sha256:732b61f8510705f2ba7128ecf1de6403429544738ed010be7f49f8b1655b130d`  
		Last Modified: Wed, 16 Dec 2026 04:07:58 GMT  
		Size: 4.2 MB (4218245 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9ce970009c0e833c3f893ff95039e967ccdffeee571cbd11e3ccd9ae3804dc66`  
		Last Modified: Wed, 16 Dec 2026 04:07:58 GMT  
		Size: 15.1 KB (15127 bytes)  
		MIME: application/vnd.in-toto+json

## `kapacitor:1.8-alpine`

```console
$ docker pull kapacitor@sha256:9d406c186006c189dae4346071d5e59e9eb848950ce98c5a8e1ae789e2cc5b6c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `kapacitor:1.8-alpine` - linux; amd64

```console
$ docker pull kapacitor@sha256:7a478bc48340105e56bbfaf830c231e4b9c6a4895e38ba8ee2e4892d1229df2c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **112.9 MB (112935812 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5daa159d55c1606326e4b8c3bf48aac178dcaa2afb75014456b900f2f9de6423`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["kapacitord"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 19:17:03 GMT
RUN echo 'hosts: files dns' >> /etc/nsswitch.conf # buildkit
# Thu, 05 Nov 2026 19:17:03 GMT
RUN apk add --no-cache ca-certificates setpriv &&     update-ca-certificates # buildkit
# Thu, 05 Nov 2026 19:24:53 GMT
ENV KAPACITOR_VERSION=1.8.9
# Thu, 05 Nov 2026 19:24:53 GMT
RUN set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     apk add --no-cache --virtual .build-deps wget gnupg tar &&     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done &&     wget --no-verbose https://dl.influxdata.com/kapacitor/releases/kapacitor-${KAPACITOR_VERSION}_linux_amd64.tar.gz.asc &&     wget --no-verbose https://dl.influxdata.com/kapacitor/releases/kapacitor-${KAPACITOR_VERSION}_linux_amd64.tar.gz &&     gpg --batch --verify kapacitor-${KAPACITOR_VERSION}_linux_amd64.tar.gz.asc kapacitor-${KAPACITOR_VERSION}_linux_amd64.tar.gz &&     mkdir -p /usr/src &&     tar -C /usr/src -xzf kapacitor-${KAPACITOR_VERSION}_linux_amd64.tar.gz &&     cp -ar /usr/src/kapacitor-*/* / &&     gpgconf --kill all &&     rm -rf *.tar.gz* /usr/src /root/.gnupg &&     apk del .build-deps &&     addgroup -S kapacitor &&     adduser -S kapacitor -G kapacitor &&     mkdir -m 0750 -p /var/lib/kapacitor &&     chown kapacitor:kapacitor /var/lib/kapacitor # buildkit
# Thu, 05 Nov 2026 19:24:53 GMT
COPY kapacitor.conf /etc/kapacitor/kapacitor.conf # buildkit
# Thu, 05 Nov 2026 19:24:53 GMT
EXPOSE map[9092/tcp:{}]
# Thu, 05 Nov 2026 19:24:53 GMT
VOLUME [/var/lib/kapacitor]
# Thu, 05 Nov 2026 19:24:53 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Thu, 05 Nov 2026 19:24:53 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 05 Nov 2026 19:24:53 GMT
CMD ["kapacitord"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:26a283f45868feeae563b34b2046ad3956d7e0f7c1f00280d305e096fdf0258e`  
		Last Modified: Thu, 05 Nov 2026 19:17:21 GMT  
		Size: 280.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb4d511e6f26babe2884595be43c448bd606f436b013a8a0e485c3e6d3063aee`  
		Last Modified: Thu, 05 Nov 2026 19:17:21 GMT  
		Size: 293.8 KB (293835 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fa3dd009e1c1249e2ba89699e8d2439ed8814351a34ef9d91e75973dfa06fc41`  
		Last Modified: Thu, 05 Nov 2026 19:25:13 GMT  
		Size: 108.8 MB (108787500 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e7811d243468216e9baccff3a63221c4b993e89235aa2d238f1b34f9c1ca8420`  
		Last Modified: Thu, 05 Nov 2026 19:25:10 GMT  
		Size: 228.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e271b7d1a589410039d134c5e59efc9cf5da36e41470ffeac8bd9d078c25a422`  
		Last Modified: Thu, 05 Nov 2026 19:25:10 GMT  
		Size: 296.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kapacitor:1.8-alpine` - unknown; unknown

```console
$ docker pull kapacitor@sha256:4ff1824ba1123b5cd70ba54a48d247f4458365a319e4b5e8526dd47999c60920
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **413.4 KB (413394 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4e9ad256bd1bf55763501b52b730d01d43bdf23aaf135d44436f7b10fc5b2b64`

```dockerfile
```

-	Layers:
	-	`sha256:d92201a99488c16b777d10fa87a13f6399b51f4f9b181a4a0c4a5213a7748a84`  
		Last Modified: Thu, 05 Nov 2026 19:25:10 GMT  
		Size: 397.8 KB (397750 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5f956bacb8c859de72ae8235e7da8ca80f3c0038ac61cdea906cec6cf6c9f904`  
		Last Modified: Thu, 05 Nov 2026 19:25:10 GMT  
		Size: 15.6 KB (15644 bytes)  
		MIME: application/vnd.in-toto+json

## `kapacitor:1.8.9`

```console
$ docker pull kapacitor@sha256:e89a4057b0b8ced3f15ed404f6ee38536a15abe03844dd7e0c570814436f9c9a
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `kapacitor:1.8.9` - linux; amd64

```console
$ docker pull kapacitor@sha256:c8c04c16ef594f396a2e5bc54d94b020eec89f5568fda86815ad5a87ac14343a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **199.3 MB (199263824 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f3a43b6d090170dcf5a75a3926e4402d0a6f17b698313b1b043f43437278e958`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["kapacitord"]`

```dockerfile
# Mon, 14 Dec 2026 20:14:08 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:14:08 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:14:08 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:14:13 GMT
ADD file:ce53e00103d03b64ec318929664474576ed41d42faedfc5e39176cabf8dedb07 in / 
# Mon, 14 Dec 2026 20:14:13 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:25:31 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		wget 		tzdata 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:37:47 GMT
RUN DEBIAN_FRONTEND=noninteractive apt-get update &&     DEBIAN_FRONTEND=noninteractive apt-get install -y bash-completion &&     awk 'f{if(sub(/^#/,"",$0)==0){f=0}};/^# enable bash completion/{f=1};{print;}' /etc/bash.bashrc > /etc/bash.bashrc.new &&     mv /etc/bash.bashrc.new /etc/bash.bashrc # buildkit
# Wed, 16 Dec 2026 03:37:55 GMT
ENV KAPACITOR_VERSION=1.8.9
# Wed, 16 Dec 2026 03:37:55 GMT
RUN set -eux &&     ARCH= && dpkgArch="$(dpkg --print-architecture)" &&     case "${dpkgArch##*-}" in         amd64) ARCH='amd64';;         arm64) ARCH='arm64';;         *)     echo "Unsupported architecture: ${dpkgArch}"; exit 1;;     esac &&     wget --no-verbose https://dl.influxdata.com/kapacitor/releases/kapacitor_${KAPACITOR_VERSION}-1_${ARCH}.deb.asc &&     wget --no-verbose https://dl.influxdata.com/kapacitor/releases/kapacitor_${KAPACITOR_VERSION}-1_${ARCH}.deb &&     export GNUPGHOME="$(mktemp -d)" &&     echo "disable-ipv6" >> $GNUPGHOME/dirmngr.conf &&     gpg --batch --keyserver hkp://keyserver.ubuntu.com --recv-keys 24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify kapacitor_${KAPACITOR_VERSION}-1_${ARCH}.deb.asc kapacitor_${KAPACITOR_VERSION}-1_${ARCH}.deb &&     rm -rf "$GNUPGHOME" &&     dpkg -i kapacitor_${KAPACITOR_VERSION}-1_${ARCH}.deb &&     gpgconf --kill all &&     rm -f kapacitor_${KAPACITOR_VERSION}-1_${ARCH}.deb* # buildkit
# Wed, 16 Dec 2026 03:37:55 GMT
COPY kapacitor.conf /etc/kapacitor/kapacitor.conf # buildkit
# Wed, 16 Dec 2026 03:37:55 GMT
EXPOSE map[9092/tcp:{}]
# Wed, 16 Dec 2026 03:37:55 GMT
VOLUME [/var/lib/kapacitor]
# Wed, 16 Dec 2026 03:37:55 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 03:37:55 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 16 Dec 2026 03:37:55 GMT
CMD ["kapacitord"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d8d993b842210e98a809dcdd0407dd60267560e060849e737c1d6737254128c`  
		Last Modified: Wed, 16 Dec 2026 02:25:38 GMT  
		Size: 7.0 MB (7049704 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:29a59badce7b64c5cdcb6c2065a48bfdebc4f1e7178976fc14b23bae616ea851`  
		Last Modified: Wed, 16 Dec 2026 03:38:18 GMT  
		Size: 56.5 MB (56526563 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f79c310ab5ae42eebd03c9af400aa0f0eaf6ee34516ad411cda6d4c45c1fd904`  
		Last Modified: Wed, 16 Dec 2026 03:38:19 GMT  
		Size: 105.8 MB (105809828 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99d8554f68c844775cd11c7540e0d6527f3470ddad3e09f6f0e68e9bec3f7693`  
		Last Modified: Wed, 16 Dec 2026 03:38:15 GMT  
		Size: 226.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f68cc1221af3bae0fb4cf260de2ab4965646520b8234e470c9e9b64892ec67c6`  
		Last Modified: Wed, 16 Dec 2026 03:38:15 GMT  
		Size: 295.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kapacitor:1.8.9` - unknown; unknown

```console
$ docker pull kapacitor@sha256:0ea3044f624e0063aa45162878f56d1e8e3b5ad0c4070a28b4236f165fa50e2b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.2 MB (4237028 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1b45d8d5587445aac3199408ea16205e9d06cb9c50d164299f27ac16ba5f9f1f`

```dockerfile
```

-	Layers:
	-	`sha256:ca612708aba9ea0302863cc60171a2cc0300947c763459c417fda8859f602ecc`  
		Last Modified: Wed, 16 Dec 2026 03:38:15 GMT  
		Size: 4.2 MB (4222006 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9fe84b0764c1a2fb2ccaeee1d9a39998173026c5f6b04e2b3273d64c4c320ce3`  
		Last Modified: Wed, 16 Dec 2026 03:38:15 GMT  
		Size: 15.0 KB (15022 bytes)  
		MIME: application/vnd.in-toto+json

### `kapacitor:1.8.9` - linux; arm64 variant v8

```console
$ docker pull kapacitor@sha256:5395052b7bf55c1e970cd30b1413ce8e128ba3314876bda4c4eaa1f4d5205318
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **189.3 MB (189294141 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e62192ccdc7aa2819d7bc120c8aa6112d839d96d8d17ef5396c734775097bf64`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["kapacitord"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:56 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:56 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:56 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:59 GMT
ADD file:99e6c8f4e8aecfe6da8f9637b2dae462ccb9c9596be91df01e01805e76a7057f in / 
# Mon, 14 Dec 2026 20:15:59 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:26:25 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		wget 		tzdata 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 04:07:32 GMT
RUN DEBIAN_FRONTEND=noninteractive apt-get update &&     DEBIAN_FRONTEND=noninteractive apt-get install -y bash-completion &&     awk 'f{if(sub(/^#/,"",$0)==0){f=0}};/^# enable bash completion/{f=1};{print;}' /etc/bash.bashrc > /etc/bash.bashrc.new &&     mv /etc/bash.bashrc.new /etc/bash.bashrc # buildkit
# Wed, 16 Dec 2026 04:07:38 GMT
ENV KAPACITOR_VERSION=1.8.9
# Wed, 16 Dec 2026 04:07:38 GMT
RUN set -eux &&     ARCH= && dpkgArch="$(dpkg --print-architecture)" &&     case "${dpkgArch##*-}" in         amd64) ARCH='amd64';;         arm64) ARCH='arm64';;         *)     echo "Unsupported architecture: ${dpkgArch}"; exit 1;;     esac &&     wget --no-verbose https://dl.influxdata.com/kapacitor/releases/kapacitor_${KAPACITOR_VERSION}-1_${ARCH}.deb.asc &&     wget --no-verbose https://dl.influxdata.com/kapacitor/releases/kapacitor_${KAPACITOR_VERSION}-1_${ARCH}.deb &&     export GNUPGHOME="$(mktemp -d)" &&     echo "disable-ipv6" >> $GNUPGHOME/dirmngr.conf &&     gpg --batch --keyserver hkp://keyserver.ubuntu.com --recv-keys 24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify kapacitor_${KAPACITOR_VERSION}-1_${ARCH}.deb.asc kapacitor_${KAPACITOR_VERSION}-1_${ARCH}.deb &&     rm -rf "$GNUPGHOME" &&     dpkg -i kapacitor_${KAPACITOR_VERSION}-1_${ARCH}.deb &&     gpgconf --kill all &&     rm -f kapacitor_${KAPACITOR_VERSION}-1_${ARCH}.deb* # buildkit
# Wed, 16 Dec 2026 04:07:38 GMT
COPY kapacitor.conf /etc/kapacitor/kapacitor.conf # buildkit
# Wed, 16 Dec 2026 04:07:38 GMT
EXPOSE map[9092/tcp:{}]
# Wed, 16 Dec 2026 04:07:38 GMT
VOLUME [/var/lib/kapacitor]
# Wed, 16 Dec 2026 04:07:38 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 04:07:38 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 16 Dec 2026 04:07:38 GMT
CMD ["kapacitord"]
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa1b209c09818844fed1bb03d4b9e524d104a471d16fd82f0ba2a85998a72ceb`  
		Last Modified: Wed, 16 Dec 2026 02:26:33 GMT  
		Size: 7.0 MB (7007631 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:43f09c874075e234e1b7da15c4ec517646ce5596ea18c6cadc82f3ff0b627a54`  
		Last Modified: Wed, 16 Dec 2026 04:08:01 GMT  
		Size: 56.1 MB (56085419 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8b7908dd7d236f5377a4174a1bc0d8f1696e2a8bc86e437e09f2773905ae7ba2`  
		Last Modified: Wed, 16 Dec 2026 04:08:01 GMT  
		Size: 98.4 MB (98390201 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a3eb1a68911068bab914f238862323da157ddb3918ef03d1ba03eb956182307e`  
		Last Modified: Wed, 16 Dec 2026 04:07:58 GMT  
		Size: 227.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d94907c37c4319ae61495aa82fd43b1432d15e797a96dabc86be94558714f1df`  
		Last Modified: Wed, 16 Dec 2026 04:07:48 GMT  
		Size: 296.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kapacitor:1.8.9` - unknown; unknown

```console
$ docker pull kapacitor@sha256:59af49c16fbf855e7209833855412ee25a8a93f10886c324a48e9f786419a51f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.2 MB (4233372 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ec49bc6108cb1c0afb5f95e12753c25c8e9af475d772f93c7f8ec322862b04d0`

```dockerfile
```

-	Layers:
	-	`sha256:732b61f8510705f2ba7128ecf1de6403429544738ed010be7f49f8b1655b130d`  
		Last Modified: Wed, 16 Dec 2026 04:07:58 GMT  
		Size: 4.2 MB (4218245 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9ce970009c0e833c3f893ff95039e967ccdffeee571cbd11e3ccd9ae3804dc66`  
		Last Modified: Wed, 16 Dec 2026 04:07:58 GMT  
		Size: 15.1 KB (15127 bytes)  
		MIME: application/vnd.in-toto+json

## `kapacitor:1.8.9-alpine`

```console
$ docker pull kapacitor@sha256:9d406c186006c189dae4346071d5e59e9eb848950ce98c5a8e1ae789e2cc5b6c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `kapacitor:1.8.9-alpine` - linux; amd64

```console
$ docker pull kapacitor@sha256:7a478bc48340105e56bbfaf830c231e4b9c6a4895e38ba8ee2e4892d1229df2c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **112.9 MB (112935812 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5daa159d55c1606326e4b8c3bf48aac178dcaa2afb75014456b900f2f9de6423`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["kapacitord"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 19:17:03 GMT
RUN echo 'hosts: files dns' >> /etc/nsswitch.conf # buildkit
# Thu, 05 Nov 2026 19:17:03 GMT
RUN apk add --no-cache ca-certificates setpriv &&     update-ca-certificates # buildkit
# Thu, 05 Nov 2026 19:24:53 GMT
ENV KAPACITOR_VERSION=1.8.9
# Thu, 05 Nov 2026 19:24:53 GMT
RUN set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     apk add --no-cache --virtual .build-deps wget gnupg tar &&     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done &&     wget --no-verbose https://dl.influxdata.com/kapacitor/releases/kapacitor-${KAPACITOR_VERSION}_linux_amd64.tar.gz.asc &&     wget --no-verbose https://dl.influxdata.com/kapacitor/releases/kapacitor-${KAPACITOR_VERSION}_linux_amd64.tar.gz &&     gpg --batch --verify kapacitor-${KAPACITOR_VERSION}_linux_amd64.tar.gz.asc kapacitor-${KAPACITOR_VERSION}_linux_amd64.tar.gz &&     mkdir -p /usr/src &&     tar -C /usr/src -xzf kapacitor-${KAPACITOR_VERSION}_linux_amd64.tar.gz &&     cp -ar /usr/src/kapacitor-*/* / &&     gpgconf --kill all &&     rm -rf *.tar.gz* /usr/src /root/.gnupg &&     apk del .build-deps &&     addgroup -S kapacitor &&     adduser -S kapacitor -G kapacitor &&     mkdir -m 0750 -p /var/lib/kapacitor &&     chown kapacitor:kapacitor /var/lib/kapacitor # buildkit
# Thu, 05 Nov 2026 19:24:53 GMT
COPY kapacitor.conf /etc/kapacitor/kapacitor.conf # buildkit
# Thu, 05 Nov 2026 19:24:53 GMT
EXPOSE map[9092/tcp:{}]
# Thu, 05 Nov 2026 19:24:53 GMT
VOLUME [/var/lib/kapacitor]
# Thu, 05 Nov 2026 19:24:53 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Thu, 05 Nov 2026 19:24:53 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 05 Nov 2026 19:24:53 GMT
CMD ["kapacitord"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:26a283f45868feeae563b34b2046ad3956d7e0f7c1f00280d305e096fdf0258e`  
		Last Modified: Thu, 05 Nov 2026 19:17:21 GMT  
		Size: 280.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb4d511e6f26babe2884595be43c448bd606f436b013a8a0e485c3e6d3063aee`  
		Last Modified: Thu, 05 Nov 2026 19:17:21 GMT  
		Size: 293.8 KB (293835 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fa3dd009e1c1249e2ba89699e8d2439ed8814351a34ef9d91e75973dfa06fc41`  
		Last Modified: Thu, 05 Nov 2026 19:25:13 GMT  
		Size: 108.8 MB (108787500 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e7811d243468216e9baccff3a63221c4b993e89235aa2d238f1b34f9c1ca8420`  
		Last Modified: Thu, 05 Nov 2026 19:25:10 GMT  
		Size: 228.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e271b7d1a589410039d134c5e59efc9cf5da36e41470ffeac8bd9d078c25a422`  
		Last Modified: Thu, 05 Nov 2026 19:25:10 GMT  
		Size: 296.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kapacitor:1.8.9-alpine` - unknown; unknown

```console
$ docker pull kapacitor@sha256:4ff1824ba1123b5cd70ba54a48d247f4458365a319e4b5e8526dd47999c60920
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **413.4 KB (413394 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4e9ad256bd1bf55763501b52b730d01d43bdf23aaf135d44436f7b10fc5b2b64`

```dockerfile
```

-	Layers:
	-	`sha256:d92201a99488c16b777d10fa87a13f6399b51f4f9b181a4a0c4a5213a7748a84`  
		Last Modified: Thu, 05 Nov 2026 19:25:10 GMT  
		Size: 397.8 KB (397750 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5f956bacb8c859de72ae8235e7da8ca80f3c0038ac61cdea906cec6cf6c9f904`  
		Last Modified: Thu, 05 Nov 2026 19:25:10 GMT  
		Size: 15.6 KB (15644 bytes)  
		MIME: application/vnd.in-toto+json

## `kapacitor:alpine`

```console
$ docker pull kapacitor@sha256:9d406c186006c189dae4346071d5e59e9eb848950ce98c5a8e1ae789e2cc5b6c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `kapacitor:alpine` - linux; amd64

```console
$ docker pull kapacitor@sha256:7a478bc48340105e56bbfaf830c231e4b9c6a4895e38ba8ee2e4892d1229df2c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **112.9 MB (112935812 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5daa159d55c1606326e4b8c3bf48aac178dcaa2afb75014456b900f2f9de6423`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["kapacitord"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 19:17:03 GMT
RUN echo 'hosts: files dns' >> /etc/nsswitch.conf # buildkit
# Thu, 05 Nov 2026 19:17:03 GMT
RUN apk add --no-cache ca-certificates setpriv &&     update-ca-certificates # buildkit
# Thu, 05 Nov 2026 19:24:53 GMT
ENV KAPACITOR_VERSION=1.8.9
# Thu, 05 Nov 2026 19:24:53 GMT
RUN set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     apk add --no-cache --virtual .build-deps wget gnupg tar &&     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done &&     wget --no-verbose https://dl.influxdata.com/kapacitor/releases/kapacitor-${KAPACITOR_VERSION}_linux_amd64.tar.gz.asc &&     wget --no-verbose https://dl.influxdata.com/kapacitor/releases/kapacitor-${KAPACITOR_VERSION}_linux_amd64.tar.gz &&     gpg --batch --verify kapacitor-${KAPACITOR_VERSION}_linux_amd64.tar.gz.asc kapacitor-${KAPACITOR_VERSION}_linux_amd64.tar.gz &&     mkdir -p /usr/src &&     tar -C /usr/src -xzf kapacitor-${KAPACITOR_VERSION}_linux_amd64.tar.gz &&     cp -ar /usr/src/kapacitor-*/* / &&     gpgconf --kill all &&     rm -rf *.tar.gz* /usr/src /root/.gnupg &&     apk del .build-deps &&     addgroup -S kapacitor &&     adduser -S kapacitor -G kapacitor &&     mkdir -m 0750 -p /var/lib/kapacitor &&     chown kapacitor:kapacitor /var/lib/kapacitor # buildkit
# Thu, 05 Nov 2026 19:24:53 GMT
COPY kapacitor.conf /etc/kapacitor/kapacitor.conf # buildkit
# Thu, 05 Nov 2026 19:24:53 GMT
EXPOSE map[9092/tcp:{}]
# Thu, 05 Nov 2026 19:24:53 GMT
VOLUME [/var/lib/kapacitor]
# Thu, 05 Nov 2026 19:24:53 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Thu, 05 Nov 2026 19:24:53 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 05 Nov 2026 19:24:53 GMT
CMD ["kapacitord"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:26a283f45868feeae563b34b2046ad3956d7e0f7c1f00280d305e096fdf0258e`  
		Last Modified: Thu, 05 Nov 2026 19:17:21 GMT  
		Size: 280.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb4d511e6f26babe2884595be43c448bd606f436b013a8a0e485c3e6d3063aee`  
		Last Modified: Thu, 05 Nov 2026 19:17:21 GMT  
		Size: 293.8 KB (293835 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fa3dd009e1c1249e2ba89699e8d2439ed8814351a34ef9d91e75973dfa06fc41`  
		Last Modified: Thu, 05 Nov 2026 19:25:13 GMT  
		Size: 108.8 MB (108787500 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e7811d243468216e9baccff3a63221c4b993e89235aa2d238f1b34f9c1ca8420`  
		Last Modified: Thu, 05 Nov 2026 19:25:10 GMT  
		Size: 228.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e271b7d1a589410039d134c5e59efc9cf5da36e41470ffeac8bd9d078c25a422`  
		Last Modified: Thu, 05 Nov 2026 19:25:10 GMT  
		Size: 296.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kapacitor:alpine` - unknown; unknown

```console
$ docker pull kapacitor@sha256:4ff1824ba1123b5cd70ba54a48d247f4458365a319e4b5e8526dd47999c60920
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **413.4 KB (413394 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4e9ad256bd1bf55763501b52b730d01d43bdf23aaf135d44436f7b10fc5b2b64`

```dockerfile
```

-	Layers:
	-	`sha256:d92201a99488c16b777d10fa87a13f6399b51f4f9b181a4a0c4a5213a7748a84`  
		Last Modified: Thu, 05 Nov 2026 19:25:10 GMT  
		Size: 397.8 KB (397750 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5f956bacb8c859de72ae8235e7da8ca80f3c0038ac61cdea906cec6cf6c9f904`  
		Last Modified: Thu, 05 Nov 2026 19:25:10 GMT  
		Size: 15.6 KB (15644 bytes)  
		MIME: application/vnd.in-toto+json

## `kapacitor:latest`

```console
$ docker pull kapacitor@sha256:e89a4057b0b8ced3f15ed404f6ee38536a15abe03844dd7e0c570814436f9c9a
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `kapacitor:latest` - linux; amd64

```console
$ docker pull kapacitor@sha256:c8c04c16ef594f396a2e5bc54d94b020eec89f5568fda86815ad5a87ac14343a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **199.3 MB (199263824 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f3a43b6d090170dcf5a75a3926e4402d0a6f17b698313b1b043f43437278e958`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["kapacitord"]`

```dockerfile
# Mon, 14 Dec 2026 20:14:08 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:14:08 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:14:08 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:14:13 GMT
ADD file:ce53e00103d03b64ec318929664474576ed41d42faedfc5e39176cabf8dedb07 in / 
# Mon, 14 Dec 2026 20:14:13 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:25:31 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		wget 		tzdata 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:37:47 GMT
RUN DEBIAN_FRONTEND=noninteractive apt-get update &&     DEBIAN_FRONTEND=noninteractive apt-get install -y bash-completion &&     awk 'f{if(sub(/^#/,"",$0)==0){f=0}};/^# enable bash completion/{f=1};{print;}' /etc/bash.bashrc > /etc/bash.bashrc.new &&     mv /etc/bash.bashrc.new /etc/bash.bashrc # buildkit
# Wed, 16 Dec 2026 03:37:55 GMT
ENV KAPACITOR_VERSION=1.8.9
# Wed, 16 Dec 2026 03:37:55 GMT
RUN set -eux &&     ARCH= && dpkgArch="$(dpkg --print-architecture)" &&     case "${dpkgArch##*-}" in         amd64) ARCH='amd64';;         arm64) ARCH='arm64';;         *)     echo "Unsupported architecture: ${dpkgArch}"; exit 1;;     esac &&     wget --no-verbose https://dl.influxdata.com/kapacitor/releases/kapacitor_${KAPACITOR_VERSION}-1_${ARCH}.deb.asc &&     wget --no-verbose https://dl.influxdata.com/kapacitor/releases/kapacitor_${KAPACITOR_VERSION}-1_${ARCH}.deb &&     export GNUPGHOME="$(mktemp -d)" &&     echo "disable-ipv6" >> $GNUPGHOME/dirmngr.conf &&     gpg --batch --keyserver hkp://keyserver.ubuntu.com --recv-keys 24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify kapacitor_${KAPACITOR_VERSION}-1_${ARCH}.deb.asc kapacitor_${KAPACITOR_VERSION}-1_${ARCH}.deb &&     rm -rf "$GNUPGHOME" &&     dpkg -i kapacitor_${KAPACITOR_VERSION}-1_${ARCH}.deb &&     gpgconf --kill all &&     rm -f kapacitor_${KAPACITOR_VERSION}-1_${ARCH}.deb* # buildkit
# Wed, 16 Dec 2026 03:37:55 GMT
COPY kapacitor.conf /etc/kapacitor/kapacitor.conf # buildkit
# Wed, 16 Dec 2026 03:37:55 GMT
EXPOSE map[9092/tcp:{}]
# Wed, 16 Dec 2026 03:37:55 GMT
VOLUME [/var/lib/kapacitor]
# Wed, 16 Dec 2026 03:37:55 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 03:37:55 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 16 Dec 2026 03:37:55 GMT
CMD ["kapacitord"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d8d993b842210e98a809dcdd0407dd60267560e060849e737c1d6737254128c`  
		Last Modified: Wed, 16 Dec 2026 02:25:38 GMT  
		Size: 7.0 MB (7049704 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:29a59badce7b64c5cdcb6c2065a48bfdebc4f1e7178976fc14b23bae616ea851`  
		Last Modified: Wed, 16 Dec 2026 03:38:18 GMT  
		Size: 56.5 MB (56526563 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f79c310ab5ae42eebd03c9af400aa0f0eaf6ee34516ad411cda6d4c45c1fd904`  
		Last Modified: Wed, 16 Dec 2026 03:38:19 GMT  
		Size: 105.8 MB (105809828 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99d8554f68c844775cd11c7540e0d6527f3470ddad3e09f6f0e68e9bec3f7693`  
		Last Modified: Wed, 16 Dec 2026 03:38:15 GMT  
		Size: 226.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f68cc1221af3bae0fb4cf260de2ab4965646520b8234e470c9e9b64892ec67c6`  
		Last Modified: Wed, 16 Dec 2026 03:38:15 GMT  
		Size: 295.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kapacitor:latest` - unknown; unknown

```console
$ docker pull kapacitor@sha256:0ea3044f624e0063aa45162878f56d1e8e3b5ad0c4070a28b4236f165fa50e2b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.2 MB (4237028 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1b45d8d5587445aac3199408ea16205e9d06cb9c50d164299f27ac16ba5f9f1f`

```dockerfile
```

-	Layers:
	-	`sha256:ca612708aba9ea0302863cc60171a2cc0300947c763459c417fda8859f602ecc`  
		Last Modified: Wed, 16 Dec 2026 03:38:15 GMT  
		Size: 4.2 MB (4222006 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9fe84b0764c1a2fb2ccaeee1d9a39998173026c5f6b04e2b3273d64c4c320ce3`  
		Last Modified: Wed, 16 Dec 2026 03:38:15 GMT  
		Size: 15.0 KB (15022 bytes)  
		MIME: application/vnd.in-toto+json

### `kapacitor:latest` - linux; arm64 variant v8

```console
$ docker pull kapacitor@sha256:5395052b7bf55c1e970cd30b1413ce8e128ba3314876bda4c4eaa1f4d5205318
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **189.3 MB (189294141 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e62192ccdc7aa2819d7bc120c8aa6112d839d96d8d17ef5396c734775097bf64`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["kapacitord"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:56 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:56 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:56 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:59 GMT
ADD file:99e6c8f4e8aecfe6da8f9637b2dae462ccb9c9596be91df01e01805e76a7057f in / 
# Mon, 14 Dec 2026 20:15:59 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:26:25 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		wget 		tzdata 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 04:07:32 GMT
RUN DEBIAN_FRONTEND=noninteractive apt-get update &&     DEBIAN_FRONTEND=noninteractive apt-get install -y bash-completion &&     awk 'f{if(sub(/^#/,"",$0)==0){f=0}};/^# enable bash completion/{f=1};{print;}' /etc/bash.bashrc > /etc/bash.bashrc.new &&     mv /etc/bash.bashrc.new /etc/bash.bashrc # buildkit
# Wed, 16 Dec 2026 04:07:38 GMT
ENV KAPACITOR_VERSION=1.8.9
# Wed, 16 Dec 2026 04:07:38 GMT
RUN set -eux &&     ARCH= && dpkgArch="$(dpkg --print-architecture)" &&     case "${dpkgArch##*-}" in         amd64) ARCH='amd64';;         arm64) ARCH='arm64';;         *)     echo "Unsupported architecture: ${dpkgArch}"; exit 1;;     esac &&     wget --no-verbose https://dl.influxdata.com/kapacitor/releases/kapacitor_${KAPACITOR_VERSION}-1_${ARCH}.deb.asc &&     wget --no-verbose https://dl.influxdata.com/kapacitor/releases/kapacitor_${KAPACITOR_VERSION}-1_${ARCH}.deb &&     export GNUPGHOME="$(mktemp -d)" &&     echo "disable-ipv6" >> $GNUPGHOME/dirmngr.conf &&     gpg --batch --keyserver hkp://keyserver.ubuntu.com --recv-keys 24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify kapacitor_${KAPACITOR_VERSION}-1_${ARCH}.deb.asc kapacitor_${KAPACITOR_VERSION}-1_${ARCH}.deb &&     rm -rf "$GNUPGHOME" &&     dpkg -i kapacitor_${KAPACITOR_VERSION}-1_${ARCH}.deb &&     gpgconf --kill all &&     rm -f kapacitor_${KAPACITOR_VERSION}-1_${ARCH}.deb* # buildkit
# Wed, 16 Dec 2026 04:07:38 GMT
COPY kapacitor.conf /etc/kapacitor/kapacitor.conf # buildkit
# Wed, 16 Dec 2026 04:07:38 GMT
EXPOSE map[9092/tcp:{}]
# Wed, 16 Dec 2026 04:07:38 GMT
VOLUME [/var/lib/kapacitor]
# Wed, 16 Dec 2026 04:07:38 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 04:07:38 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 16 Dec 2026 04:07:38 GMT
CMD ["kapacitord"]
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa1b209c09818844fed1bb03d4b9e524d104a471d16fd82f0ba2a85998a72ceb`  
		Last Modified: Wed, 16 Dec 2026 02:26:33 GMT  
		Size: 7.0 MB (7007631 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:43f09c874075e234e1b7da15c4ec517646ce5596ea18c6cadc82f3ff0b627a54`  
		Last Modified: Wed, 16 Dec 2026 04:08:01 GMT  
		Size: 56.1 MB (56085419 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8b7908dd7d236f5377a4174a1bc0d8f1696e2a8bc86e437e09f2773905ae7ba2`  
		Last Modified: Wed, 16 Dec 2026 04:08:01 GMT  
		Size: 98.4 MB (98390201 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a3eb1a68911068bab914f238862323da157ddb3918ef03d1ba03eb956182307e`  
		Last Modified: Wed, 16 Dec 2026 04:07:58 GMT  
		Size: 227.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d94907c37c4319ae61495aa82fd43b1432d15e797a96dabc86be94558714f1df`  
		Last Modified: Wed, 16 Dec 2026 04:07:48 GMT  
		Size: 296.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kapacitor:latest` - unknown; unknown

```console
$ docker pull kapacitor@sha256:59af49c16fbf855e7209833855412ee25a8a93f10886c324a48e9f786419a51f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.2 MB (4233372 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ec49bc6108cb1c0afb5f95e12753c25c8e9af475d772f93c7f8ec322862b04d0`

```dockerfile
```

-	Layers:
	-	`sha256:732b61f8510705f2ba7128ecf1de6403429544738ed010be7f49f8b1655b130d`  
		Last Modified: Wed, 16 Dec 2026 04:07:58 GMT  
		Size: 4.2 MB (4218245 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9ce970009c0e833c3f893ff95039e967ccdffeee571cbd11e3ccd9ae3804dc66`  
		Last Modified: Wed, 16 Dec 2026 04:07:58 GMT  
		Size: 15.1 KB (15127 bytes)  
		MIME: application/vnd.in-toto+json
