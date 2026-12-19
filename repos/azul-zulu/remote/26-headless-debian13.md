## `azul-zulu:26-headless-debian13`

```console
$ docker pull azul-zulu@sha256:8cb7805808e4917795eb099a8904d12e4276763f48771899f090c1c29e8e82a7
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `azul-zulu:26-headless-debian13` - linux; amd64

```console
$ docker pull azul-zulu@sha256:106850f6e9ef87ab792dcc55b0e62605916df305c077afc5817955a2a5928b8f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **215.2 MB (215198726 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e8629e69fc52c5dcedcec9d53211d8938264e7eb1a0304fac65953fdaa783732`
-	Default Command: `["jshell"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:40:14 GMT
ARG REPO_HOST=repos.azul.com
# Sat, 19 Dec 2026 02:40:14 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:40:14 GMT
# ARGS: REPO_HOST=repos.azul.com
RUN set -eux &&     apt-get update &&     apt-get install -y --no-install-recommends gnupg ca-certificates curl &&     GNUPGHOME="$(mktemp -d)" &&     export GNUPGHOME &&     curl -fsSL https://repos.azul.com/azul-repo.key | gpg --batch --import &&     gpg --batch --export --armor '27BC 0C8C B3D8 1623 F59B  DADC B199 8361 219B D9C9' > /usr/share/keyrings/azul.pgp.asc &&     gpgconf --kill all &&     rm -rf "$GNUPGHOME" &&     echo "deb [signed-by=/usr/share/keyrings/azul.pgp.asc] https://$REPO_HOST/zulu/deb stable main" | tee /etc/apt/sources.list.d/zulu.list &&     printf 'Package: zulu26-*\nPin: version 26.0.2.1-1\nPin-Priority: 1001\n' > /etc/apt/preferences &&     apt-get update &&     apt-get -y --no-install-recommends install zulu26-jdk-headless &&     apt-get -y purge --auto-remove gnupg curl &&     apt-get dist-clean &&     java -version # buildkit
# Sat, 19 Dec 2026 02:40:14 GMT
ENV JAVA_HOME=/usr/lib/jvm/zulu26
# Sat, 19 Dec 2026 02:40:14 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:330a02caafe0b92725c22ba15e1038dcdc073153e0e8e53c3ecd8aace23e6e33`  
		Last Modified: Sat, 19 Dec 2026 02:40:31 GMT  
		Size: 185.3 MB (185268911 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `azul-zulu:26-headless-debian13` - unknown; unknown

```console
$ docker pull azul-zulu@sha256:cc7e2361a5742a639884f33f1eca341ad3668651d8d7e66460da58d95aadce75
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.3 KB (9301 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:66a2903de275feed6cbf0ee7396a2108d553464058a2f270cfd764bf28d28b3d`

```dockerfile
```

-	Layers:
	-	`sha256:04a7d45bc017640243ba86eca629881afc8a0659c0091692140c82ecc63670a6`  
		Last Modified: Sat, 19 Dec 2026 02:40:27 GMT  
		Size: 9.3 KB (9301 bytes)  
		MIME: application/vnd.in-toto+json

### `azul-zulu:26-headless-debian13` - linux; arm64 variant v8

```console
$ docker pull azul-zulu@sha256:77a80134b44e4b427317c4bf6de38c52622351f2f43d2b131d2b7c3a1f088e11
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **215.3 MB (215264717 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:90f16fcbf7e833aaed1513f9bd9d715c6013ff67ce70b8ca0a0f5e46c393af6f`
-	Default Command: `["jshell"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:44:17 GMT
ARG REPO_HOST=repos.azul.com
# Sat, 19 Dec 2026 02:44:17 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:44:17 GMT
# ARGS: REPO_HOST=repos.azul.com
RUN set -eux &&     apt-get update &&     apt-get install -y --no-install-recommends gnupg ca-certificates curl &&     GNUPGHOME="$(mktemp -d)" &&     export GNUPGHOME &&     curl -fsSL https://repos.azul.com/azul-repo.key | gpg --batch --import &&     gpg --batch --export --armor '27BC 0C8C B3D8 1623 F59B  DADC B199 8361 219B D9C9' > /usr/share/keyrings/azul.pgp.asc &&     gpgconf --kill all &&     rm -rf "$GNUPGHOME" &&     echo "deb [signed-by=/usr/share/keyrings/azul.pgp.asc] https://$REPO_HOST/zulu/deb stable main" | tee /etc/apt/sources.list.d/zulu.list &&     printf 'Package: zulu26-*\nPin: version 26.0.2.1-1\nPin-Priority: 1001\n' > /etc/apt/preferences &&     apt-get update &&     apt-get -y --no-install-recommends install zulu26-jdk-headless &&     apt-get -y purge --auto-remove gnupg curl &&     apt-get dist-clean &&     java -version # buildkit
# Sat, 19 Dec 2026 02:44:17 GMT
ENV JAVA_HOME=/usr/lib/jvm/zulu26
# Sat, 19 Dec 2026 02:44:17 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f5a3c8fa98730f216820055a792ce31e382bcbd81b91d521b5ed10192ba2d593`  
		Last Modified: Sat, 19 Dec 2026 02:44:37 GMT  
		Size: 185.0 MB (184980426 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `azul-zulu:26-headless-debian13` - unknown; unknown

```console
$ docker pull azul-zulu@sha256:97051765a4955aa079f4f45f8ee389afb5878a6beb17d829ba9384e3efad129b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.4 KB (9405 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bcf7764a7842be0611733f1774c59fa4e2f756565f036d1c4eeabe0d5a1238b3`

```dockerfile
```

-	Layers:
	-	`sha256:5d4eb2899fd95b70301b82a9d4444f336a1def33ba80cfb6acc3c1dc09594d48`  
		Last Modified: Sat, 19 Dec 2026 02:44:33 GMT  
		Size: 9.4 KB (9405 bytes)  
		MIME: application/vnd.in-toto+json
