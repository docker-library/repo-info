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
