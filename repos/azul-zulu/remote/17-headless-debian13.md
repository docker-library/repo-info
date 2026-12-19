## `azul-zulu:17-headless-debian13`

```console
$ docker pull azul-zulu@sha256:9ccdb8b1e9b316341c6708925328cea7033193b861b57677f1493c7fec85e5bf
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `azul-zulu:17-headless-debian13` - linux; amd64

```console
$ docker pull azul-zulu@sha256:729cb737eb43c718783c1efd99d27c983697b3646227568e2f63039d34c5eb6f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **179.7 MB (179656343 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3e3235051850382c1bddd46a34966ddad89717e314e095cfb2e5020e870e131e`
-	Default Command: `["jshell"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:38:11 GMT
ARG REPO_HOST=repos.azul.com
# Sat, 19 Dec 2026 02:38:11 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:38:11 GMT
# ARGS: REPO_HOST=repos.azul.com
RUN set -eux &&     apt-get update &&     apt-get install -y --no-install-recommends gnupg ca-certificates curl &&     GNUPGHOME="$(mktemp -d)" &&     export GNUPGHOME &&     curl -fsSL https://repos.azul.com/azul-repo.key | gpg --batch --import &&     gpg --batch --export --armor '27BC 0C8C B3D8 1623 F59B  DADC B199 8361 219B D9C9' > /usr/share/keyrings/azul.pgp.asc &&     gpgconf --kill all &&     rm -rf "$GNUPGHOME" &&     echo "deb [signed-by=/usr/share/keyrings/azul.pgp.asc] https://$REPO_HOST/zulu/deb stable main" | tee /etc/apt/sources.list.d/zulu.list &&     printf 'Package: zulu17-*\nPin: version 17.0.21.1-1\nPin-Priority: 1001\n' > /etc/apt/preferences &&     apt-get update &&     apt-get -y --no-install-recommends install zulu17-jdk-headless &&     apt-get -y purge --auto-remove gnupg curl &&     apt-get dist-clean &&     java -version # buildkit
# Sat, 19 Dec 2026 02:38:11 GMT
ENV JAVA_HOME=/usr/lib/jvm/zulu17
# Sat, 19 Dec 2026 02:38:11 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:502f975d4825dd99db49b879f72a6f413739444e10f01654bfd59dcb5e614fba`  
		Last Modified: Sat, 19 Dec 2026 02:38:25 GMT  
		Size: 149.7 MB (149726528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `azul-zulu:17-headless-debian13` - unknown; unknown

```console
$ docker pull azul-zulu@sha256:077f6f490a23c71ab3b3ae2cb1e3b8ead540e7cfac084350fd56ec23508cfa71
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.3 KB (9308 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3f6f9e40acb479d1430b3a2a493408f60584352ddfb6259e0826ddf5d2c1fc9d`

```dockerfile
```

-	Layers:
	-	`sha256:341ee8c9f29e0b29ee82562f17707f73f8a83919c85a7a530e10c212398531a2`  
		Last Modified: Sat, 19 Dec 2026 02:38:22 GMT  
		Size: 9.3 KB (9308 bytes)  
		MIME: application/vnd.in-toto+json

### `azul-zulu:17-headless-debian13` - linux; arm64 variant v8

```console
$ docker pull azul-zulu@sha256:c5eea5c0e6c22ec9c36ebc2fdcb2780b1894f5c8f0f189c295f67890ee95506c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **180.1 MB (180083616 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9d1b18c0fef549a975667417d85cd2f0cb0ce5afbe65c022a909137abecc81dc`
-	Default Command: `["jshell"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:42:44 GMT
ARG REPO_HOST=repos.azul.com
# Sat, 19 Dec 2026 02:42:44 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:42:44 GMT
# ARGS: REPO_HOST=repos.azul.com
RUN set -eux &&     apt-get update &&     apt-get install -y --no-install-recommends gnupg ca-certificates curl &&     GNUPGHOME="$(mktemp -d)" &&     export GNUPGHOME &&     curl -fsSL https://repos.azul.com/azul-repo.key | gpg --batch --import &&     gpg --batch --export --armor '27BC 0C8C B3D8 1623 F59B  DADC B199 8361 219B D9C9' > /usr/share/keyrings/azul.pgp.asc &&     gpgconf --kill all &&     rm -rf "$GNUPGHOME" &&     echo "deb [signed-by=/usr/share/keyrings/azul.pgp.asc] https://$REPO_HOST/zulu/deb stable main" | tee /etc/apt/sources.list.d/zulu.list &&     printf 'Package: zulu17-*\nPin: version 17.0.21.1-1\nPin-Priority: 1001\n' > /etc/apt/preferences &&     apt-get update &&     apt-get -y --no-install-recommends install zulu17-jdk-headless &&     apt-get -y purge --auto-remove gnupg curl &&     apt-get dist-clean &&     java -version # buildkit
# Sat, 19 Dec 2026 02:42:44 GMT
ENV JAVA_HOME=/usr/lib/jvm/zulu17
# Sat, 19 Dec 2026 02:42:44 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6a6c84d2102922f11fb7c13676b8701cff0f133f1d570a5d577dbc233c1b3cc2`  
		Last Modified: Sat, 19 Dec 2026 02:43:00 GMT  
		Size: 149.8 MB (149799325 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `azul-zulu:17-headless-debian13` - unknown; unknown

```console
$ docker pull azul-zulu@sha256:1610d32920cb53173c748c1d5c3c28386721c5d1ebb125e0c4011425c32f783c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.4 KB (9412 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9a8345cd897099368274083e18481f501914fd91b7427c4add890f1e8ffa2eef`

```dockerfile
```

-	Layers:
	-	`sha256:76853a74231b2893590870678c1136e0409f74f346367e00dd8c6c812c4d4a10`  
		Last Modified: Sat, 19 Dec 2026 02:42:57 GMT  
		Size: 9.4 KB (9412 bytes)  
		MIME: application/vnd.in-toto+json
