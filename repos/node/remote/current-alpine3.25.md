## `node:current-alpine3.25`

```console
$ docker pull node@sha256:454d0b047f8c94058fee4e5c4c05c6ff84eb61989321c334cbb6f343f295a9eb
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `node:current-alpine3.25` - linux; amd64

```console
$ docker pull node@sha256:25872ce423ce85ce4998f8add762111cafba01acd22447fb776e30ec0b11938b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **63.0 MB (63016158 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2721414640c9d61d85abcd662078e920b66274c07b1922322eca0691eab64b0c`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node"]`

```dockerfile
# Fri, 04 Dec 2026 01:25:37 GMT
ADD alpine-minirootfs-3.25.0-x86_64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:25:37 GMT
CMD ["/bin/sh"]
# Fri, 04 Dec 2026 17:43:30 GMT
ENV NODE_VERSION=26.14.0
# Fri, 04 Dec 2026 17:43:30 GMT
RUN addgroup -g 1000 node     && adduser -u 1000 -G node -s /bin/sh -D node     && apk add --no-cache         libatomic         libstdc++     && apk add --no-cache --virtual .build-deps         gnupg         curl     && ARCH= OPENSSL_ARCH='linux*' && alpineArch="$(apk --print-arch)"       && case "${alpineArch##*-}" in         x86_64) ARCH='x64' OPENSSL_ARCH=linux-x86_64;;         aarch64) OPENSSL_ARCH=linux-aarch64;;         *) echo "unsupported architecture"; exit 1 ;;       esac     && export GNUPGHOME="$(mktemp -d)"     && set -ex     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do         { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||         { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done   && if [ "$ARCH" = "x64" ]; then     curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && ln -s /usr/local/bin/node /usr/local/bin/nodejs;   else     echo "Building from source"     && apk add --no-cache --virtual .build-deps-full         binutils-gold         g++         gcc         libgcc         linux-headers         make         python3         py-setuptools         rust         cargo     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xf "node-v$NODE_VERSION.tar.xz"     && cd "node-v$NODE_VERSION"     && ./configure     && make -j$(getconf _NPROCESSORS_ONLN) V=     && make install     && apk del .build-deps-full     && cd ..     && rm -Rf "node-v$NODE_VERSION"     && rm "node-v$NODE_VERSION.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt;   fi   && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;   && apk del .build-deps   && node --version   && npm --version   && rm -rf /tmp/* # buildkit
# Fri, 04 Dec 2026 17:43:30 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 04 Dec 2026 17:43:30 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 04 Dec 2026 17:43:30 GMT
CMD ["node"]
```

-	Layers:
	-	`sha256:916b0eb93fdee80c2fba4dbe91e5d1bec47c7d8424a3a15ad7f7526b3032a30b`  
		Last Modified: Fri, 04 Dec 2026 01:25:41 GMT  
		Size: 3.9 MB (3870084 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:823b1e7e8456f866af617a235ca6eb5a6fd782c4cace52fe8b310ac9481463ed`  
		Last Modified: Fri, 04 Dec 2026 17:43:45 GMT  
		Size: 59.1 MB (59145632 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc50b88c927483732d986963871adbe91410f83840a8a89d6e3c3ea0c1e2b50e`  
		Last Modified: Fri, 04 Dec 2026 17:43:43 GMT  
		Size: 442.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `node:current-alpine3.25` - unknown; unknown

```console
$ docker pull node@sha256:eb83cb1540b0b671eac9912e5a0b4ca9011e51709b89e2dc696a2f3c5cd239c0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **319.9 KB (319917 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:727a36f578e750f4ee23b39cd2b31a0e411b38f2bb83b951c44a1d346d529284`

```dockerfile
```

-	Layers:
	-	`sha256:172d53b5a1d2a8f2b3354a6daf2ae951ceb130b6358858a97e956c1c5745bdbf`  
		Last Modified: Fri, 04 Dec 2026 17:43:43 GMT  
		Size: 297.6 KB (297606 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3e0931690e690ce19b46e2b4d86b7de48e84ad659dcbf4d66f9a5f820558874f`  
		Last Modified: Fri, 04 Dec 2026 17:43:43 GMT  
		Size: 22.3 KB (22311 bytes)  
		MIME: application/vnd.in-toto+json

### `node:current-alpine3.25` - linux; arm64 variant v8

```console
$ docker pull node@sha256:6f1cf0d806fd6aca7a9f10de5f02fa0fa9a63d27b42ff073159aae3168e92be3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **68.1 MB (68138914 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a670a66c68ec95ee0aaa716317d5ae5df6e8b125a3a0c21db4cfec4cc2335289`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node"]`

```dockerfile
# Fri, 04 Dec 2026 01:26:11 GMT
ADD alpine-minirootfs-3.25.0-aarch64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:26:11 GMT
CMD ["/bin/sh"]
# Fri, 04 Dec 2026 18:31:59 GMT
ENV NODE_VERSION=26.14.0
# Fri, 04 Dec 2026 18:31:59 GMT
RUN addgroup -g 1000 node     && adduser -u 1000 -G node -s /bin/sh -D node     && apk add --no-cache         libatomic         libstdc++     && apk add --no-cache --virtual .build-deps         gnupg         curl     && ARCH= OPENSSL_ARCH='linux*' && alpineArch="$(apk --print-arch)"       && case "${alpineArch##*-}" in         x86_64) ARCH='x64' OPENSSL_ARCH=linux-x86_64;;         aarch64) OPENSSL_ARCH=linux-aarch64;;         *) echo "unsupported architecture"; exit 1 ;;       esac     && export GNUPGHOME="$(mktemp -d)"     && set -ex     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do         { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||         { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done   && if [ "$ARCH" = "x64" ]; then     curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && ln -s /usr/local/bin/node /usr/local/bin/nodejs;   else     echo "Building from source"     && apk add --no-cache --virtual .build-deps-full         binutils-gold         g++         gcc         libgcc         linux-headers         make         python3         py-setuptools         rust         cargo     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xf "node-v$NODE_VERSION.tar.xz"     && cd "node-v$NODE_VERSION"     && ./configure     && make -j$(getconf _NPROCESSORS_ONLN) V=     && make install     && apk del .build-deps-full     && cd ..     && rm -Rf "node-v$NODE_VERSION"     && rm "node-v$NODE_VERSION.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt;   fi   && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;   && apk del .build-deps   && node --version   && npm --version   && rm -rf /tmp/* # buildkit
# Fri, 04 Dec 2026 18:31:59 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 04 Dec 2026 18:31:59 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 04 Dec 2026 18:31:59 GMT
CMD ["node"]
```

-	Layers:
	-	`sha256:9da433b04da59ef99c04cb4adb18de4b272fa6f5116efa4eb779876d95e50f39`  
		Last Modified: Fri, 04 Dec 2026 01:26:16 GMT  
		Size: 4.2 MB (4205320 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fa3bc4518bbdadf8be6ec428ff786d1fc86f9d1923cc56ca4f2dd885ff53169b`  
		Last Modified: Fri, 04 Dec 2026 18:32:18 GMT  
		Size: 63.9 MB (63933148 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1c9794b17301efc7cb02e1cca36f43477e2a873340c06203195d78b12bedcba8`  
		Last Modified: Fri, 04 Dec 2026 18:32:16 GMT  
		Size: 446.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `node:current-alpine3.25` - unknown; unknown

```console
$ docker pull node@sha256:a67e227e8f0f9bdd3f05031a425c76df5919dc187a4e0820729f8ed0d6a76a12
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **319.7 KB (319667 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:37fc5d1ae395bffd594ead98bfa1c59409c4fa9f34d48ce4d2844b0bd782899c`

```dockerfile
```

-	Layers:
	-	`sha256:273cab1bc47b2bb841425a6a6be1672c1ca54fbed2c2d562dd5144a459da687a`  
		Last Modified: Fri, 04 Dec 2026 18:32:16 GMT  
		Size: 297.1 KB (297132 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c28a6e79b27b64368cb6d4ca013e44b33838cc4516091cb18f6f2beeb6ff6e4f`  
		Last Modified: Fri, 04 Dec 2026 18:32:15 GMT  
		Size: 22.5 KB (22535 bytes)  
		MIME: application/vnd.in-toto+json
