## `azul-zulu:11-jdk-debian13`

```console
$ docker pull azul-zulu@sha256:5949c1a936cd0bcab78d97c0fea630a6aa32e6ad9dddf7450dbd9eff73a8e411
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `azul-zulu:11-jdk-debian13` - linux; amd64

```console
$ docker pull azul-zulu@sha256:16d12add976e2a49f24df1d042fc59b582d7bd0f5b45be4d134093394404577b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **177.6 MB (177564189 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:683cc99b92a3f2385fda038671287a1f0b255f856805dd5e9f27040a469ac642`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:35:42 GMT
ARG REPO_HOST=repos.azul.com
# Tue, 24 Nov 2026 04:35:42 GMT
ENV LANG=C.UTF-8
# Tue, 24 Nov 2026 04:35:42 GMT
# ARGS: REPO_HOST=repos.azul.com
RUN set -eux &&     apt-get update &&     apt-get install -y --no-install-recommends gnupg ca-certificates curl &&     GNUPGHOME="$(mktemp -d)" &&     export GNUPGHOME &&     curl -fsSL https://repos.azul.com/azul-repo.key | gpg --batch --import &&     gpg --batch --export --armor '27BC 0C8C B3D8 1623 F59B  DADC B199 8361 219B D9C9' > /usr/share/keyrings/azul.pgp.asc &&     gpgconf --kill all &&     rm -rf "$GNUPGHOME" &&     echo "deb [signed-by=/usr/share/keyrings/azul.pgp.asc] https://$REPO_HOST/zulu/deb stable main" | tee /etc/apt/sources.list.d/zulu.list &&     printf 'Package: zulu11-*\nPin: version 11.0.33.1-1\nPin-Priority: 1001\n' > /etc/apt/preferences &&     apt-get update &&     apt-get -y --no-install-recommends install zulu11-jdk &&     apt-get -y purge --auto-remove gnupg curl &&     apt-get dist-clean &&     java -version # buildkit
# Tue, 24 Nov 2026 04:35:42 GMT
ENV JAVA_HOME=/usr/lib/jvm/zulu11
# Tue, 24 Nov 2026 04:35:42 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d8d33dfd496cbf820b6d0d91cf2938df0a64a6486e8758f23b2d1fd4173bb9c2`  
		Last Modified: Tue, 24 Nov 2026 04:35:56 GMT  
		Size: 147.7 MB (147722007 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `azul-zulu:11-jdk-debian13` - unknown; unknown

```console
$ docker pull azul-zulu@sha256:17f7f1528923b345a4e3769fbe5eb1eb89dda65fce8859746797a2c5d169a04f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.5 KB (9517 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:abcac5875efb57db5e8982762350da7e874e188d1965d17708fcba413bc43a4b`

```dockerfile
```

-	Layers:
	-	`sha256:b6f4cec9405a9a0c0e49036a9766ffcdc11f568d1a7b560679455c82a0810cc1`  
		Last Modified: Tue, 24 Nov 2026 04:35:52 GMT  
		Size: 9.5 KB (9517 bytes)  
		MIME: application/vnd.in-toto+json

### `azul-zulu:11-jdk-debian13` - linux; arm64 variant v8

```console
$ docker pull azul-zulu@sha256:dfba7c508ccf8e31f5354f25e2fd2c8c9c8c21ea7ccbac38979dae21269e20d0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **177.6 MB (177640891 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:702e662d18af5b1b45bde88e6c2b7012df5f916f79fd7b48335296cdd3c6722a`
-	Default Command: `["jshell"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:41:22 GMT
ARG REPO_HOST=repos.azul.com
# Sat, 19 Dec 2026 02:41:22 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:41:22 GMT
# ARGS: REPO_HOST=repos.azul.com
RUN set -eux &&     apt-get update &&     apt-get install -y --no-install-recommends gnupg ca-certificates curl &&     GNUPGHOME="$(mktemp -d)" &&     export GNUPGHOME &&     curl -fsSL https://repos.azul.com/azul-repo.key | gpg --batch --import &&     gpg --batch --export --armor '27BC 0C8C B3D8 1623 F59B  DADC B199 8361 219B D9C9' > /usr/share/keyrings/azul.pgp.asc &&     gpgconf --kill all &&     rm -rf "$GNUPGHOME" &&     echo "deb [signed-by=/usr/share/keyrings/azul.pgp.asc] https://$REPO_HOST/zulu/deb stable main" | tee /etc/apt/sources.list.d/zulu.list &&     printf 'Package: zulu11-*\nPin: version 11.0.33.1-1\nPin-Priority: 1001\n' > /etc/apt/preferences &&     apt-get update &&     apt-get -y --no-install-recommends install zulu11-jdk &&     apt-get -y purge --auto-remove gnupg curl &&     apt-get dist-clean &&     java -version # buildkit
# Sat, 19 Dec 2026 02:41:22 GMT
ENV JAVA_HOME=/usr/lib/jvm/zulu11
# Sat, 19 Dec 2026 02:41:22 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dcae38408939c02aa7d992e4b0a725b90aa4b68d4baf4db338bddeb5dcddf007`  
		Last Modified: Sat, 19 Dec 2026 02:41:36 GMT  
		Size: 147.4 MB (147356600 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `azul-zulu:11-jdk-debian13` - unknown; unknown

```console
$ docker pull azul-zulu@sha256:4f098cc7a5bbe1a6f1ddce002c21fd3f0dd6c087122749c777aa6e8b65136a78
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.6 KB (9633 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7d27ffb4a013c820ddcd68574036910bcc8472306800a095db5bad60b2a7fc26`

```dockerfile
```

-	Layers:
	-	`sha256:4e7bf58146692a61960565603cca6562a2d944f2c62a37d5ec4440706ade7676`  
		Last Modified: Sat, 19 Dec 2026 02:41:33 GMT  
		Size: 9.6 KB (9633 bytes)  
		MIME: application/vnd.in-toto+json
