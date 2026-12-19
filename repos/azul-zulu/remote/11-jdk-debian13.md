## `azul-zulu:11-jdk-debian13`

```console
$ docker pull azul-zulu@sha256:9da6ecd2d6a7de1c4386ccf6e09ebffd6ba42f4715340da99e1e8cf550bfde3e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `azul-zulu:11-jdk-debian13` - linux; amd64

```console
$ docker pull azul-zulu@sha256:ec6740ab088e0f2c174263c02abe3179d6b0473ea1fb79be9f4d9752b6797dac
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **177.6 MB (177611647 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eea32b1afe4e0d3e488e848f0d05f126530ea21138498a04ab6a2e78b2ca8b36`
-	Default Command: `["jshell"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:36:50 GMT
ARG REPO_HOST=repos.azul.com
# Sat, 19 Dec 2026 02:36:50 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:36:50 GMT
# ARGS: REPO_HOST=repos.azul.com
RUN set -eux &&     apt-get update &&     apt-get install -y --no-install-recommends gnupg ca-certificates curl &&     GNUPGHOME="$(mktemp -d)" &&     export GNUPGHOME &&     curl -fsSL https://repos.azul.com/azul-repo.key | gpg --batch --import &&     gpg --batch --export --armor '27BC 0C8C B3D8 1623 F59B  DADC B199 8361 219B D9C9' > /usr/share/keyrings/azul.pgp.asc &&     gpgconf --kill all &&     rm -rf "$GNUPGHOME" &&     echo "deb [signed-by=/usr/share/keyrings/azul.pgp.asc] https://$REPO_HOST/zulu/deb stable main" | tee /etc/apt/sources.list.d/zulu.list &&     printf 'Package: zulu11-*\nPin: version 11.0.33.1-1\nPin-Priority: 1001\n' > /etc/apt/preferences &&     apt-get update &&     apt-get -y --no-install-recommends install zulu11-jdk &&     apt-get -y purge --auto-remove gnupg curl &&     apt-get dist-clean &&     java -version # buildkit
# Sat, 19 Dec 2026 02:36:50 GMT
ENV JAVA_HOME=/usr/lib/jvm/zulu11
# Sat, 19 Dec 2026 02:36:50 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6e075715501ee5238f8575aa27cc3514034939c368cf19a1b64bdef8cba66e59`  
		Last Modified: Sat, 19 Dec 2026 02:37:04 GMT  
		Size: 147.7 MB (147681832 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `azul-zulu:11-jdk-debian13` - unknown; unknown

```console
$ docker pull azul-zulu@sha256:3457f9bf3c760496838f75b875b17b43991c7aebdf8b0de7ac199e6c23c04d6e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.5 KB (9517 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:26f67c9ca88fb0f17cf5fd269476999592287189e93c8fe7de2980a56d18ed2b`

```dockerfile
```

-	Layers:
	-	`sha256:5cd93955f2d74b47a753c655765cc6d94969514e52f668da23b26cd0a628c874`  
		Last Modified: Sat, 19 Dec 2026 02:37:00 GMT  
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
