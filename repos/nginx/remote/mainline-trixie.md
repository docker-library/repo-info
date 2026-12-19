## `nginx:mainline-trixie`

```console
$ docker pull nginx@sha256:d7651a0bea498cc758e97b83fd83bfd43971169f4a5ef8009ccda1cec48813e7
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 16
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v5
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown
	-	linux; riscv64
	-	unknown; unknown
	-	linux; s390x
	-	unknown; unknown

### `nginx:mainline-trixie` - linux; amd64

```console
$ docker pull nginx@sha256:144b24fd704def7924df78fac0fc838b95c576bdf332d36884b285eca2a010ad
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **64.0 MB (64035074 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:55a13bb4bd5f1025f0378261f5d1099bbb6ab10fb2b92656e46ad667f426bdd2`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["nginx","-g","daemon off;"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:17:17 GMT
LABEL maintainer=NGINX Docker Maintainers <docker-maint@nginx.com>
# Sat, 19 Dec 2026 02:17:17 GMT
ENV NGINX_VERSION=1.31.11
# Sat, 19 Dec 2026 02:17:17 GMT
ENV NJS_VERSION=1.0.2
# Sat, 19 Dec 2026 02:17:17 GMT
ENV NJS_RELEASE=1~trixie
# Sat, 19 Dec 2026 02:17:17 GMT
ENV ACME_VERSION=0.4.2
# Sat, 19 Dec 2026 02:17:17 GMT
ENV PKG_RELEASE=1~trixie
# Sat, 19 Dec 2026 02:17:17 GMT
ENV DYNPKG_RELEASE=1~trixie
# Sat, 19 Dec 2026 02:17:17 GMT
RUN set -x     && groupadd --system --gid 101 nginx     && useradd --system --gid nginx --no-create-home --home /nonexistent --comment "nginx user" --shell /bin/false --uid 101 nginx     && apt-get update     && apt-get install --no-install-recommends --no-install-suggests -y gnupg1 ca-certificates     &&     NGINX_GPGKEYS="573BFD6B3D8FBC641079A6ABABF5BD827BD9BF62 8540A6F18833A80E9C1653A42FD21310B49F6B46 9E9BE90EACBCDE69FE9B204CBCDCD8A38D88A2B3";     NGINX_GPGKEY_PATH=/etc/apt/keyrings/nginx-archive-keyring.gpg;     export GNUPGHOME="$(mktemp -d)";     found='';     for NGINX_GPGKEY in $NGINX_GPGKEYS; do     for server in         hkp://keyserver.ubuntu.com:80         pgp.mit.edu     ; do         echo "Fetching GPG key $NGINX_GPGKEY from $server";         gpg1 --batch --keyserver "$server" --keyserver-options timeout=10 --recv-keys "$NGINX_GPGKEY" && found=yes && break;     done;     test -z "$found" && echo >&2 "error: failed to fetch GPG key $NGINX_GPGKEY" && exit 1;     done;     gpg1 --batch --export $NGINX_GPGKEYS > "$NGINX_GPGKEY_PATH" ;     rm -rf "$GNUPGHOME";     apt-get remove --purge --auto-remove -y gnupg1 && rm -rf /var/lib/apt/lists/*     && dpkgArch="$(dpkg --print-architecture)"     && nginxPackages="         nginx=${NGINX_VERSION}-${PKG_RELEASE}         nginx-module-xslt=${NGINX_VERSION}-${DYNPKG_RELEASE}         nginx-module-geoip=${NGINX_VERSION}-${DYNPKG_RELEASE}         nginx-module-image-filter=${NGINX_VERSION}-${DYNPKG_RELEASE}         nginx-module-njs=${NGINX_VERSION}+${NJS_VERSION}-${NJS_RELEASE}         nginx-module-acme=${NGINX_VERSION}+${ACME_VERSION}-${PKG_RELEASE}     "     && case "$dpkgArch" in         amd64|arm64)             echo "deb [signed-by=$NGINX_GPGKEY_PATH] https://nginx.org/packages/mainline/debian/ trixie nginx" >> /etc/apt/sources.list.d/nginx.list             && apt-get update             ;;         *)             tempDir="$(mktemp -d)"             && chmod 777 "$tempDir"                         && savedAptMark="$(apt-mark showmanual)"                         && apt-get update             && apt-get install --no-install-recommends --no-install-suggests -y                 cargo                 curl                 devscripts                 equivs                 git                 libxml2-utils                 lsb-release                 xsltproc             && (                 cd "$tempDir"                 && export CARGO_HOME="$tempDir/.cargo"                 && REVISION="${NGINX_VERSION}-${PKG_RELEASE}"                 && REVISION=${REVISION%~*}                 && curl -f -L -O https://github.com/nginx/pkg-oss/archive/${REVISION}.tar.gz                 && PKGOSSCHECKSUM="f7147a0886d037c75b36f0637a973beb07bf93ff34dea2c6d817f0272ae0d1814b5fa25aa8cc46dc7c57f91d5a7804f58dc1eac5813701ecd78654a88bcc563c *${REVISION}.tar.gz"                 && if [ "$(openssl sha512 -r ${REVISION}.tar.gz)" = "$PKGOSSCHECKSUM" ]; then                     echo "pkg-oss tarball checksum verification succeeded!";                 else                     echo "pkg-oss tarball checksum verification failed!";                     exit 1;                 fi                 && tar xzvf ${REVISION}.tar.gz                 && cd pkg-oss-${REVISION}                 && cd debian                 && for target in base module-geoip module-image-filter module-njs module-xslt module-acme; do                     make rules-$target;                     mk-build-deps --install --tool="apt-get -o Debug::pkgProblemResolver=yes --no-install-recommends --yes"                         debuild-$target/nginx-$NGINX_VERSION/debian/control;                 done                 && make base module-geoip module-image-filter module-njs module-xslt module-acme             )                         && apt-mark showmanual | xargs apt-mark auto > /dev/null             && { [ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; }                         && ls -lAFh "$tempDir"             && ( cd "$tempDir" && dpkg-scanpackages . > Packages )             && grep '^Package: ' "$tempDir/Packages"             && echo "deb [ trusted=yes ] file://$tempDir ./" > /etc/apt/sources.list.d/temp.list             && apt-get -o Acquire::GzipIndexes=false update             ;;     esac         && apt-get install --no-install-recommends --no-install-suggests -y                         $nginxPackages                         gettext-base                         curl     && apt-get remove --purge --auto-remove -y && rm -rf /var/lib/apt/lists/* /etc/apt/sources.list.d/nginx.list         && if [ -n "$tempDir" ]; then         apt-get purge -y --auto-remove         && rm -rf "$tempDir" /etc/apt/sources.list.d/temp.list;     fi     && ln -sf /dev/stdout /var/log/nginx/access.log     && ln -sf /dev/stderr /var/log/nginx/error.log     && mkdir /docker-entrypoint.d # buildkit
# Sat, 19 Dec 2026 02:17:17 GMT
COPY docker-entrypoint.sh / # buildkit
# Sat, 19 Dec 2026 02:17:17 GMT
COPY 10-listen-on-ipv6-by-default.sh /docker-entrypoint.d # buildkit
# Sat, 19 Dec 2026 02:17:17 GMT
COPY 15-local-resolvers.envsh /docker-entrypoint.d # buildkit
# Sat, 19 Dec 2026 02:17:17 GMT
COPY 20-envsubst-on-templates.sh /docker-entrypoint.d # buildkit
# Sat, 19 Dec 2026 02:17:17 GMT
COPY 30-tune-worker-processes.sh /docker-entrypoint.d # buildkit
# Sat, 19 Dec 2026 02:17:17 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:17:17 GMT
EXPOSE map[80/tcp:{}]
# Sat, 19 Dec 2026 02:17:17 GMT
STOPSIGNAL SIGQUIT
# Sat, 19 Dec 2026 02:17:17 GMT
CMD ["nginx" "-g" "daemon off;"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d91fe17b82dc7f0699fdcde4ec180c7ac41f93fa8f20e8b01f1aeeaf01b4e2b4`  
		Last Modified: Sat, 19 Dec 2026 02:17:56 GMT  
		Size: 34.1 MB (34100658 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab565037da215401f6f4551f83fa888d7b1e755492a5227315fc922851e9c7f3`  
		Last Modified: Sat, 19 Dec 2026 02:17:55 GMT  
		Size: 628.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:147fd8b14fd093f531a20271c834ee0c2aa9908eae291c0e284bea1804e4c5ed`  
		Last Modified: Sat, 19 Dec 2026 02:17:55 GMT  
		Size: 962.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:220eb3f9e8fb47cfa00f4ab0f9b894de9f683476127acec5b9d1b2c326ff2427`  
		Last Modified: Sat, 19 Dec 2026 02:17:55 GMT  
		Size: 404.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c87a3ba02c07a27221dc65d76a08dc28a1e090a53c42318040c4fba280566219`  
		Last Modified: Sat, 19 Dec 2026 02:17:56 GMT  
		Size: 1.2 KB (1210 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a65bce0453a8bc036e3a85ef58bbde6fb52c7ae1bce040943c54d27d3fdacd5`  
		Last Modified: Sat, 19 Dec 2026 02:17:56 GMT  
		Size: 1.4 KB (1397 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nginx:mainline-trixie` - unknown; unknown

```console
$ docker pull nginx@sha256:912af3c9c9073ec9f3f1dc45c7eda0c3ee21a862a87c52d4dc5260e049b6ee6c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.9 MB (2877777 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e8f699c0b50675ae725b2d7994dd35628f0da8e1928670b72a58b315c45ee4b8`

```dockerfile
```

-	Layers:
	-	`sha256:4ece191c099603a59c09cfba6caf79bdc3160f191b7895bf550b476599ff1f18`  
		Last Modified: Sat, 19 Dec 2026 02:17:55 GMT  
		Size: 2.8 MB (2842616 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:181cb2a0ac2e329ce4e1d1ec12b766608c95536e62a004f24c3c0bb7bb582138`  
		Last Modified: Sat, 19 Dec 2026 02:17:55 GMT  
		Size: 35.2 KB (35161 bytes)  
		MIME: application/vnd.in-toto+json

### `nginx:mainline-trixie` - linux; arm variant v5

```console
$ docker pull nginx@sha256:09546979a190a0bfc9f143a51302b6ccb8dfbf1819cf80a0f365df72fc7ae1ca
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **55.0 MB (54993918 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:464426dfb5a67904db07a3a218c60b23071c0ceeaa16ec2ed26139c6e0610398`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["nginx","-g","daemon off;"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armel' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:25:18 GMT
LABEL maintainer=NGINX Docker Maintainers <docker-maint@nginx.com>
# Sat, 19 Dec 2026 02:25:18 GMT
ENV NGINX_VERSION=1.31.11
# Sat, 19 Dec 2026 02:25:18 GMT
ENV NJS_VERSION=1.0.2
# Sat, 19 Dec 2026 02:25:18 GMT
ENV NJS_RELEASE=1~trixie
# Sat, 19 Dec 2026 02:25:18 GMT
ENV ACME_VERSION=0.4.2
# Sat, 19 Dec 2026 02:25:18 GMT
ENV PKG_RELEASE=1~trixie
# Sat, 19 Dec 2026 02:25:18 GMT
ENV DYNPKG_RELEASE=1~trixie
# Sat, 19 Dec 2026 02:25:18 GMT
RUN set -x     && groupadd --system --gid 101 nginx     && useradd --system --gid nginx --no-create-home --home /nonexistent --comment "nginx user" --shell /bin/false --uid 101 nginx     && apt-get update     && apt-get install --no-install-recommends --no-install-suggests -y gnupg1 ca-certificates     &&     NGINX_GPGKEYS="573BFD6B3D8FBC641079A6ABABF5BD827BD9BF62 8540A6F18833A80E9C1653A42FD21310B49F6B46 9E9BE90EACBCDE69FE9B204CBCDCD8A38D88A2B3";     NGINX_GPGKEY_PATH=/etc/apt/keyrings/nginx-archive-keyring.gpg;     export GNUPGHOME="$(mktemp -d)";     found='';     for NGINX_GPGKEY in $NGINX_GPGKEYS; do     for server in         hkp://keyserver.ubuntu.com:80         pgp.mit.edu     ; do         echo "Fetching GPG key $NGINX_GPGKEY from $server";         gpg1 --batch --keyserver "$server" --keyserver-options timeout=10 --recv-keys "$NGINX_GPGKEY" && found=yes && break;     done;     test -z "$found" && echo >&2 "error: failed to fetch GPG key $NGINX_GPGKEY" && exit 1;     done;     gpg1 --batch --export $NGINX_GPGKEYS > "$NGINX_GPGKEY_PATH" ;     rm -rf "$GNUPGHOME";     apt-get remove --purge --auto-remove -y gnupg1 && rm -rf /var/lib/apt/lists/*     && dpkgArch="$(dpkg --print-architecture)"     && nginxPackages="         nginx=${NGINX_VERSION}-${PKG_RELEASE}         nginx-module-xslt=${NGINX_VERSION}-${DYNPKG_RELEASE}         nginx-module-geoip=${NGINX_VERSION}-${DYNPKG_RELEASE}         nginx-module-image-filter=${NGINX_VERSION}-${DYNPKG_RELEASE}         nginx-module-njs=${NGINX_VERSION}+${NJS_VERSION}-${NJS_RELEASE}         nginx-module-acme=${NGINX_VERSION}+${ACME_VERSION}-${PKG_RELEASE}     "     && case "$dpkgArch" in         amd64|arm64)             echo "deb [signed-by=$NGINX_GPGKEY_PATH] https://nginx.org/packages/mainline/debian/ trixie nginx" >> /etc/apt/sources.list.d/nginx.list             && apt-get update             ;;         *)             tempDir="$(mktemp -d)"             && chmod 777 "$tempDir"                         && savedAptMark="$(apt-mark showmanual)"                         && apt-get update             && apt-get install --no-install-recommends --no-install-suggests -y                 cargo                 curl                 devscripts                 equivs                 git                 libxml2-utils                 lsb-release                 xsltproc             && (                 cd "$tempDir"                 && export CARGO_HOME="$tempDir/.cargo"                 && REVISION="${NGINX_VERSION}-${PKG_RELEASE}"                 && REVISION=${REVISION%~*}                 && curl -f -L -O https://github.com/nginx/pkg-oss/archive/${REVISION}.tar.gz                 && PKGOSSCHECKSUM="f7147a0886d037c75b36f0637a973beb07bf93ff34dea2c6d817f0272ae0d1814b5fa25aa8cc46dc7c57f91d5a7804f58dc1eac5813701ecd78654a88bcc563c *${REVISION}.tar.gz"                 && if [ "$(openssl sha512 -r ${REVISION}.tar.gz)" = "$PKGOSSCHECKSUM" ]; then                     echo "pkg-oss tarball checksum verification succeeded!";                 else                     echo "pkg-oss tarball checksum verification failed!";                     exit 1;                 fi                 && tar xzvf ${REVISION}.tar.gz                 && cd pkg-oss-${REVISION}                 && cd debian                 && for target in base module-geoip module-image-filter module-njs module-xslt module-acme; do                     make rules-$target;                     mk-build-deps --install --tool="apt-get -o Debug::pkgProblemResolver=yes --no-install-recommends --yes"                         debuild-$target/nginx-$NGINX_VERSION/debian/control;                 done                 && make base module-geoip module-image-filter module-njs module-xslt module-acme             )                         && apt-mark showmanual | xargs apt-mark auto > /dev/null             && { [ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; }                         && ls -lAFh "$tempDir"             && ( cd "$tempDir" && dpkg-scanpackages . > Packages )             && grep '^Package: ' "$tempDir/Packages"             && echo "deb [ trusted=yes ] file://$tempDir ./" > /etc/apt/sources.list.d/temp.list             && apt-get -o Acquire::GzipIndexes=false update             ;;     esac         && apt-get install --no-install-recommends --no-install-suggests -y                         $nginxPackages                         gettext-base                         curl     && apt-get remove --purge --auto-remove -y && rm -rf /var/lib/apt/lists/* /etc/apt/sources.list.d/nginx.list         && if [ -n "$tempDir" ]; then         apt-get purge -y --auto-remove         && rm -rf "$tempDir" /etc/apt/sources.list.d/temp.list;     fi     && ln -sf /dev/stdout /var/log/nginx/access.log     && ln -sf /dev/stderr /var/log/nginx/error.log     && mkdir /docker-entrypoint.d # buildkit
# Sat, 19 Dec 2026 02:25:19 GMT
COPY docker-entrypoint.sh / # buildkit
# Sat, 19 Dec 2026 02:25:19 GMT
COPY 10-listen-on-ipv6-by-default.sh /docker-entrypoint.d # buildkit
# Sat, 19 Dec 2026 02:25:19 GMT
COPY 15-local-resolvers.envsh /docker-entrypoint.d # buildkit
# Sat, 19 Dec 2026 02:25:19 GMT
COPY 20-envsubst-on-templates.sh /docker-entrypoint.d # buildkit
# Sat, 19 Dec 2026 02:25:19 GMT
COPY 30-tune-worker-processes.sh /docker-entrypoint.d # buildkit
# Sat, 19 Dec 2026 02:25:19 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:25:19 GMT
EXPOSE map[80/tcp:{}]
# Sat, 19 Dec 2026 02:25:19 GMT
STOPSIGNAL SIGQUIT
# Sat, 19 Dec 2026 02:25:19 GMT
CMD ["nginx" "-g" "daemon off;"]
```

-	Layers:
	-	`sha256:3d0dabce55fb6fcd7ffd88ac78361d9c054eb1f9df99ca2b138f247463822874`  
		Last Modified: Sat, 19 Dec 2026 01:14:59 GMT  
		Size: 28.1 MB (28096397 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:241c21e777c53cba4734d487afb47a7356d303e7aacb85cbd50e3f3c69a878eb`  
		Last Modified: Sat, 19 Dec 2026 02:26:13 GMT  
		Size: 26.9 MB (26892907 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:323bc34073c8598f1beb72e5c2dada23316739b714ed3d881686ab5393344ea5`  
		Last Modified: Sat, 19 Dec 2026 02:26:12 GMT  
		Size: 629.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bb53bd3743555bd7a131d6e6e06b8b62067dd93ba7920053e91d062bb7ab55b6`  
		Last Modified: Sat, 19 Dec 2026 02:26:12 GMT  
		Size: 966.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:81fd8501ca2473b927b309adbb54c872f45f7ca65924fb98244623ce2f84c22b`  
		Last Modified: Sat, 19 Dec 2026 02:26:12 GMT  
		Size: 406.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:65cdb175cf4e81f576daac9437f4a993bd6a1af0ca81ee2b84d66c9f46af0741`  
		Last Modified: Sat, 19 Dec 2026 02:26:13 GMT  
		Size: 1.2 KB (1213 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9a08f95651de2bccc10436e373ce5e3c462f2e474d6d2b1c366d412e51ee1bc8`  
		Last Modified: Sat, 19 Dec 2026 02:26:13 GMT  
		Size: 1.4 KB (1400 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nginx:mainline-trixie` - unknown; unknown

```console
$ docker pull nginx@sha256:e81b56040e59c39c6eafd4b982dee8900dbb246df732e094e60a0c9d36a7141a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.9 MB (2905961 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:18f766bca3be90d06a7bfa1ade5a33ef143aac7fdb1c0ae3bfdfec1e968800f1`

```dockerfile
```

-	Layers:
	-	`sha256:01720da0fe87f44b168adbbf1eeb72d06a2484024965d92126f2bd0550c5898a`  
		Last Modified: Sat, 19 Dec 2026 02:26:12 GMT  
		Size: 2.9 MB (2870672 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:574bffd4e4864cc2ffb3a5614155cbe28cc3d7bd403a41f36d561192e2129957`  
		Last Modified: Sat, 19 Dec 2026 02:26:12 GMT  
		Size: 35.3 KB (35289 bytes)  
		MIME: application/vnd.in-toto+json

### `nginx:mainline-trixie` - linux; arm variant v7

```console
$ docker pull nginx@sha256:eee154186d5734e8a5fa1d3218d9fd19add26e2e04ad189e085a07f15997b4f2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **53.3 MB (53305858 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9c1c774508c23a173d80ccc1e47daa9beefcd6a33995bbae8ba7162a6c9fcc17`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["nginx","-g","daemon off;"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:30:09 GMT
LABEL maintainer=NGINX Docker Maintainers <docker-maint@nginx.com>
# Sat, 19 Dec 2026 02:30:09 GMT
ENV NGINX_VERSION=1.31.11
# Sat, 19 Dec 2026 02:30:09 GMT
ENV NJS_VERSION=1.0.2
# Sat, 19 Dec 2026 02:30:09 GMT
ENV NJS_RELEASE=1~trixie
# Sat, 19 Dec 2026 02:30:09 GMT
ENV ACME_VERSION=0.4.2
# Sat, 19 Dec 2026 02:30:09 GMT
ENV PKG_RELEASE=1~trixie
# Sat, 19 Dec 2026 02:30:09 GMT
ENV DYNPKG_RELEASE=1~trixie
# Sat, 19 Dec 2026 02:30:09 GMT
RUN set -x     && groupadd --system --gid 101 nginx     && useradd --system --gid nginx --no-create-home --home /nonexistent --comment "nginx user" --shell /bin/false --uid 101 nginx     && apt-get update     && apt-get install --no-install-recommends --no-install-suggests -y gnupg1 ca-certificates     &&     NGINX_GPGKEYS="573BFD6B3D8FBC641079A6ABABF5BD827BD9BF62 8540A6F18833A80E9C1653A42FD21310B49F6B46 9E9BE90EACBCDE69FE9B204CBCDCD8A38D88A2B3";     NGINX_GPGKEY_PATH=/etc/apt/keyrings/nginx-archive-keyring.gpg;     export GNUPGHOME="$(mktemp -d)";     found='';     for NGINX_GPGKEY in $NGINX_GPGKEYS; do     for server in         hkp://keyserver.ubuntu.com:80         pgp.mit.edu     ; do         echo "Fetching GPG key $NGINX_GPGKEY from $server";         gpg1 --batch --keyserver "$server" --keyserver-options timeout=10 --recv-keys "$NGINX_GPGKEY" && found=yes && break;     done;     test -z "$found" && echo >&2 "error: failed to fetch GPG key $NGINX_GPGKEY" && exit 1;     done;     gpg1 --batch --export $NGINX_GPGKEYS > "$NGINX_GPGKEY_PATH" ;     rm -rf "$GNUPGHOME";     apt-get remove --purge --auto-remove -y gnupg1 && rm -rf /var/lib/apt/lists/*     && dpkgArch="$(dpkg --print-architecture)"     && nginxPackages="         nginx=${NGINX_VERSION}-${PKG_RELEASE}         nginx-module-xslt=${NGINX_VERSION}-${DYNPKG_RELEASE}         nginx-module-geoip=${NGINX_VERSION}-${DYNPKG_RELEASE}         nginx-module-image-filter=${NGINX_VERSION}-${DYNPKG_RELEASE}         nginx-module-njs=${NGINX_VERSION}+${NJS_VERSION}-${NJS_RELEASE}         nginx-module-acme=${NGINX_VERSION}+${ACME_VERSION}-${PKG_RELEASE}     "     && case "$dpkgArch" in         amd64|arm64)             echo "deb [signed-by=$NGINX_GPGKEY_PATH] https://nginx.org/packages/mainline/debian/ trixie nginx" >> /etc/apt/sources.list.d/nginx.list             && apt-get update             ;;         *)             tempDir="$(mktemp -d)"             && chmod 777 "$tempDir"                         && savedAptMark="$(apt-mark showmanual)"                         && apt-get update             && apt-get install --no-install-recommends --no-install-suggests -y                 cargo                 curl                 devscripts                 equivs                 git                 libxml2-utils                 lsb-release                 xsltproc             && (                 cd "$tempDir"                 && export CARGO_HOME="$tempDir/.cargo"                 && REVISION="${NGINX_VERSION}-${PKG_RELEASE}"                 && REVISION=${REVISION%~*}                 && curl -f -L -O https://github.com/nginx/pkg-oss/archive/${REVISION}.tar.gz                 && PKGOSSCHECKSUM="f7147a0886d037c75b36f0637a973beb07bf93ff34dea2c6d817f0272ae0d1814b5fa25aa8cc46dc7c57f91d5a7804f58dc1eac5813701ecd78654a88bcc563c *${REVISION}.tar.gz"                 && if [ "$(openssl sha512 -r ${REVISION}.tar.gz)" = "$PKGOSSCHECKSUM" ]; then                     echo "pkg-oss tarball checksum verification succeeded!";                 else                     echo "pkg-oss tarball checksum verification failed!";                     exit 1;                 fi                 && tar xzvf ${REVISION}.tar.gz                 && cd pkg-oss-${REVISION}                 && cd debian                 && for target in base module-geoip module-image-filter module-njs module-xslt module-acme; do                     make rules-$target;                     mk-build-deps --install --tool="apt-get -o Debug::pkgProblemResolver=yes --no-install-recommends --yes"                         debuild-$target/nginx-$NGINX_VERSION/debian/control;                 done                 && make base module-geoip module-image-filter module-njs module-xslt module-acme             )                         && apt-mark showmanual | xargs apt-mark auto > /dev/null             && { [ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; }                         && ls -lAFh "$tempDir"             && ( cd "$tempDir" && dpkg-scanpackages . > Packages )             && grep '^Package: ' "$tempDir/Packages"             && echo "deb [ trusted=yes ] file://$tempDir ./" > /etc/apt/sources.list.d/temp.list             && apt-get -o Acquire::GzipIndexes=false update             ;;     esac         && apt-get install --no-install-recommends --no-install-suggests -y                         $nginxPackages                         gettext-base                         curl     && apt-get remove --purge --auto-remove -y && rm -rf /var/lib/apt/lists/* /etc/apt/sources.list.d/nginx.list         && if [ -n "$tempDir" ]; then         apt-get purge -y --auto-remove         && rm -rf "$tempDir" /etc/apt/sources.list.d/temp.list;     fi     && ln -sf /dev/stdout /var/log/nginx/access.log     && ln -sf /dev/stderr /var/log/nginx/error.log     && mkdir /docker-entrypoint.d # buildkit
# Sat, 19 Dec 2026 02:30:09 GMT
COPY docker-entrypoint.sh / # buildkit
# Sat, 19 Dec 2026 02:30:09 GMT
COPY 10-listen-on-ipv6-by-default.sh /docker-entrypoint.d # buildkit
# Sat, 19 Dec 2026 02:30:09 GMT
COPY 15-local-resolvers.envsh /docker-entrypoint.d # buildkit
# Sat, 19 Dec 2026 02:30:09 GMT
COPY 20-envsubst-on-templates.sh /docker-entrypoint.d # buildkit
# Sat, 19 Dec 2026 02:30:09 GMT
COPY 30-tune-worker-processes.sh /docker-entrypoint.d # buildkit
# Sat, 19 Dec 2026 02:30:09 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:30:09 GMT
EXPOSE map[80/tcp:{}]
# Sat, 19 Dec 2026 02:30:09 GMT
STOPSIGNAL SIGQUIT
# Sat, 19 Dec 2026 02:30:09 GMT
CMD ["nginx" "-g" "daemon off;"]
```

-	Layers:
	-	`sha256:67ddc0e63a62f9370b2107407107cd4b1bc90be9db4d27a74cd0283f1beac1d2`  
		Last Modified: Sat, 19 Dec 2026 01:15:40 GMT  
		Size: 26.3 MB (26348740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca693a04aa7d4dc8e28fda2ff7f6c7da5c21fef517124b20312f555a58263f1d`  
		Last Modified: Sat, 19 Dec 2026 02:31:03 GMT  
		Size: 27.0 MB (26952509 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ada4b4286062c033b790fdd253f0a168535c7379f7cfc1bedf89c97ca86e376c`  
		Last Modified: Sat, 19 Dec 2026 02:31:02 GMT  
		Size: 628.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4c519be9dde0fba34966f046084a582a82af8c9004e261c2a071e45725fa3d85`  
		Last Modified: Sat, 19 Dec 2026 02:31:02 GMT  
		Size: 965.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:57becf4400f5385eeb0a90d663dc499657364f4b330a47f0bfbadfde13f64a71`  
		Last Modified: Sat, 19 Dec 2026 02:31:02 GMT  
		Size: 405.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72b9c5ca69d957ef6c856ca8aa548117b0bd241c86a81a954452102f1dc20d83`  
		Last Modified: Sat, 19 Dec 2026 02:31:03 GMT  
		Size: 1.2 KB (1212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4ddd00ae954e389c4dceeaa9482b1874e6d7d67e57755a78c0e1c75b73da9082`  
		Last Modified: Sat, 19 Dec 2026 02:31:03 GMT  
		Size: 1.4 KB (1399 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nginx:mainline-trixie` - unknown; unknown

```console
$ docker pull nginx@sha256:7bc1611f1cd015086060abc875c7b0363be5d388729f9d4742ef7827e533d256
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.9 MB (2903247 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c125f2d2118fafae5d5f913b9102c9c7917233938b0091d5cb0eff459aaa3bb2`

```dockerfile
```

-	Layers:
	-	`sha256:a92a9c552adab13ea9becb7f7a506b60db714f20dd4b34684da5ff8dc381bdfa`  
		Last Modified: Sat, 19 Dec 2026 02:31:02 GMT  
		Size: 2.9 MB (2867958 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:05a3273e39a544653401db6ca8da0725bd003b7a27788031d2ac30709d0c78d3`  
		Last Modified: Sat, 19 Dec 2026 02:31:02 GMT  
		Size: 35.3 KB (35289 bytes)  
		MIME: application/vnd.in-toto+json

### `nginx:mainline-trixie` - linux; arm64 variant v8

```console
$ docker pull nginx@sha256:daaea3103dcf90b0f91a58440e5afe1c49c35b6e02447f77116176fd6fbfeb5e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **62.3 MB (62331700 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1884b57f82e94777f00fc05782758f4858b0675fa6c6d39946866911df1e8444`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["nginx","-g","daemon off;"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:13:17 GMT
LABEL maintainer=NGINX Docker Maintainers <docker-maint@nginx.com>
# Sat, 19 Dec 2026 02:13:17 GMT
ENV NGINX_VERSION=1.31.11
# Sat, 19 Dec 2026 02:13:17 GMT
ENV NJS_VERSION=1.0.2
# Sat, 19 Dec 2026 02:13:17 GMT
ENV NJS_RELEASE=1~trixie
# Sat, 19 Dec 2026 02:13:17 GMT
ENV ACME_VERSION=0.4.2
# Sat, 19 Dec 2026 02:13:17 GMT
ENV PKG_RELEASE=1~trixie
# Sat, 19 Dec 2026 02:13:17 GMT
ENV DYNPKG_RELEASE=1~trixie
# Sat, 19 Dec 2026 02:13:17 GMT
RUN set -x     && groupadd --system --gid 101 nginx     && useradd --system --gid nginx --no-create-home --home /nonexistent --comment "nginx user" --shell /bin/false --uid 101 nginx     && apt-get update     && apt-get install --no-install-recommends --no-install-suggests -y gnupg1 ca-certificates     &&     NGINX_GPGKEYS="573BFD6B3D8FBC641079A6ABABF5BD827BD9BF62 8540A6F18833A80E9C1653A42FD21310B49F6B46 9E9BE90EACBCDE69FE9B204CBCDCD8A38D88A2B3";     NGINX_GPGKEY_PATH=/etc/apt/keyrings/nginx-archive-keyring.gpg;     export GNUPGHOME="$(mktemp -d)";     found='';     for NGINX_GPGKEY in $NGINX_GPGKEYS; do     for server in         hkp://keyserver.ubuntu.com:80         pgp.mit.edu     ; do         echo "Fetching GPG key $NGINX_GPGKEY from $server";         gpg1 --batch --keyserver "$server" --keyserver-options timeout=10 --recv-keys "$NGINX_GPGKEY" && found=yes && break;     done;     test -z "$found" && echo >&2 "error: failed to fetch GPG key $NGINX_GPGKEY" && exit 1;     done;     gpg1 --batch --export $NGINX_GPGKEYS > "$NGINX_GPGKEY_PATH" ;     rm -rf "$GNUPGHOME";     apt-get remove --purge --auto-remove -y gnupg1 && rm -rf /var/lib/apt/lists/*     && dpkgArch="$(dpkg --print-architecture)"     && nginxPackages="         nginx=${NGINX_VERSION}-${PKG_RELEASE}         nginx-module-xslt=${NGINX_VERSION}-${DYNPKG_RELEASE}         nginx-module-geoip=${NGINX_VERSION}-${DYNPKG_RELEASE}         nginx-module-image-filter=${NGINX_VERSION}-${DYNPKG_RELEASE}         nginx-module-njs=${NGINX_VERSION}+${NJS_VERSION}-${NJS_RELEASE}         nginx-module-acme=${NGINX_VERSION}+${ACME_VERSION}-${PKG_RELEASE}     "     && case "$dpkgArch" in         amd64|arm64)             echo "deb [signed-by=$NGINX_GPGKEY_PATH] https://nginx.org/packages/mainline/debian/ trixie nginx" >> /etc/apt/sources.list.d/nginx.list             && apt-get update             ;;         *)             tempDir="$(mktemp -d)"             && chmod 777 "$tempDir"                         && savedAptMark="$(apt-mark showmanual)"                         && apt-get update             && apt-get install --no-install-recommends --no-install-suggests -y                 cargo                 curl                 devscripts                 equivs                 git                 libxml2-utils                 lsb-release                 xsltproc             && (                 cd "$tempDir"                 && export CARGO_HOME="$tempDir/.cargo"                 && REVISION="${NGINX_VERSION}-${PKG_RELEASE}"                 && REVISION=${REVISION%~*}                 && curl -f -L -O https://github.com/nginx/pkg-oss/archive/${REVISION}.tar.gz                 && PKGOSSCHECKSUM="f7147a0886d037c75b36f0637a973beb07bf93ff34dea2c6d817f0272ae0d1814b5fa25aa8cc46dc7c57f91d5a7804f58dc1eac5813701ecd78654a88bcc563c *${REVISION}.tar.gz"                 && if [ "$(openssl sha512 -r ${REVISION}.tar.gz)" = "$PKGOSSCHECKSUM" ]; then                     echo "pkg-oss tarball checksum verification succeeded!";                 else                     echo "pkg-oss tarball checksum verification failed!";                     exit 1;                 fi                 && tar xzvf ${REVISION}.tar.gz                 && cd pkg-oss-${REVISION}                 && cd debian                 && for target in base module-geoip module-image-filter module-njs module-xslt module-acme; do                     make rules-$target;                     mk-build-deps --install --tool="apt-get -o Debug::pkgProblemResolver=yes --no-install-recommends --yes"                         debuild-$target/nginx-$NGINX_VERSION/debian/control;                 done                 && make base module-geoip module-image-filter module-njs module-xslt module-acme             )                         && apt-mark showmanual | xargs apt-mark auto > /dev/null             && { [ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; }                         && ls -lAFh "$tempDir"             && ( cd "$tempDir" && dpkg-scanpackages . > Packages )             && grep '^Package: ' "$tempDir/Packages"             && echo "deb [ trusted=yes ] file://$tempDir ./" > /etc/apt/sources.list.d/temp.list             && apt-get -o Acquire::GzipIndexes=false update             ;;     esac         && apt-get install --no-install-recommends --no-install-suggests -y                         $nginxPackages                         gettext-base                         curl     && apt-get remove --purge --auto-remove -y && rm -rf /var/lib/apt/lists/* /etc/apt/sources.list.d/nginx.list         && if [ -n "$tempDir" ]; then         apt-get purge -y --auto-remove         && rm -rf "$tempDir" /etc/apt/sources.list.d/temp.list;     fi     && ln -sf /dev/stdout /var/log/nginx/access.log     && ln -sf /dev/stderr /var/log/nginx/error.log     && mkdir /docker-entrypoint.d # buildkit
# Sat, 19 Dec 2026 02:13:17 GMT
COPY docker-entrypoint.sh / # buildkit
# Sat, 19 Dec 2026 02:13:17 GMT
COPY 10-listen-on-ipv6-by-default.sh /docker-entrypoint.d # buildkit
# Sat, 19 Dec 2026 02:13:17 GMT
COPY 15-local-resolvers.envsh /docker-entrypoint.d # buildkit
# Sat, 19 Dec 2026 02:13:17 GMT
COPY 20-envsubst-on-templates.sh /docker-entrypoint.d # buildkit
# Sat, 19 Dec 2026 02:13:17 GMT
COPY 30-tune-worker-processes.sh /docker-entrypoint.d # buildkit
# Sat, 19 Dec 2026 02:13:17 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:13:17 GMT
EXPOSE map[80/tcp:{}]
# Sat, 19 Dec 2026 02:13:17 GMT
STOPSIGNAL SIGQUIT
# Sat, 19 Dec 2026 02:13:17 GMT
CMD ["nginx" "-g" "daemon off;"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7a09c33d224190fa849f7920d9899521455123cb951682f5400a34ef8e4c4a5c`  
		Last Modified: Sat, 19 Dec 2026 02:13:55 GMT  
		Size: 32.0 MB (32042804 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ec9e70dea35324eaa9bc094fecde729e7b98c3b02fda3348cca7f8e158159bb0`  
		Last Modified: Sat, 19 Dec 2026 02:13:54 GMT  
		Size: 628.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:121faf100a81348abf3942b24f2dabc5954a8a053ebbd89ac1a28fe4c0356e4a`  
		Last Modified: Sat, 19 Dec 2026 02:13:54 GMT  
		Size: 964.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a051e6fccb6906c4c040abbf2d73ec259a17f19ddcf0dc7065ac061100bb8537`  
		Last Modified: Sat, 19 Dec 2026 02:13:54 GMT  
		Size: 404.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b766d2bdb7de53db4d2815e4f0d843335c22e5a0d33d9d229d1a831cda4b9115`  
		Last Modified: Sat, 19 Dec 2026 02:13:55 GMT  
		Size: 1.2 KB (1210 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cf7337683f4d7487c1d8990f9a2d45ee7bf8903157af93361203c03edb497bda`  
		Last Modified: Sat, 19 Dec 2026 02:13:55 GMT  
		Size: 1.4 KB (1399 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nginx:mainline-trixie` - unknown; unknown

```console
$ docker pull nginx@sha256:15dd98797b5a17dacd939a4c2959d4e59dfb3d2f17447b43eb08a38910d97a44
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.9 MB (2878458 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1173e35803250a4112ef6e2f74703a8b3ac8438db86eeb45df306f22cce85060`

```dockerfile
```

-	Layers:
	-	`sha256:ad6967369390a007d01b90d9ab0b9df2ce17468c4be08c028e763355bf5324fa`  
		Last Modified: Sat, 19 Dec 2026 02:13:54 GMT  
		Size: 2.8 MB (2843121 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:68f5e75f454bcb8aad8be403c5ce3fce7386131c321981b497eb542255d7782d`  
		Last Modified: Sat, 19 Dec 2026 02:13:54 GMT  
		Size: 35.3 KB (35337 bytes)  
		MIME: application/vnd.in-toto+json

### `nginx:mainline-trixie` - linux; 386

```console
$ docker pull nginx@sha256:6d864a60f3e66d3758bd396237b2df2ecf5e04f59ce539d455df67b158c98fe3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **64.6 MB (64555866 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a44f8e3a6d410d29c3e658fea7f4628a3fb35b56058aa4abf387b68d8822e206`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["nginx","-g","daemon off;"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:22:58 GMT
LABEL maintainer=NGINX Docker Maintainers <docker-maint@nginx.com>
# Sat, 19 Dec 2026 02:22:58 GMT
ENV NGINX_VERSION=1.31.11
# Sat, 19 Dec 2026 02:22:58 GMT
ENV NJS_VERSION=1.0.2
# Sat, 19 Dec 2026 02:22:58 GMT
ENV NJS_RELEASE=1~trixie
# Sat, 19 Dec 2026 02:22:58 GMT
ENV ACME_VERSION=0.4.2
# Sat, 19 Dec 2026 02:22:58 GMT
ENV PKG_RELEASE=1~trixie
# Sat, 19 Dec 2026 02:22:58 GMT
ENV DYNPKG_RELEASE=1~trixie
# Sat, 19 Dec 2026 02:22:58 GMT
RUN set -x     && groupadd --system --gid 101 nginx     && useradd --system --gid nginx --no-create-home --home /nonexistent --comment "nginx user" --shell /bin/false --uid 101 nginx     && apt-get update     && apt-get install --no-install-recommends --no-install-suggests -y gnupg1 ca-certificates     &&     NGINX_GPGKEYS="573BFD6B3D8FBC641079A6ABABF5BD827BD9BF62 8540A6F18833A80E9C1653A42FD21310B49F6B46 9E9BE90EACBCDE69FE9B204CBCDCD8A38D88A2B3";     NGINX_GPGKEY_PATH=/etc/apt/keyrings/nginx-archive-keyring.gpg;     export GNUPGHOME="$(mktemp -d)";     found='';     for NGINX_GPGKEY in $NGINX_GPGKEYS; do     for server in         hkp://keyserver.ubuntu.com:80         pgp.mit.edu     ; do         echo "Fetching GPG key $NGINX_GPGKEY from $server";         gpg1 --batch --keyserver "$server" --keyserver-options timeout=10 --recv-keys "$NGINX_GPGKEY" && found=yes && break;     done;     test -z "$found" && echo >&2 "error: failed to fetch GPG key $NGINX_GPGKEY" && exit 1;     done;     gpg1 --batch --export $NGINX_GPGKEYS > "$NGINX_GPGKEY_PATH" ;     rm -rf "$GNUPGHOME";     apt-get remove --purge --auto-remove -y gnupg1 && rm -rf /var/lib/apt/lists/*     && dpkgArch="$(dpkg --print-architecture)"     && nginxPackages="         nginx=${NGINX_VERSION}-${PKG_RELEASE}         nginx-module-xslt=${NGINX_VERSION}-${DYNPKG_RELEASE}         nginx-module-geoip=${NGINX_VERSION}-${DYNPKG_RELEASE}         nginx-module-image-filter=${NGINX_VERSION}-${DYNPKG_RELEASE}         nginx-module-njs=${NGINX_VERSION}+${NJS_VERSION}-${NJS_RELEASE}         nginx-module-acme=${NGINX_VERSION}+${ACME_VERSION}-${PKG_RELEASE}     "     && case "$dpkgArch" in         amd64|arm64)             echo "deb [signed-by=$NGINX_GPGKEY_PATH] https://nginx.org/packages/mainline/debian/ trixie nginx" >> /etc/apt/sources.list.d/nginx.list             && apt-get update             ;;         *)             tempDir="$(mktemp -d)"             && chmod 777 "$tempDir"                         && savedAptMark="$(apt-mark showmanual)"                         && apt-get update             && apt-get install --no-install-recommends --no-install-suggests -y                 cargo                 curl                 devscripts                 equivs                 git                 libxml2-utils                 lsb-release                 xsltproc             && (                 cd "$tempDir"                 && export CARGO_HOME="$tempDir/.cargo"                 && REVISION="${NGINX_VERSION}-${PKG_RELEASE}"                 && REVISION=${REVISION%~*}                 && curl -f -L -O https://github.com/nginx/pkg-oss/archive/${REVISION}.tar.gz                 && PKGOSSCHECKSUM="f7147a0886d037c75b36f0637a973beb07bf93ff34dea2c6d817f0272ae0d1814b5fa25aa8cc46dc7c57f91d5a7804f58dc1eac5813701ecd78654a88bcc563c *${REVISION}.tar.gz"                 && if [ "$(openssl sha512 -r ${REVISION}.tar.gz)" = "$PKGOSSCHECKSUM" ]; then                     echo "pkg-oss tarball checksum verification succeeded!";                 else                     echo "pkg-oss tarball checksum verification failed!";                     exit 1;                 fi                 && tar xzvf ${REVISION}.tar.gz                 && cd pkg-oss-${REVISION}                 && cd debian                 && for target in base module-geoip module-image-filter module-njs module-xslt module-acme; do                     make rules-$target;                     mk-build-deps --install --tool="apt-get -o Debug::pkgProblemResolver=yes --no-install-recommends --yes"                         debuild-$target/nginx-$NGINX_VERSION/debian/control;                 done                 && make base module-geoip module-image-filter module-njs module-xslt module-acme             )                         && apt-mark showmanual | xargs apt-mark auto > /dev/null             && { [ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; }                         && ls -lAFh "$tempDir"             && ( cd "$tempDir" && dpkg-scanpackages . > Packages )             && grep '^Package: ' "$tempDir/Packages"             && echo "deb [ trusted=yes ] file://$tempDir ./" > /etc/apt/sources.list.d/temp.list             && apt-get -o Acquire::GzipIndexes=false update             ;;     esac         && apt-get install --no-install-recommends --no-install-suggests -y                         $nginxPackages                         gettext-base                         curl     && apt-get remove --purge --auto-remove -y && rm -rf /var/lib/apt/lists/* /etc/apt/sources.list.d/nginx.list         && if [ -n "$tempDir" ]; then         apt-get purge -y --auto-remove         && rm -rf "$tempDir" /etc/apt/sources.list.d/temp.list;     fi     && ln -sf /dev/stdout /var/log/nginx/access.log     && ln -sf /dev/stderr /var/log/nginx/error.log     && mkdir /docker-entrypoint.d # buildkit
# Sat, 19 Dec 2026 02:22:58 GMT
COPY docker-entrypoint.sh / # buildkit
# Sat, 19 Dec 2026 02:22:58 GMT
COPY 10-listen-on-ipv6-by-default.sh /docker-entrypoint.d # buildkit
# Sat, 19 Dec 2026 02:22:58 GMT
COPY 15-local-resolvers.envsh /docker-entrypoint.d # buildkit
# Sat, 19 Dec 2026 02:22:58 GMT
COPY 20-envsubst-on-templates.sh /docker-entrypoint.d # buildkit
# Sat, 19 Dec 2026 02:22:59 GMT
COPY 30-tune-worker-processes.sh /docker-entrypoint.d # buildkit
# Sat, 19 Dec 2026 02:22:59 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:22:59 GMT
EXPOSE map[80/tcp:{}]
# Sat, 19 Dec 2026 02:22:59 GMT
STOPSIGNAL SIGQUIT
# Sat, 19 Dec 2026 02:22:59 GMT
CMD ["nginx" "-g" "daemon off;"]
```

-	Layers:
	-	`sha256:fa3b425bceec8c30f26c22d8a5db7c56ee56338a3482a586601cac5c53df26c6`  
		Last Modified: Sat, 19 Dec 2026 01:16:48 GMT  
		Size: 31.4 MB (31445065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b0bb78d20f01ba52383c2b2b822649f56175121be9eedca9ef900b941cdf650f`  
		Last Modified: Sat, 19 Dec 2026 02:23:35 GMT  
		Size: 33.1 MB (33106188 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4703b843157304b8d173df12752e007113364f9558bace3b6e1601772852ffa1`  
		Last Modified: Sat, 19 Dec 2026 02:23:34 GMT  
		Size: 626.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a5967728895a20a5f5786d3b037c227f070700dca1b714ee5c225d22ac8cc177`  
		Last Modified: Sat, 19 Dec 2026 02:23:34 GMT  
		Size: 967.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0855b709df339de4683e0b0e9dc0b90c0498579ffac24ce2677b9834a3595e59`  
		Last Modified: Sat, 19 Dec 2026 02:23:34 GMT  
		Size: 406.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2c9ca7b5347fb1bf50bc299fa4808f23a90b71f5b1ad86f1debf9b103991906f`  
		Last Modified: Sat, 19 Dec 2026 02:23:35 GMT  
		Size: 1.2 KB (1213 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c65e727151600960bd6872c4ff0982ded80b47ae5b7be29430561a260905a760`  
		Last Modified: Sat, 19 Dec 2026 02:23:35 GMT  
		Size: 1.4 KB (1401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nginx:mainline-trixie` - unknown; unknown

```console
$ docker pull nginx@sha256:57efa793e57455b9f69c86cf1b8d48558465cf36b861a78289fb7299d42a3126
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.9 MB (2897848 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:da878cc14645659521fa7bdf1ad641a82fb85ad26e74fd2eaadb56cb847746b2`

```dockerfile
```

-	Layers:
	-	`sha256:95bed47a6e6daf51c0c3cee416f9c87c02bc3f54ef1be23f255dcf5811cf0cff`  
		Last Modified: Sat, 19 Dec 2026 02:23:34 GMT  
		Size: 2.9 MB (2862751 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ebdef2d6a57ca830a0794146626d878dab56bf222fdf7bcb1186f04d925be4f5`  
		Last Modified: Sat, 19 Dec 2026 02:23:34 GMT  
		Size: 35.1 KB (35097 bytes)  
		MIME: application/vnd.in-toto+json

### `nginx:mainline-trixie` - linux; ppc64le

```console
$ docker pull nginx@sha256:39b3b382770c1503927e879d705312cdbccfe135ccb05759f203603168f715de
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **68.3 MB (68333345 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d09446492c5f54211b5dc3f0a72331b42ff8ffc55f761f1ca19a3b78c5aa6529`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["nginx","-g","daemon off;"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:41:16 GMT
LABEL maintainer=NGINX Docker Maintainers <docker-maint@nginx.com>
# Sat, 19 Dec 2026 02:41:16 GMT
ENV NGINX_VERSION=1.31.11
# Sat, 19 Dec 2026 02:41:16 GMT
ENV NJS_VERSION=1.0.2
# Sat, 19 Dec 2026 02:41:16 GMT
ENV NJS_RELEASE=1~trixie
# Sat, 19 Dec 2026 02:41:16 GMT
ENV ACME_VERSION=0.4.2
# Sat, 19 Dec 2026 02:41:16 GMT
ENV PKG_RELEASE=1~trixie
# Sat, 19 Dec 2026 02:41:16 GMT
ENV DYNPKG_RELEASE=1~trixie
# Sat, 19 Dec 2026 02:41:16 GMT
RUN set -x     && groupadd --system --gid 101 nginx     && useradd --system --gid nginx --no-create-home --home /nonexistent --comment "nginx user" --shell /bin/false --uid 101 nginx     && apt-get update     && apt-get install --no-install-recommends --no-install-suggests -y gnupg1 ca-certificates     &&     NGINX_GPGKEYS="573BFD6B3D8FBC641079A6ABABF5BD827BD9BF62 8540A6F18833A80E9C1653A42FD21310B49F6B46 9E9BE90EACBCDE69FE9B204CBCDCD8A38D88A2B3";     NGINX_GPGKEY_PATH=/etc/apt/keyrings/nginx-archive-keyring.gpg;     export GNUPGHOME="$(mktemp -d)";     found='';     for NGINX_GPGKEY in $NGINX_GPGKEYS; do     for server in         hkp://keyserver.ubuntu.com:80         pgp.mit.edu     ; do         echo "Fetching GPG key $NGINX_GPGKEY from $server";         gpg1 --batch --keyserver "$server" --keyserver-options timeout=10 --recv-keys "$NGINX_GPGKEY" && found=yes && break;     done;     test -z "$found" && echo >&2 "error: failed to fetch GPG key $NGINX_GPGKEY" && exit 1;     done;     gpg1 --batch --export $NGINX_GPGKEYS > "$NGINX_GPGKEY_PATH" ;     rm -rf "$GNUPGHOME";     apt-get remove --purge --auto-remove -y gnupg1 && rm -rf /var/lib/apt/lists/*     && dpkgArch="$(dpkg --print-architecture)"     && nginxPackages="         nginx=${NGINX_VERSION}-${PKG_RELEASE}         nginx-module-xslt=${NGINX_VERSION}-${DYNPKG_RELEASE}         nginx-module-geoip=${NGINX_VERSION}-${DYNPKG_RELEASE}         nginx-module-image-filter=${NGINX_VERSION}-${DYNPKG_RELEASE}         nginx-module-njs=${NGINX_VERSION}+${NJS_VERSION}-${NJS_RELEASE}         nginx-module-acme=${NGINX_VERSION}+${ACME_VERSION}-${PKG_RELEASE}     "     && case "$dpkgArch" in         amd64|arm64)             echo "deb [signed-by=$NGINX_GPGKEY_PATH] https://nginx.org/packages/mainline/debian/ trixie nginx" >> /etc/apt/sources.list.d/nginx.list             && apt-get update             ;;         *)             tempDir="$(mktemp -d)"             && chmod 777 "$tempDir"                         && savedAptMark="$(apt-mark showmanual)"                         && apt-get update             && apt-get install --no-install-recommends --no-install-suggests -y                 cargo                 curl                 devscripts                 equivs                 git                 libxml2-utils                 lsb-release                 xsltproc             && (                 cd "$tempDir"                 && export CARGO_HOME="$tempDir/.cargo"                 && REVISION="${NGINX_VERSION}-${PKG_RELEASE}"                 && REVISION=${REVISION%~*}                 && curl -f -L -O https://github.com/nginx/pkg-oss/archive/${REVISION}.tar.gz                 && PKGOSSCHECKSUM="f7147a0886d037c75b36f0637a973beb07bf93ff34dea2c6d817f0272ae0d1814b5fa25aa8cc46dc7c57f91d5a7804f58dc1eac5813701ecd78654a88bcc563c *${REVISION}.tar.gz"                 && if [ "$(openssl sha512 -r ${REVISION}.tar.gz)" = "$PKGOSSCHECKSUM" ]; then                     echo "pkg-oss tarball checksum verification succeeded!";                 else                     echo "pkg-oss tarball checksum verification failed!";                     exit 1;                 fi                 && tar xzvf ${REVISION}.tar.gz                 && cd pkg-oss-${REVISION}                 && cd debian                 && for target in base module-geoip module-image-filter module-njs module-xslt module-acme; do                     make rules-$target;                     mk-build-deps --install --tool="apt-get -o Debug::pkgProblemResolver=yes --no-install-recommends --yes"                         debuild-$target/nginx-$NGINX_VERSION/debian/control;                 done                 && make base module-geoip module-image-filter module-njs module-xslt module-acme             )                         && apt-mark showmanual | xargs apt-mark auto > /dev/null             && { [ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; }                         && ls -lAFh "$tempDir"             && ( cd "$tempDir" && dpkg-scanpackages . > Packages )             && grep '^Package: ' "$tempDir/Packages"             && echo "deb [ trusted=yes ] file://$tempDir ./" > /etc/apt/sources.list.d/temp.list             && apt-get -o Acquire::GzipIndexes=false update             ;;     esac         && apt-get install --no-install-recommends --no-install-suggests -y                         $nginxPackages                         gettext-base                         curl     && apt-get remove --purge --auto-remove -y && rm -rf /var/lib/apt/lists/* /etc/apt/sources.list.d/nginx.list         && if [ -n "$tempDir" ]; then         apt-get purge -y --auto-remove         && rm -rf "$tempDir" /etc/apt/sources.list.d/temp.list;     fi     && ln -sf /dev/stdout /var/log/nginx/access.log     && ln -sf /dev/stderr /var/log/nginx/error.log     && mkdir /docker-entrypoint.d # buildkit
# Sat, 19 Dec 2026 02:41:16 GMT
COPY docker-entrypoint.sh / # buildkit
# Sat, 19 Dec 2026 02:41:16 GMT
COPY 10-listen-on-ipv6-by-default.sh /docker-entrypoint.d # buildkit
# Sat, 19 Dec 2026 02:41:17 GMT
COPY 15-local-resolvers.envsh /docker-entrypoint.d # buildkit
# Sat, 19 Dec 2026 02:41:17 GMT
COPY 20-envsubst-on-templates.sh /docker-entrypoint.d # buildkit
# Sat, 19 Dec 2026 02:41:17 GMT
COPY 30-tune-worker-processes.sh /docker-entrypoint.d # buildkit
# Sat, 19 Dec 2026 02:41:17 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:41:17 GMT
EXPOSE map[80/tcp:{}]
# Sat, 19 Dec 2026 02:41:17 GMT
STOPSIGNAL SIGQUIT
# Sat, 19 Dec 2026 02:41:17 GMT
CMD ["nginx" "-g" "daemon off;"]
```

-	Layers:
	-	`sha256:a00ffc9f1441bd3e97b65fb4fe3c14a6963af981adf5b5b920791a131eb2384a`  
		Last Modified: Sat, 19 Dec 2026 01:18:24 GMT  
		Size: 33.7 MB (33738339 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a1703bf9ab764ac7bb46f52015e09da72ceb61bb79c4ef622a43d821d8cdc85`  
		Last Modified: Sat, 19 Dec 2026 02:42:37 GMT  
		Size: 34.6 MB (34590391 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f81244c011c45b2b842699d79fc9d9d65998053107db7aa36d0791098f86357c`  
		Last Modified: Sat, 19 Dec 2026 02:42:36 GMT  
		Size: 628.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:68278789d45d22ad28c273df3153c6eaa618b033d831149b45bdc59b965c9831`  
		Last Modified: Sat, 19 Dec 2026 02:42:36 GMT  
		Size: 967.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab6d1839c0ca231e698a14194594976537c5d1c7338e271e19aec7be11cfff5e`  
		Last Modified: Sat, 19 Dec 2026 02:42:36 GMT  
		Size: 406.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a3f1c1d81eaf3b814a10d238ed3e800e75adaf32a433f292863c34d9a9767b9a`  
		Last Modified: Sat, 19 Dec 2026 02:42:37 GMT  
		Size: 1.2 KB (1214 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:097867eef1346fdbb1cc88f91634aeccc64541106a56c229c2baca9e238ff108`  
		Last Modified: Sat, 19 Dec 2026 02:42:37 GMT  
		Size: 1.4 KB (1400 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nginx:mainline-trixie` - unknown; unknown

```console
$ docker pull nginx@sha256:5e51deb9a937137d0079bb08cb3c4b623a10dc553122497d01f13d0cc46a7c49
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.9 MB (2906156 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6a37bf4b29b04942a9be9035c0946b427e3a77b5566ae7e9e40ba4b2acd6932e`

```dockerfile
```

-	Layers:
	-	`sha256:8da90a85219df6e361ed84ac3da3821c5eb83c1c95c134b2794c69859243044f`  
		Last Modified: Sat, 19 Dec 2026 02:42:36 GMT  
		Size: 2.9 MB (2870915 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:90aecd6851e6684f541c00a70f10ec14219c4e0444a5d591558fbc24a1464d5e`  
		Last Modified: Sat, 19 Dec 2026 02:42:36 GMT  
		Size: 35.2 KB (35241 bytes)  
		MIME: application/vnd.in-toto+json

### `nginx:mainline-trixie` - linux; riscv64

```console
$ docker pull nginx@sha256:4e3207dbe76d871ed58114fe1561a9bda4b5f46981fdaea7d3d2486d88670613
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **58.7 MB (58711354 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:016a4b0dc063fab5ee35211e3329dd1c39fe769b594bc455905ad7083afe4520`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["nginx","-g","daemon off;"]`

```dockerfile
# Wed, 04 Nov 2026 21:23:39 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1793827419'
# Wed, 18 Nov 2026 20:18:39 GMT
LABEL maintainer=NGINX Docker Maintainers <docker-maint@nginx.com>
# Wed, 18 Nov 2026 20:18:39 GMT
ENV NGINX_VERSION=1.31.9
# Wed, 18 Nov 2026 20:18:39 GMT
ENV NJS_VERSION=1.0.2
# Wed, 18 Nov 2026 20:18:39 GMT
ENV NJS_RELEASE=1~trixie
# Wed, 18 Nov 2026 20:18:39 GMT
ENV ACME_VERSION=0.4.2
# Wed, 18 Nov 2026 20:18:39 GMT
ENV PKG_RELEASE=1~trixie
# Wed, 18 Nov 2026 20:18:39 GMT
ENV DYNPKG_RELEASE=1~trixie
# Wed, 18 Nov 2026 20:18:39 GMT
RUN set -x     && groupadd --system --gid 101 nginx     && useradd --system --gid nginx --no-create-home --home /nonexistent --comment "nginx user" --shell /bin/false --uid 101 nginx     && apt-get update     && apt-get install --no-install-recommends --no-install-suggests -y gnupg1 ca-certificates     &&     NGINX_GPGKEYS="573BFD6B3D8FBC641079A6ABABF5BD827BD9BF62 8540A6F18833A80E9C1653A42FD21310B49F6B46 9E9BE90EACBCDE69FE9B204CBCDCD8A38D88A2B3";     NGINX_GPGKEY_PATH=/etc/apt/keyrings/nginx-archive-keyring.gpg;     export GNUPGHOME="$(mktemp -d)";     found='';     for NGINX_GPGKEY in $NGINX_GPGKEYS; do     for server in         hkp://keyserver.ubuntu.com:80         pgp.mit.edu     ; do         echo "Fetching GPG key $NGINX_GPGKEY from $server";         gpg1 --batch --keyserver "$server" --keyserver-options timeout=10 --recv-keys "$NGINX_GPGKEY" && found=yes && break;     done;     test -z "$found" && echo >&2 "error: failed to fetch GPG key $NGINX_GPGKEY" && exit 1;     done;     gpg1 --batch --export $NGINX_GPGKEYS > "$NGINX_GPGKEY_PATH" ;     rm -rf "$GNUPGHOME";     apt-get remove --purge --auto-remove -y gnupg1 && rm -rf /var/lib/apt/lists/*     && dpkgArch="$(dpkg --print-architecture)"     && nginxPackages="         nginx=${NGINX_VERSION}-${PKG_RELEASE}         nginx-module-xslt=${NGINX_VERSION}-${DYNPKG_RELEASE}         nginx-module-geoip=${NGINX_VERSION}-${DYNPKG_RELEASE}         nginx-module-image-filter=${NGINX_VERSION}-${DYNPKG_RELEASE}         nginx-module-njs=${NGINX_VERSION}+${NJS_VERSION}-${NJS_RELEASE}         nginx-module-acme=${NGINX_VERSION}+${ACME_VERSION}-${PKG_RELEASE}     "     && case "$dpkgArch" in         amd64|arm64)             echo "deb [signed-by=$NGINX_GPGKEY_PATH] https://nginx.org/packages/mainline/debian/ trixie nginx" >> /etc/apt/sources.list.d/nginx.list             && apt-get update             ;;         *)             tempDir="$(mktemp -d)"             && chmod 777 "$tempDir"                         && savedAptMark="$(apt-mark showmanual)"                         && apt-get update             && apt-get install --no-install-recommends --no-install-suggests -y                 cargo                 curl                 devscripts                 equivs                 git                 libxml2-utils                 lsb-release                 xsltproc             && (                 cd "$tempDir"                 && export CARGO_HOME="$tempDir/.cargo"                 && REVISION="${NGINX_VERSION}-${PKG_RELEASE}"                 && REVISION=${REVISION%~*}                 && curl -f -L -O https://github.com/nginx/pkg-oss/archive/${REVISION}.tar.gz                 && PKGOSSCHECKSUM="220da8433bf53265cf51abeaa0b6fdd9b6c77d16ee75340cb7bfd6412513d4d0a5b82e38bdf24a0343956906ea43748eb9c8615e917f6488915c7d6b69ccb8c0 *${REVISION}.tar.gz"                 && if [ "$(openssl sha512 -r ${REVISION}.tar.gz)" = "$PKGOSSCHECKSUM" ]; then                     echo "pkg-oss tarball checksum verification succeeded!";                 else                     echo "pkg-oss tarball checksum verification failed!";                     exit 1;                 fi                 && tar xzvf ${REVISION}.tar.gz                 && cd pkg-oss-${REVISION}                 && cd debian                 && for target in base module-geoip module-image-filter module-njs module-xslt module-acme; do                     make rules-$target;                     mk-build-deps --install --tool="apt-get -o Debug::pkgProblemResolver=yes --no-install-recommends --yes"                         debuild-$target/nginx-$NGINX_VERSION/debian/control;                 done                 && make base module-geoip module-image-filter module-njs module-xslt module-acme             )                         && apt-mark showmanual | xargs apt-mark auto > /dev/null             && { [ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; }                         && ls -lAFh "$tempDir"             && ( cd "$tempDir" && dpkg-scanpackages . > Packages )             && grep '^Package: ' "$tempDir/Packages"             && echo "deb [ trusted=yes ] file://$tempDir ./" > /etc/apt/sources.list.d/temp.list             && apt-get -o Acquire::GzipIndexes=false update             ;;     esac         && apt-get install --no-install-recommends --no-install-suggests -y                         $nginxPackages                         gettext-base                         curl     && apt-get remove --purge --auto-remove -y && rm -rf /var/lib/apt/lists/* /etc/apt/sources.list.d/nginx.list         && if [ -n "$tempDir" ]; then         apt-get purge -y --auto-remove         && rm -rf "$tempDir" /etc/apt/sources.list.d/temp.list;     fi     && ln -sf /dev/stdout /var/log/nginx/access.log     && ln -sf /dev/stderr /var/log/nginx/error.log     && mkdir /docker-entrypoint.d # buildkit
# Wed, 18 Nov 2026 20:18:40 GMT
COPY docker-entrypoint.sh / # buildkit
# Wed, 18 Nov 2026 20:18:40 GMT
COPY 10-listen-on-ipv6-by-default.sh /docker-entrypoint.d # buildkit
# Wed, 18 Nov 2026 20:18:40 GMT
COPY 15-local-resolvers.envsh /docker-entrypoint.d # buildkit
# Wed, 18 Nov 2026 20:18:40 GMT
COPY 20-envsubst-on-templates.sh /docker-entrypoint.d # buildkit
# Thu, 19 Nov 2026 18:13:41 GMT
COPY 30-tune-worker-processes.sh /docker-entrypoint.d # buildkit
# Thu, 19 Nov 2026 18:13:41 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Thu, 19 Nov 2026 18:13:41 GMT
EXPOSE map[80/tcp:{}]
# Thu, 19 Nov 2026 18:13:41 GMT
STOPSIGNAL SIGQUIT
# Thu, 19 Nov 2026 18:13:41 GMT
CMD ["nginx" "-g" "daemon off;"]
```

-	Layers:
	-	`sha256:4b8428ae1a4b0dfd18fb4aa2bf9a6a71d7217123155666c4225a7e1b9aa074af`  
		Last Modified: Thu, 05 Nov 2026 07:38:54 GMT  
		Size: 28.3 MB (28346184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:338498cdbe0a7bc2bfd37c111118dc1292240aa9e0053dc7a162061eef42235d`  
		Last Modified: Thu, 19 Nov 2026 18:14:49 GMT  
		Size: 30.4 MB (30360562 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:15bd98edf53959410f8660d6ddaa6da8fdf0f1d47178e047948d557c6d7d9430`  
		Last Modified: Wed, 18 Nov 2026 20:20:17 GMT  
		Size: 628.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1e12a509d265d1e27b8973a20b7014b1505952a75c0e7e4632490ed578468a37`  
		Last Modified: Wed, 18 Nov 2026 20:20:17 GMT  
		Size: 966.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:597b183119d23b938449617ee66c02e813678a831e2fdd8a4170b37fd4f3d813`  
		Last Modified: Wed, 18 Nov 2026 20:20:17 GMT  
		Size: 405.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9b8ed539f83164f7269cbe42b15af0b0ee345741c6d537e1514cba9c00aef9cd`  
		Last Modified: Wed, 18 Nov 2026 20:20:18 GMT  
		Size: 1.2 KB (1212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c11877fa4ab912cbb840a0b4f35bad9157fd80a6f96897eaeea5ee0006dbc60d`  
		Last Modified: Thu, 19 Nov 2026 18:14:44 GMT  
		Size: 1.4 KB (1397 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nginx:mainline-trixie` - unknown; unknown

```console
$ docker pull nginx@sha256:af430d252c65d3cd85f1329b0e80afe991ada2ea5796fda1adad0560632a5ec7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.9 MB (2881578 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:188e01ca42f1c552fd185237d030aef7c178c678013c67396d57d554551a735b`

```dockerfile
```

-	Layers:
	-	`sha256:c7cee7bd9e9f29e04eee7241b606e5f4c54d8d65b134e86e4059b96fd09d5d14`  
		Last Modified: Thu, 19 Nov 2026 18:14:45 GMT  
		Size: 2.8 MB (2846342 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:905b5f2cbd9e5e72e16246e9028696e5ebe2063a66cfa193c82a197bc7c29294`  
		Last Modified: Thu, 19 Nov 2026 18:14:44 GMT  
		Size: 35.2 KB (35236 bytes)  
		MIME: application/vnd.in-toto+json

### `nginx:mainline-trixie` - linux; s390x

```console
$ docker pull nginx@sha256:ba1ae1326f5fbc54bba74e74194bc1b55a57bcd2f83a9e9f4f6ca8fb7a3d1e3a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **61.7 MB (61744228 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:78f6a83617c33e18d9d8c9615b115cbc3a269ad21dbab17956f4f6601cb699cd`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["nginx","-g","daemon off;"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:27:34 GMT
LABEL maintainer=NGINX Docker Maintainers <docker-maint@nginx.com>
# Sat, 19 Dec 2026 02:27:34 GMT
ENV NGINX_VERSION=1.31.11
# Sat, 19 Dec 2026 02:27:34 GMT
ENV NJS_VERSION=1.0.2
# Sat, 19 Dec 2026 02:27:34 GMT
ENV NJS_RELEASE=1~trixie
# Sat, 19 Dec 2026 02:27:34 GMT
ENV ACME_VERSION=0.4.2
# Sat, 19 Dec 2026 02:27:34 GMT
ENV PKG_RELEASE=1~trixie
# Sat, 19 Dec 2026 02:27:34 GMT
ENV DYNPKG_RELEASE=1~trixie
# Sat, 19 Dec 2026 02:27:34 GMT
RUN set -x     && groupadd --system --gid 101 nginx     && useradd --system --gid nginx --no-create-home --home /nonexistent --comment "nginx user" --shell /bin/false --uid 101 nginx     && apt-get update     && apt-get install --no-install-recommends --no-install-suggests -y gnupg1 ca-certificates     &&     NGINX_GPGKEYS="573BFD6B3D8FBC641079A6ABABF5BD827BD9BF62 8540A6F18833A80E9C1653A42FD21310B49F6B46 9E9BE90EACBCDE69FE9B204CBCDCD8A38D88A2B3";     NGINX_GPGKEY_PATH=/etc/apt/keyrings/nginx-archive-keyring.gpg;     export GNUPGHOME="$(mktemp -d)";     found='';     for NGINX_GPGKEY in $NGINX_GPGKEYS; do     for server in         hkp://keyserver.ubuntu.com:80         pgp.mit.edu     ; do         echo "Fetching GPG key $NGINX_GPGKEY from $server";         gpg1 --batch --keyserver "$server" --keyserver-options timeout=10 --recv-keys "$NGINX_GPGKEY" && found=yes && break;     done;     test -z "$found" && echo >&2 "error: failed to fetch GPG key $NGINX_GPGKEY" && exit 1;     done;     gpg1 --batch --export $NGINX_GPGKEYS > "$NGINX_GPGKEY_PATH" ;     rm -rf "$GNUPGHOME";     apt-get remove --purge --auto-remove -y gnupg1 && rm -rf /var/lib/apt/lists/*     && dpkgArch="$(dpkg --print-architecture)"     && nginxPackages="         nginx=${NGINX_VERSION}-${PKG_RELEASE}         nginx-module-xslt=${NGINX_VERSION}-${DYNPKG_RELEASE}         nginx-module-geoip=${NGINX_VERSION}-${DYNPKG_RELEASE}         nginx-module-image-filter=${NGINX_VERSION}-${DYNPKG_RELEASE}         nginx-module-njs=${NGINX_VERSION}+${NJS_VERSION}-${NJS_RELEASE}         nginx-module-acme=${NGINX_VERSION}+${ACME_VERSION}-${PKG_RELEASE}     "     && case "$dpkgArch" in         amd64|arm64)             echo "deb [signed-by=$NGINX_GPGKEY_PATH] https://nginx.org/packages/mainline/debian/ trixie nginx" >> /etc/apt/sources.list.d/nginx.list             && apt-get update             ;;         *)             tempDir="$(mktemp -d)"             && chmod 777 "$tempDir"                         && savedAptMark="$(apt-mark showmanual)"                         && apt-get update             && apt-get install --no-install-recommends --no-install-suggests -y                 cargo                 curl                 devscripts                 equivs                 git                 libxml2-utils                 lsb-release                 xsltproc             && (                 cd "$tempDir"                 && export CARGO_HOME="$tempDir/.cargo"                 && REVISION="${NGINX_VERSION}-${PKG_RELEASE}"                 && REVISION=${REVISION%~*}                 && curl -f -L -O https://github.com/nginx/pkg-oss/archive/${REVISION}.tar.gz                 && PKGOSSCHECKSUM="f7147a0886d037c75b36f0637a973beb07bf93ff34dea2c6d817f0272ae0d1814b5fa25aa8cc46dc7c57f91d5a7804f58dc1eac5813701ecd78654a88bcc563c *${REVISION}.tar.gz"                 && if [ "$(openssl sha512 -r ${REVISION}.tar.gz)" = "$PKGOSSCHECKSUM" ]; then                     echo "pkg-oss tarball checksum verification succeeded!";                 else                     echo "pkg-oss tarball checksum verification failed!";                     exit 1;                 fi                 && tar xzvf ${REVISION}.tar.gz                 && cd pkg-oss-${REVISION}                 && cd debian                 && for target in base module-geoip module-image-filter module-njs module-xslt module-acme; do                     make rules-$target;                     mk-build-deps --install --tool="apt-get -o Debug::pkgProblemResolver=yes --no-install-recommends --yes"                         debuild-$target/nginx-$NGINX_VERSION/debian/control;                 done                 && make base module-geoip module-image-filter module-njs module-xslt module-acme             )                         && apt-mark showmanual | xargs apt-mark auto > /dev/null             && { [ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; }                         && ls -lAFh "$tempDir"             && ( cd "$tempDir" && dpkg-scanpackages . > Packages )             && grep '^Package: ' "$tempDir/Packages"             && echo "deb [ trusted=yes ] file://$tempDir ./" > /etc/apt/sources.list.d/temp.list             && apt-get -o Acquire::GzipIndexes=false update             ;;     esac         && apt-get install --no-install-recommends --no-install-suggests -y                         $nginxPackages                         gettext-base                         curl     && apt-get remove --purge --auto-remove -y && rm -rf /var/lib/apt/lists/* /etc/apt/sources.list.d/nginx.list         && if [ -n "$tempDir" ]; then         apt-get purge -y --auto-remove         && rm -rf "$tempDir" /etc/apt/sources.list.d/temp.list;     fi     && ln -sf /dev/stdout /var/log/nginx/access.log     && ln -sf /dev/stderr /var/log/nginx/error.log     && mkdir /docker-entrypoint.d # buildkit
# Sat, 19 Dec 2026 02:27:34 GMT
COPY docker-entrypoint.sh / # buildkit
# Sat, 19 Dec 2026 02:27:34 GMT
COPY 10-listen-on-ipv6-by-default.sh /docker-entrypoint.d # buildkit
# Sat, 19 Dec 2026 02:27:34 GMT
COPY 15-local-resolvers.envsh /docker-entrypoint.d # buildkit
# Sat, 19 Dec 2026 02:27:34 GMT
COPY 20-envsubst-on-templates.sh /docker-entrypoint.d # buildkit
# Sat, 19 Dec 2026 02:27:34 GMT
COPY 30-tune-worker-processes.sh /docker-entrypoint.d # buildkit
# Sat, 19 Dec 2026 02:27:34 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:27:34 GMT
EXPOSE map[80/tcp:{}]
# Sat, 19 Dec 2026 02:27:34 GMT
STOPSIGNAL SIGQUIT
# Sat, 19 Dec 2026 02:27:34 GMT
CMD ["nginx" "-g" "daemon off;"]
```

-	Layers:
	-	`sha256:f125d8b13baf3a55a16153639c3289f9c3c054b56d62c9ffad887c39f55b6ce5`  
		Last Modified: Sat, 19 Dec 2026 01:16:26 GMT  
		Size: 30.0 MB (29994235 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:53ca62c707813832a20f941193099ad44651cb18e11e90d06db215dbe8be50a7`  
		Last Modified: Sat, 19 Dec 2026 02:28:39 GMT  
		Size: 31.7 MB (31745378 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ccdf40d05d16360d3f906d0eaf190e3541d628f61a456e9dd7eb1d1de5bf0d00`  
		Last Modified: Sat, 19 Dec 2026 02:28:37 GMT  
		Size: 629.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:15220cdb1f797eeb85652b89a27c7448e283683dac726389e602adb0cbfeeaf1`  
		Last Modified: Sat, 19 Dec 2026 02:28:36 GMT  
		Size: 967.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:40e6ab48795b2b4f6c7e7422d2ed639a4c416b85f75d1058e91d3af5d52f8eea`  
		Last Modified: Sat, 19 Dec 2026 02:28:37 GMT  
		Size: 406.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd18199c51aecdd7302c6b04e77810a697f39867df944fe8974040b77746503a`  
		Last Modified: Sat, 19 Dec 2026 02:28:38 GMT  
		Size: 1.2 KB (1212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:60f427f05b8e2cb9d3dfba0431060f8ad8235bebcc5dbe87ea19245e62b6444d`  
		Last Modified: Sat, 19 Dec 2026 02:28:38 GMT  
		Size: 1.4 KB (1401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nginx:mainline-trixie` - unknown; unknown

```console
$ docker pull nginx@sha256:7e8ce37d1ebeccec5de7f3fbe5c0056b7c72a035d652c50108a119a69926cd13
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.8 MB (2812294 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3ce1041c3f83f47032e2a55b52b09814d47f825983dccb232ade521c3436e75c`

```dockerfile
```

-	Layers:
	-	`sha256:552e83cd9070eefc7a2587fcb079bbee05a7ea5478dbbaae267c45a3d52ec493`  
		Last Modified: Sat, 19 Dec 2026 02:28:37 GMT  
		Size: 2.8 MB (2777134 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1950255efea271569f7ccf6e75b83bc5350ab3db5f7794ebac96b29a8bfc83c8`  
		Last Modified: Sat, 19 Dec 2026 02:28:37 GMT  
		Size: 35.2 KB (35160 bytes)  
		MIME: application/vnd.in-toto+json
