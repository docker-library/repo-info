## `azul-zulu:17-jdk-debian13`

```console
$ docker pull azul-zulu@sha256:e1c88efc7b40e03ef225278b9f5bbfebb1fb12322dcb3af506e96487bee1b0aa
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `azul-zulu:17-jdk-debian13` - linux; amd64

```console
$ docker pull azul-zulu@sha256:e4c73f39991f49337f77428af6bfbe28690c5f046a2f99b835883c5921a2cdff
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **181.9 MB (181947040 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:afa36b37150e2a270d32ce7fd61c16781103e7949aa05749b1699b086256f073`
-	Default Command: `["jshell"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:38:05 GMT
ARG REPO_HOST=repos.azul.com
# Sat, 19 Dec 2026 02:38:05 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:38:05 GMT
# ARGS: REPO_HOST=repos.azul.com
RUN set -eux &&     apt-get update &&     apt-get install -y --no-install-recommends gnupg ca-certificates curl &&     GNUPGHOME="$(mktemp -d)" &&     export GNUPGHOME &&     curl -fsSL https://repos.azul.com/azul-repo.key | gpg --batch --import &&     gpg --batch --export --armor '27BC 0C8C B3D8 1623 F59B  DADC B199 8361 219B D9C9' > /usr/share/keyrings/azul.pgp.asc &&     gpgconf --kill all &&     rm -rf "$GNUPGHOME" &&     echo "deb [signed-by=/usr/share/keyrings/azul.pgp.asc] https://$REPO_HOST/zulu/deb stable main" | tee /etc/apt/sources.list.d/zulu.list &&     printf 'Package: zulu17-*\nPin: version 17.0.21.1-1\nPin-Priority: 1001\n' > /etc/apt/preferences &&     apt-get update &&     apt-get -y --no-install-recommends install zulu17-jdk &&     apt-get -y purge --auto-remove gnupg curl &&     apt-get dist-clean &&     java -version # buildkit
# Sat, 19 Dec 2026 02:38:05 GMT
ENV JAVA_HOME=/usr/lib/jvm/zulu17
# Sat, 19 Dec 2026 02:38:05 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:457b3fdd918ec9e7ef50280ba744086ccb257e42bd2a13976c0a75db7dc0caae`  
		Last Modified: Sat, 19 Dec 2026 02:38:20 GMT  
		Size: 152.0 MB (152017225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `azul-zulu:17-jdk-debian13` - unknown; unknown

```console
$ docker pull azul-zulu@sha256:1080457f3ca44d99174d3d5c4d2b46a528302ca492a6ec5f70bd1602b96527da
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.5 KB (9517 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5fd0c16b0f741aa2b5d6527ce3378fd9ce23319f50926f9a9bf3a02282841e17`

```dockerfile
```

-	Layers:
	-	`sha256:87c89972b3725248f23841f8b055f79a311453e3bfb35cca15d27414c1ef6c7e`  
		Last Modified: Sat, 19 Dec 2026 02:38:17 GMT  
		Size: 9.5 KB (9517 bytes)  
		MIME: application/vnd.in-toto+json

### `azul-zulu:17-jdk-debian13` - linux; arm64 variant v8

```console
$ docker pull azul-zulu@sha256:d2d02b11a1437f9b7e8b3bf02b71cbc1deda9c21e78095d623475dbd2e72e0aa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **182.4 MB (182365228 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e780250a1c4a8fc5fdc108a044b404b4f7af241963fb0ec3a9983321f37e422c`
-	Default Command: `["jshell"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:42:43 GMT
ARG REPO_HOST=repos.azul.com
# Sat, 19 Dec 2026 02:42:43 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:42:43 GMT
# ARGS: REPO_HOST=repos.azul.com
RUN set -eux &&     apt-get update &&     apt-get install -y --no-install-recommends gnupg ca-certificates curl &&     GNUPGHOME="$(mktemp -d)" &&     export GNUPGHOME &&     curl -fsSL https://repos.azul.com/azul-repo.key | gpg --batch --import &&     gpg --batch --export --armor '27BC 0C8C B3D8 1623 F59B  DADC B199 8361 219B D9C9' > /usr/share/keyrings/azul.pgp.asc &&     gpgconf --kill all &&     rm -rf "$GNUPGHOME" &&     echo "deb [signed-by=/usr/share/keyrings/azul.pgp.asc] https://$REPO_HOST/zulu/deb stable main" | tee /etc/apt/sources.list.d/zulu.list &&     printf 'Package: zulu17-*\nPin: version 17.0.21.1-1\nPin-Priority: 1001\n' > /etc/apt/preferences &&     apt-get update &&     apt-get -y --no-install-recommends install zulu17-jdk &&     apt-get -y purge --auto-remove gnupg curl &&     apt-get dist-clean &&     java -version # buildkit
# Sat, 19 Dec 2026 02:42:43 GMT
ENV JAVA_HOME=/usr/lib/jvm/zulu17
# Sat, 19 Dec 2026 02:42:43 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a626fc59252a853feaee3f15f1d87465a66013da49ff7e4b53c862360d2fcea7`  
		Last Modified: Sat, 19 Dec 2026 02:42:58 GMT  
		Size: 152.1 MB (152080937 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `azul-zulu:17-jdk-debian13` - unknown; unknown

```console
$ docker pull azul-zulu@sha256:e717751c92c18e156d23fb04b8e6af1753dad138e783d8cbf7e657b4f645a88b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.6 KB (9633 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9f4ca4d4c875e196b378016921ffcb8c67bc07bc587bdcb64c20dbe41b3f3347`

```dockerfile
```

-	Layers:
	-	`sha256:8aa33743f15c42ddf6ca3db2f7560462a8eef6b366e2d6135f129ea2395eefbc`  
		Last Modified: Sat, 19 Dec 2026 02:42:55 GMT  
		Size: 9.6 KB (9633 bytes)  
		MIME: application/vnd.in-toto+json
