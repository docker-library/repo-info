## `azul-zulu:26-jre-headless-debian13`

```console
$ docker pull azul-zulu@sha256:ffb9c0a7aef554bca4ebd8ec321f83687b0a60df73ad32a21601f1e9c7d2ccfe
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `azul-zulu:26-jre-headless-debian13` - linux; amd64

```console
$ docker pull azul-zulu@sha256:88e76f866fc9e49524d2aefd65e32a44f4c87c5ab20d46201810d635c074c42d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **120.1 MB (120058653 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1dc3084430efe38b4aea00464235b031514343d16b471dbf995a3b40046e4239`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:40:17 GMT
ARG REPO_HOST=repos.azul.com
# Sat, 19 Dec 2026 02:40:17 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:40:17 GMT
# ARGS: REPO_HOST=repos.azul.com
RUN set -eux &&     apt-get update &&     apt-get install -y --no-install-recommends gnupg ca-certificates curl &&     GNUPGHOME="$(mktemp -d)" &&     export GNUPGHOME &&     curl -fsSL https://repos.azul.com/azul-repo.key | gpg --batch --import &&     gpg --batch --export --armor '27BC 0C8C B3D8 1623 F59B  DADC B199 8361 219B D9C9' > /usr/share/keyrings/azul.pgp.asc &&     gpgconf --kill all &&     rm -rf "$GNUPGHOME" &&     echo "deb [signed-by=/usr/share/keyrings/azul.pgp.asc] https://$REPO_HOST/zulu/deb stable main" | tee /etc/apt/sources.list.d/zulu.list &&     printf 'Package: zulu26-*\nPin: version 26.0.2.1-1\nPin-Priority: 1001\n' > /etc/apt/preferences &&     apt-get update &&     apt-get -y --no-install-recommends install zulu26-jre-headless &&     apt-get -y purge --auto-remove gnupg curl &&     apt-get dist-clean &&     java -version # buildkit
# Sat, 19 Dec 2026 02:40:17 GMT
ENV JAVA_HOME=/usr/lib/jvm/zulu26
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2dca53accdae1bc0528fb8b00dda5ecf3b3ecb490b907f2c5cf352a91a7a442c`  
		Last Modified: Sat, 19 Dec 2026 02:40:31 GMT  
		Size: 90.1 MB (90128838 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `azul-zulu:26-jre-headless-debian13` - unknown; unknown

```console
$ docker pull azul-zulu@sha256:068ec146b82f47b89365f2d3e4a1852ece8b568e2f983d0befedea6283f48a45
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.3 KB (9308 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e8a85b7571eafbb7b46a5e9404b1ccfbc755dfc565a1e38cf062162c7293721c`

```dockerfile
```

-	Layers:
	-	`sha256:a9fd79ba6d6dd3b42b18ec11f9e7e191b1cd8eb7ede17185b16b1f41cab1bdde`  
		Last Modified: Sat, 19 Dec 2026 02:40:29 GMT  
		Size: 9.3 KB (9308 bytes)  
		MIME: application/vnd.in-toto+json

### `azul-zulu:26-jre-headless-debian13` - linux; arm64 variant v8

```console
$ docker pull azul-zulu@sha256:69b97c091ea47bb38718f96c6b68735a9b270c499e50ca3c2433ad5ae2305b05
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **120.4 MB (120353403 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:180c9ff81498732cb6b8edb616300f8cfdc604ee49c7386d422dd1be58ce3f71`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:44:29 GMT
ARG REPO_HOST=repos.azul.com
# Sat, 19 Dec 2026 02:44:29 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:44:29 GMT
# ARGS: REPO_HOST=repos.azul.com
RUN set -eux &&     apt-get update &&     apt-get install -y --no-install-recommends gnupg ca-certificates curl &&     GNUPGHOME="$(mktemp -d)" &&     export GNUPGHOME &&     curl -fsSL https://repos.azul.com/azul-repo.key | gpg --batch --import &&     gpg --batch --export --armor '27BC 0C8C B3D8 1623 F59B  DADC B199 8361 219B D9C9' > /usr/share/keyrings/azul.pgp.asc &&     gpgconf --kill all &&     rm -rf "$GNUPGHOME" &&     echo "deb [signed-by=/usr/share/keyrings/azul.pgp.asc] https://$REPO_HOST/zulu/deb stable main" | tee /etc/apt/sources.list.d/zulu.list &&     printf 'Package: zulu26-*\nPin: version 26.0.2.1-1\nPin-Priority: 1001\n' > /etc/apt/preferences &&     apt-get update &&     apt-get -y --no-install-recommends install zulu26-jre-headless &&     apt-get -y purge --auto-remove gnupg curl &&     apt-get dist-clean &&     java -version # buildkit
# Sat, 19 Dec 2026 02:44:29 GMT
ENV JAVA_HOME=/usr/lib/jvm/zulu26
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a057d97bf0861973e134b72cb855aaacb7631a69bc0bb8547779e99ac9cf387d`  
		Last Modified: Sat, 19 Dec 2026 02:44:43 GMT  
		Size: 90.1 MB (90069112 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `azul-zulu:26-jre-headless-debian13` - unknown; unknown

```console
$ docker pull azul-zulu@sha256:018bf3af15f29d0804e9fa8d9402caa9243d0cd1dd6b2edb7b708450606c66f2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.4 KB (9412 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b6010992d4b5d40182b6875797f493b4fc494206bec5a7c745b6e659e49d6a8b`

```dockerfile
```

-	Layers:
	-	`sha256:d81774006bb6e35e58a04da8d7a0b2d7339cf40741d258fec8ca072d06026044`  
		Last Modified: Sat, 19 Dec 2026 02:44:41 GMT  
		Size: 9.4 KB (9412 bytes)  
		MIME: application/vnd.in-toto+json
