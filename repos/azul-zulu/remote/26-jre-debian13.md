## `azul-zulu:26-jre-debian13`

```console
$ docker pull azul-zulu@sha256:b061b71509a01ed88ca7f60c6d53c595cbd381291b7c8724cd196a19d074a32e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `azul-zulu:26-jre-debian13` - linux; amd64

```console
$ docker pull azul-zulu@sha256:2986a9632b9cf2542e3459d6f3706262953f6bf618fbe337d344198f332b61bd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **122.1 MB (122067532 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4664b912e9034dc620734eff662ba3097bc85a36603c5444ad5853c6c4768d52`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:40:13 GMT
ARG REPO_HOST=repos.azul.com
# Sat, 19 Dec 2026 02:40:13 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:40:13 GMT
# ARGS: REPO_HOST=repos.azul.com
RUN set -eux &&     apt-get update &&     apt-get install -y --no-install-recommends gnupg ca-certificates curl &&     GNUPGHOME="$(mktemp -d)" &&     export GNUPGHOME &&     curl -fsSL https://repos.azul.com/azul-repo.key | gpg --batch --import &&     gpg --batch --export --armor '27BC 0C8C B3D8 1623 F59B  DADC B199 8361 219B D9C9' > /usr/share/keyrings/azul.pgp.asc &&     gpgconf --kill all &&     rm -rf "$GNUPGHOME" &&     echo "deb [signed-by=/usr/share/keyrings/azul.pgp.asc] https://$REPO_HOST/zulu/deb stable main" | tee /etc/apt/sources.list.d/zulu.list &&     printf 'Package: zulu26-*\nPin: version 26.0.2.1-1\nPin-Priority: 1001\n' > /etc/apt/preferences &&     apt-get update &&     apt-get -y --no-install-recommends install zulu26-jre &&     apt-get -y purge --auto-remove gnupg curl &&     apt-get dist-clean &&     java -version # buildkit
# Sat, 19 Dec 2026 02:40:13 GMT
ENV JAVA_HOME=/usr/lib/jvm/zulu26
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:34ea9f7275bd26d519f6245d814d7f4ef6b0bae5fdc24f8de18a12b4ce7976cf`  
		Last Modified: Sat, 19 Dec 2026 02:40:26 GMT  
		Size: 92.1 MB (92137717 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `azul-zulu:26-jre-debian13` - unknown; unknown

```console
$ docker pull azul-zulu@sha256:b32f01537e28d493c1109fc812ee5547e2de0e5d2870c3a47f98f636b6c2bc21
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.2 KB (9194 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6a7433a712f331a9a813759e54352628e9b2985f0b704973f47d822d3b9535d9`

```dockerfile
```

-	Layers:
	-	`sha256:0ab0197a050cc5fbad6cde999bc8d65138ac991cca8370bc3e4897563a84946d`  
		Last Modified: Sat, 19 Dec 2026 02:40:23 GMT  
		Size: 9.2 KB (9194 bytes)  
		MIME: application/vnd.in-toto+json

### `azul-zulu:26-jre-debian13` - linux; arm64 variant v8

```console
$ docker pull azul-zulu@sha256:5f6378b3598ff7a131e016a985fb58da8f2bc8fa436827352c212813af5d102c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **122.3 MB (122340843 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f57dceba9c5cec70b11ed81eee6030301b6fb7fe8abce1f4ac18c0d249014d9c`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:44:22 GMT
ARG REPO_HOST=repos.azul.com
# Sat, 19 Dec 2026 02:44:22 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:44:22 GMT
# ARGS: REPO_HOST=repos.azul.com
RUN set -eux &&     apt-get update &&     apt-get install -y --no-install-recommends gnupg ca-certificates curl &&     GNUPGHOME="$(mktemp -d)" &&     export GNUPGHOME &&     curl -fsSL https://repos.azul.com/azul-repo.key | gpg --batch --import &&     gpg --batch --export --armor '27BC 0C8C B3D8 1623 F59B  DADC B199 8361 219B D9C9' > /usr/share/keyrings/azul.pgp.asc &&     gpgconf --kill all &&     rm -rf "$GNUPGHOME" &&     echo "deb [signed-by=/usr/share/keyrings/azul.pgp.asc] https://$REPO_HOST/zulu/deb stable main" | tee /etc/apt/sources.list.d/zulu.list &&     printf 'Package: zulu26-*\nPin: version 26.0.2.1-1\nPin-Priority: 1001\n' > /etc/apt/preferences &&     apt-get update &&     apt-get -y --no-install-recommends install zulu26-jre &&     apt-get -y purge --auto-remove gnupg curl &&     apt-get dist-clean &&     java -version # buildkit
# Sat, 19 Dec 2026 02:44:22 GMT
ENV JAVA_HOME=/usr/lib/jvm/zulu26
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:10882b0bf5df9f6e36f7255a6889687a6df8247843b088afe86d4bd0f911dfc1`  
		Last Modified: Sat, 19 Dec 2026 02:44:37 GMT  
		Size: 92.1 MB (92056552 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `azul-zulu:26-jre-debian13` - unknown; unknown

```console
$ docker pull azul-zulu@sha256:e2dc99d62713296444e2e50406b6161ebedfcf96e7edaa78c3253205df8e0c65
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.3 KB (9301 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:542f03ea954e45755e345bf97e15c1b7d79be1d820618cf5123838c97632170d`

```dockerfile
```

-	Layers:
	-	`sha256:aa74bf4b4f6d53a58b12a62501bda1117b3265493eff1e44c58d16c6f4bb919f`  
		Last Modified: Sat, 19 Dec 2026 02:44:35 GMT  
		Size: 9.3 KB (9301 bytes)  
		MIME: application/vnd.in-toto+json
