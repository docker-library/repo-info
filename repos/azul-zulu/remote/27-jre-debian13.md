## `azul-zulu:27-jre-debian13`

```console
$ docker pull azul-zulu@sha256:6e4221cbf31a3fc028d1699e514055065a30af62fbaf452b0f701df52472c53e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `azul-zulu:27-jre-debian13` - linux; amd64

```console
$ docker pull azul-zulu@sha256:8d94475b119812368e76b5661fb1bfdc59ef5ef60be7a8aa022430c67452457b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **121.0 MB (120987520 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:30e62fa1b47d70dcc2bb749ce2891761443ff19f4de048ae1aa6d1c2b97a7408`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:40:33 GMT
ARG REPO_HOST=repos.azul.com
# Sat, 19 Dec 2026 02:40:33 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:40:33 GMT
# ARGS: REPO_HOST=repos.azul.com
RUN set -eux &&     apt-get update &&     apt-get install -y --no-install-recommends gnupg ca-certificates curl &&     GNUPGHOME="$(mktemp -d)" &&     export GNUPGHOME &&     curl -fsSL https://repos.azul.com/azul-repo.key | gpg --batch --import &&     gpg --batch --export --armor '27BC 0C8C B3D8 1623 F59B  DADC B199 8361 219B D9C9' > /usr/share/keyrings/azul.pgp.asc &&     gpgconf --kill all &&     rm -rf "$GNUPGHOME" &&     echo "deb [signed-by=/usr/share/keyrings/azul.pgp.asc] https://$REPO_HOST/zulu/deb stable main" | tee /etc/apt/sources.list.d/zulu.list &&     printf 'Package: zulu27-*\nPin: version 27.0.1.1-1\nPin-Priority: 1001\n' > /etc/apt/preferences &&     apt-get update &&     apt-get -y --no-install-recommends install zulu27-jre &&     apt-get -y purge --auto-remove gnupg curl &&     apt-get dist-clean &&     java -version # buildkit
# Sat, 19 Dec 2026 02:40:33 GMT
ENV JAVA_HOME=/usr/lib/jvm/zulu27
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20612ba935198a723a8a1317f96560e2daacf1759ed0dce61a6d4f213457448e`  
		Last Modified: Sat, 19 Dec 2026 02:40:45 GMT  
		Size: 91.1 MB (91057705 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `azul-zulu:27-jre-debian13` - unknown; unknown

```console
$ docker pull azul-zulu@sha256:786d62849d2b801ab473239f076337fdebf6bde177c91df10375c4eab55e5eb5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.2 KB (9197 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:227b56771f09daf8efc215ab857c3fe3f23aa61e7202c2840a07325ef80c5df2`

```dockerfile
```

-	Layers:
	-	`sha256:f88656ca6b21febce67f81adc4fe18587aa3487e97468b013437e290902617d9`  
		Last Modified: Sat, 19 Dec 2026 02:40:43 GMT  
		Size: 9.2 KB (9197 bytes)  
		MIME: application/vnd.in-toto+json

### `azul-zulu:27-jre-debian13` - linux; arm64 variant v8

```console
$ docker pull azul-zulu@sha256:1fe8b7e4971c5f3b6a3834197c58c39798bf8da0f26e3b795ee58fbcbb2eeb44
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **121.2 MB (121240197 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6e099f222781d7c121b54fd44918e081e681869ea2611702e25185b50e79e020`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:44:55 GMT
ARG REPO_HOST=repos.azul.com
# Sat, 19 Dec 2026 02:44:55 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:44:55 GMT
# ARGS: REPO_HOST=repos.azul.com
RUN set -eux &&     apt-get update &&     apt-get install -y --no-install-recommends gnupg ca-certificates curl &&     GNUPGHOME="$(mktemp -d)" &&     export GNUPGHOME &&     curl -fsSL https://repos.azul.com/azul-repo.key | gpg --batch --import &&     gpg --batch --export --armor '27BC 0C8C B3D8 1623 F59B  DADC B199 8361 219B D9C9' > /usr/share/keyrings/azul.pgp.asc &&     gpgconf --kill all &&     rm -rf "$GNUPGHOME" &&     echo "deb [signed-by=/usr/share/keyrings/azul.pgp.asc] https://$REPO_HOST/zulu/deb stable main" | tee /etc/apt/sources.list.d/zulu.list &&     printf 'Package: zulu27-*\nPin: version 27.0.1.1-1\nPin-Priority: 1001\n' > /etc/apt/preferences &&     apt-get update &&     apt-get -y --no-install-recommends install zulu27-jre &&     apt-get -y purge --auto-remove gnupg curl &&     apt-get dist-clean &&     java -version # buildkit
# Sat, 19 Dec 2026 02:44:55 GMT
ENV JAVA_HOME=/usr/lib/jvm/zulu27
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c54db46c23aa9649c3fb0f2f61161311be233421e1b175c5f724675f3ddf90bc`  
		Last Modified: Sat, 19 Dec 2026 02:45:09 GMT  
		Size: 91.0 MB (90955906 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `azul-zulu:27-jre-debian13` - unknown; unknown

```console
$ docker pull azul-zulu@sha256:8fb43062313ade9649c930f2488a0e73d3ed11ca343b7c986de9a6a4006c42e9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.3 KB (9300 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a8c9d0f5ef7f1a929e7d5ad854cfcc28912608571cd677ec53498ec398815cb2`

```dockerfile
```

-	Layers:
	-	`sha256:f71aca7ca04305ce21608d8650051d8b79ecdc4775721a3f7bd7ef75a6db6814`  
		Last Modified: Sat, 19 Dec 2026 02:45:07 GMT  
		Size: 9.3 KB (9300 bytes)  
		MIME: application/vnd.in-toto+json
