## `node:lithium-bookworm-slim`

```console
$ docker pull node@sha256:c54438ba7af5c051f986abcbd084d07111a0c442343f3c27941806a4dddcb57c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `node:lithium-bookworm-slim` - linux; amd64

```console
$ docker pull node@sha256:6e51a111eda76beb77c2d4ff863d21727f0a4e11239afd06280c4a00b0b68c3a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **85.1 MB (85131686 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f589298e8bc9793c8c298e1a6edc6b9bbab5c34ff8e34be83273eaa636beb05a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Tue, 01 Dec 2026 00:19:18 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Tue, 01 Dec 2026 00:19:38 GMT
ENV NODE_VERSION=26.14.0
# Tue, 01 Dec 2026 00:19:38 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Tue, 01 Dec 2026 00:19:38 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 01 Dec 2026 00:19:38 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 01 Dec 2026 00:19:38 GMT
CMD ["node"]
```

-	Layers:
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:06d38bca468aa1e6ace4548402eef2d560828065d6fe743188979bb6753532ff`  
		Last Modified: Tue, 01 Dec 2026 00:19:53 GMT  
		Size: 3.3 KB (3305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ccbfab86edcf7bb48708209822e57b303a617e603ffa98892cb083709897fa01`  
		Last Modified: Tue, 01 Dec 2026 00:19:54 GMT  
		Size: 56.9 MB (56879973 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:837554ef890a8f1f9598f78c5a9642a6bab46d2584786668e0622bf9b9851e27`  
		Last Modified: Tue, 01 Dec 2026 00:19:53 GMT  
		Size: 448.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `node:lithium-bookworm-slim` - unknown; unknown

```console
$ docker pull node@sha256:3dc48d325d82e88d90e5596b364c4d324da0e6ec34a65ef7d7af30a5fe86e508
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2592756 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d1882b65ec6f54528c966598eadfa52b5520feb97cb22e68517f517354a695a0`

```dockerfile
```

-	Layers:
	-	`sha256:d32d7af1d9219b472cde49887cfc9e606e73acdab45c4dcbb75cc7e61fae03ca`  
		Last Modified: Tue, 01 Dec 2026 00:19:53 GMT  
		Size: 2.6 MB (2573812 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:008130edf8a3b63105f72a4cd4886838f3bc8c6beb1de9e2841629bd315a0658`  
		Last Modified: Tue, 01 Dec 2026 00:19:53 GMT  
		Size: 18.9 KB (18944 bytes)  
		MIME: application/vnd.in-toto+json

### `node:lithium-bookworm-slim` - linux; arm64 variant v8

```console
$ docker pull node@sha256:c082ec6528d29c2c62eae18cb1382c24c84af98eb79926e12c9c5afb22d56f07
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **84.6 MB (84553059 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e7aa6fce30d6ce6e217af40d637f5aa405c29ae2f907d59e62dc8c723dd4fde4`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Tue, 01 Dec 2026 00:18:43 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Tue, 01 Dec 2026 00:19:05 GMT
ENV NODE_VERSION=26.14.0
# Tue, 01 Dec 2026 00:19:05 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Tue, 01 Dec 2026 00:19:05 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 01 Dec 2026 00:19:05 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 01 Dec 2026 00:19:05 GMT
CMD ["node"]
```

-	Layers:
	-	`sha256:7f1aa0b5c351d0542b2066749ed47608e5873bcdd1fd14f4df6f0a05cac02f8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:09 GMT  
		Size: 28.1 MB (28144305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:822406436bc037797e39afc120acf07d8f269005d4ec501a497c8ee6757ea55b`  
		Last Modified: Tue, 01 Dec 2026 00:19:21 GMT  
		Size: 3.3 KB (3305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc01327d1a66bb990108431d24ff43dfd7aab847b36ab9a9935a1fbdc4d7ab19`  
		Last Modified: Tue, 01 Dec 2026 00:19:22 GMT  
		Size: 56.4 MB (56405005 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6bcd6451be959ce6cd08cc2220cda3aabf5053f231d94e1fcb6a88600629b028`  
		Last Modified: Tue, 01 Dec 2026 00:19:21 GMT  
		Size: 444.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `node:lithium-bookworm-slim` - unknown; unknown

```console
$ docker pull node@sha256:6a3748b67b3a1e83489bcc5c0d9b0bd02e4a1cac0311cf7c82e2d7b9461e796b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2593199 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:16eb406cd99d0ea7a5d9d6fb66b14de00371b35616a02383930e56ec406999e1`

```dockerfile
```

-	Layers:
	-	`sha256:0c666101c24de11e631c37f082de51d3fae54af611830bfa56ae237ffcd8062f`  
		Last Modified: Tue, 01 Dec 2026 00:19:21 GMT  
		Size: 2.6 MB (2574100 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8b4e427b8a7e0f8debc4f299b8b0b1c9ed40f486cef93902e678489147ace9c7`  
		Last Modified: Tue, 01 Dec 2026 00:19:21 GMT  
		Size: 19.1 KB (19099 bytes)  
		MIME: application/vnd.in-toto+json

### `node:lithium-bookworm-slim` - linux; ppc64le

```console
$ docker pull node@sha256:0160fad57db48c7bdae66cf06983c69b4b72111e0e0b7065f560031ef24fb7af
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **91.0 MB (90994044 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ffeca2984eccdf1ab8c677e9d401d4c1dc7acebe5394deb7ff567f41144ead38`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1795392000'
# Fri, 27 Nov 2026 18:44:19 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Tue, 01 Dec 2026 01:30:54 GMT
ENV NODE_VERSION=26.14.0
# Tue, 01 Dec 2026 01:30:54 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Tue, 01 Dec 2026 01:30:54 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 01 Dec 2026 01:30:54 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 01 Dec 2026 01:30:54 GMT
CMD ["node"]
```

-	Layers:
	-	`sha256:a6a60ee161e1a240cbcc7442cf284ad6d493b1dd2b14668095ddc44fbce029cc`  
		Last Modified: Tue, 24 Nov 2026 03:39:18 GMT  
		Size: 32.1 MB (32093504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1b783011e25597ed4632418c6510bde5ec585f8c5a050266af04bece2641f365`  
		Last Modified: Fri, 27 Nov 2026 18:45:49 GMT  
		Size: 3.3 KB (3305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d6a64c2b78031dd3eddf62436f888a76bed61637652f66790645972d24d66e5d`  
		Last Modified: Tue, 01 Dec 2026 01:31:32 GMT  
		Size: 58.9 MB (58896788 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8b96ef3d105eba5efc023f98419dfd7efd148a438cb8b13bde0d98d2c5c2ab9e`  
		Last Modified: Tue, 01 Dec 2026 01:31:30 GMT  
		Size: 447.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `node:lithium-bookworm-slim` - unknown; unknown

```console
$ docker pull node@sha256:e44142f8f26910525dc4b88435ecf31c87e9d29e70f70e29b6f05db66d68dccb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2597195 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a2f1047fd4a131842a1954a5077c20cc5249dbc0a5aed4ce09df90d33c56acc9`

```dockerfile
```

-	Layers:
	-	`sha256:83e1847f6c7ee65cf478adf3c837d41593704d8272a16d35280fbadcdc212ba4`  
		Last Modified: Tue, 01 Dec 2026 01:31:30 GMT  
		Size: 2.6 MB (2578187 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:000cc223f7258f6ed8dc4fef5fddde118c35d1fde5cb77fabc6c7da65a257500`  
		Last Modified: Tue, 01 Dec 2026 01:31:30 GMT  
		Size: 19.0 KB (19008 bytes)  
		MIME: application/vnd.in-toto+json
