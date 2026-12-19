## `azul-zulu:21-headless-debian13`

```console
$ docker pull azul-zulu@sha256:df11021bc940d0ff16a37facf97989e2866df33a6a82f016edc3e174d8ac72ea
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `azul-zulu:21-headless-debian13` - linux; amd64

```console
$ docker pull azul-zulu@sha256:b68dc7a8d62ae6dd7dd6bc601208b06b71eda54559400dda1664f7f0e5dae835
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **193.0 MB (193028866 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:92f8654b5c9c36e7307aa3798855a08ab8c98cf66f83d310959e1e68eaf00419`
-	Default Command: `["jshell"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:38:50 GMT
ARG REPO_HOST=repos.azul.com
# Sat, 19 Dec 2026 02:38:50 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:38:50 GMT
# ARGS: REPO_HOST=repos.azul.com
RUN set -eux &&     apt-get update &&     apt-get install -y --no-install-recommends gnupg ca-certificates curl &&     GNUPGHOME="$(mktemp -d)" &&     export GNUPGHOME &&     curl -fsSL https://repos.azul.com/azul-repo.key | gpg --batch --import &&     gpg --batch --export --armor '27BC 0C8C B3D8 1623 F59B  DADC B199 8361 219B D9C9' > /usr/share/keyrings/azul.pgp.asc &&     gpgconf --kill all &&     rm -rf "$GNUPGHOME" &&     echo "deb [signed-by=/usr/share/keyrings/azul.pgp.asc] https://$REPO_HOST/zulu/deb stable main" | tee /etc/apt/sources.list.d/zulu.list &&     printf 'Package: zulu21-*\nPin: version 21.0.13.1-1\nPin-Priority: 1001\n' > /etc/apt/preferences &&     apt-get update &&     apt-get -y --no-install-recommends install zulu21-jdk-headless &&     apt-get -y purge --auto-remove gnupg curl &&     apt-get dist-clean &&     java -version # buildkit
# Sat, 19 Dec 2026 02:38:50 GMT
ENV JAVA_HOME=/usr/lib/jvm/zulu21
# Sat, 19 Dec 2026 02:38:50 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8aad1baf5c648844cf5bbf4ff2c066c887273b230031a014af72ca008afb4528`  
		Last Modified: Sat, 19 Dec 2026 02:39:06 GMT  
		Size: 163.1 MB (163099051 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `azul-zulu:21-headless-debian13` - unknown; unknown

```console
$ docker pull azul-zulu@sha256:311cfe97a8fd968e87cff28965d9efe93165b36dbc1f229b3e4f19dc4c5a19a1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.3 KB (9307 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:90223ccf68c1e8bdbed7e8f362585d5f4c72e1af37e9074fa9fb3400a3fded55`

```dockerfile
```

-	Layers:
	-	`sha256:03df9007d6f9e2b4b0b45a0134505fc8b4710ecda34a66dc62f1dbbc44ee0a11`  
		Last Modified: Sat, 19 Dec 2026 02:39:02 GMT  
		Size: 9.3 KB (9307 bytes)  
		MIME: application/vnd.in-toto+json

### `azul-zulu:21-headless-debian13` - linux; arm64 variant v8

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

### `azul-zulu:21-headless-debian13` - unknown; unknown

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
