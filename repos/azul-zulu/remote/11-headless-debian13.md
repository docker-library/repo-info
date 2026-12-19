## `azul-zulu:11-headless-debian13`

```console
$ docker pull azul-zulu@sha256:eb11dfe275dede2130931012b43d385df585580ad55ab1b6beadeb03f6af23e1
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `azul-zulu:11-headless-debian13` - linux; amd64

```console
$ docker pull azul-zulu@sha256:bbbe1a753d004b86ae809435398fdb0ced803b0547b845f158ca85576bba11e1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **175.2 MB (175218087 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4b6c6c575567f979f6c319521994c7115e69b77c8560b8d5d8aa1ef1f7d72a8e`
-	Default Command: `["jshell"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:37:10 GMT
ARG REPO_HOST=repos.azul.com
# Sat, 19 Dec 2026 02:37:10 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:37:10 GMT
# ARGS: REPO_HOST=repos.azul.com
RUN set -eux &&     apt-get update &&     apt-get install -y --no-install-recommends gnupg ca-certificates curl &&     GNUPGHOME="$(mktemp -d)" &&     export GNUPGHOME &&     curl -fsSL https://repos.azul.com/azul-repo.key | gpg --batch --import &&     gpg --batch --export --armor '27BC 0C8C B3D8 1623 F59B  DADC B199 8361 219B D9C9' > /usr/share/keyrings/azul.pgp.asc &&     gpgconf --kill all &&     rm -rf "$GNUPGHOME" &&     echo "deb [signed-by=/usr/share/keyrings/azul.pgp.asc] https://$REPO_HOST/zulu/deb stable main" | tee /etc/apt/sources.list.d/zulu.list &&     printf 'Package: zulu11-*\nPin: version 11.0.33.1-1\nPin-Priority: 1001\n' > /etc/apt/preferences &&     apt-get update &&     apt-get -y --no-install-recommends install zulu11-jdk-headless &&     apt-get -y purge --auto-remove gnupg curl &&     apt-get dist-clean &&     java -version # buildkit
# Sat, 19 Dec 2026 02:37:10 GMT
ENV JAVA_HOME=/usr/lib/jvm/zulu11
# Sat, 19 Dec 2026 02:37:10 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:08584bb3f3a06ae8cecfa6e83993eb50b6512b7756da939398d8ee088a22a17a`  
		Last Modified: Sat, 19 Dec 2026 02:37:23 GMT  
		Size: 145.3 MB (145288272 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `azul-zulu:11-headless-debian13` - unknown; unknown

```console
$ docker pull azul-zulu@sha256:4ac3f5fb082f4a33bc974bdb5146a39036b06f49608911e398ffb416fe60b853
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.3 KB (9307 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b0f2552233443b6b681530d7f53e10f714c2f1a5f5fb858e0e99a467003feb65`

```dockerfile
```

-	Layers:
	-	`sha256:fe5acd65af977f33ffa332b3902f7e4639a9e70c4fdb2ddbc9f0aa1add78038f`  
		Last Modified: Sat, 19 Dec 2026 02:37:20 GMT  
		Size: 9.3 KB (9307 bytes)  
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
