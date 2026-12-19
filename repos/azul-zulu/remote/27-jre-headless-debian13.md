## `azul-zulu:27-jre-headless-debian13`

```console
$ docker pull azul-zulu@sha256:6f10135274d0909439b97a28a36153551918948e6f0e2d13f455b1f58f35647f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `azul-zulu:27-jre-headless-debian13` - linux; amd64

```console
$ docker pull azul-zulu@sha256:a8d8a680a54f097175ef4d70781b6064f94f69b5ddeebe0ca66e8cae7839fa82
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **119.0 MB (118984181 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3109b46a738ba29e0cab840daf9519b435da243092772e7ea7c4530714c0f86b`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:40:45 GMT
ARG REPO_HOST=repos.azul.com
# Sat, 19 Dec 2026 02:40:45 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:40:45 GMT
# ARGS: REPO_HOST=repos.azul.com
RUN set -eux &&     apt-get update &&     apt-get install -y --no-install-recommends gnupg ca-certificates curl &&     GNUPGHOME="$(mktemp -d)" &&     export GNUPGHOME &&     curl -fsSL https://repos.azul.com/azul-repo.key | gpg --batch --import &&     gpg --batch --export --armor '27BC 0C8C B3D8 1623 F59B  DADC B199 8361 219B D9C9' > /usr/share/keyrings/azul.pgp.asc &&     gpgconf --kill all &&     rm -rf "$GNUPGHOME" &&     echo "deb [signed-by=/usr/share/keyrings/azul.pgp.asc] https://$REPO_HOST/zulu/deb stable main" | tee /etc/apt/sources.list.d/zulu.list &&     printf 'Package: zulu27-*\nPin: version 27.0.1.1-1\nPin-Priority: 1001\n' > /etc/apt/preferences &&     apt-get update &&     apt-get -y --no-install-recommends install zulu27-jre-headless &&     apt-get -y purge --auto-remove gnupg curl &&     apt-get dist-clean &&     java -version # buildkit
# Sat, 19 Dec 2026 02:40:45 GMT
ENV JAVA_HOME=/usr/lib/jvm/zulu27
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:43089355a27ef1da248e74d7f8ee0fbcd0502ab9a141adee55777f2f55fee33e`  
		Last Modified: Sat, 19 Dec 2026 02:40:57 GMT  
		Size: 89.1 MB (89054366 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `azul-zulu:27-jre-headless-debian13` - unknown; unknown

```console
$ docker pull azul-zulu@sha256:311d1db23159262e21c66c748182410a8bd3b4409e808f4966f716ac98c41ed2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.3 KB (9308 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:23609b4cb03506cc95b992dcf97aa403021c3631c9ae54a52449432abec069b3`

```dockerfile
```

-	Layers:
	-	`sha256:b7d8eef96f057892fa46e9c84e7fdb421e8a7fa9d142cc37b3e54b3237037066`  
		Last Modified: Sat, 19 Dec 2026 02:40:55 GMT  
		Size: 9.3 KB (9308 bytes)  
		MIME: application/vnd.in-toto+json

### `azul-zulu:27-jre-headless-debian13` - linux; arm64 variant v8

```console
$ docker pull azul-zulu@sha256:8abc5c15cf9481de85dc972956513fc86db17acb29d42aebbe827b521e293fde
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **119.3 MB (119253416 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ebba5d79d9633617e03f4218b9a6fd5af9bbd1baf02f8b2802be98b1c52c13de`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:45:02 GMT
ARG REPO_HOST=repos.azul.com
# Sat, 19 Dec 2026 02:45:02 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:45:02 GMT
# ARGS: REPO_HOST=repos.azul.com
RUN set -eux &&     apt-get update &&     apt-get install -y --no-install-recommends gnupg ca-certificates curl &&     GNUPGHOME="$(mktemp -d)" &&     export GNUPGHOME &&     curl -fsSL https://repos.azul.com/azul-repo.key | gpg --batch --import &&     gpg --batch --export --armor '27BC 0C8C B3D8 1623 F59B  DADC B199 8361 219B D9C9' > /usr/share/keyrings/azul.pgp.asc &&     gpgconf --kill all &&     rm -rf "$GNUPGHOME" &&     echo "deb [signed-by=/usr/share/keyrings/azul.pgp.asc] https://$REPO_HOST/zulu/deb stable main" | tee /etc/apt/sources.list.d/zulu.list &&     printf 'Package: zulu27-*\nPin: version 27.0.1.1-1\nPin-Priority: 1001\n' > /etc/apt/preferences &&     apt-get update &&     apt-get -y --no-install-recommends install zulu27-jre-headless &&     apt-get -y purge --auto-remove gnupg curl &&     apt-get dist-clean &&     java -version # buildkit
# Sat, 19 Dec 2026 02:45:02 GMT
ENV JAVA_HOME=/usr/lib/jvm/zulu27
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5d95bc541aebe24cddf10421e3ad5966a032a4d47418f0bf6cf3d3173946225d`  
		Last Modified: Sat, 19 Dec 2026 02:45:17 GMT  
		Size: 89.0 MB (88969125 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `azul-zulu:27-jre-headless-debian13` - unknown; unknown

```console
$ docker pull azul-zulu@sha256:776471b0d2bebd0b0a98b592809f2912686e702b86c61d9a1a6eccb7998dbccd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.4 KB (9411 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5966246f26e6f05e58060d36ccb1525a2e156efe87837be7fd9d646db15f8214`

```dockerfile
```

-	Layers:
	-	`sha256:d1988f6cb9e20de0832bafd7574261b4b9b76b8823baf5820355756332b28642`  
		Last Modified: Sat, 19 Dec 2026 02:45:14 GMT  
		Size: 9.4 KB (9411 bytes)  
		MIME: application/vnd.in-toto+json
