## `azul-zulu:11-jre-headless-debian13`

```console
$ docker pull azul-zulu@sha256:a042b97471ae7de5dc5bde58630b17b637293c675644487b716d23a8aca9125a
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `azul-zulu:11-jre-headless-debian13` - linux; amd64

```console
$ docker pull azul-zulu@sha256:3c6cade11b440c64cd913f1e653f5b01e852f76c102e2e2dffc0c288c344f6c9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **94.6 MB (94564517 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3edca03b8ef68d97382881c41390d4a76941e1c186107760b30743dfdfe36a87`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:37:45 GMT
ARG REPO_HOST=repos.azul.com
# Sat, 19 Dec 2026 02:37:45 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:37:45 GMT
# ARGS: REPO_HOST=repos.azul.com
RUN set -eux &&     apt-get update &&     apt-get install -y --no-install-recommends gnupg ca-certificates curl &&     GNUPGHOME="$(mktemp -d)" &&     export GNUPGHOME &&     curl -fsSL https://repos.azul.com/azul-repo.key | gpg --batch --import &&     gpg --batch --export --armor '27BC 0C8C B3D8 1623 F59B  DADC B199 8361 219B D9C9' > /usr/share/keyrings/azul.pgp.asc &&     gpgconf --kill all &&     rm -rf "$GNUPGHOME" &&     echo "deb [signed-by=/usr/share/keyrings/azul.pgp.asc] https://$REPO_HOST/zulu/deb stable main" | tee /etc/apt/sources.list.d/zulu.list &&     printf 'Package: zulu11-*\nPin: version 11.0.33.1-1\nPin-Priority: 1001\n' > /etc/apt/preferences &&     apt-get update &&     apt-get -y --no-install-recommends install zulu11-jre-headless &&     apt-get -y purge --auto-remove gnupg curl &&     apt-get dist-clean &&     java -version # buildkit
# Sat, 19 Dec 2026 02:37:45 GMT
ENV JAVA_HOME=/usr/lib/jvm/zulu11
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4424c8c3f993790b863f696790a851951cc6ec578c8c4776c6008ade80781e72`  
		Last Modified: Sat, 19 Dec 2026 02:37:56 GMT  
		Size: 64.6 MB (64634702 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `azul-zulu:11-jre-headless-debian13` - unknown; unknown

```console
$ docker pull azul-zulu@sha256:97792611039e91e7cf523f5f9eebb1fb5cba1b114c687caa8735b1d17ee1a9c1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.3 KB (9311 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:30f51ef6a85a80073ac3159e6d45988b7544227185a870c65fb8be4d789df9eb`

```dockerfile
```

-	Layers:
	-	`sha256:ad2414fda5601c46b0cf73405e132564a0e5985452ea8491ffc2f2a5c04e4f5b`  
		Last Modified: Sat, 19 Dec 2026 02:37:54 GMT  
		Size: 9.3 KB (9311 bytes)  
		MIME: application/vnd.in-toto+json

### `azul-zulu:11-jre-headless-debian13` - linux; arm64 variant v8

```console
$ docker pull azul-zulu@sha256:7159321bb228717f1dfb5a25b84346d56f507a28024b6a8339784a51c000e4eb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **94.7 MB (94745774 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5c19f0108e511b3e079282ddb6c84d8aeee252b1ec3f19e0ecdfda2069382718`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:42:12 GMT
ARG REPO_HOST=repos.azul.com
# Sat, 19 Dec 2026 02:42:12 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:42:12 GMT
# ARGS: REPO_HOST=repos.azul.com
RUN set -eux &&     apt-get update &&     apt-get install -y --no-install-recommends gnupg ca-certificates curl &&     GNUPGHOME="$(mktemp -d)" &&     export GNUPGHOME &&     curl -fsSL https://repos.azul.com/azul-repo.key | gpg --batch --import &&     gpg --batch --export --armor '27BC 0C8C B3D8 1623 F59B  DADC B199 8361 219B D9C9' > /usr/share/keyrings/azul.pgp.asc &&     gpgconf --kill all &&     rm -rf "$GNUPGHOME" &&     echo "deb [signed-by=/usr/share/keyrings/azul.pgp.asc] https://$REPO_HOST/zulu/deb stable main" | tee /etc/apt/sources.list.d/zulu.list &&     printf 'Package: zulu11-*\nPin: version 11.0.33.1-1\nPin-Priority: 1001\n' > /etc/apt/preferences &&     apt-get update &&     apt-get -y --no-install-recommends install zulu11-jre-headless &&     apt-get -y purge --auto-remove gnupg curl &&     apt-get dist-clean &&     java -version # buildkit
# Sat, 19 Dec 2026 02:42:12 GMT
ENV JAVA_HOME=/usr/lib/jvm/zulu11
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ccbc41ba46857bfe5e70a9975080efbba3de1f6c3d303c2dd605d11866f352c`  
		Last Modified: Sat, 19 Dec 2026 02:42:23 GMT  
		Size: 64.5 MB (64461483 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `azul-zulu:11-jre-headless-debian13` - unknown; unknown

```console
$ docker pull azul-zulu@sha256:12e1e4e271982695826c4b007f4dc98f9151ebbc83d26cbd875dc4ba0fcd9a29
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.4 KB (9415 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:de7cd2d818499180cb48767e263dd4a3af54497626831ae7fd32fa8ec4dfb9d8`

```dockerfile
```

-	Layers:
	-	`sha256:948d13818be1d88b3ac9a9b6b9f773a6c6f5289b94f38b08a335d7ff87fbb056`  
		Last Modified: Sat, 19 Dec 2026 02:42:21 GMT  
		Size: 9.4 KB (9415 bytes)  
		MIME: application/vnd.in-toto+json
