## `azul-zulu:8-jdk-debian13`

```console
$ docker pull azul-zulu@sha256:59e8361c8116f30f7d7c85bbd791b5e4a96ecc419a998a85b7c19921d3a62600
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `azul-zulu:8-jdk-debian13` - linux; amd64

```console
$ docker pull azul-zulu@sha256:cbedec430790e283afbca6e4ee4d529f6cb2e275c780a6bcd676cd8908b78543
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **91.4 MB (91408145 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ad0eca414471843fd0bbd72674f678259f7a8d356bea5c0a9146adfbc20c2ec9`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:35:41 GMT
ARG REPO_HOST=repos.azul.com
# Sat, 19 Dec 2026 02:35:41 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:35:41 GMT
# ARGS: REPO_HOST=repos.azul.com
RUN set -eux &&     apt-get update &&     apt-get install -y --no-install-recommends gnupg ca-certificates curl &&     GNUPGHOME="$(mktemp -d)" &&     export GNUPGHOME &&     curl -fsSL https://repos.azul.com/azul-repo.key | gpg --batch --import &&     gpg --batch --export --armor '27BC 0C8C B3D8 1623 F59B  DADC B199 8361 219B D9C9' > /usr/share/keyrings/azul.pgp.asc &&     gpgconf --kill all &&     rm -rf "$GNUPGHOME" &&     echo "deb [signed-by=/usr/share/keyrings/azul.pgp.asc] https://$REPO_HOST/zulu/deb stable main" | tee /etc/apt/sources.list.d/zulu.list &&     printf 'Package: zulu8-*\nPin: version 8.0.514-1\nPin-Priority: 1001\n' > /etc/apt/preferences &&     apt-get update &&     apt-get -y --no-install-recommends install zulu8-jdk &&     apt-get -y purge --auto-remove gnupg curl &&     apt-get dist-clean &&     java -version # buildkit
# Sat, 19 Dec 2026 02:35:41 GMT
ENV JAVA_HOME=/usr/lib/jvm/zulu8
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d9e8e7260948c9d145407ed3eab8ad39acc571d4a79414af65e6b02b7f5b210`  
		Last Modified: Sat, 19 Dec 2026 02:35:51 GMT  
		Size: 61.5 MB (61478330 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `azul-zulu:8-jdk-debian13` - unknown; unknown

```console
$ docker pull azul-zulu@sha256:5e2b830a2aad00502839567161864741d73214cd83eb9010dd3d83cf8f3c5c1b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.5 KB (9468 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a758e97b58e0aa3569bdce75c79f767c47c920c69d512a376fed68656b807cb8`

```dockerfile
```

-	Layers:
	-	`sha256:4794b5050af10f895d7d4bc9c5053315656e9ba21187d5734895802903791b88`  
		Last Modified: Sat, 19 Dec 2026 02:35:49 GMT  
		Size: 9.5 KB (9468 bytes)  
		MIME: application/vnd.in-toto+json

### `azul-zulu:8-jdk-debian13` - linux; arm64 variant v8

```console
$ docker pull azul-zulu@sha256:74a201652c53516fbe5921580548239ecc752ae80d0c09bc317e77ac1aabe9dd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **92.1 MB (92101294 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:78b7cc9a44064709f37ea5b813b1fe41cf61ec2e626647c88641ed9463ab6968`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:40:06 GMT
ARG REPO_HOST=repos.azul.com
# Sat, 19 Dec 2026 02:40:06 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:40:06 GMT
# ARGS: REPO_HOST=repos.azul.com
RUN set -eux &&     apt-get update &&     apt-get install -y --no-install-recommends gnupg ca-certificates curl &&     GNUPGHOME="$(mktemp -d)" &&     export GNUPGHOME &&     curl -fsSL https://repos.azul.com/azul-repo.key | gpg --batch --import &&     gpg --batch --export --armor '27BC 0C8C B3D8 1623 F59B  DADC B199 8361 219B D9C9' > /usr/share/keyrings/azul.pgp.asc &&     gpgconf --kill all &&     rm -rf "$GNUPGHOME" &&     echo "deb [signed-by=/usr/share/keyrings/azul.pgp.asc] https://$REPO_HOST/zulu/deb stable main" | tee /etc/apt/sources.list.d/zulu.list &&     printf 'Package: zulu8-*\nPin: version 8.0.514-1\nPin-Priority: 1001\n' > /etc/apt/preferences &&     apt-get update &&     apt-get -y --no-install-recommends install zulu8-jdk &&     apt-get -y purge --auto-remove gnupg curl &&     apt-get dist-clean &&     java -version # buildkit
# Sat, 19 Dec 2026 02:40:06 GMT
ENV JAVA_HOME=/usr/lib/jvm/zulu8
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a10e9e0af478f79bbf1345675c008d28d1878fe8715333788ee6b227d43678a6`  
		Last Modified: Sat, 19 Dec 2026 02:40:16 GMT  
		Size: 61.8 MB (61817003 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `azul-zulu:8-jdk-debian13` - unknown; unknown

```console
$ docker pull azul-zulu@sha256:ea2da056db5be30b768934e284e300f289dfffded179d67ef0a8e796f1e64dbb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.6 KB (9584 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9238aac7218286efdf03a612f286465acd25376a776d075d403c0264d0941721`

```dockerfile
```

-	Layers:
	-	`sha256:8efeed14a0980f3fbec436c59117cb3304018630653e0cc4bba44655ab92042f`  
		Last Modified: Sat, 19 Dec 2026 02:40:14 GMT  
		Size: 9.6 KB (9584 bytes)  
		MIME: application/vnd.in-toto+json
