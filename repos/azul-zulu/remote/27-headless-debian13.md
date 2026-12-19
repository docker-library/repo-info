## `azul-zulu:27-headless-debian13`

```console
$ docker pull azul-zulu@sha256:8426576e161508c79198bea83cf2037d9a8e51d2f3a85efd59d4b10bae227b5c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `azul-zulu:27-headless-debian13` - linux; amd64

```console
$ docker pull azul-zulu@sha256:2cc3a3bebdf970840edc5e66919c5a43b0f529e3de4b776454cc55d3cb0c55d3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **213.3 MB (213310401 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:954a5d1f3c1e4954efdbc4d5fd97025ec1ae017ba40d67561ae247330ebc7759`
-	Default Command: `["jshell"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:40:31 GMT
ARG REPO_HOST=repos.azul.com
# Sat, 19 Dec 2026 02:40:31 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:40:31 GMT
# ARGS: REPO_HOST=repos.azul.com
RUN set -eux &&     apt-get update &&     apt-get install -y --no-install-recommends gnupg ca-certificates curl &&     GNUPGHOME="$(mktemp -d)" &&     export GNUPGHOME &&     curl -fsSL https://repos.azul.com/azul-repo.key | gpg --batch --import &&     gpg --batch --export --armor '27BC 0C8C B3D8 1623 F59B  DADC B199 8361 219B D9C9' > /usr/share/keyrings/azul.pgp.asc &&     gpgconf --kill all &&     rm -rf "$GNUPGHOME" &&     echo "deb [signed-by=/usr/share/keyrings/azul.pgp.asc] https://$REPO_HOST/zulu/deb stable main" | tee /etc/apt/sources.list.d/zulu.list &&     printf 'Package: zulu27-*\nPin: version 27.0.1.1-1\nPin-Priority: 1001\n' > /etc/apt/preferences &&     apt-get update &&     apt-get -y --no-install-recommends install zulu27-jdk-headless &&     apt-get -y purge --auto-remove gnupg curl &&     apt-get dist-clean &&     java -version # buildkit
# Sat, 19 Dec 2026 02:40:31 GMT
ENV JAVA_HOME=/usr/lib/jvm/zulu27
# Sat, 19 Dec 2026 02:40:31 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c89b3e7b051a10e84077599874029277e27d2c56a272f9f11247774274b65b6`  
		Last Modified: Sat, 19 Dec 2026 02:40:48 GMT  
		Size: 183.4 MB (183380586 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `azul-zulu:27-headless-debian13` - unknown; unknown

```console
$ docker pull azul-zulu@sha256:eaeb3c04a7f243360b018e2704d1ced589b2b5b8793c21636dd2b46dc1fb6fdc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.3 KB (9300 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3ed0c065066eb6cf3ed975df708f017162140e44781a4a3bdaabdb9f95db59b1`

```dockerfile
```

-	Layers:
	-	`sha256:f698c34a449d637cf1b73cda8181f7bd645304ee63421a0008152a2210bb8288`  
		Last Modified: Sat, 19 Dec 2026 02:40:45 GMT  
		Size: 9.3 KB (9300 bytes)  
		MIME: application/vnd.in-toto+json

### `azul-zulu:27-headless-debian13` - linux; arm64 variant v8

```console
$ docker pull azul-zulu@sha256:9cad938a37fea38012a87cdfbd688ca4d68323b685b6b88befd11b971609bfcb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **213.4 MB (213356135 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b44a147517772fc5deac834d5fc732a8ca6ac31d686c069af2e340d8c06bc42b`
-	Default Command: `["jshell"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:44:53 GMT
ARG REPO_HOST=repos.azul.com
# Sat, 19 Dec 2026 02:44:53 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:44:53 GMT
# ARGS: REPO_HOST=repos.azul.com
RUN set -eux &&     apt-get update &&     apt-get install -y --no-install-recommends gnupg ca-certificates curl &&     GNUPGHOME="$(mktemp -d)" &&     export GNUPGHOME &&     curl -fsSL https://repos.azul.com/azul-repo.key | gpg --batch --import &&     gpg --batch --export --armor '27BC 0C8C B3D8 1623 F59B  DADC B199 8361 219B D9C9' > /usr/share/keyrings/azul.pgp.asc &&     gpgconf --kill all &&     rm -rf "$GNUPGHOME" &&     echo "deb [signed-by=/usr/share/keyrings/azul.pgp.asc] https://$REPO_HOST/zulu/deb stable main" | tee /etc/apt/sources.list.d/zulu.list &&     printf 'Package: zulu27-*\nPin: version 27.0.1.1-1\nPin-Priority: 1001\n' > /etc/apt/preferences &&     apt-get update &&     apt-get -y --no-install-recommends install zulu27-jdk-headless &&     apt-get -y purge --auto-remove gnupg curl &&     apt-get dist-clean &&     java -version # buildkit
# Sat, 19 Dec 2026 02:44:53 GMT
ENV JAVA_HOME=/usr/lib/jvm/zulu27
# Sat, 19 Dec 2026 02:44:53 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:54471b74924814f8f174e0b102ad3af9e5a9cc955093975376b408066a1ab2bd`  
		Last Modified: Sat, 19 Dec 2026 02:45:14 GMT  
		Size: 183.1 MB (183071844 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `azul-zulu:27-headless-debian13` - unknown; unknown

```console
$ docker pull azul-zulu@sha256:2ff893c4c994108d35852e93bf23a37d77b52e0a0e87dcab10d1cb83ef4872b3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.4 KB (9405 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c5bf375fcb9a6ea8cd9f25c434cff4d73e33e25d4d5f6c4900cd6aa86ecabb7d`

```dockerfile
```

-	Layers:
	-	`sha256:1b86c6310534c61cb05f36f35697fd1a684da433d488c8e71af45ce86e22c78c`  
		Last Modified: Sat, 19 Dec 2026 02:45:10 GMT  
		Size: 9.4 KB (9405 bytes)  
		MIME: application/vnd.in-toto+json
