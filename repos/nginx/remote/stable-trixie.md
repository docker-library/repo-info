## `nginx:stable-trixie`

```console
$ docker pull nginx@sha256:3365b0811db5367912f2591c660ec6b4ec3795f3a9e02f675104d1bd25bbb652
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

### `nginx:stable-trixie` - linux; amd64

```console
$ docker pull nginx@sha256:e38f19fdb95f2f09268fab841119340c89ff53e83833ae4d47a1d80b68a2e7a6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **63.7 MB (63742048 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:91597888b05419df8bf0f92175982d7f35769d86391476948c53a55b476ed3ac`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["nginx","-g","daemon off;"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:18:03 GMT
LABEL maintainer=NGINX Docker Maintainers <docker-maint@nginx.com>
# Sat, 19 Dec 2026 02:18:03 GMT
ENV NGINX_VERSION=1.30.9
# Sat, 19 Dec 2026 02:18:03 GMT
ENV NJS_VERSION=1.0.2
# Sat, 19 Dec 2026 02:18:03 GMT
ENV NJS_RELEASE=1~trixie
# Sat, 19 Dec 2026 02:18:03 GMT
ENV ACME_VERSION=0.4.2
# Sat, 19 Dec 2026 02:18:03 GMT
ENV PKG_RELEASE=1~trixie
# Sat, 19 Dec 2026 02:18:03 GMT
ENV DYNPKG_RELEASE=1~trixie
# Sat, 19 Dec 2026 02:18:03 GMT
RUN set -x     && groupadd --system --gid 101 nginx     && useradd --system --gid nginx --no-create-home --home /nonexistent --comment "nginx user" --shell /bin/false --uid 101 nginx     && apt-get update     && apt-get install --no-install-recommends --no-install-suggests -y gnupg1 ca-certificates     &&     NGINX_GPGKEYS="573BFD6B3D8FBC641079A6ABABF5BD827BD9BF62 8540A6F18833A80E9C1653A42FD21310B49F6B46 9E9BE90EACBCDE69FE9B204CBCDCD8A38D88A2B3";     NGINX_GPGKEY_PATH=/etc/apt/keyrings/nginx-archive-keyring.gpg;     export GNUPGHOME="$(mktemp -d)";     found='';     for NGINX_GPGKEY in $NGINX_GPGKEYS; do     for server in         hkp://keyserver.ubuntu.com:80         pgp.mit.edu     ; do         echo "Fetching GPG key $NGINX_GPGKEY from $server";         gpg1 --batch --keyserver "$server" --keyserver-options timeout=10 --recv-keys "$NGINX_GPGKEY" && found=yes && break;     done;     test -z "$found" && echo >&2 "error: failed to fetch GPG key $NGINX_GPGKEY" && exit 1;     done;     gpg1 --batch --export $NGINX_GPGKEYS > "$NGINX_GPGKEY_PATH" ;     rm -rf "$GNUPGHOME";     apt-get remove --purge --auto-remove -y gnupg1 && rm -rf /var/lib/apt/lists/*     && dpkgArch="$(dpkg --print-architecture)"     && nginxPackages="         nginx=${NGINX_VERSION}-${PKG_RELEASE}         nginx-module-xslt=${NGINX_VERSION}-${DYNPKG_RELEASE}         nginx-module-geoip=${NGINX_VERSION}-${DYNPKG_RELEASE}         nginx-module-image-filter=${NGINX_VERSION}-${DYNPKG_RELEASE}         nginx-module-njs=${NGINX_VERSION}+${NJS_VERSION}-${NJS_RELEASE}         nginx-module-acme=${NGINX_VERSION}+${ACME_VERSION}-${PKG_RELEASE}     "     && case "$dpkgArch" in         amd64|arm64)             echo "deb [signed-by=$NGINX_GPGKEY_PATH] https://nginx.org/packages/debian/ trixie nginx" >> /etc/apt/sources.list.d/nginx.list             && apt-get update             ;;         *)             tempDir="$(mktemp -d)"             && chmod 777 "$tempDir"                         && savedAptMark="$(apt-mark showmanual)"                         && apt-get update             && apt-get install --no-install-recommends --no-install-suggests -y                 cargo                 curl                 devscripts                 equivs                 git                 libxml2-utils                 lsb-release                 xsltproc             && (                 cd "$tempDir"                 && export CARGO_HOME="$tempDir/.cargo"                 && REVISION="${NGINX_VERSION}-${PKG_RELEASE}"                 && REVISION=${REVISION%~*}                 && curl -f -L -O https://github.com/nginx/pkg-oss/archive/${REVISION}.tar.gz                 && PKGOSSCHECKSUM="6f7cdf1c4f29b7a13fd3c0a75d74bd65431fb594256a21a04044145cd18e52d08d1a244fd8b3d7120b38c7a82145847ed9a0f9355af71962fe7f1d88a6658646 *${REVISION}.tar.gz"                 && if [ "$(openssl sha512 -r ${REVISION}.tar.gz)" = "$PKGOSSCHECKSUM" ]; then                     echo "pkg-oss tarball checksum verification succeeded!";                 else                     echo "pkg-oss tarball checksum verification failed!";                     exit 1;                 fi                 && tar xzvf ${REVISION}.tar.gz                 && cd pkg-oss-${REVISION}                 && cd debian                 && for target in base module-geoip module-image-filter module-njs module-xslt module-acme; do                     make rules-$target;                     mk-build-deps --install --tool="apt-get -o Debug::pkgProblemResolver=yes --no-install-recommends --yes"                         debuild-$target/nginx-$NGINX_VERSION/debian/control;                 done                 && make base module-geoip module-image-filter module-njs module-xslt module-acme             )                         && apt-mark showmanual | xargs apt-mark auto > /dev/null             && { [ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; }                         && ls -lAFh "$tempDir"             && ( cd "$tempDir" && dpkg-scanpackages . > Packages )             && grep '^Package: ' "$tempDir/Packages"             && echo "deb [ trusted=yes ] file://$tempDir ./" > /etc/apt/sources.list.d/temp.list             && apt-get -o Acquire::GzipIndexes=false update             ;;     esac         && apt-get install --no-install-recommends --no-install-suggests -y                         $nginxPackages                         gettext-base                         curl     && apt-get remove --purge --auto-remove -y && rm -rf /var/lib/apt/lists/* /etc/apt/sources.list.d/nginx.list         && if [ -n "$tempDir" ]; then         apt-get purge -y --auto-remove         && rm -rf "$tempDir" /etc/apt/sources.list.d/temp.list;     fi     && ln -sf /dev/stdout /var/log/nginx/access.log     && ln -sf /dev/stderr /var/log/nginx/error.log     && mkdir /docker-entrypoint.d # buildkit
# Sat, 19 Dec 2026 02:18:03 GMT
COPY docker-entrypoint.sh / # buildkit
# Sat, 19 Dec 2026 02:18:03 GMT
COPY 10-listen-on-ipv6-by-default.sh /docker-entrypoint.d # buildkit
# Sat, 19 Dec 2026 02:18:03 GMT
COPY 15-local-resolvers.envsh /docker-entrypoint.d # buildkit
# Sat, 19 Dec 2026 02:18:03 GMT
COPY 20-envsubst-on-templates.sh /docker-entrypoint.d # buildkit
# Sat, 19 Dec 2026 02:18:03 GMT
COPY 30-tune-worker-processes.sh /docker-entrypoint.d # buildkit
# Sat, 19 Dec 2026 02:18:03 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:18:03 GMT
EXPOSE map[80/tcp:{}]
# Sat, 19 Dec 2026 02:18:03 GMT
STOPSIGNAL SIGQUIT
# Sat, 19 Dec 2026 02:18:03 GMT
CMD ["nginx" "-g" "daemon off;"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d9a4307b8769fd2574863a8a97ecc599a9bb570f7d85f28f70c4e68b76598a99`  
		Last Modified: Sat, 19 Dec 2026 02:18:44 GMT  
		Size: 33.8 MB (33807626 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd72bb21a14d1b3b082cc9a1f9acc3890fea0356169083507224f3558995c818`  
		Last Modified: Sat, 19 Dec 2026 02:18:43 GMT  
		Size: 628.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6322942425e04b802edce827f2ac8e9c9257851ff443b7735083c74bf15f40c`  
		Last Modified: Sat, 19 Dec 2026 02:18:43 GMT  
		Size: 964.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b6b5f3edb963bf1eabb13d6fe33701b39b3990a68b7799951d48573f804a7eb1`  
		Last Modified: Sat, 19 Dec 2026 02:18:43 GMT  
		Size: 404.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6488274c3315c73dd42cca3a06ddbc2a6a0d21af43fd30515bed62c42989a24`  
		Last Modified: Sat, 19 Dec 2026 02:18:44 GMT  
		Size: 1.2 KB (1212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6e11f2d9524e4689fb12c69d5303d6de08a610dab1883260c68dba7ebd11a34f`  
		Last Modified: Sat, 19 Dec 2026 02:18:44 GMT  
		Size: 1.4 KB (1399 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nginx:stable-trixie` - unknown; unknown

```console
$ docker pull nginx@sha256:38df7eae877714dd7db15af91522d4acf41f1ef003df526c63664a4936ee87d3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.9 MB (2869120 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:56b47d94de2d7754e434131f5e4577172626ab405a7f90693bf621fe2d094ee0`

```dockerfile
```

-	Layers:
	-	`sha256:a301d95984d97f0fa8c9f04689e37547ade472a442b48a03978cf5291c4be416`  
		Last Modified: Sat, 19 Dec 2026 02:18:43 GMT  
		Size: 2.8 MB (2835177 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d180f4a0dee28560ca908d6c311e2c857d1e6ec43744f2de93f5969dfb51ea6a`  
		Last Modified: Sat, 19 Dec 2026 02:18:43 GMT  
		Size: 33.9 KB (33943 bytes)  
		MIME: application/vnd.in-toto+json

### `nginx:stable-trixie` - linux; arm variant v5

```console
$ docker pull nginx@sha256:016ee35cbc0b6e9cc67c507415ac422ccdef57c9550f65c39d6f1064c58dd862
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **54.9 MB (54853494 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:464af36a149f7ea3e12a2f4d2e6d2e7558a2c6b73e3e5ad64e19467a08450548`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["nginx","-g","daemon off;"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armel' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:25:19 GMT
LABEL maintainer=NGINX Docker Maintainers <docker-maint@nginx.com>
# Sat, 19 Dec 2026 02:25:19 GMT
ENV NGINX_VERSION=1.30.9
# Sat, 19 Dec 2026 02:25:19 GMT
ENV NJS_VERSION=1.0.2
# Sat, 19 Dec 2026 02:25:19 GMT
ENV NJS_RELEASE=1~trixie
# Sat, 19 Dec 2026 02:25:19 GMT
ENV ACME_VERSION=0.4.2
# Sat, 19 Dec 2026 02:25:19 GMT
ENV PKG_RELEASE=1~trixie
# Sat, 19 Dec 2026 02:25:19 GMT
ENV DYNPKG_RELEASE=1~trixie
# Sat, 19 Dec 2026 02:25:19 GMT
RUN set -x     && groupadd --system --gid 101 nginx     && useradd --system --gid nginx --no-create-home --home /nonexistent --comment "nginx user" --shell /bin/false --uid 101 nginx     && apt-get update     && apt-get install --no-install-recommends --no-install-suggests -y gnupg1 ca-certificates     &&     NGINX_GPGKEYS="573BFD6B3D8FBC641079A6ABABF5BD827BD9BF62 8540A6F18833A80E9C1653A42FD21310B49F6B46 9E9BE90EACBCDE69FE9B204CBCDCD8A38D88A2B3";     NGINX_GPGKEY_PATH=/etc/apt/keyrings/nginx-archive-keyring.gpg;     export GNUPGHOME="$(mktemp -d)";     found='';     for NGINX_GPGKEY in $NGINX_GPGKEYS; do     for server in         hkp://keyserver.ubuntu.com:80         pgp.mit.edu     ; do         echo "Fetching GPG key $NGINX_GPGKEY from $server";         gpg1 --batch --keyserver "$server" --keyserver-options timeout=10 --recv-keys "$NGINX_GPGKEY" && found=yes && break;     done;     test -z "$found" && echo >&2 "error: failed to fetch GPG key $NGINX_GPGKEY" && exit 1;     done;     gpg1 --batch --export $NGINX_GPGKEYS > "$NGINX_GPGKEY_PATH" ;     rm -rf "$GNUPGHOME";     apt-get remove --purge --auto-remove -y gnupg1 && rm -rf /var/lib/apt/lists/*     && dpkgArch="$(dpkg --print-architecture)"     && nginxPackages="         nginx=${NGINX_VERSION}-${PKG_RELEASE}         nginx-module-xslt=${NGINX_VERSION}-${DYNPKG_RELEASE}         nginx-module-geoip=${NGINX_VERSION}-${DYNPKG_RELEASE}         nginx-module-image-filter=${NGINX_VERSION}-${DYNPKG_RELEASE}         nginx-module-njs=${NGINX_VERSION}+${NJS_VERSION}-${NJS_RELEASE}         nginx-module-acme=${NGINX_VERSION}+${ACME_VERSION}-${PKG_RELEASE}     "     && case "$dpkgArch" in         amd64|arm64)             echo "deb [signed-by=$NGINX_GPGKEY_PATH] https://nginx.org/packages/debian/ trixie nginx" >> /etc/apt/sources.list.d/nginx.list             && apt-get update             ;;         *)             tempDir="$(mktemp -d)"             && chmod 777 "$tempDir"                         && savedAptMark="$(apt-mark showmanual)"                         && apt-get update             && apt-get install --no-install-recommends --no-install-suggests -y                 cargo                 curl                 devscripts                 equivs                 git                 libxml2-utils                 lsb-release                 xsltproc             && (                 cd "$tempDir"                 && export CARGO_HOME="$tempDir/.cargo"                 && REVISION="${NGINX_VERSION}-${PKG_RELEASE}"                 && REVISION=${REVISION%~*}                 && curl -f -L -O https://github.com/nginx/pkg-oss/archive/${REVISION}.tar.gz                 && PKGOSSCHECKSUM="6f7cdf1c4f29b7a13fd3c0a75d74bd65431fb594256a21a04044145cd18e52d08d1a244fd8b3d7120b38c7a82145847ed9a0f9355af71962fe7f1d88a6658646 *${REVISION}.tar.gz"                 && if [ "$(openssl sha512 -r ${REVISION}.tar.gz)" = "$PKGOSSCHECKSUM" ]; then                     echo "pkg-oss tarball checksum verification succeeded!";                 else                     echo "pkg-oss tarball checksum verification failed!";                     exit 1;                 fi                 && tar xzvf ${REVISION}.tar.gz                 && cd pkg-oss-${REVISION}                 && cd debian                 && for target in base module-geoip module-image-filter module-njs module-xslt module-acme; do                     make rules-$target;                     mk-build-deps --install --tool="apt-get -o Debug::pkgProblemResolver=yes --no-install-recommends --yes"                         debuild-$target/nginx-$NGINX_VERSION/debian/control;                 done                 && make base module-geoip module-image-filter module-njs module-xslt module-acme             )                         && apt-mark showmanual | xargs apt-mark auto > /dev/null             && { [ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; }                         && ls -lAFh "$tempDir"             && ( cd "$tempDir" && dpkg-scanpackages . > Packages )             && grep '^Package: ' "$tempDir/Packages"             && echo "deb [ trusted=yes ] file://$tempDir ./" > /etc/apt/sources.list.d/temp.list             && apt-get -o Acquire::GzipIndexes=false update             ;;     esac         && apt-get install --no-install-recommends --no-install-suggests -y                         $nginxPackages                         gettext-base                         curl     && apt-get remove --purge --auto-remove -y && rm -rf /var/lib/apt/lists/* /etc/apt/sources.list.d/nginx.list         && if [ -n "$tempDir" ]; then         apt-get purge -y --auto-remove         && rm -rf "$tempDir" /etc/apt/sources.list.d/temp.list;     fi     && ln -sf /dev/stdout /var/log/nginx/access.log     && ln -sf /dev/stderr /var/log/nginx/error.log     && mkdir /docker-entrypoint.d # buildkit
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
	-	`sha256:681f43e8cacb73c14498b8f57c07e960d6d59a7111933f4f562cb112cf4a5285`  
		Last Modified: Sat, 19 Dec 2026 02:26:13 GMT  
		Size: 26.8 MB (26752482 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6b6a2bd6377bc38dd3b1c46c2634d2edf3768e36adc2606d2f953bdab392fd9f`  
		Last Modified: Sat, 19 Dec 2026 02:26:12 GMT  
		Size: 629.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4477517486fcc2a68c22416e973ad5af828395dcc9964e99695cd152136dc5a6`  
		Last Modified: Sat, 19 Dec 2026 02:26:12 GMT  
		Size: 966.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:381e9cd55ae0dbd5ca9e0dc5999e5492ed78b668d431ae77b724445b2b5cdcee`  
		Last Modified: Sat, 19 Dec 2026 02:26:12 GMT  
		Size: 406.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a717a6d7901dfc1c48a0dbcd094128c9d0eba32c73f3d04eeacaceee0990fe05`  
		Last Modified: Sat, 19 Dec 2026 02:26:13 GMT  
		Size: 1.2 KB (1213 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6fc66827693d4f9166fd86b3157365267e09a6b0605b5bf47d05a8b7710bf3b9`  
		Last Modified: Sat, 19 Dec 2026 02:26:13 GMT  
		Size: 1.4 KB (1401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nginx:stable-trixie` - unknown; unknown

```console
$ docker pull nginx@sha256:843be97973a04ab8fa3ccf90a76cdd1b24f629820d2eb1a222c96ee828c8c206
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.9 MB (2897239 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1df6aac783bf96be9f237d2c877fc07a9a5289d4e4d0d7898cd6880fab75d595`

```dockerfile
```

-	Layers:
	-	`sha256:370b78ef5b537bab120ccf16271f43abb05f01f7ed5648eff2bb359ad9b57ef5`  
		Last Modified: Sat, 19 Dec 2026 02:26:12 GMT  
		Size: 2.9 MB (2863200 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ce85d185be6e5c26fa3b232c3e3d6fc70cf1b34177175561671b8a33ef1cb142`  
		Last Modified: Sat, 19 Dec 2026 02:26:12 GMT  
		Size: 34.0 KB (34039 bytes)  
		MIME: application/vnd.in-toto+json

### `nginx:stable-trixie` - linux; arm variant v7

```console
$ docker pull nginx@sha256:6247fd026b5eff7e40c12b9530a3783ca7666c49e1d087484faea90fd33ddef5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **53.0 MB (53017839 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:badfc999945d7f9c66eba9ff1233558b9586965ce0969bc6c51cd1f1b85b4a23`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["nginx","-g","daemon off;"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:30:24 GMT
LABEL maintainer=NGINX Docker Maintainers <docker-maint@nginx.com>
# Sat, 19 Dec 2026 02:30:24 GMT
ENV NGINX_VERSION=1.30.9
# Sat, 19 Dec 2026 02:30:24 GMT
ENV NJS_VERSION=1.0.2
# Sat, 19 Dec 2026 02:30:24 GMT
ENV NJS_RELEASE=1~trixie
# Sat, 19 Dec 2026 02:30:24 GMT
ENV ACME_VERSION=0.4.2
# Sat, 19 Dec 2026 02:30:24 GMT
ENV PKG_RELEASE=1~trixie
# Sat, 19 Dec 2026 02:30:24 GMT
ENV DYNPKG_RELEASE=1~trixie
# Sat, 19 Dec 2026 02:30:24 GMT
RUN set -x     && groupadd --system --gid 101 nginx     && useradd --system --gid nginx --no-create-home --home /nonexistent --comment "nginx user" --shell /bin/false --uid 101 nginx     && apt-get update     && apt-get install --no-install-recommends --no-install-suggests -y gnupg1 ca-certificates     &&     NGINX_GPGKEYS="573BFD6B3D8FBC641079A6ABABF5BD827BD9BF62 8540A6F18833A80E9C1653A42FD21310B49F6B46 9E9BE90EACBCDE69FE9B204CBCDCD8A38D88A2B3";     NGINX_GPGKEY_PATH=/etc/apt/keyrings/nginx-archive-keyring.gpg;     export GNUPGHOME="$(mktemp -d)";     found='';     for NGINX_GPGKEY in $NGINX_GPGKEYS; do     for server in         hkp://keyserver.ubuntu.com:80         pgp.mit.edu     ; do         echo "Fetching GPG key $NGINX_GPGKEY from $server";         gpg1 --batch --keyserver "$server" --keyserver-options timeout=10 --recv-keys "$NGINX_GPGKEY" && found=yes && break;     done;     test -z "$found" && echo >&2 "error: failed to fetch GPG key $NGINX_GPGKEY" && exit 1;     done;     gpg1 --batch --export $NGINX_GPGKEYS > "$NGINX_GPGKEY_PATH" ;     rm -rf "$GNUPGHOME";     apt-get remove --purge --auto-remove -y gnupg1 && rm -rf /var/lib/apt/lists/*     && dpkgArch="$(dpkg --print-architecture)"     && nginxPackages="         nginx=${NGINX_VERSION}-${PKG_RELEASE}         nginx-module-xslt=${NGINX_VERSION}-${DYNPKG_RELEASE}         nginx-module-geoip=${NGINX_VERSION}-${DYNPKG_RELEASE}         nginx-module-image-filter=${NGINX_VERSION}-${DYNPKG_RELEASE}         nginx-module-njs=${NGINX_VERSION}+${NJS_VERSION}-${NJS_RELEASE}         nginx-module-acme=${NGINX_VERSION}+${ACME_VERSION}-${PKG_RELEASE}     "     && case "$dpkgArch" in         amd64|arm64)             echo "deb [signed-by=$NGINX_GPGKEY_PATH] https://nginx.org/packages/debian/ trixie nginx" >> /etc/apt/sources.list.d/nginx.list             && apt-get update             ;;         *)             tempDir="$(mktemp -d)"             && chmod 777 "$tempDir"                         && savedAptMark="$(apt-mark showmanual)"                         && apt-get update             && apt-get install --no-install-recommends --no-install-suggests -y                 cargo                 curl                 devscripts                 equivs                 git                 libxml2-utils                 lsb-release                 xsltproc             && (                 cd "$tempDir"                 && export CARGO_HOME="$tempDir/.cargo"                 && REVISION="${NGINX_VERSION}-${PKG_RELEASE}"                 && REVISION=${REVISION%~*}                 && curl -f -L -O https://github.com/nginx/pkg-oss/archive/${REVISION}.tar.gz                 && PKGOSSCHECKSUM="6f7cdf1c4f29b7a13fd3c0a75d74bd65431fb594256a21a04044145cd18e52d08d1a244fd8b3d7120b38c7a82145847ed9a0f9355af71962fe7f1d88a6658646 *${REVISION}.tar.gz"                 && if [ "$(openssl sha512 -r ${REVISION}.tar.gz)" = "$PKGOSSCHECKSUM" ]; then                     echo "pkg-oss tarball checksum verification succeeded!";                 else                     echo "pkg-oss tarball checksum verification failed!";                     exit 1;                 fi                 && tar xzvf ${REVISION}.tar.gz                 && cd pkg-oss-${REVISION}                 && cd debian                 && for target in base module-geoip module-image-filter module-njs module-xslt module-acme; do                     make rules-$target;                     mk-build-deps --install --tool="apt-get -o Debug::pkgProblemResolver=yes --no-install-recommends --yes"                         debuild-$target/nginx-$NGINX_VERSION/debian/control;                 done                 && make base module-geoip module-image-filter module-njs module-xslt module-acme             )                         && apt-mark showmanual | xargs apt-mark auto > /dev/null             && { [ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; }                         && ls -lAFh "$tempDir"             && ( cd "$tempDir" && dpkg-scanpackages . > Packages )             && grep '^Package: ' "$tempDir/Packages"             && echo "deb [ trusted=yes ] file://$tempDir ./" > /etc/apt/sources.list.d/temp.list             && apt-get -o Acquire::GzipIndexes=false update             ;;     esac         && apt-get install --no-install-recommends --no-install-suggests -y                         $nginxPackages                         gettext-base                         curl     && apt-get remove --purge --auto-remove -y && rm -rf /var/lib/apt/lists/* /etc/apt/sources.list.d/nginx.list         && if [ -n "$tempDir" ]; then         apt-get purge -y --auto-remove         && rm -rf "$tempDir" /etc/apt/sources.list.d/temp.list;     fi     && ln -sf /dev/stdout /var/log/nginx/access.log     && ln -sf /dev/stderr /var/log/nginx/error.log     && mkdir /docker-entrypoint.d # buildkit
# Sat, 19 Dec 2026 02:30:24 GMT
COPY docker-entrypoint.sh / # buildkit
# Sat, 19 Dec 2026 02:30:24 GMT
COPY 10-listen-on-ipv6-by-default.sh /docker-entrypoint.d # buildkit
# Sat, 19 Dec 2026 02:30:24 GMT
COPY 15-local-resolvers.envsh /docker-entrypoint.d # buildkit
# Sat, 19 Dec 2026 02:30:24 GMT
COPY 20-envsubst-on-templates.sh /docker-entrypoint.d # buildkit
# Sat, 19 Dec 2026 02:30:24 GMT
COPY 30-tune-worker-processes.sh /docker-entrypoint.d # buildkit
# Sat, 19 Dec 2026 02:30:24 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:30:24 GMT
EXPOSE map[80/tcp:{}]
# Sat, 19 Dec 2026 02:30:24 GMT
STOPSIGNAL SIGQUIT
# Sat, 19 Dec 2026 02:30:24 GMT
CMD ["nginx" "-g" "daemon off;"]
```

-	Layers:
	-	`sha256:67ddc0e63a62f9370b2107407107cd4b1bc90be9db4d27a74cd0283f1beac1d2`  
		Last Modified: Sat, 19 Dec 2026 01:15:40 GMT  
		Size: 26.3 MB (26348740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3f605ac72094bc61c0ca2f28c371234fb8d6064d16e89e561a021a57b723eaf6`  
		Last Modified: Sat, 19 Dec 2026 02:31:08 GMT  
		Size: 26.7 MB (26664497 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8c908fc88f350a6440c1660267065671eb9ec7b7151d40b08242f016f797e423`  
		Last Modified: Sat, 19 Dec 2026 02:31:07 GMT  
		Size: 627.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8eba04d4590d5e430782a91a3aaee83a56729117ec8370778e045e18686b5406`  
		Last Modified: Sat, 19 Dec 2026 02:31:07 GMT  
		Size: 964.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a0b57552e76c9ff07d93e34560d9211f763d7eda9b210dd35360fdfe9edac67d`  
		Last Modified: Sat, 19 Dec 2026 02:31:07 GMT  
		Size: 403.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:50a0fe1cc685aafb432e7c189443be32fb171e42275df0d0e828145248e1d15a`  
		Last Modified: Sat, 19 Dec 2026 02:31:08 GMT  
		Size: 1.2 KB (1210 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:77056d8b9483fb8b220581fa86d0ce09589a481545643b499e47950dc4e7e604`  
		Last Modified: Sat, 19 Dec 2026 02:31:08 GMT  
		Size: 1.4 KB (1398 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nginx:stable-trixie` - unknown; unknown

```console
$ docker pull nginx@sha256:3b5b3b637a59914ac426b61a10da1eea5e75e5554e5a64f15ebb8e52ad1a5df7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.9 MB (2894523 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e9424bce8bf71b0eee4e15676fc32d8e5157b35722c15076dccced7948e278b7`

```dockerfile
```

-	Layers:
	-	`sha256:ab9a6dd805f5c457cc0be90a0b42038221377362397b56549bd19bed3a5342f5`  
		Last Modified: Sat, 19 Dec 2026 02:31:07 GMT  
		Size: 2.9 MB (2860484 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:21c2495dc8e96c045d984efc2e3faf1d63fbb6d1ab4a33a1289627c161901c3e`  
		Last Modified: Sat, 19 Dec 2026 02:31:07 GMT  
		Size: 34.0 KB (34039 bytes)  
		MIME: application/vnd.in-toto+json

### `nginx:stable-trixie` - linux; arm64 variant v8

```console
$ docker pull nginx@sha256:61141230219b39ef567c349069cc06a6b0a0a4e6da8c09daf3cd69ebc24e77dc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **62.0 MB (61994037 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:35eb155548afde901d2f53a53b0f95da6faf78581b3aa6dc41c98709476c0317`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["nginx","-g","daemon off;"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:17:38 GMT
LABEL maintainer=NGINX Docker Maintainers <docker-maint@nginx.com>
# Sat, 19 Dec 2026 02:17:38 GMT
ENV NGINX_VERSION=1.30.9
# Sat, 19 Dec 2026 02:17:38 GMT
ENV NJS_VERSION=1.0.2
# Sat, 19 Dec 2026 02:17:38 GMT
ENV NJS_RELEASE=1~trixie
# Sat, 19 Dec 2026 02:17:38 GMT
ENV ACME_VERSION=0.4.2
# Sat, 19 Dec 2026 02:17:38 GMT
ENV PKG_RELEASE=1~trixie
# Sat, 19 Dec 2026 02:17:38 GMT
ENV DYNPKG_RELEASE=1~trixie
# Sat, 19 Dec 2026 02:17:38 GMT
RUN set -x     && groupadd --system --gid 101 nginx     && useradd --system --gid nginx --no-create-home --home /nonexistent --comment "nginx user" --shell /bin/false --uid 101 nginx     && apt-get update     && apt-get install --no-install-recommends --no-install-suggests -y gnupg1 ca-certificates     &&     NGINX_GPGKEYS="573BFD6B3D8FBC641079A6ABABF5BD827BD9BF62 8540A6F18833A80E9C1653A42FD21310B49F6B46 9E9BE90EACBCDE69FE9B204CBCDCD8A38D88A2B3";     NGINX_GPGKEY_PATH=/etc/apt/keyrings/nginx-archive-keyring.gpg;     export GNUPGHOME="$(mktemp -d)";     found='';     for NGINX_GPGKEY in $NGINX_GPGKEYS; do     for server in         hkp://keyserver.ubuntu.com:80         pgp.mit.edu     ; do         echo "Fetching GPG key $NGINX_GPGKEY from $server";         gpg1 --batch --keyserver "$server" --keyserver-options timeout=10 --recv-keys "$NGINX_GPGKEY" && found=yes && break;     done;     test -z "$found" && echo >&2 "error: failed to fetch GPG key $NGINX_GPGKEY" && exit 1;     done;     gpg1 --batch --export $NGINX_GPGKEYS > "$NGINX_GPGKEY_PATH" ;     rm -rf "$GNUPGHOME";     apt-get remove --purge --auto-remove -y gnupg1 && rm -rf /var/lib/apt/lists/*     && dpkgArch="$(dpkg --print-architecture)"     && nginxPackages="         nginx=${NGINX_VERSION}-${PKG_RELEASE}         nginx-module-xslt=${NGINX_VERSION}-${DYNPKG_RELEASE}         nginx-module-geoip=${NGINX_VERSION}-${DYNPKG_RELEASE}         nginx-module-image-filter=${NGINX_VERSION}-${DYNPKG_RELEASE}         nginx-module-njs=${NGINX_VERSION}+${NJS_VERSION}-${NJS_RELEASE}         nginx-module-acme=${NGINX_VERSION}+${ACME_VERSION}-${PKG_RELEASE}     "     && case "$dpkgArch" in         amd64|arm64)             echo "deb [signed-by=$NGINX_GPGKEY_PATH] https://nginx.org/packages/debian/ trixie nginx" >> /etc/apt/sources.list.d/nginx.list             && apt-get update             ;;         *)             tempDir="$(mktemp -d)"             && chmod 777 "$tempDir"                         && savedAptMark="$(apt-mark showmanual)"                         && apt-get update             && apt-get install --no-install-recommends --no-install-suggests -y                 cargo                 curl                 devscripts                 equivs                 git                 libxml2-utils                 lsb-release                 xsltproc             && (                 cd "$tempDir"                 && export CARGO_HOME="$tempDir/.cargo"                 && REVISION="${NGINX_VERSION}-${PKG_RELEASE}"                 && REVISION=${REVISION%~*}                 && curl -f -L -O https://github.com/nginx/pkg-oss/archive/${REVISION}.tar.gz                 && PKGOSSCHECKSUM="6f7cdf1c4f29b7a13fd3c0a75d74bd65431fb594256a21a04044145cd18e52d08d1a244fd8b3d7120b38c7a82145847ed9a0f9355af71962fe7f1d88a6658646 *${REVISION}.tar.gz"                 && if [ "$(openssl sha512 -r ${REVISION}.tar.gz)" = "$PKGOSSCHECKSUM" ]; then                     echo "pkg-oss tarball checksum verification succeeded!";                 else                     echo "pkg-oss tarball checksum verification failed!";                     exit 1;                 fi                 && tar xzvf ${REVISION}.tar.gz                 && cd pkg-oss-${REVISION}                 && cd debian                 && for target in base module-geoip module-image-filter module-njs module-xslt module-acme; do                     make rules-$target;                     mk-build-deps --install --tool="apt-get -o Debug::pkgProblemResolver=yes --no-install-recommends --yes"                         debuild-$target/nginx-$NGINX_VERSION/debian/control;                 done                 && make base module-geoip module-image-filter module-njs module-xslt module-acme             )                         && apt-mark showmanual | xargs apt-mark auto > /dev/null             && { [ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; }                         && ls -lAFh "$tempDir"             && ( cd "$tempDir" && dpkg-scanpackages . > Packages )             && grep '^Package: ' "$tempDir/Packages"             && echo "deb [ trusted=yes ] file://$tempDir ./" > /etc/apt/sources.list.d/temp.list             && apt-get -o Acquire::GzipIndexes=false update             ;;     esac         && apt-get install --no-install-recommends --no-install-suggests -y                         $nginxPackages                         gettext-base                         curl     && apt-get remove --purge --auto-remove -y && rm -rf /var/lib/apt/lists/* /etc/apt/sources.list.d/nginx.list         && if [ -n "$tempDir" ]; then         apt-get purge -y --auto-remove         && rm -rf "$tempDir" /etc/apt/sources.list.d/temp.list;     fi     && ln -sf /dev/stdout /var/log/nginx/access.log     && ln -sf /dev/stderr /var/log/nginx/error.log     && mkdir /docker-entrypoint.d # buildkit
# Sat, 19 Dec 2026 02:17:38 GMT
COPY docker-entrypoint.sh / # buildkit
# Sat, 19 Dec 2026 02:17:38 GMT
COPY 10-listen-on-ipv6-by-default.sh /docker-entrypoint.d # buildkit
# Sat, 19 Dec 2026 02:17:38 GMT
COPY 15-local-resolvers.envsh /docker-entrypoint.d # buildkit
# Sat, 19 Dec 2026 02:17:38 GMT
COPY 20-envsubst-on-templates.sh /docker-entrypoint.d # buildkit
# Sat, 19 Dec 2026 02:17:38 GMT
COPY 30-tune-worker-processes.sh /docker-entrypoint.d # buildkit
# Sat, 19 Dec 2026 02:17:38 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:17:38 GMT
EXPOSE map[80/tcp:{}]
# Sat, 19 Dec 2026 02:17:38 GMT
STOPSIGNAL SIGQUIT
# Sat, 19 Dec 2026 02:17:38 GMT
CMD ["nginx" "-g" "daemon off;"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa099f0ac723d3666088f3a428d80a9f4e79e1dfdfe4c965cb7c0bddc0dcd4d6`  
		Last Modified: Sat, 19 Dec 2026 02:18:20 GMT  
		Size: 31.7 MB (31705139 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8d940014bb488f47558ee3beb21d7da4cac136b7a60492ffa6710cca56280e21`  
		Last Modified: Sat, 19 Dec 2026 02:18:19 GMT  
		Size: 627.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84daf214f5709e3e28880ebc66142a0f26fe9281043118a0ad77bac40c5213d9`  
		Last Modified: Sat, 19 Dec 2026 02:18:19 GMT  
		Size: 964.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f9c46445aa7863d6cf90d099b1451380ae46da147d0f8f79d003f301c26f6bc6`  
		Last Modified: Sat, 19 Dec 2026 02:18:19 GMT  
		Size: 405.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:54232bb58bd66661e9b683f6671012dca2ad2e3fd46d661575885c1b0ed658aa`  
		Last Modified: Sat, 19 Dec 2026 02:18:20 GMT  
		Size: 1.2 KB (1212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fa975ac5b116f13204095f47fe081c82f185c54b73a00592f206f466ef3c35ce`  
		Last Modified: Sat, 19 Dec 2026 02:18:20 GMT  
		Size: 1.4 KB (1399 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nginx:stable-trixie` - unknown; unknown

```console
$ docker pull nginx@sha256:3625f426dc4153e17db1aacf2d726a94855ed00ac78f04df7fb292498ed1a1d4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.9 MB (2869704 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:891618ae310a360bef7b44b7e0e7b030abdd5bed951ef12d3c78ff269bb94342`

```dockerfile
```

-	Layers:
	-	`sha256:ad25ab2771cf470d469b5bece98fb09884ce40dae997435f52e633a9d600523f`  
		Last Modified: Sat, 19 Dec 2026 02:18:20 GMT  
		Size: 2.8 MB (2835633 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5c734344efa17bf23cad6764e5b5cd821f3280d11488297147193b5385c5cf69`  
		Last Modified: Sat, 19 Dec 2026 02:18:19 GMT  
		Size: 34.1 KB (34071 bytes)  
		MIME: application/vnd.in-toto+json

### `nginx:stable-trixie` - linux; 386

```console
$ docker pull nginx@sha256:7d47fa52471d86438e0a44969e62c9cfa256ba4234c333f8868139b5668d26df
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **64.2 MB (64215537 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d43c2c81dab86ebe0973255130fa4b51592d31a48ecdd7309245f2287eeed7e5`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["nginx","-g","daemon off;"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:22:22 GMT
LABEL maintainer=NGINX Docker Maintainers <docker-maint@nginx.com>
# Sat, 19 Dec 2026 02:22:22 GMT
ENV NGINX_VERSION=1.30.9
# Sat, 19 Dec 2026 02:22:22 GMT
ENV NJS_VERSION=1.0.2
# Sat, 19 Dec 2026 02:22:22 GMT
ENV NJS_RELEASE=1~trixie
# Sat, 19 Dec 2026 02:22:22 GMT
ENV ACME_VERSION=0.4.2
# Sat, 19 Dec 2026 02:22:22 GMT
ENV PKG_RELEASE=1~trixie
# Sat, 19 Dec 2026 02:22:22 GMT
ENV DYNPKG_RELEASE=1~trixie
# Sat, 19 Dec 2026 02:22:22 GMT
RUN set -x     && groupadd --system --gid 101 nginx     && useradd --system --gid nginx --no-create-home --home /nonexistent --comment "nginx user" --shell /bin/false --uid 101 nginx     && apt-get update     && apt-get install --no-install-recommends --no-install-suggests -y gnupg1 ca-certificates     &&     NGINX_GPGKEYS="573BFD6B3D8FBC641079A6ABABF5BD827BD9BF62 8540A6F18833A80E9C1653A42FD21310B49F6B46 9E9BE90EACBCDE69FE9B204CBCDCD8A38D88A2B3";     NGINX_GPGKEY_PATH=/etc/apt/keyrings/nginx-archive-keyring.gpg;     export GNUPGHOME="$(mktemp -d)";     found='';     for NGINX_GPGKEY in $NGINX_GPGKEYS; do     for server in         hkp://keyserver.ubuntu.com:80         pgp.mit.edu     ; do         echo "Fetching GPG key $NGINX_GPGKEY from $server";         gpg1 --batch --keyserver "$server" --keyserver-options timeout=10 --recv-keys "$NGINX_GPGKEY" && found=yes && break;     done;     test -z "$found" && echo >&2 "error: failed to fetch GPG key $NGINX_GPGKEY" && exit 1;     done;     gpg1 --batch --export $NGINX_GPGKEYS > "$NGINX_GPGKEY_PATH" ;     rm -rf "$GNUPGHOME";     apt-get remove --purge --auto-remove -y gnupg1 && rm -rf /var/lib/apt/lists/*     && dpkgArch="$(dpkg --print-architecture)"     && nginxPackages="         nginx=${NGINX_VERSION}-${PKG_RELEASE}         nginx-module-xslt=${NGINX_VERSION}-${DYNPKG_RELEASE}         nginx-module-geoip=${NGINX_VERSION}-${DYNPKG_RELEASE}         nginx-module-image-filter=${NGINX_VERSION}-${DYNPKG_RELEASE}         nginx-module-njs=${NGINX_VERSION}+${NJS_VERSION}-${NJS_RELEASE}         nginx-module-acme=${NGINX_VERSION}+${ACME_VERSION}-${PKG_RELEASE}     "     && case "$dpkgArch" in         amd64|arm64)             echo "deb [signed-by=$NGINX_GPGKEY_PATH] https://nginx.org/packages/debian/ trixie nginx" >> /etc/apt/sources.list.d/nginx.list             && apt-get update             ;;         *)             tempDir="$(mktemp -d)"             && chmod 777 "$tempDir"                         && savedAptMark="$(apt-mark showmanual)"                         && apt-get update             && apt-get install --no-install-recommends --no-install-suggests -y                 cargo                 curl                 devscripts                 equivs                 git                 libxml2-utils                 lsb-release                 xsltproc             && (                 cd "$tempDir"                 && export CARGO_HOME="$tempDir/.cargo"                 && REVISION="${NGINX_VERSION}-${PKG_RELEASE}"                 && REVISION=${REVISION%~*}                 && curl -f -L -O https://github.com/nginx/pkg-oss/archive/${REVISION}.tar.gz                 && PKGOSSCHECKSUM="6f7cdf1c4f29b7a13fd3c0a75d74bd65431fb594256a21a04044145cd18e52d08d1a244fd8b3d7120b38c7a82145847ed9a0f9355af71962fe7f1d88a6658646 *${REVISION}.tar.gz"                 && if [ "$(openssl sha512 -r ${REVISION}.tar.gz)" = "$PKGOSSCHECKSUM" ]; then                     echo "pkg-oss tarball checksum verification succeeded!";                 else                     echo "pkg-oss tarball checksum verification failed!";                     exit 1;                 fi                 && tar xzvf ${REVISION}.tar.gz                 && cd pkg-oss-${REVISION}                 && cd debian                 && for target in base module-geoip module-image-filter module-njs module-xslt module-acme; do                     make rules-$target;                     mk-build-deps --install --tool="apt-get -o Debug::pkgProblemResolver=yes --no-install-recommends --yes"                         debuild-$target/nginx-$NGINX_VERSION/debian/control;                 done                 && make base module-geoip module-image-filter module-njs module-xslt module-acme             )                         && apt-mark showmanual | xargs apt-mark auto > /dev/null             && { [ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; }                         && ls -lAFh "$tempDir"             && ( cd "$tempDir" && dpkg-scanpackages . > Packages )             && grep '^Package: ' "$tempDir/Packages"             && echo "deb [ trusted=yes ] file://$tempDir ./" > /etc/apt/sources.list.d/temp.list             && apt-get -o Acquire::GzipIndexes=false update             ;;     esac         && apt-get install --no-install-recommends --no-install-suggests -y                         $nginxPackages                         gettext-base                         curl     && apt-get remove --purge --auto-remove -y && rm -rf /var/lib/apt/lists/* /etc/apt/sources.list.d/nginx.list         && if [ -n "$tempDir" ]; then         apt-get purge -y --auto-remove         && rm -rf "$tempDir" /etc/apt/sources.list.d/temp.list;     fi     && ln -sf /dev/stdout /var/log/nginx/access.log     && ln -sf /dev/stderr /var/log/nginx/error.log     && mkdir /docker-entrypoint.d # buildkit
# Sat, 19 Dec 2026 02:22:22 GMT
COPY docker-entrypoint.sh / # buildkit
# Sat, 19 Dec 2026 02:22:22 GMT
COPY 10-listen-on-ipv6-by-default.sh /docker-entrypoint.d # buildkit
# Sat, 19 Dec 2026 02:22:22 GMT
COPY 15-local-resolvers.envsh /docker-entrypoint.d # buildkit
# Sat, 19 Dec 2026 02:22:22 GMT
COPY 20-envsubst-on-templates.sh /docker-entrypoint.d # buildkit
# Sat, 19 Dec 2026 02:22:22 GMT
COPY 30-tune-worker-processes.sh /docker-entrypoint.d # buildkit
# Sat, 19 Dec 2026 02:22:22 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:22:22 GMT
EXPOSE map[80/tcp:{}]
# Sat, 19 Dec 2026 02:22:22 GMT
STOPSIGNAL SIGQUIT
# Sat, 19 Dec 2026 02:22:22 GMT
CMD ["nginx" "-g" "daemon off;"]
```

-	Layers:
	-	`sha256:fa3b425bceec8c30f26c22d8a5db7c56ee56338a3482a586601cac5c53df26c6`  
		Last Modified: Sat, 19 Dec 2026 01:16:48 GMT  
		Size: 31.4 MB (31445065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e9e5e2a68983043b1d5facd3302c07d175b4b8ef9bb9423e067996236b286545`  
		Last Modified: Sat, 19 Dec 2026 02:22:55 GMT  
		Size: 32.8 MB (32765862 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f76de71f4ca6963327df58e5cf85f3072a529b703ddf54ead0ed689c7b8983c`  
		Last Modified: Sat, 19 Dec 2026 02:22:54 GMT  
		Size: 627.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ae8d11025475f1c61cd4bc51723a9d04e5af4e186d6773d860111bb2d4129188`  
		Last Modified: Sat, 19 Dec 2026 02:22:54 GMT  
		Size: 966.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0528e24acb954cc88287e6935bb31adbee653d7b6e34c759777fdf9d1f2b9a87`  
		Last Modified: Sat, 19 Dec 2026 02:22:55 GMT  
		Size: 406.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d92a60b1545d40290e1380c34a57876b90d5e7640bad85686de5a1456dd71148`  
		Last Modified: Sat, 19 Dec 2026 02:22:55 GMT  
		Size: 1.2 KB (1212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:875656ac466de5db80d63baa168d4baed1a1c0ae5aac1c55b3872d96646cffb8`  
		Last Modified: Sat, 19 Dec 2026 02:22:56 GMT  
		Size: 1.4 KB (1399 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nginx:stable-trixie` - unknown; unknown

```console
$ docker pull nginx@sha256:7d9258d5ff5a5c233e29e21c4c96d9cb5d91320bb7c42389db28f01c0ae82df4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.9 MB (2889235 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d4341fb31967b85a37bc9b35b746ea74276309710898c8f6e9f41b7ff2302b5c`

```dockerfile
```

-	Layers:
	-	`sha256:29331ba1fbb5d4f37332244fcc1b2a9162c092e8094c67b1355162e72bc8569b`  
		Last Modified: Sat, 19 Dec 2026 02:22:55 GMT  
		Size: 2.9 MB (2855335 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5d4f45c092ecfe93c3460762a28520ed46e5011908247ada670e73a8f3143e4b`  
		Last Modified: Sat, 19 Dec 2026 02:22:54 GMT  
		Size: 33.9 KB (33900 bytes)  
		MIME: application/vnd.in-toto+json

### `nginx:stable-trixie` - linux; ppc64le

```console
$ docker pull nginx@sha256:f5d107d7d696a6bc499b9efbec441af9c6e3fccd52f3b426faaa257a32620747
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **67.9 MB (67931726 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8fd442a0245c81278eb5418df5d98a12d3293937e19346bd6682ae0e7b1b431b`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["nginx","-g","daemon off;"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:43:51 GMT
LABEL maintainer=NGINX Docker Maintainers <docker-maint@nginx.com>
# Sat, 19 Dec 2026 02:43:51 GMT
ENV NGINX_VERSION=1.30.9
# Sat, 19 Dec 2026 02:43:51 GMT
ENV NJS_VERSION=1.0.2
# Sat, 19 Dec 2026 02:43:51 GMT
ENV NJS_RELEASE=1~trixie
# Sat, 19 Dec 2026 02:43:51 GMT
ENV ACME_VERSION=0.4.2
# Sat, 19 Dec 2026 02:43:51 GMT
ENV PKG_RELEASE=1~trixie
# Sat, 19 Dec 2026 02:43:51 GMT
ENV DYNPKG_RELEASE=1~trixie
# Sat, 19 Dec 2026 02:43:51 GMT
RUN set -x     && groupadd --system --gid 101 nginx     && useradd --system --gid nginx --no-create-home --home /nonexistent --comment "nginx user" --shell /bin/false --uid 101 nginx     && apt-get update     && apt-get install --no-install-recommends --no-install-suggests -y gnupg1 ca-certificates     &&     NGINX_GPGKEYS="573BFD6B3D8FBC641079A6ABABF5BD827BD9BF62 8540A6F18833A80E9C1653A42FD21310B49F6B46 9E9BE90EACBCDE69FE9B204CBCDCD8A38D88A2B3";     NGINX_GPGKEY_PATH=/etc/apt/keyrings/nginx-archive-keyring.gpg;     export GNUPGHOME="$(mktemp -d)";     found='';     for NGINX_GPGKEY in $NGINX_GPGKEYS; do     for server in         hkp://keyserver.ubuntu.com:80         pgp.mit.edu     ; do         echo "Fetching GPG key $NGINX_GPGKEY from $server";         gpg1 --batch --keyserver "$server" --keyserver-options timeout=10 --recv-keys "$NGINX_GPGKEY" && found=yes && break;     done;     test -z "$found" && echo >&2 "error: failed to fetch GPG key $NGINX_GPGKEY" && exit 1;     done;     gpg1 --batch --export $NGINX_GPGKEYS > "$NGINX_GPGKEY_PATH" ;     rm -rf "$GNUPGHOME";     apt-get remove --purge --auto-remove -y gnupg1 && rm -rf /var/lib/apt/lists/*     && dpkgArch="$(dpkg --print-architecture)"     && nginxPackages="         nginx=${NGINX_VERSION}-${PKG_RELEASE}         nginx-module-xslt=${NGINX_VERSION}-${DYNPKG_RELEASE}         nginx-module-geoip=${NGINX_VERSION}-${DYNPKG_RELEASE}         nginx-module-image-filter=${NGINX_VERSION}-${DYNPKG_RELEASE}         nginx-module-njs=${NGINX_VERSION}+${NJS_VERSION}-${NJS_RELEASE}         nginx-module-acme=${NGINX_VERSION}+${ACME_VERSION}-${PKG_RELEASE}     "     && case "$dpkgArch" in         amd64|arm64)             echo "deb [signed-by=$NGINX_GPGKEY_PATH] https://nginx.org/packages/debian/ trixie nginx" >> /etc/apt/sources.list.d/nginx.list             && apt-get update             ;;         *)             tempDir="$(mktemp -d)"             && chmod 777 "$tempDir"                         && savedAptMark="$(apt-mark showmanual)"                         && apt-get update             && apt-get install --no-install-recommends --no-install-suggests -y                 cargo                 curl                 devscripts                 equivs                 git                 libxml2-utils                 lsb-release                 xsltproc             && (                 cd "$tempDir"                 && export CARGO_HOME="$tempDir/.cargo"                 && REVISION="${NGINX_VERSION}-${PKG_RELEASE}"                 && REVISION=${REVISION%~*}                 && curl -f -L -O https://github.com/nginx/pkg-oss/archive/${REVISION}.tar.gz                 && PKGOSSCHECKSUM="6f7cdf1c4f29b7a13fd3c0a75d74bd65431fb594256a21a04044145cd18e52d08d1a244fd8b3d7120b38c7a82145847ed9a0f9355af71962fe7f1d88a6658646 *${REVISION}.tar.gz"                 && if [ "$(openssl sha512 -r ${REVISION}.tar.gz)" = "$PKGOSSCHECKSUM" ]; then                     echo "pkg-oss tarball checksum verification succeeded!";                 else                     echo "pkg-oss tarball checksum verification failed!";                     exit 1;                 fi                 && tar xzvf ${REVISION}.tar.gz                 && cd pkg-oss-${REVISION}                 && cd debian                 && for target in base module-geoip module-image-filter module-njs module-xslt module-acme; do                     make rules-$target;                     mk-build-deps --install --tool="apt-get -o Debug::pkgProblemResolver=yes --no-install-recommends --yes"                         debuild-$target/nginx-$NGINX_VERSION/debian/control;                 done                 && make base module-geoip module-image-filter module-njs module-xslt module-acme             )                         && apt-mark showmanual | xargs apt-mark auto > /dev/null             && { [ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; }                         && ls -lAFh "$tempDir"             && ( cd "$tempDir" && dpkg-scanpackages . > Packages )             && grep '^Package: ' "$tempDir/Packages"             && echo "deb [ trusted=yes ] file://$tempDir ./" > /etc/apt/sources.list.d/temp.list             && apt-get -o Acquire::GzipIndexes=false update             ;;     esac         && apt-get install --no-install-recommends --no-install-suggests -y                         $nginxPackages                         gettext-base                         curl     && apt-get remove --purge --auto-remove -y && rm -rf /var/lib/apt/lists/* /etc/apt/sources.list.d/nginx.list         && if [ -n "$tempDir" ]; then         apt-get purge -y --auto-remove         && rm -rf "$tempDir" /etc/apt/sources.list.d/temp.list;     fi     && ln -sf /dev/stdout /var/log/nginx/access.log     && ln -sf /dev/stderr /var/log/nginx/error.log     && mkdir /docker-entrypoint.d # buildkit
# Sat, 19 Dec 2026 02:43:52 GMT
COPY docker-entrypoint.sh / # buildkit
# Sat, 19 Dec 2026 02:43:52 GMT
COPY 10-listen-on-ipv6-by-default.sh /docker-entrypoint.d # buildkit
# Sat, 19 Dec 2026 02:43:52 GMT
COPY 15-local-resolvers.envsh /docker-entrypoint.d # buildkit
# Sat, 19 Dec 2026 02:43:53 GMT
COPY 20-envsubst-on-templates.sh /docker-entrypoint.d # buildkit
# Sat, 19 Dec 2026 02:43:53 GMT
COPY 30-tune-worker-processes.sh /docker-entrypoint.d # buildkit
# Sat, 19 Dec 2026 02:43:53 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:43:53 GMT
EXPOSE map[80/tcp:{}]
# Sat, 19 Dec 2026 02:43:53 GMT
STOPSIGNAL SIGQUIT
# Sat, 19 Dec 2026 02:43:53 GMT
CMD ["nginx" "-g" "daemon off;"]
```

-	Layers:
	-	`sha256:a00ffc9f1441bd3e97b65fb4fe3c14a6963af981adf5b5b920791a131eb2384a`  
		Last Modified: Sat, 19 Dec 2026 01:18:24 GMT  
		Size: 33.7 MB (33738339 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f0a132896702ef31e9553b49112b49300be321dbdcfee9d2e4f95c070fd8769`  
		Last Modified: Sat, 19 Dec 2026 02:44:49 GMT  
		Size: 34.2 MB (34188776 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a10a4dcc2120662a6e7da17057c41afaddb3020d54ad6658c98303ede30200c`  
		Last Modified: Sat, 19 Dec 2026 02:44:48 GMT  
		Size: 628.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a44f37554b3a86356eaa9c67b98658bf4b5f1e157f311c3503218ca15adef43a`  
		Last Modified: Sat, 19 Dec 2026 02:44:48 GMT  
		Size: 966.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d00fce7d119075a0c360bc632e3618e4c4dc1dbd95ce13ffeb0af9b104d92a7`  
		Last Modified: Sat, 19 Dec 2026 02:44:48 GMT  
		Size: 405.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3030ce90ef83de6ce550cddfc31d94c563e38ad767a87e2a8b39b90671bffddb`  
		Last Modified: Sat, 19 Dec 2026 02:44:49 GMT  
		Size: 1.2 KB (1213 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:daaacf0e35048463b27e2a3ac6203c4e12389174d530f1d30b0e1bcb8d33c28f`  
		Last Modified: Sat, 19 Dec 2026 02:44:49 GMT  
		Size: 1.4 KB (1399 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nginx:stable-trixie` - unknown; unknown

```console
$ docker pull nginx@sha256:daa5fb9f59258c5b9bff6262ce04272a53302454d3fd15edd21ea8f313dccc81
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.9 MB (2897439 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b9c7733ff2a96e4463455e18b442a6f2752387f0e32460a05e173958a902f906`

```dockerfile
```

-	Layers:
	-	`sha256:78f98b59374dd7a995ae0c07fb0bd12c398d49afbf3bf509f1425c8a4d310801`  
		Last Modified: Sat, 19 Dec 2026 02:44:48 GMT  
		Size: 2.9 MB (2863441 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:448ee9db6497e3a1237d391d4d073266c7240cb1ce6b593948d38d128cc27fec`  
		Last Modified: Sat, 19 Dec 2026 02:44:48 GMT  
		Size: 34.0 KB (33998 bytes)  
		MIME: application/vnd.in-toto+json

### `nginx:stable-trixie` - linux; riscv64

```console
$ docker pull nginx@sha256:2cf339d2e298d012d55d711ee830e23c07e5ddb9e9c8c0c4f5e7eea025da16f0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **58.4 MB (58377358 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:646c948123ac68e03e4805712ebc18a8d82909cf219a8a02907d7ee53086072c`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["nginx","-g","daemon off;"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1797552000'
# Mon, 21 Dec 2026 17:53:41 GMT
LABEL maintainer=NGINX Docker Maintainers <docker-maint@nginx.com>
# Mon, 21 Dec 2026 17:53:41 GMT
ENV NGINX_VERSION=1.30.9
# Mon, 21 Dec 2026 17:53:41 GMT
ENV NJS_VERSION=1.0.2
# Mon, 21 Dec 2026 17:53:41 GMT
ENV NJS_RELEASE=1~trixie
# Mon, 21 Dec 2026 17:53:41 GMT
ENV ACME_VERSION=0.4.2
# Mon, 21 Dec 2026 17:53:41 GMT
ENV PKG_RELEASE=1~trixie
# Mon, 21 Dec 2026 17:53:41 GMT
ENV DYNPKG_RELEASE=1~trixie
# Mon, 21 Dec 2026 17:53:41 GMT
RUN set -x     && groupadd --system --gid 101 nginx     && useradd --system --gid nginx --no-create-home --home /nonexistent --comment "nginx user" --shell /bin/false --uid 101 nginx     && apt-get update     && apt-get install --no-install-recommends --no-install-suggests -y gnupg1 ca-certificates     &&     NGINX_GPGKEYS="573BFD6B3D8FBC641079A6ABABF5BD827BD9BF62 8540A6F18833A80E9C1653A42FD21310B49F6B46 9E9BE90EACBCDE69FE9B204CBCDCD8A38D88A2B3";     NGINX_GPGKEY_PATH=/etc/apt/keyrings/nginx-archive-keyring.gpg;     export GNUPGHOME="$(mktemp -d)";     found='';     for NGINX_GPGKEY in $NGINX_GPGKEYS; do     for server in         hkp://keyserver.ubuntu.com:80         pgp.mit.edu     ; do         echo "Fetching GPG key $NGINX_GPGKEY from $server";         gpg1 --batch --keyserver "$server" --keyserver-options timeout=10 --recv-keys "$NGINX_GPGKEY" && found=yes && break;     done;     test -z "$found" && echo >&2 "error: failed to fetch GPG key $NGINX_GPGKEY" && exit 1;     done;     gpg1 --batch --export $NGINX_GPGKEYS > "$NGINX_GPGKEY_PATH" ;     rm -rf "$GNUPGHOME";     apt-get remove --purge --auto-remove -y gnupg1 && rm -rf /var/lib/apt/lists/*     && dpkgArch="$(dpkg --print-architecture)"     && nginxPackages="         nginx=${NGINX_VERSION}-${PKG_RELEASE}         nginx-module-xslt=${NGINX_VERSION}-${DYNPKG_RELEASE}         nginx-module-geoip=${NGINX_VERSION}-${DYNPKG_RELEASE}         nginx-module-image-filter=${NGINX_VERSION}-${DYNPKG_RELEASE}         nginx-module-njs=${NGINX_VERSION}+${NJS_VERSION}-${NJS_RELEASE}         nginx-module-acme=${NGINX_VERSION}+${ACME_VERSION}-${PKG_RELEASE}     "     && case "$dpkgArch" in         amd64|arm64)             echo "deb [signed-by=$NGINX_GPGKEY_PATH] https://nginx.org/packages/debian/ trixie nginx" >> /etc/apt/sources.list.d/nginx.list             && apt-get update             ;;         *)             tempDir="$(mktemp -d)"             && chmod 777 "$tempDir"                         && savedAptMark="$(apt-mark showmanual)"                         && apt-get update             && apt-get install --no-install-recommends --no-install-suggests -y                 cargo                 curl                 devscripts                 equivs                 git                 libxml2-utils                 lsb-release                 xsltproc             && (                 cd "$tempDir"                 && export CARGO_HOME="$tempDir/.cargo"                 && REVISION="${NGINX_VERSION}-${PKG_RELEASE}"                 && REVISION=${REVISION%~*}                 && curl -f -L -O https://github.com/nginx/pkg-oss/archive/${REVISION}.tar.gz                 && PKGOSSCHECKSUM="6f7cdf1c4f29b7a13fd3c0a75d74bd65431fb594256a21a04044145cd18e52d08d1a244fd8b3d7120b38c7a82145847ed9a0f9355af71962fe7f1d88a6658646 *${REVISION}.tar.gz"                 && if [ "$(openssl sha512 -r ${REVISION}.tar.gz)" = "$PKGOSSCHECKSUM" ]; then                     echo "pkg-oss tarball checksum verification succeeded!";                 else                     echo "pkg-oss tarball checksum verification failed!";                     exit 1;                 fi                 && tar xzvf ${REVISION}.tar.gz                 && cd pkg-oss-${REVISION}                 && cd debian                 && for target in base module-geoip module-image-filter module-njs module-xslt module-acme; do                     make rules-$target;                     mk-build-deps --install --tool="apt-get -o Debug::pkgProblemResolver=yes --no-install-recommends --yes"                         debuild-$target/nginx-$NGINX_VERSION/debian/control;                 done                 && make base module-geoip module-image-filter module-njs module-xslt module-acme             )                         && apt-mark showmanual | xargs apt-mark auto > /dev/null             && { [ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; }                         && ls -lAFh "$tempDir"             && ( cd "$tempDir" && dpkg-scanpackages . > Packages )             && grep '^Package: ' "$tempDir/Packages"             && echo "deb [ trusted=yes ] file://$tempDir ./" > /etc/apt/sources.list.d/temp.list             && apt-get -o Acquire::GzipIndexes=false update             ;;     esac         && apt-get install --no-install-recommends --no-install-suggests -y                         $nginxPackages                         gettext-base                         curl     && apt-get remove --purge --auto-remove -y && rm -rf /var/lib/apt/lists/* /etc/apt/sources.list.d/nginx.list         && if [ -n "$tempDir" ]; then         apt-get purge -y --auto-remove         && rm -rf "$tempDir" /etc/apt/sources.list.d/temp.list;     fi     && ln -sf /dev/stdout /var/log/nginx/access.log     && ln -sf /dev/stderr /var/log/nginx/error.log     && mkdir /docker-entrypoint.d # buildkit
# Mon, 21 Dec 2026 17:53:42 GMT
COPY docker-entrypoint.sh / # buildkit
# Mon, 21 Dec 2026 17:53:42 GMT
COPY 10-listen-on-ipv6-by-default.sh /docker-entrypoint.d # buildkit
# Mon, 21 Dec 2026 17:53:42 GMT
COPY 15-local-resolvers.envsh /docker-entrypoint.d # buildkit
# Mon, 21 Dec 2026 17:53:42 GMT
COPY 20-envsubst-on-templates.sh /docker-entrypoint.d # buildkit
# Mon, 21 Dec 2026 17:53:43 GMT
COPY 30-tune-worker-processes.sh /docker-entrypoint.d # buildkit
# Mon, 21 Dec 2026 17:53:43 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Mon, 21 Dec 2026 17:53:43 GMT
EXPOSE map[80/tcp:{}]
# Mon, 21 Dec 2026 17:53:43 GMT
STOPSIGNAL SIGQUIT
# Mon, 21 Dec 2026 17:53:43 GMT
CMD ["nginx" "-g" "daemon off;"]
```

-	Layers:
	-	`sha256:362dad510b7f6181c39890e4ed5b0d8bd028eb7bcd74c82a1c9cbf8aa5d964e7`  
		Last Modified: Sun, 20 Dec 2026 19:07:14 GMT  
		Size: 28.4 MB (28421088 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a032179fafa624bc85deaef8d822bd627999bb91e9bbb1999a63e0e06ef7b17c`  
		Last Modified: Mon, 21 Dec 2026 17:59:49 GMT  
		Size: 30.0 MB (29951652 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4311f7538ee3d13d7e39c34518c2573e670547ab3a2e368b00ca09ed995c2c2a`  
		Last Modified: Mon, 21 Dec 2026 17:59:44 GMT  
		Size: 628.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e75dad597e5902fbf419cffa8147c7147c02bd6990a953a3d8b19f7846159005`  
		Last Modified: Mon, 21 Dec 2026 17:59:44 GMT  
		Size: 968.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6cb4373369eb773f2584ed3555cebfa2c50a85f5c174f949b5f75d0f5c426f8e`  
		Last Modified: Mon, 21 Dec 2026 17:59:44 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e153fa5d034b76da27cf38a683dadbfcd06dfc0b2cbd305bd3968ed786c22b3`  
		Last Modified: Mon, 21 Dec 2026 17:59:46 GMT  
		Size: 1.2 KB (1214 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c5b7f3b67c587ac2ea36ee4d3191da2fbb4697a300a577dfb9a21b706b13e38f`  
		Last Modified: Mon, 21 Dec 2026 17:59:46 GMT  
		Size: 1.4 KB (1401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nginx:stable-trixie` - unknown; unknown

```console
$ docker pull nginx@sha256:8d508359db9bd6eba62d3b96f054ec869628c3ee908de57d672f4f6b156b6711
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.9 MB (2887483 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:385bd2ed2cf6f9c9ca1998bd2e0057e9f827d7dd54db955989d42c8d868440d4`

```dockerfile
```

-	Layers:
	-	`sha256:68cdc5b41d03c7bfdeaf984d2c3e50bdc044122406cd1ff4fcee74f8bc7a2885`  
		Last Modified: Mon, 21 Dec 2026 17:59:45 GMT  
		Size: 2.9 MB (2853485 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4758c1928273bf288711d0f4e047167aea93030808e98513b85cecc48628d34e`  
		Last Modified: Mon, 21 Dec 2026 17:59:44 GMT  
		Size: 34.0 KB (33998 bytes)  
		MIME: application/vnd.in-toto+json

### `nginx:stable-trixie` - linux; s390x

```console
$ docker pull nginx@sha256:97333fd01ac7d1ef9bff7bec97b1fc0269516c373c402b63e1b18d1a35ac872c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **61.3 MB (61340675 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1d34ecbacd7789932868416fd76ea69942274c8104fc22a3dd54845011ec3c6f`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["nginx","-g","daemon off;"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:27:33 GMT
LABEL maintainer=NGINX Docker Maintainers <docker-maint@nginx.com>
# Sat, 19 Dec 2026 02:27:33 GMT
ENV NGINX_VERSION=1.30.9
# Sat, 19 Dec 2026 02:27:33 GMT
ENV NJS_VERSION=1.0.2
# Sat, 19 Dec 2026 02:27:33 GMT
ENV NJS_RELEASE=1~trixie
# Sat, 19 Dec 2026 02:27:33 GMT
ENV ACME_VERSION=0.4.2
# Sat, 19 Dec 2026 02:27:33 GMT
ENV PKG_RELEASE=1~trixie
# Sat, 19 Dec 2026 02:27:33 GMT
ENV DYNPKG_RELEASE=1~trixie
# Sat, 19 Dec 2026 02:27:33 GMT
RUN set -x     && groupadd --system --gid 101 nginx     && useradd --system --gid nginx --no-create-home --home /nonexistent --comment "nginx user" --shell /bin/false --uid 101 nginx     && apt-get update     && apt-get install --no-install-recommends --no-install-suggests -y gnupg1 ca-certificates     &&     NGINX_GPGKEYS="573BFD6B3D8FBC641079A6ABABF5BD827BD9BF62 8540A6F18833A80E9C1653A42FD21310B49F6B46 9E9BE90EACBCDE69FE9B204CBCDCD8A38D88A2B3";     NGINX_GPGKEY_PATH=/etc/apt/keyrings/nginx-archive-keyring.gpg;     export GNUPGHOME="$(mktemp -d)";     found='';     for NGINX_GPGKEY in $NGINX_GPGKEYS; do     for server in         hkp://keyserver.ubuntu.com:80         pgp.mit.edu     ; do         echo "Fetching GPG key $NGINX_GPGKEY from $server";         gpg1 --batch --keyserver "$server" --keyserver-options timeout=10 --recv-keys "$NGINX_GPGKEY" && found=yes && break;     done;     test -z "$found" && echo >&2 "error: failed to fetch GPG key $NGINX_GPGKEY" && exit 1;     done;     gpg1 --batch --export $NGINX_GPGKEYS > "$NGINX_GPGKEY_PATH" ;     rm -rf "$GNUPGHOME";     apt-get remove --purge --auto-remove -y gnupg1 && rm -rf /var/lib/apt/lists/*     && dpkgArch="$(dpkg --print-architecture)"     && nginxPackages="         nginx=${NGINX_VERSION}-${PKG_RELEASE}         nginx-module-xslt=${NGINX_VERSION}-${DYNPKG_RELEASE}         nginx-module-geoip=${NGINX_VERSION}-${DYNPKG_RELEASE}         nginx-module-image-filter=${NGINX_VERSION}-${DYNPKG_RELEASE}         nginx-module-njs=${NGINX_VERSION}+${NJS_VERSION}-${NJS_RELEASE}         nginx-module-acme=${NGINX_VERSION}+${ACME_VERSION}-${PKG_RELEASE}     "     && case "$dpkgArch" in         amd64|arm64)             echo "deb [signed-by=$NGINX_GPGKEY_PATH] https://nginx.org/packages/debian/ trixie nginx" >> /etc/apt/sources.list.d/nginx.list             && apt-get update             ;;         *)             tempDir="$(mktemp -d)"             && chmod 777 "$tempDir"                         && savedAptMark="$(apt-mark showmanual)"                         && apt-get update             && apt-get install --no-install-recommends --no-install-suggests -y                 cargo                 curl                 devscripts                 equivs                 git                 libxml2-utils                 lsb-release                 xsltproc             && (                 cd "$tempDir"                 && export CARGO_HOME="$tempDir/.cargo"                 && REVISION="${NGINX_VERSION}-${PKG_RELEASE}"                 && REVISION=${REVISION%~*}                 && curl -f -L -O https://github.com/nginx/pkg-oss/archive/${REVISION}.tar.gz                 && PKGOSSCHECKSUM="6f7cdf1c4f29b7a13fd3c0a75d74bd65431fb594256a21a04044145cd18e52d08d1a244fd8b3d7120b38c7a82145847ed9a0f9355af71962fe7f1d88a6658646 *${REVISION}.tar.gz"                 && if [ "$(openssl sha512 -r ${REVISION}.tar.gz)" = "$PKGOSSCHECKSUM" ]; then                     echo "pkg-oss tarball checksum verification succeeded!";                 else                     echo "pkg-oss tarball checksum verification failed!";                     exit 1;                 fi                 && tar xzvf ${REVISION}.tar.gz                 && cd pkg-oss-${REVISION}                 && cd debian                 && for target in base module-geoip module-image-filter module-njs module-xslt module-acme; do                     make rules-$target;                     mk-build-deps --install --tool="apt-get -o Debug::pkgProblemResolver=yes --no-install-recommends --yes"                         debuild-$target/nginx-$NGINX_VERSION/debian/control;                 done                 && make base module-geoip module-image-filter module-njs module-xslt module-acme             )                         && apt-mark showmanual | xargs apt-mark auto > /dev/null             && { [ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; }                         && ls -lAFh "$tempDir"             && ( cd "$tempDir" && dpkg-scanpackages . > Packages )             && grep '^Package: ' "$tempDir/Packages"             && echo "deb [ trusted=yes ] file://$tempDir ./" > /etc/apt/sources.list.d/temp.list             && apt-get -o Acquire::GzipIndexes=false update             ;;     esac         && apt-get install --no-install-recommends --no-install-suggests -y                         $nginxPackages                         gettext-base                         curl     && apt-get remove --purge --auto-remove -y && rm -rf /var/lib/apt/lists/* /etc/apt/sources.list.d/nginx.list         && if [ -n "$tempDir" ]; then         apt-get purge -y --auto-remove         && rm -rf "$tempDir" /etc/apt/sources.list.d/temp.list;     fi     && ln -sf /dev/stdout /var/log/nginx/access.log     && ln -sf /dev/stderr /var/log/nginx/error.log     && mkdir /docker-entrypoint.d # buildkit
# Sat, 19 Dec 2026 02:27:33 GMT
COPY docker-entrypoint.sh / # buildkit
# Sat, 19 Dec 2026 02:27:33 GMT
COPY 10-listen-on-ipv6-by-default.sh /docker-entrypoint.d # buildkit
# Sat, 19 Dec 2026 02:27:33 GMT
COPY 15-local-resolvers.envsh /docker-entrypoint.d # buildkit
# Sat, 19 Dec 2026 02:27:33 GMT
COPY 20-envsubst-on-templates.sh /docker-entrypoint.d # buildkit
# Sat, 19 Dec 2026 02:27:33 GMT
COPY 30-tune-worker-processes.sh /docker-entrypoint.d # buildkit
# Sat, 19 Dec 2026 02:27:33 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:27:33 GMT
EXPOSE map[80/tcp:{}]
# Sat, 19 Dec 2026 02:27:33 GMT
STOPSIGNAL SIGQUIT
# Sat, 19 Dec 2026 02:27:33 GMT
CMD ["nginx" "-g" "daemon off;"]
```

-	Layers:
	-	`sha256:f125d8b13baf3a55a16153639c3289f9c3c054b56d62c9ffad887c39f55b6ce5`  
		Last Modified: Sat, 19 Dec 2026 01:16:26 GMT  
		Size: 30.0 MB (29994235 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9844e078f624895076312ae08afcdc97af2e840e36f621a01f4755396e44dd4c`  
		Last Modified: Sat, 19 Dec 2026 02:28:37 GMT  
		Size: 31.3 MB (31341828 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72e6baccaae73adfa4f521f8b7c366ad55822be4d1792ade0e01728e9b167069`  
		Last Modified: Sat, 19 Dec 2026 02:28:35 GMT  
		Size: 628.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee48614c412cf021d8af4f019dd4b5f913373b82aca7da3e909534adaae2dd9a`  
		Last Modified: Sat, 19 Dec 2026 02:28:35 GMT  
		Size: 966.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bed448072d9c1a9e72885c271a9678f4cb1c7a0ec151ede447a93b9cf571c02f`  
		Last Modified: Sat, 19 Dec 2026 02:28:35 GMT  
		Size: 406.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b2875ce0416ce8aade781292703be435c362549d59cf3f2181deff863fdac77f`  
		Last Modified: Sat, 19 Dec 2026 02:28:36 GMT  
		Size: 1.2 KB (1213 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8cfd453708f6a95d6093d4d5de244839695347fd618dde74eab6bd7d8b4055c4`  
		Last Modified: Sat, 19 Dec 2026 02:28:36 GMT  
		Size: 1.4 KB (1399 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nginx:stable-trixie` - unknown; unknown

```console
$ docker pull nginx@sha256:6daf9e0a34367acb6e5caccec6ed0c9da048618095e9862278080e99aef57629
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.8 MB (2803639 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f8d6ae1d77e938ef01ab11a4bd2052153b7fa4a1b3ffe04e76024b9b454700f8`

```dockerfile
```

-	Layers:
	-	`sha256:66929d7abb16d2e27c2d44dfc046c596bec2376356a953e089b08834dcc96723`  
		Last Modified: Sat, 19 Dec 2026 02:28:35 GMT  
		Size: 2.8 MB (2769696 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:51d77346621420e6e85578400d286c302e692a514eed472a89a782049c17e084`  
		Last Modified: Sat, 19 Dec 2026 02:28:35 GMT  
		Size: 33.9 KB (33943 bytes)  
		MIME: application/vnd.in-toto+json
