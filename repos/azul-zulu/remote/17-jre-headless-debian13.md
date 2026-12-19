## `azul-zulu:17-jre-headless-debian13`

```console
$ docker pull azul-zulu@sha256:119ee9e2f32266fa769990912c7cc9bbb9bb479b74493614459c873bfd30d3ee
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `azul-zulu:17-jre-headless-debian13` - linux; amd64

```console
$ docker pull azul-zulu@sha256:2a67ff1345399951b599bcd4120f755563c1b30084c1bd22ca9274ee197880fd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **99.1 MB (99100074 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:516bf94dc7dd9c220a7d96ebee734f652100fdbe15c11cd33114770a5e39648e`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:38:18 GMT
ARG REPO_HOST=repos.azul.com
# Sat, 19 Dec 2026 02:38:18 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:38:18 GMT
# ARGS: REPO_HOST=repos.azul.com
RUN set -eux &&     apt-get update &&     apt-get install -y --no-install-recommends gnupg ca-certificates curl &&     GNUPGHOME="$(mktemp -d)" &&     export GNUPGHOME &&     curl -fsSL https://repos.azul.com/azul-repo.key | gpg --batch --import &&     gpg --batch --export --armor '27BC 0C8C B3D8 1623 F59B  DADC B199 8361 219B D9C9' > /usr/share/keyrings/azul.pgp.asc &&     gpgconf --kill all &&     rm -rf "$GNUPGHOME" &&     echo "deb [signed-by=/usr/share/keyrings/azul.pgp.asc] https://$REPO_HOST/zulu/deb stable main" | tee /etc/apt/sources.list.d/zulu.list &&     printf 'Package: zulu17-*\nPin: version 17.0.21.1-1\nPin-Priority: 1001\n' > /etc/apt/preferences &&     apt-get update &&     apt-get -y --no-install-recommends install zulu17-jre-headless &&     apt-get -y purge --auto-remove gnupg curl &&     apt-get dist-clean &&     java -version # buildkit
# Sat, 19 Dec 2026 02:38:18 GMT
ENV JAVA_HOME=/usr/lib/jvm/zulu17
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a5c88e1e75e8bb80ddeebf0275450e11cff157e1cd033d8615c7db4c4f4e835`  
		Last Modified: Sat, 19 Dec 2026 02:38:29 GMT  
		Size: 69.2 MB (69170259 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `azul-zulu:17-jre-headless-debian13` - unknown; unknown

```console
$ docker pull azul-zulu@sha256:b613f5d8740fefba189793a02b6649a03a3ef27d6a7ecd3bf5de837afa3e06c6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.3 KB (9311 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a3091fd61d28514187acf26f0e5d81a7d30f9dfead21d34a7228965408009fe2`

```dockerfile
```

-	Layers:
	-	`sha256:1e48eaaa15f3fcaf0c05aa5f948842307d079da77b81a4d1f5aff930d19a3ff0`  
		Last Modified: Sat, 19 Dec 2026 02:38:27 GMT  
		Size: 9.3 KB (9311 bytes)  
		MIME: application/vnd.in-toto+json

### `azul-zulu:17-jre-headless-debian13` - linux; arm64 variant v8

```console
$ docker pull azul-zulu@sha256:9ab32caee5c9cf528dbc00e53f9af69f40676bb7b753c2e1bfae9ce5071e90ce
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **99.5 MB (99530133 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a04e23ac1c7549e8a76f0632ff2f687be088c52b4d5ea28e6cade17c749b6c27`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:42:57 GMT
ARG REPO_HOST=repos.azul.com
# Sat, 19 Dec 2026 02:42:57 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:42:57 GMT
# ARGS: REPO_HOST=repos.azul.com
RUN set -eux &&     apt-get update &&     apt-get install -y --no-install-recommends gnupg ca-certificates curl &&     GNUPGHOME="$(mktemp -d)" &&     export GNUPGHOME &&     curl -fsSL https://repos.azul.com/azul-repo.key | gpg --batch --import &&     gpg --batch --export --armor '27BC 0C8C B3D8 1623 F59B  DADC B199 8361 219B D9C9' > /usr/share/keyrings/azul.pgp.asc &&     gpgconf --kill all &&     rm -rf "$GNUPGHOME" &&     echo "deb [signed-by=/usr/share/keyrings/azul.pgp.asc] https://$REPO_HOST/zulu/deb stable main" | tee /etc/apt/sources.list.d/zulu.list &&     printf 'Package: zulu17-*\nPin: version 17.0.21.1-1\nPin-Priority: 1001\n' > /etc/apt/preferences &&     apt-get update &&     apt-get -y --no-install-recommends install zulu17-jre-headless &&     apt-get -y purge --auto-remove gnupg curl &&     apt-get dist-clean &&     java -version # buildkit
# Sat, 19 Dec 2026 02:42:57 GMT
ENV JAVA_HOME=/usr/lib/jvm/zulu17
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cf70f198561241bdc6599a3db85dd00d1798342e465e2110fc37554eb632eefd`  
		Last Modified: Sat, 19 Dec 2026 02:43:11 GMT  
		Size: 69.2 MB (69245842 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `azul-zulu:17-jre-headless-debian13` - unknown; unknown

```console
$ docker pull azul-zulu@sha256:6db895d9894a392e8b4a23dd08431933aa18d424f1c8ea5be71eb419374f97e9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.4 KB (9415 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c4a75a28a925b4111bc27b15747120f96472b6d92aafb59edd452fe5e592c0b2`

```dockerfile
```

-	Layers:
	-	`sha256:96dfcd3c4cc33fff04b9d3b7e69f47434512f1e2c5b1afb4d8b0c7490fe19c02`  
		Last Modified: Sat, 19 Dec 2026 02:43:07 GMT  
		Size: 9.4 KB (9415 bytes)  
		MIME: application/vnd.in-toto+json
