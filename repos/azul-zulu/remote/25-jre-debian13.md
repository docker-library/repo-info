## `azul-zulu:25-jre-debian13`

```console
$ docker pull azul-zulu@sha256:392734c92c324ee9dde67136c3e077873c3cd217007bd321862a1dfcc2c365e3
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `azul-zulu:25-jre-debian13` - linux; amd64

```console
$ docker pull azul-zulu@sha256:cebc05be3281dddf12fc414f8231e2a7429f0376869ee495e9ffef6304fa2916
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **120.5 MB (120523975 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8092cc7df9cec528a25679f027c755bfd5233f3bb61be5f2026277f59c9fcfed`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:39:31 GMT
ARG REPO_HOST=repos.azul.com
# Sat, 19 Dec 2026 02:39:31 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:39:31 GMT
# ARGS: REPO_HOST=repos.azul.com
RUN set -eux &&     apt-get update &&     apt-get install -y --no-install-recommends gnupg ca-certificates curl &&     GNUPGHOME="$(mktemp -d)" &&     export GNUPGHOME &&     curl -fsSL https://repos.azul.com/azul-repo.key | gpg --batch --import &&     gpg --batch --export --armor '27BC 0C8C B3D8 1623 F59B  DADC B199 8361 219B D9C9' > /usr/share/keyrings/azul.pgp.asc &&     gpgconf --kill all &&     rm -rf "$GNUPGHOME" &&     echo "deb [signed-by=/usr/share/keyrings/azul.pgp.asc] https://$REPO_HOST/zulu/deb stable main" | tee /etc/apt/sources.list.d/zulu.list &&     printf 'Package: zulu25-*\nPin: version 25.0.5.1-1\nPin-Priority: 1001\n' > /etc/apt/preferences &&     apt-get update &&     apt-get -y --no-install-recommends install zulu25-jre &&     apt-get -y purge --auto-remove gnupg curl &&     apt-get dist-clean &&     java -version # buildkit
# Sat, 19 Dec 2026 02:39:31 GMT
ENV JAVA_HOME=/usr/lib/jvm/zulu25
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e5c888288e7414de9cd02bae0bcaecc9ca3c3aba905936185c71db0a0e81a4a0`  
		Last Modified: Sat, 19 Dec 2026 02:39:44 GMT  
		Size: 90.6 MB (90594160 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `azul-zulu:25-jre-debian13` - unknown; unknown

```console
$ docker pull azul-zulu@sha256:1ad2ce399347df66f49b32c5cf7ea904be35e21e2669385bab1068d64c931ee9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.2 KB (9197 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:191446d3bc82dc6e2c0ed2da46d51bafe46a80d03cd38eaac58e54a01487c436`

```dockerfile
```

-	Layers:
	-	`sha256:d9d806133cef1cc3a29d446edb5f9901f7dc3f56243fcf952c01a5436622f624`  
		Last Modified: Sat, 19 Dec 2026 02:39:42 GMT  
		Size: 9.2 KB (9197 bytes)  
		MIME: application/vnd.in-toto+json

### `azul-zulu:25-jre-debian13` - linux; arm64 variant v8

```console
$ docker pull azul-zulu@sha256:e45877f09470a59ccdc62f81e9ccc533f68a02a7a8452214658c0f058ee58167
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **120.4 MB (120449565 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:50df10e10e628aa0c47dc89853cc3ba9871142714198af78ae599e8ded54a977`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:44:08 GMT
ARG REPO_HOST=repos.azul.com
# Sat, 19 Dec 2026 02:44:08 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:44:08 GMT
# ARGS: REPO_HOST=repos.azul.com
RUN set -eux &&     apt-get update &&     apt-get install -y --no-install-recommends gnupg ca-certificates curl &&     GNUPGHOME="$(mktemp -d)" &&     export GNUPGHOME &&     curl -fsSL https://repos.azul.com/azul-repo.key | gpg --batch --import &&     gpg --batch --export --armor '27BC 0C8C B3D8 1623 F59B  DADC B199 8361 219B D9C9' > /usr/share/keyrings/azul.pgp.asc &&     gpgconf --kill all &&     rm -rf "$GNUPGHOME" &&     echo "deb [signed-by=/usr/share/keyrings/azul.pgp.asc] https://$REPO_HOST/zulu/deb stable main" | tee /etc/apt/sources.list.d/zulu.list &&     printf 'Package: zulu25-*\nPin: version 25.0.5.1-1\nPin-Priority: 1001\n' > /etc/apt/preferences &&     apt-get update &&     apt-get -y --no-install-recommends install zulu25-jre &&     apt-get -y purge --auto-remove gnupg curl &&     apt-get dist-clean &&     java -version # buildkit
# Sat, 19 Dec 2026 02:44:08 GMT
ENV JAVA_HOME=/usr/lib/jvm/zulu25
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c30c26f6edb9ed46872dd49b9ceb55f907f2e626180479ed29c214609fdb86b7`  
		Last Modified: Sat, 19 Dec 2026 02:44:22 GMT  
		Size: 90.2 MB (90165274 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `azul-zulu:25-jre-debian13` - unknown; unknown

```console
$ docker pull azul-zulu@sha256:b51958ea12156a91f8298d640aab98ee134485a3da9863f91e509819d473e55f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.3 KB (9301 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:488ce5e6b4abd82cbd894c0cecea2bc79cddbfe9db91a75ce30ce08652d1c147`

```dockerfile
```

-	Layers:
	-	`sha256:47978070a6307a1fe63b72e1d89b75a942f1e8fb36611cfc76d04e95342b0b26`  
		Last Modified: Sat, 19 Dec 2026 02:44:19 GMT  
		Size: 9.3 KB (9301 bytes)  
		MIME: application/vnd.in-toto+json
