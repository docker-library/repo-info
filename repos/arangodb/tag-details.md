<!-- THIS FILE IS GENERATED VIA './update-remote.sh' -->

# Tags of `arangodb`

-	[`arangodb:3.12`](#arangodb312)
-	[`arangodb:3.12.15`](#arangodb31215)
-	[`arangodb:latest`](#arangodblatest)

## `arangodb:3.12`

```console
$ docker pull arangodb@sha256:057850a585157fb7d70817a39ee42242155780379573e5d8638d1f2ce593b38e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `arangodb:3.12` - linux; amd64

```console
$ docker pull arangodb@sha256:93c1d1d36b7e6882f85b9b6fc4c48d2a724f25be4608d54497b481cfdaa56975
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **285.9 MB (285883126 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:265d76ceb8bace293a4b098be5d70ce4a0082494d3413f6d32ca38515445e898`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["arangod"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Thu, 17 Dec 2026 19:49:16 GMT
MAINTAINER Frank Celler <info@arangodb.com>
# Thu, 17 Dec 2026 19:49:16 GMT
ENV ARANGO_VERSION=3.12.15
# Thu, 17 Dec 2026 19:49:16 GMT
RUN apk add --no-cache gnupg pwgen binutils numactl numactl-tools &&     gpg --batch --keyserver keys.openpgp.org --recv-keys 8003EDF6F05459984878D4A6C04AD0FD86FEC04D &&     mkdir /docker-entrypoint-initdb.d &&     cd /tmp                                &&     arch="$(apk --print-arch)"             &&     case "$arch" in                                   x86_64)  dpkgArch='amd64'          ;;         aarch64) dpkgArch='arm64'          ;;         *) echo >&2 "unsupported: $arch" && exit 1 ;;     esac                                   &&     ARANGO_URL="https://download.arangodb.com/9c169fe900ff79790395784287bfa82f0dc0059375a34a2881b9b745c8efd42e/arangodb312/DEBIAN/$dpkgArch" &&     ARANGO_PACKAGE="arangodb3e_${ARANGO_VERSION}-1_${dpkgArch}.deb" &&     ARANGO_PACKAGE_URL="${ARANGO_URL}/${ARANGO_PACKAGE}" &&     ARANGO_SIGNATURE_URL="${ARANGO_PACKAGE_URL}.asc" &&     wget ${ARANGO_SIGNATURE_URL}           &&     wget ${ARANGO_PACKAGE_URL}             &&     gpg --verify ${ARANGO_PACKAGE}.asc     &&     ar x ${ARANGO_PACKAGE} data.tar.gz     &&     tar -C / -x -z -f data.tar.gz          &&     sed -ri         -e 's!127\.0\.0\.1!0.0.0.0!g'         -e 's!^(file\s*=\s*).*!\1 -!'         -e 's!^\s*uid\s*=.*!!'         /etc/arangodb3/arangod.conf        &&     chgrp -R 0 /var/lib/arangodb3 /var/lib/arangodb3-apps &&     chmod -R 775 /var/lib/arangodb3 /var/lib/arangodb3-apps &&     rm -f ${ARANGO_PACKAGE}* data.tar.gz &&     apk del gnupg # buildkit
# Thu, 17 Dec 2026 19:49:16 GMT
ENV GLIBCXX_FORCE_NEW=1
# Thu, 17 Dec 2026 19:49:16 GMT
RUN echo "UTC" > /etc/timezone # buildkit
# Thu, 17 Dec 2026 19:49:16 GMT
VOLUME [/var/lib/arangodb3 /var/lib/arangodb3-apps]
# Thu, 17 Dec 2026 19:49:16 GMT
COPY docker-entrypoint.sh /entrypoint.sh # buildkit
# Thu, 17 Dec 2026 19:49:16 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 17 Dec 2026 19:49:16 GMT
EXPOSE map[8529/tcp:{}]
# Thu, 17 Dec 2026 19:49:16 GMT
CMD ["arangod"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f9c308ec72d071425eb034d495434ff018a1f29e889b510f184ac10264cc1f9a`  
		Last Modified: Thu, 17 Dec 2026 19:49:50 GMT  
		Size: 282.0 MB (282027299 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7368631f6fd8ca89f1fb610a88e66d7bd28a7ec2bc9a9ccc661acdbb701de7bb`  
		Last Modified: Thu, 17 Dec 2026 19:49:45 GMT  
		Size: 140.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:747f812ab35ac3b297be0393353419fbce9676a7d8cbf4872af6d6246fec2846`  
		Last Modified: Thu, 17 Dec 2026 19:49:45 GMT  
		Size: 2.0 KB (2014 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `arangodb:3.12` - unknown; unknown

```console
$ docker pull arangodb@sha256:dc2824e18de0a26c8a474661958ab8ad19ff2ce39a272499a640878356f4c04b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **914.8 KB (914778 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c8d8905c638b7e64bcceda2df3bf1f17a5554465e81c24c03472fbfc3e2794a2`

```dockerfile
```

-	Layers:
	-	`sha256:2aa086235e5e7430a2dd5b088932d23ca60cca7de5ebea83a2a110698b35c881`  
		Last Modified: Thu, 17 Dec 2026 19:49:45 GMT  
		Size: 900.3 KB (900255 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b3e38cbfaae4a94b885b4ec01df1d3e918c3d09c333bd8b897b426a6555f212c`  
		Last Modified: Thu, 17 Dec 2026 19:49:45 GMT  
		Size: 14.5 KB (14523 bytes)  
		MIME: application/vnd.in-toto+json

### `arangodb:3.12` - linux; arm64 variant v8

```console
$ docker pull arangodb@sha256:9872bf633924b71f9d53d318d98f5aa66b813e0151ecd1567ab03509e8051453
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **277.3 MB (277333025 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e07c287133da5e6229461c76a9ab22db36300fc1e39705041dee8691ce72d2e1`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["arangod"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Thu, 17 Dec 2026 19:49:37 GMT
MAINTAINER Frank Celler <info@arangodb.com>
# Thu, 17 Dec 2026 19:49:37 GMT
ENV ARANGO_VERSION=3.12.15
# Thu, 17 Dec 2026 19:49:37 GMT
RUN apk add --no-cache gnupg pwgen binutils numactl numactl-tools &&     gpg --batch --keyserver keys.openpgp.org --recv-keys 8003EDF6F05459984878D4A6C04AD0FD86FEC04D &&     mkdir /docker-entrypoint-initdb.d &&     cd /tmp                                &&     arch="$(apk --print-arch)"             &&     case "$arch" in                                   x86_64)  dpkgArch='amd64'          ;;         aarch64) dpkgArch='arm64'          ;;         *) echo >&2 "unsupported: $arch" && exit 1 ;;     esac                                   &&     ARANGO_URL="https://download.arangodb.com/9c169fe900ff79790395784287bfa82f0dc0059375a34a2881b9b745c8efd42e/arangodb312/DEBIAN/$dpkgArch" &&     ARANGO_PACKAGE="arangodb3e_${ARANGO_VERSION}-1_${dpkgArch}.deb" &&     ARANGO_PACKAGE_URL="${ARANGO_URL}/${ARANGO_PACKAGE}" &&     ARANGO_SIGNATURE_URL="${ARANGO_PACKAGE_URL}.asc" &&     wget ${ARANGO_SIGNATURE_URL}           &&     wget ${ARANGO_PACKAGE_URL}             &&     gpg --verify ${ARANGO_PACKAGE}.asc     &&     ar x ${ARANGO_PACKAGE} data.tar.gz     &&     tar -C / -x -z -f data.tar.gz          &&     sed -ri         -e 's!127\.0\.0\.1!0.0.0.0!g'         -e 's!^(file\s*=\s*).*!\1 -!'         -e 's!^\s*uid\s*=.*!!'         /etc/arangodb3/arangod.conf        &&     chgrp -R 0 /var/lib/arangodb3 /var/lib/arangodb3-apps &&     chmod -R 775 /var/lib/arangodb3 /var/lib/arangodb3-apps &&     rm -f ${ARANGO_PACKAGE}* data.tar.gz &&     apk del gnupg # buildkit
# Thu, 17 Dec 2026 19:49:37 GMT
ENV GLIBCXX_FORCE_NEW=1
# Thu, 17 Dec 2026 19:49:37 GMT
RUN echo "UTC" > /etc/timezone # buildkit
# Thu, 17 Dec 2026 19:49:37 GMT
VOLUME [/var/lib/arangodb3 /var/lib/arangodb3-apps]
# Thu, 17 Dec 2026 19:49:37 GMT
COPY docker-entrypoint.sh /entrypoint.sh # buildkit
# Thu, 17 Dec 2026 19:49:37 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 17 Dec 2026 19:49:37 GMT
EXPOSE map[8529/tcp:{}]
# Thu, 17 Dec 2026 19:49:37 GMT
CMD ["arangod"]
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14f1c80ee0e1539cda91b4f07d4571b9847a20769ca4e72b688be3cf7b7672be`  
		Last Modified: Thu, 17 Dec 2026 19:50:09 GMT  
		Size: 273.1 MB (273140276 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99ba1e63d762fbbcf37996ade40ed14fa3d5aa9a7ea01e4e1b00a1020e97d0e9`  
		Last Modified: Thu, 17 Dec 2026 19:50:04 GMT  
		Size: 140.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:820142d76641b957396b4d7e056a110b7bfe994985adee9e586d69c6587276e6`  
		Last Modified: Thu, 17 Dec 2026 19:50:04 GMT  
		Size: 2.0 KB (2014 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `arangodb:3.12` - unknown; unknown

```console
$ docker pull arangodb@sha256:24a97a39daaae1f5a0b5c34ec9c56714f57f22dff1ec51e6c5b32a132051b21c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.1 MB (1064885 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d01b4428f612261003adecf21ff2a48a75a5de4ea44bd959d55a1fb6faaf8c29`

```dockerfile
```

-	Layers:
	-	`sha256:eac53c98f3c0daed082decb42a67cca2582e28bb9ae2e82bc846469a63b71c87`  
		Last Modified: Thu, 17 Dec 2026 19:50:04 GMT  
		Size: 1.1 MB (1050255 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:29a7695cc30b9d8773d2ffa45451facde86fff6a9498796784b0b3877a526092`  
		Last Modified: Thu, 17 Dec 2026 19:50:04 GMT  
		Size: 14.6 KB (14630 bytes)  
		MIME: application/vnd.in-toto+json

## `arangodb:3.12.15`

```console
$ docker pull arangodb@sha256:057850a585157fb7d70817a39ee42242155780379573e5d8638d1f2ce593b38e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `arangodb:3.12.15` - linux; amd64

```console
$ docker pull arangodb@sha256:93c1d1d36b7e6882f85b9b6fc4c48d2a724f25be4608d54497b481cfdaa56975
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **285.9 MB (285883126 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:265d76ceb8bace293a4b098be5d70ce4a0082494d3413f6d32ca38515445e898`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["arangod"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Thu, 17 Dec 2026 19:49:16 GMT
MAINTAINER Frank Celler <info@arangodb.com>
# Thu, 17 Dec 2026 19:49:16 GMT
ENV ARANGO_VERSION=3.12.15
# Thu, 17 Dec 2026 19:49:16 GMT
RUN apk add --no-cache gnupg pwgen binutils numactl numactl-tools &&     gpg --batch --keyserver keys.openpgp.org --recv-keys 8003EDF6F05459984878D4A6C04AD0FD86FEC04D &&     mkdir /docker-entrypoint-initdb.d &&     cd /tmp                                &&     arch="$(apk --print-arch)"             &&     case "$arch" in                                   x86_64)  dpkgArch='amd64'          ;;         aarch64) dpkgArch='arm64'          ;;         *) echo >&2 "unsupported: $arch" && exit 1 ;;     esac                                   &&     ARANGO_URL="https://download.arangodb.com/9c169fe900ff79790395784287bfa82f0dc0059375a34a2881b9b745c8efd42e/arangodb312/DEBIAN/$dpkgArch" &&     ARANGO_PACKAGE="arangodb3e_${ARANGO_VERSION}-1_${dpkgArch}.deb" &&     ARANGO_PACKAGE_URL="${ARANGO_URL}/${ARANGO_PACKAGE}" &&     ARANGO_SIGNATURE_URL="${ARANGO_PACKAGE_URL}.asc" &&     wget ${ARANGO_SIGNATURE_URL}           &&     wget ${ARANGO_PACKAGE_URL}             &&     gpg --verify ${ARANGO_PACKAGE}.asc     &&     ar x ${ARANGO_PACKAGE} data.tar.gz     &&     tar -C / -x -z -f data.tar.gz          &&     sed -ri         -e 's!127\.0\.0\.1!0.0.0.0!g'         -e 's!^(file\s*=\s*).*!\1 -!'         -e 's!^\s*uid\s*=.*!!'         /etc/arangodb3/arangod.conf        &&     chgrp -R 0 /var/lib/arangodb3 /var/lib/arangodb3-apps &&     chmod -R 775 /var/lib/arangodb3 /var/lib/arangodb3-apps &&     rm -f ${ARANGO_PACKAGE}* data.tar.gz &&     apk del gnupg # buildkit
# Thu, 17 Dec 2026 19:49:16 GMT
ENV GLIBCXX_FORCE_NEW=1
# Thu, 17 Dec 2026 19:49:16 GMT
RUN echo "UTC" > /etc/timezone # buildkit
# Thu, 17 Dec 2026 19:49:16 GMT
VOLUME [/var/lib/arangodb3 /var/lib/arangodb3-apps]
# Thu, 17 Dec 2026 19:49:16 GMT
COPY docker-entrypoint.sh /entrypoint.sh # buildkit
# Thu, 17 Dec 2026 19:49:16 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 17 Dec 2026 19:49:16 GMT
EXPOSE map[8529/tcp:{}]
# Thu, 17 Dec 2026 19:49:16 GMT
CMD ["arangod"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f9c308ec72d071425eb034d495434ff018a1f29e889b510f184ac10264cc1f9a`  
		Last Modified: Thu, 17 Dec 2026 19:49:50 GMT  
		Size: 282.0 MB (282027299 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7368631f6fd8ca89f1fb610a88e66d7bd28a7ec2bc9a9ccc661acdbb701de7bb`  
		Last Modified: Thu, 17 Dec 2026 19:49:45 GMT  
		Size: 140.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:747f812ab35ac3b297be0393353419fbce9676a7d8cbf4872af6d6246fec2846`  
		Last Modified: Thu, 17 Dec 2026 19:49:45 GMT  
		Size: 2.0 KB (2014 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `arangodb:3.12.15` - unknown; unknown

```console
$ docker pull arangodb@sha256:dc2824e18de0a26c8a474661958ab8ad19ff2ce39a272499a640878356f4c04b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **914.8 KB (914778 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c8d8905c638b7e64bcceda2df3bf1f17a5554465e81c24c03472fbfc3e2794a2`

```dockerfile
```

-	Layers:
	-	`sha256:2aa086235e5e7430a2dd5b088932d23ca60cca7de5ebea83a2a110698b35c881`  
		Last Modified: Thu, 17 Dec 2026 19:49:45 GMT  
		Size: 900.3 KB (900255 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b3e38cbfaae4a94b885b4ec01df1d3e918c3d09c333bd8b897b426a6555f212c`  
		Last Modified: Thu, 17 Dec 2026 19:49:45 GMT  
		Size: 14.5 KB (14523 bytes)  
		MIME: application/vnd.in-toto+json

### `arangodb:3.12.15` - linux; arm64 variant v8

```console
$ docker pull arangodb@sha256:9872bf633924b71f9d53d318d98f5aa66b813e0151ecd1567ab03509e8051453
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **277.3 MB (277333025 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e07c287133da5e6229461c76a9ab22db36300fc1e39705041dee8691ce72d2e1`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["arangod"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Thu, 17 Dec 2026 19:49:37 GMT
MAINTAINER Frank Celler <info@arangodb.com>
# Thu, 17 Dec 2026 19:49:37 GMT
ENV ARANGO_VERSION=3.12.15
# Thu, 17 Dec 2026 19:49:37 GMT
RUN apk add --no-cache gnupg pwgen binutils numactl numactl-tools &&     gpg --batch --keyserver keys.openpgp.org --recv-keys 8003EDF6F05459984878D4A6C04AD0FD86FEC04D &&     mkdir /docker-entrypoint-initdb.d &&     cd /tmp                                &&     arch="$(apk --print-arch)"             &&     case "$arch" in                                   x86_64)  dpkgArch='amd64'          ;;         aarch64) dpkgArch='arm64'          ;;         *) echo >&2 "unsupported: $arch" && exit 1 ;;     esac                                   &&     ARANGO_URL="https://download.arangodb.com/9c169fe900ff79790395784287bfa82f0dc0059375a34a2881b9b745c8efd42e/arangodb312/DEBIAN/$dpkgArch" &&     ARANGO_PACKAGE="arangodb3e_${ARANGO_VERSION}-1_${dpkgArch}.deb" &&     ARANGO_PACKAGE_URL="${ARANGO_URL}/${ARANGO_PACKAGE}" &&     ARANGO_SIGNATURE_URL="${ARANGO_PACKAGE_URL}.asc" &&     wget ${ARANGO_SIGNATURE_URL}           &&     wget ${ARANGO_PACKAGE_URL}             &&     gpg --verify ${ARANGO_PACKAGE}.asc     &&     ar x ${ARANGO_PACKAGE} data.tar.gz     &&     tar -C / -x -z -f data.tar.gz          &&     sed -ri         -e 's!127\.0\.0\.1!0.0.0.0!g'         -e 's!^(file\s*=\s*).*!\1 -!'         -e 's!^\s*uid\s*=.*!!'         /etc/arangodb3/arangod.conf        &&     chgrp -R 0 /var/lib/arangodb3 /var/lib/arangodb3-apps &&     chmod -R 775 /var/lib/arangodb3 /var/lib/arangodb3-apps &&     rm -f ${ARANGO_PACKAGE}* data.tar.gz &&     apk del gnupg # buildkit
# Thu, 17 Dec 2026 19:49:37 GMT
ENV GLIBCXX_FORCE_NEW=1
# Thu, 17 Dec 2026 19:49:37 GMT
RUN echo "UTC" > /etc/timezone # buildkit
# Thu, 17 Dec 2026 19:49:37 GMT
VOLUME [/var/lib/arangodb3 /var/lib/arangodb3-apps]
# Thu, 17 Dec 2026 19:49:37 GMT
COPY docker-entrypoint.sh /entrypoint.sh # buildkit
# Thu, 17 Dec 2026 19:49:37 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 17 Dec 2026 19:49:37 GMT
EXPOSE map[8529/tcp:{}]
# Thu, 17 Dec 2026 19:49:37 GMT
CMD ["arangod"]
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14f1c80ee0e1539cda91b4f07d4571b9847a20769ca4e72b688be3cf7b7672be`  
		Last Modified: Thu, 17 Dec 2026 19:50:09 GMT  
		Size: 273.1 MB (273140276 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99ba1e63d762fbbcf37996ade40ed14fa3d5aa9a7ea01e4e1b00a1020e97d0e9`  
		Last Modified: Thu, 17 Dec 2026 19:50:04 GMT  
		Size: 140.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:820142d76641b957396b4d7e056a110b7bfe994985adee9e586d69c6587276e6`  
		Last Modified: Thu, 17 Dec 2026 19:50:04 GMT  
		Size: 2.0 KB (2014 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `arangodb:3.12.15` - unknown; unknown

```console
$ docker pull arangodb@sha256:24a97a39daaae1f5a0b5c34ec9c56714f57f22dff1ec51e6c5b32a132051b21c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.1 MB (1064885 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d01b4428f612261003adecf21ff2a48a75a5de4ea44bd959d55a1fb6faaf8c29`

```dockerfile
```

-	Layers:
	-	`sha256:eac53c98f3c0daed082decb42a67cca2582e28bb9ae2e82bc846469a63b71c87`  
		Last Modified: Thu, 17 Dec 2026 19:50:04 GMT  
		Size: 1.1 MB (1050255 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:29a7695cc30b9d8773d2ffa45451facde86fff6a9498796784b0b3877a526092`  
		Last Modified: Thu, 17 Dec 2026 19:50:04 GMT  
		Size: 14.6 KB (14630 bytes)  
		MIME: application/vnd.in-toto+json

## `arangodb:latest`

```console
$ docker pull arangodb@sha256:057850a585157fb7d70817a39ee42242155780379573e5d8638d1f2ce593b38e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `arangodb:latest` - linux; amd64

```console
$ docker pull arangodb@sha256:93c1d1d36b7e6882f85b9b6fc4c48d2a724f25be4608d54497b481cfdaa56975
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **285.9 MB (285883126 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:265d76ceb8bace293a4b098be5d70ce4a0082494d3413f6d32ca38515445e898`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["arangod"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Thu, 17 Dec 2026 19:49:16 GMT
MAINTAINER Frank Celler <info@arangodb.com>
# Thu, 17 Dec 2026 19:49:16 GMT
ENV ARANGO_VERSION=3.12.15
# Thu, 17 Dec 2026 19:49:16 GMT
RUN apk add --no-cache gnupg pwgen binutils numactl numactl-tools &&     gpg --batch --keyserver keys.openpgp.org --recv-keys 8003EDF6F05459984878D4A6C04AD0FD86FEC04D &&     mkdir /docker-entrypoint-initdb.d &&     cd /tmp                                &&     arch="$(apk --print-arch)"             &&     case "$arch" in                                   x86_64)  dpkgArch='amd64'          ;;         aarch64) dpkgArch='arm64'          ;;         *) echo >&2 "unsupported: $arch" && exit 1 ;;     esac                                   &&     ARANGO_URL="https://download.arangodb.com/9c169fe900ff79790395784287bfa82f0dc0059375a34a2881b9b745c8efd42e/arangodb312/DEBIAN/$dpkgArch" &&     ARANGO_PACKAGE="arangodb3e_${ARANGO_VERSION}-1_${dpkgArch}.deb" &&     ARANGO_PACKAGE_URL="${ARANGO_URL}/${ARANGO_PACKAGE}" &&     ARANGO_SIGNATURE_URL="${ARANGO_PACKAGE_URL}.asc" &&     wget ${ARANGO_SIGNATURE_URL}           &&     wget ${ARANGO_PACKAGE_URL}             &&     gpg --verify ${ARANGO_PACKAGE}.asc     &&     ar x ${ARANGO_PACKAGE} data.tar.gz     &&     tar -C / -x -z -f data.tar.gz          &&     sed -ri         -e 's!127\.0\.0\.1!0.0.0.0!g'         -e 's!^(file\s*=\s*).*!\1 -!'         -e 's!^\s*uid\s*=.*!!'         /etc/arangodb3/arangod.conf        &&     chgrp -R 0 /var/lib/arangodb3 /var/lib/arangodb3-apps &&     chmod -R 775 /var/lib/arangodb3 /var/lib/arangodb3-apps &&     rm -f ${ARANGO_PACKAGE}* data.tar.gz &&     apk del gnupg # buildkit
# Thu, 17 Dec 2026 19:49:16 GMT
ENV GLIBCXX_FORCE_NEW=1
# Thu, 17 Dec 2026 19:49:16 GMT
RUN echo "UTC" > /etc/timezone # buildkit
# Thu, 17 Dec 2026 19:49:16 GMT
VOLUME [/var/lib/arangodb3 /var/lib/arangodb3-apps]
# Thu, 17 Dec 2026 19:49:16 GMT
COPY docker-entrypoint.sh /entrypoint.sh # buildkit
# Thu, 17 Dec 2026 19:49:16 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 17 Dec 2026 19:49:16 GMT
EXPOSE map[8529/tcp:{}]
# Thu, 17 Dec 2026 19:49:16 GMT
CMD ["arangod"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f9c308ec72d071425eb034d495434ff018a1f29e889b510f184ac10264cc1f9a`  
		Last Modified: Thu, 17 Dec 2026 19:49:50 GMT  
		Size: 282.0 MB (282027299 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7368631f6fd8ca89f1fb610a88e66d7bd28a7ec2bc9a9ccc661acdbb701de7bb`  
		Last Modified: Thu, 17 Dec 2026 19:49:45 GMT  
		Size: 140.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:747f812ab35ac3b297be0393353419fbce9676a7d8cbf4872af6d6246fec2846`  
		Last Modified: Thu, 17 Dec 2026 19:49:45 GMT  
		Size: 2.0 KB (2014 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `arangodb:latest` - unknown; unknown

```console
$ docker pull arangodb@sha256:dc2824e18de0a26c8a474661958ab8ad19ff2ce39a272499a640878356f4c04b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **914.8 KB (914778 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c8d8905c638b7e64bcceda2df3bf1f17a5554465e81c24c03472fbfc3e2794a2`

```dockerfile
```

-	Layers:
	-	`sha256:2aa086235e5e7430a2dd5b088932d23ca60cca7de5ebea83a2a110698b35c881`  
		Last Modified: Thu, 17 Dec 2026 19:49:45 GMT  
		Size: 900.3 KB (900255 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b3e38cbfaae4a94b885b4ec01df1d3e918c3d09c333bd8b897b426a6555f212c`  
		Last Modified: Thu, 17 Dec 2026 19:49:45 GMT  
		Size: 14.5 KB (14523 bytes)  
		MIME: application/vnd.in-toto+json

### `arangodb:latest` - linux; arm64 variant v8

```console
$ docker pull arangodb@sha256:9872bf633924b71f9d53d318d98f5aa66b813e0151ecd1567ab03509e8051453
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **277.3 MB (277333025 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e07c287133da5e6229461c76a9ab22db36300fc1e39705041dee8691ce72d2e1`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["arangod"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Thu, 17 Dec 2026 19:49:37 GMT
MAINTAINER Frank Celler <info@arangodb.com>
# Thu, 17 Dec 2026 19:49:37 GMT
ENV ARANGO_VERSION=3.12.15
# Thu, 17 Dec 2026 19:49:37 GMT
RUN apk add --no-cache gnupg pwgen binutils numactl numactl-tools &&     gpg --batch --keyserver keys.openpgp.org --recv-keys 8003EDF6F05459984878D4A6C04AD0FD86FEC04D &&     mkdir /docker-entrypoint-initdb.d &&     cd /tmp                                &&     arch="$(apk --print-arch)"             &&     case "$arch" in                                   x86_64)  dpkgArch='amd64'          ;;         aarch64) dpkgArch='arm64'          ;;         *) echo >&2 "unsupported: $arch" && exit 1 ;;     esac                                   &&     ARANGO_URL="https://download.arangodb.com/9c169fe900ff79790395784287bfa82f0dc0059375a34a2881b9b745c8efd42e/arangodb312/DEBIAN/$dpkgArch" &&     ARANGO_PACKAGE="arangodb3e_${ARANGO_VERSION}-1_${dpkgArch}.deb" &&     ARANGO_PACKAGE_URL="${ARANGO_URL}/${ARANGO_PACKAGE}" &&     ARANGO_SIGNATURE_URL="${ARANGO_PACKAGE_URL}.asc" &&     wget ${ARANGO_SIGNATURE_URL}           &&     wget ${ARANGO_PACKAGE_URL}             &&     gpg --verify ${ARANGO_PACKAGE}.asc     &&     ar x ${ARANGO_PACKAGE} data.tar.gz     &&     tar -C / -x -z -f data.tar.gz          &&     sed -ri         -e 's!127\.0\.0\.1!0.0.0.0!g'         -e 's!^(file\s*=\s*).*!\1 -!'         -e 's!^\s*uid\s*=.*!!'         /etc/arangodb3/arangod.conf        &&     chgrp -R 0 /var/lib/arangodb3 /var/lib/arangodb3-apps &&     chmod -R 775 /var/lib/arangodb3 /var/lib/arangodb3-apps &&     rm -f ${ARANGO_PACKAGE}* data.tar.gz &&     apk del gnupg # buildkit
# Thu, 17 Dec 2026 19:49:37 GMT
ENV GLIBCXX_FORCE_NEW=1
# Thu, 17 Dec 2026 19:49:37 GMT
RUN echo "UTC" > /etc/timezone # buildkit
# Thu, 17 Dec 2026 19:49:37 GMT
VOLUME [/var/lib/arangodb3 /var/lib/arangodb3-apps]
# Thu, 17 Dec 2026 19:49:37 GMT
COPY docker-entrypoint.sh /entrypoint.sh # buildkit
# Thu, 17 Dec 2026 19:49:37 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 17 Dec 2026 19:49:37 GMT
EXPOSE map[8529/tcp:{}]
# Thu, 17 Dec 2026 19:49:37 GMT
CMD ["arangod"]
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14f1c80ee0e1539cda91b4f07d4571b9847a20769ca4e72b688be3cf7b7672be`  
		Last Modified: Thu, 17 Dec 2026 19:50:09 GMT  
		Size: 273.1 MB (273140276 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99ba1e63d762fbbcf37996ade40ed14fa3d5aa9a7ea01e4e1b00a1020e97d0e9`  
		Last Modified: Thu, 17 Dec 2026 19:50:04 GMT  
		Size: 140.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:820142d76641b957396b4d7e056a110b7bfe994985adee9e586d69c6587276e6`  
		Last Modified: Thu, 17 Dec 2026 19:50:04 GMT  
		Size: 2.0 KB (2014 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `arangodb:latest` - unknown; unknown

```console
$ docker pull arangodb@sha256:24a97a39daaae1f5a0b5c34ec9c56714f57f22dff1ec51e6c5b32a132051b21c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.1 MB (1064885 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d01b4428f612261003adecf21ff2a48a75a5de4ea44bd959d55a1fb6faaf8c29`

```dockerfile
```

-	Layers:
	-	`sha256:eac53c98f3c0daed082decb42a67cca2582e28bb9ae2e82bc846469a63b71c87`  
		Last Modified: Thu, 17 Dec 2026 19:50:04 GMT  
		Size: 1.1 MB (1050255 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:29a7695cc30b9d8773d2ffa45451facde86fff6a9498796784b0b3877a526092`  
		Last Modified: Thu, 17 Dec 2026 19:50:04 GMT  
		Size: 14.6 KB (14630 bytes)  
		MIME: application/vnd.in-toto+json
