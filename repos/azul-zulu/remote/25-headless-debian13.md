## `azul-zulu:25-headless-debian13`

```console
$ docker pull azul-zulu@sha256:e674a8f5a81f813ad5530ea4cc39d66b0b18fe275df8c0092e60d4b6629a40a5
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `azul-zulu:25-headless-debian13` - linux; amd64

```console
$ docker pull azul-zulu@sha256:fa5becbde6081b0be2c94dc1ffc32d17a92b75b6324452cb8b40daa8c4183007
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **211.9 MB (211865229 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:52a9dde832f6de11e73a90edd05fe2f653376037e8db7b92eee82009a39c63cc`
-	Default Command: `["jshell"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:39:29 GMT
ARG REPO_HOST=repos.azul.com
# Sat, 19 Dec 2026 02:39:29 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:39:29 GMT
# ARGS: REPO_HOST=repos.azul.com
RUN set -eux &&     apt-get update &&     apt-get install -y --no-install-recommends gnupg ca-certificates curl &&     GNUPGHOME="$(mktemp -d)" &&     export GNUPGHOME &&     curl -fsSL https://repos.azul.com/azul-repo.key | gpg --batch --import &&     gpg --batch --export --armor '27BC 0C8C B3D8 1623 F59B  DADC B199 8361 219B D9C9' > /usr/share/keyrings/azul.pgp.asc &&     gpgconf --kill all &&     rm -rf "$GNUPGHOME" &&     echo "deb [signed-by=/usr/share/keyrings/azul.pgp.asc] https://$REPO_HOST/zulu/deb stable main" | tee /etc/apt/sources.list.d/zulu.list &&     printf 'Package: zulu25-*\nPin: version 25.0.5.1-1\nPin-Priority: 1001\n' > /etc/apt/preferences &&     apt-get update &&     apt-get -y --no-install-recommends install zulu25-jdk-headless &&     apt-get -y purge --auto-remove gnupg curl &&     apt-get dist-clean &&     java -version # buildkit
# Sat, 19 Dec 2026 02:39:29 GMT
ENV JAVA_HOME=/usr/lib/jvm/zulu25
# Sat, 19 Dec 2026 02:39:29 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:40d7206ee697f5bcea39cd1f43bd4a7982fd3b80ef11744baa793cbf34b21fa9`  
		Last Modified: Sat, 19 Dec 2026 02:39:47 GMT  
		Size: 181.9 MB (181935414 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `azul-zulu:25-headless-debian13` - unknown; unknown

```console
$ docker pull azul-zulu@sha256:7aac1af44e0489a3c68d062634e37567e76a788253fb65e42e74d840b12cff0d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.3 KB (9301 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:57f771f9495254e5d63802b71f1d8e437ef47f296f1713e88dd018cf635fda7c`

```dockerfile
```

-	Layers:
	-	`sha256:d2cc60b76da56ca9957f07003e7476c61aa0d8eafc2e6d5d1eb76a9264b1e770`  
		Last Modified: Sat, 19 Dec 2026 02:39:43 GMT  
		Size: 9.3 KB (9301 bytes)  
		MIME: application/vnd.in-toto+json

### `azul-zulu:25-headless-debian13` - linux; arm64 variant v8

```console
$ docker pull azul-zulu@sha256:f8a1dd9d139a13db88784341402e67ce8bd75772cbb5414118492d6cecf5b7ec
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **211.3 MB (211338090 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:29cb4ab0ff81441896a10cce9585b56f7db4115580a534ae964d2e51cac7224b`
-	Default Command: `["jshell"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:44:09 GMT
ARG REPO_HOST=repos.azul.com
# Sat, 19 Dec 2026 02:44:09 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:44:09 GMT
# ARGS: REPO_HOST=repos.azul.com
RUN set -eux &&     apt-get update &&     apt-get install -y --no-install-recommends gnupg ca-certificates curl &&     GNUPGHOME="$(mktemp -d)" &&     export GNUPGHOME &&     curl -fsSL https://repos.azul.com/azul-repo.key | gpg --batch --import &&     gpg --batch --export --armor '27BC 0C8C B3D8 1623 F59B  DADC B199 8361 219B D9C9' > /usr/share/keyrings/azul.pgp.asc &&     gpgconf --kill all &&     rm -rf "$GNUPGHOME" &&     echo "deb [signed-by=/usr/share/keyrings/azul.pgp.asc] https://$REPO_HOST/zulu/deb stable main" | tee /etc/apt/sources.list.d/zulu.list &&     printf 'Package: zulu25-*\nPin: version 25.0.5.1-1\nPin-Priority: 1001\n' > /etc/apt/preferences &&     apt-get update &&     apt-get -y --no-install-recommends install zulu25-jdk-headless &&     apt-get -y purge --auto-remove gnupg curl &&     apt-get dist-clean &&     java -version # buildkit
# Sat, 19 Dec 2026 02:44:09 GMT
ENV JAVA_HOME=/usr/lib/jvm/zulu25
# Sat, 19 Dec 2026 02:44:09 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:91622589fc65c699de98acb5df9123665a74c0a09e49a8a4b30ca276cf3cd200`  
		Last Modified: Sat, 19 Dec 2026 02:44:28 GMT  
		Size: 181.1 MB (181053799 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `azul-zulu:25-headless-debian13` - unknown; unknown

```console
$ docker pull azul-zulu@sha256:7d57e0d4038b7a6bd7edccd2c207fa283824664579da3a11c6366ada0b4ef34e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.4 KB (9405 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d6fcb5ab9cba245b136795b0cd713efe46a783606b6dea3d747afbfb8a43bbeb`

```dockerfile
```

-	Layers:
	-	`sha256:805227c881fe627e8eb98412c0077430e68e9937968963a7742bf59a52de6b34`  
		Last Modified: Sat, 19 Dec 2026 02:44:25 GMT  
		Size: 9.4 KB (9405 bytes)  
		MIME: application/vnd.in-toto+json
