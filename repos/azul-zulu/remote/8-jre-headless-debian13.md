## `azul-zulu:8-jre-headless-debian13`

```console
$ docker pull azul-zulu@sha256:d90d9dc585d9dc7ed60464ddae2bbcbb7fe7a246e16f688cdb39a4095133de93
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `azul-zulu:8-jre-headless-debian13` - linux; amd64

```console
$ docker pull azul-zulu@sha256:914d4eba7fa09bd6b40259d8eccb17334a578c22b6fc9322ddb42257098acf81
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **77.1 MB (77088040 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:429a8a75b7f4943d8ec68d7bf008f12c6272ecc648826b6bdcd2616d82a7f5c3`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:36:38 GMT
ARG REPO_HOST=repos.azul.com
# Sat, 19 Dec 2026 02:36:38 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:36:38 GMT
# ARGS: REPO_HOST=repos.azul.com
RUN set -eux &&     apt-get update &&     apt-get install -y --no-install-recommends gnupg ca-certificates curl &&     GNUPGHOME="$(mktemp -d)" &&     export GNUPGHOME &&     curl -fsSL https://repos.azul.com/azul-repo.key | gpg --batch --import &&     gpg --batch --export --armor '27BC 0C8C B3D8 1623 F59B  DADC B199 8361 219B D9C9' > /usr/share/keyrings/azul.pgp.asc &&     gpgconf --kill all &&     rm -rf "$GNUPGHOME" &&     echo "deb [signed-by=/usr/share/keyrings/azul.pgp.asc] https://$REPO_HOST/zulu/deb stable main" | tee /etc/apt/sources.list.d/zulu.list &&     printf 'Package: zulu8-*\nPin: version 8.0.514-1\nPin-Priority: 1001\n' > /etc/apt/preferences &&     apt-get update &&     apt-get -y --no-install-recommends install zulu8-jre-headless &&     apt-get -y purge --auto-remove gnupg curl &&     apt-get dist-clean &&     java -version # buildkit
# Sat, 19 Dec 2026 02:36:38 GMT
ENV JAVA_HOME=/usr/lib/jvm/zulu8
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:789d12c17d9e91b676946fd4aee593a52f340a40b6db3ce84b7007d4d29ec17a`  
		Last Modified: Sat, 19 Dec 2026 02:36:46 GMT  
		Size: 47.2 MB (47158225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `azul-zulu:8-jre-headless-debian13` - unknown; unknown

```console
$ docker pull azul-zulu@sha256:6a69c961819dd51dca1ead65a13607bb0e9db35e931180d939b90071accc251f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.3 KB (9285 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:760bb218172d57d1af9fae82fb7056bd906540c86a0448273e78f241151b8582`

```dockerfile
```

-	Layers:
	-	`sha256:e3e8b3d207b5babca0e89dab6cf4b37e44ddac7032ed27402451091ac5c94adf`  
		Last Modified: Sat, 19 Dec 2026 02:36:45 GMT  
		Size: 9.3 KB (9285 bytes)  
		MIME: application/vnd.in-toto+json

### `azul-zulu:8-jre-headless-debian13` - linux; arm64 variant v8

```console
$ docker pull azul-zulu@sha256:35971a1fcdf9c8ed5507ca8d941d3af508bfa8b3a00651181369664fee49c70f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **77.7 MB (77683219 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b343c3fbe1762ab3073a79cdadd3519f148112a13db65a6b48ca3115193373c9`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:40:54 GMT
ARG REPO_HOST=repos.azul.com
# Sat, 19 Dec 2026 02:40:54 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:40:54 GMT
# ARGS: REPO_HOST=repos.azul.com
RUN set -eux &&     apt-get update &&     apt-get install -y --no-install-recommends gnupg ca-certificates curl &&     GNUPGHOME="$(mktemp -d)" &&     export GNUPGHOME &&     curl -fsSL https://repos.azul.com/azul-repo.key | gpg --batch --import &&     gpg --batch --export --armor '27BC 0C8C B3D8 1623 F59B  DADC B199 8361 219B D9C9' > /usr/share/keyrings/azul.pgp.asc &&     gpgconf --kill all &&     rm -rf "$GNUPGHOME" &&     echo "deb [signed-by=/usr/share/keyrings/azul.pgp.asc] https://$REPO_HOST/zulu/deb stable main" | tee /etc/apt/sources.list.d/zulu.list &&     printf 'Package: zulu8-*\nPin: version 8.0.514-1\nPin-Priority: 1001\n' > /etc/apt/preferences &&     apt-get update &&     apt-get -y --no-install-recommends install zulu8-jre-headless &&     apt-get -y purge --auto-remove gnupg curl &&     apt-get dist-clean &&     java -version # buildkit
# Sat, 19 Dec 2026 02:40:54 GMT
ENV JAVA_HOME=/usr/lib/jvm/zulu8
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2bde5273f6b52399acf28561550b2b52fe3c291782995ee0daf0d9b7e09f8fba`  
		Last Modified: Sat, 19 Dec 2026 02:41:03 GMT  
		Size: 47.4 MB (47398928 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `azul-zulu:8-jre-headless-debian13` - unknown; unknown

```console
$ docker pull azul-zulu@sha256:8b30bbac29f39384293827cf314c53e85b0d34be8f14125cb36106a3dbfa89dc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.4 KB (9389 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d3550fccf9d8432da4f9a01883f9fb98474c2c57a4d08e39423fa73bf0afcdc7`

```dockerfile
```

-	Layers:
	-	`sha256:3d5290c9dce75d4de858a766fab6a817ffead76e7968b8c30abee6bbbe8d28ae`  
		Last Modified: Sat, 19 Dec 2026 02:41:01 GMT  
		Size: 9.4 KB (9389 bytes)  
		MIME: application/vnd.in-toto+json
