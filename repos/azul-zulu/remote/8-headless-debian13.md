## `azul-zulu:8-headless-debian13`

```console
$ docker pull azul-zulu@sha256:570cce6397826da7583b626c49b73a40f2ac3dd44c8ed8c4e20b49accfae5448
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `azul-zulu:8-headless-debian13` - linux; amd64

```console
$ docker pull azul-zulu@sha256:0ae0f8a60b4ec04d4754c7788350f1db9a35579538eee2a2009746291427a1b7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **88.5 MB (88544312 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b1ed5f3a6fa4c6c8fe2a5b800b3447df940bb92c9cc084d7a86c92515bc72bcc`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:36:08 GMT
ARG REPO_HOST=repos.azul.com
# Sat, 19 Dec 2026 02:36:08 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:36:08 GMT
# ARGS: REPO_HOST=repos.azul.com
RUN set -eux &&     apt-get update &&     apt-get install -y --no-install-recommends gnupg ca-certificates curl &&     GNUPGHOME="$(mktemp -d)" &&     export GNUPGHOME &&     curl -fsSL https://repos.azul.com/azul-repo.key | gpg --batch --import &&     gpg --batch --export --armor '27BC 0C8C B3D8 1623 F59B  DADC B199 8361 219B D9C9' > /usr/share/keyrings/azul.pgp.asc &&     gpgconf --kill all &&     rm -rf "$GNUPGHOME" &&     echo "deb [signed-by=/usr/share/keyrings/azul.pgp.asc] https://$REPO_HOST/zulu/deb stable main" | tee /etc/apt/sources.list.d/zulu.list &&     printf 'Package: zulu8-*\nPin: version 8.0.514-1\nPin-Priority: 1001\n' > /etc/apt/preferences &&     apt-get update &&     apt-get -y --no-install-recommends install zulu8-jdk-headless &&     apt-get -y purge --auto-remove gnupg curl &&     apt-get dist-clean &&     java -version # buildkit
# Sat, 19 Dec 2026 02:36:08 GMT
ENV JAVA_HOME=/usr/lib/jvm/zulu8
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:03c9296c39afa9682a8a8fce89795a1f5f0b21e62cdd52e7f4799e2a9d3ef57e`  
		Last Modified: Sat, 19 Dec 2026 02:36:17 GMT  
		Size: 58.6 MB (58614497 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `azul-zulu:8-headless-debian13` - unknown; unknown

```console
$ docker pull azul-zulu@sha256:c8f77159d6d7abd75cae042a61af8511b4ff9693cee8ba768344b326d9ae6918
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.3 KB (9261 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a8ea54163ed62f1e47db31eef071a3000227c123475be235336b764581faba98`

```dockerfile
```

-	Layers:
	-	`sha256:467c9404c2ba5135f7f284367f31f8d369f6b7a4726fb3668aca18ee43e81a9e`  
		Last Modified: Sat, 19 Dec 2026 02:36:15 GMT  
		Size: 9.3 KB (9261 bytes)  
		MIME: application/vnd.in-toto+json

### `azul-zulu:8-headless-debian13` - linux; arm64 variant v8

```console
$ docker pull azul-zulu@sha256:082340761ead4565d7939709a378690fe425f60b72921cbda11fb7cf406ccc40
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **89.2 MB (89214709 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9283b47be42abfc9a4577a9356fdfcfe14d9a320135f03c9aeaf900a3b3444c2`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:40:20 GMT
ARG REPO_HOST=repos.azul.com
# Sat, 19 Dec 2026 02:40:20 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:40:20 GMT
# ARGS: REPO_HOST=repos.azul.com
RUN set -eux &&     apt-get update &&     apt-get install -y --no-install-recommends gnupg ca-certificates curl &&     GNUPGHOME="$(mktemp -d)" &&     export GNUPGHOME &&     curl -fsSL https://repos.azul.com/azul-repo.key | gpg --batch --import &&     gpg --batch --export --armor '27BC 0C8C B3D8 1623 F59B  DADC B199 8361 219B D9C9' > /usr/share/keyrings/azul.pgp.asc &&     gpgconf --kill all &&     rm -rf "$GNUPGHOME" &&     echo "deb [signed-by=/usr/share/keyrings/azul.pgp.asc] https://$REPO_HOST/zulu/deb stable main" | tee /etc/apt/sources.list.d/zulu.list &&     printf 'Package: zulu8-*\nPin: version 8.0.514-1\nPin-Priority: 1001\n' > /etc/apt/preferences &&     apt-get update &&     apt-get -y --no-install-recommends install zulu8-jdk-headless &&     apt-get -y purge --auto-remove gnupg curl &&     apt-get dist-clean &&     java -version # buildkit
# Sat, 19 Dec 2026 02:40:20 GMT
ENV JAVA_HOME=/usr/lib/jvm/zulu8
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f36051e225b6945f2711c8b0634223f5f862ec55a48a7eee3b0cca3a34d2b094`  
		Last Modified: Sat, 19 Dec 2026 02:40:30 GMT  
		Size: 58.9 MB (58930418 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `azul-zulu:8-headless-debian13` - unknown; unknown

```console
$ docker pull azul-zulu@sha256:ad5d6fa41e953272f93d299a8c6b2a7485a0480effb1e728e2078e1f3351ec36
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.4 KB (9364 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e27a235fb1b1b647f0e28562421d9a3d6c763e1c03202cefa186ea97e8bcdbe5`

```dockerfile
```

-	Layers:
	-	`sha256:e86ee5285a8e3b4486d81224286e0d0959bf181bb537964b3cdccc043ff03625`  
		Last Modified: Sat, 19 Dec 2026 02:40:28 GMT  
		Size: 9.4 KB (9364 bytes)  
		MIME: application/vnd.in-toto+json
