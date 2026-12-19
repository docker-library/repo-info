## `azul-zulu:11-headless-debian13`

```console
$ docker pull azul-zulu@sha256:5d7454fdc4988529d64008cc64fb7b88449e9d734181562ff900fe820d268c8e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `azul-zulu:11-headless-debian13` - linux; amd64

```console
$ docker pull azul-zulu@sha256:6056ba8f7044d12a61adb041befdce31d8fae29c64daa2cd7c2f4e4f80ca0d6f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **175.2 MB (175170522 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6b11f3b2c36bb5bfd3732e671974bbc8ede1c724f07a3ef656077b185bebe7fd`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:36:07 GMT
ARG REPO_HOST=repos.azul.com
# Tue, 24 Nov 2026 04:36:07 GMT
ENV LANG=C.UTF-8
# Tue, 24 Nov 2026 04:36:07 GMT
# ARGS: REPO_HOST=repos.azul.com
RUN set -eux &&     apt-get update &&     apt-get install -y --no-install-recommends gnupg ca-certificates curl &&     GNUPGHOME="$(mktemp -d)" &&     export GNUPGHOME &&     curl -fsSL https://repos.azul.com/azul-repo.key | gpg --batch --import &&     gpg --batch --export --armor '27BC 0C8C B3D8 1623 F59B  DADC B199 8361 219B D9C9' > /usr/share/keyrings/azul.pgp.asc &&     gpgconf --kill all &&     rm -rf "$GNUPGHOME" &&     echo "deb [signed-by=/usr/share/keyrings/azul.pgp.asc] https://$REPO_HOST/zulu/deb stable main" | tee /etc/apt/sources.list.d/zulu.list &&     printf 'Package: zulu11-*\nPin: version 11.0.33.1-1\nPin-Priority: 1001\n' > /etc/apt/preferences &&     apt-get update &&     apt-get -y --no-install-recommends install zulu11-jdk-headless &&     apt-get -y purge --auto-remove gnupg curl &&     apt-get dist-clean &&     java -version # buildkit
# Tue, 24 Nov 2026 04:36:07 GMT
ENV JAVA_HOME=/usr/lib/jvm/zulu11
# Tue, 24 Nov 2026 04:36:07 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98e3ddc5739fbca3051667b0a988f6b711a31f67f26e6c34e1f4e76d585a9ba3`  
		Last Modified: Tue, 24 Nov 2026 04:36:21 GMT  
		Size: 145.3 MB (145328340 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `azul-zulu:11-headless-debian13` - unknown; unknown

```console
$ docker pull azul-zulu@sha256:965e372f2e94c61412451c86cce7db984a6ebb5899551e677cf93a280bd31048
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.3 KB (9308 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:79e70da062671e55887a21561163e4cabac91a6fb996286c6b6d98992d7fbcfd`

```dockerfile
```

-	Layers:
	-	`sha256:cd6f556113440b1194c03218f013bd629ec46eb813937ac57e8559757e991a95`  
		Last Modified: Tue, 24 Nov 2026 04:36:18 GMT  
		Size: 9.3 KB (9308 bytes)  
		MIME: application/vnd.in-toto+json

### `azul-zulu:11-headless-debian13` - linux; arm64 variant v8

```console
$ docker pull azul-zulu@sha256:b704385f072425480a7dc2f325ca8b991a7673b973208b92a702d905031d8364
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **175.3 MB (175254932 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8441038f7de2c2164db1eb5b926aa4229db28fb6c81f57cef0a3ec6c2afe24aa`
-	Default Command: `["jshell"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:41:32 GMT
ARG REPO_HOST=repos.azul.com
# Sat, 19 Dec 2026 02:41:32 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:41:32 GMT
# ARGS: REPO_HOST=repos.azul.com
RUN set -eux &&     apt-get update &&     apt-get install -y --no-install-recommends gnupg ca-certificates curl &&     GNUPGHOME="$(mktemp -d)" &&     export GNUPGHOME &&     curl -fsSL https://repos.azul.com/azul-repo.key | gpg --batch --import &&     gpg --batch --export --armor '27BC 0C8C B3D8 1623 F59B  DADC B199 8361 219B D9C9' > /usr/share/keyrings/azul.pgp.asc &&     gpgconf --kill all &&     rm -rf "$GNUPGHOME" &&     echo "deb [signed-by=/usr/share/keyrings/azul.pgp.asc] https://$REPO_HOST/zulu/deb stable main" | tee /etc/apt/sources.list.d/zulu.list &&     printf 'Package: zulu11-*\nPin: version 11.0.33.1-1\nPin-Priority: 1001\n' > /etc/apt/preferences &&     apt-get update &&     apt-get -y --no-install-recommends install zulu11-jdk-headless &&     apt-get -y purge --auto-remove gnupg curl &&     apt-get dist-clean &&     java -version # buildkit
# Sat, 19 Dec 2026 02:41:32 GMT
ENV JAVA_HOME=/usr/lib/jvm/zulu11
# Sat, 19 Dec 2026 02:41:32 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:95abce5844951c3193ea9230f43124d238c2098912da17937dd95546b862c34c`  
		Last Modified: Sat, 19 Dec 2026 02:41:46 GMT  
		Size: 145.0 MB (144970641 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `azul-zulu:11-headless-debian13` - unknown; unknown

```console
$ docker pull azul-zulu@sha256:775597a2272371bf6ebba2f5bbb67936bef5d5cd0093c501a407adda5b072f81
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.4 KB (9412 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:746e6a62de474b2debde5784db2a69ead760d6461aeed5940ccca4e35c9b624e`

```dockerfile
```

-	Layers:
	-	`sha256:256d63adc888d25458111ab52c8eda779f7b27b3ca1b9db589509faf0fa7afb1`  
		Last Modified: Sat, 19 Dec 2026 02:41:43 GMT  
		Size: 9.4 KB (9412 bytes)  
		MIME: application/vnd.in-toto+json
