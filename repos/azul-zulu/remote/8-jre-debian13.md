## `azul-zulu:8-jre-debian13`

```console
$ docker pull azul-zulu@sha256:c1fafb8350bd7d1f38f9ac0935a2516e941a958ba5be4bea4ead8526dbd2fbf3
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `azul-zulu:8-jre-debian13` - linux; amd64

```console
$ docker pull azul-zulu@sha256:539ace371041b5137d7c657f2483d2bc4170e078accaac2616b94a130bf986d0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **79.2 MB (79206663 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:35fe5dc08406adf34577f261ca555ff2a557fdb39fab2784e299b3915e4ea7a1`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:36:15 GMT
ARG REPO_HOST=repos.azul.com
# Sat, 19 Dec 2026 02:36:15 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:36:15 GMT
# ARGS: REPO_HOST=repos.azul.com
RUN set -eux &&     apt-get update &&     apt-get install -y --no-install-recommends gnupg ca-certificates curl &&     GNUPGHOME="$(mktemp -d)" &&     export GNUPGHOME &&     curl -fsSL https://repos.azul.com/azul-repo.key | gpg --batch --import &&     gpg --batch --export --armor '27BC 0C8C B3D8 1623 F59B  DADC B199 8361 219B D9C9' > /usr/share/keyrings/azul.pgp.asc &&     gpgconf --kill all &&     rm -rf "$GNUPGHOME" &&     echo "deb [signed-by=/usr/share/keyrings/azul.pgp.asc] https://$REPO_HOST/zulu/deb stable main" | tee /etc/apt/sources.list.d/zulu.list &&     printf 'Package: zulu8-*\nPin: version 8.0.514-1\nPin-Priority: 1001\n' > /etc/apt/preferences &&     apt-get update &&     apt-get -y --no-install-recommends install zulu8-jre &&     apt-get -y purge --auto-remove gnupg curl &&     apt-get dist-clean &&     java -version # buildkit
# Sat, 19 Dec 2026 02:36:15 GMT
ENV JAVA_HOME=/usr/lib/jvm/zulu8
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4201889f0e5fdcc87908351be110faf6effdc5eaeabeb91e191286b7fd78a65d`  
		Last Modified: Sat, 19 Dec 2026 02:36:23 GMT  
		Size: 49.3 MB (49276848 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `azul-zulu:8-jre-debian13` - unknown; unknown

```console
$ docker pull azul-zulu@sha256:4ce30b99e1a61d63ab934cd147d1ae647f30cb3d953d81720d55204844a2256d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.2 KB (9174 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:98518cb870bee7d4076509abc26b451a214d98215a10a7f7bb35abe189033921`

```dockerfile
```

-	Layers:
	-	`sha256:c10c1ed639f6e59ecf0569ee7b4470e71a47ba5736431a0433bbf122ce809a9e`  
		Last Modified: Sat, 19 Dec 2026 02:36:21 GMT  
		Size: 9.2 KB (9174 bytes)  
		MIME: application/vnd.in-toto+json

### `azul-zulu:8-jre-debian13` - linux; arm64 variant v8

```console
$ docker pull azul-zulu@sha256:2d5e4d0f25b43df20e8e2107d768a9748eaece2ae4aecd1dd9efead962c2c1c4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **79.8 MB (79799161 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:54223b00ea2c948a2c07915fe5ebd066468a7fc59aa1f39cb74de9a2ccbb7b2d`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:40:41 GMT
ARG REPO_HOST=repos.azul.com
# Sat, 19 Dec 2026 02:40:41 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:40:41 GMT
# ARGS: REPO_HOST=repos.azul.com
RUN set -eux &&     apt-get update &&     apt-get install -y --no-install-recommends gnupg ca-certificates curl &&     GNUPGHOME="$(mktemp -d)" &&     export GNUPGHOME &&     curl -fsSL https://repos.azul.com/azul-repo.key | gpg --batch --import &&     gpg --batch --export --armor '27BC 0C8C B3D8 1623 F59B  DADC B199 8361 219B D9C9' > /usr/share/keyrings/azul.pgp.asc &&     gpgconf --kill all &&     rm -rf "$GNUPGHOME" &&     echo "deb [signed-by=/usr/share/keyrings/azul.pgp.asc] https://$REPO_HOST/zulu/deb stable main" | tee /etc/apt/sources.list.d/zulu.list &&     printf 'Package: zulu8-*\nPin: version 8.0.514-1\nPin-Priority: 1001\n' > /etc/apt/preferences &&     apt-get update &&     apt-get -y --no-install-recommends install zulu8-jre &&     apt-get -y purge --auto-remove gnupg curl &&     apt-get dist-clean &&     java -version # buildkit
# Sat, 19 Dec 2026 02:40:41 GMT
ENV JAVA_HOME=/usr/lib/jvm/zulu8
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:620f55dabb8b88539c5b4afd71d4519b9906c95290418ec821ccbb639f7cf74c`  
		Last Modified: Sat, 19 Dec 2026 02:40:50 GMT  
		Size: 49.5 MB (49514870 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `azul-zulu:8-jre-debian13` - unknown; unknown

```console
$ docker pull azul-zulu@sha256:5b354dc116af6d2088d21c7d64e9984d88283ea67a557f99b1c897793a7f43ce
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.3 KB (9278 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0f4acd805f6d377e3aacce9f1fa188cb3593ffae29d3faf0505fbee4fae9a032`

```dockerfile
```

-	Layers:
	-	`sha256:eeedca2686cf26094cb0fb885dc9d941b133c68a4462834455ff5c5753c37bce`  
		Last Modified: Sat, 19 Dec 2026 02:40:48 GMT  
		Size: 9.3 KB (9278 bytes)  
		MIME: application/vnd.in-toto+json
