## `azul-zulu:21-headless-debian`

```console
$ docker pull azul-zulu@sha256:f52804708335e123dc2c196f942287c6fae76e6070fe21d3800c55be45bd25fb
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `azul-zulu:21-headless-debian` - linux; amd64

```console
$ docker pull azul-zulu@sha256:48909d3f9c7e6622c0c9f6d263cac9d22e63b1f5311a4fc234ff20ce5706e197
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **193.0 MB (192981544 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8b8007107bc537d2f2c89cb2b0fbd11bbc7ed89a55c4f9e53d8d8d4a3a2a92a2`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:37:37 GMT
ARG REPO_HOST=repos.azul.com
# Tue, 24 Nov 2026 04:37:37 GMT
ENV LANG=C.UTF-8
# Tue, 24 Nov 2026 04:37:37 GMT
# ARGS: REPO_HOST=repos.azul.com
RUN set -eux &&     apt-get update &&     apt-get install -y --no-install-recommends gnupg ca-certificates curl &&     GNUPGHOME="$(mktemp -d)" &&     export GNUPGHOME &&     curl -fsSL https://repos.azul.com/azul-repo.key | gpg --batch --import &&     gpg --batch --export --armor '27BC 0C8C B3D8 1623 F59B  DADC B199 8361 219B D9C9' > /usr/share/keyrings/azul.pgp.asc &&     gpgconf --kill all &&     rm -rf "$GNUPGHOME" &&     echo "deb [signed-by=/usr/share/keyrings/azul.pgp.asc] https://$REPO_HOST/zulu/deb stable main" | tee /etc/apt/sources.list.d/zulu.list &&     printf 'Package: zulu21-*\nPin: version 21.0.13.1-1\nPin-Priority: 1001\n' > /etc/apt/preferences &&     apt-get update &&     apt-get -y --no-install-recommends install zulu21-jdk-headless &&     apt-get -y purge --auto-remove gnupg curl &&     apt-get dist-clean &&     java -version # buildkit
# Tue, 24 Nov 2026 04:37:37 GMT
ENV JAVA_HOME=/usr/lib/jvm/zulu21
# Tue, 24 Nov 2026 04:37:37 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e49f259183651dafe6b54d6c1dd15d612e213a68654867e4c6c5f9a8b09cee6c`  
		Last Modified: Tue, 24 Nov 2026 04:37:52 GMT  
		Size: 163.1 MB (163139362 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `azul-zulu:21-headless-debian` - unknown; unknown

```console
$ docker pull azul-zulu@sha256:f2c3281a2d7a7ddc40b1645e3d55cb79d45ff4fb3c02bcf9a8fda1c4ef6fdef8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.3 KB (9308 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:338e8add362c7284111772e9aa0aeab7d016b1762e7f6351421007b874b7ce89`

```dockerfile
```

-	Layers:
	-	`sha256:2dda7b74347cafed5321eeb4a088b439c86916b2c75f41042709d799610ce401`  
		Last Modified: Tue, 24 Nov 2026 04:37:48 GMT  
		Size: 9.3 KB (9308 bytes)  
		MIME: application/vnd.in-toto+json

### `azul-zulu:21-headless-debian` - linux; arm64 variant v8

```console
$ docker pull azul-zulu@sha256:c927a38e6d4babbe8769cbbf5ae7fed5fb004227ff9344337f95245fea12fca5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **192.7 MB (192689246 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:07912f16d81f60ac89612ddaffe1e0eef356b1f279db7d70a35637303010a8ae`
-	Default Command: `["jshell"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:43:30 GMT
ARG REPO_HOST=repos.azul.com
# Sat, 19 Dec 2026 02:43:30 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:43:30 GMT
# ARGS: REPO_HOST=repos.azul.com
RUN set -eux &&     apt-get update &&     apt-get install -y --no-install-recommends gnupg ca-certificates curl &&     GNUPGHOME="$(mktemp -d)" &&     export GNUPGHOME &&     curl -fsSL https://repos.azul.com/azul-repo.key | gpg --batch --import &&     gpg --batch --export --armor '27BC 0C8C B3D8 1623 F59B  DADC B199 8361 219B D9C9' > /usr/share/keyrings/azul.pgp.asc &&     gpgconf --kill all &&     rm -rf "$GNUPGHOME" &&     echo "deb [signed-by=/usr/share/keyrings/azul.pgp.asc] https://$REPO_HOST/zulu/deb stable main" | tee /etc/apt/sources.list.d/zulu.list &&     printf 'Package: zulu21-*\nPin: version 21.0.13.1-1\nPin-Priority: 1001\n' > /etc/apt/preferences &&     apt-get update &&     apt-get -y --no-install-recommends install zulu21-jdk-headless &&     apt-get -y purge --auto-remove gnupg curl &&     apt-get dist-clean &&     java -version # buildkit
# Sat, 19 Dec 2026 02:43:30 GMT
ENV JAVA_HOME=/usr/lib/jvm/zulu21
# Sat, 19 Dec 2026 02:43:30 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd6497a16f804cef6c55cf2c68c5ed732717f3cf1ae45a5e7d1c575db8c4054b`  
		Last Modified: Sat, 19 Dec 2026 02:43:46 GMT  
		Size: 162.4 MB (162404955 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `azul-zulu:21-headless-debian` - unknown; unknown

```console
$ docker pull azul-zulu@sha256:d045454c909d85f7efdd2d57f0fd32c1470cb77432074e100bf39b28f0382b91
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.4 KB (9411 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d762524cdb8dc0a196c3236ff5d50d3a412f426d092ac978dbc89a6e7ef05b33`

```dockerfile
```

-	Layers:
	-	`sha256:5c1a785731a9ff1698de49ed2b93af379a1b77124e8abe742e3a686aae4da68e`  
		Last Modified: Sat, 19 Dec 2026 02:43:43 GMT  
		Size: 9.4 KB (9411 bytes)  
		MIME: application/vnd.in-toto+json
