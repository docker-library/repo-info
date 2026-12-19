## `azul-zulu:21-jre-debian13`

```console
$ docker pull azul-zulu@sha256:b732b7503d5bf930c541cdef8c6b2ca475c7429b5a87f64821503d69e55886c0
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `azul-zulu:21-jre-debian13` - linux; amd64

```console
$ docker pull azul-zulu@sha256:8ffca6532c3e614f34adc7a2e7ce59404c1cb866384240638c681c943b150ef1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **106.5 MB (106490230 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3e8965ab756ae339da5309a91ded1ba32cfec2105d211906ccf1bb6096cb98fa`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:38:49 GMT
ARG REPO_HOST=repos.azul.com
# Sat, 19 Dec 2026 02:38:49 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:38:49 GMT
# ARGS: REPO_HOST=repos.azul.com
RUN set -eux &&     apt-get update &&     apt-get install -y --no-install-recommends gnupg ca-certificates curl &&     GNUPGHOME="$(mktemp -d)" &&     export GNUPGHOME &&     curl -fsSL https://repos.azul.com/azul-repo.key | gpg --batch --import &&     gpg --batch --export --armor '27BC 0C8C B3D8 1623 F59B  DADC B199 8361 219B D9C9' > /usr/share/keyrings/azul.pgp.asc &&     gpgconf --kill all &&     rm -rf "$GNUPGHOME" &&     echo "deb [signed-by=/usr/share/keyrings/azul.pgp.asc] https://$REPO_HOST/zulu/deb stable main" | tee /etc/apt/sources.list.d/zulu.list &&     printf 'Package: zulu21-*\nPin: version 21.0.13.1-1\nPin-Priority: 1001\n' > /etc/apt/preferences &&     apt-get update &&     apt-get -y --no-install-recommends install zulu21-jre &&     apt-get -y purge --auto-remove gnupg curl &&     apt-get dist-clean &&     java -version # buildkit
# Sat, 19 Dec 2026 02:38:49 GMT
ENV JAVA_HOME=/usr/lib/jvm/zulu21
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c90e618871d4ba9b1195c22136f7ce867eda5330153bb6bd21e83b4c87b7645f`  
		Last Modified: Sat, 19 Dec 2026 02:39:01 GMT  
		Size: 76.6 MB (76560415 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `azul-zulu:21-jre-debian13` - unknown; unknown

```console
$ docker pull azul-zulu@sha256:6fbc0b4d68fd8b0c473c15f9da2a43834dfbe55ae877da18ed243a7680f65f07
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.2 KB (9200 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:909dceddc7a49b9af820abe454c782e9c7d815fe2722211d742f1cddd6caa461`

```dockerfile
```

-	Layers:
	-	`sha256:dec1ea86829a104095ad3eeb8f8fc1f3825d924cad2f839233708517e6f37e79`  
		Last Modified: Sat, 19 Dec 2026 02:38:59 GMT  
		Size: 9.2 KB (9200 bytes)  
		MIME: application/vnd.in-toto+json

### `azul-zulu:21-jre-debian13` - linux; arm64 variant v8

```console
$ docker pull azul-zulu@sha256:e23f5a01ba366b620378824fe122e99c34f3a49ac1fc641700a96961ac3acbf5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **106.5 MB (106497636 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b7315dbefe1dfe8300377de7a35ed1cf69763a373c369faf5157fe3eaaf8617e`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:43:26 GMT
ARG REPO_HOST=repos.azul.com
# Sat, 19 Dec 2026 02:43:26 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:43:26 GMT
# ARGS: REPO_HOST=repos.azul.com
RUN set -eux &&     apt-get update &&     apt-get install -y --no-install-recommends gnupg ca-certificates curl &&     GNUPGHOME="$(mktemp -d)" &&     export GNUPGHOME &&     curl -fsSL https://repos.azul.com/azul-repo.key | gpg --batch --import &&     gpg --batch --export --armor '27BC 0C8C B3D8 1623 F59B  DADC B199 8361 219B D9C9' > /usr/share/keyrings/azul.pgp.asc &&     gpgconf --kill all &&     rm -rf "$GNUPGHOME" &&     echo "deb [signed-by=/usr/share/keyrings/azul.pgp.asc] https://$REPO_HOST/zulu/deb stable main" | tee /etc/apt/sources.list.d/zulu.list &&     printf 'Package: zulu21-*\nPin: version 21.0.13.1-1\nPin-Priority: 1001\n' > /etc/apt/preferences &&     apt-get update &&     apt-get -y --no-install-recommends install zulu21-jre &&     apt-get -y purge --auto-remove gnupg curl &&     apt-get dist-clean &&     java -version # buildkit
# Sat, 19 Dec 2026 02:43:26 GMT
ENV JAVA_HOME=/usr/lib/jvm/zulu21
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa28847f4055e84e57a8ad4c7d6ab5c68f2446927659d2f9f4f6150bf6326a2d`  
		Last Modified: Sat, 19 Dec 2026 02:43:39 GMT  
		Size: 76.2 MB (76213345 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `azul-zulu:21-jre-debian13` - unknown; unknown

```console
$ docker pull azul-zulu@sha256:ed23d73204f6ef4dd910eb9b8059e02e52a178bed79c95efaa52914766350d05
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.3 KB (9304 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ba82e704f38dd9f0ebd74acd07d7fb8df0b84b7fecb785c1bdbcab5b766af3a5`

```dockerfile
```

-	Layers:
	-	`sha256:fb7205115a2a174b2dfbe1ce852780db2501c863de23c7afd10bdf1bb4b58828`  
		Last Modified: Sat, 19 Dec 2026 02:43:37 GMT  
		Size: 9.3 KB (9304 bytes)  
		MIME: application/vnd.in-toto+json
