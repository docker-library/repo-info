## `azul-zulu:21-jre-headless-debian13`

```console
$ docker pull azul-zulu@sha256:849abf259434547a39d63c9e43249ae87529eb91f4f766578986074a3d668ce0
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `azul-zulu:21-jre-headless-debian13` - linux; amd64

```console
$ docker pull azul-zulu@sha256:d47966e0422701fe04812a93cf1d89f30068252e192ff9c9bdced05de93c1672
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **104.4 MB (104417467 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:377ef4bdcb8aadfe43589578327f6faeaf4a7020933c5bae33ccdddcc8667b55`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:38:51 GMT
ARG REPO_HOST=repos.azul.com
# Sat, 19 Dec 2026 02:38:51 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:38:51 GMT
# ARGS: REPO_HOST=repos.azul.com
RUN set -eux &&     apt-get update &&     apt-get install -y --no-install-recommends gnupg ca-certificates curl &&     GNUPGHOME="$(mktemp -d)" &&     export GNUPGHOME &&     curl -fsSL https://repos.azul.com/azul-repo.key | gpg --batch --import &&     gpg --batch --export --armor '27BC 0C8C B3D8 1623 F59B  DADC B199 8361 219B D9C9' > /usr/share/keyrings/azul.pgp.asc &&     gpgconf --kill all &&     rm -rf "$GNUPGHOME" &&     echo "deb [signed-by=/usr/share/keyrings/azul.pgp.asc] https://$REPO_HOST/zulu/deb stable main" | tee /etc/apt/sources.list.d/zulu.list &&     printf 'Package: zulu21-*\nPin: version 21.0.13.1-1\nPin-Priority: 1001\n' > /etc/apt/preferences &&     apt-get update &&     apt-get -y --no-install-recommends install zulu21-jre-headless &&     apt-get -y purge --auto-remove gnupg curl &&     apt-get dist-clean &&     java -version # buildkit
# Sat, 19 Dec 2026 02:38:51 GMT
ENV JAVA_HOME=/usr/lib/jvm/zulu21
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca8689343836d27a81f05a67b553b23a14970ef9f4e7566e8270f7a57daa27e7`  
		Last Modified: Sat, 19 Dec 2026 02:39:02 GMT  
		Size: 74.5 MB (74487652 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `azul-zulu:21-jre-headless-debian13` - unknown; unknown

```console
$ docker pull azul-zulu@sha256:a39b685c5fc76b75fd24ed023b6f1c8dd824ae92f2b378f381b093e6049da2f5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.3 KB (9311 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9235f5808ad85796571ea959f025cfafa7e07dff7d21a53da0108d15982ef0c7`

```dockerfile
```

-	Layers:
	-	`sha256:d5e5139d93d228ce622b5df4451e56b9567041babeba2253cba08a045d3bc7e9`  
		Last Modified: Sat, 19 Dec 2026 02:39:00 GMT  
		Size: 9.3 KB (9311 bytes)  
		MIME: application/vnd.in-toto+json

### `azul-zulu:21-jre-headless-debian13` - linux; arm64 variant v8

```console
$ docker pull azul-zulu@sha256:8320e8215c06b12882000e155a8be68a39d446c3ab0dfb40c55210474221dbbe
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **104.4 MB (104441158 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ffee28c962719329684483a59375e75d6ff0a2823dbcd8413e75b3da5bb7e585`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:43:28 GMT
ARG REPO_HOST=repos.azul.com
# Sat, 19 Dec 2026 02:43:28 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:43:28 GMT
# ARGS: REPO_HOST=repos.azul.com
RUN set -eux &&     apt-get update &&     apt-get install -y --no-install-recommends gnupg ca-certificates curl &&     GNUPGHOME="$(mktemp -d)" &&     export GNUPGHOME &&     curl -fsSL https://repos.azul.com/azul-repo.key | gpg --batch --import &&     gpg --batch --export --armor '27BC 0C8C B3D8 1623 F59B  DADC B199 8361 219B D9C9' > /usr/share/keyrings/azul.pgp.asc &&     gpgconf --kill all &&     rm -rf "$GNUPGHOME" &&     echo "deb [signed-by=/usr/share/keyrings/azul.pgp.asc] https://$REPO_HOST/zulu/deb stable main" | tee /etc/apt/sources.list.d/zulu.list &&     printf 'Package: zulu21-*\nPin: version 21.0.13.1-1\nPin-Priority: 1001\n' > /etc/apt/preferences &&     apt-get update &&     apt-get -y --no-install-recommends install zulu21-jre-headless &&     apt-get -y purge --auto-remove gnupg curl &&     apt-get dist-clean &&     java -version # buildkit
# Sat, 19 Dec 2026 02:43:28 GMT
ENV JAVA_HOME=/usr/lib/jvm/zulu21
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:faa3838db16fd00accd7458efd48b3045f98ae4384eda43ce96623afddb648f4`  
		Last Modified: Sat, 19 Dec 2026 02:43:41 GMT  
		Size: 74.2 MB (74156867 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `azul-zulu:21-jre-headless-debian13` - unknown; unknown

```console
$ docker pull azul-zulu@sha256:3c7517f9ee01aee62579bc3be03e5ddfec6c01ef2c545a3ac0a0a90417a6ade7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.4 KB (9415 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b3abb3474e56618cbe23e1084a62375a3b583e4deb4e55f7cff8857f78f6293a`

```dockerfile
```

-	Layers:
	-	`sha256:ecf46b8765c09e3ff4289349c1494bae4c427ad4c83dd5db55b5ecec043773b6`  
		Last Modified: Sat, 19 Dec 2026 02:43:39 GMT  
		Size: 9.4 KB (9415 bytes)  
		MIME: application/vnd.in-toto+json
