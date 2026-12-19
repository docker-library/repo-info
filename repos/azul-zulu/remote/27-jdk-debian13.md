## `azul-zulu:27-jdk-debian13`

```console
$ docker pull azul-zulu@sha256:4cc6bbc0c8197136377bc3fc224ac8054242cbe093ce3061b40c53c76b6892eb
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `azul-zulu:27-jdk-debian13` - linux; amd64

```console
$ docker pull azul-zulu@sha256:5d26c42a82d3588a70736f17305494a2530bb6ab89be3e95bb964ac864a83471
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **215.5 MB (215524573 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:620080e67f83f057be1148627fec704d2043db62f4509ed5d2be10a7e531c823`
-	Default Command: `["jshell"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:40:25 GMT
ARG REPO_HOST=repos.azul.com
# Sat, 19 Dec 2026 02:40:25 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:40:25 GMT
# ARGS: REPO_HOST=repos.azul.com
RUN set -eux &&     apt-get update &&     apt-get install -y --no-install-recommends gnupg ca-certificates curl &&     GNUPGHOME="$(mktemp -d)" &&     export GNUPGHOME &&     curl -fsSL https://repos.azul.com/azul-repo.key | gpg --batch --import &&     gpg --batch --export --armor '27BC 0C8C B3D8 1623 F59B  DADC B199 8361 219B D9C9' > /usr/share/keyrings/azul.pgp.asc &&     gpgconf --kill all &&     rm -rf "$GNUPGHOME" &&     echo "deb [signed-by=/usr/share/keyrings/azul.pgp.asc] https://$REPO_HOST/zulu/deb stable main" | tee /etc/apt/sources.list.d/zulu.list &&     printf 'Package: zulu27-*\nPin: version 27.0.1.1-1\nPin-Priority: 1001\n' > /etc/apt/preferences &&     apt-get update &&     apt-get -y --no-install-recommends install zulu27-jdk &&     apt-get -y purge --auto-remove gnupg curl &&     apt-get dist-clean &&     java -version # buildkit
# Sat, 19 Dec 2026 02:40:25 GMT
ENV JAVA_HOME=/usr/lib/jvm/zulu27
# Sat, 19 Dec 2026 02:40:25 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0dbe3014a2cee52132aba2a6254ccf0198eff68d91bbf899877836220aab5c3b`  
		Last Modified: Sat, 19 Dec 2026 02:40:42 GMT  
		Size: 185.6 MB (185594758 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `azul-zulu:27-jdk-debian13` - unknown; unknown

```console
$ docker pull azul-zulu@sha256:e23002aaafcdd88ce054c18c0b8229a2e68a9f66dcdcc3e04d6d9db6159c6188
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.5 KB (9508 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f1a183cd78964c54436cf0c7d71dbf3e522ba6e5d7af2962e2f38b13f6755ee3`

```dockerfile
```

-	Layers:
	-	`sha256:050cd6fd0f6552728b8b6a5e78ebbea584048836ee4a53bfd89544d04aae05e2`  
		Last Modified: Sat, 19 Dec 2026 02:40:38 GMT  
		Size: 9.5 KB (9508 bytes)  
		MIME: application/vnd.in-toto+json

### `azul-zulu:27-jdk-debian13` - linux; arm64 variant v8

```console
$ docker pull azul-zulu@sha256:1afafc547cf8572bf2831bb5bfab9a6b03e08df4955932448a03dba7e90fc6e9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **215.6 MB (215563519 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:810d1c6f10f44545f9d025a431d38c19358286e028a24ae56c626320e278375b`
-	Default Command: `["jshell"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:44:55 GMT
ARG REPO_HOST=repos.azul.com
# Sat, 19 Dec 2026 02:44:55 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:44:55 GMT
# ARGS: REPO_HOST=repos.azul.com
RUN set -eux &&     apt-get update &&     apt-get install -y --no-install-recommends gnupg ca-certificates curl &&     GNUPGHOME="$(mktemp -d)" &&     export GNUPGHOME &&     curl -fsSL https://repos.azul.com/azul-repo.key | gpg --batch --import &&     gpg --batch --export --armor '27BC 0C8C B3D8 1623 F59B  DADC B199 8361 219B D9C9' > /usr/share/keyrings/azul.pgp.asc &&     gpgconf --kill all &&     rm -rf "$GNUPGHOME" &&     echo "deb [signed-by=/usr/share/keyrings/azul.pgp.asc] https://$REPO_HOST/zulu/deb stable main" | tee /etc/apt/sources.list.d/zulu.list &&     printf 'Package: zulu27-*\nPin: version 27.0.1.1-1\nPin-Priority: 1001\n' > /etc/apt/preferences &&     apt-get update &&     apt-get -y --no-install-recommends install zulu27-jdk &&     apt-get -y purge --auto-remove gnupg curl &&     apt-get dist-clean &&     java -version # buildkit
# Sat, 19 Dec 2026 02:44:55 GMT
ENV JAVA_HOME=/usr/lib/jvm/zulu27
# Sat, 19 Dec 2026 02:44:55 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a4c6c68e51194f442ebe2d8eeb77def507e8e739072ffbd8d80be4cf89fe26b5`  
		Last Modified: Sat, 19 Dec 2026 02:45:14 GMT  
		Size: 185.3 MB (185279228 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `azul-zulu:27-jdk-debian13` - unknown; unknown

```console
$ docker pull azul-zulu@sha256:f9405dc106f58bc8f91a8553a0606f9dcf242a72614a4308daf996e7207e8169
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.6 KB (9626 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:089e5b8237dd93bcf59e0d962435905fa99b4fbedc1dba9e8f764f3c76488fa2`

```dockerfile
```

-	Layers:
	-	`sha256:808a5ac474bf00000cc1da601af4f9c63d570b5034777ed79f60ab294d7d2da4`  
		Last Modified: Sat, 19 Dec 2026 02:45:10 GMT  
		Size: 9.6 KB (9626 bytes)  
		MIME: application/vnd.in-toto+json
