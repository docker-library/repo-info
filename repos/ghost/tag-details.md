<!-- THIS FILE IS GENERATED VIA './update-remote.sh' -->

# Tags of `ghost`

-	[`ghost:6`](#ghost6)
-	[`ghost:6-alpine`](#ghost6-alpine)
-	[`ghost:6-alpine3.24`](#ghost6-alpine324)
-	[`ghost:6-bookworm`](#ghost6-bookworm)
-	[`ghost:6-next`](#ghost6-next)
-	[`ghost:6-next-alpine`](#ghost6-next-alpine)
-	[`ghost:6-next-alpine3.24`](#ghost6-next-alpine324)
-	[`ghost:6-next-trixie`](#ghost6-next-trixie)
-	[`ghost:6.83`](#ghost683)
-	[`ghost:6.83-alpine`](#ghost683-alpine)
-	[`ghost:6.83-alpine3.24`](#ghost683-alpine324)
-	[`ghost:6.83-bookworm`](#ghost683-bookworm)
-	[`ghost:6.83-next`](#ghost683-next)
-	[`ghost:6.83-next-alpine`](#ghost683-next-alpine)
-	[`ghost:6.83-next-alpine3.24`](#ghost683-next-alpine324)
-	[`ghost:6.83-next-trixie`](#ghost683-next-trixie)
-	[`ghost:6.83.0`](#ghost6830)
-	[`ghost:6.83.0-alpine`](#ghost6830-alpine)
-	[`ghost:6.83.0-alpine3.24`](#ghost6830-alpine324)
-	[`ghost:6.83.0-bookworm`](#ghost6830-bookworm)
-	[`ghost:6.83.0-next`](#ghost6830-next)
-	[`ghost:6.83.0-next-alpine`](#ghost6830-next-alpine)
-	[`ghost:6.83.0-next-alpine3.24`](#ghost6830-next-alpine324)
-	[`ghost:6.83.0-next-trixie`](#ghost6830-next-trixie)
-	[`ghost:alpine`](#ghostalpine)
-	[`ghost:alpine3.24`](#ghostalpine324)
-	[`ghost:bookworm`](#ghostbookworm)
-	[`ghost:latest`](#ghostlatest)
-	[`ghost:next`](#ghostnext)
-	[`ghost:next-alpine`](#ghostnext-alpine)
-	[`ghost:next-alpine3.24`](#ghostnext-alpine324)
-	[`ghost:next-trixie`](#ghostnext-trixie)

## `ghost:6`

```console
$ docker pull ghost@sha256:1f3545a63dfe20096963b93d7afd12ac6eae06c8db6381ca30b90391928e9f0c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ghost:6` - linux; amd64

```console
$ docker pull ghost@sha256:504880b038fd6b89e50e6556449590bc3612a6c7aa5555fa81f35135610b1d01
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **219.6 MB (219642371 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:85c74556d5a28f73a3e0143fa44fa0cbd1562b98a4c1ba683782a4b6293978a2`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Wed, 09 Dec 2026 17:25:08 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Wed, 09 Dec 2026 17:25:29 GMT
ENV NODE_VERSION=22.24.0
# Wed, 09 Dec 2026 17:25:29 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       armhf) ARCH='armv7l' OPENSSL_ARCH='linux-armv4';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:25:29 GMT
ENV YARN_VERSION=1.22.22
# Wed, 09 Dec 2026 17:25:41 GMT
RUN set -ex   && savedAptMark="$(apt-mark showmanual)"   && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr --no-install-recommends   && rm -rf /var/lib/apt/lists/*   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apt-mark auto '.*' > /dev/null   && { [ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; }   && find /usr/local -type f -executable -exec ldd '{}' ';'     | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'     | sort -u     | xargs -r dpkg-query --search     | cut -d: -f1     | sort -u     | xargs -r apt-mark manual   && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false   && yarn --version   && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:25:41 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 17:25:41 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 17:25:41 GMT
CMD ["node"]
# Thu, 10 Dec 2026 19:29:20 GMT
ENV GOSU_VERSION=1.19
# Thu, 10 Dec 2026 19:29:20 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 19:29:20 GMT
ENV NODE_ENV=production
# Thu, 10 Dec 2026 19:29:20 GMT
ENV GHOST_CLI_VERSION=1.35.1
# Thu, 10 Dec 2026 19:29:20 GMT
ENV GHOST_CLI_SHA=018b09f41429cdc37ba1abbe2f70081ed6053c99
# Thu, 10 Dec 2026 19:29:20 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Thu, 10 Dec 2026 19:29:34 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Thu, 10 Dec 2026 19:29:34 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Thu, 10 Dec 2026 19:29:34 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Thu, 10 Dec 2026 19:29:34 GMT
ENV GHOST_VERSION=6.83.0
# Thu, 10 Dec 2026 19:30:07 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends g++ make python3; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Thu, 10 Dec 2026 19:30:07 GMT
WORKDIR /var/lib/ghost
# Thu, 10 Dec 2026 19:30:07 GMT
VOLUME [/var/lib/ghost/content]
# Thu, 10 Dec 2026 19:30:07 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 19:30:07 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 19:30:07 GMT
EXPOSE map[2368/tcp:{}]
# Thu, 10 Dec 2026 19:30:07 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:113023ab6545606ccc0fcf29598f6665fa4aaa13b1aaecdb10e3fcdf9ac840d5`  
		Last Modified: Wed, 09 Dec 2026 17:25:55 GMT  
		Size: 3.3 KB (3312 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7b4a092553c14a2eae49a3208c5837b7ab0098e5972998e626cc438149f4f83d`  
		Last Modified: Wed, 09 Dec 2026 17:25:57 GMT  
		Size: 50.0 MB (50003103 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6eed964225b62fcb4e68304a67925c25f0d7097b5bf171b966b7b4df3792b979`  
		Last Modified: Wed, 09 Dec 2026 17:25:55 GMT  
		Size: 1.7 MB (1713069 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:71b5e3e9b03795687c571302d377aae0a55313ccb8323bcbb42a7ca27aeb070c`  
		Last Modified: Wed, 09 Dec 2026 17:25:55 GMT  
		Size: 448.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bed064274a6a1ba4d02174e0220993d1cbfe8ba4f5fed9f56828fe65dbe00c4f`  
		Last Modified: Thu, 10 Dec 2026 19:30:46 GMT  
		Size: 1.2 MB (1247985 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5c82e3640d443c00e1ae9f43c293cc447d248bc341424a6c0adebef4814b522d`  
		Last Modified: Thu, 10 Dec 2026 19:30:47 GMT  
		Size: 10.8 MB (10814459 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:58f27923b6b0772de61d8be57746370c344218d238f24b19c7d1073b255a3aea`  
		Last Modified: Thu, 10 Dec 2026 19:30:50 GMT  
		Size: 127.6 MB (127611464 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e3ac34fa8b0fe5101c75e5354712bd4a5a3110b85b2be926d83dcd49c5ca7355`  
		Last Modified: Thu, 10 Dec 2026 19:30:46 GMT  
		Size: 539.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6` - unknown; unknown

```console
$ docker pull ghost@sha256:945af86868e5089c4eb68be56b9a2bbade2aec78a72807659944c1c3ae3a0dd3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4271713 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7eaf259e2a7601542c46d2a08f9d037085f3a9baa8528ca0bca1617383b571b1`

```dockerfile
```

-	Layers:
	-	`sha256:1d5ef70d824ad37bf9d58b994cf203998df0c79da7c4c03e570aba485df5b1f6`  
		Last Modified: Thu, 10 Dec 2026 19:30:47 GMT  
		Size: 4.2 MB (4237026 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:29dfdc37541d409d4a73fe2fb09e0ce0c0200720c47ec6a9120331a566565dec`  
		Last Modified: Thu, 10 Dec 2026 19:30:46 GMT  
		Size: 34.7 KB (34687 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:6` - linux; arm variant v7

```console
$ docker pull ghost@sha256:891c9dbd2d4752d1a79e326768504ad18cd947c4603338f4147bacb2df2b38f2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **217.5 MB (217489074 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:406fff662969dcd3a43043cdd3d13440a6124d3878048ab982c1a38db96489ed`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1795392000'
# Wed, 09 Dec 2026 17:25:08 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Wed, 09 Dec 2026 17:25:31 GMT
ENV NODE_VERSION=22.24.0
# Wed, 09 Dec 2026 17:25:31 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       armhf) ARCH='armv7l' OPENSSL_ARCH='linux-armv4';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:25:31 GMT
ENV YARN_VERSION=1.22.22
# Wed, 09 Dec 2026 17:25:44 GMT
RUN set -ex   && savedAptMark="$(apt-mark showmanual)"   && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr --no-install-recommends   && rm -rf /var/lib/apt/lists/*   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apt-mark auto '.*' > /dev/null   && { [ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; }   && find /usr/local -type f -executable -exec ldd '{}' ';'     | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'     | sort -u     | xargs -r dpkg-query --search     | cut -d: -f1     | sort -u     | xargs -r apt-mark manual   && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false   && yarn --version   && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:25:44 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 17:25:44 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 17:25:44 GMT
CMD ["node"]
# Thu, 10 Dec 2026 19:30:54 GMT
ENV GOSU_VERSION=1.19
# Thu, 10 Dec 2026 19:30:54 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 19:30:54 GMT
ENV NODE_ENV=production
# Thu, 10 Dec 2026 19:30:54 GMT
ENV GHOST_CLI_VERSION=1.35.1
# Thu, 10 Dec 2026 19:30:54 GMT
ENV GHOST_CLI_SHA=018b09f41429cdc37ba1abbe2f70081ed6053c99
# Thu, 10 Dec 2026 19:30:54 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Thu, 10 Dec 2026 19:31:14 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Thu, 10 Dec 2026 19:31:14 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Thu, 10 Dec 2026 19:31:14 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Thu, 10 Dec 2026 19:31:14 GMT
ENV GHOST_VERSION=6.83.0
# Thu, 10 Dec 2026 19:31:57 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends g++ make python3; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Thu, 10 Dec 2026 19:31:57 GMT
WORKDIR /var/lib/ghost
# Thu, 10 Dec 2026 19:31:57 GMT
VOLUME [/var/lib/ghost/content]
# Thu, 10 Dec 2026 19:31:57 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 19:31:57 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 19:31:57 GMT
EXPOSE map[2368/tcp:{}]
# Thu, 10 Dec 2026 19:31:57 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:dbe4636f037e07987ed4c9269c75a4aa8678e0b031a1905bc2239bdd57cdf136`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 24.0 MB (23961330 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad2cc1b5745a08b0f1fd0be503d92d0eccf59f9d25506a689cf0fa6869b26324`  
		Last Modified: Wed, 09 Dec 2026 17:25:57 GMT  
		Size: 3.3 KB (3309 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:983448ba72a64d56c726b1a2a81ae45ee1ef375df4e234aefcff39d41ed6e1a1`  
		Last Modified: Wed, 09 Dec 2026 17:25:59 GMT  
		Size: 44.6 MB (44613348 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:94d847e5516e5becc6ebd6740ff964ceef4a20971db1dfc9d4a22aebe6d483fe`  
		Last Modified: Wed, 09 Dec 2026 17:25:58 GMT  
		Size: 1.7 MB (1713193 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd9551215a38153cb1f561da21eda4eeda24d4bbc4b7eafd5047b9de9505fa1b`  
		Last Modified: Wed, 09 Dec 2026 17:25:57 GMT  
		Size: 449.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bb959cf529e1b60d6d0660ae1f5cf2ad60b0812ca07ecc86dceabd24bb1625fa`  
		Last Modified: Thu, 10 Dec 2026 19:32:37 GMT  
		Size: 1.2 MB (1214822 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fd6cde820f023213f9548a246600530ec90e752245cbd7312d376a00872c99ad`  
		Last Modified: Thu, 10 Dec 2026 19:32:37 GMT  
		Size: 17.8 MB (17756033 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24b83f6de6595f32ff0388a85dcafb121c4759a5e6e9f4a93db2d8b215a18869`  
		Last Modified: Thu, 10 Dec 2026 19:32:39 GMT  
		Size: 128.2 MB (128226017 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bcc6c433b78a2e80e56e7dbdf272051916e46fbd19c1b392d1070babc56b4a0f`  
		Last Modified: Thu, 10 Dec 2026 19:32:37 GMT  
		Size: 541.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6` - unknown; unknown

```console
$ docker pull ghost@sha256:8f9fa7ff34ca2decd15fe79ca8af2da40bc4795e53a2b3624e010ba0f7d15d2b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4308184 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a27c5cecb46984be192082a2db4bb8595df2e873891b6649802dc74ce9e8534a`

```dockerfile
```

-	Layers:
	-	`sha256:8e23adb2c1750d7d506bb04ff60bb8d2b718747d73db420475209c9b82893644`  
		Last Modified: Thu, 10 Dec 2026 19:32:37 GMT  
		Size: 4.3 MB (4273358 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:613b8f178572a606da6437e0c324f315e4d3187f73e6cc48832b9bb7882d9171`  
		Last Modified: Thu, 10 Dec 2026 19:32:36 GMT  
		Size: 34.8 KB (34826 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:6` - linux; arm64 variant v8

```console
$ docker pull ghost@sha256:3841467d24b3ab024d7337a255a5015ab629a1ddf81cc63c33da9120a9e35c5d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **219.8 MB (219770698 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fc633ef6e382a63ce6d2d1527ac5535392a2336ac6f2a957de19f0345bee09c7`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Wed, 09 Dec 2026 17:24:17 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Wed, 09 Dec 2026 17:25:29 GMT
ENV NODE_VERSION=22.24.0
# Wed, 09 Dec 2026 17:25:29 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       armhf) ARCH='armv7l' OPENSSL_ARCH='linux-armv4';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:25:29 GMT
ENV YARN_VERSION=1.22.22
# Wed, 09 Dec 2026 17:25:40 GMT
RUN set -ex   && savedAptMark="$(apt-mark showmanual)"   && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr --no-install-recommends   && rm -rf /var/lib/apt/lists/*   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apt-mark auto '.*' > /dev/null   && { [ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; }   && find /usr/local -type f -executable -exec ldd '{}' ';'     | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'     | sort -u     | xargs -r dpkg-query --search     | cut -d: -f1     | sort -u     | xargs -r apt-mark manual   && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false   && yarn --version   && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:25:40 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 17:25:40 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 17:25:40 GMT
CMD ["node"]
# Thu, 10 Dec 2026 20:18:16 GMT
ENV GOSU_VERSION=1.19
# Thu, 10 Dec 2026 20:18:16 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 20:18:16 GMT
ENV NODE_ENV=production
# Thu, 10 Dec 2026 20:18:16 GMT
ENV GHOST_CLI_VERSION=1.35.1
# Thu, 10 Dec 2026 20:18:16 GMT
ENV GHOST_CLI_SHA=018b09f41429cdc37ba1abbe2f70081ed6053c99
# Thu, 10 Dec 2026 20:18:16 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Thu, 10 Dec 2026 20:18:30 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Thu, 10 Dec 2026 20:18:30 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Thu, 10 Dec 2026 20:18:30 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Thu, 10 Dec 2026 20:18:30 GMT
ENV GHOST_VERSION=6.83.0
# Thu, 10 Dec 2026 20:19:02 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends g++ make python3; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Thu, 10 Dec 2026 20:19:02 GMT
WORKDIR /var/lib/ghost
# Thu, 10 Dec 2026 20:19:02 GMT
VOLUME [/var/lib/ghost/content]
# Thu, 10 Dec 2026 20:19:02 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 20:19:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 20:19:02 GMT
EXPOSE map[2368/tcp:{}]
# Thu, 10 Dec 2026 20:19:02 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:7f1aa0b5c351d0542b2066749ed47608e5873bcdd1fd14f4df6f0a05cac02f8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:09 GMT  
		Size: 28.1 MB (28144305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9f1a07190f7789b122aeeadea082a17594e185e4b6bae305aeebb7c64f9fefbf`  
		Last Modified: Wed, 09 Dec 2026 17:25:02 GMT  
		Size: 3.3 KB (3306 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:554cc9c9e5e90c368e66d57d56486b797934001b3f96ba29d6d42e28f32c2d66`  
		Last Modified: Wed, 09 Dec 2026 17:25:57 GMT  
		Size: 50.0 MB (50036354 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48f3ae953b87f8924b2da80c24ff9f34f2c3afaf79a6c6c5cf8b9b259bf940d4`  
		Last Modified: Wed, 09 Dec 2026 17:25:55 GMT  
		Size: 1.7 MB (1713005 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5f81229bf5eee445a8ea39a34f37c04afd2fcba7268570b9d6787a02d2d50027`  
		Last Modified: Wed, 09 Dec 2026 17:25:55 GMT  
		Size: 446.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7e16d362278e99dd685aa082f750f99e4e345fc18012f50897134ea343ddb876`  
		Last Modified: Thu, 10 Dec 2026 20:19:43 GMT  
		Size: 1.2 MB (1202085 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7b85a37203f5c90a7a5181eff5e055e988182dd05f584d86250178c58318cb40`  
		Last Modified: Thu, 10 Dec 2026 20:19:43 GMT  
		Size: 10.8 MB (10814394 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa6de437bd1e63a7719da6999bac8788257dd988841d7375ab0ef9c620467bc3`  
		Last Modified: Thu, 10 Dec 2026 20:19:46 GMT  
		Size: 127.9 MB (127856230 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7d49284c4c9ff258d76435d083ffda3dc750bbdabe0a97cc66e873d0d1bebb29`  
		Last Modified: Thu, 10 Dec 2026 20:19:43 GMT  
		Size: 541.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6` - unknown; unknown

```console
$ docker pull ghost@sha256:5c2daa112fba369ea467d10ceefd38f4c1b1fb5a74aba9ab3af9929afda6f785
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4272225 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d07f4c7423a29e37f2d9291615a162021aeb5a673d70cf532a543bc04462bcaf`

```dockerfile
```

-	Layers:
	-	`sha256:45b5abcf67bbaf2b39c75c44eb5c4c0868d56461c0a2b2bb045af006bb5e1171`  
		Last Modified: Thu, 10 Dec 2026 20:19:43 GMT  
		Size: 4.2 MB (4237355 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:05dd90ad58e7c9307368da65fed5c3c9140de5b465ba6117599f9c8a9bd53411`  
		Last Modified: Thu, 10 Dec 2026 20:19:42 GMT  
		Size: 34.9 KB (34870 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:6-alpine`

```console
$ docker pull ghost@sha256:0d2903584d629ddf5bad6e78557ecdceff5a3ecacefba01844ee858f152a920e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ghost:6-alpine` - linux; amd64

```console
$ docker pull ghost@sha256:c2c258ae4be3a5dd238d9080927a00b9b05102062d8556dde19beb3b60583f08
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **194.8 MB (194818211 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:129934b7975e17d18a7a0b846bb16d61ba276bfa35069f821170fe95f37ef2c4`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Wed, 09 Dec 2026 17:25:03 GMT
ENV NODE_VERSION=22.24.0
# Wed, 09 Dec 2026 17:25:03 GMT
RUN addgroup -g 1000 node     && adduser -u 1000 -G node -s /bin/sh -D node     && apk add --no-cache         libatomic         libstdc++     && apk add --no-cache --virtual .build-deps         gnupg         curl     && ARCH= OPENSSL_ARCH='linux*' && alpineArch="$(apk --print-arch)"       && case "${alpineArch##*-}" in         x86_64) ARCH='x64' OPENSSL_ARCH=linux-x86_64;;         aarch64) OPENSSL_ARCH=linux-aarch64;;         arm*) OPENSSL_ARCH=linux-armv4;;         s390x) OPENSSL_ARCH=linux-s390x;;         *) echo "unsupported architecture"; exit 1 ;;       esac     && export GNUPGHOME="$(mktemp -d)"     && set -ex     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do         { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||         { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done   && if [ "$ARCH" = "x64" ]; then     curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && ln -s /usr/local/bin/node /usr/local/bin/nodejs;   else     echo "Building from source"     && apk add --no-cache --virtual .build-deps-full         binutils-gold         g++         gcc         libgcc         linux-headers         make         python3         py-setuptools     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xf "node-v$NODE_VERSION.tar.xz"     && cd "node-v$NODE_VERSION"     && ./configure     && make -j$(getconf _NPROCESSORS_ONLN) V=     && make install     && apk del .build-deps-full     && cd ..     && rm -Rf "node-v$NODE_VERSION"     && rm "node-v$NODE_VERSION.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt;   fi   && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;   && apk del .build-deps   && node --version   && npm --version   && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:25:03 GMT
ENV YARN_VERSION=1.22.22
# Wed, 09 Dec 2026 17:25:06 GMT
RUN apk add --no-cache --virtual .build-deps-yarn curl gnupg tar   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apk del .build-deps-yarn   && yarn --version   && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:25:06 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 17:25:06 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 17:25:06 GMT
CMD ["node"]
# Thu, 10 Dec 2026 19:29:03 GMT
RUN apk add --no-cache 		bash # buildkit
# Thu, 10 Dec 2026 19:29:06 GMT
ENV GOSU_VERSION=1.19
# Thu, 10 Dec 2026 19:29:06 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 19:29:06 GMT
ENV NODE_ENV=production
# Thu, 10 Dec 2026 19:29:06 GMT
ENV GHOST_CLI_VERSION=1.35.1
# Thu, 10 Dec 2026 19:29:06 GMT
ENV GHOST_CLI_SHA=018b09f41429cdc37ba1abbe2f70081ed6053c99
# Thu, 10 Dec 2026 19:29:06 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Thu, 10 Dec 2026 19:29:10 GMT
RUN set -eux; 		apk add --no-cache --virtual .ghost-cli-deps git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apk del --no-network .ghost-cli-deps; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Thu, 10 Dec 2026 19:29:10 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Thu, 10 Dec 2026 19:29:10 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Thu, 10 Dec 2026 19:29:10 GMT
ENV GHOST_VERSION=6.83.0
# Thu, 10 Dec 2026 19:29:24 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		apk add --no-cache --virtual .build-deps-ghost g++ linux-headers make python3 py3-setuptools; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apk del --no-network .build-deps-ghost; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Thu, 10 Dec 2026 19:29:24 GMT
WORKDIR /var/lib/ghost
# Thu, 10 Dec 2026 19:29:24 GMT
VOLUME [/var/lib/ghost/content]
# Thu, 10 Dec 2026 19:29:24 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 19:29:24 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 19:29:24 GMT
EXPOSE map[2368/tcp:{}]
# Thu, 10 Dec 2026 19:29:24 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c299b0bb26d527a3da680c9ff8d64699bdcfb00619377a368bb8c01f53d3b4e0`  
		Last Modified: Wed, 09 Dec 2026 17:25:21 GMT  
		Size: 56.4 MB (56403204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:40229a0f4d8fa4e237f05fd5ee73ed2729a2f482512196ce61b599f899a3007f`  
		Last Modified: Wed, 09 Dec 2026 17:25:20 GMT  
		Size: 1.3 MB (1262436 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:02b1451cc68539df1e51221074e5743d7596c0769acbb9b077b845035c261e92`  
		Last Modified: Wed, 09 Dec 2026 17:25:20 GMT  
		Size: 442.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0aa1aa3faa75bbd340f98e3a0787095e22b3192c10b2862d243e355f8ea83d7d`  
		Last Modified: Thu, 10 Dec 2026 19:29:57 GMT  
		Size: 823.4 KB (823447 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:384a95db7cad4864258aae4222c6fe38b4a90d4c45a7be892d5dea7d4cb82a5c`  
		Last Modified: Thu, 10 Dec 2026 19:29:57 GMT  
		Size: 904.1 KB (904103 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:223174954cc0d21be71e40c303803752e6ecf491814ce479521199ab279b22a3`  
		Last Modified: Thu, 10 Dec 2026 19:29:57 GMT  
		Size: 10.4 MB (10358591 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64a7a05e7fa6db4b96bb5c023088c923210f0c1d8f9e7efba3ca9e0cd051cdf7`  
		Last Modified: Thu, 10 Dec 2026 19:30:00 GMT  
		Size: 121.2 MB (121211743 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b140ae954e2a4840c641a2674b387fd7e82ca23916e4ac819fd085a0101e951b`  
		Last Modified: Thu, 10 Dec 2026 19:29:58 GMT  
		Size: 540.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6-alpine` - unknown; unknown

```console
$ docker pull ghost@sha256:ddae8f928494815bfbbc63ec0c8c73beab0eaf4401f37f809eceaba697b0b9bd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2060801 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6b3737bfa9beb28d24db0306ded791d695b4ffbe53e32c5fd7dd5e924f4b3fb7`

```dockerfile
```

-	Layers:
	-	`sha256:25ff92549a0655ca13a55d63f40f3a77a60c76cdcae6262153d5ed6dc4a7cf22`  
		Last Modified: Thu, 10 Dec 2026 19:29:57 GMT  
		Size: 2.0 MB (2026888 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e006a48eb603a00bf2c4fbe53bcaeab9be8741144dd9f0b0f35844d47de9d5a2`  
		Last Modified: Thu, 10 Dec 2026 19:29:57 GMT  
		Size: 33.9 KB (33913 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:6-alpine` - linux; arm64 variant v8

```console
$ docker pull ghost@sha256:440e1373e304912cfc2bfa17201f2c1844eb6433ac6cc362f6f87cb43da03f60
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **194.9 MB (194916824 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:665679c1fed1346c89ab14c8cc05d24585dad3a30edaf0691b0491c6175450db`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Wed, 09 Dec 2026 21:21:44 GMT
ENV NODE_VERSION=22.24.0
# Wed, 09 Dec 2026 21:21:44 GMT
RUN addgroup -g 1000 node     && adduser -u 1000 -G node -s /bin/sh -D node     && apk add --no-cache         libatomic         libstdc++     && apk add --no-cache --virtual .build-deps         gnupg         curl     && ARCH= OPENSSL_ARCH='linux*' && alpineArch="$(apk --print-arch)"       && case "${alpineArch##*-}" in         x86_64) ARCH='x64' OPENSSL_ARCH=linux-x86_64;;         aarch64) OPENSSL_ARCH=linux-aarch64;;         arm*) OPENSSL_ARCH=linux-armv4;;         s390x) OPENSSL_ARCH=linux-s390x;;         *) echo "unsupported architecture"; exit 1 ;;       esac     && export GNUPGHOME="$(mktemp -d)"     && set -ex     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do         { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||         { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done   && if [ "$ARCH" = "x64" ]; then     curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && ln -s /usr/local/bin/node /usr/local/bin/nodejs;   else     echo "Building from source"     && apk add --no-cache --virtual .build-deps-full         binutils-gold         g++         gcc         libgcc         linux-headers         make         python3         py-setuptools     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xf "node-v$NODE_VERSION.tar.xz"     && cd "node-v$NODE_VERSION"     && ./configure     && make -j$(getconf _NPROCESSORS_ONLN) V=     && make install     && apk del .build-deps-full     && cd ..     && rm -Rf "node-v$NODE_VERSION"     && rm "node-v$NODE_VERSION.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt;   fi   && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;   && apk del .build-deps   && node --version   && npm --version   && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 21:21:44 GMT
ENV YARN_VERSION=1.22.22
# Wed, 09 Dec 2026 21:21:48 GMT
RUN apk add --no-cache --virtual .build-deps-yarn curl gnupg tar   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apk del .build-deps-yarn   && yarn --version   && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 21:21:48 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 21:21:48 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 21:21:48 GMT
CMD ["node"]
# Thu, 10 Dec 2026 20:22:31 GMT
RUN apk add --no-cache 		bash # buildkit
# Thu, 10 Dec 2026 20:22:34 GMT
ENV GOSU_VERSION=1.19
# Thu, 10 Dec 2026 20:22:34 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 20:22:34 GMT
ENV NODE_ENV=production
# Thu, 10 Dec 2026 20:22:34 GMT
ENV GHOST_CLI_VERSION=1.35.1
# Thu, 10 Dec 2026 20:22:34 GMT
ENV GHOST_CLI_SHA=018b09f41429cdc37ba1abbe2f70081ed6053c99
# Thu, 10 Dec 2026 20:22:34 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Thu, 10 Dec 2026 20:22:39 GMT
RUN set -eux; 		apk add --no-cache --virtual .ghost-cli-deps git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apk del --no-network .ghost-cli-deps; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Thu, 10 Dec 2026 20:22:39 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Thu, 10 Dec 2026 20:22:39 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Thu, 10 Dec 2026 20:22:39 GMT
ENV GHOST_VERSION=6.83.0
# Thu, 10 Dec 2026 20:22:55 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		apk add --no-cache --virtual .build-deps-ghost g++ linux-headers make python3 py3-setuptools; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apk del --no-network .build-deps-ghost; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Thu, 10 Dec 2026 20:22:56 GMT
WORKDIR /var/lib/ghost
# Thu, 10 Dec 2026 20:22:56 GMT
VOLUME [/var/lib/ghost/content]
# Thu, 10 Dec 2026 20:22:56 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 20:22:56 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 20:22:56 GMT
EXPOSE map[2368/tcp:{}]
# Thu, 10 Dec 2026 20:22:56 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:acbdfc15d4be08f1678f8f3d4a86694dd96c4cc18647ccc0fa531cb94298c89a`  
		Last Modified: Wed, 09 Dec 2026 21:22:05 GMT  
		Size: 55.7 MB (55713077 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98637400e9061ecee530a4a30bfc94d165cf12fab0f3f298f073c0d1b4545e50`  
		Last Modified: Wed, 09 Dec 2026 21:22:04 GMT  
		Size: 1.3 MB (1262934 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62d24227c86c27d43434214a6015fa406c1d0413d5628bfb7d21d3252ee49824`  
		Last Modified: Wed, 09 Dec 2026 21:22:04 GMT  
		Size: 443.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e6a59485b9973d7f463eb16f2e23b72af242beb30894ca2005fef885d90ad20`  
		Last Modified: Thu, 10 Dec 2026 20:23:36 GMT  
		Size: 892.0 KB (891993 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2aa8b98c2fcd6ba1787a29ced60281da2cac1768b22ce26a0ba3b03876ac3777`  
		Last Modified: Thu, 10 Dec 2026 20:23:36 GMT  
		Size: 857.7 KB (857731 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:86516717f65cee03f0a0d8974c9e3c31aca6ac4f4371c4bd99982e4556f6bd2d`  
		Last Modified: Thu, 10 Dec 2026 20:23:36 GMT  
		Size: 10.4 MB (10359334 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e35d7d9de712ed5fb5479b2e000c7290deed66e7666a11091d7acfa064b0423`  
		Last Modified: Thu, 10 Dec 2026 20:23:39 GMT  
		Size: 121.6 MB (121640144 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64c74166e3502ded68da8b389c2ed545c431882ace7b8cae7271fd99746684eb`  
		Last Modified: Thu, 10 Dec 2026 20:23:37 GMT  
		Size: 541.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6-alpine` - unknown; unknown

```console
$ docker pull ghost@sha256:93d76f1731084939d31eff2d0b4af4672bca69c3a88c016fdc8d951cb3f1f95f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2060482 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:78fd422f705c3558929d5067acf5a39245c7e724b320216a0fecf6cc8c06bab2`

```dockerfile
```

-	Layers:
	-	`sha256:c884c9ff61700875f63316ec01efba1ad06c313248a5937228134bf31ef70991`  
		Last Modified: Thu, 10 Dec 2026 20:23:36 GMT  
		Size: 2.0 MB (2026372 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:90b3e409bcefdbe60535f8dc560f4a0c65d6d1880d12ed5bc381d1695f1eaf60`  
		Last Modified: Thu, 10 Dec 2026 20:23:36 GMT  
		Size: 34.1 KB (34110 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:6-alpine3.24`

```console
$ docker pull ghost@sha256:0d2903584d629ddf5bad6e78557ecdceff5a3ecacefba01844ee858f152a920e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ghost:6-alpine3.24` - linux; amd64

```console
$ docker pull ghost@sha256:c2c258ae4be3a5dd238d9080927a00b9b05102062d8556dde19beb3b60583f08
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **194.8 MB (194818211 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:129934b7975e17d18a7a0b846bb16d61ba276bfa35069f821170fe95f37ef2c4`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Wed, 09 Dec 2026 17:25:03 GMT
ENV NODE_VERSION=22.24.0
# Wed, 09 Dec 2026 17:25:03 GMT
RUN addgroup -g 1000 node     && adduser -u 1000 -G node -s /bin/sh -D node     && apk add --no-cache         libatomic         libstdc++     && apk add --no-cache --virtual .build-deps         gnupg         curl     && ARCH= OPENSSL_ARCH='linux*' && alpineArch="$(apk --print-arch)"       && case "${alpineArch##*-}" in         x86_64) ARCH='x64' OPENSSL_ARCH=linux-x86_64;;         aarch64) OPENSSL_ARCH=linux-aarch64;;         arm*) OPENSSL_ARCH=linux-armv4;;         s390x) OPENSSL_ARCH=linux-s390x;;         *) echo "unsupported architecture"; exit 1 ;;       esac     && export GNUPGHOME="$(mktemp -d)"     && set -ex     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do         { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||         { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done   && if [ "$ARCH" = "x64" ]; then     curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && ln -s /usr/local/bin/node /usr/local/bin/nodejs;   else     echo "Building from source"     && apk add --no-cache --virtual .build-deps-full         binutils-gold         g++         gcc         libgcc         linux-headers         make         python3         py-setuptools     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xf "node-v$NODE_VERSION.tar.xz"     && cd "node-v$NODE_VERSION"     && ./configure     && make -j$(getconf _NPROCESSORS_ONLN) V=     && make install     && apk del .build-deps-full     && cd ..     && rm -Rf "node-v$NODE_VERSION"     && rm "node-v$NODE_VERSION.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt;   fi   && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;   && apk del .build-deps   && node --version   && npm --version   && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:25:03 GMT
ENV YARN_VERSION=1.22.22
# Wed, 09 Dec 2026 17:25:06 GMT
RUN apk add --no-cache --virtual .build-deps-yarn curl gnupg tar   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apk del .build-deps-yarn   && yarn --version   && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:25:06 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 17:25:06 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 17:25:06 GMT
CMD ["node"]
# Thu, 10 Dec 2026 19:29:03 GMT
RUN apk add --no-cache 		bash # buildkit
# Thu, 10 Dec 2026 19:29:06 GMT
ENV GOSU_VERSION=1.19
# Thu, 10 Dec 2026 19:29:06 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 19:29:06 GMT
ENV NODE_ENV=production
# Thu, 10 Dec 2026 19:29:06 GMT
ENV GHOST_CLI_VERSION=1.35.1
# Thu, 10 Dec 2026 19:29:06 GMT
ENV GHOST_CLI_SHA=018b09f41429cdc37ba1abbe2f70081ed6053c99
# Thu, 10 Dec 2026 19:29:06 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Thu, 10 Dec 2026 19:29:10 GMT
RUN set -eux; 		apk add --no-cache --virtual .ghost-cli-deps git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apk del --no-network .ghost-cli-deps; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Thu, 10 Dec 2026 19:29:10 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Thu, 10 Dec 2026 19:29:10 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Thu, 10 Dec 2026 19:29:10 GMT
ENV GHOST_VERSION=6.83.0
# Thu, 10 Dec 2026 19:29:24 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		apk add --no-cache --virtual .build-deps-ghost g++ linux-headers make python3 py3-setuptools; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apk del --no-network .build-deps-ghost; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Thu, 10 Dec 2026 19:29:24 GMT
WORKDIR /var/lib/ghost
# Thu, 10 Dec 2026 19:29:24 GMT
VOLUME [/var/lib/ghost/content]
# Thu, 10 Dec 2026 19:29:24 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 19:29:24 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 19:29:24 GMT
EXPOSE map[2368/tcp:{}]
# Thu, 10 Dec 2026 19:29:24 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c299b0bb26d527a3da680c9ff8d64699bdcfb00619377a368bb8c01f53d3b4e0`  
		Last Modified: Wed, 09 Dec 2026 17:25:21 GMT  
		Size: 56.4 MB (56403204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:40229a0f4d8fa4e237f05fd5ee73ed2729a2f482512196ce61b599f899a3007f`  
		Last Modified: Wed, 09 Dec 2026 17:25:20 GMT  
		Size: 1.3 MB (1262436 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:02b1451cc68539df1e51221074e5743d7596c0769acbb9b077b845035c261e92`  
		Last Modified: Wed, 09 Dec 2026 17:25:20 GMT  
		Size: 442.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0aa1aa3faa75bbd340f98e3a0787095e22b3192c10b2862d243e355f8ea83d7d`  
		Last Modified: Thu, 10 Dec 2026 19:29:57 GMT  
		Size: 823.4 KB (823447 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:384a95db7cad4864258aae4222c6fe38b4a90d4c45a7be892d5dea7d4cb82a5c`  
		Last Modified: Thu, 10 Dec 2026 19:29:57 GMT  
		Size: 904.1 KB (904103 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:223174954cc0d21be71e40c303803752e6ecf491814ce479521199ab279b22a3`  
		Last Modified: Thu, 10 Dec 2026 19:29:57 GMT  
		Size: 10.4 MB (10358591 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64a7a05e7fa6db4b96bb5c023088c923210f0c1d8f9e7efba3ca9e0cd051cdf7`  
		Last Modified: Thu, 10 Dec 2026 19:30:00 GMT  
		Size: 121.2 MB (121211743 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b140ae954e2a4840c641a2674b387fd7e82ca23916e4ac819fd085a0101e951b`  
		Last Modified: Thu, 10 Dec 2026 19:29:58 GMT  
		Size: 540.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6-alpine3.24` - unknown; unknown

```console
$ docker pull ghost@sha256:ddae8f928494815bfbbc63ec0c8c73beab0eaf4401f37f809eceaba697b0b9bd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2060801 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6b3737bfa9beb28d24db0306ded791d695b4ffbe53e32c5fd7dd5e924f4b3fb7`

```dockerfile
```

-	Layers:
	-	`sha256:25ff92549a0655ca13a55d63f40f3a77a60c76cdcae6262153d5ed6dc4a7cf22`  
		Last Modified: Thu, 10 Dec 2026 19:29:57 GMT  
		Size: 2.0 MB (2026888 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e006a48eb603a00bf2c4fbe53bcaeab9be8741144dd9f0b0f35844d47de9d5a2`  
		Last Modified: Thu, 10 Dec 2026 19:29:57 GMT  
		Size: 33.9 KB (33913 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:6-alpine3.24` - linux; arm64 variant v8

```console
$ docker pull ghost@sha256:440e1373e304912cfc2bfa17201f2c1844eb6433ac6cc362f6f87cb43da03f60
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **194.9 MB (194916824 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:665679c1fed1346c89ab14c8cc05d24585dad3a30edaf0691b0491c6175450db`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Wed, 09 Dec 2026 21:21:44 GMT
ENV NODE_VERSION=22.24.0
# Wed, 09 Dec 2026 21:21:44 GMT
RUN addgroup -g 1000 node     && adduser -u 1000 -G node -s /bin/sh -D node     && apk add --no-cache         libatomic         libstdc++     && apk add --no-cache --virtual .build-deps         gnupg         curl     && ARCH= OPENSSL_ARCH='linux*' && alpineArch="$(apk --print-arch)"       && case "${alpineArch##*-}" in         x86_64) ARCH='x64' OPENSSL_ARCH=linux-x86_64;;         aarch64) OPENSSL_ARCH=linux-aarch64;;         arm*) OPENSSL_ARCH=linux-armv4;;         s390x) OPENSSL_ARCH=linux-s390x;;         *) echo "unsupported architecture"; exit 1 ;;       esac     && export GNUPGHOME="$(mktemp -d)"     && set -ex     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do         { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||         { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done   && if [ "$ARCH" = "x64" ]; then     curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && ln -s /usr/local/bin/node /usr/local/bin/nodejs;   else     echo "Building from source"     && apk add --no-cache --virtual .build-deps-full         binutils-gold         g++         gcc         libgcc         linux-headers         make         python3         py-setuptools     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xf "node-v$NODE_VERSION.tar.xz"     && cd "node-v$NODE_VERSION"     && ./configure     && make -j$(getconf _NPROCESSORS_ONLN) V=     && make install     && apk del .build-deps-full     && cd ..     && rm -Rf "node-v$NODE_VERSION"     && rm "node-v$NODE_VERSION.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt;   fi   && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;   && apk del .build-deps   && node --version   && npm --version   && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 21:21:44 GMT
ENV YARN_VERSION=1.22.22
# Wed, 09 Dec 2026 21:21:48 GMT
RUN apk add --no-cache --virtual .build-deps-yarn curl gnupg tar   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apk del .build-deps-yarn   && yarn --version   && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 21:21:48 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 21:21:48 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 21:21:48 GMT
CMD ["node"]
# Thu, 10 Dec 2026 20:22:31 GMT
RUN apk add --no-cache 		bash # buildkit
# Thu, 10 Dec 2026 20:22:34 GMT
ENV GOSU_VERSION=1.19
# Thu, 10 Dec 2026 20:22:34 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 20:22:34 GMT
ENV NODE_ENV=production
# Thu, 10 Dec 2026 20:22:34 GMT
ENV GHOST_CLI_VERSION=1.35.1
# Thu, 10 Dec 2026 20:22:34 GMT
ENV GHOST_CLI_SHA=018b09f41429cdc37ba1abbe2f70081ed6053c99
# Thu, 10 Dec 2026 20:22:34 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Thu, 10 Dec 2026 20:22:39 GMT
RUN set -eux; 		apk add --no-cache --virtual .ghost-cli-deps git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apk del --no-network .ghost-cli-deps; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Thu, 10 Dec 2026 20:22:39 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Thu, 10 Dec 2026 20:22:39 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Thu, 10 Dec 2026 20:22:39 GMT
ENV GHOST_VERSION=6.83.0
# Thu, 10 Dec 2026 20:22:55 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		apk add --no-cache --virtual .build-deps-ghost g++ linux-headers make python3 py3-setuptools; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apk del --no-network .build-deps-ghost; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Thu, 10 Dec 2026 20:22:56 GMT
WORKDIR /var/lib/ghost
# Thu, 10 Dec 2026 20:22:56 GMT
VOLUME [/var/lib/ghost/content]
# Thu, 10 Dec 2026 20:22:56 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 20:22:56 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 20:22:56 GMT
EXPOSE map[2368/tcp:{}]
# Thu, 10 Dec 2026 20:22:56 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:acbdfc15d4be08f1678f8f3d4a86694dd96c4cc18647ccc0fa531cb94298c89a`  
		Last Modified: Wed, 09 Dec 2026 21:22:05 GMT  
		Size: 55.7 MB (55713077 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98637400e9061ecee530a4a30bfc94d165cf12fab0f3f298f073c0d1b4545e50`  
		Last Modified: Wed, 09 Dec 2026 21:22:04 GMT  
		Size: 1.3 MB (1262934 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62d24227c86c27d43434214a6015fa406c1d0413d5628bfb7d21d3252ee49824`  
		Last Modified: Wed, 09 Dec 2026 21:22:04 GMT  
		Size: 443.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e6a59485b9973d7f463eb16f2e23b72af242beb30894ca2005fef885d90ad20`  
		Last Modified: Thu, 10 Dec 2026 20:23:36 GMT  
		Size: 892.0 KB (891993 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2aa8b98c2fcd6ba1787a29ced60281da2cac1768b22ce26a0ba3b03876ac3777`  
		Last Modified: Thu, 10 Dec 2026 20:23:36 GMT  
		Size: 857.7 KB (857731 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:86516717f65cee03f0a0d8974c9e3c31aca6ac4f4371c4bd99982e4556f6bd2d`  
		Last Modified: Thu, 10 Dec 2026 20:23:36 GMT  
		Size: 10.4 MB (10359334 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e35d7d9de712ed5fb5479b2e000c7290deed66e7666a11091d7acfa064b0423`  
		Last Modified: Thu, 10 Dec 2026 20:23:39 GMT  
		Size: 121.6 MB (121640144 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64c74166e3502ded68da8b389c2ed545c431882ace7b8cae7271fd99746684eb`  
		Last Modified: Thu, 10 Dec 2026 20:23:37 GMT  
		Size: 541.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6-alpine3.24` - unknown; unknown

```console
$ docker pull ghost@sha256:93d76f1731084939d31eff2d0b4af4672bca69c3a88c016fdc8d951cb3f1f95f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2060482 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:78fd422f705c3558929d5067acf5a39245c7e724b320216a0fecf6cc8c06bab2`

```dockerfile
```

-	Layers:
	-	`sha256:c884c9ff61700875f63316ec01efba1ad06c313248a5937228134bf31ef70991`  
		Last Modified: Thu, 10 Dec 2026 20:23:36 GMT  
		Size: 2.0 MB (2026372 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:90b3e409bcefdbe60535f8dc560f4a0c65d6d1880d12ed5bc381d1695f1eaf60`  
		Last Modified: Thu, 10 Dec 2026 20:23:36 GMT  
		Size: 34.1 KB (34110 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:6-bookworm`

```console
$ docker pull ghost@sha256:1f3545a63dfe20096963b93d7afd12ac6eae06c8db6381ca30b90391928e9f0c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ghost:6-bookworm` - linux; amd64

```console
$ docker pull ghost@sha256:504880b038fd6b89e50e6556449590bc3612a6c7aa5555fa81f35135610b1d01
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **219.6 MB (219642371 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:85c74556d5a28f73a3e0143fa44fa0cbd1562b98a4c1ba683782a4b6293978a2`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Wed, 09 Dec 2026 17:25:08 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Wed, 09 Dec 2026 17:25:29 GMT
ENV NODE_VERSION=22.24.0
# Wed, 09 Dec 2026 17:25:29 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       armhf) ARCH='armv7l' OPENSSL_ARCH='linux-armv4';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:25:29 GMT
ENV YARN_VERSION=1.22.22
# Wed, 09 Dec 2026 17:25:41 GMT
RUN set -ex   && savedAptMark="$(apt-mark showmanual)"   && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr --no-install-recommends   && rm -rf /var/lib/apt/lists/*   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apt-mark auto '.*' > /dev/null   && { [ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; }   && find /usr/local -type f -executable -exec ldd '{}' ';'     | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'     | sort -u     | xargs -r dpkg-query --search     | cut -d: -f1     | sort -u     | xargs -r apt-mark manual   && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false   && yarn --version   && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:25:41 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 17:25:41 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 17:25:41 GMT
CMD ["node"]
# Thu, 10 Dec 2026 19:29:20 GMT
ENV GOSU_VERSION=1.19
# Thu, 10 Dec 2026 19:29:20 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 19:29:20 GMT
ENV NODE_ENV=production
# Thu, 10 Dec 2026 19:29:20 GMT
ENV GHOST_CLI_VERSION=1.35.1
# Thu, 10 Dec 2026 19:29:20 GMT
ENV GHOST_CLI_SHA=018b09f41429cdc37ba1abbe2f70081ed6053c99
# Thu, 10 Dec 2026 19:29:20 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Thu, 10 Dec 2026 19:29:34 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Thu, 10 Dec 2026 19:29:34 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Thu, 10 Dec 2026 19:29:34 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Thu, 10 Dec 2026 19:29:34 GMT
ENV GHOST_VERSION=6.83.0
# Thu, 10 Dec 2026 19:30:07 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends g++ make python3; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Thu, 10 Dec 2026 19:30:07 GMT
WORKDIR /var/lib/ghost
# Thu, 10 Dec 2026 19:30:07 GMT
VOLUME [/var/lib/ghost/content]
# Thu, 10 Dec 2026 19:30:07 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 19:30:07 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 19:30:07 GMT
EXPOSE map[2368/tcp:{}]
# Thu, 10 Dec 2026 19:30:07 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:113023ab6545606ccc0fcf29598f6665fa4aaa13b1aaecdb10e3fcdf9ac840d5`  
		Last Modified: Wed, 09 Dec 2026 17:25:55 GMT  
		Size: 3.3 KB (3312 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7b4a092553c14a2eae49a3208c5837b7ab0098e5972998e626cc438149f4f83d`  
		Last Modified: Wed, 09 Dec 2026 17:25:57 GMT  
		Size: 50.0 MB (50003103 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6eed964225b62fcb4e68304a67925c25f0d7097b5bf171b966b7b4df3792b979`  
		Last Modified: Wed, 09 Dec 2026 17:25:55 GMT  
		Size: 1.7 MB (1713069 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:71b5e3e9b03795687c571302d377aae0a55313ccb8323bcbb42a7ca27aeb070c`  
		Last Modified: Wed, 09 Dec 2026 17:25:55 GMT  
		Size: 448.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bed064274a6a1ba4d02174e0220993d1cbfe8ba4f5fed9f56828fe65dbe00c4f`  
		Last Modified: Thu, 10 Dec 2026 19:30:46 GMT  
		Size: 1.2 MB (1247985 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5c82e3640d443c00e1ae9f43c293cc447d248bc341424a6c0adebef4814b522d`  
		Last Modified: Thu, 10 Dec 2026 19:30:47 GMT  
		Size: 10.8 MB (10814459 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:58f27923b6b0772de61d8be57746370c344218d238f24b19c7d1073b255a3aea`  
		Last Modified: Thu, 10 Dec 2026 19:30:50 GMT  
		Size: 127.6 MB (127611464 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e3ac34fa8b0fe5101c75e5354712bd4a5a3110b85b2be926d83dcd49c5ca7355`  
		Last Modified: Thu, 10 Dec 2026 19:30:46 GMT  
		Size: 539.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6-bookworm` - unknown; unknown

```console
$ docker pull ghost@sha256:945af86868e5089c4eb68be56b9a2bbade2aec78a72807659944c1c3ae3a0dd3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4271713 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7eaf259e2a7601542c46d2a08f9d037085f3a9baa8528ca0bca1617383b571b1`

```dockerfile
```

-	Layers:
	-	`sha256:1d5ef70d824ad37bf9d58b994cf203998df0c79da7c4c03e570aba485df5b1f6`  
		Last Modified: Thu, 10 Dec 2026 19:30:47 GMT  
		Size: 4.2 MB (4237026 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:29dfdc37541d409d4a73fe2fb09e0ce0c0200720c47ec6a9120331a566565dec`  
		Last Modified: Thu, 10 Dec 2026 19:30:46 GMT  
		Size: 34.7 KB (34687 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:6-bookworm` - linux; arm variant v7

```console
$ docker pull ghost@sha256:891c9dbd2d4752d1a79e326768504ad18cd947c4603338f4147bacb2df2b38f2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **217.5 MB (217489074 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:406fff662969dcd3a43043cdd3d13440a6124d3878048ab982c1a38db96489ed`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1795392000'
# Wed, 09 Dec 2026 17:25:08 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Wed, 09 Dec 2026 17:25:31 GMT
ENV NODE_VERSION=22.24.0
# Wed, 09 Dec 2026 17:25:31 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       armhf) ARCH='armv7l' OPENSSL_ARCH='linux-armv4';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:25:31 GMT
ENV YARN_VERSION=1.22.22
# Wed, 09 Dec 2026 17:25:44 GMT
RUN set -ex   && savedAptMark="$(apt-mark showmanual)"   && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr --no-install-recommends   && rm -rf /var/lib/apt/lists/*   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apt-mark auto '.*' > /dev/null   && { [ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; }   && find /usr/local -type f -executable -exec ldd '{}' ';'     | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'     | sort -u     | xargs -r dpkg-query --search     | cut -d: -f1     | sort -u     | xargs -r apt-mark manual   && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false   && yarn --version   && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:25:44 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 17:25:44 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 17:25:44 GMT
CMD ["node"]
# Thu, 10 Dec 2026 19:30:54 GMT
ENV GOSU_VERSION=1.19
# Thu, 10 Dec 2026 19:30:54 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 19:30:54 GMT
ENV NODE_ENV=production
# Thu, 10 Dec 2026 19:30:54 GMT
ENV GHOST_CLI_VERSION=1.35.1
# Thu, 10 Dec 2026 19:30:54 GMT
ENV GHOST_CLI_SHA=018b09f41429cdc37ba1abbe2f70081ed6053c99
# Thu, 10 Dec 2026 19:30:54 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Thu, 10 Dec 2026 19:31:14 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Thu, 10 Dec 2026 19:31:14 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Thu, 10 Dec 2026 19:31:14 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Thu, 10 Dec 2026 19:31:14 GMT
ENV GHOST_VERSION=6.83.0
# Thu, 10 Dec 2026 19:31:57 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends g++ make python3; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Thu, 10 Dec 2026 19:31:57 GMT
WORKDIR /var/lib/ghost
# Thu, 10 Dec 2026 19:31:57 GMT
VOLUME [/var/lib/ghost/content]
# Thu, 10 Dec 2026 19:31:57 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 19:31:57 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 19:31:57 GMT
EXPOSE map[2368/tcp:{}]
# Thu, 10 Dec 2026 19:31:57 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:dbe4636f037e07987ed4c9269c75a4aa8678e0b031a1905bc2239bdd57cdf136`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 24.0 MB (23961330 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad2cc1b5745a08b0f1fd0be503d92d0eccf59f9d25506a689cf0fa6869b26324`  
		Last Modified: Wed, 09 Dec 2026 17:25:57 GMT  
		Size: 3.3 KB (3309 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:983448ba72a64d56c726b1a2a81ae45ee1ef375df4e234aefcff39d41ed6e1a1`  
		Last Modified: Wed, 09 Dec 2026 17:25:59 GMT  
		Size: 44.6 MB (44613348 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:94d847e5516e5becc6ebd6740ff964ceef4a20971db1dfc9d4a22aebe6d483fe`  
		Last Modified: Wed, 09 Dec 2026 17:25:58 GMT  
		Size: 1.7 MB (1713193 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd9551215a38153cb1f561da21eda4eeda24d4bbc4b7eafd5047b9de9505fa1b`  
		Last Modified: Wed, 09 Dec 2026 17:25:57 GMT  
		Size: 449.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bb959cf529e1b60d6d0660ae1f5cf2ad60b0812ca07ecc86dceabd24bb1625fa`  
		Last Modified: Thu, 10 Dec 2026 19:32:37 GMT  
		Size: 1.2 MB (1214822 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fd6cde820f023213f9548a246600530ec90e752245cbd7312d376a00872c99ad`  
		Last Modified: Thu, 10 Dec 2026 19:32:37 GMT  
		Size: 17.8 MB (17756033 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24b83f6de6595f32ff0388a85dcafb121c4759a5e6e9f4a93db2d8b215a18869`  
		Last Modified: Thu, 10 Dec 2026 19:32:39 GMT  
		Size: 128.2 MB (128226017 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bcc6c433b78a2e80e56e7dbdf272051916e46fbd19c1b392d1070babc56b4a0f`  
		Last Modified: Thu, 10 Dec 2026 19:32:37 GMT  
		Size: 541.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6-bookworm` - unknown; unknown

```console
$ docker pull ghost@sha256:8f9fa7ff34ca2decd15fe79ca8af2da40bc4795e53a2b3624e010ba0f7d15d2b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4308184 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a27c5cecb46984be192082a2db4bb8595df2e873891b6649802dc74ce9e8534a`

```dockerfile
```

-	Layers:
	-	`sha256:8e23adb2c1750d7d506bb04ff60bb8d2b718747d73db420475209c9b82893644`  
		Last Modified: Thu, 10 Dec 2026 19:32:37 GMT  
		Size: 4.3 MB (4273358 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:613b8f178572a606da6437e0c324f315e4d3187f73e6cc48832b9bb7882d9171`  
		Last Modified: Thu, 10 Dec 2026 19:32:36 GMT  
		Size: 34.8 KB (34826 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:6-bookworm` - linux; arm64 variant v8

```console
$ docker pull ghost@sha256:3841467d24b3ab024d7337a255a5015ab629a1ddf81cc63c33da9120a9e35c5d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **219.8 MB (219770698 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fc633ef6e382a63ce6d2d1527ac5535392a2336ac6f2a957de19f0345bee09c7`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Wed, 09 Dec 2026 17:24:17 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Wed, 09 Dec 2026 17:25:29 GMT
ENV NODE_VERSION=22.24.0
# Wed, 09 Dec 2026 17:25:29 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       armhf) ARCH='armv7l' OPENSSL_ARCH='linux-armv4';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:25:29 GMT
ENV YARN_VERSION=1.22.22
# Wed, 09 Dec 2026 17:25:40 GMT
RUN set -ex   && savedAptMark="$(apt-mark showmanual)"   && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr --no-install-recommends   && rm -rf /var/lib/apt/lists/*   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apt-mark auto '.*' > /dev/null   && { [ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; }   && find /usr/local -type f -executable -exec ldd '{}' ';'     | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'     | sort -u     | xargs -r dpkg-query --search     | cut -d: -f1     | sort -u     | xargs -r apt-mark manual   && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false   && yarn --version   && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:25:40 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 17:25:40 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 17:25:40 GMT
CMD ["node"]
# Thu, 10 Dec 2026 20:18:16 GMT
ENV GOSU_VERSION=1.19
# Thu, 10 Dec 2026 20:18:16 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 20:18:16 GMT
ENV NODE_ENV=production
# Thu, 10 Dec 2026 20:18:16 GMT
ENV GHOST_CLI_VERSION=1.35.1
# Thu, 10 Dec 2026 20:18:16 GMT
ENV GHOST_CLI_SHA=018b09f41429cdc37ba1abbe2f70081ed6053c99
# Thu, 10 Dec 2026 20:18:16 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Thu, 10 Dec 2026 20:18:30 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Thu, 10 Dec 2026 20:18:30 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Thu, 10 Dec 2026 20:18:30 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Thu, 10 Dec 2026 20:18:30 GMT
ENV GHOST_VERSION=6.83.0
# Thu, 10 Dec 2026 20:19:02 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends g++ make python3; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Thu, 10 Dec 2026 20:19:02 GMT
WORKDIR /var/lib/ghost
# Thu, 10 Dec 2026 20:19:02 GMT
VOLUME [/var/lib/ghost/content]
# Thu, 10 Dec 2026 20:19:02 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 20:19:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 20:19:02 GMT
EXPOSE map[2368/tcp:{}]
# Thu, 10 Dec 2026 20:19:02 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:7f1aa0b5c351d0542b2066749ed47608e5873bcdd1fd14f4df6f0a05cac02f8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:09 GMT  
		Size: 28.1 MB (28144305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9f1a07190f7789b122aeeadea082a17594e185e4b6bae305aeebb7c64f9fefbf`  
		Last Modified: Wed, 09 Dec 2026 17:25:02 GMT  
		Size: 3.3 KB (3306 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:554cc9c9e5e90c368e66d57d56486b797934001b3f96ba29d6d42e28f32c2d66`  
		Last Modified: Wed, 09 Dec 2026 17:25:57 GMT  
		Size: 50.0 MB (50036354 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48f3ae953b87f8924b2da80c24ff9f34f2c3afaf79a6c6c5cf8b9b259bf940d4`  
		Last Modified: Wed, 09 Dec 2026 17:25:55 GMT  
		Size: 1.7 MB (1713005 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5f81229bf5eee445a8ea39a34f37c04afd2fcba7268570b9d6787a02d2d50027`  
		Last Modified: Wed, 09 Dec 2026 17:25:55 GMT  
		Size: 446.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7e16d362278e99dd685aa082f750f99e4e345fc18012f50897134ea343ddb876`  
		Last Modified: Thu, 10 Dec 2026 20:19:43 GMT  
		Size: 1.2 MB (1202085 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7b85a37203f5c90a7a5181eff5e055e988182dd05f584d86250178c58318cb40`  
		Last Modified: Thu, 10 Dec 2026 20:19:43 GMT  
		Size: 10.8 MB (10814394 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa6de437bd1e63a7719da6999bac8788257dd988841d7375ab0ef9c620467bc3`  
		Last Modified: Thu, 10 Dec 2026 20:19:46 GMT  
		Size: 127.9 MB (127856230 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7d49284c4c9ff258d76435d083ffda3dc750bbdabe0a97cc66e873d0d1bebb29`  
		Last Modified: Thu, 10 Dec 2026 20:19:43 GMT  
		Size: 541.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6-bookworm` - unknown; unknown

```console
$ docker pull ghost@sha256:5c2daa112fba369ea467d10ceefd38f4c1b1fb5a74aba9ab3af9929afda6f785
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4272225 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d07f4c7423a29e37f2d9291615a162021aeb5a673d70cf532a543bc04462bcaf`

```dockerfile
```

-	Layers:
	-	`sha256:45b5abcf67bbaf2b39c75c44eb5c4c0868d56461c0a2b2bb045af006bb5e1171`  
		Last Modified: Thu, 10 Dec 2026 20:19:43 GMT  
		Size: 4.2 MB (4237355 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:05dd90ad58e7c9307368da65fed5c3c9140de5b465ba6117599f9c8a9bd53411`  
		Last Modified: Thu, 10 Dec 2026 20:19:42 GMT  
		Size: 34.9 KB (34870 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:6-next`

```console
$ docker pull ghost@sha256:f0ae7d6f2898fcfa8db882b7f3ac5a2bf40e1744d00d158f790995fdcd32384d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ghost:6-next` - linux; amd64

```console
$ docker pull ghost@sha256:6a4f5f8e86282ad7004c34e1d7cb4054df89db01a12b40e5b2048ac1d76ca2a2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **148.5 MB (148480464 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c7aef83a32da4f99a3c7ababffb1ee607421535560967cf3d90e86474d369b70`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Wed, 09 Dec 2026 17:24:22 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Wed, 09 Dec 2026 17:24:44 GMT
ENV NODE_VERSION=26.15.0
# Wed, 09 Dec 2026 17:24:44 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       s390x) ARCH='s390x' OPENSSL_ARCH='linux*-s390x';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:24:44 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 17:24:44 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 17:24:44 GMT
CMD ["node"]
# Thu, 10 Dec 2026 19:29:18 GMT
ENV GOSU_VERSION=1.19
# Thu, 10 Dec 2026 19:29:18 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-mark manual ca-certificates > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 19:29:18 GMT
RUN set -eux; 	deluser node; 	rm -rf /home/node; 	groupadd --gid 1000 ghost; 	useradd --uid 1000 --gid 1000 --home-dir /home/ghost --no-create-home --shell /bin/bash ghost # buildkit
# Thu, 10 Dec 2026 19:29:18 GMT
ENV GHOST_INSTALL=/home/ghost
# Thu, 10 Dec 2026 19:29:18 GMT
ENV GHOST_CONTENT=/home/ghost/content
# Thu, 10 Dec 2026 19:29:18 GMT
ENV GHOST_VERSION=6.83.0
# Thu, 10 Dec 2026 19:29:18 GMT
ENV GHOST_SOURCE=https://github.com/TryGhost/Ghost/archive/refs/tags/v6.83.0.tar.gz
# Thu, 10 Dec 2026 19:29:18 GMT
ENV GHOST_SOURCE_SHA256=d78480d9e7001d768515e18bf78633001984bd7fe8875c906c54792efd418738
# Thu, 10 Dec 2026 19:29:18 GMT
ENV GHOST_THEME_SOURCE_VERSION=1.7.7
# Thu, 10 Dec 2026 19:29:18 GMT
ENV GHOST_THEME_SOURCE=https://github.com/TryGhost/Source/archive/refs/tags/v1.7.7.tar.gz
# Thu, 10 Dec 2026 19:29:18 GMT
ENV GHOST_THEME_SOURCE_SHA256=cac7a6b0406a73bf62333d53a4955eed88f7ec9713abffd62a974435bd815056
# Thu, 10 Dec 2026 19:30:20 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates wget; 		preBuild="$(find /root /tmp -mindepth 1 | sort)"; 	buildTmp="$(mktemp -d)"; 	mkdir "$buildTmp/home" "$buildTmp/tmp"; 	export HOME="$buildTmp/home" TMPDIR="$buildTmp/tmp" XDG_CACHE_HOME="$buildTmp/cache" XDG_DATA_HOME="$buildTmp/data" npm_config_cache="$buildTmp/npm"; 		npm install --global --prefix "$buildTmp/corepack" corepack@0.37.0; 	export PATH="$buildTmp/corepack/bin:$PATH"; 	corepack enable --install-directory "$buildTmp/corepack/bin"; 		src=/usr/src/ghost; 	mkdir -p "$src"; 	cd "$src"; 	wget -O ghost.tar.gz "$GHOST_SOURCE"; 	echo "$GHOST_SOURCE_SHA256  ghost.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file ghost.tar.gz --strip-components=1; 	rm ghost.tar.gz; 	[ "$(node -p 'require("./ghost/package.json").version')" = "$GHOST_VERSION" ]; 		themeDir='ghost/content/themes/source'; 	mkdir -p "$themeDir"; 	wget -O source.tar.gz "$GHOST_THEME_SOURCE"; 	echo "$GHOST_THEME_SOURCE_SHA256  source.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file source.tar.gz --strip-components=1 --directory "$themeDir"; 	rm source.tar.gz; 	[ "$(node -p 'require(process.argv[1]).version' "./$themeDir/package.json")" = "$GHOST_THEME_SOURCE_VERSION" ]; 		export pnpm_config_enable_global_virtual_store=false CI=true NX_NO_CLOUD=true NX_DAEMON=false NX_TUI=false HUSKY=0; 		pnpm install --frozen-lockfile --no-runtime; 		pnpm --filter-prod 'ghost^...' --recursive run build; 	pnpm --filter ghost run build:tsc; 	pnpm --filter ghost run build:assets; 	GHOST_BUILD_VERSION="$GHOST_VERSION" pnpm nx run @tryghost/admin:build; 	[ -f ghost/core/built/admin/index.html ]; 	[ -d ghost/core/built/embed-renderer ]; 		pnpm --filter ghost --config.inject-workspace-packages=true deploy --prod "$GHOST_INSTALL"; 		cd /; 	rm -rf "$src" "$buildTmp"; 		cd "$GHOST_INSTALL"; 	node scripts/prune.mts "$GHOST_INSTALL" --profile=image; 		ln -s config.production.json config.development.json; 		mv content content.orig; 	mkdir content; 	[ -f content.orig/themes/source/package.json ]; 		chown -R ghost:ghost "$GHOST_INSTALL"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		unset HOME TMPDIR; 	newTmp="$(find /tmp -mindepth 1 -maxdepth 1 | grep -vxF "$preBuild" || :)"; 	[ -z "$newTmp" ] || rm -rf $newTmp; 	leftovers="$(find /root /tmp -mindepth 1 | grep -vxF "$preBuild" || :)"; 	if [ -n "$leftovers" ]; then echo >&2 "error: the build left files behind:"; echo >&2 "$leftovers"; exit 1; fi; 		node --version; 	gosu ghost node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Thu, 10 Dec 2026 19:30:20 GMT
ENV NODE_ENV=production
# Thu, 10 Dec 2026 19:30:20 GMT
COPY --chown=ghost:ghost config.production.json /home/ghost/ # buildkit
# Thu, 10 Dec 2026 19:30:20 GMT
RUN set -eux; 	chmod 1777 "$GHOST_CONTENT"; 	cd "$GHOST_INSTALL"; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_VERSION" ]; 	node -e 'JSON.parse(require("fs").readFileSync("config.production.json"))'; 	[ "$(readlink -f config.development.json)" = "$GHOST_INSTALL/config.production.json" ] # buildkit
# Thu, 10 Dec 2026 19:30:20 GMT
WORKDIR /home/ghost
# Thu, 10 Dec 2026 19:30:20 GMT
VOLUME [/home/ghost/content]
# Thu, 10 Dec 2026 19:30:20 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 19:30:20 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 19:30:20 GMT
EXPOSE map[2368/tcp:{}]
# Thu, 10 Dec 2026 19:30:20 GMT
CMD ["node" "index.js"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6f7f5bb49fcfebe8508ca4d64985af88ee0a00a900231b56f20ab2884e38acd1`  
		Last Modified: Wed, 09 Dec 2026 17:24:59 GMT  
		Size: 3.3 KB (3308 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ee02a3b7c47c7722a7c9776c95f4d6bfe10d6da3a202709cf9b4d2bf9b4297f`  
		Last Modified: Wed, 09 Dec 2026 17:25:02 GMT  
		Size: 60.0 MB (59956244 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d164993d51b2b1a1190534ab2b501cdc94f208c0d1915fbc7ab35fcfcbf26b32`  
		Last Modified: Wed, 09 Dec 2026 17:24:59 GMT  
		Size: 443.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a39fabdde5a61973563777c05e1c50db8c5fc64411c751871d4efde207a1972a`  
		Last Modified: Thu, 10 Dec 2026 19:30:41 GMT  
		Size: 2.1 MB (2075443 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f795b9bfdb7aa80dd11359acb1784b4d8995ae5f1429dbc1959f9e38b4ae8ca5`  
		Last Modified: Thu, 10 Dec 2026 19:30:41 GMT  
		Size: 1.2 KB (1243 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ccf43de707f3a34d51af3c54617313325151e2e7ae44ef584b5cbfbd024830ec`  
		Last Modified: Thu, 10 Dec 2026 19:30:42 GMT  
		Size: 56.6 MB (56599215 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:21c848cf6be425456e3b18db783b08fde1c277d57355e44929987fbdcb75ec1c`  
		Last Modified: Thu, 10 Dec 2026 19:30:41 GMT  
		Size: 378.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:874daff06d032d10fcf9f3fe6413869a209f81d1a4837bd85b1334c02d001108`  
		Last Modified: Thu, 10 Dec 2026 19:30:42 GMT  
		Size: 148.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55de00855af68d636b1db4ed028d7ee6375aab41f72bafd8c59e558ccd3e25bd`  
		Last Modified: Thu, 10 Dec 2026 19:30:42 GMT  
		Size: 1.8 KB (1828 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6-next` - unknown; unknown

```console
$ docker pull ghost@sha256:a8ea319fc8efa8cefadb3f962ae63c4478359170124be06e225216b7810c3432
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.6 MB (3606652 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3eeea1e27d3d3a54768fa422689fc39586f8487e2ba9f178baa4316d8930fd6b`

```dockerfile
```

-	Layers:
	-	`sha256:758e8853635bb62c89d7921587329bb45c16b555590962333d8176bda6751d3b`  
		Last Modified: Thu, 10 Dec 2026 19:30:41 GMT  
		Size: 3.6 MB (3562651 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6782547b7db27a61fffbbe53ecbf1c5de0a23e7aa2538bdd642a76e58861af6f`  
		Last Modified: Thu, 10 Dec 2026 19:30:41 GMT  
		Size: 44.0 KB (44001 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:6-next` - linux; arm64 variant v8

```console
$ docker pull ghost@sha256:d720e976dd0ddbeba33063627018a52b7c8729924cc0f378a0c085b1c3fbb6a0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **148.9 MB (148905080 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ac4e78859c01c88589fe1fdaab6fed5b2ba0e54768842cec697beb0780a9b9de`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Wed, 09 Dec 2026 17:23:29 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Wed, 09 Dec 2026 17:23:52 GMT
ENV NODE_VERSION=26.15.0
# Wed, 09 Dec 2026 17:23:52 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       s390x) ARCH='s390x' OPENSSL_ARCH='linux*-s390x';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:23:52 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 17:23:52 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 17:23:52 GMT
CMD ["node"]
# Thu, 10 Dec 2026 20:18:29 GMT
ENV GOSU_VERSION=1.19
# Thu, 10 Dec 2026 20:18:29 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-mark manual ca-certificates > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 20:18:29 GMT
RUN set -eux; 	deluser node; 	rm -rf /home/node; 	groupadd --gid 1000 ghost; 	useradd --uid 1000 --gid 1000 --home-dir /home/ghost --no-create-home --shell /bin/bash ghost # buildkit
# Thu, 10 Dec 2026 20:18:29 GMT
ENV GHOST_INSTALL=/home/ghost
# Thu, 10 Dec 2026 20:18:29 GMT
ENV GHOST_CONTENT=/home/ghost/content
# Thu, 10 Dec 2026 20:18:29 GMT
ENV GHOST_VERSION=6.83.0
# Thu, 10 Dec 2026 20:18:29 GMT
ENV GHOST_SOURCE=https://github.com/TryGhost/Ghost/archive/refs/tags/v6.83.0.tar.gz
# Thu, 10 Dec 2026 20:18:29 GMT
ENV GHOST_SOURCE_SHA256=d78480d9e7001d768515e18bf78633001984bd7fe8875c906c54792efd418738
# Thu, 10 Dec 2026 20:18:29 GMT
ENV GHOST_THEME_SOURCE_VERSION=1.7.7
# Thu, 10 Dec 2026 20:18:29 GMT
ENV GHOST_THEME_SOURCE=https://github.com/TryGhost/Source/archive/refs/tags/v1.7.7.tar.gz
# Thu, 10 Dec 2026 20:18:29 GMT
ENV GHOST_THEME_SOURCE_SHA256=cac7a6b0406a73bf62333d53a4955eed88f7ec9713abffd62a974435bd815056
# Thu, 10 Dec 2026 20:19:33 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates wget; 		preBuild="$(find /root /tmp -mindepth 1 | sort)"; 	buildTmp="$(mktemp -d)"; 	mkdir "$buildTmp/home" "$buildTmp/tmp"; 	export HOME="$buildTmp/home" TMPDIR="$buildTmp/tmp" XDG_CACHE_HOME="$buildTmp/cache" XDG_DATA_HOME="$buildTmp/data" npm_config_cache="$buildTmp/npm"; 		npm install --global --prefix "$buildTmp/corepack" corepack@0.37.0; 	export PATH="$buildTmp/corepack/bin:$PATH"; 	corepack enable --install-directory "$buildTmp/corepack/bin"; 		src=/usr/src/ghost; 	mkdir -p "$src"; 	cd "$src"; 	wget -O ghost.tar.gz "$GHOST_SOURCE"; 	echo "$GHOST_SOURCE_SHA256  ghost.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file ghost.tar.gz --strip-components=1; 	rm ghost.tar.gz; 	[ "$(node -p 'require("./ghost/package.json").version')" = "$GHOST_VERSION" ]; 		themeDir='ghost/content/themes/source'; 	mkdir -p "$themeDir"; 	wget -O source.tar.gz "$GHOST_THEME_SOURCE"; 	echo "$GHOST_THEME_SOURCE_SHA256  source.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file source.tar.gz --strip-components=1 --directory "$themeDir"; 	rm source.tar.gz; 	[ "$(node -p 'require(process.argv[1]).version' "./$themeDir/package.json")" = "$GHOST_THEME_SOURCE_VERSION" ]; 		export pnpm_config_enable_global_virtual_store=false CI=true NX_NO_CLOUD=true NX_DAEMON=false NX_TUI=false HUSKY=0; 		pnpm install --frozen-lockfile --no-runtime; 		pnpm --filter-prod 'ghost^...' --recursive run build; 	pnpm --filter ghost run build:tsc; 	pnpm --filter ghost run build:assets; 	GHOST_BUILD_VERSION="$GHOST_VERSION" pnpm nx run @tryghost/admin:build; 	[ -f ghost/core/built/admin/index.html ]; 	[ -d ghost/core/built/embed-renderer ]; 		pnpm --filter ghost --config.inject-workspace-packages=true deploy --prod "$GHOST_INSTALL"; 		cd /; 	rm -rf "$src" "$buildTmp"; 		cd "$GHOST_INSTALL"; 	node scripts/prune.mts "$GHOST_INSTALL" --profile=image; 		ln -s config.production.json config.development.json; 		mv content content.orig; 	mkdir content; 	[ -f content.orig/themes/source/package.json ]; 		chown -R ghost:ghost "$GHOST_INSTALL"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		unset HOME TMPDIR; 	newTmp="$(find /tmp -mindepth 1 -maxdepth 1 | grep -vxF "$preBuild" || :)"; 	[ -z "$newTmp" ] || rm -rf $newTmp; 	leftovers="$(find /root /tmp -mindepth 1 | grep -vxF "$preBuild" || :)"; 	if [ -n "$leftovers" ]; then echo >&2 "error: the build left files behind:"; echo >&2 "$leftovers"; exit 1; fi; 		node --version; 	gosu ghost node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Thu, 10 Dec 2026 20:19:33 GMT
ENV NODE_ENV=production
# Thu, 10 Dec 2026 20:19:33 GMT
COPY --chown=ghost:ghost config.production.json /home/ghost/ # buildkit
# Thu, 10 Dec 2026 20:19:33 GMT
RUN set -eux; 	chmod 1777 "$GHOST_CONTENT"; 	cd "$GHOST_INSTALL"; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_VERSION" ]; 	node -e 'JSON.parse(require("fs").readFileSync("config.production.json"))'; 	[ "$(readlink -f config.development.json)" = "$GHOST_INSTALL/config.production.json" ] # buildkit
# Thu, 10 Dec 2026 20:19:33 GMT
WORKDIR /home/ghost
# Thu, 10 Dec 2026 20:19:33 GMT
VOLUME [/home/ghost/content]
# Thu, 10 Dec 2026 20:19:33 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 20:19:33 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 20:19:33 GMT
EXPOSE map[2368/tcp:{}]
# Thu, 10 Dec 2026 20:19:33 GMT
CMD ["node" "index.js"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:428cea4ca6d1d895f3c950d70fc5f20ca1b2be9e5371cd363d2c88c206898740`  
		Last Modified: Wed, 09 Dec 2026 17:24:08 GMT  
		Size: 3.3 KB (3313 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a4f8f92a169592b4c21a3544f3bd0195be4414717abe09953fac5a3777636e9`  
		Last Modified: Wed, 09 Dec 2026 17:24:10 GMT  
		Size: 59.8 MB (59824380 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:01d87699a5baa01ed2059cd3b365e19cef7088139445c7c63ee15173308d7181`  
		Last Modified: Wed, 09 Dec 2026 17:24:08 GMT  
		Size: 446.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84a7627e016c1c120340abd1fd677752b84623b8ac955ac0309718dfc7af88ce`  
		Last Modified: Thu, 10 Dec 2026 20:19:59 GMT  
		Size: 2.0 MB (2010588 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7dcee769c45d06cbb99e98c45cd8efd8b2be491750916597a02b99657142c8e5`  
		Last Modified: Thu, 10 Dec 2026 20:19:59 GMT  
		Size: 1.2 KB (1243 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0778fdc1ab781fa0ea92557d79421b1a3db8d0e13edef98ae8b08ff7cba7c0b2`  
		Last Modified: Thu, 10 Dec 2026 20:20:01 GMT  
		Size: 56.9 MB (56864688 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:00c74e3f4ce78ac58ffeee17692213ab559268606522b3dcd619740d37448665`  
		Last Modified: Thu, 10 Dec 2026 20:19:59 GMT  
		Size: 378.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc6b99e8a1fe711990d2613df70b8513670c4921b90d26afa3d02de95395ca68`  
		Last Modified: Thu, 10 Dec 2026 20:20:00 GMT  
		Size: 147.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24113e048dc2cafe6ceca99579a876b032b9fbe5b3fadbf5e0ed09c7a5403d81`  
		Last Modified: Thu, 10 Dec 2026 20:20:00 GMT  
		Size: 1.8 KB (1831 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6-next` - unknown; unknown

```console
$ docker pull ghost@sha256:e3466ccbe468b953390b598fe9f05f55bbb448cc9fd8165f3842837a117a2c3d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.6 MB (3607178 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2c5e3f79bc6de842db876e85f452c2614608c211ee3881690bfc748428ab4e3d`

```dockerfile
```

-	Layers:
	-	`sha256:d1633163145072fca2b88dd62a06611b17c25993f7ada34d340a86de2d05e0a3`  
		Last Modified: Thu, 10 Dec 2026 20:19:59 GMT  
		Size: 3.6 MB (3562980 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8e6e0837ea2f404070513d5549e25072689760e06227f786f6d8ca08f3877835`  
		Last Modified: Thu, 10 Dec 2026 20:19:59 GMT  
		Size: 44.2 KB (44198 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:6-next-alpine`

```console
$ docker pull ghost@sha256:9e32ab9c26edc6dd0c383a3e077620d9c34b606dfde27f95c4f624ce26452b3e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ghost:6-next-alpine` - linux; amd64

```console
$ docker pull ghost@sha256:212dc72e418750b94d01be9dfe72bd1f4ee41b5cee543f182611f50ed3b5d1b9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **120.4 MB (120431926 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1e15f141eda52b7a2d1eea333170745c5b4fd3e10542a1226312f26ea26fdfad`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","index.js"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Wed, 09 Dec 2026 17:24:06 GMT
ENV NODE_VERSION=26.15.0
# Wed, 09 Dec 2026 17:24:06 GMT
RUN addgroup -g 1000 node     && adduser -u 1000 -G node -s /bin/sh -D node     && apk add --no-cache         libatomic         libstdc++     && apk add --no-cache --virtual .build-deps         gnupg         curl     && ARCH= OPENSSL_ARCH='linux*' && alpineArch="$(apk --print-arch)"       && case "${alpineArch##*-}" in         x86_64) ARCH='x64' OPENSSL_ARCH=linux-x86_64;;         aarch64) OPENSSL_ARCH=linux-aarch64;;         *) echo "unsupported architecture"; exit 1 ;;       esac     && export GNUPGHOME="$(mktemp -d)"     && set -ex     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do         { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||         { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done   && if [ "$ARCH" = "x64" ]; then     curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && ln -s /usr/local/bin/node /usr/local/bin/nodejs;   else     echo "Building from source"     && apk add --no-cache --virtual .build-deps-full         binutils-gold         g++         gcc         libgcc         linux-headers         make         python3         py-setuptools         rust         cargo     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xf "node-v$NODE_VERSION.tar.xz"     && cd "node-v$NODE_VERSION"     && ./configure     && make -j$(getconf _NPROCESSORS_ONLN) V=     && make install     && apk del .build-deps-full     && cd ..     && rm -Rf "node-v$NODE_VERSION"     && rm "node-v$NODE_VERSION.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt;   fi   && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;   && apk del .build-deps   && node --version   && npm --version   && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:24:06 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 17:24:06 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 17:24:06 GMT
CMD ["node"]
# Thu, 10 Dec 2026 19:29:16 GMT
ENV GOSU_VERSION=1.19
# Thu, 10 Dec 2026 19:29:16 GMT
RUN set -eux; 	apk add --no-cache --virtual .gosu-deps ca-certificates dpkg gnupg; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 19:29:16 GMT
RUN set -eux; 	deluser node; 	rm -rf /home/node; 	addgroup -g 1000 ghost; 	adduser -u 1000 -G ghost -h /home/ghost -s /bin/sh -H -D ghost # buildkit
# Thu, 10 Dec 2026 19:29:16 GMT
ENV GHOST_INSTALL=/home/ghost
# Thu, 10 Dec 2026 19:29:16 GMT
ENV GHOST_CONTENT=/home/ghost/content
# Thu, 10 Dec 2026 19:29:16 GMT
ENV GHOST_VERSION=6.83.0
# Thu, 10 Dec 2026 19:29:16 GMT
ENV GHOST_SOURCE=https://github.com/TryGhost/Ghost/archive/refs/tags/v6.83.0.tar.gz
# Thu, 10 Dec 2026 19:29:16 GMT
ENV GHOST_SOURCE_SHA256=d78480d9e7001d768515e18bf78633001984bd7fe8875c906c54792efd418738
# Thu, 10 Dec 2026 19:29:16 GMT
ENV GHOST_THEME_SOURCE_VERSION=1.7.7
# Thu, 10 Dec 2026 19:29:16 GMT
ENV GHOST_THEME_SOURCE=https://github.com/TryGhost/Source/archive/refs/tags/v1.7.7.tar.gz
# Thu, 10 Dec 2026 19:29:16 GMT
ENV GHOST_THEME_SOURCE_SHA256=cac7a6b0406a73bf62333d53a4955eed88f7ec9713abffd62a974435bd815056
# Thu, 10 Dec 2026 19:30:08 GMT
RUN set -eux; 	preBuild="$(find /root /tmp -mindepth 1 | sort)"; 	buildTmp="$(mktemp -d)"; 	mkdir "$buildTmp/home" "$buildTmp/tmp"; 	export HOME="$buildTmp/home" TMPDIR="$buildTmp/tmp" XDG_CACHE_HOME="$buildTmp/cache" XDG_DATA_HOME="$buildTmp/data" npm_config_cache="$buildTmp/npm"; 		npm install --global --prefix "$buildTmp/corepack" corepack@0.37.0; 	export PATH="$buildTmp/corepack/bin:$PATH"; 	corepack enable --install-directory "$buildTmp/corepack/bin"; 		src=/usr/src/ghost; 	mkdir -p "$src"; 	cd "$src"; 	wget -O ghost.tar.gz "$GHOST_SOURCE"; 	echo "$GHOST_SOURCE_SHA256  ghost.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file ghost.tar.gz --strip-components=1; 	rm ghost.tar.gz; 	[ "$(node -p 'require("./ghost/package.json").version')" = "$GHOST_VERSION" ]; 		themeDir='ghost/content/themes/source'; 	mkdir -p "$themeDir"; 	wget -O source.tar.gz "$GHOST_THEME_SOURCE"; 	echo "$GHOST_THEME_SOURCE_SHA256  source.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file source.tar.gz --strip-components=1 --directory "$themeDir"; 	rm source.tar.gz; 	[ "$(node -p 'require(process.argv[1]).version' "./$themeDir/package.json")" = "$GHOST_THEME_SOURCE_VERSION" ]; 		export pnpm_config_enable_global_virtual_store=false CI=true NX_NO_CLOUD=true NX_DAEMON=false NX_TUI=false HUSKY=0; 		pnpm install --frozen-lockfile --no-runtime; 		pnpm --filter-prod 'ghost^...' --recursive run build; 	pnpm --filter ghost run build:tsc; 	pnpm --filter ghost run build:assets; 	GHOST_BUILD_VERSION="$GHOST_VERSION" pnpm nx run @tryghost/admin:build; 	[ -f ghost/core/built/admin/index.html ]; 	[ -d ghost/core/built/embed-renderer ]; 		pnpm --filter ghost --config.inject-workspace-packages=true deploy --prod "$GHOST_INSTALL"; 		cd /; 	rm -rf "$src" "$buildTmp"; 		cd "$GHOST_INSTALL"; 	node scripts/prune.mts "$GHOST_INSTALL" --profile=image; 		ln -s config.production.json config.development.json; 		mv content content.orig; 	mkdir content; 	[ -f content.orig/themes/source/package.json ]; 		chown -R ghost:ghost "$GHOST_INSTALL"; 		unset HOME TMPDIR; 	newTmp="$(find /tmp -mindepth 1 -maxdepth 1 | grep -vxF "$preBuild" || :)"; 	[ -z "$newTmp" ] || rm -rf $newTmp; 	leftovers="$(find /root /tmp -mindepth 1 | grep -vxF "$preBuild" || :)"; 	if [ -n "$leftovers" ]; then echo >&2 "error: the build left files behind:"; echo >&2 "$leftovers"; exit 1; fi; 		node --version; 	gosu ghost node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Thu, 10 Dec 2026 19:30:08 GMT
ENV NODE_ENV=production
# Thu, 10 Dec 2026 19:30:08 GMT
COPY --chown=ghost:ghost config.production.json /home/ghost/ # buildkit
# Thu, 10 Dec 2026 19:30:08 GMT
RUN set -eux; 	chmod 1777 "$GHOST_CONTENT"; 	cd "$GHOST_INSTALL"; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_VERSION" ]; 	node -e 'JSON.parse(require("fs").readFileSync("config.production.json"))'; 	[ "$(readlink -f config.development.json)" = "$GHOST_INSTALL/config.production.json" ] # buildkit
# Thu, 10 Dec 2026 19:30:08 GMT
WORKDIR /home/ghost
# Thu, 10 Dec 2026 19:30:08 GMT
VOLUME [/home/ghost/content]
# Thu, 10 Dec 2026 19:30:08 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 19:30:08 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 19:30:08 GMT
EXPOSE map[2368/tcp:{}]
# Thu, 10 Dec 2026 19:30:08 GMT
CMD ["node" "index.js"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4eddd44c54e8b76eeb3b86777e06e40afe6eb8bfe97a9a3008615f6e12095dc`  
		Last Modified: Wed, 09 Dec 2026 17:24:21 GMT  
		Size: 59.2 MB (59191923 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6d7c0bf830a5a1438a63954d3bdb82545ab103108b5ed1a516010af703dcba1`  
		Last Modified: Wed, 09 Dec 2026 17:24:19 GMT  
		Size: 442.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d771e9bb25ca60e418ac6a0ff88ea9572c9e96ae812e3107df927f502b129e2`  
		Last Modified: Thu, 10 Dec 2026 19:30:26 GMT  
		Size: 901.0 KB (900998 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de39220eae42f60313ba5350c3fcd0f50f42c6b3264f69b354a248dda353accd`  
		Last Modified: Thu, 10 Dec 2026 19:30:26 GMT  
		Size: 934.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f051fa408b802af46c4709d724a984d9687e9f2ac9a64981ac9a07b6d651edf7`  
		Last Modified: Thu, 10 Dec 2026 19:30:28 GMT  
		Size: 56.5 MB (56481572 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c49db44ac7d34471f29094492850bf32e25d90016a4427d2b7ce72a3cfe8fd3`  
		Last Modified: Thu, 10 Dec 2026 19:30:26 GMT  
		Size: 377.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a29df8da9227d4af47b6aef236967661dd9aea4e2c982b6eb317abcb8bcb1dbe`  
		Last Modified: Thu, 10 Dec 2026 19:30:27 GMT  
		Size: 149.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4719e1668523e38abb6fa13403d71c486393a70f215d4eb29022fe62f5fd6ab`  
		Last Modified: Thu, 10 Dec 2026 19:30:28 GMT  
		Size: 1.8 KB (1826 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6-next-alpine` - unknown; unknown

```console
$ docker pull ghost@sha256:99fa27eb352ad61ea95b436880e0d14eb6d2d35646220ba4cf918c614c9452fc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.6 MB (1580097 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bcaf25ebf8e666803ed44be3d30508fb41c125727c0ea2a2cb487f7cd16bb032`

```dockerfile
```

-	Layers:
	-	`sha256:4c430f691e1d30bbdfb6d5db1a52176502bbb6117625f9e12558460d8aca6259`  
		Last Modified: Thu, 10 Dec 2026 19:30:26 GMT  
		Size: 1.5 MB (1539943 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:eaf3e8f8d82892cfac5c3afa99d3fcf14473bebf0f14d263f850380a5aa853f2`  
		Last Modified: Thu, 10 Dec 2026 19:30:26 GMT  
		Size: 40.2 KB (40154 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:6-next-alpine` - linux; arm64 variant v8

```console
$ docker pull ghost@sha256:a1bda2d8d403cd255b31fd8536cb2f7eefcc85ad40d0930bcbc9495549d98097
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **125.8 MB (125836704 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e488f814fa3d41cbf088ee0789c3fe5a3e86aacfa4c288db97eebe530c198990`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","index.js"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Wed, 09 Dec 2026 18:44:38 GMT
ENV NODE_VERSION=26.15.0
# Wed, 09 Dec 2026 18:44:38 GMT
RUN addgroup -g 1000 node     && adduser -u 1000 -G node -s /bin/sh -D node     && apk add --no-cache         libatomic         libstdc++     && apk add --no-cache --virtual .build-deps         gnupg         curl     && ARCH= OPENSSL_ARCH='linux*' && alpineArch="$(apk --print-arch)"       && case "${alpineArch##*-}" in         x86_64) ARCH='x64' OPENSSL_ARCH=linux-x86_64;;         aarch64) OPENSSL_ARCH=linux-aarch64;;         *) echo "unsupported architecture"; exit 1 ;;       esac     && export GNUPGHOME="$(mktemp -d)"     && set -ex     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do         { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||         { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done   && if [ "$ARCH" = "x64" ]; then     curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && ln -s /usr/local/bin/node /usr/local/bin/nodejs;   else     echo "Building from source"     && apk add --no-cache --virtual .build-deps-full         binutils-gold         g++         gcc         libgcc         linux-headers         make         python3         py-setuptools         rust         cargo     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xf "node-v$NODE_VERSION.tar.xz"     && cd "node-v$NODE_VERSION"     && ./configure     && make -j$(getconf _NPROCESSORS_ONLN) V=     && make install     && apk del .build-deps-full     && cd ..     && rm -Rf "node-v$NODE_VERSION"     && rm "node-v$NODE_VERSION.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt;   fi   && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;   && apk del .build-deps   && node --version   && npm --version   && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 18:44:38 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 18:44:38 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 18:44:38 GMT
CMD ["node"]
# Thu, 10 Dec 2026 20:18:24 GMT
ENV GOSU_VERSION=1.19
# Thu, 10 Dec 2026 20:18:24 GMT
RUN set -eux; 	apk add --no-cache --virtual .gosu-deps ca-certificates dpkg gnupg; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 20:18:24 GMT
RUN set -eux; 	deluser node; 	rm -rf /home/node; 	addgroup -g 1000 ghost; 	adduser -u 1000 -G ghost -h /home/ghost -s /bin/sh -H -D ghost # buildkit
# Thu, 10 Dec 2026 20:18:24 GMT
ENV GHOST_INSTALL=/home/ghost
# Thu, 10 Dec 2026 20:18:24 GMT
ENV GHOST_CONTENT=/home/ghost/content
# Thu, 10 Dec 2026 20:18:24 GMT
ENV GHOST_VERSION=6.83.0
# Thu, 10 Dec 2026 20:18:24 GMT
ENV GHOST_SOURCE=https://github.com/TryGhost/Ghost/archive/refs/tags/v6.83.0.tar.gz
# Thu, 10 Dec 2026 20:18:24 GMT
ENV GHOST_SOURCE_SHA256=d78480d9e7001d768515e18bf78633001984bd7fe8875c906c54792efd418738
# Thu, 10 Dec 2026 20:18:24 GMT
ENV GHOST_THEME_SOURCE_VERSION=1.7.7
# Thu, 10 Dec 2026 20:18:24 GMT
ENV GHOST_THEME_SOURCE=https://github.com/TryGhost/Source/archive/refs/tags/v1.7.7.tar.gz
# Thu, 10 Dec 2026 20:18:24 GMT
ENV GHOST_THEME_SOURCE_SHA256=cac7a6b0406a73bf62333d53a4955eed88f7ec9713abffd62a974435bd815056
# Thu, 10 Dec 2026 20:19:23 GMT
RUN set -eux; 	preBuild="$(find /root /tmp -mindepth 1 | sort)"; 	buildTmp="$(mktemp -d)"; 	mkdir "$buildTmp/home" "$buildTmp/tmp"; 	export HOME="$buildTmp/home" TMPDIR="$buildTmp/tmp" XDG_CACHE_HOME="$buildTmp/cache" XDG_DATA_HOME="$buildTmp/data" npm_config_cache="$buildTmp/npm"; 		npm install --global --prefix "$buildTmp/corepack" corepack@0.37.0; 	export PATH="$buildTmp/corepack/bin:$PATH"; 	corepack enable --install-directory "$buildTmp/corepack/bin"; 		src=/usr/src/ghost; 	mkdir -p "$src"; 	cd "$src"; 	wget -O ghost.tar.gz "$GHOST_SOURCE"; 	echo "$GHOST_SOURCE_SHA256  ghost.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file ghost.tar.gz --strip-components=1; 	rm ghost.tar.gz; 	[ "$(node -p 'require("./ghost/package.json").version')" = "$GHOST_VERSION" ]; 		themeDir='ghost/content/themes/source'; 	mkdir -p "$themeDir"; 	wget -O source.tar.gz "$GHOST_THEME_SOURCE"; 	echo "$GHOST_THEME_SOURCE_SHA256  source.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file source.tar.gz --strip-components=1 --directory "$themeDir"; 	rm source.tar.gz; 	[ "$(node -p 'require(process.argv[1]).version' "./$themeDir/package.json")" = "$GHOST_THEME_SOURCE_VERSION" ]; 		export pnpm_config_enable_global_virtual_store=false CI=true NX_NO_CLOUD=true NX_DAEMON=false NX_TUI=false HUSKY=0; 		pnpm install --frozen-lockfile --no-runtime; 		pnpm --filter-prod 'ghost^...' --recursive run build; 	pnpm --filter ghost run build:tsc; 	pnpm --filter ghost run build:assets; 	GHOST_BUILD_VERSION="$GHOST_VERSION" pnpm nx run @tryghost/admin:build; 	[ -f ghost/core/built/admin/index.html ]; 	[ -d ghost/core/built/embed-renderer ]; 		pnpm --filter ghost --config.inject-workspace-packages=true deploy --prod "$GHOST_INSTALL"; 		cd /; 	rm -rf "$src" "$buildTmp"; 		cd "$GHOST_INSTALL"; 	node scripts/prune.mts "$GHOST_INSTALL" --profile=image; 		ln -s config.production.json config.development.json; 		mv content content.orig; 	mkdir content; 	[ -f content.orig/themes/source/package.json ]; 		chown -R ghost:ghost "$GHOST_INSTALL"; 		unset HOME TMPDIR; 	newTmp="$(find /tmp -mindepth 1 -maxdepth 1 | grep -vxF "$preBuild" || :)"; 	[ -z "$newTmp" ] || rm -rf $newTmp; 	leftovers="$(find /root /tmp -mindepth 1 | grep -vxF "$preBuild" || :)"; 	if [ -n "$leftovers" ]; then echo >&2 "error: the build left files behind:"; echo >&2 "$leftovers"; exit 1; fi; 		node --version; 	gosu ghost node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Thu, 10 Dec 2026 20:19:23 GMT
ENV NODE_ENV=production
# Thu, 10 Dec 2026 20:19:24 GMT
COPY --chown=ghost:ghost config.production.json /home/ghost/ # buildkit
# Thu, 10 Dec 2026 20:19:24 GMT
RUN set -eux; 	chmod 1777 "$GHOST_CONTENT"; 	cd "$GHOST_INSTALL"; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_VERSION" ]; 	node -e 'JSON.parse(require("fs").readFileSync("config.production.json"))'; 	[ "$(readlink -f config.development.json)" = "$GHOST_INSTALL/config.production.json" ] # buildkit
# Thu, 10 Dec 2026 20:19:24 GMT
WORKDIR /home/ghost
# Thu, 10 Dec 2026 20:19:24 GMT
VOLUME [/home/ghost/content]
# Thu, 10 Dec 2026 20:19:24 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 20:19:24 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 20:19:24 GMT
EXPOSE map[2368/tcp:{}]
# Thu, 10 Dec 2026 20:19:24 GMT
CMD ["node" "index.js"]
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d3dc208ba784127c1569d245df1d3fb3d38dc9176b3b9ee7b20083a50438364`  
		Last Modified: Wed, 09 Dec 2026 18:44:57 GMT  
		Size: 63.8 MB (63836640 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff88c14cc433b5594d7e27ac4a744c04a759fc63cf24ce98d32cdab996c02e7b`  
		Last Modified: Wed, 09 Dec 2026 18:44:54 GMT  
		Size: 445.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c116d6912d46f935d4912a827b359a45c2c823ba32b15a4543a53ea5a399727e`  
		Last Modified: Thu, 10 Dec 2026 20:19:46 GMT  
		Size: 853.8 KB (853758 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c3b090c419e9a99ce916ab21e29d6038dc9e4af81663f0097eea658c2cfe9433`  
		Last Modified: Thu, 10 Dec 2026 20:19:46 GMT  
		Size: 935.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5b48d379acd8ce6a7c144a1839cea99df62d7da0ce162b7809b947e6dc17632`  
		Last Modified: Thu, 10 Dec 2026 20:19:48 GMT  
		Size: 57.0 MB (56951945 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:853c3f6c31a2cdfcc0092a9ec0ef3afbbad71139d0130ed1f413bfe68b39d387`  
		Last Modified: Thu, 10 Dec 2026 20:19:46 GMT  
		Size: 378.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:50f1e6f9acef9902f6647674310859918ed4ba1b2789f6ab8227e8afd571efea`  
		Last Modified: Thu, 10 Dec 2026 20:19:48 GMT  
		Size: 148.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ae4932100702ffb57be7a30838d9d68ce53ad7f72980760115bb7aaeaa965a04`  
		Last Modified: Thu, 10 Dec 2026 20:19:48 GMT  
		Size: 1.8 KB (1828 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6-next-alpine` - unknown; unknown

```console
$ docker pull ghost@sha256:0b90ef05c8fa91f1fcac6c90cda6e72cc5dab4ee36474ee5db147e9e1d70bc25
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.6 MB (1579778 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fd4bd2fb1eef6d15a167baf8aae231331bcd59f91728479ea71b66562b7ac756`

```dockerfile
```

-	Layers:
	-	`sha256:f94c43b416a358a7b73616c942de26846a6ff5bd58dd49ded82aa947d3ecd59a`  
		Last Modified: Thu, 10 Dec 2026 20:19:46 GMT  
		Size: 1.5 MB (1539427 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:104ee735375f24c14db001d05c6a64249deb92b9cab16f103d2c6cec42931185`  
		Last Modified: Thu, 10 Dec 2026 20:19:46 GMT  
		Size: 40.4 KB (40351 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:6-next-alpine3.24`

```console
$ docker pull ghost@sha256:9e32ab9c26edc6dd0c383a3e077620d9c34b606dfde27f95c4f624ce26452b3e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ghost:6-next-alpine3.24` - linux; amd64

```console
$ docker pull ghost@sha256:212dc72e418750b94d01be9dfe72bd1f4ee41b5cee543f182611f50ed3b5d1b9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **120.4 MB (120431926 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1e15f141eda52b7a2d1eea333170745c5b4fd3e10542a1226312f26ea26fdfad`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","index.js"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Wed, 09 Dec 2026 17:24:06 GMT
ENV NODE_VERSION=26.15.0
# Wed, 09 Dec 2026 17:24:06 GMT
RUN addgroup -g 1000 node     && adduser -u 1000 -G node -s /bin/sh -D node     && apk add --no-cache         libatomic         libstdc++     && apk add --no-cache --virtual .build-deps         gnupg         curl     && ARCH= OPENSSL_ARCH='linux*' && alpineArch="$(apk --print-arch)"       && case "${alpineArch##*-}" in         x86_64) ARCH='x64' OPENSSL_ARCH=linux-x86_64;;         aarch64) OPENSSL_ARCH=linux-aarch64;;         *) echo "unsupported architecture"; exit 1 ;;       esac     && export GNUPGHOME="$(mktemp -d)"     && set -ex     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do         { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||         { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done   && if [ "$ARCH" = "x64" ]; then     curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && ln -s /usr/local/bin/node /usr/local/bin/nodejs;   else     echo "Building from source"     && apk add --no-cache --virtual .build-deps-full         binutils-gold         g++         gcc         libgcc         linux-headers         make         python3         py-setuptools         rust         cargo     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xf "node-v$NODE_VERSION.tar.xz"     && cd "node-v$NODE_VERSION"     && ./configure     && make -j$(getconf _NPROCESSORS_ONLN) V=     && make install     && apk del .build-deps-full     && cd ..     && rm -Rf "node-v$NODE_VERSION"     && rm "node-v$NODE_VERSION.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt;   fi   && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;   && apk del .build-deps   && node --version   && npm --version   && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:24:06 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 17:24:06 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 17:24:06 GMT
CMD ["node"]
# Thu, 10 Dec 2026 19:29:16 GMT
ENV GOSU_VERSION=1.19
# Thu, 10 Dec 2026 19:29:16 GMT
RUN set -eux; 	apk add --no-cache --virtual .gosu-deps ca-certificates dpkg gnupg; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 19:29:16 GMT
RUN set -eux; 	deluser node; 	rm -rf /home/node; 	addgroup -g 1000 ghost; 	adduser -u 1000 -G ghost -h /home/ghost -s /bin/sh -H -D ghost # buildkit
# Thu, 10 Dec 2026 19:29:16 GMT
ENV GHOST_INSTALL=/home/ghost
# Thu, 10 Dec 2026 19:29:16 GMT
ENV GHOST_CONTENT=/home/ghost/content
# Thu, 10 Dec 2026 19:29:16 GMT
ENV GHOST_VERSION=6.83.0
# Thu, 10 Dec 2026 19:29:16 GMT
ENV GHOST_SOURCE=https://github.com/TryGhost/Ghost/archive/refs/tags/v6.83.0.tar.gz
# Thu, 10 Dec 2026 19:29:16 GMT
ENV GHOST_SOURCE_SHA256=d78480d9e7001d768515e18bf78633001984bd7fe8875c906c54792efd418738
# Thu, 10 Dec 2026 19:29:16 GMT
ENV GHOST_THEME_SOURCE_VERSION=1.7.7
# Thu, 10 Dec 2026 19:29:16 GMT
ENV GHOST_THEME_SOURCE=https://github.com/TryGhost/Source/archive/refs/tags/v1.7.7.tar.gz
# Thu, 10 Dec 2026 19:29:16 GMT
ENV GHOST_THEME_SOURCE_SHA256=cac7a6b0406a73bf62333d53a4955eed88f7ec9713abffd62a974435bd815056
# Thu, 10 Dec 2026 19:30:08 GMT
RUN set -eux; 	preBuild="$(find /root /tmp -mindepth 1 | sort)"; 	buildTmp="$(mktemp -d)"; 	mkdir "$buildTmp/home" "$buildTmp/tmp"; 	export HOME="$buildTmp/home" TMPDIR="$buildTmp/tmp" XDG_CACHE_HOME="$buildTmp/cache" XDG_DATA_HOME="$buildTmp/data" npm_config_cache="$buildTmp/npm"; 		npm install --global --prefix "$buildTmp/corepack" corepack@0.37.0; 	export PATH="$buildTmp/corepack/bin:$PATH"; 	corepack enable --install-directory "$buildTmp/corepack/bin"; 		src=/usr/src/ghost; 	mkdir -p "$src"; 	cd "$src"; 	wget -O ghost.tar.gz "$GHOST_SOURCE"; 	echo "$GHOST_SOURCE_SHA256  ghost.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file ghost.tar.gz --strip-components=1; 	rm ghost.tar.gz; 	[ "$(node -p 'require("./ghost/package.json").version')" = "$GHOST_VERSION" ]; 		themeDir='ghost/content/themes/source'; 	mkdir -p "$themeDir"; 	wget -O source.tar.gz "$GHOST_THEME_SOURCE"; 	echo "$GHOST_THEME_SOURCE_SHA256  source.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file source.tar.gz --strip-components=1 --directory "$themeDir"; 	rm source.tar.gz; 	[ "$(node -p 'require(process.argv[1]).version' "./$themeDir/package.json")" = "$GHOST_THEME_SOURCE_VERSION" ]; 		export pnpm_config_enable_global_virtual_store=false CI=true NX_NO_CLOUD=true NX_DAEMON=false NX_TUI=false HUSKY=0; 		pnpm install --frozen-lockfile --no-runtime; 		pnpm --filter-prod 'ghost^...' --recursive run build; 	pnpm --filter ghost run build:tsc; 	pnpm --filter ghost run build:assets; 	GHOST_BUILD_VERSION="$GHOST_VERSION" pnpm nx run @tryghost/admin:build; 	[ -f ghost/core/built/admin/index.html ]; 	[ -d ghost/core/built/embed-renderer ]; 		pnpm --filter ghost --config.inject-workspace-packages=true deploy --prod "$GHOST_INSTALL"; 		cd /; 	rm -rf "$src" "$buildTmp"; 		cd "$GHOST_INSTALL"; 	node scripts/prune.mts "$GHOST_INSTALL" --profile=image; 		ln -s config.production.json config.development.json; 		mv content content.orig; 	mkdir content; 	[ -f content.orig/themes/source/package.json ]; 		chown -R ghost:ghost "$GHOST_INSTALL"; 		unset HOME TMPDIR; 	newTmp="$(find /tmp -mindepth 1 -maxdepth 1 | grep -vxF "$preBuild" || :)"; 	[ -z "$newTmp" ] || rm -rf $newTmp; 	leftovers="$(find /root /tmp -mindepth 1 | grep -vxF "$preBuild" || :)"; 	if [ -n "$leftovers" ]; then echo >&2 "error: the build left files behind:"; echo >&2 "$leftovers"; exit 1; fi; 		node --version; 	gosu ghost node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Thu, 10 Dec 2026 19:30:08 GMT
ENV NODE_ENV=production
# Thu, 10 Dec 2026 19:30:08 GMT
COPY --chown=ghost:ghost config.production.json /home/ghost/ # buildkit
# Thu, 10 Dec 2026 19:30:08 GMT
RUN set -eux; 	chmod 1777 "$GHOST_CONTENT"; 	cd "$GHOST_INSTALL"; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_VERSION" ]; 	node -e 'JSON.parse(require("fs").readFileSync("config.production.json"))'; 	[ "$(readlink -f config.development.json)" = "$GHOST_INSTALL/config.production.json" ] # buildkit
# Thu, 10 Dec 2026 19:30:08 GMT
WORKDIR /home/ghost
# Thu, 10 Dec 2026 19:30:08 GMT
VOLUME [/home/ghost/content]
# Thu, 10 Dec 2026 19:30:08 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 19:30:08 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 19:30:08 GMT
EXPOSE map[2368/tcp:{}]
# Thu, 10 Dec 2026 19:30:08 GMT
CMD ["node" "index.js"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4eddd44c54e8b76eeb3b86777e06e40afe6eb8bfe97a9a3008615f6e12095dc`  
		Last Modified: Wed, 09 Dec 2026 17:24:21 GMT  
		Size: 59.2 MB (59191923 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6d7c0bf830a5a1438a63954d3bdb82545ab103108b5ed1a516010af703dcba1`  
		Last Modified: Wed, 09 Dec 2026 17:24:19 GMT  
		Size: 442.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d771e9bb25ca60e418ac6a0ff88ea9572c9e96ae812e3107df927f502b129e2`  
		Last Modified: Thu, 10 Dec 2026 19:30:26 GMT  
		Size: 901.0 KB (900998 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de39220eae42f60313ba5350c3fcd0f50f42c6b3264f69b354a248dda353accd`  
		Last Modified: Thu, 10 Dec 2026 19:30:26 GMT  
		Size: 934.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f051fa408b802af46c4709d724a984d9687e9f2ac9a64981ac9a07b6d651edf7`  
		Last Modified: Thu, 10 Dec 2026 19:30:28 GMT  
		Size: 56.5 MB (56481572 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c49db44ac7d34471f29094492850bf32e25d90016a4427d2b7ce72a3cfe8fd3`  
		Last Modified: Thu, 10 Dec 2026 19:30:26 GMT  
		Size: 377.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a29df8da9227d4af47b6aef236967661dd9aea4e2c982b6eb317abcb8bcb1dbe`  
		Last Modified: Thu, 10 Dec 2026 19:30:27 GMT  
		Size: 149.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4719e1668523e38abb6fa13403d71c486393a70f215d4eb29022fe62f5fd6ab`  
		Last Modified: Thu, 10 Dec 2026 19:30:28 GMT  
		Size: 1.8 KB (1826 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6-next-alpine3.24` - unknown; unknown

```console
$ docker pull ghost@sha256:99fa27eb352ad61ea95b436880e0d14eb6d2d35646220ba4cf918c614c9452fc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.6 MB (1580097 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bcaf25ebf8e666803ed44be3d30508fb41c125727c0ea2a2cb487f7cd16bb032`

```dockerfile
```

-	Layers:
	-	`sha256:4c430f691e1d30bbdfb6d5db1a52176502bbb6117625f9e12558460d8aca6259`  
		Last Modified: Thu, 10 Dec 2026 19:30:26 GMT  
		Size: 1.5 MB (1539943 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:eaf3e8f8d82892cfac5c3afa99d3fcf14473bebf0f14d263f850380a5aa853f2`  
		Last Modified: Thu, 10 Dec 2026 19:30:26 GMT  
		Size: 40.2 KB (40154 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:6-next-alpine3.24` - linux; arm64 variant v8

```console
$ docker pull ghost@sha256:a1bda2d8d403cd255b31fd8536cb2f7eefcc85ad40d0930bcbc9495549d98097
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **125.8 MB (125836704 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e488f814fa3d41cbf088ee0789c3fe5a3e86aacfa4c288db97eebe530c198990`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","index.js"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Wed, 09 Dec 2026 18:44:38 GMT
ENV NODE_VERSION=26.15.0
# Wed, 09 Dec 2026 18:44:38 GMT
RUN addgroup -g 1000 node     && adduser -u 1000 -G node -s /bin/sh -D node     && apk add --no-cache         libatomic         libstdc++     && apk add --no-cache --virtual .build-deps         gnupg         curl     && ARCH= OPENSSL_ARCH='linux*' && alpineArch="$(apk --print-arch)"       && case "${alpineArch##*-}" in         x86_64) ARCH='x64' OPENSSL_ARCH=linux-x86_64;;         aarch64) OPENSSL_ARCH=linux-aarch64;;         *) echo "unsupported architecture"; exit 1 ;;       esac     && export GNUPGHOME="$(mktemp -d)"     && set -ex     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do         { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||         { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done   && if [ "$ARCH" = "x64" ]; then     curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && ln -s /usr/local/bin/node /usr/local/bin/nodejs;   else     echo "Building from source"     && apk add --no-cache --virtual .build-deps-full         binutils-gold         g++         gcc         libgcc         linux-headers         make         python3         py-setuptools         rust         cargo     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xf "node-v$NODE_VERSION.tar.xz"     && cd "node-v$NODE_VERSION"     && ./configure     && make -j$(getconf _NPROCESSORS_ONLN) V=     && make install     && apk del .build-deps-full     && cd ..     && rm -Rf "node-v$NODE_VERSION"     && rm "node-v$NODE_VERSION.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt;   fi   && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;   && apk del .build-deps   && node --version   && npm --version   && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 18:44:38 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 18:44:38 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 18:44:38 GMT
CMD ["node"]
# Thu, 10 Dec 2026 20:18:24 GMT
ENV GOSU_VERSION=1.19
# Thu, 10 Dec 2026 20:18:24 GMT
RUN set -eux; 	apk add --no-cache --virtual .gosu-deps ca-certificates dpkg gnupg; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 20:18:24 GMT
RUN set -eux; 	deluser node; 	rm -rf /home/node; 	addgroup -g 1000 ghost; 	adduser -u 1000 -G ghost -h /home/ghost -s /bin/sh -H -D ghost # buildkit
# Thu, 10 Dec 2026 20:18:24 GMT
ENV GHOST_INSTALL=/home/ghost
# Thu, 10 Dec 2026 20:18:24 GMT
ENV GHOST_CONTENT=/home/ghost/content
# Thu, 10 Dec 2026 20:18:24 GMT
ENV GHOST_VERSION=6.83.0
# Thu, 10 Dec 2026 20:18:24 GMT
ENV GHOST_SOURCE=https://github.com/TryGhost/Ghost/archive/refs/tags/v6.83.0.tar.gz
# Thu, 10 Dec 2026 20:18:24 GMT
ENV GHOST_SOURCE_SHA256=d78480d9e7001d768515e18bf78633001984bd7fe8875c906c54792efd418738
# Thu, 10 Dec 2026 20:18:24 GMT
ENV GHOST_THEME_SOURCE_VERSION=1.7.7
# Thu, 10 Dec 2026 20:18:24 GMT
ENV GHOST_THEME_SOURCE=https://github.com/TryGhost/Source/archive/refs/tags/v1.7.7.tar.gz
# Thu, 10 Dec 2026 20:18:24 GMT
ENV GHOST_THEME_SOURCE_SHA256=cac7a6b0406a73bf62333d53a4955eed88f7ec9713abffd62a974435bd815056
# Thu, 10 Dec 2026 20:19:23 GMT
RUN set -eux; 	preBuild="$(find /root /tmp -mindepth 1 | sort)"; 	buildTmp="$(mktemp -d)"; 	mkdir "$buildTmp/home" "$buildTmp/tmp"; 	export HOME="$buildTmp/home" TMPDIR="$buildTmp/tmp" XDG_CACHE_HOME="$buildTmp/cache" XDG_DATA_HOME="$buildTmp/data" npm_config_cache="$buildTmp/npm"; 		npm install --global --prefix "$buildTmp/corepack" corepack@0.37.0; 	export PATH="$buildTmp/corepack/bin:$PATH"; 	corepack enable --install-directory "$buildTmp/corepack/bin"; 		src=/usr/src/ghost; 	mkdir -p "$src"; 	cd "$src"; 	wget -O ghost.tar.gz "$GHOST_SOURCE"; 	echo "$GHOST_SOURCE_SHA256  ghost.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file ghost.tar.gz --strip-components=1; 	rm ghost.tar.gz; 	[ "$(node -p 'require("./ghost/package.json").version')" = "$GHOST_VERSION" ]; 		themeDir='ghost/content/themes/source'; 	mkdir -p "$themeDir"; 	wget -O source.tar.gz "$GHOST_THEME_SOURCE"; 	echo "$GHOST_THEME_SOURCE_SHA256  source.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file source.tar.gz --strip-components=1 --directory "$themeDir"; 	rm source.tar.gz; 	[ "$(node -p 'require(process.argv[1]).version' "./$themeDir/package.json")" = "$GHOST_THEME_SOURCE_VERSION" ]; 		export pnpm_config_enable_global_virtual_store=false CI=true NX_NO_CLOUD=true NX_DAEMON=false NX_TUI=false HUSKY=0; 		pnpm install --frozen-lockfile --no-runtime; 		pnpm --filter-prod 'ghost^...' --recursive run build; 	pnpm --filter ghost run build:tsc; 	pnpm --filter ghost run build:assets; 	GHOST_BUILD_VERSION="$GHOST_VERSION" pnpm nx run @tryghost/admin:build; 	[ -f ghost/core/built/admin/index.html ]; 	[ -d ghost/core/built/embed-renderer ]; 		pnpm --filter ghost --config.inject-workspace-packages=true deploy --prod "$GHOST_INSTALL"; 		cd /; 	rm -rf "$src" "$buildTmp"; 		cd "$GHOST_INSTALL"; 	node scripts/prune.mts "$GHOST_INSTALL" --profile=image; 		ln -s config.production.json config.development.json; 		mv content content.orig; 	mkdir content; 	[ -f content.orig/themes/source/package.json ]; 		chown -R ghost:ghost "$GHOST_INSTALL"; 		unset HOME TMPDIR; 	newTmp="$(find /tmp -mindepth 1 -maxdepth 1 | grep -vxF "$preBuild" || :)"; 	[ -z "$newTmp" ] || rm -rf $newTmp; 	leftovers="$(find /root /tmp -mindepth 1 | grep -vxF "$preBuild" || :)"; 	if [ -n "$leftovers" ]; then echo >&2 "error: the build left files behind:"; echo >&2 "$leftovers"; exit 1; fi; 		node --version; 	gosu ghost node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Thu, 10 Dec 2026 20:19:23 GMT
ENV NODE_ENV=production
# Thu, 10 Dec 2026 20:19:24 GMT
COPY --chown=ghost:ghost config.production.json /home/ghost/ # buildkit
# Thu, 10 Dec 2026 20:19:24 GMT
RUN set -eux; 	chmod 1777 "$GHOST_CONTENT"; 	cd "$GHOST_INSTALL"; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_VERSION" ]; 	node -e 'JSON.parse(require("fs").readFileSync("config.production.json"))'; 	[ "$(readlink -f config.development.json)" = "$GHOST_INSTALL/config.production.json" ] # buildkit
# Thu, 10 Dec 2026 20:19:24 GMT
WORKDIR /home/ghost
# Thu, 10 Dec 2026 20:19:24 GMT
VOLUME [/home/ghost/content]
# Thu, 10 Dec 2026 20:19:24 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 20:19:24 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 20:19:24 GMT
EXPOSE map[2368/tcp:{}]
# Thu, 10 Dec 2026 20:19:24 GMT
CMD ["node" "index.js"]
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d3dc208ba784127c1569d245df1d3fb3d38dc9176b3b9ee7b20083a50438364`  
		Last Modified: Wed, 09 Dec 2026 18:44:57 GMT  
		Size: 63.8 MB (63836640 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff88c14cc433b5594d7e27ac4a744c04a759fc63cf24ce98d32cdab996c02e7b`  
		Last Modified: Wed, 09 Dec 2026 18:44:54 GMT  
		Size: 445.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c116d6912d46f935d4912a827b359a45c2c823ba32b15a4543a53ea5a399727e`  
		Last Modified: Thu, 10 Dec 2026 20:19:46 GMT  
		Size: 853.8 KB (853758 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c3b090c419e9a99ce916ab21e29d6038dc9e4af81663f0097eea658c2cfe9433`  
		Last Modified: Thu, 10 Dec 2026 20:19:46 GMT  
		Size: 935.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5b48d379acd8ce6a7c144a1839cea99df62d7da0ce162b7809b947e6dc17632`  
		Last Modified: Thu, 10 Dec 2026 20:19:48 GMT  
		Size: 57.0 MB (56951945 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:853c3f6c31a2cdfcc0092a9ec0ef3afbbad71139d0130ed1f413bfe68b39d387`  
		Last Modified: Thu, 10 Dec 2026 20:19:46 GMT  
		Size: 378.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:50f1e6f9acef9902f6647674310859918ed4ba1b2789f6ab8227e8afd571efea`  
		Last Modified: Thu, 10 Dec 2026 20:19:48 GMT  
		Size: 148.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ae4932100702ffb57be7a30838d9d68ce53ad7f72980760115bb7aaeaa965a04`  
		Last Modified: Thu, 10 Dec 2026 20:19:48 GMT  
		Size: 1.8 KB (1828 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6-next-alpine3.24` - unknown; unknown

```console
$ docker pull ghost@sha256:0b90ef05c8fa91f1fcac6c90cda6e72cc5dab4ee36474ee5db147e9e1d70bc25
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.6 MB (1579778 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fd4bd2fb1eef6d15a167baf8aae231331bcd59f91728479ea71b66562b7ac756`

```dockerfile
```

-	Layers:
	-	`sha256:f94c43b416a358a7b73616c942de26846a6ff5bd58dd49ded82aa947d3ecd59a`  
		Last Modified: Thu, 10 Dec 2026 20:19:46 GMT  
		Size: 1.5 MB (1539427 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:104ee735375f24c14db001d05c6a64249deb92b9cab16f103d2c6cec42931185`  
		Last Modified: Thu, 10 Dec 2026 20:19:46 GMT  
		Size: 40.4 KB (40351 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:6-next-trixie`

```console
$ docker pull ghost@sha256:f0ae7d6f2898fcfa8db882b7f3ac5a2bf40e1744d00d158f790995fdcd32384d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ghost:6-next-trixie` - linux; amd64

```console
$ docker pull ghost@sha256:6a4f5f8e86282ad7004c34e1d7cb4054df89db01a12b40e5b2048ac1d76ca2a2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **148.5 MB (148480464 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c7aef83a32da4f99a3c7ababffb1ee607421535560967cf3d90e86474d369b70`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Wed, 09 Dec 2026 17:24:22 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Wed, 09 Dec 2026 17:24:44 GMT
ENV NODE_VERSION=26.15.0
# Wed, 09 Dec 2026 17:24:44 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       s390x) ARCH='s390x' OPENSSL_ARCH='linux*-s390x';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:24:44 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 17:24:44 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 17:24:44 GMT
CMD ["node"]
# Thu, 10 Dec 2026 19:29:18 GMT
ENV GOSU_VERSION=1.19
# Thu, 10 Dec 2026 19:29:18 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-mark manual ca-certificates > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 19:29:18 GMT
RUN set -eux; 	deluser node; 	rm -rf /home/node; 	groupadd --gid 1000 ghost; 	useradd --uid 1000 --gid 1000 --home-dir /home/ghost --no-create-home --shell /bin/bash ghost # buildkit
# Thu, 10 Dec 2026 19:29:18 GMT
ENV GHOST_INSTALL=/home/ghost
# Thu, 10 Dec 2026 19:29:18 GMT
ENV GHOST_CONTENT=/home/ghost/content
# Thu, 10 Dec 2026 19:29:18 GMT
ENV GHOST_VERSION=6.83.0
# Thu, 10 Dec 2026 19:29:18 GMT
ENV GHOST_SOURCE=https://github.com/TryGhost/Ghost/archive/refs/tags/v6.83.0.tar.gz
# Thu, 10 Dec 2026 19:29:18 GMT
ENV GHOST_SOURCE_SHA256=d78480d9e7001d768515e18bf78633001984bd7fe8875c906c54792efd418738
# Thu, 10 Dec 2026 19:29:18 GMT
ENV GHOST_THEME_SOURCE_VERSION=1.7.7
# Thu, 10 Dec 2026 19:29:18 GMT
ENV GHOST_THEME_SOURCE=https://github.com/TryGhost/Source/archive/refs/tags/v1.7.7.tar.gz
# Thu, 10 Dec 2026 19:29:18 GMT
ENV GHOST_THEME_SOURCE_SHA256=cac7a6b0406a73bf62333d53a4955eed88f7ec9713abffd62a974435bd815056
# Thu, 10 Dec 2026 19:30:20 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates wget; 		preBuild="$(find /root /tmp -mindepth 1 | sort)"; 	buildTmp="$(mktemp -d)"; 	mkdir "$buildTmp/home" "$buildTmp/tmp"; 	export HOME="$buildTmp/home" TMPDIR="$buildTmp/tmp" XDG_CACHE_HOME="$buildTmp/cache" XDG_DATA_HOME="$buildTmp/data" npm_config_cache="$buildTmp/npm"; 		npm install --global --prefix "$buildTmp/corepack" corepack@0.37.0; 	export PATH="$buildTmp/corepack/bin:$PATH"; 	corepack enable --install-directory "$buildTmp/corepack/bin"; 		src=/usr/src/ghost; 	mkdir -p "$src"; 	cd "$src"; 	wget -O ghost.tar.gz "$GHOST_SOURCE"; 	echo "$GHOST_SOURCE_SHA256  ghost.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file ghost.tar.gz --strip-components=1; 	rm ghost.tar.gz; 	[ "$(node -p 'require("./ghost/package.json").version')" = "$GHOST_VERSION" ]; 		themeDir='ghost/content/themes/source'; 	mkdir -p "$themeDir"; 	wget -O source.tar.gz "$GHOST_THEME_SOURCE"; 	echo "$GHOST_THEME_SOURCE_SHA256  source.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file source.tar.gz --strip-components=1 --directory "$themeDir"; 	rm source.tar.gz; 	[ "$(node -p 'require(process.argv[1]).version' "./$themeDir/package.json")" = "$GHOST_THEME_SOURCE_VERSION" ]; 		export pnpm_config_enable_global_virtual_store=false CI=true NX_NO_CLOUD=true NX_DAEMON=false NX_TUI=false HUSKY=0; 		pnpm install --frozen-lockfile --no-runtime; 		pnpm --filter-prod 'ghost^...' --recursive run build; 	pnpm --filter ghost run build:tsc; 	pnpm --filter ghost run build:assets; 	GHOST_BUILD_VERSION="$GHOST_VERSION" pnpm nx run @tryghost/admin:build; 	[ -f ghost/core/built/admin/index.html ]; 	[ -d ghost/core/built/embed-renderer ]; 		pnpm --filter ghost --config.inject-workspace-packages=true deploy --prod "$GHOST_INSTALL"; 		cd /; 	rm -rf "$src" "$buildTmp"; 		cd "$GHOST_INSTALL"; 	node scripts/prune.mts "$GHOST_INSTALL" --profile=image; 		ln -s config.production.json config.development.json; 		mv content content.orig; 	mkdir content; 	[ -f content.orig/themes/source/package.json ]; 		chown -R ghost:ghost "$GHOST_INSTALL"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		unset HOME TMPDIR; 	newTmp="$(find /tmp -mindepth 1 -maxdepth 1 | grep -vxF "$preBuild" || :)"; 	[ -z "$newTmp" ] || rm -rf $newTmp; 	leftovers="$(find /root /tmp -mindepth 1 | grep -vxF "$preBuild" || :)"; 	if [ -n "$leftovers" ]; then echo >&2 "error: the build left files behind:"; echo >&2 "$leftovers"; exit 1; fi; 		node --version; 	gosu ghost node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Thu, 10 Dec 2026 19:30:20 GMT
ENV NODE_ENV=production
# Thu, 10 Dec 2026 19:30:20 GMT
COPY --chown=ghost:ghost config.production.json /home/ghost/ # buildkit
# Thu, 10 Dec 2026 19:30:20 GMT
RUN set -eux; 	chmod 1777 "$GHOST_CONTENT"; 	cd "$GHOST_INSTALL"; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_VERSION" ]; 	node -e 'JSON.parse(require("fs").readFileSync("config.production.json"))'; 	[ "$(readlink -f config.development.json)" = "$GHOST_INSTALL/config.production.json" ] # buildkit
# Thu, 10 Dec 2026 19:30:20 GMT
WORKDIR /home/ghost
# Thu, 10 Dec 2026 19:30:20 GMT
VOLUME [/home/ghost/content]
# Thu, 10 Dec 2026 19:30:20 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 19:30:20 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 19:30:20 GMT
EXPOSE map[2368/tcp:{}]
# Thu, 10 Dec 2026 19:30:20 GMT
CMD ["node" "index.js"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6f7f5bb49fcfebe8508ca4d64985af88ee0a00a900231b56f20ab2884e38acd1`  
		Last Modified: Wed, 09 Dec 2026 17:24:59 GMT  
		Size: 3.3 KB (3308 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ee02a3b7c47c7722a7c9776c95f4d6bfe10d6da3a202709cf9b4d2bf9b4297f`  
		Last Modified: Wed, 09 Dec 2026 17:25:02 GMT  
		Size: 60.0 MB (59956244 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d164993d51b2b1a1190534ab2b501cdc94f208c0d1915fbc7ab35fcfcbf26b32`  
		Last Modified: Wed, 09 Dec 2026 17:24:59 GMT  
		Size: 443.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a39fabdde5a61973563777c05e1c50db8c5fc64411c751871d4efde207a1972a`  
		Last Modified: Thu, 10 Dec 2026 19:30:41 GMT  
		Size: 2.1 MB (2075443 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f795b9bfdb7aa80dd11359acb1784b4d8995ae5f1429dbc1959f9e38b4ae8ca5`  
		Last Modified: Thu, 10 Dec 2026 19:30:41 GMT  
		Size: 1.2 KB (1243 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ccf43de707f3a34d51af3c54617313325151e2e7ae44ef584b5cbfbd024830ec`  
		Last Modified: Thu, 10 Dec 2026 19:30:42 GMT  
		Size: 56.6 MB (56599215 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:21c848cf6be425456e3b18db783b08fde1c277d57355e44929987fbdcb75ec1c`  
		Last Modified: Thu, 10 Dec 2026 19:30:41 GMT  
		Size: 378.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:874daff06d032d10fcf9f3fe6413869a209f81d1a4837bd85b1334c02d001108`  
		Last Modified: Thu, 10 Dec 2026 19:30:42 GMT  
		Size: 148.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55de00855af68d636b1db4ed028d7ee6375aab41f72bafd8c59e558ccd3e25bd`  
		Last Modified: Thu, 10 Dec 2026 19:30:42 GMT  
		Size: 1.8 KB (1828 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6-next-trixie` - unknown; unknown

```console
$ docker pull ghost@sha256:a8ea319fc8efa8cefadb3f962ae63c4478359170124be06e225216b7810c3432
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.6 MB (3606652 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3eeea1e27d3d3a54768fa422689fc39586f8487e2ba9f178baa4316d8930fd6b`

```dockerfile
```

-	Layers:
	-	`sha256:758e8853635bb62c89d7921587329bb45c16b555590962333d8176bda6751d3b`  
		Last Modified: Thu, 10 Dec 2026 19:30:41 GMT  
		Size: 3.6 MB (3562651 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6782547b7db27a61fffbbe53ecbf1c5de0a23e7aa2538bdd642a76e58861af6f`  
		Last Modified: Thu, 10 Dec 2026 19:30:41 GMT  
		Size: 44.0 KB (44001 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:6-next-trixie` - linux; arm64 variant v8

```console
$ docker pull ghost@sha256:d720e976dd0ddbeba33063627018a52b7c8729924cc0f378a0c085b1c3fbb6a0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **148.9 MB (148905080 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ac4e78859c01c88589fe1fdaab6fed5b2ba0e54768842cec697beb0780a9b9de`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Wed, 09 Dec 2026 17:23:29 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Wed, 09 Dec 2026 17:23:52 GMT
ENV NODE_VERSION=26.15.0
# Wed, 09 Dec 2026 17:23:52 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       s390x) ARCH='s390x' OPENSSL_ARCH='linux*-s390x';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:23:52 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 17:23:52 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 17:23:52 GMT
CMD ["node"]
# Thu, 10 Dec 2026 20:18:29 GMT
ENV GOSU_VERSION=1.19
# Thu, 10 Dec 2026 20:18:29 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-mark manual ca-certificates > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 20:18:29 GMT
RUN set -eux; 	deluser node; 	rm -rf /home/node; 	groupadd --gid 1000 ghost; 	useradd --uid 1000 --gid 1000 --home-dir /home/ghost --no-create-home --shell /bin/bash ghost # buildkit
# Thu, 10 Dec 2026 20:18:29 GMT
ENV GHOST_INSTALL=/home/ghost
# Thu, 10 Dec 2026 20:18:29 GMT
ENV GHOST_CONTENT=/home/ghost/content
# Thu, 10 Dec 2026 20:18:29 GMT
ENV GHOST_VERSION=6.83.0
# Thu, 10 Dec 2026 20:18:29 GMT
ENV GHOST_SOURCE=https://github.com/TryGhost/Ghost/archive/refs/tags/v6.83.0.tar.gz
# Thu, 10 Dec 2026 20:18:29 GMT
ENV GHOST_SOURCE_SHA256=d78480d9e7001d768515e18bf78633001984bd7fe8875c906c54792efd418738
# Thu, 10 Dec 2026 20:18:29 GMT
ENV GHOST_THEME_SOURCE_VERSION=1.7.7
# Thu, 10 Dec 2026 20:18:29 GMT
ENV GHOST_THEME_SOURCE=https://github.com/TryGhost/Source/archive/refs/tags/v1.7.7.tar.gz
# Thu, 10 Dec 2026 20:18:29 GMT
ENV GHOST_THEME_SOURCE_SHA256=cac7a6b0406a73bf62333d53a4955eed88f7ec9713abffd62a974435bd815056
# Thu, 10 Dec 2026 20:19:33 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates wget; 		preBuild="$(find /root /tmp -mindepth 1 | sort)"; 	buildTmp="$(mktemp -d)"; 	mkdir "$buildTmp/home" "$buildTmp/tmp"; 	export HOME="$buildTmp/home" TMPDIR="$buildTmp/tmp" XDG_CACHE_HOME="$buildTmp/cache" XDG_DATA_HOME="$buildTmp/data" npm_config_cache="$buildTmp/npm"; 		npm install --global --prefix "$buildTmp/corepack" corepack@0.37.0; 	export PATH="$buildTmp/corepack/bin:$PATH"; 	corepack enable --install-directory "$buildTmp/corepack/bin"; 		src=/usr/src/ghost; 	mkdir -p "$src"; 	cd "$src"; 	wget -O ghost.tar.gz "$GHOST_SOURCE"; 	echo "$GHOST_SOURCE_SHA256  ghost.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file ghost.tar.gz --strip-components=1; 	rm ghost.tar.gz; 	[ "$(node -p 'require("./ghost/package.json").version')" = "$GHOST_VERSION" ]; 		themeDir='ghost/content/themes/source'; 	mkdir -p "$themeDir"; 	wget -O source.tar.gz "$GHOST_THEME_SOURCE"; 	echo "$GHOST_THEME_SOURCE_SHA256  source.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file source.tar.gz --strip-components=1 --directory "$themeDir"; 	rm source.tar.gz; 	[ "$(node -p 'require(process.argv[1]).version' "./$themeDir/package.json")" = "$GHOST_THEME_SOURCE_VERSION" ]; 		export pnpm_config_enable_global_virtual_store=false CI=true NX_NO_CLOUD=true NX_DAEMON=false NX_TUI=false HUSKY=0; 		pnpm install --frozen-lockfile --no-runtime; 		pnpm --filter-prod 'ghost^...' --recursive run build; 	pnpm --filter ghost run build:tsc; 	pnpm --filter ghost run build:assets; 	GHOST_BUILD_VERSION="$GHOST_VERSION" pnpm nx run @tryghost/admin:build; 	[ -f ghost/core/built/admin/index.html ]; 	[ -d ghost/core/built/embed-renderer ]; 		pnpm --filter ghost --config.inject-workspace-packages=true deploy --prod "$GHOST_INSTALL"; 		cd /; 	rm -rf "$src" "$buildTmp"; 		cd "$GHOST_INSTALL"; 	node scripts/prune.mts "$GHOST_INSTALL" --profile=image; 		ln -s config.production.json config.development.json; 		mv content content.orig; 	mkdir content; 	[ -f content.orig/themes/source/package.json ]; 		chown -R ghost:ghost "$GHOST_INSTALL"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		unset HOME TMPDIR; 	newTmp="$(find /tmp -mindepth 1 -maxdepth 1 | grep -vxF "$preBuild" || :)"; 	[ -z "$newTmp" ] || rm -rf $newTmp; 	leftovers="$(find /root /tmp -mindepth 1 | grep -vxF "$preBuild" || :)"; 	if [ -n "$leftovers" ]; then echo >&2 "error: the build left files behind:"; echo >&2 "$leftovers"; exit 1; fi; 		node --version; 	gosu ghost node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Thu, 10 Dec 2026 20:19:33 GMT
ENV NODE_ENV=production
# Thu, 10 Dec 2026 20:19:33 GMT
COPY --chown=ghost:ghost config.production.json /home/ghost/ # buildkit
# Thu, 10 Dec 2026 20:19:33 GMT
RUN set -eux; 	chmod 1777 "$GHOST_CONTENT"; 	cd "$GHOST_INSTALL"; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_VERSION" ]; 	node -e 'JSON.parse(require("fs").readFileSync("config.production.json"))'; 	[ "$(readlink -f config.development.json)" = "$GHOST_INSTALL/config.production.json" ] # buildkit
# Thu, 10 Dec 2026 20:19:33 GMT
WORKDIR /home/ghost
# Thu, 10 Dec 2026 20:19:33 GMT
VOLUME [/home/ghost/content]
# Thu, 10 Dec 2026 20:19:33 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 20:19:33 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 20:19:33 GMT
EXPOSE map[2368/tcp:{}]
# Thu, 10 Dec 2026 20:19:33 GMT
CMD ["node" "index.js"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:428cea4ca6d1d895f3c950d70fc5f20ca1b2be9e5371cd363d2c88c206898740`  
		Last Modified: Wed, 09 Dec 2026 17:24:08 GMT  
		Size: 3.3 KB (3313 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a4f8f92a169592b4c21a3544f3bd0195be4414717abe09953fac5a3777636e9`  
		Last Modified: Wed, 09 Dec 2026 17:24:10 GMT  
		Size: 59.8 MB (59824380 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:01d87699a5baa01ed2059cd3b365e19cef7088139445c7c63ee15173308d7181`  
		Last Modified: Wed, 09 Dec 2026 17:24:08 GMT  
		Size: 446.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84a7627e016c1c120340abd1fd677752b84623b8ac955ac0309718dfc7af88ce`  
		Last Modified: Thu, 10 Dec 2026 20:19:59 GMT  
		Size: 2.0 MB (2010588 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7dcee769c45d06cbb99e98c45cd8efd8b2be491750916597a02b99657142c8e5`  
		Last Modified: Thu, 10 Dec 2026 20:19:59 GMT  
		Size: 1.2 KB (1243 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0778fdc1ab781fa0ea92557d79421b1a3db8d0e13edef98ae8b08ff7cba7c0b2`  
		Last Modified: Thu, 10 Dec 2026 20:20:01 GMT  
		Size: 56.9 MB (56864688 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:00c74e3f4ce78ac58ffeee17692213ab559268606522b3dcd619740d37448665`  
		Last Modified: Thu, 10 Dec 2026 20:19:59 GMT  
		Size: 378.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc6b99e8a1fe711990d2613df70b8513670c4921b90d26afa3d02de95395ca68`  
		Last Modified: Thu, 10 Dec 2026 20:20:00 GMT  
		Size: 147.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24113e048dc2cafe6ceca99579a876b032b9fbe5b3fadbf5e0ed09c7a5403d81`  
		Last Modified: Thu, 10 Dec 2026 20:20:00 GMT  
		Size: 1.8 KB (1831 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6-next-trixie` - unknown; unknown

```console
$ docker pull ghost@sha256:e3466ccbe468b953390b598fe9f05f55bbb448cc9fd8165f3842837a117a2c3d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.6 MB (3607178 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2c5e3f79bc6de842db876e85f452c2614608c211ee3881690bfc748428ab4e3d`

```dockerfile
```

-	Layers:
	-	`sha256:d1633163145072fca2b88dd62a06611b17c25993f7ada34d340a86de2d05e0a3`  
		Last Modified: Thu, 10 Dec 2026 20:19:59 GMT  
		Size: 3.6 MB (3562980 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8e6e0837ea2f404070513d5549e25072689760e06227f786f6d8ca08f3877835`  
		Last Modified: Thu, 10 Dec 2026 20:19:59 GMT  
		Size: 44.2 KB (44198 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:6.83`

```console
$ docker pull ghost@sha256:1f3545a63dfe20096963b93d7afd12ac6eae06c8db6381ca30b90391928e9f0c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ghost:6.83` - linux; amd64

```console
$ docker pull ghost@sha256:504880b038fd6b89e50e6556449590bc3612a6c7aa5555fa81f35135610b1d01
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **219.6 MB (219642371 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:85c74556d5a28f73a3e0143fa44fa0cbd1562b98a4c1ba683782a4b6293978a2`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Wed, 09 Dec 2026 17:25:08 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Wed, 09 Dec 2026 17:25:29 GMT
ENV NODE_VERSION=22.24.0
# Wed, 09 Dec 2026 17:25:29 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       armhf) ARCH='armv7l' OPENSSL_ARCH='linux-armv4';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:25:29 GMT
ENV YARN_VERSION=1.22.22
# Wed, 09 Dec 2026 17:25:41 GMT
RUN set -ex   && savedAptMark="$(apt-mark showmanual)"   && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr --no-install-recommends   && rm -rf /var/lib/apt/lists/*   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apt-mark auto '.*' > /dev/null   && { [ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; }   && find /usr/local -type f -executable -exec ldd '{}' ';'     | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'     | sort -u     | xargs -r dpkg-query --search     | cut -d: -f1     | sort -u     | xargs -r apt-mark manual   && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false   && yarn --version   && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:25:41 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 17:25:41 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 17:25:41 GMT
CMD ["node"]
# Thu, 10 Dec 2026 19:29:20 GMT
ENV GOSU_VERSION=1.19
# Thu, 10 Dec 2026 19:29:20 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 19:29:20 GMT
ENV NODE_ENV=production
# Thu, 10 Dec 2026 19:29:20 GMT
ENV GHOST_CLI_VERSION=1.35.1
# Thu, 10 Dec 2026 19:29:20 GMT
ENV GHOST_CLI_SHA=018b09f41429cdc37ba1abbe2f70081ed6053c99
# Thu, 10 Dec 2026 19:29:20 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Thu, 10 Dec 2026 19:29:34 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Thu, 10 Dec 2026 19:29:34 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Thu, 10 Dec 2026 19:29:34 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Thu, 10 Dec 2026 19:29:34 GMT
ENV GHOST_VERSION=6.83.0
# Thu, 10 Dec 2026 19:30:07 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends g++ make python3; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Thu, 10 Dec 2026 19:30:07 GMT
WORKDIR /var/lib/ghost
# Thu, 10 Dec 2026 19:30:07 GMT
VOLUME [/var/lib/ghost/content]
# Thu, 10 Dec 2026 19:30:07 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 19:30:07 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 19:30:07 GMT
EXPOSE map[2368/tcp:{}]
# Thu, 10 Dec 2026 19:30:07 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:113023ab6545606ccc0fcf29598f6665fa4aaa13b1aaecdb10e3fcdf9ac840d5`  
		Last Modified: Wed, 09 Dec 2026 17:25:55 GMT  
		Size: 3.3 KB (3312 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7b4a092553c14a2eae49a3208c5837b7ab0098e5972998e626cc438149f4f83d`  
		Last Modified: Wed, 09 Dec 2026 17:25:57 GMT  
		Size: 50.0 MB (50003103 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6eed964225b62fcb4e68304a67925c25f0d7097b5bf171b966b7b4df3792b979`  
		Last Modified: Wed, 09 Dec 2026 17:25:55 GMT  
		Size: 1.7 MB (1713069 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:71b5e3e9b03795687c571302d377aae0a55313ccb8323bcbb42a7ca27aeb070c`  
		Last Modified: Wed, 09 Dec 2026 17:25:55 GMT  
		Size: 448.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bed064274a6a1ba4d02174e0220993d1cbfe8ba4f5fed9f56828fe65dbe00c4f`  
		Last Modified: Thu, 10 Dec 2026 19:30:46 GMT  
		Size: 1.2 MB (1247985 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5c82e3640d443c00e1ae9f43c293cc447d248bc341424a6c0adebef4814b522d`  
		Last Modified: Thu, 10 Dec 2026 19:30:47 GMT  
		Size: 10.8 MB (10814459 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:58f27923b6b0772de61d8be57746370c344218d238f24b19c7d1073b255a3aea`  
		Last Modified: Thu, 10 Dec 2026 19:30:50 GMT  
		Size: 127.6 MB (127611464 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e3ac34fa8b0fe5101c75e5354712bd4a5a3110b85b2be926d83dcd49c5ca7355`  
		Last Modified: Thu, 10 Dec 2026 19:30:46 GMT  
		Size: 539.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6.83` - unknown; unknown

```console
$ docker pull ghost@sha256:945af86868e5089c4eb68be56b9a2bbade2aec78a72807659944c1c3ae3a0dd3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4271713 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7eaf259e2a7601542c46d2a08f9d037085f3a9baa8528ca0bca1617383b571b1`

```dockerfile
```

-	Layers:
	-	`sha256:1d5ef70d824ad37bf9d58b994cf203998df0c79da7c4c03e570aba485df5b1f6`  
		Last Modified: Thu, 10 Dec 2026 19:30:47 GMT  
		Size: 4.2 MB (4237026 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:29dfdc37541d409d4a73fe2fb09e0ce0c0200720c47ec6a9120331a566565dec`  
		Last Modified: Thu, 10 Dec 2026 19:30:46 GMT  
		Size: 34.7 KB (34687 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:6.83` - linux; arm variant v7

```console
$ docker pull ghost@sha256:891c9dbd2d4752d1a79e326768504ad18cd947c4603338f4147bacb2df2b38f2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **217.5 MB (217489074 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:406fff662969dcd3a43043cdd3d13440a6124d3878048ab982c1a38db96489ed`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1795392000'
# Wed, 09 Dec 2026 17:25:08 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Wed, 09 Dec 2026 17:25:31 GMT
ENV NODE_VERSION=22.24.0
# Wed, 09 Dec 2026 17:25:31 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       armhf) ARCH='armv7l' OPENSSL_ARCH='linux-armv4';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:25:31 GMT
ENV YARN_VERSION=1.22.22
# Wed, 09 Dec 2026 17:25:44 GMT
RUN set -ex   && savedAptMark="$(apt-mark showmanual)"   && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr --no-install-recommends   && rm -rf /var/lib/apt/lists/*   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apt-mark auto '.*' > /dev/null   && { [ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; }   && find /usr/local -type f -executable -exec ldd '{}' ';'     | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'     | sort -u     | xargs -r dpkg-query --search     | cut -d: -f1     | sort -u     | xargs -r apt-mark manual   && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false   && yarn --version   && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:25:44 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 17:25:44 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 17:25:44 GMT
CMD ["node"]
# Thu, 10 Dec 2026 19:30:54 GMT
ENV GOSU_VERSION=1.19
# Thu, 10 Dec 2026 19:30:54 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 19:30:54 GMT
ENV NODE_ENV=production
# Thu, 10 Dec 2026 19:30:54 GMT
ENV GHOST_CLI_VERSION=1.35.1
# Thu, 10 Dec 2026 19:30:54 GMT
ENV GHOST_CLI_SHA=018b09f41429cdc37ba1abbe2f70081ed6053c99
# Thu, 10 Dec 2026 19:30:54 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Thu, 10 Dec 2026 19:31:14 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Thu, 10 Dec 2026 19:31:14 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Thu, 10 Dec 2026 19:31:14 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Thu, 10 Dec 2026 19:31:14 GMT
ENV GHOST_VERSION=6.83.0
# Thu, 10 Dec 2026 19:31:57 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends g++ make python3; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Thu, 10 Dec 2026 19:31:57 GMT
WORKDIR /var/lib/ghost
# Thu, 10 Dec 2026 19:31:57 GMT
VOLUME [/var/lib/ghost/content]
# Thu, 10 Dec 2026 19:31:57 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 19:31:57 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 19:31:57 GMT
EXPOSE map[2368/tcp:{}]
# Thu, 10 Dec 2026 19:31:57 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:dbe4636f037e07987ed4c9269c75a4aa8678e0b031a1905bc2239bdd57cdf136`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 24.0 MB (23961330 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad2cc1b5745a08b0f1fd0be503d92d0eccf59f9d25506a689cf0fa6869b26324`  
		Last Modified: Wed, 09 Dec 2026 17:25:57 GMT  
		Size: 3.3 KB (3309 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:983448ba72a64d56c726b1a2a81ae45ee1ef375df4e234aefcff39d41ed6e1a1`  
		Last Modified: Wed, 09 Dec 2026 17:25:59 GMT  
		Size: 44.6 MB (44613348 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:94d847e5516e5becc6ebd6740ff964ceef4a20971db1dfc9d4a22aebe6d483fe`  
		Last Modified: Wed, 09 Dec 2026 17:25:58 GMT  
		Size: 1.7 MB (1713193 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd9551215a38153cb1f561da21eda4eeda24d4bbc4b7eafd5047b9de9505fa1b`  
		Last Modified: Wed, 09 Dec 2026 17:25:57 GMT  
		Size: 449.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bb959cf529e1b60d6d0660ae1f5cf2ad60b0812ca07ecc86dceabd24bb1625fa`  
		Last Modified: Thu, 10 Dec 2026 19:32:37 GMT  
		Size: 1.2 MB (1214822 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fd6cde820f023213f9548a246600530ec90e752245cbd7312d376a00872c99ad`  
		Last Modified: Thu, 10 Dec 2026 19:32:37 GMT  
		Size: 17.8 MB (17756033 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24b83f6de6595f32ff0388a85dcafb121c4759a5e6e9f4a93db2d8b215a18869`  
		Last Modified: Thu, 10 Dec 2026 19:32:39 GMT  
		Size: 128.2 MB (128226017 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bcc6c433b78a2e80e56e7dbdf272051916e46fbd19c1b392d1070babc56b4a0f`  
		Last Modified: Thu, 10 Dec 2026 19:32:37 GMT  
		Size: 541.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6.83` - unknown; unknown

```console
$ docker pull ghost@sha256:8f9fa7ff34ca2decd15fe79ca8af2da40bc4795e53a2b3624e010ba0f7d15d2b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4308184 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a27c5cecb46984be192082a2db4bb8595df2e873891b6649802dc74ce9e8534a`

```dockerfile
```

-	Layers:
	-	`sha256:8e23adb2c1750d7d506bb04ff60bb8d2b718747d73db420475209c9b82893644`  
		Last Modified: Thu, 10 Dec 2026 19:32:37 GMT  
		Size: 4.3 MB (4273358 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:613b8f178572a606da6437e0c324f315e4d3187f73e6cc48832b9bb7882d9171`  
		Last Modified: Thu, 10 Dec 2026 19:32:36 GMT  
		Size: 34.8 KB (34826 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:6.83` - linux; arm64 variant v8

```console
$ docker pull ghost@sha256:3841467d24b3ab024d7337a255a5015ab629a1ddf81cc63c33da9120a9e35c5d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **219.8 MB (219770698 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fc633ef6e382a63ce6d2d1527ac5535392a2336ac6f2a957de19f0345bee09c7`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Wed, 09 Dec 2026 17:24:17 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Wed, 09 Dec 2026 17:25:29 GMT
ENV NODE_VERSION=22.24.0
# Wed, 09 Dec 2026 17:25:29 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       armhf) ARCH='armv7l' OPENSSL_ARCH='linux-armv4';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:25:29 GMT
ENV YARN_VERSION=1.22.22
# Wed, 09 Dec 2026 17:25:40 GMT
RUN set -ex   && savedAptMark="$(apt-mark showmanual)"   && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr --no-install-recommends   && rm -rf /var/lib/apt/lists/*   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apt-mark auto '.*' > /dev/null   && { [ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; }   && find /usr/local -type f -executable -exec ldd '{}' ';'     | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'     | sort -u     | xargs -r dpkg-query --search     | cut -d: -f1     | sort -u     | xargs -r apt-mark manual   && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false   && yarn --version   && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:25:40 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 17:25:40 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 17:25:40 GMT
CMD ["node"]
# Thu, 10 Dec 2026 20:18:16 GMT
ENV GOSU_VERSION=1.19
# Thu, 10 Dec 2026 20:18:16 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 20:18:16 GMT
ENV NODE_ENV=production
# Thu, 10 Dec 2026 20:18:16 GMT
ENV GHOST_CLI_VERSION=1.35.1
# Thu, 10 Dec 2026 20:18:16 GMT
ENV GHOST_CLI_SHA=018b09f41429cdc37ba1abbe2f70081ed6053c99
# Thu, 10 Dec 2026 20:18:16 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Thu, 10 Dec 2026 20:18:30 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Thu, 10 Dec 2026 20:18:30 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Thu, 10 Dec 2026 20:18:30 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Thu, 10 Dec 2026 20:18:30 GMT
ENV GHOST_VERSION=6.83.0
# Thu, 10 Dec 2026 20:19:02 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends g++ make python3; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Thu, 10 Dec 2026 20:19:02 GMT
WORKDIR /var/lib/ghost
# Thu, 10 Dec 2026 20:19:02 GMT
VOLUME [/var/lib/ghost/content]
# Thu, 10 Dec 2026 20:19:02 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 20:19:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 20:19:02 GMT
EXPOSE map[2368/tcp:{}]
# Thu, 10 Dec 2026 20:19:02 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:7f1aa0b5c351d0542b2066749ed47608e5873bcdd1fd14f4df6f0a05cac02f8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:09 GMT  
		Size: 28.1 MB (28144305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9f1a07190f7789b122aeeadea082a17594e185e4b6bae305aeebb7c64f9fefbf`  
		Last Modified: Wed, 09 Dec 2026 17:25:02 GMT  
		Size: 3.3 KB (3306 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:554cc9c9e5e90c368e66d57d56486b797934001b3f96ba29d6d42e28f32c2d66`  
		Last Modified: Wed, 09 Dec 2026 17:25:57 GMT  
		Size: 50.0 MB (50036354 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48f3ae953b87f8924b2da80c24ff9f34f2c3afaf79a6c6c5cf8b9b259bf940d4`  
		Last Modified: Wed, 09 Dec 2026 17:25:55 GMT  
		Size: 1.7 MB (1713005 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5f81229bf5eee445a8ea39a34f37c04afd2fcba7268570b9d6787a02d2d50027`  
		Last Modified: Wed, 09 Dec 2026 17:25:55 GMT  
		Size: 446.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7e16d362278e99dd685aa082f750f99e4e345fc18012f50897134ea343ddb876`  
		Last Modified: Thu, 10 Dec 2026 20:19:43 GMT  
		Size: 1.2 MB (1202085 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7b85a37203f5c90a7a5181eff5e055e988182dd05f584d86250178c58318cb40`  
		Last Modified: Thu, 10 Dec 2026 20:19:43 GMT  
		Size: 10.8 MB (10814394 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa6de437bd1e63a7719da6999bac8788257dd988841d7375ab0ef9c620467bc3`  
		Last Modified: Thu, 10 Dec 2026 20:19:46 GMT  
		Size: 127.9 MB (127856230 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7d49284c4c9ff258d76435d083ffda3dc750bbdabe0a97cc66e873d0d1bebb29`  
		Last Modified: Thu, 10 Dec 2026 20:19:43 GMT  
		Size: 541.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6.83` - unknown; unknown

```console
$ docker pull ghost@sha256:5c2daa112fba369ea467d10ceefd38f4c1b1fb5a74aba9ab3af9929afda6f785
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4272225 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d07f4c7423a29e37f2d9291615a162021aeb5a673d70cf532a543bc04462bcaf`

```dockerfile
```

-	Layers:
	-	`sha256:45b5abcf67bbaf2b39c75c44eb5c4c0868d56461c0a2b2bb045af006bb5e1171`  
		Last Modified: Thu, 10 Dec 2026 20:19:43 GMT  
		Size: 4.2 MB (4237355 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:05dd90ad58e7c9307368da65fed5c3c9140de5b465ba6117599f9c8a9bd53411`  
		Last Modified: Thu, 10 Dec 2026 20:19:42 GMT  
		Size: 34.9 KB (34870 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:6.83-alpine`

```console
$ docker pull ghost@sha256:0d2903584d629ddf5bad6e78557ecdceff5a3ecacefba01844ee858f152a920e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ghost:6.83-alpine` - linux; amd64

```console
$ docker pull ghost@sha256:c2c258ae4be3a5dd238d9080927a00b9b05102062d8556dde19beb3b60583f08
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **194.8 MB (194818211 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:129934b7975e17d18a7a0b846bb16d61ba276bfa35069f821170fe95f37ef2c4`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Wed, 09 Dec 2026 17:25:03 GMT
ENV NODE_VERSION=22.24.0
# Wed, 09 Dec 2026 17:25:03 GMT
RUN addgroup -g 1000 node     && adduser -u 1000 -G node -s /bin/sh -D node     && apk add --no-cache         libatomic         libstdc++     && apk add --no-cache --virtual .build-deps         gnupg         curl     && ARCH= OPENSSL_ARCH='linux*' && alpineArch="$(apk --print-arch)"       && case "${alpineArch##*-}" in         x86_64) ARCH='x64' OPENSSL_ARCH=linux-x86_64;;         aarch64) OPENSSL_ARCH=linux-aarch64;;         arm*) OPENSSL_ARCH=linux-armv4;;         s390x) OPENSSL_ARCH=linux-s390x;;         *) echo "unsupported architecture"; exit 1 ;;       esac     && export GNUPGHOME="$(mktemp -d)"     && set -ex     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do         { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||         { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done   && if [ "$ARCH" = "x64" ]; then     curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && ln -s /usr/local/bin/node /usr/local/bin/nodejs;   else     echo "Building from source"     && apk add --no-cache --virtual .build-deps-full         binutils-gold         g++         gcc         libgcc         linux-headers         make         python3         py-setuptools     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xf "node-v$NODE_VERSION.tar.xz"     && cd "node-v$NODE_VERSION"     && ./configure     && make -j$(getconf _NPROCESSORS_ONLN) V=     && make install     && apk del .build-deps-full     && cd ..     && rm -Rf "node-v$NODE_VERSION"     && rm "node-v$NODE_VERSION.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt;   fi   && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;   && apk del .build-deps   && node --version   && npm --version   && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:25:03 GMT
ENV YARN_VERSION=1.22.22
# Wed, 09 Dec 2026 17:25:06 GMT
RUN apk add --no-cache --virtual .build-deps-yarn curl gnupg tar   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apk del .build-deps-yarn   && yarn --version   && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:25:06 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 17:25:06 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 17:25:06 GMT
CMD ["node"]
# Thu, 10 Dec 2026 19:29:03 GMT
RUN apk add --no-cache 		bash # buildkit
# Thu, 10 Dec 2026 19:29:06 GMT
ENV GOSU_VERSION=1.19
# Thu, 10 Dec 2026 19:29:06 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 19:29:06 GMT
ENV NODE_ENV=production
# Thu, 10 Dec 2026 19:29:06 GMT
ENV GHOST_CLI_VERSION=1.35.1
# Thu, 10 Dec 2026 19:29:06 GMT
ENV GHOST_CLI_SHA=018b09f41429cdc37ba1abbe2f70081ed6053c99
# Thu, 10 Dec 2026 19:29:06 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Thu, 10 Dec 2026 19:29:10 GMT
RUN set -eux; 		apk add --no-cache --virtual .ghost-cli-deps git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apk del --no-network .ghost-cli-deps; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Thu, 10 Dec 2026 19:29:10 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Thu, 10 Dec 2026 19:29:10 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Thu, 10 Dec 2026 19:29:10 GMT
ENV GHOST_VERSION=6.83.0
# Thu, 10 Dec 2026 19:29:24 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		apk add --no-cache --virtual .build-deps-ghost g++ linux-headers make python3 py3-setuptools; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apk del --no-network .build-deps-ghost; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Thu, 10 Dec 2026 19:29:24 GMT
WORKDIR /var/lib/ghost
# Thu, 10 Dec 2026 19:29:24 GMT
VOLUME [/var/lib/ghost/content]
# Thu, 10 Dec 2026 19:29:24 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 19:29:24 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 19:29:24 GMT
EXPOSE map[2368/tcp:{}]
# Thu, 10 Dec 2026 19:29:24 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c299b0bb26d527a3da680c9ff8d64699bdcfb00619377a368bb8c01f53d3b4e0`  
		Last Modified: Wed, 09 Dec 2026 17:25:21 GMT  
		Size: 56.4 MB (56403204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:40229a0f4d8fa4e237f05fd5ee73ed2729a2f482512196ce61b599f899a3007f`  
		Last Modified: Wed, 09 Dec 2026 17:25:20 GMT  
		Size: 1.3 MB (1262436 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:02b1451cc68539df1e51221074e5743d7596c0769acbb9b077b845035c261e92`  
		Last Modified: Wed, 09 Dec 2026 17:25:20 GMT  
		Size: 442.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0aa1aa3faa75bbd340f98e3a0787095e22b3192c10b2862d243e355f8ea83d7d`  
		Last Modified: Thu, 10 Dec 2026 19:29:57 GMT  
		Size: 823.4 KB (823447 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:384a95db7cad4864258aae4222c6fe38b4a90d4c45a7be892d5dea7d4cb82a5c`  
		Last Modified: Thu, 10 Dec 2026 19:29:57 GMT  
		Size: 904.1 KB (904103 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:223174954cc0d21be71e40c303803752e6ecf491814ce479521199ab279b22a3`  
		Last Modified: Thu, 10 Dec 2026 19:29:57 GMT  
		Size: 10.4 MB (10358591 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64a7a05e7fa6db4b96bb5c023088c923210f0c1d8f9e7efba3ca9e0cd051cdf7`  
		Last Modified: Thu, 10 Dec 2026 19:30:00 GMT  
		Size: 121.2 MB (121211743 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b140ae954e2a4840c641a2674b387fd7e82ca23916e4ac819fd085a0101e951b`  
		Last Modified: Thu, 10 Dec 2026 19:29:58 GMT  
		Size: 540.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6.83-alpine` - unknown; unknown

```console
$ docker pull ghost@sha256:ddae8f928494815bfbbc63ec0c8c73beab0eaf4401f37f809eceaba697b0b9bd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2060801 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6b3737bfa9beb28d24db0306ded791d695b4ffbe53e32c5fd7dd5e924f4b3fb7`

```dockerfile
```

-	Layers:
	-	`sha256:25ff92549a0655ca13a55d63f40f3a77a60c76cdcae6262153d5ed6dc4a7cf22`  
		Last Modified: Thu, 10 Dec 2026 19:29:57 GMT  
		Size: 2.0 MB (2026888 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e006a48eb603a00bf2c4fbe53bcaeab9be8741144dd9f0b0f35844d47de9d5a2`  
		Last Modified: Thu, 10 Dec 2026 19:29:57 GMT  
		Size: 33.9 KB (33913 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:6.83-alpine` - linux; arm64 variant v8

```console
$ docker pull ghost@sha256:440e1373e304912cfc2bfa17201f2c1844eb6433ac6cc362f6f87cb43da03f60
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **194.9 MB (194916824 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:665679c1fed1346c89ab14c8cc05d24585dad3a30edaf0691b0491c6175450db`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Wed, 09 Dec 2026 21:21:44 GMT
ENV NODE_VERSION=22.24.0
# Wed, 09 Dec 2026 21:21:44 GMT
RUN addgroup -g 1000 node     && adduser -u 1000 -G node -s /bin/sh -D node     && apk add --no-cache         libatomic         libstdc++     && apk add --no-cache --virtual .build-deps         gnupg         curl     && ARCH= OPENSSL_ARCH='linux*' && alpineArch="$(apk --print-arch)"       && case "${alpineArch##*-}" in         x86_64) ARCH='x64' OPENSSL_ARCH=linux-x86_64;;         aarch64) OPENSSL_ARCH=linux-aarch64;;         arm*) OPENSSL_ARCH=linux-armv4;;         s390x) OPENSSL_ARCH=linux-s390x;;         *) echo "unsupported architecture"; exit 1 ;;       esac     && export GNUPGHOME="$(mktemp -d)"     && set -ex     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do         { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||         { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done   && if [ "$ARCH" = "x64" ]; then     curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && ln -s /usr/local/bin/node /usr/local/bin/nodejs;   else     echo "Building from source"     && apk add --no-cache --virtual .build-deps-full         binutils-gold         g++         gcc         libgcc         linux-headers         make         python3         py-setuptools     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xf "node-v$NODE_VERSION.tar.xz"     && cd "node-v$NODE_VERSION"     && ./configure     && make -j$(getconf _NPROCESSORS_ONLN) V=     && make install     && apk del .build-deps-full     && cd ..     && rm -Rf "node-v$NODE_VERSION"     && rm "node-v$NODE_VERSION.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt;   fi   && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;   && apk del .build-deps   && node --version   && npm --version   && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 21:21:44 GMT
ENV YARN_VERSION=1.22.22
# Wed, 09 Dec 2026 21:21:48 GMT
RUN apk add --no-cache --virtual .build-deps-yarn curl gnupg tar   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apk del .build-deps-yarn   && yarn --version   && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 21:21:48 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 21:21:48 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 21:21:48 GMT
CMD ["node"]
# Thu, 10 Dec 2026 20:22:31 GMT
RUN apk add --no-cache 		bash # buildkit
# Thu, 10 Dec 2026 20:22:34 GMT
ENV GOSU_VERSION=1.19
# Thu, 10 Dec 2026 20:22:34 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 20:22:34 GMT
ENV NODE_ENV=production
# Thu, 10 Dec 2026 20:22:34 GMT
ENV GHOST_CLI_VERSION=1.35.1
# Thu, 10 Dec 2026 20:22:34 GMT
ENV GHOST_CLI_SHA=018b09f41429cdc37ba1abbe2f70081ed6053c99
# Thu, 10 Dec 2026 20:22:34 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Thu, 10 Dec 2026 20:22:39 GMT
RUN set -eux; 		apk add --no-cache --virtual .ghost-cli-deps git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apk del --no-network .ghost-cli-deps; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Thu, 10 Dec 2026 20:22:39 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Thu, 10 Dec 2026 20:22:39 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Thu, 10 Dec 2026 20:22:39 GMT
ENV GHOST_VERSION=6.83.0
# Thu, 10 Dec 2026 20:22:55 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		apk add --no-cache --virtual .build-deps-ghost g++ linux-headers make python3 py3-setuptools; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apk del --no-network .build-deps-ghost; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Thu, 10 Dec 2026 20:22:56 GMT
WORKDIR /var/lib/ghost
# Thu, 10 Dec 2026 20:22:56 GMT
VOLUME [/var/lib/ghost/content]
# Thu, 10 Dec 2026 20:22:56 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 20:22:56 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 20:22:56 GMT
EXPOSE map[2368/tcp:{}]
# Thu, 10 Dec 2026 20:22:56 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:acbdfc15d4be08f1678f8f3d4a86694dd96c4cc18647ccc0fa531cb94298c89a`  
		Last Modified: Wed, 09 Dec 2026 21:22:05 GMT  
		Size: 55.7 MB (55713077 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98637400e9061ecee530a4a30bfc94d165cf12fab0f3f298f073c0d1b4545e50`  
		Last Modified: Wed, 09 Dec 2026 21:22:04 GMT  
		Size: 1.3 MB (1262934 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62d24227c86c27d43434214a6015fa406c1d0413d5628bfb7d21d3252ee49824`  
		Last Modified: Wed, 09 Dec 2026 21:22:04 GMT  
		Size: 443.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e6a59485b9973d7f463eb16f2e23b72af242beb30894ca2005fef885d90ad20`  
		Last Modified: Thu, 10 Dec 2026 20:23:36 GMT  
		Size: 892.0 KB (891993 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2aa8b98c2fcd6ba1787a29ced60281da2cac1768b22ce26a0ba3b03876ac3777`  
		Last Modified: Thu, 10 Dec 2026 20:23:36 GMT  
		Size: 857.7 KB (857731 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:86516717f65cee03f0a0d8974c9e3c31aca6ac4f4371c4bd99982e4556f6bd2d`  
		Last Modified: Thu, 10 Dec 2026 20:23:36 GMT  
		Size: 10.4 MB (10359334 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e35d7d9de712ed5fb5479b2e000c7290deed66e7666a11091d7acfa064b0423`  
		Last Modified: Thu, 10 Dec 2026 20:23:39 GMT  
		Size: 121.6 MB (121640144 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64c74166e3502ded68da8b389c2ed545c431882ace7b8cae7271fd99746684eb`  
		Last Modified: Thu, 10 Dec 2026 20:23:37 GMT  
		Size: 541.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6.83-alpine` - unknown; unknown

```console
$ docker pull ghost@sha256:93d76f1731084939d31eff2d0b4af4672bca69c3a88c016fdc8d951cb3f1f95f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2060482 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:78fd422f705c3558929d5067acf5a39245c7e724b320216a0fecf6cc8c06bab2`

```dockerfile
```

-	Layers:
	-	`sha256:c884c9ff61700875f63316ec01efba1ad06c313248a5937228134bf31ef70991`  
		Last Modified: Thu, 10 Dec 2026 20:23:36 GMT  
		Size: 2.0 MB (2026372 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:90b3e409bcefdbe60535f8dc560f4a0c65d6d1880d12ed5bc381d1695f1eaf60`  
		Last Modified: Thu, 10 Dec 2026 20:23:36 GMT  
		Size: 34.1 KB (34110 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:6.83-alpine3.24`

```console
$ docker pull ghost@sha256:0d2903584d629ddf5bad6e78557ecdceff5a3ecacefba01844ee858f152a920e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ghost:6.83-alpine3.24` - linux; amd64

```console
$ docker pull ghost@sha256:c2c258ae4be3a5dd238d9080927a00b9b05102062d8556dde19beb3b60583f08
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **194.8 MB (194818211 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:129934b7975e17d18a7a0b846bb16d61ba276bfa35069f821170fe95f37ef2c4`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Wed, 09 Dec 2026 17:25:03 GMT
ENV NODE_VERSION=22.24.0
# Wed, 09 Dec 2026 17:25:03 GMT
RUN addgroup -g 1000 node     && adduser -u 1000 -G node -s /bin/sh -D node     && apk add --no-cache         libatomic         libstdc++     && apk add --no-cache --virtual .build-deps         gnupg         curl     && ARCH= OPENSSL_ARCH='linux*' && alpineArch="$(apk --print-arch)"       && case "${alpineArch##*-}" in         x86_64) ARCH='x64' OPENSSL_ARCH=linux-x86_64;;         aarch64) OPENSSL_ARCH=linux-aarch64;;         arm*) OPENSSL_ARCH=linux-armv4;;         s390x) OPENSSL_ARCH=linux-s390x;;         *) echo "unsupported architecture"; exit 1 ;;       esac     && export GNUPGHOME="$(mktemp -d)"     && set -ex     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do         { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||         { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done   && if [ "$ARCH" = "x64" ]; then     curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && ln -s /usr/local/bin/node /usr/local/bin/nodejs;   else     echo "Building from source"     && apk add --no-cache --virtual .build-deps-full         binutils-gold         g++         gcc         libgcc         linux-headers         make         python3         py-setuptools     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xf "node-v$NODE_VERSION.tar.xz"     && cd "node-v$NODE_VERSION"     && ./configure     && make -j$(getconf _NPROCESSORS_ONLN) V=     && make install     && apk del .build-deps-full     && cd ..     && rm -Rf "node-v$NODE_VERSION"     && rm "node-v$NODE_VERSION.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt;   fi   && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;   && apk del .build-deps   && node --version   && npm --version   && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:25:03 GMT
ENV YARN_VERSION=1.22.22
# Wed, 09 Dec 2026 17:25:06 GMT
RUN apk add --no-cache --virtual .build-deps-yarn curl gnupg tar   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apk del .build-deps-yarn   && yarn --version   && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:25:06 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 17:25:06 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 17:25:06 GMT
CMD ["node"]
# Thu, 10 Dec 2026 19:29:03 GMT
RUN apk add --no-cache 		bash # buildkit
# Thu, 10 Dec 2026 19:29:06 GMT
ENV GOSU_VERSION=1.19
# Thu, 10 Dec 2026 19:29:06 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 19:29:06 GMT
ENV NODE_ENV=production
# Thu, 10 Dec 2026 19:29:06 GMT
ENV GHOST_CLI_VERSION=1.35.1
# Thu, 10 Dec 2026 19:29:06 GMT
ENV GHOST_CLI_SHA=018b09f41429cdc37ba1abbe2f70081ed6053c99
# Thu, 10 Dec 2026 19:29:06 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Thu, 10 Dec 2026 19:29:10 GMT
RUN set -eux; 		apk add --no-cache --virtual .ghost-cli-deps git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apk del --no-network .ghost-cli-deps; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Thu, 10 Dec 2026 19:29:10 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Thu, 10 Dec 2026 19:29:10 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Thu, 10 Dec 2026 19:29:10 GMT
ENV GHOST_VERSION=6.83.0
# Thu, 10 Dec 2026 19:29:24 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		apk add --no-cache --virtual .build-deps-ghost g++ linux-headers make python3 py3-setuptools; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apk del --no-network .build-deps-ghost; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Thu, 10 Dec 2026 19:29:24 GMT
WORKDIR /var/lib/ghost
# Thu, 10 Dec 2026 19:29:24 GMT
VOLUME [/var/lib/ghost/content]
# Thu, 10 Dec 2026 19:29:24 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 19:29:24 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 19:29:24 GMT
EXPOSE map[2368/tcp:{}]
# Thu, 10 Dec 2026 19:29:24 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c299b0bb26d527a3da680c9ff8d64699bdcfb00619377a368bb8c01f53d3b4e0`  
		Last Modified: Wed, 09 Dec 2026 17:25:21 GMT  
		Size: 56.4 MB (56403204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:40229a0f4d8fa4e237f05fd5ee73ed2729a2f482512196ce61b599f899a3007f`  
		Last Modified: Wed, 09 Dec 2026 17:25:20 GMT  
		Size: 1.3 MB (1262436 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:02b1451cc68539df1e51221074e5743d7596c0769acbb9b077b845035c261e92`  
		Last Modified: Wed, 09 Dec 2026 17:25:20 GMT  
		Size: 442.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0aa1aa3faa75bbd340f98e3a0787095e22b3192c10b2862d243e355f8ea83d7d`  
		Last Modified: Thu, 10 Dec 2026 19:29:57 GMT  
		Size: 823.4 KB (823447 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:384a95db7cad4864258aae4222c6fe38b4a90d4c45a7be892d5dea7d4cb82a5c`  
		Last Modified: Thu, 10 Dec 2026 19:29:57 GMT  
		Size: 904.1 KB (904103 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:223174954cc0d21be71e40c303803752e6ecf491814ce479521199ab279b22a3`  
		Last Modified: Thu, 10 Dec 2026 19:29:57 GMT  
		Size: 10.4 MB (10358591 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64a7a05e7fa6db4b96bb5c023088c923210f0c1d8f9e7efba3ca9e0cd051cdf7`  
		Last Modified: Thu, 10 Dec 2026 19:30:00 GMT  
		Size: 121.2 MB (121211743 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b140ae954e2a4840c641a2674b387fd7e82ca23916e4ac819fd085a0101e951b`  
		Last Modified: Thu, 10 Dec 2026 19:29:58 GMT  
		Size: 540.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6.83-alpine3.24` - unknown; unknown

```console
$ docker pull ghost@sha256:ddae8f928494815bfbbc63ec0c8c73beab0eaf4401f37f809eceaba697b0b9bd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2060801 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6b3737bfa9beb28d24db0306ded791d695b4ffbe53e32c5fd7dd5e924f4b3fb7`

```dockerfile
```

-	Layers:
	-	`sha256:25ff92549a0655ca13a55d63f40f3a77a60c76cdcae6262153d5ed6dc4a7cf22`  
		Last Modified: Thu, 10 Dec 2026 19:29:57 GMT  
		Size: 2.0 MB (2026888 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e006a48eb603a00bf2c4fbe53bcaeab9be8741144dd9f0b0f35844d47de9d5a2`  
		Last Modified: Thu, 10 Dec 2026 19:29:57 GMT  
		Size: 33.9 KB (33913 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:6.83-alpine3.24` - linux; arm64 variant v8

```console
$ docker pull ghost@sha256:440e1373e304912cfc2bfa17201f2c1844eb6433ac6cc362f6f87cb43da03f60
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **194.9 MB (194916824 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:665679c1fed1346c89ab14c8cc05d24585dad3a30edaf0691b0491c6175450db`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Wed, 09 Dec 2026 21:21:44 GMT
ENV NODE_VERSION=22.24.0
# Wed, 09 Dec 2026 21:21:44 GMT
RUN addgroup -g 1000 node     && adduser -u 1000 -G node -s /bin/sh -D node     && apk add --no-cache         libatomic         libstdc++     && apk add --no-cache --virtual .build-deps         gnupg         curl     && ARCH= OPENSSL_ARCH='linux*' && alpineArch="$(apk --print-arch)"       && case "${alpineArch##*-}" in         x86_64) ARCH='x64' OPENSSL_ARCH=linux-x86_64;;         aarch64) OPENSSL_ARCH=linux-aarch64;;         arm*) OPENSSL_ARCH=linux-armv4;;         s390x) OPENSSL_ARCH=linux-s390x;;         *) echo "unsupported architecture"; exit 1 ;;       esac     && export GNUPGHOME="$(mktemp -d)"     && set -ex     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do         { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||         { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done   && if [ "$ARCH" = "x64" ]; then     curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && ln -s /usr/local/bin/node /usr/local/bin/nodejs;   else     echo "Building from source"     && apk add --no-cache --virtual .build-deps-full         binutils-gold         g++         gcc         libgcc         linux-headers         make         python3         py-setuptools     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xf "node-v$NODE_VERSION.tar.xz"     && cd "node-v$NODE_VERSION"     && ./configure     && make -j$(getconf _NPROCESSORS_ONLN) V=     && make install     && apk del .build-deps-full     && cd ..     && rm -Rf "node-v$NODE_VERSION"     && rm "node-v$NODE_VERSION.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt;   fi   && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;   && apk del .build-deps   && node --version   && npm --version   && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 21:21:44 GMT
ENV YARN_VERSION=1.22.22
# Wed, 09 Dec 2026 21:21:48 GMT
RUN apk add --no-cache --virtual .build-deps-yarn curl gnupg tar   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apk del .build-deps-yarn   && yarn --version   && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 21:21:48 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 21:21:48 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 21:21:48 GMT
CMD ["node"]
# Thu, 10 Dec 2026 20:22:31 GMT
RUN apk add --no-cache 		bash # buildkit
# Thu, 10 Dec 2026 20:22:34 GMT
ENV GOSU_VERSION=1.19
# Thu, 10 Dec 2026 20:22:34 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 20:22:34 GMT
ENV NODE_ENV=production
# Thu, 10 Dec 2026 20:22:34 GMT
ENV GHOST_CLI_VERSION=1.35.1
# Thu, 10 Dec 2026 20:22:34 GMT
ENV GHOST_CLI_SHA=018b09f41429cdc37ba1abbe2f70081ed6053c99
# Thu, 10 Dec 2026 20:22:34 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Thu, 10 Dec 2026 20:22:39 GMT
RUN set -eux; 		apk add --no-cache --virtual .ghost-cli-deps git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apk del --no-network .ghost-cli-deps; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Thu, 10 Dec 2026 20:22:39 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Thu, 10 Dec 2026 20:22:39 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Thu, 10 Dec 2026 20:22:39 GMT
ENV GHOST_VERSION=6.83.0
# Thu, 10 Dec 2026 20:22:55 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		apk add --no-cache --virtual .build-deps-ghost g++ linux-headers make python3 py3-setuptools; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apk del --no-network .build-deps-ghost; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Thu, 10 Dec 2026 20:22:56 GMT
WORKDIR /var/lib/ghost
# Thu, 10 Dec 2026 20:22:56 GMT
VOLUME [/var/lib/ghost/content]
# Thu, 10 Dec 2026 20:22:56 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 20:22:56 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 20:22:56 GMT
EXPOSE map[2368/tcp:{}]
# Thu, 10 Dec 2026 20:22:56 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:acbdfc15d4be08f1678f8f3d4a86694dd96c4cc18647ccc0fa531cb94298c89a`  
		Last Modified: Wed, 09 Dec 2026 21:22:05 GMT  
		Size: 55.7 MB (55713077 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98637400e9061ecee530a4a30bfc94d165cf12fab0f3f298f073c0d1b4545e50`  
		Last Modified: Wed, 09 Dec 2026 21:22:04 GMT  
		Size: 1.3 MB (1262934 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62d24227c86c27d43434214a6015fa406c1d0413d5628bfb7d21d3252ee49824`  
		Last Modified: Wed, 09 Dec 2026 21:22:04 GMT  
		Size: 443.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e6a59485b9973d7f463eb16f2e23b72af242beb30894ca2005fef885d90ad20`  
		Last Modified: Thu, 10 Dec 2026 20:23:36 GMT  
		Size: 892.0 KB (891993 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2aa8b98c2fcd6ba1787a29ced60281da2cac1768b22ce26a0ba3b03876ac3777`  
		Last Modified: Thu, 10 Dec 2026 20:23:36 GMT  
		Size: 857.7 KB (857731 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:86516717f65cee03f0a0d8974c9e3c31aca6ac4f4371c4bd99982e4556f6bd2d`  
		Last Modified: Thu, 10 Dec 2026 20:23:36 GMT  
		Size: 10.4 MB (10359334 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e35d7d9de712ed5fb5479b2e000c7290deed66e7666a11091d7acfa064b0423`  
		Last Modified: Thu, 10 Dec 2026 20:23:39 GMT  
		Size: 121.6 MB (121640144 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64c74166e3502ded68da8b389c2ed545c431882ace7b8cae7271fd99746684eb`  
		Last Modified: Thu, 10 Dec 2026 20:23:37 GMT  
		Size: 541.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6.83-alpine3.24` - unknown; unknown

```console
$ docker pull ghost@sha256:93d76f1731084939d31eff2d0b4af4672bca69c3a88c016fdc8d951cb3f1f95f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2060482 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:78fd422f705c3558929d5067acf5a39245c7e724b320216a0fecf6cc8c06bab2`

```dockerfile
```

-	Layers:
	-	`sha256:c884c9ff61700875f63316ec01efba1ad06c313248a5937228134bf31ef70991`  
		Last Modified: Thu, 10 Dec 2026 20:23:36 GMT  
		Size: 2.0 MB (2026372 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:90b3e409bcefdbe60535f8dc560f4a0c65d6d1880d12ed5bc381d1695f1eaf60`  
		Last Modified: Thu, 10 Dec 2026 20:23:36 GMT  
		Size: 34.1 KB (34110 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:6.83-bookworm`

```console
$ docker pull ghost@sha256:1f3545a63dfe20096963b93d7afd12ac6eae06c8db6381ca30b90391928e9f0c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ghost:6.83-bookworm` - linux; amd64

```console
$ docker pull ghost@sha256:504880b038fd6b89e50e6556449590bc3612a6c7aa5555fa81f35135610b1d01
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **219.6 MB (219642371 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:85c74556d5a28f73a3e0143fa44fa0cbd1562b98a4c1ba683782a4b6293978a2`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Wed, 09 Dec 2026 17:25:08 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Wed, 09 Dec 2026 17:25:29 GMT
ENV NODE_VERSION=22.24.0
# Wed, 09 Dec 2026 17:25:29 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       armhf) ARCH='armv7l' OPENSSL_ARCH='linux-armv4';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:25:29 GMT
ENV YARN_VERSION=1.22.22
# Wed, 09 Dec 2026 17:25:41 GMT
RUN set -ex   && savedAptMark="$(apt-mark showmanual)"   && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr --no-install-recommends   && rm -rf /var/lib/apt/lists/*   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apt-mark auto '.*' > /dev/null   && { [ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; }   && find /usr/local -type f -executable -exec ldd '{}' ';'     | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'     | sort -u     | xargs -r dpkg-query --search     | cut -d: -f1     | sort -u     | xargs -r apt-mark manual   && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false   && yarn --version   && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:25:41 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 17:25:41 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 17:25:41 GMT
CMD ["node"]
# Thu, 10 Dec 2026 19:29:20 GMT
ENV GOSU_VERSION=1.19
# Thu, 10 Dec 2026 19:29:20 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 19:29:20 GMT
ENV NODE_ENV=production
# Thu, 10 Dec 2026 19:29:20 GMT
ENV GHOST_CLI_VERSION=1.35.1
# Thu, 10 Dec 2026 19:29:20 GMT
ENV GHOST_CLI_SHA=018b09f41429cdc37ba1abbe2f70081ed6053c99
# Thu, 10 Dec 2026 19:29:20 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Thu, 10 Dec 2026 19:29:34 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Thu, 10 Dec 2026 19:29:34 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Thu, 10 Dec 2026 19:29:34 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Thu, 10 Dec 2026 19:29:34 GMT
ENV GHOST_VERSION=6.83.0
# Thu, 10 Dec 2026 19:30:07 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends g++ make python3; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Thu, 10 Dec 2026 19:30:07 GMT
WORKDIR /var/lib/ghost
# Thu, 10 Dec 2026 19:30:07 GMT
VOLUME [/var/lib/ghost/content]
# Thu, 10 Dec 2026 19:30:07 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 19:30:07 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 19:30:07 GMT
EXPOSE map[2368/tcp:{}]
# Thu, 10 Dec 2026 19:30:07 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:113023ab6545606ccc0fcf29598f6665fa4aaa13b1aaecdb10e3fcdf9ac840d5`  
		Last Modified: Wed, 09 Dec 2026 17:25:55 GMT  
		Size: 3.3 KB (3312 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7b4a092553c14a2eae49a3208c5837b7ab0098e5972998e626cc438149f4f83d`  
		Last Modified: Wed, 09 Dec 2026 17:25:57 GMT  
		Size: 50.0 MB (50003103 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6eed964225b62fcb4e68304a67925c25f0d7097b5bf171b966b7b4df3792b979`  
		Last Modified: Wed, 09 Dec 2026 17:25:55 GMT  
		Size: 1.7 MB (1713069 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:71b5e3e9b03795687c571302d377aae0a55313ccb8323bcbb42a7ca27aeb070c`  
		Last Modified: Wed, 09 Dec 2026 17:25:55 GMT  
		Size: 448.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bed064274a6a1ba4d02174e0220993d1cbfe8ba4f5fed9f56828fe65dbe00c4f`  
		Last Modified: Thu, 10 Dec 2026 19:30:46 GMT  
		Size: 1.2 MB (1247985 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5c82e3640d443c00e1ae9f43c293cc447d248bc341424a6c0adebef4814b522d`  
		Last Modified: Thu, 10 Dec 2026 19:30:47 GMT  
		Size: 10.8 MB (10814459 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:58f27923b6b0772de61d8be57746370c344218d238f24b19c7d1073b255a3aea`  
		Last Modified: Thu, 10 Dec 2026 19:30:50 GMT  
		Size: 127.6 MB (127611464 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e3ac34fa8b0fe5101c75e5354712bd4a5a3110b85b2be926d83dcd49c5ca7355`  
		Last Modified: Thu, 10 Dec 2026 19:30:46 GMT  
		Size: 539.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6.83-bookworm` - unknown; unknown

```console
$ docker pull ghost@sha256:945af86868e5089c4eb68be56b9a2bbade2aec78a72807659944c1c3ae3a0dd3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4271713 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7eaf259e2a7601542c46d2a08f9d037085f3a9baa8528ca0bca1617383b571b1`

```dockerfile
```

-	Layers:
	-	`sha256:1d5ef70d824ad37bf9d58b994cf203998df0c79da7c4c03e570aba485df5b1f6`  
		Last Modified: Thu, 10 Dec 2026 19:30:47 GMT  
		Size: 4.2 MB (4237026 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:29dfdc37541d409d4a73fe2fb09e0ce0c0200720c47ec6a9120331a566565dec`  
		Last Modified: Thu, 10 Dec 2026 19:30:46 GMT  
		Size: 34.7 KB (34687 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:6.83-bookworm` - linux; arm variant v7

```console
$ docker pull ghost@sha256:891c9dbd2d4752d1a79e326768504ad18cd947c4603338f4147bacb2df2b38f2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **217.5 MB (217489074 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:406fff662969dcd3a43043cdd3d13440a6124d3878048ab982c1a38db96489ed`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1795392000'
# Wed, 09 Dec 2026 17:25:08 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Wed, 09 Dec 2026 17:25:31 GMT
ENV NODE_VERSION=22.24.0
# Wed, 09 Dec 2026 17:25:31 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       armhf) ARCH='armv7l' OPENSSL_ARCH='linux-armv4';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:25:31 GMT
ENV YARN_VERSION=1.22.22
# Wed, 09 Dec 2026 17:25:44 GMT
RUN set -ex   && savedAptMark="$(apt-mark showmanual)"   && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr --no-install-recommends   && rm -rf /var/lib/apt/lists/*   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apt-mark auto '.*' > /dev/null   && { [ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; }   && find /usr/local -type f -executable -exec ldd '{}' ';'     | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'     | sort -u     | xargs -r dpkg-query --search     | cut -d: -f1     | sort -u     | xargs -r apt-mark manual   && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false   && yarn --version   && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:25:44 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 17:25:44 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 17:25:44 GMT
CMD ["node"]
# Thu, 10 Dec 2026 19:30:54 GMT
ENV GOSU_VERSION=1.19
# Thu, 10 Dec 2026 19:30:54 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 19:30:54 GMT
ENV NODE_ENV=production
# Thu, 10 Dec 2026 19:30:54 GMT
ENV GHOST_CLI_VERSION=1.35.1
# Thu, 10 Dec 2026 19:30:54 GMT
ENV GHOST_CLI_SHA=018b09f41429cdc37ba1abbe2f70081ed6053c99
# Thu, 10 Dec 2026 19:30:54 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Thu, 10 Dec 2026 19:31:14 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Thu, 10 Dec 2026 19:31:14 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Thu, 10 Dec 2026 19:31:14 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Thu, 10 Dec 2026 19:31:14 GMT
ENV GHOST_VERSION=6.83.0
# Thu, 10 Dec 2026 19:31:57 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends g++ make python3; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Thu, 10 Dec 2026 19:31:57 GMT
WORKDIR /var/lib/ghost
# Thu, 10 Dec 2026 19:31:57 GMT
VOLUME [/var/lib/ghost/content]
# Thu, 10 Dec 2026 19:31:57 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 19:31:57 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 19:31:57 GMT
EXPOSE map[2368/tcp:{}]
# Thu, 10 Dec 2026 19:31:57 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:dbe4636f037e07987ed4c9269c75a4aa8678e0b031a1905bc2239bdd57cdf136`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 24.0 MB (23961330 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad2cc1b5745a08b0f1fd0be503d92d0eccf59f9d25506a689cf0fa6869b26324`  
		Last Modified: Wed, 09 Dec 2026 17:25:57 GMT  
		Size: 3.3 KB (3309 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:983448ba72a64d56c726b1a2a81ae45ee1ef375df4e234aefcff39d41ed6e1a1`  
		Last Modified: Wed, 09 Dec 2026 17:25:59 GMT  
		Size: 44.6 MB (44613348 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:94d847e5516e5becc6ebd6740ff964ceef4a20971db1dfc9d4a22aebe6d483fe`  
		Last Modified: Wed, 09 Dec 2026 17:25:58 GMT  
		Size: 1.7 MB (1713193 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd9551215a38153cb1f561da21eda4eeda24d4bbc4b7eafd5047b9de9505fa1b`  
		Last Modified: Wed, 09 Dec 2026 17:25:57 GMT  
		Size: 449.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bb959cf529e1b60d6d0660ae1f5cf2ad60b0812ca07ecc86dceabd24bb1625fa`  
		Last Modified: Thu, 10 Dec 2026 19:32:37 GMT  
		Size: 1.2 MB (1214822 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fd6cde820f023213f9548a246600530ec90e752245cbd7312d376a00872c99ad`  
		Last Modified: Thu, 10 Dec 2026 19:32:37 GMT  
		Size: 17.8 MB (17756033 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24b83f6de6595f32ff0388a85dcafb121c4759a5e6e9f4a93db2d8b215a18869`  
		Last Modified: Thu, 10 Dec 2026 19:32:39 GMT  
		Size: 128.2 MB (128226017 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bcc6c433b78a2e80e56e7dbdf272051916e46fbd19c1b392d1070babc56b4a0f`  
		Last Modified: Thu, 10 Dec 2026 19:32:37 GMT  
		Size: 541.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6.83-bookworm` - unknown; unknown

```console
$ docker pull ghost@sha256:8f9fa7ff34ca2decd15fe79ca8af2da40bc4795e53a2b3624e010ba0f7d15d2b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4308184 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a27c5cecb46984be192082a2db4bb8595df2e873891b6649802dc74ce9e8534a`

```dockerfile
```

-	Layers:
	-	`sha256:8e23adb2c1750d7d506bb04ff60bb8d2b718747d73db420475209c9b82893644`  
		Last Modified: Thu, 10 Dec 2026 19:32:37 GMT  
		Size: 4.3 MB (4273358 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:613b8f178572a606da6437e0c324f315e4d3187f73e6cc48832b9bb7882d9171`  
		Last Modified: Thu, 10 Dec 2026 19:32:36 GMT  
		Size: 34.8 KB (34826 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:6.83-bookworm` - linux; arm64 variant v8

```console
$ docker pull ghost@sha256:3841467d24b3ab024d7337a255a5015ab629a1ddf81cc63c33da9120a9e35c5d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **219.8 MB (219770698 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fc633ef6e382a63ce6d2d1527ac5535392a2336ac6f2a957de19f0345bee09c7`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Wed, 09 Dec 2026 17:24:17 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Wed, 09 Dec 2026 17:25:29 GMT
ENV NODE_VERSION=22.24.0
# Wed, 09 Dec 2026 17:25:29 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       armhf) ARCH='armv7l' OPENSSL_ARCH='linux-armv4';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:25:29 GMT
ENV YARN_VERSION=1.22.22
# Wed, 09 Dec 2026 17:25:40 GMT
RUN set -ex   && savedAptMark="$(apt-mark showmanual)"   && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr --no-install-recommends   && rm -rf /var/lib/apt/lists/*   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apt-mark auto '.*' > /dev/null   && { [ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; }   && find /usr/local -type f -executable -exec ldd '{}' ';'     | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'     | sort -u     | xargs -r dpkg-query --search     | cut -d: -f1     | sort -u     | xargs -r apt-mark manual   && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false   && yarn --version   && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:25:40 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 17:25:40 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 17:25:40 GMT
CMD ["node"]
# Thu, 10 Dec 2026 20:18:16 GMT
ENV GOSU_VERSION=1.19
# Thu, 10 Dec 2026 20:18:16 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 20:18:16 GMT
ENV NODE_ENV=production
# Thu, 10 Dec 2026 20:18:16 GMT
ENV GHOST_CLI_VERSION=1.35.1
# Thu, 10 Dec 2026 20:18:16 GMT
ENV GHOST_CLI_SHA=018b09f41429cdc37ba1abbe2f70081ed6053c99
# Thu, 10 Dec 2026 20:18:16 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Thu, 10 Dec 2026 20:18:30 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Thu, 10 Dec 2026 20:18:30 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Thu, 10 Dec 2026 20:18:30 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Thu, 10 Dec 2026 20:18:30 GMT
ENV GHOST_VERSION=6.83.0
# Thu, 10 Dec 2026 20:19:02 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends g++ make python3; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Thu, 10 Dec 2026 20:19:02 GMT
WORKDIR /var/lib/ghost
# Thu, 10 Dec 2026 20:19:02 GMT
VOLUME [/var/lib/ghost/content]
# Thu, 10 Dec 2026 20:19:02 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 20:19:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 20:19:02 GMT
EXPOSE map[2368/tcp:{}]
# Thu, 10 Dec 2026 20:19:02 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:7f1aa0b5c351d0542b2066749ed47608e5873bcdd1fd14f4df6f0a05cac02f8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:09 GMT  
		Size: 28.1 MB (28144305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9f1a07190f7789b122aeeadea082a17594e185e4b6bae305aeebb7c64f9fefbf`  
		Last Modified: Wed, 09 Dec 2026 17:25:02 GMT  
		Size: 3.3 KB (3306 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:554cc9c9e5e90c368e66d57d56486b797934001b3f96ba29d6d42e28f32c2d66`  
		Last Modified: Wed, 09 Dec 2026 17:25:57 GMT  
		Size: 50.0 MB (50036354 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48f3ae953b87f8924b2da80c24ff9f34f2c3afaf79a6c6c5cf8b9b259bf940d4`  
		Last Modified: Wed, 09 Dec 2026 17:25:55 GMT  
		Size: 1.7 MB (1713005 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5f81229bf5eee445a8ea39a34f37c04afd2fcba7268570b9d6787a02d2d50027`  
		Last Modified: Wed, 09 Dec 2026 17:25:55 GMT  
		Size: 446.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7e16d362278e99dd685aa082f750f99e4e345fc18012f50897134ea343ddb876`  
		Last Modified: Thu, 10 Dec 2026 20:19:43 GMT  
		Size: 1.2 MB (1202085 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7b85a37203f5c90a7a5181eff5e055e988182dd05f584d86250178c58318cb40`  
		Last Modified: Thu, 10 Dec 2026 20:19:43 GMT  
		Size: 10.8 MB (10814394 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa6de437bd1e63a7719da6999bac8788257dd988841d7375ab0ef9c620467bc3`  
		Last Modified: Thu, 10 Dec 2026 20:19:46 GMT  
		Size: 127.9 MB (127856230 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7d49284c4c9ff258d76435d083ffda3dc750bbdabe0a97cc66e873d0d1bebb29`  
		Last Modified: Thu, 10 Dec 2026 20:19:43 GMT  
		Size: 541.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6.83-bookworm` - unknown; unknown

```console
$ docker pull ghost@sha256:5c2daa112fba369ea467d10ceefd38f4c1b1fb5a74aba9ab3af9929afda6f785
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4272225 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d07f4c7423a29e37f2d9291615a162021aeb5a673d70cf532a543bc04462bcaf`

```dockerfile
```

-	Layers:
	-	`sha256:45b5abcf67bbaf2b39c75c44eb5c4c0868d56461c0a2b2bb045af006bb5e1171`  
		Last Modified: Thu, 10 Dec 2026 20:19:43 GMT  
		Size: 4.2 MB (4237355 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:05dd90ad58e7c9307368da65fed5c3c9140de5b465ba6117599f9c8a9bd53411`  
		Last Modified: Thu, 10 Dec 2026 20:19:42 GMT  
		Size: 34.9 KB (34870 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:6.83-next`

```console
$ docker pull ghost@sha256:f0ae7d6f2898fcfa8db882b7f3ac5a2bf40e1744d00d158f790995fdcd32384d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ghost:6.83-next` - linux; amd64

```console
$ docker pull ghost@sha256:6a4f5f8e86282ad7004c34e1d7cb4054df89db01a12b40e5b2048ac1d76ca2a2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **148.5 MB (148480464 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c7aef83a32da4f99a3c7ababffb1ee607421535560967cf3d90e86474d369b70`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Wed, 09 Dec 2026 17:24:22 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Wed, 09 Dec 2026 17:24:44 GMT
ENV NODE_VERSION=26.15.0
# Wed, 09 Dec 2026 17:24:44 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       s390x) ARCH='s390x' OPENSSL_ARCH='linux*-s390x';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:24:44 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 17:24:44 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 17:24:44 GMT
CMD ["node"]
# Thu, 10 Dec 2026 19:29:18 GMT
ENV GOSU_VERSION=1.19
# Thu, 10 Dec 2026 19:29:18 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-mark manual ca-certificates > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 19:29:18 GMT
RUN set -eux; 	deluser node; 	rm -rf /home/node; 	groupadd --gid 1000 ghost; 	useradd --uid 1000 --gid 1000 --home-dir /home/ghost --no-create-home --shell /bin/bash ghost # buildkit
# Thu, 10 Dec 2026 19:29:18 GMT
ENV GHOST_INSTALL=/home/ghost
# Thu, 10 Dec 2026 19:29:18 GMT
ENV GHOST_CONTENT=/home/ghost/content
# Thu, 10 Dec 2026 19:29:18 GMT
ENV GHOST_VERSION=6.83.0
# Thu, 10 Dec 2026 19:29:18 GMT
ENV GHOST_SOURCE=https://github.com/TryGhost/Ghost/archive/refs/tags/v6.83.0.tar.gz
# Thu, 10 Dec 2026 19:29:18 GMT
ENV GHOST_SOURCE_SHA256=d78480d9e7001d768515e18bf78633001984bd7fe8875c906c54792efd418738
# Thu, 10 Dec 2026 19:29:18 GMT
ENV GHOST_THEME_SOURCE_VERSION=1.7.7
# Thu, 10 Dec 2026 19:29:18 GMT
ENV GHOST_THEME_SOURCE=https://github.com/TryGhost/Source/archive/refs/tags/v1.7.7.tar.gz
# Thu, 10 Dec 2026 19:29:18 GMT
ENV GHOST_THEME_SOURCE_SHA256=cac7a6b0406a73bf62333d53a4955eed88f7ec9713abffd62a974435bd815056
# Thu, 10 Dec 2026 19:30:20 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates wget; 		preBuild="$(find /root /tmp -mindepth 1 | sort)"; 	buildTmp="$(mktemp -d)"; 	mkdir "$buildTmp/home" "$buildTmp/tmp"; 	export HOME="$buildTmp/home" TMPDIR="$buildTmp/tmp" XDG_CACHE_HOME="$buildTmp/cache" XDG_DATA_HOME="$buildTmp/data" npm_config_cache="$buildTmp/npm"; 		npm install --global --prefix "$buildTmp/corepack" corepack@0.37.0; 	export PATH="$buildTmp/corepack/bin:$PATH"; 	corepack enable --install-directory "$buildTmp/corepack/bin"; 		src=/usr/src/ghost; 	mkdir -p "$src"; 	cd "$src"; 	wget -O ghost.tar.gz "$GHOST_SOURCE"; 	echo "$GHOST_SOURCE_SHA256  ghost.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file ghost.tar.gz --strip-components=1; 	rm ghost.tar.gz; 	[ "$(node -p 'require("./ghost/package.json").version')" = "$GHOST_VERSION" ]; 		themeDir='ghost/content/themes/source'; 	mkdir -p "$themeDir"; 	wget -O source.tar.gz "$GHOST_THEME_SOURCE"; 	echo "$GHOST_THEME_SOURCE_SHA256  source.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file source.tar.gz --strip-components=1 --directory "$themeDir"; 	rm source.tar.gz; 	[ "$(node -p 'require(process.argv[1]).version' "./$themeDir/package.json")" = "$GHOST_THEME_SOURCE_VERSION" ]; 		export pnpm_config_enable_global_virtual_store=false CI=true NX_NO_CLOUD=true NX_DAEMON=false NX_TUI=false HUSKY=0; 		pnpm install --frozen-lockfile --no-runtime; 		pnpm --filter-prod 'ghost^...' --recursive run build; 	pnpm --filter ghost run build:tsc; 	pnpm --filter ghost run build:assets; 	GHOST_BUILD_VERSION="$GHOST_VERSION" pnpm nx run @tryghost/admin:build; 	[ -f ghost/core/built/admin/index.html ]; 	[ -d ghost/core/built/embed-renderer ]; 		pnpm --filter ghost --config.inject-workspace-packages=true deploy --prod "$GHOST_INSTALL"; 		cd /; 	rm -rf "$src" "$buildTmp"; 		cd "$GHOST_INSTALL"; 	node scripts/prune.mts "$GHOST_INSTALL" --profile=image; 		ln -s config.production.json config.development.json; 		mv content content.orig; 	mkdir content; 	[ -f content.orig/themes/source/package.json ]; 		chown -R ghost:ghost "$GHOST_INSTALL"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		unset HOME TMPDIR; 	newTmp="$(find /tmp -mindepth 1 -maxdepth 1 | grep -vxF "$preBuild" || :)"; 	[ -z "$newTmp" ] || rm -rf $newTmp; 	leftovers="$(find /root /tmp -mindepth 1 | grep -vxF "$preBuild" || :)"; 	if [ -n "$leftovers" ]; then echo >&2 "error: the build left files behind:"; echo >&2 "$leftovers"; exit 1; fi; 		node --version; 	gosu ghost node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Thu, 10 Dec 2026 19:30:20 GMT
ENV NODE_ENV=production
# Thu, 10 Dec 2026 19:30:20 GMT
COPY --chown=ghost:ghost config.production.json /home/ghost/ # buildkit
# Thu, 10 Dec 2026 19:30:20 GMT
RUN set -eux; 	chmod 1777 "$GHOST_CONTENT"; 	cd "$GHOST_INSTALL"; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_VERSION" ]; 	node -e 'JSON.parse(require("fs").readFileSync("config.production.json"))'; 	[ "$(readlink -f config.development.json)" = "$GHOST_INSTALL/config.production.json" ] # buildkit
# Thu, 10 Dec 2026 19:30:20 GMT
WORKDIR /home/ghost
# Thu, 10 Dec 2026 19:30:20 GMT
VOLUME [/home/ghost/content]
# Thu, 10 Dec 2026 19:30:20 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 19:30:20 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 19:30:20 GMT
EXPOSE map[2368/tcp:{}]
# Thu, 10 Dec 2026 19:30:20 GMT
CMD ["node" "index.js"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6f7f5bb49fcfebe8508ca4d64985af88ee0a00a900231b56f20ab2884e38acd1`  
		Last Modified: Wed, 09 Dec 2026 17:24:59 GMT  
		Size: 3.3 KB (3308 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ee02a3b7c47c7722a7c9776c95f4d6bfe10d6da3a202709cf9b4d2bf9b4297f`  
		Last Modified: Wed, 09 Dec 2026 17:25:02 GMT  
		Size: 60.0 MB (59956244 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d164993d51b2b1a1190534ab2b501cdc94f208c0d1915fbc7ab35fcfcbf26b32`  
		Last Modified: Wed, 09 Dec 2026 17:24:59 GMT  
		Size: 443.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a39fabdde5a61973563777c05e1c50db8c5fc64411c751871d4efde207a1972a`  
		Last Modified: Thu, 10 Dec 2026 19:30:41 GMT  
		Size: 2.1 MB (2075443 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f795b9bfdb7aa80dd11359acb1784b4d8995ae5f1429dbc1959f9e38b4ae8ca5`  
		Last Modified: Thu, 10 Dec 2026 19:30:41 GMT  
		Size: 1.2 KB (1243 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ccf43de707f3a34d51af3c54617313325151e2e7ae44ef584b5cbfbd024830ec`  
		Last Modified: Thu, 10 Dec 2026 19:30:42 GMT  
		Size: 56.6 MB (56599215 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:21c848cf6be425456e3b18db783b08fde1c277d57355e44929987fbdcb75ec1c`  
		Last Modified: Thu, 10 Dec 2026 19:30:41 GMT  
		Size: 378.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:874daff06d032d10fcf9f3fe6413869a209f81d1a4837bd85b1334c02d001108`  
		Last Modified: Thu, 10 Dec 2026 19:30:42 GMT  
		Size: 148.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55de00855af68d636b1db4ed028d7ee6375aab41f72bafd8c59e558ccd3e25bd`  
		Last Modified: Thu, 10 Dec 2026 19:30:42 GMT  
		Size: 1.8 KB (1828 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6.83-next` - unknown; unknown

```console
$ docker pull ghost@sha256:a8ea319fc8efa8cefadb3f962ae63c4478359170124be06e225216b7810c3432
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.6 MB (3606652 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3eeea1e27d3d3a54768fa422689fc39586f8487e2ba9f178baa4316d8930fd6b`

```dockerfile
```

-	Layers:
	-	`sha256:758e8853635bb62c89d7921587329bb45c16b555590962333d8176bda6751d3b`  
		Last Modified: Thu, 10 Dec 2026 19:30:41 GMT  
		Size: 3.6 MB (3562651 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6782547b7db27a61fffbbe53ecbf1c5de0a23e7aa2538bdd642a76e58861af6f`  
		Last Modified: Thu, 10 Dec 2026 19:30:41 GMT  
		Size: 44.0 KB (44001 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:6.83-next` - linux; arm64 variant v8

```console
$ docker pull ghost@sha256:d720e976dd0ddbeba33063627018a52b7c8729924cc0f378a0c085b1c3fbb6a0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **148.9 MB (148905080 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ac4e78859c01c88589fe1fdaab6fed5b2ba0e54768842cec697beb0780a9b9de`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Wed, 09 Dec 2026 17:23:29 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Wed, 09 Dec 2026 17:23:52 GMT
ENV NODE_VERSION=26.15.0
# Wed, 09 Dec 2026 17:23:52 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       s390x) ARCH='s390x' OPENSSL_ARCH='linux*-s390x';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:23:52 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 17:23:52 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 17:23:52 GMT
CMD ["node"]
# Thu, 10 Dec 2026 20:18:29 GMT
ENV GOSU_VERSION=1.19
# Thu, 10 Dec 2026 20:18:29 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-mark manual ca-certificates > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 20:18:29 GMT
RUN set -eux; 	deluser node; 	rm -rf /home/node; 	groupadd --gid 1000 ghost; 	useradd --uid 1000 --gid 1000 --home-dir /home/ghost --no-create-home --shell /bin/bash ghost # buildkit
# Thu, 10 Dec 2026 20:18:29 GMT
ENV GHOST_INSTALL=/home/ghost
# Thu, 10 Dec 2026 20:18:29 GMT
ENV GHOST_CONTENT=/home/ghost/content
# Thu, 10 Dec 2026 20:18:29 GMT
ENV GHOST_VERSION=6.83.0
# Thu, 10 Dec 2026 20:18:29 GMT
ENV GHOST_SOURCE=https://github.com/TryGhost/Ghost/archive/refs/tags/v6.83.0.tar.gz
# Thu, 10 Dec 2026 20:18:29 GMT
ENV GHOST_SOURCE_SHA256=d78480d9e7001d768515e18bf78633001984bd7fe8875c906c54792efd418738
# Thu, 10 Dec 2026 20:18:29 GMT
ENV GHOST_THEME_SOURCE_VERSION=1.7.7
# Thu, 10 Dec 2026 20:18:29 GMT
ENV GHOST_THEME_SOURCE=https://github.com/TryGhost/Source/archive/refs/tags/v1.7.7.tar.gz
# Thu, 10 Dec 2026 20:18:29 GMT
ENV GHOST_THEME_SOURCE_SHA256=cac7a6b0406a73bf62333d53a4955eed88f7ec9713abffd62a974435bd815056
# Thu, 10 Dec 2026 20:19:33 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates wget; 		preBuild="$(find /root /tmp -mindepth 1 | sort)"; 	buildTmp="$(mktemp -d)"; 	mkdir "$buildTmp/home" "$buildTmp/tmp"; 	export HOME="$buildTmp/home" TMPDIR="$buildTmp/tmp" XDG_CACHE_HOME="$buildTmp/cache" XDG_DATA_HOME="$buildTmp/data" npm_config_cache="$buildTmp/npm"; 		npm install --global --prefix "$buildTmp/corepack" corepack@0.37.0; 	export PATH="$buildTmp/corepack/bin:$PATH"; 	corepack enable --install-directory "$buildTmp/corepack/bin"; 		src=/usr/src/ghost; 	mkdir -p "$src"; 	cd "$src"; 	wget -O ghost.tar.gz "$GHOST_SOURCE"; 	echo "$GHOST_SOURCE_SHA256  ghost.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file ghost.tar.gz --strip-components=1; 	rm ghost.tar.gz; 	[ "$(node -p 'require("./ghost/package.json").version')" = "$GHOST_VERSION" ]; 		themeDir='ghost/content/themes/source'; 	mkdir -p "$themeDir"; 	wget -O source.tar.gz "$GHOST_THEME_SOURCE"; 	echo "$GHOST_THEME_SOURCE_SHA256  source.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file source.tar.gz --strip-components=1 --directory "$themeDir"; 	rm source.tar.gz; 	[ "$(node -p 'require(process.argv[1]).version' "./$themeDir/package.json")" = "$GHOST_THEME_SOURCE_VERSION" ]; 		export pnpm_config_enable_global_virtual_store=false CI=true NX_NO_CLOUD=true NX_DAEMON=false NX_TUI=false HUSKY=0; 		pnpm install --frozen-lockfile --no-runtime; 		pnpm --filter-prod 'ghost^...' --recursive run build; 	pnpm --filter ghost run build:tsc; 	pnpm --filter ghost run build:assets; 	GHOST_BUILD_VERSION="$GHOST_VERSION" pnpm nx run @tryghost/admin:build; 	[ -f ghost/core/built/admin/index.html ]; 	[ -d ghost/core/built/embed-renderer ]; 		pnpm --filter ghost --config.inject-workspace-packages=true deploy --prod "$GHOST_INSTALL"; 		cd /; 	rm -rf "$src" "$buildTmp"; 		cd "$GHOST_INSTALL"; 	node scripts/prune.mts "$GHOST_INSTALL" --profile=image; 		ln -s config.production.json config.development.json; 		mv content content.orig; 	mkdir content; 	[ -f content.orig/themes/source/package.json ]; 		chown -R ghost:ghost "$GHOST_INSTALL"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		unset HOME TMPDIR; 	newTmp="$(find /tmp -mindepth 1 -maxdepth 1 | grep -vxF "$preBuild" || :)"; 	[ -z "$newTmp" ] || rm -rf $newTmp; 	leftovers="$(find /root /tmp -mindepth 1 | grep -vxF "$preBuild" || :)"; 	if [ -n "$leftovers" ]; then echo >&2 "error: the build left files behind:"; echo >&2 "$leftovers"; exit 1; fi; 		node --version; 	gosu ghost node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Thu, 10 Dec 2026 20:19:33 GMT
ENV NODE_ENV=production
# Thu, 10 Dec 2026 20:19:33 GMT
COPY --chown=ghost:ghost config.production.json /home/ghost/ # buildkit
# Thu, 10 Dec 2026 20:19:33 GMT
RUN set -eux; 	chmod 1777 "$GHOST_CONTENT"; 	cd "$GHOST_INSTALL"; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_VERSION" ]; 	node -e 'JSON.parse(require("fs").readFileSync("config.production.json"))'; 	[ "$(readlink -f config.development.json)" = "$GHOST_INSTALL/config.production.json" ] # buildkit
# Thu, 10 Dec 2026 20:19:33 GMT
WORKDIR /home/ghost
# Thu, 10 Dec 2026 20:19:33 GMT
VOLUME [/home/ghost/content]
# Thu, 10 Dec 2026 20:19:33 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 20:19:33 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 20:19:33 GMT
EXPOSE map[2368/tcp:{}]
# Thu, 10 Dec 2026 20:19:33 GMT
CMD ["node" "index.js"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:428cea4ca6d1d895f3c950d70fc5f20ca1b2be9e5371cd363d2c88c206898740`  
		Last Modified: Wed, 09 Dec 2026 17:24:08 GMT  
		Size: 3.3 KB (3313 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a4f8f92a169592b4c21a3544f3bd0195be4414717abe09953fac5a3777636e9`  
		Last Modified: Wed, 09 Dec 2026 17:24:10 GMT  
		Size: 59.8 MB (59824380 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:01d87699a5baa01ed2059cd3b365e19cef7088139445c7c63ee15173308d7181`  
		Last Modified: Wed, 09 Dec 2026 17:24:08 GMT  
		Size: 446.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84a7627e016c1c120340abd1fd677752b84623b8ac955ac0309718dfc7af88ce`  
		Last Modified: Thu, 10 Dec 2026 20:19:59 GMT  
		Size: 2.0 MB (2010588 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7dcee769c45d06cbb99e98c45cd8efd8b2be491750916597a02b99657142c8e5`  
		Last Modified: Thu, 10 Dec 2026 20:19:59 GMT  
		Size: 1.2 KB (1243 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0778fdc1ab781fa0ea92557d79421b1a3db8d0e13edef98ae8b08ff7cba7c0b2`  
		Last Modified: Thu, 10 Dec 2026 20:20:01 GMT  
		Size: 56.9 MB (56864688 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:00c74e3f4ce78ac58ffeee17692213ab559268606522b3dcd619740d37448665`  
		Last Modified: Thu, 10 Dec 2026 20:19:59 GMT  
		Size: 378.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc6b99e8a1fe711990d2613df70b8513670c4921b90d26afa3d02de95395ca68`  
		Last Modified: Thu, 10 Dec 2026 20:20:00 GMT  
		Size: 147.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24113e048dc2cafe6ceca99579a876b032b9fbe5b3fadbf5e0ed09c7a5403d81`  
		Last Modified: Thu, 10 Dec 2026 20:20:00 GMT  
		Size: 1.8 KB (1831 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6.83-next` - unknown; unknown

```console
$ docker pull ghost@sha256:e3466ccbe468b953390b598fe9f05f55bbb448cc9fd8165f3842837a117a2c3d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.6 MB (3607178 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2c5e3f79bc6de842db876e85f452c2614608c211ee3881690bfc748428ab4e3d`

```dockerfile
```

-	Layers:
	-	`sha256:d1633163145072fca2b88dd62a06611b17c25993f7ada34d340a86de2d05e0a3`  
		Last Modified: Thu, 10 Dec 2026 20:19:59 GMT  
		Size: 3.6 MB (3562980 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8e6e0837ea2f404070513d5549e25072689760e06227f786f6d8ca08f3877835`  
		Last Modified: Thu, 10 Dec 2026 20:19:59 GMT  
		Size: 44.2 KB (44198 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:6.83-next-alpine`

```console
$ docker pull ghost@sha256:9e32ab9c26edc6dd0c383a3e077620d9c34b606dfde27f95c4f624ce26452b3e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ghost:6.83-next-alpine` - linux; amd64

```console
$ docker pull ghost@sha256:212dc72e418750b94d01be9dfe72bd1f4ee41b5cee543f182611f50ed3b5d1b9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **120.4 MB (120431926 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1e15f141eda52b7a2d1eea333170745c5b4fd3e10542a1226312f26ea26fdfad`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","index.js"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Wed, 09 Dec 2026 17:24:06 GMT
ENV NODE_VERSION=26.15.0
# Wed, 09 Dec 2026 17:24:06 GMT
RUN addgroup -g 1000 node     && adduser -u 1000 -G node -s /bin/sh -D node     && apk add --no-cache         libatomic         libstdc++     && apk add --no-cache --virtual .build-deps         gnupg         curl     && ARCH= OPENSSL_ARCH='linux*' && alpineArch="$(apk --print-arch)"       && case "${alpineArch##*-}" in         x86_64) ARCH='x64' OPENSSL_ARCH=linux-x86_64;;         aarch64) OPENSSL_ARCH=linux-aarch64;;         *) echo "unsupported architecture"; exit 1 ;;       esac     && export GNUPGHOME="$(mktemp -d)"     && set -ex     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do         { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||         { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done   && if [ "$ARCH" = "x64" ]; then     curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && ln -s /usr/local/bin/node /usr/local/bin/nodejs;   else     echo "Building from source"     && apk add --no-cache --virtual .build-deps-full         binutils-gold         g++         gcc         libgcc         linux-headers         make         python3         py-setuptools         rust         cargo     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xf "node-v$NODE_VERSION.tar.xz"     && cd "node-v$NODE_VERSION"     && ./configure     && make -j$(getconf _NPROCESSORS_ONLN) V=     && make install     && apk del .build-deps-full     && cd ..     && rm -Rf "node-v$NODE_VERSION"     && rm "node-v$NODE_VERSION.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt;   fi   && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;   && apk del .build-deps   && node --version   && npm --version   && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:24:06 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 17:24:06 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 17:24:06 GMT
CMD ["node"]
# Thu, 10 Dec 2026 19:29:16 GMT
ENV GOSU_VERSION=1.19
# Thu, 10 Dec 2026 19:29:16 GMT
RUN set -eux; 	apk add --no-cache --virtual .gosu-deps ca-certificates dpkg gnupg; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 19:29:16 GMT
RUN set -eux; 	deluser node; 	rm -rf /home/node; 	addgroup -g 1000 ghost; 	adduser -u 1000 -G ghost -h /home/ghost -s /bin/sh -H -D ghost # buildkit
# Thu, 10 Dec 2026 19:29:16 GMT
ENV GHOST_INSTALL=/home/ghost
# Thu, 10 Dec 2026 19:29:16 GMT
ENV GHOST_CONTENT=/home/ghost/content
# Thu, 10 Dec 2026 19:29:16 GMT
ENV GHOST_VERSION=6.83.0
# Thu, 10 Dec 2026 19:29:16 GMT
ENV GHOST_SOURCE=https://github.com/TryGhost/Ghost/archive/refs/tags/v6.83.0.tar.gz
# Thu, 10 Dec 2026 19:29:16 GMT
ENV GHOST_SOURCE_SHA256=d78480d9e7001d768515e18bf78633001984bd7fe8875c906c54792efd418738
# Thu, 10 Dec 2026 19:29:16 GMT
ENV GHOST_THEME_SOURCE_VERSION=1.7.7
# Thu, 10 Dec 2026 19:29:16 GMT
ENV GHOST_THEME_SOURCE=https://github.com/TryGhost/Source/archive/refs/tags/v1.7.7.tar.gz
# Thu, 10 Dec 2026 19:29:16 GMT
ENV GHOST_THEME_SOURCE_SHA256=cac7a6b0406a73bf62333d53a4955eed88f7ec9713abffd62a974435bd815056
# Thu, 10 Dec 2026 19:30:08 GMT
RUN set -eux; 	preBuild="$(find /root /tmp -mindepth 1 | sort)"; 	buildTmp="$(mktemp -d)"; 	mkdir "$buildTmp/home" "$buildTmp/tmp"; 	export HOME="$buildTmp/home" TMPDIR="$buildTmp/tmp" XDG_CACHE_HOME="$buildTmp/cache" XDG_DATA_HOME="$buildTmp/data" npm_config_cache="$buildTmp/npm"; 		npm install --global --prefix "$buildTmp/corepack" corepack@0.37.0; 	export PATH="$buildTmp/corepack/bin:$PATH"; 	corepack enable --install-directory "$buildTmp/corepack/bin"; 		src=/usr/src/ghost; 	mkdir -p "$src"; 	cd "$src"; 	wget -O ghost.tar.gz "$GHOST_SOURCE"; 	echo "$GHOST_SOURCE_SHA256  ghost.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file ghost.tar.gz --strip-components=1; 	rm ghost.tar.gz; 	[ "$(node -p 'require("./ghost/package.json").version')" = "$GHOST_VERSION" ]; 		themeDir='ghost/content/themes/source'; 	mkdir -p "$themeDir"; 	wget -O source.tar.gz "$GHOST_THEME_SOURCE"; 	echo "$GHOST_THEME_SOURCE_SHA256  source.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file source.tar.gz --strip-components=1 --directory "$themeDir"; 	rm source.tar.gz; 	[ "$(node -p 'require(process.argv[1]).version' "./$themeDir/package.json")" = "$GHOST_THEME_SOURCE_VERSION" ]; 		export pnpm_config_enable_global_virtual_store=false CI=true NX_NO_CLOUD=true NX_DAEMON=false NX_TUI=false HUSKY=0; 		pnpm install --frozen-lockfile --no-runtime; 		pnpm --filter-prod 'ghost^...' --recursive run build; 	pnpm --filter ghost run build:tsc; 	pnpm --filter ghost run build:assets; 	GHOST_BUILD_VERSION="$GHOST_VERSION" pnpm nx run @tryghost/admin:build; 	[ -f ghost/core/built/admin/index.html ]; 	[ -d ghost/core/built/embed-renderer ]; 		pnpm --filter ghost --config.inject-workspace-packages=true deploy --prod "$GHOST_INSTALL"; 		cd /; 	rm -rf "$src" "$buildTmp"; 		cd "$GHOST_INSTALL"; 	node scripts/prune.mts "$GHOST_INSTALL" --profile=image; 		ln -s config.production.json config.development.json; 		mv content content.orig; 	mkdir content; 	[ -f content.orig/themes/source/package.json ]; 		chown -R ghost:ghost "$GHOST_INSTALL"; 		unset HOME TMPDIR; 	newTmp="$(find /tmp -mindepth 1 -maxdepth 1 | grep -vxF "$preBuild" || :)"; 	[ -z "$newTmp" ] || rm -rf $newTmp; 	leftovers="$(find /root /tmp -mindepth 1 | grep -vxF "$preBuild" || :)"; 	if [ -n "$leftovers" ]; then echo >&2 "error: the build left files behind:"; echo >&2 "$leftovers"; exit 1; fi; 		node --version; 	gosu ghost node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Thu, 10 Dec 2026 19:30:08 GMT
ENV NODE_ENV=production
# Thu, 10 Dec 2026 19:30:08 GMT
COPY --chown=ghost:ghost config.production.json /home/ghost/ # buildkit
# Thu, 10 Dec 2026 19:30:08 GMT
RUN set -eux; 	chmod 1777 "$GHOST_CONTENT"; 	cd "$GHOST_INSTALL"; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_VERSION" ]; 	node -e 'JSON.parse(require("fs").readFileSync("config.production.json"))'; 	[ "$(readlink -f config.development.json)" = "$GHOST_INSTALL/config.production.json" ] # buildkit
# Thu, 10 Dec 2026 19:30:08 GMT
WORKDIR /home/ghost
# Thu, 10 Dec 2026 19:30:08 GMT
VOLUME [/home/ghost/content]
# Thu, 10 Dec 2026 19:30:08 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 19:30:08 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 19:30:08 GMT
EXPOSE map[2368/tcp:{}]
# Thu, 10 Dec 2026 19:30:08 GMT
CMD ["node" "index.js"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4eddd44c54e8b76eeb3b86777e06e40afe6eb8bfe97a9a3008615f6e12095dc`  
		Last Modified: Wed, 09 Dec 2026 17:24:21 GMT  
		Size: 59.2 MB (59191923 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6d7c0bf830a5a1438a63954d3bdb82545ab103108b5ed1a516010af703dcba1`  
		Last Modified: Wed, 09 Dec 2026 17:24:19 GMT  
		Size: 442.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d771e9bb25ca60e418ac6a0ff88ea9572c9e96ae812e3107df927f502b129e2`  
		Last Modified: Thu, 10 Dec 2026 19:30:26 GMT  
		Size: 901.0 KB (900998 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de39220eae42f60313ba5350c3fcd0f50f42c6b3264f69b354a248dda353accd`  
		Last Modified: Thu, 10 Dec 2026 19:30:26 GMT  
		Size: 934.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f051fa408b802af46c4709d724a984d9687e9f2ac9a64981ac9a07b6d651edf7`  
		Last Modified: Thu, 10 Dec 2026 19:30:28 GMT  
		Size: 56.5 MB (56481572 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c49db44ac7d34471f29094492850bf32e25d90016a4427d2b7ce72a3cfe8fd3`  
		Last Modified: Thu, 10 Dec 2026 19:30:26 GMT  
		Size: 377.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a29df8da9227d4af47b6aef236967661dd9aea4e2c982b6eb317abcb8bcb1dbe`  
		Last Modified: Thu, 10 Dec 2026 19:30:27 GMT  
		Size: 149.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4719e1668523e38abb6fa13403d71c486393a70f215d4eb29022fe62f5fd6ab`  
		Last Modified: Thu, 10 Dec 2026 19:30:28 GMT  
		Size: 1.8 KB (1826 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6.83-next-alpine` - unknown; unknown

```console
$ docker pull ghost@sha256:99fa27eb352ad61ea95b436880e0d14eb6d2d35646220ba4cf918c614c9452fc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.6 MB (1580097 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bcaf25ebf8e666803ed44be3d30508fb41c125727c0ea2a2cb487f7cd16bb032`

```dockerfile
```

-	Layers:
	-	`sha256:4c430f691e1d30bbdfb6d5db1a52176502bbb6117625f9e12558460d8aca6259`  
		Last Modified: Thu, 10 Dec 2026 19:30:26 GMT  
		Size: 1.5 MB (1539943 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:eaf3e8f8d82892cfac5c3afa99d3fcf14473bebf0f14d263f850380a5aa853f2`  
		Last Modified: Thu, 10 Dec 2026 19:30:26 GMT  
		Size: 40.2 KB (40154 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:6.83-next-alpine` - linux; arm64 variant v8

```console
$ docker pull ghost@sha256:a1bda2d8d403cd255b31fd8536cb2f7eefcc85ad40d0930bcbc9495549d98097
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **125.8 MB (125836704 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e488f814fa3d41cbf088ee0789c3fe5a3e86aacfa4c288db97eebe530c198990`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","index.js"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Wed, 09 Dec 2026 18:44:38 GMT
ENV NODE_VERSION=26.15.0
# Wed, 09 Dec 2026 18:44:38 GMT
RUN addgroup -g 1000 node     && adduser -u 1000 -G node -s /bin/sh -D node     && apk add --no-cache         libatomic         libstdc++     && apk add --no-cache --virtual .build-deps         gnupg         curl     && ARCH= OPENSSL_ARCH='linux*' && alpineArch="$(apk --print-arch)"       && case "${alpineArch##*-}" in         x86_64) ARCH='x64' OPENSSL_ARCH=linux-x86_64;;         aarch64) OPENSSL_ARCH=linux-aarch64;;         *) echo "unsupported architecture"; exit 1 ;;       esac     && export GNUPGHOME="$(mktemp -d)"     && set -ex     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do         { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||         { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done   && if [ "$ARCH" = "x64" ]; then     curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && ln -s /usr/local/bin/node /usr/local/bin/nodejs;   else     echo "Building from source"     && apk add --no-cache --virtual .build-deps-full         binutils-gold         g++         gcc         libgcc         linux-headers         make         python3         py-setuptools         rust         cargo     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xf "node-v$NODE_VERSION.tar.xz"     && cd "node-v$NODE_VERSION"     && ./configure     && make -j$(getconf _NPROCESSORS_ONLN) V=     && make install     && apk del .build-deps-full     && cd ..     && rm -Rf "node-v$NODE_VERSION"     && rm "node-v$NODE_VERSION.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt;   fi   && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;   && apk del .build-deps   && node --version   && npm --version   && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 18:44:38 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 18:44:38 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 18:44:38 GMT
CMD ["node"]
# Thu, 10 Dec 2026 20:18:24 GMT
ENV GOSU_VERSION=1.19
# Thu, 10 Dec 2026 20:18:24 GMT
RUN set -eux; 	apk add --no-cache --virtual .gosu-deps ca-certificates dpkg gnupg; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 20:18:24 GMT
RUN set -eux; 	deluser node; 	rm -rf /home/node; 	addgroup -g 1000 ghost; 	adduser -u 1000 -G ghost -h /home/ghost -s /bin/sh -H -D ghost # buildkit
# Thu, 10 Dec 2026 20:18:24 GMT
ENV GHOST_INSTALL=/home/ghost
# Thu, 10 Dec 2026 20:18:24 GMT
ENV GHOST_CONTENT=/home/ghost/content
# Thu, 10 Dec 2026 20:18:24 GMT
ENV GHOST_VERSION=6.83.0
# Thu, 10 Dec 2026 20:18:24 GMT
ENV GHOST_SOURCE=https://github.com/TryGhost/Ghost/archive/refs/tags/v6.83.0.tar.gz
# Thu, 10 Dec 2026 20:18:24 GMT
ENV GHOST_SOURCE_SHA256=d78480d9e7001d768515e18bf78633001984bd7fe8875c906c54792efd418738
# Thu, 10 Dec 2026 20:18:24 GMT
ENV GHOST_THEME_SOURCE_VERSION=1.7.7
# Thu, 10 Dec 2026 20:18:24 GMT
ENV GHOST_THEME_SOURCE=https://github.com/TryGhost/Source/archive/refs/tags/v1.7.7.tar.gz
# Thu, 10 Dec 2026 20:18:24 GMT
ENV GHOST_THEME_SOURCE_SHA256=cac7a6b0406a73bf62333d53a4955eed88f7ec9713abffd62a974435bd815056
# Thu, 10 Dec 2026 20:19:23 GMT
RUN set -eux; 	preBuild="$(find /root /tmp -mindepth 1 | sort)"; 	buildTmp="$(mktemp -d)"; 	mkdir "$buildTmp/home" "$buildTmp/tmp"; 	export HOME="$buildTmp/home" TMPDIR="$buildTmp/tmp" XDG_CACHE_HOME="$buildTmp/cache" XDG_DATA_HOME="$buildTmp/data" npm_config_cache="$buildTmp/npm"; 		npm install --global --prefix "$buildTmp/corepack" corepack@0.37.0; 	export PATH="$buildTmp/corepack/bin:$PATH"; 	corepack enable --install-directory "$buildTmp/corepack/bin"; 		src=/usr/src/ghost; 	mkdir -p "$src"; 	cd "$src"; 	wget -O ghost.tar.gz "$GHOST_SOURCE"; 	echo "$GHOST_SOURCE_SHA256  ghost.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file ghost.tar.gz --strip-components=1; 	rm ghost.tar.gz; 	[ "$(node -p 'require("./ghost/package.json").version')" = "$GHOST_VERSION" ]; 		themeDir='ghost/content/themes/source'; 	mkdir -p "$themeDir"; 	wget -O source.tar.gz "$GHOST_THEME_SOURCE"; 	echo "$GHOST_THEME_SOURCE_SHA256  source.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file source.tar.gz --strip-components=1 --directory "$themeDir"; 	rm source.tar.gz; 	[ "$(node -p 'require(process.argv[1]).version' "./$themeDir/package.json")" = "$GHOST_THEME_SOURCE_VERSION" ]; 		export pnpm_config_enable_global_virtual_store=false CI=true NX_NO_CLOUD=true NX_DAEMON=false NX_TUI=false HUSKY=0; 		pnpm install --frozen-lockfile --no-runtime; 		pnpm --filter-prod 'ghost^...' --recursive run build; 	pnpm --filter ghost run build:tsc; 	pnpm --filter ghost run build:assets; 	GHOST_BUILD_VERSION="$GHOST_VERSION" pnpm nx run @tryghost/admin:build; 	[ -f ghost/core/built/admin/index.html ]; 	[ -d ghost/core/built/embed-renderer ]; 		pnpm --filter ghost --config.inject-workspace-packages=true deploy --prod "$GHOST_INSTALL"; 		cd /; 	rm -rf "$src" "$buildTmp"; 		cd "$GHOST_INSTALL"; 	node scripts/prune.mts "$GHOST_INSTALL" --profile=image; 		ln -s config.production.json config.development.json; 		mv content content.orig; 	mkdir content; 	[ -f content.orig/themes/source/package.json ]; 		chown -R ghost:ghost "$GHOST_INSTALL"; 		unset HOME TMPDIR; 	newTmp="$(find /tmp -mindepth 1 -maxdepth 1 | grep -vxF "$preBuild" || :)"; 	[ -z "$newTmp" ] || rm -rf $newTmp; 	leftovers="$(find /root /tmp -mindepth 1 | grep -vxF "$preBuild" || :)"; 	if [ -n "$leftovers" ]; then echo >&2 "error: the build left files behind:"; echo >&2 "$leftovers"; exit 1; fi; 		node --version; 	gosu ghost node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Thu, 10 Dec 2026 20:19:23 GMT
ENV NODE_ENV=production
# Thu, 10 Dec 2026 20:19:24 GMT
COPY --chown=ghost:ghost config.production.json /home/ghost/ # buildkit
# Thu, 10 Dec 2026 20:19:24 GMT
RUN set -eux; 	chmod 1777 "$GHOST_CONTENT"; 	cd "$GHOST_INSTALL"; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_VERSION" ]; 	node -e 'JSON.parse(require("fs").readFileSync("config.production.json"))'; 	[ "$(readlink -f config.development.json)" = "$GHOST_INSTALL/config.production.json" ] # buildkit
# Thu, 10 Dec 2026 20:19:24 GMT
WORKDIR /home/ghost
# Thu, 10 Dec 2026 20:19:24 GMT
VOLUME [/home/ghost/content]
# Thu, 10 Dec 2026 20:19:24 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 20:19:24 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 20:19:24 GMT
EXPOSE map[2368/tcp:{}]
# Thu, 10 Dec 2026 20:19:24 GMT
CMD ["node" "index.js"]
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d3dc208ba784127c1569d245df1d3fb3d38dc9176b3b9ee7b20083a50438364`  
		Last Modified: Wed, 09 Dec 2026 18:44:57 GMT  
		Size: 63.8 MB (63836640 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff88c14cc433b5594d7e27ac4a744c04a759fc63cf24ce98d32cdab996c02e7b`  
		Last Modified: Wed, 09 Dec 2026 18:44:54 GMT  
		Size: 445.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c116d6912d46f935d4912a827b359a45c2c823ba32b15a4543a53ea5a399727e`  
		Last Modified: Thu, 10 Dec 2026 20:19:46 GMT  
		Size: 853.8 KB (853758 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c3b090c419e9a99ce916ab21e29d6038dc9e4af81663f0097eea658c2cfe9433`  
		Last Modified: Thu, 10 Dec 2026 20:19:46 GMT  
		Size: 935.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5b48d379acd8ce6a7c144a1839cea99df62d7da0ce162b7809b947e6dc17632`  
		Last Modified: Thu, 10 Dec 2026 20:19:48 GMT  
		Size: 57.0 MB (56951945 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:853c3f6c31a2cdfcc0092a9ec0ef3afbbad71139d0130ed1f413bfe68b39d387`  
		Last Modified: Thu, 10 Dec 2026 20:19:46 GMT  
		Size: 378.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:50f1e6f9acef9902f6647674310859918ed4ba1b2789f6ab8227e8afd571efea`  
		Last Modified: Thu, 10 Dec 2026 20:19:48 GMT  
		Size: 148.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ae4932100702ffb57be7a30838d9d68ce53ad7f72980760115bb7aaeaa965a04`  
		Last Modified: Thu, 10 Dec 2026 20:19:48 GMT  
		Size: 1.8 KB (1828 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6.83-next-alpine` - unknown; unknown

```console
$ docker pull ghost@sha256:0b90ef05c8fa91f1fcac6c90cda6e72cc5dab4ee36474ee5db147e9e1d70bc25
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.6 MB (1579778 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fd4bd2fb1eef6d15a167baf8aae231331bcd59f91728479ea71b66562b7ac756`

```dockerfile
```

-	Layers:
	-	`sha256:f94c43b416a358a7b73616c942de26846a6ff5bd58dd49ded82aa947d3ecd59a`  
		Last Modified: Thu, 10 Dec 2026 20:19:46 GMT  
		Size: 1.5 MB (1539427 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:104ee735375f24c14db001d05c6a64249deb92b9cab16f103d2c6cec42931185`  
		Last Modified: Thu, 10 Dec 2026 20:19:46 GMT  
		Size: 40.4 KB (40351 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:6.83-next-alpine3.24`

```console
$ docker pull ghost@sha256:9e32ab9c26edc6dd0c383a3e077620d9c34b606dfde27f95c4f624ce26452b3e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ghost:6.83-next-alpine3.24` - linux; amd64

```console
$ docker pull ghost@sha256:212dc72e418750b94d01be9dfe72bd1f4ee41b5cee543f182611f50ed3b5d1b9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **120.4 MB (120431926 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1e15f141eda52b7a2d1eea333170745c5b4fd3e10542a1226312f26ea26fdfad`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","index.js"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Wed, 09 Dec 2026 17:24:06 GMT
ENV NODE_VERSION=26.15.0
# Wed, 09 Dec 2026 17:24:06 GMT
RUN addgroup -g 1000 node     && adduser -u 1000 -G node -s /bin/sh -D node     && apk add --no-cache         libatomic         libstdc++     && apk add --no-cache --virtual .build-deps         gnupg         curl     && ARCH= OPENSSL_ARCH='linux*' && alpineArch="$(apk --print-arch)"       && case "${alpineArch##*-}" in         x86_64) ARCH='x64' OPENSSL_ARCH=linux-x86_64;;         aarch64) OPENSSL_ARCH=linux-aarch64;;         *) echo "unsupported architecture"; exit 1 ;;       esac     && export GNUPGHOME="$(mktemp -d)"     && set -ex     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do         { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||         { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done   && if [ "$ARCH" = "x64" ]; then     curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && ln -s /usr/local/bin/node /usr/local/bin/nodejs;   else     echo "Building from source"     && apk add --no-cache --virtual .build-deps-full         binutils-gold         g++         gcc         libgcc         linux-headers         make         python3         py-setuptools         rust         cargo     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xf "node-v$NODE_VERSION.tar.xz"     && cd "node-v$NODE_VERSION"     && ./configure     && make -j$(getconf _NPROCESSORS_ONLN) V=     && make install     && apk del .build-deps-full     && cd ..     && rm -Rf "node-v$NODE_VERSION"     && rm "node-v$NODE_VERSION.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt;   fi   && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;   && apk del .build-deps   && node --version   && npm --version   && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:24:06 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 17:24:06 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 17:24:06 GMT
CMD ["node"]
# Thu, 10 Dec 2026 19:29:16 GMT
ENV GOSU_VERSION=1.19
# Thu, 10 Dec 2026 19:29:16 GMT
RUN set -eux; 	apk add --no-cache --virtual .gosu-deps ca-certificates dpkg gnupg; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 19:29:16 GMT
RUN set -eux; 	deluser node; 	rm -rf /home/node; 	addgroup -g 1000 ghost; 	adduser -u 1000 -G ghost -h /home/ghost -s /bin/sh -H -D ghost # buildkit
# Thu, 10 Dec 2026 19:29:16 GMT
ENV GHOST_INSTALL=/home/ghost
# Thu, 10 Dec 2026 19:29:16 GMT
ENV GHOST_CONTENT=/home/ghost/content
# Thu, 10 Dec 2026 19:29:16 GMT
ENV GHOST_VERSION=6.83.0
# Thu, 10 Dec 2026 19:29:16 GMT
ENV GHOST_SOURCE=https://github.com/TryGhost/Ghost/archive/refs/tags/v6.83.0.tar.gz
# Thu, 10 Dec 2026 19:29:16 GMT
ENV GHOST_SOURCE_SHA256=d78480d9e7001d768515e18bf78633001984bd7fe8875c906c54792efd418738
# Thu, 10 Dec 2026 19:29:16 GMT
ENV GHOST_THEME_SOURCE_VERSION=1.7.7
# Thu, 10 Dec 2026 19:29:16 GMT
ENV GHOST_THEME_SOURCE=https://github.com/TryGhost/Source/archive/refs/tags/v1.7.7.tar.gz
# Thu, 10 Dec 2026 19:29:16 GMT
ENV GHOST_THEME_SOURCE_SHA256=cac7a6b0406a73bf62333d53a4955eed88f7ec9713abffd62a974435bd815056
# Thu, 10 Dec 2026 19:30:08 GMT
RUN set -eux; 	preBuild="$(find /root /tmp -mindepth 1 | sort)"; 	buildTmp="$(mktemp -d)"; 	mkdir "$buildTmp/home" "$buildTmp/tmp"; 	export HOME="$buildTmp/home" TMPDIR="$buildTmp/tmp" XDG_CACHE_HOME="$buildTmp/cache" XDG_DATA_HOME="$buildTmp/data" npm_config_cache="$buildTmp/npm"; 		npm install --global --prefix "$buildTmp/corepack" corepack@0.37.0; 	export PATH="$buildTmp/corepack/bin:$PATH"; 	corepack enable --install-directory "$buildTmp/corepack/bin"; 		src=/usr/src/ghost; 	mkdir -p "$src"; 	cd "$src"; 	wget -O ghost.tar.gz "$GHOST_SOURCE"; 	echo "$GHOST_SOURCE_SHA256  ghost.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file ghost.tar.gz --strip-components=1; 	rm ghost.tar.gz; 	[ "$(node -p 'require("./ghost/package.json").version')" = "$GHOST_VERSION" ]; 		themeDir='ghost/content/themes/source'; 	mkdir -p "$themeDir"; 	wget -O source.tar.gz "$GHOST_THEME_SOURCE"; 	echo "$GHOST_THEME_SOURCE_SHA256  source.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file source.tar.gz --strip-components=1 --directory "$themeDir"; 	rm source.tar.gz; 	[ "$(node -p 'require(process.argv[1]).version' "./$themeDir/package.json")" = "$GHOST_THEME_SOURCE_VERSION" ]; 		export pnpm_config_enable_global_virtual_store=false CI=true NX_NO_CLOUD=true NX_DAEMON=false NX_TUI=false HUSKY=0; 		pnpm install --frozen-lockfile --no-runtime; 		pnpm --filter-prod 'ghost^...' --recursive run build; 	pnpm --filter ghost run build:tsc; 	pnpm --filter ghost run build:assets; 	GHOST_BUILD_VERSION="$GHOST_VERSION" pnpm nx run @tryghost/admin:build; 	[ -f ghost/core/built/admin/index.html ]; 	[ -d ghost/core/built/embed-renderer ]; 		pnpm --filter ghost --config.inject-workspace-packages=true deploy --prod "$GHOST_INSTALL"; 		cd /; 	rm -rf "$src" "$buildTmp"; 		cd "$GHOST_INSTALL"; 	node scripts/prune.mts "$GHOST_INSTALL" --profile=image; 		ln -s config.production.json config.development.json; 		mv content content.orig; 	mkdir content; 	[ -f content.orig/themes/source/package.json ]; 		chown -R ghost:ghost "$GHOST_INSTALL"; 		unset HOME TMPDIR; 	newTmp="$(find /tmp -mindepth 1 -maxdepth 1 | grep -vxF "$preBuild" || :)"; 	[ -z "$newTmp" ] || rm -rf $newTmp; 	leftovers="$(find /root /tmp -mindepth 1 | grep -vxF "$preBuild" || :)"; 	if [ -n "$leftovers" ]; then echo >&2 "error: the build left files behind:"; echo >&2 "$leftovers"; exit 1; fi; 		node --version; 	gosu ghost node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Thu, 10 Dec 2026 19:30:08 GMT
ENV NODE_ENV=production
# Thu, 10 Dec 2026 19:30:08 GMT
COPY --chown=ghost:ghost config.production.json /home/ghost/ # buildkit
# Thu, 10 Dec 2026 19:30:08 GMT
RUN set -eux; 	chmod 1777 "$GHOST_CONTENT"; 	cd "$GHOST_INSTALL"; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_VERSION" ]; 	node -e 'JSON.parse(require("fs").readFileSync("config.production.json"))'; 	[ "$(readlink -f config.development.json)" = "$GHOST_INSTALL/config.production.json" ] # buildkit
# Thu, 10 Dec 2026 19:30:08 GMT
WORKDIR /home/ghost
# Thu, 10 Dec 2026 19:30:08 GMT
VOLUME [/home/ghost/content]
# Thu, 10 Dec 2026 19:30:08 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 19:30:08 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 19:30:08 GMT
EXPOSE map[2368/tcp:{}]
# Thu, 10 Dec 2026 19:30:08 GMT
CMD ["node" "index.js"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4eddd44c54e8b76eeb3b86777e06e40afe6eb8bfe97a9a3008615f6e12095dc`  
		Last Modified: Wed, 09 Dec 2026 17:24:21 GMT  
		Size: 59.2 MB (59191923 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6d7c0bf830a5a1438a63954d3bdb82545ab103108b5ed1a516010af703dcba1`  
		Last Modified: Wed, 09 Dec 2026 17:24:19 GMT  
		Size: 442.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d771e9bb25ca60e418ac6a0ff88ea9572c9e96ae812e3107df927f502b129e2`  
		Last Modified: Thu, 10 Dec 2026 19:30:26 GMT  
		Size: 901.0 KB (900998 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de39220eae42f60313ba5350c3fcd0f50f42c6b3264f69b354a248dda353accd`  
		Last Modified: Thu, 10 Dec 2026 19:30:26 GMT  
		Size: 934.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f051fa408b802af46c4709d724a984d9687e9f2ac9a64981ac9a07b6d651edf7`  
		Last Modified: Thu, 10 Dec 2026 19:30:28 GMT  
		Size: 56.5 MB (56481572 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c49db44ac7d34471f29094492850bf32e25d90016a4427d2b7ce72a3cfe8fd3`  
		Last Modified: Thu, 10 Dec 2026 19:30:26 GMT  
		Size: 377.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a29df8da9227d4af47b6aef236967661dd9aea4e2c982b6eb317abcb8bcb1dbe`  
		Last Modified: Thu, 10 Dec 2026 19:30:27 GMT  
		Size: 149.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4719e1668523e38abb6fa13403d71c486393a70f215d4eb29022fe62f5fd6ab`  
		Last Modified: Thu, 10 Dec 2026 19:30:28 GMT  
		Size: 1.8 KB (1826 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6.83-next-alpine3.24` - unknown; unknown

```console
$ docker pull ghost@sha256:99fa27eb352ad61ea95b436880e0d14eb6d2d35646220ba4cf918c614c9452fc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.6 MB (1580097 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bcaf25ebf8e666803ed44be3d30508fb41c125727c0ea2a2cb487f7cd16bb032`

```dockerfile
```

-	Layers:
	-	`sha256:4c430f691e1d30bbdfb6d5db1a52176502bbb6117625f9e12558460d8aca6259`  
		Last Modified: Thu, 10 Dec 2026 19:30:26 GMT  
		Size: 1.5 MB (1539943 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:eaf3e8f8d82892cfac5c3afa99d3fcf14473bebf0f14d263f850380a5aa853f2`  
		Last Modified: Thu, 10 Dec 2026 19:30:26 GMT  
		Size: 40.2 KB (40154 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:6.83-next-alpine3.24` - linux; arm64 variant v8

```console
$ docker pull ghost@sha256:a1bda2d8d403cd255b31fd8536cb2f7eefcc85ad40d0930bcbc9495549d98097
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **125.8 MB (125836704 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e488f814fa3d41cbf088ee0789c3fe5a3e86aacfa4c288db97eebe530c198990`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","index.js"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Wed, 09 Dec 2026 18:44:38 GMT
ENV NODE_VERSION=26.15.0
# Wed, 09 Dec 2026 18:44:38 GMT
RUN addgroup -g 1000 node     && adduser -u 1000 -G node -s /bin/sh -D node     && apk add --no-cache         libatomic         libstdc++     && apk add --no-cache --virtual .build-deps         gnupg         curl     && ARCH= OPENSSL_ARCH='linux*' && alpineArch="$(apk --print-arch)"       && case "${alpineArch##*-}" in         x86_64) ARCH='x64' OPENSSL_ARCH=linux-x86_64;;         aarch64) OPENSSL_ARCH=linux-aarch64;;         *) echo "unsupported architecture"; exit 1 ;;       esac     && export GNUPGHOME="$(mktemp -d)"     && set -ex     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do         { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||         { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done   && if [ "$ARCH" = "x64" ]; then     curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && ln -s /usr/local/bin/node /usr/local/bin/nodejs;   else     echo "Building from source"     && apk add --no-cache --virtual .build-deps-full         binutils-gold         g++         gcc         libgcc         linux-headers         make         python3         py-setuptools         rust         cargo     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xf "node-v$NODE_VERSION.tar.xz"     && cd "node-v$NODE_VERSION"     && ./configure     && make -j$(getconf _NPROCESSORS_ONLN) V=     && make install     && apk del .build-deps-full     && cd ..     && rm -Rf "node-v$NODE_VERSION"     && rm "node-v$NODE_VERSION.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt;   fi   && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;   && apk del .build-deps   && node --version   && npm --version   && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 18:44:38 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 18:44:38 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 18:44:38 GMT
CMD ["node"]
# Thu, 10 Dec 2026 20:18:24 GMT
ENV GOSU_VERSION=1.19
# Thu, 10 Dec 2026 20:18:24 GMT
RUN set -eux; 	apk add --no-cache --virtual .gosu-deps ca-certificates dpkg gnupg; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 20:18:24 GMT
RUN set -eux; 	deluser node; 	rm -rf /home/node; 	addgroup -g 1000 ghost; 	adduser -u 1000 -G ghost -h /home/ghost -s /bin/sh -H -D ghost # buildkit
# Thu, 10 Dec 2026 20:18:24 GMT
ENV GHOST_INSTALL=/home/ghost
# Thu, 10 Dec 2026 20:18:24 GMT
ENV GHOST_CONTENT=/home/ghost/content
# Thu, 10 Dec 2026 20:18:24 GMT
ENV GHOST_VERSION=6.83.0
# Thu, 10 Dec 2026 20:18:24 GMT
ENV GHOST_SOURCE=https://github.com/TryGhost/Ghost/archive/refs/tags/v6.83.0.tar.gz
# Thu, 10 Dec 2026 20:18:24 GMT
ENV GHOST_SOURCE_SHA256=d78480d9e7001d768515e18bf78633001984bd7fe8875c906c54792efd418738
# Thu, 10 Dec 2026 20:18:24 GMT
ENV GHOST_THEME_SOURCE_VERSION=1.7.7
# Thu, 10 Dec 2026 20:18:24 GMT
ENV GHOST_THEME_SOURCE=https://github.com/TryGhost/Source/archive/refs/tags/v1.7.7.tar.gz
# Thu, 10 Dec 2026 20:18:24 GMT
ENV GHOST_THEME_SOURCE_SHA256=cac7a6b0406a73bf62333d53a4955eed88f7ec9713abffd62a974435bd815056
# Thu, 10 Dec 2026 20:19:23 GMT
RUN set -eux; 	preBuild="$(find /root /tmp -mindepth 1 | sort)"; 	buildTmp="$(mktemp -d)"; 	mkdir "$buildTmp/home" "$buildTmp/tmp"; 	export HOME="$buildTmp/home" TMPDIR="$buildTmp/tmp" XDG_CACHE_HOME="$buildTmp/cache" XDG_DATA_HOME="$buildTmp/data" npm_config_cache="$buildTmp/npm"; 		npm install --global --prefix "$buildTmp/corepack" corepack@0.37.0; 	export PATH="$buildTmp/corepack/bin:$PATH"; 	corepack enable --install-directory "$buildTmp/corepack/bin"; 		src=/usr/src/ghost; 	mkdir -p "$src"; 	cd "$src"; 	wget -O ghost.tar.gz "$GHOST_SOURCE"; 	echo "$GHOST_SOURCE_SHA256  ghost.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file ghost.tar.gz --strip-components=1; 	rm ghost.tar.gz; 	[ "$(node -p 'require("./ghost/package.json").version')" = "$GHOST_VERSION" ]; 		themeDir='ghost/content/themes/source'; 	mkdir -p "$themeDir"; 	wget -O source.tar.gz "$GHOST_THEME_SOURCE"; 	echo "$GHOST_THEME_SOURCE_SHA256  source.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file source.tar.gz --strip-components=1 --directory "$themeDir"; 	rm source.tar.gz; 	[ "$(node -p 'require(process.argv[1]).version' "./$themeDir/package.json")" = "$GHOST_THEME_SOURCE_VERSION" ]; 		export pnpm_config_enable_global_virtual_store=false CI=true NX_NO_CLOUD=true NX_DAEMON=false NX_TUI=false HUSKY=0; 		pnpm install --frozen-lockfile --no-runtime; 		pnpm --filter-prod 'ghost^...' --recursive run build; 	pnpm --filter ghost run build:tsc; 	pnpm --filter ghost run build:assets; 	GHOST_BUILD_VERSION="$GHOST_VERSION" pnpm nx run @tryghost/admin:build; 	[ -f ghost/core/built/admin/index.html ]; 	[ -d ghost/core/built/embed-renderer ]; 		pnpm --filter ghost --config.inject-workspace-packages=true deploy --prod "$GHOST_INSTALL"; 		cd /; 	rm -rf "$src" "$buildTmp"; 		cd "$GHOST_INSTALL"; 	node scripts/prune.mts "$GHOST_INSTALL" --profile=image; 		ln -s config.production.json config.development.json; 		mv content content.orig; 	mkdir content; 	[ -f content.orig/themes/source/package.json ]; 		chown -R ghost:ghost "$GHOST_INSTALL"; 		unset HOME TMPDIR; 	newTmp="$(find /tmp -mindepth 1 -maxdepth 1 | grep -vxF "$preBuild" || :)"; 	[ -z "$newTmp" ] || rm -rf $newTmp; 	leftovers="$(find /root /tmp -mindepth 1 | grep -vxF "$preBuild" || :)"; 	if [ -n "$leftovers" ]; then echo >&2 "error: the build left files behind:"; echo >&2 "$leftovers"; exit 1; fi; 		node --version; 	gosu ghost node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Thu, 10 Dec 2026 20:19:23 GMT
ENV NODE_ENV=production
# Thu, 10 Dec 2026 20:19:24 GMT
COPY --chown=ghost:ghost config.production.json /home/ghost/ # buildkit
# Thu, 10 Dec 2026 20:19:24 GMT
RUN set -eux; 	chmod 1777 "$GHOST_CONTENT"; 	cd "$GHOST_INSTALL"; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_VERSION" ]; 	node -e 'JSON.parse(require("fs").readFileSync("config.production.json"))'; 	[ "$(readlink -f config.development.json)" = "$GHOST_INSTALL/config.production.json" ] # buildkit
# Thu, 10 Dec 2026 20:19:24 GMT
WORKDIR /home/ghost
# Thu, 10 Dec 2026 20:19:24 GMT
VOLUME [/home/ghost/content]
# Thu, 10 Dec 2026 20:19:24 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 20:19:24 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 20:19:24 GMT
EXPOSE map[2368/tcp:{}]
# Thu, 10 Dec 2026 20:19:24 GMT
CMD ["node" "index.js"]
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d3dc208ba784127c1569d245df1d3fb3d38dc9176b3b9ee7b20083a50438364`  
		Last Modified: Wed, 09 Dec 2026 18:44:57 GMT  
		Size: 63.8 MB (63836640 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff88c14cc433b5594d7e27ac4a744c04a759fc63cf24ce98d32cdab996c02e7b`  
		Last Modified: Wed, 09 Dec 2026 18:44:54 GMT  
		Size: 445.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c116d6912d46f935d4912a827b359a45c2c823ba32b15a4543a53ea5a399727e`  
		Last Modified: Thu, 10 Dec 2026 20:19:46 GMT  
		Size: 853.8 KB (853758 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c3b090c419e9a99ce916ab21e29d6038dc9e4af81663f0097eea658c2cfe9433`  
		Last Modified: Thu, 10 Dec 2026 20:19:46 GMT  
		Size: 935.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5b48d379acd8ce6a7c144a1839cea99df62d7da0ce162b7809b947e6dc17632`  
		Last Modified: Thu, 10 Dec 2026 20:19:48 GMT  
		Size: 57.0 MB (56951945 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:853c3f6c31a2cdfcc0092a9ec0ef3afbbad71139d0130ed1f413bfe68b39d387`  
		Last Modified: Thu, 10 Dec 2026 20:19:46 GMT  
		Size: 378.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:50f1e6f9acef9902f6647674310859918ed4ba1b2789f6ab8227e8afd571efea`  
		Last Modified: Thu, 10 Dec 2026 20:19:48 GMT  
		Size: 148.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ae4932100702ffb57be7a30838d9d68ce53ad7f72980760115bb7aaeaa965a04`  
		Last Modified: Thu, 10 Dec 2026 20:19:48 GMT  
		Size: 1.8 KB (1828 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6.83-next-alpine3.24` - unknown; unknown

```console
$ docker pull ghost@sha256:0b90ef05c8fa91f1fcac6c90cda6e72cc5dab4ee36474ee5db147e9e1d70bc25
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.6 MB (1579778 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fd4bd2fb1eef6d15a167baf8aae231331bcd59f91728479ea71b66562b7ac756`

```dockerfile
```

-	Layers:
	-	`sha256:f94c43b416a358a7b73616c942de26846a6ff5bd58dd49ded82aa947d3ecd59a`  
		Last Modified: Thu, 10 Dec 2026 20:19:46 GMT  
		Size: 1.5 MB (1539427 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:104ee735375f24c14db001d05c6a64249deb92b9cab16f103d2c6cec42931185`  
		Last Modified: Thu, 10 Dec 2026 20:19:46 GMT  
		Size: 40.4 KB (40351 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:6.83-next-trixie`

```console
$ docker pull ghost@sha256:f0ae7d6f2898fcfa8db882b7f3ac5a2bf40e1744d00d158f790995fdcd32384d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ghost:6.83-next-trixie` - linux; amd64

```console
$ docker pull ghost@sha256:6a4f5f8e86282ad7004c34e1d7cb4054df89db01a12b40e5b2048ac1d76ca2a2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **148.5 MB (148480464 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c7aef83a32da4f99a3c7ababffb1ee607421535560967cf3d90e86474d369b70`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Wed, 09 Dec 2026 17:24:22 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Wed, 09 Dec 2026 17:24:44 GMT
ENV NODE_VERSION=26.15.0
# Wed, 09 Dec 2026 17:24:44 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       s390x) ARCH='s390x' OPENSSL_ARCH='linux*-s390x';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:24:44 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 17:24:44 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 17:24:44 GMT
CMD ["node"]
# Thu, 10 Dec 2026 19:29:18 GMT
ENV GOSU_VERSION=1.19
# Thu, 10 Dec 2026 19:29:18 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-mark manual ca-certificates > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 19:29:18 GMT
RUN set -eux; 	deluser node; 	rm -rf /home/node; 	groupadd --gid 1000 ghost; 	useradd --uid 1000 --gid 1000 --home-dir /home/ghost --no-create-home --shell /bin/bash ghost # buildkit
# Thu, 10 Dec 2026 19:29:18 GMT
ENV GHOST_INSTALL=/home/ghost
# Thu, 10 Dec 2026 19:29:18 GMT
ENV GHOST_CONTENT=/home/ghost/content
# Thu, 10 Dec 2026 19:29:18 GMT
ENV GHOST_VERSION=6.83.0
# Thu, 10 Dec 2026 19:29:18 GMT
ENV GHOST_SOURCE=https://github.com/TryGhost/Ghost/archive/refs/tags/v6.83.0.tar.gz
# Thu, 10 Dec 2026 19:29:18 GMT
ENV GHOST_SOURCE_SHA256=d78480d9e7001d768515e18bf78633001984bd7fe8875c906c54792efd418738
# Thu, 10 Dec 2026 19:29:18 GMT
ENV GHOST_THEME_SOURCE_VERSION=1.7.7
# Thu, 10 Dec 2026 19:29:18 GMT
ENV GHOST_THEME_SOURCE=https://github.com/TryGhost/Source/archive/refs/tags/v1.7.7.tar.gz
# Thu, 10 Dec 2026 19:29:18 GMT
ENV GHOST_THEME_SOURCE_SHA256=cac7a6b0406a73bf62333d53a4955eed88f7ec9713abffd62a974435bd815056
# Thu, 10 Dec 2026 19:30:20 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates wget; 		preBuild="$(find /root /tmp -mindepth 1 | sort)"; 	buildTmp="$(mktemp -d)"; 	mkdir "$buildTmp/home" "$buildTmp/tmp"; 	export HOME="$buildTmp/home" TMPDIR="$buildTmp/tmp" XDG_CACHE_HOME="$buildTmp/cache" XDG_DATA_HOME="$buildTmp/data" npm_config_cache="$buildTmp/npm"; 		npm install --global --prefix "$buildTmp/corepack" corepack@0.37.0; 	export PATH="$buildTmp/corepack/bin:$PATH"; 	corepack enable --install-directory "$buildTmp/corepack/bin"; 		src=/usr/src/ghost; 	mkdir -p "$src"; 	cd "$src"; 	wget -O ghost.tar.gz "$GHOST_SOURCE"; 	echo "$GHOST_SOURCE_SHA256  ghost.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file ghost.tar.gz --strip-components=1; 	rm ghost.tar.gz; 	[ "$(node -p 'require("./ghost/package.json").version')" = "$GHOST_VERSION" ]; 		themeDir='ghost/content/themes/source'; 	mkdir -p "$themeDir"; 	wget -O source.tar.gz "$GHOST_THEME_SOURCE"; 	echo "$GHOST_THEME_SOURCE_SHA256  source.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file source.tar.gz --strip-components=1 --directory "$themeDir"; 	rm source.tar.gz; 	[ "$(node -p 'require(process.argv[1]).version' "./$themeDir/package.json")" = "$GHOST_THEME_SOURCE_VERSION" ]; 		export pnpm_config_enable_global_virtual_store=false CI=true NX_NO_CLOUD=true NX_DAEMON=false NX_TUI=false HUSKY=0; 		pnpm install --frozen-lockfile --no-runtime; 		pnpm --filter-prod 'ghost^...' --recursive run build; 	pnpm --filter ghost run build:tsc; 	pnpm --filter ghost run build:assets; 	GHOST_BUILD_VERSION="$GHOST_VERSION" pnpm nx run @tryghost/admin:build; 	[ -f ghost/core/built/admin/index.html ]; 	[ -d ghost/core/built/embed-renderer ]; 		pnpm --filter ghost --config.inject-workspace-packages=true deploy --prod "$GHOST_INSTALL"; 		cd /; 	rm -rf "$src" "$buildTmp"; 		cd "$GHOST_INSTALL"; 	node scripts/prune.mts "$GHOST_INSTALL" --profile=image; 		ln -s config.production.json config.development.json; 		mv content content.orig; 	mkdir content; 	[ -f content.orig/themes/source/package.json ]; 		chown -R ghost:ghost "$GHOST_INSTALL"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		unset HOME TMPDIR; 	newTmp="$(find /tmp -mindepth 1 -maxdepth 1 | grep -vxF "$preBuild" || :)"; 	[ -z "$newTmp" ] || rm -rf $newTmp; 	leftovers="$(find /root /tmp -mindepth 1 | grep -vxF "$preBuild" || :)"; 	if [ -n "$leftovers" ]; then echo >&2 "error: the build left files behind:"; echo >&2 "$leftovers"; exit 1; fi; 		node --version; 	gosu ghost node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Thu, 10 Dec 2026 19:30:20 GMT
ENV NODE_ENV=production
# Thu, 10 Dec 2026 19:30:20 GMT
COPY --chown=ghost:ghost config.production.json /home/ghost/ # buildkit
# Thu, 10 Dec 2026 19:30:20 GMT
RUN set -eux; 	chmod 1777 "$GHOST_CONTENT"; 	cd "$GHOST_INSTALL"; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_VERSION" ]; 	node -e 'JSON.parse(require("fs").readFileSync("config.production.json"))'; 	[ "$(readlink -f config.development.json)" = "$GHOST_INSTALL/config.production.json" ] # buildkit
# Thu, 10 Dec 2026 19:30:20 GMT
WORKDIR /home/ghost
# Thu, 10 Dec 2026 19:30:20 GMT
VOLUME [/home/ghost/content]
# Thu, 10 Dec 2026 19:30:20 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 19:30:20 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 19:30:20 GMT
EXPOSE map[2368/tcp:{}]
# Thu, 10 Dec 2026 19:30:20 GMT
CMD ["node" "index.js"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6f7f5bb49fcfebe8508ca4d64985af88ee0a00a900231b56f20ab2884e38acd1`  
		Last Modified: Wed, 09 Dec 2026 17:24:59 GMT  
		Size: 3.3 KB (3308 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ee02a3b7c47c7722a7c9776c95f4d6bfe10d6da3a202709cf9b4d2bf9b4297f`  
		Last Modified: Wed, 09 Dec 2026 17:25:02 GMT  
		Size: 60.0 MB (59956244 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d164993d51b2b1a1190534ab2b501cdc94f208c0d1915fbc7ab35fcfcbf26b32`  
		Last Modified: Wed, 09 Dec 2026 17:24:59 GMT  
		Size: 443.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a39fabdde5a61973563777c05e1c50db8c5fc64411c751871d4efde207a1972a`  
		Last Modified: Thu, 10 Dec 2026 19:30:41 GMT  
		Size: 2.1 MB (2075443 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f795b9bfdb7aa80dd11359acb1784b4d8995ae5f1429dbc1959f9e38b4ae8ca5`  
		Last Modified: Thu, 10 Dec 2026 19:30:41 GMT  
		Size: 1.2 KB (1243 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ccf43de707f3a34d51af3c54617313325151e2e7ae44ef584b5cbfbd024830ec`  
		Last Modified: Thu, 10 Dec 2026 19:30:42 GMT  
		Size: 56.6 MB (56599215 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:21c848cf6be425456e3b18db783b08fde1c277d57355e44929987fbdcb75ec1c`  
		Last Modified: Thu, 10 Dec 2026 19:30:41 GMT  
		Size: 378.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:874daff06d032d10fcf9f3fe6413869a209f81d1a4837bd85b1334c02d001108`  
		Last Modified: Thu, 10 Dec 2026 19:30:42 GMT  
		Size: 148.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55de00855af68d636b1db4ed028d7ee6375aab41f72bafd8c59e558ccd3e25bd`  
		Last Modified: Thu, 10 Dec 2026 19:30:42 GMT  
		Size: 1.8 KB (1828 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6.83-next-trixie` - unknown; unknown

```console
$ docker pull ghost@sha256:a8ea319fc8efa8cefadb3f962ae63c4478359170124be06e225216b7810c3432
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.6 MB (3606652 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3eeea1e27d3d3a54768fa422689fc39586f8487e2ba9f178baa4316d8930fd6b`

```dockerfile
```

-	Layers:
	-	`sha256:758e8853635bb62c89d7921587329bb45c16b555590962333d8176bda6751d3b`  
		Last Modified: Thu, 10 Dec 2026 19:30:41 GMT  
		Size: 3.6 MB (3562651 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6782547b7db27a61fffbbe53ecbf1c5de0a23e7aa2538bdd642a76e58861af6f`  
		Last Modified: Thu, 10 Dec 2026 19:30:41 GMT  
		Size: 44.0 KB (44001 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:6.83-next-trixie` - linux; arm64 variant v8

```console
$ docker pull ghost@sha256:d720e976dd0ddbeba33063627018a52b7c8729924cc0f378a0c085b1c3fbb6a0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **148.9 MB (148905080 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ac4e78859c01c88589fe1fdaab6fed5b2ba0e54768842cec697beb0780a9b9de`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Wed, 09 Dec 2026 17:23:29 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Wed, 09 Dec 2026 17:23:52 GMT
ENV NODE_VERSION=26.15.0
# Wed, 09 Dec 2026 17:23:52 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       s390x) ARCH='s390x' OPENSSL_ARCH='linux*-s390x';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:23:52 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 17:23:52 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 17:23:52 GMT
CMD ["node"]
# Thu, 10 Dec 2026 20:18:29 GMT
ENV GOSU_VERSION=1.19
# Thu, 10 Dec 2026 20:18:29 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-mark manual ca-certificates > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 20:18:29 GMT
RUN set -eux; 	deluser node; 	rm -rf /home/node; 	groupadd --gid 1000 ghost; 	useradd --uid 1000 --gid 1000 --home-dir /home/ghost --no-create-home --shell /bin/bash ghost # buildkit
# Thu, 10 Dec 2026 20:18:29 GMT
ENV GHOST_INSTALL=/home/ghost
# Thu, 10 Dec 2026 20:18:29 GMT
ENV GHOST_CONTENT=/home/ghost/content
# Thu, 10 Dec 2026 20:18:29 GMT
ENV GHOST_VERSION=6.83.0
# Thu, 10 Dec 2026 20:18:29 GMT
ENV GHOST_SOURCE=https://github.com/TryGhost/Ghost/archive/refs/tags/v6.83.0.tar.gz
# Thu, 10 Dec 2026 20:18:29 GMT
ENV GHOST_SOURCE_SHA256=d78480d9e7001d768515e18bf78633001984bd7fe8875c906c54792efd418738
# Thu, 10 Dec 2026 20:18:29 GMT
ENV GHOST_THEME_SOURCE_VERSION=1.7.7
# Thu, 10 Dec 2026 20:18:29 GMT
ENV GHOST_THEME_SOURCE=https://github.com/TryGhost/Source/archive/refs/tags/v1.7.7.tar.gz
# Thu, 10 Dec 2026 20:18:29 GMT
ENV GHOST_THEME_SOURCE_SHA256=cac7a6b0406a73bf62333d53a4955eed88f7ec9713abffd62a974435bd815056
# Thu, 10 Dec 2026 20:19:33 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates wget; 		preBuild="$(find /root /tmp -mindepth 1 | sort)"; 	buildTmp="$(mktemp -d)"; 	mkdir "$buildTmp/home" "$buildTmp/tmp"; 	export HOME="$buildTmp/home" TMPDIR="$buildTmp/tmp" XDG_CACHE_HOME="$buildTmp/cache" XDG_DATA_HOME="$buildTmp/data" npm_config_cache="$buildTmp/npm"; 		npm install --global --prefix "$buildTmp/corepack" corepack@0.37.0; 	export PATH="$buildTmp/corepack/bin:$PATH"; 	corepack enable --install-directory "$buildTmp/corepack/bin"; 		src=/usr/src/ghost; 	mkdir -p "$src"; 	cd "$src"; 	wget -O ghost.tar.gz "$GHOST_SOURCE"; 	echo "$GHOST_SOURCE_SHA256  ghost.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file ghost.tar.gz --strip-components=1; 	rm ghost.tar.gz; 	[ "$(node -p 'require("./ghost/package.json").version')" = "$GHOST_VERSION" ]; 		themeDir='ghost/content/themes/source'; 	mkdir -p "$themeDir"; 	wget -O source.tar.gz "$GHOST_THEME_SOURCE"; 	echo "$GHOST_THEME_SOURCE_SHA256  source.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file source.tar.gz --strip-components=1 --directory "$themeDir"; 	rm source.tar.gz; 	[ "$(node -p 'require(process.argv[1]).version' "./$themeDir/package.json")" = "$GHOST_THEME_SOURCE_VERSION" ]; 		export pnpm_config_enable_global_virtual_store=false CI=true NX_NO_CLOUD=true NX_DAEMON=false NX_TUI=false HUSKY=0; 		pnpm install --frozen-lockfile --no-runtime; 		pnpm --filter-prod 'ghost^...' --recursive run build; 	pnpm --filter ghost run build:tsc; 	pnpm --filter ghost run build:assets; 	GHOST_BUILD_VERSION="$GHOST_VERSION" pnpm nx run @tryghost/admin:build; 	[ -f ghost/core/built/admin/index.html ]; 	[ -d ghost/core/built/embed-renderer ]; 		pnpm --filter ghost --config.inject-workspace-packages=true deploy --prod "$GHOST_INSTALL"; 		cd /; 	rm -rf "$src" "$buildTmp"; 		cd "$GHOST_INSTALL"; 	node scripts/prune.mts "$GHOST_INSTALL" --profile=image; 		ln -s config.production.json config.development.json; 		mv content content.orig; 	mkdir content; 	[ -f content.orig/themes/source/package.json ]; 		chown -R ghost:ghost "$GHOST_INSTALL"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		unset HOME TMPDIR; 	newTmp="$(find /tmp -mindepth 1 -maxdepth 1 | grep -vxF "$preBuild" || :)"; 	[ -z "$newTmp" ] || rm -rf $newTmp; 	leftovers="$(find /root /tmp -mindepth 1 | grep -vxF "$preBuild" || :)"; 	if [ -n "$leftovers" ]; then echo >&2 "error: the build left files behind:"; echo >&2 "$leftovers"; exit 1; fi; 		node --version; 	gosu ghost node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Thu, 10 Dec 2026 20:19:33 GMT
ENV NODE_ENV=production
# Thu, 10 Dec 2026 20:19:33 GMT
COPY --chown=ghost:ghost config.production.json /home/ghost/ # buildkit
# Thu, 10 Dec 2026 20:19:33 GMT
RUN set -eux; 	chmod 1777 "$GHOST_CONTENT"; 	cd "$GHOST_INSTALL"; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_VERSION" ]; 	node -e 'JSON.parse(require("fs").readFileSync("config.production.json"))'; 	[ "$(readlink -f config.development.json)" = "$GHOST_INSTALL/config.production.json" ] # buildkit
# Thu, 10 Dec 2026 20:19:33 GMT
WORKDIR /home/ghost
# Thu, 10 Dec 2026 20:19:33 GMT
VOLUME [/home/ghost/content]
# Thu, 10 Dec 2026 20:19:33 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 20:19:33 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 20:19:33 GMT
EXPOSE map[2368/tcp:{}]
# Thu, 10 Dec 2026 20:19:33 GMT
CMD ["node" "index.js"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:428cea4ca6d1d895f3c950d70fc5f20ca1b2be9e5371cd363d2c88c206898740`  
		Last Modified: Wed, 09 Dec 2026 17:24:08 GMT  
		Size: 3.3 KB (3313 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a4f8f92a169592b4c21a3544f3bd0195be4414717abe09953fac5a3777636e9`  
		Last Modified: Wed, 09 Dec 2026 17:24:10 GMT  
		Size: 59.8 MB (59824380 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:01d87699a5baa01ed2059cd3b365e19cef7088139445c7c63ee15173308d7181`  
		Last Modified: Wed, 09 Dec 2026 17:24:08 GMT  
		Size: 446.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84a7627e016c1c120340abd1fd677752b84623b8ac955ac0309718dfc7af88ce`  
		Last Modified: Thu, 10 Dec 2026 20:19:59 GMT  
		Size: 2.0 MB (2010588 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7dcee769c45d06cbb99e98c45cd8efd8b2be491750916597a02b99657142c8e5`  
		Last Modified: Thu, 10 Dec 2026 20:19:59 GMT  
		Size: 1.2 KB (1243 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0778fdc1ab781fa0ea92557d79421b1a3db8d0e13edef98ae8b08ff7cba7c0b2`  
		Last Modified: Thu, 10 Dec 2026 20:20:01 GMT  
		Size: 56.9 MB (56864688 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:00c74e3f4ce78ac58ffeee17692213ab559268606522b3dcd619740d37448665`  
		Last Modified: Thu, 10 Dec 2026 20:19:59 GMT  
		Size: 378.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc6b99e8a1fe711990d2613df70b8513670c4921b90d26afa3d02de95395ca68`  
		Last Modified: Thu, 10 Dec 2026 20:20:00 GMT  
		Size: 147.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24113e048dc2cafe6ceca99579a876b032b9fbe5b3fadbf5e0ed09c7a5403d81`  
		Last Modified: Thu, 10 Dec 2026 20:20:00 GMT  
		Size: 1.8 KB (1831 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6.83-next-trixie` - unknown; unknown

```console
$ docker pull ghost@sha256:e3466ccbe468b953390b598fe9f05f55bbb448cc9fd8165f3842837a117a2c3d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.6 MB (3607178 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2c5e3f79bc6de842db876e85f452c2614608c211ee3881690bfc748428ab4e3d`

```dockerfile
```

-	Layers:
	-	`sha256:d1633163145072fca2b88dd62a06611b17c25993f7ada34d340a86de2d05e0a3`  
		Last Modified: Thu, 10 Dec 2026 20:19:59 GMT  
		Size: 3.6 MB (3562980 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8e6e0837ea2f404070513d5549e25072689760e06227f786f6d8ca08f3877835`  
		Last Modified: Thu, 10 Dec 2026 20:19:59 GMT  
		Size: 44.2 KB (44198 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:6.83.0`

```console
$ docker pull ghost@sha256:1f3545a63dfe20096963b93d7afd12ac6eae06c8db6381ca30b90391928e9f0c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ghost:6.83.0` - linux; amd64

```console
$ docker pull ghost@sha256:504880b038fd6b89e50e6556449590bc3612a6c7aa5555fa81f35135610b1d01
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **219.6 MB (219642371 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:85c74556d5a28f73a3e0143fa44fa0cbd1562b98a4c1ba683782a4b6293978a2`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Wed, 09 Dec 2026 17:25:08 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Wed, 09 Dec 2026 17:25:29 GMT
ENV NODE_VERSION=22.24.0
# Wed, 09 Dec 2026 17:25:29 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       armhf) ARCH='armv7l' OPENSSL_ARCH='linux-armv4';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:25:29 GMT
ENV YARN_VERSION=1.22.22
# Wed, 09 Dec 2026 17:25:41 GMT
RUN set -ex   && savedAptMark="$(apt-mark showmanual)"   && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr --no-install-recommends   && rm -rf /var/lib/apt/lists/*   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apt-mark auto '.*' > /dev/null   && { [ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; }   && find /usr/local -type f -executable -exec ldd '{}' ';'     | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'     | sort -u     | xargs -r dpkg-query --search     | cut -d: -f1     | sort -u     | xargs -r apt-mark manual   && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false   && yarn --version   && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:25:41 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 17:25:41 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 17:25:41 GMT
CMD ["node"]
# Thu, 10 Dec 2026 19:29:20 GMT
ENV GOSU_VERSION=1.19
# Thu, 10 Dec 2026 19:29:20 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 19:29:20 GMT
ENV NODE_ENV=production
# Thu, 10 Dec 2026 19:29:20 GMT
ENV GHOST_CLI_VERSION=1.35.1
# Thu, 10 Dec 2026 19:29:20 GMT
ENV GHOST_CLI_SHA=018b09f41429cdc37ba1abbe2f70081ed6053c99
# Thu, 10 Dec 2026 19:29:20 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Thu, 10 Dec 2026 19:29:34 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Thu, 10 Dec 2026 19:29:34 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Thu, 10 Dec 2026 19:29:34 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Thu, 10 Dec 2026 19:29:34 GMT
ENV GHOST_VERSION=6.83.0
# Thu, 10 Dec 2026 19:30:07 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends g++ make python3; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Thu, 10 Dec 2026 19:30:07 GMT
WORKDIR /var/lib/ghost
# Thu, 10 Dec 2026 19:30:07 GMT
VOLUME [/var/lib/ghost/content]
# Thu, 10 Dec 2026 19:30:07 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 19:30:07 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 19:30:07 GMT
EXPOSE map[2368/tcp:{}]
# Thu, 10 Dec 2026 19:30:07 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:113023ab6545606ccc0fcf29598f6665fa4aaa13b1aaecdb10e3fcdf9ac840d5`  
		Last Modified: Wed, 09 Dec 2026 17:25:55 GMT  
		Size: 3.3 KB (3312 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7b4a092553c14a2eae49a3208c5837b7ab0098e5972998e626cc438149f4f83d`  
		Last Modified: Wed, 09 Dec 2026 17:25:57 GMT  
		Size: 50.0 MB (50003103 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6eed964225b62fcb4e68304a67925c25f0d7097b5bf171b966b7b4df3792b979`  
		Last Modified: Wed, 09 Dec 2026 17:25:55 GMT  
		Size: 1.7 MB (1713069 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:71b5e3e9b03795687c571302d377aae0a55313ccb8323bcbb42a7ca27aeb070c`  
		Last Modified: Wed, 09 Dec 2026 17:25:55 GMT  
		Size: 448.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bed064274a6a1ba4d02174e0220993d1cbfe8ba4f5fed9f56828fe65dbe00c4f`  
		Last Modified: Thu, 10 Dec 2026 19:30:46 GMT  
		Size: 1.2 MB (1247985 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5c82e3640d443c00e1ae9f43c293cc447d248bc341424a6c0adebef4814b522d`  
		Last Modified: Thu, 10 Dec 2026 19:30:47 GMT  
		Size: 10.8 MB (10814459 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:58f27923b6b0772de61d8be57746370c344218d238f24b19c7d1073b255a3aea`  
		Last Modified: Thu, 10 Dec 2026 19:30:50 GMT  
		Size: 127.6 MB (127611464 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e3ac34fa8b0fe5101c75e5354712bd4a5a3110b85b2be926d83dcd49c5ca7355`  
		Last Modified: Thu, 10 Dec 2026 19:30:46 GMT  
		Size: 539.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6.83.0` - unknown; unknown

```console
$ docker pull ghost@sha256:945af86868e5089c4eb68be56b9a2bbade2aec78a72807659944c1c3ae3a0dd3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4271713 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7eaf259e2a7601542c46d2a08f9d037085f3a9baa8528ca0bca1617383b571b1`

```dockerfile
```

-	Layers:
	-	`sha256:1d5ef70d824ad37bf9d58b994cf203998df0c79da7c4c03e570aba485df5b1f6`  
		Last Modified: Thu, 10 Dec 2026 19:30:47 GMT  
		Size: 4.2 MB (4237026 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:29dfdc37541d409d4a73fe2fb09e0ce0c0200720c47ec6a9120331a566565dec`  
		Last Modified: Thu, 10 Dec 2026 19:30:46 GMT  
		Size: 34.7 KB (34687 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:6.83.0` - linux; arm variant v7

```console
$ docker pull ghost@sha256:891c9dbd2d4752d1a79e326768504ad18cd947c4603338f4147bacb2df2b38f2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **217.5 MB (217489074 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:406fff662969dcd3a43043cdd3d13440a6124d3878048ab982c1a38db96489ed`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1795392000'
# Wed, 09 Dec 2026 17:25:08 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Wed, 09 Dec 2026 17:25:31 GMT
ENV NODE_VERSION=22.24.0
# Wed, 09 Dec 2026 17:25:31 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       armhf) ARCH='armv7l' OPENSSL_ARCH='linux-armv4';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:25:31 GMT
ENV YARN_VERSION=1.22.22
# Wed, 09 Dec 2026 17:25:44 GMT
RUN set -ex   && savedAptMark="$(apt-mark showmanual)"   && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr --no-install-recommends   && rm -rf /var/lib/apt/lists/*   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apt-mark auto '.*' > /dev/null   && { [ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; }   && find /usr/local -type f -executable -exec ldd '{}' ';'     | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'     | sort -u     | xargs -r dpkg-query --search     | cut -d: -f1     | sort -u     | xargs -r apt-mark manual   && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false   && yarn --version   && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:25:44 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 17:25:44 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 17:25:44 GMT
CMD ["node"]
# Thu, 10 Dec 2026 19:30:54 GMT
ENV GOSU_VERSION=1.19
# Thu, 10 Dec 2026 19:30:54 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 19:30:54 GMT
ENV NODE_ENV=production
# Thu, 10 Dec 2026 19:30:54 GMT
ENV GHOST_CLI_VERSION=1.35.1
# Thu, 10 Dec 2026 19:30:54 GMT
ENV GHOST_CLI_SHA=018b09f41429cdc37ba1abbe2f70081ed6053c99
# Thu, 10 Dec 2026 19:30:54 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Thu, 10 Dec 2026 19:31:14 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Thu, 10 Dec 2026 19:31:14 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Thu, 10 Dec 2026 19:31:14 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Thu, 10 Dec 2026 19:31:14 GMT
ENV GHOST_VERSION=6.83.0
# Thu, 10 Dec 2026 19:31:57 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends g++ make python3; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Thu, 10 Dec 2026 19:31:57 GMT
WORKDIR /var/lib/ghost
# Thu, 10 Dec 2026 19:31:57 GMT
VOLUME [/var/lib/ghost/content]
# Thu, 10 Dec 2026 19:31:57 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 19:31:57 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 19:31:57 GMT
EXPOSE map[2368/tcp:{}]
# Thu, 10 Dec 2026 19:31:57 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:dbe4636f037e07987ed4c9269c75a4aa8678e0b031a1905bc2239bdd57cdf136`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 24.0 MB (23961330 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad2cc1b5745a08b0f1fd0be503d92d0eccf59f9d25506a689cf0fa6869b26324`  
		Last Modified: Wed, 09 Dec 2026 17:25:57 GMT  
		Size: 3.3 KB (3309 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:983448ba72a64d56c726b1a2a81ae45ee1ef375df4e234aefcff39d41ed6e1a1`  
		Last Modified: Wed, 09 Dec 2026 17:25:59 GMT  
		Size: 44.6 MB (44613348 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:94d847e5516e5becc6ebd6740ff964ceef4a20971db1dfc9d4a22aebe6d483fe`  
		Last Modified: Wed, 09 Dec 2026 17:25:58 GMT  
		Size: 1.7 MB (1713193 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd9551215a38153cb1f561da21eda4eeda24d4bbc4b7eafd5047b9de9505fa1b`  
		Last Modified: Wed, 09 Dec 2026 17:25:57 GMT  
		Size: 449.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bb959cf529e1b60d6d0660ae1f5cf2ad60b0812ca07ecc86dceabd24bb1625fa`  
		Last Modified: Thu, 10 Dec 2026 19:32:37 GMT  
		Size: 1.2 MB (1214822 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fd6cde820f023213f9548a246600530ec90e752245cbd7312d376a00872c99ad`  
		Last Modified: Thu, 10 Dec 2026 19:32:37 GMT  
		Size: 17.8 MB (17756033 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24b83f6de6595f32ff0388a85dcafb121c4759a5e6e9f4a93db2d8b215a18869`  
		Last Modified: Thu, 10 Dec 2026 19:32:39 GMT  
		Size: 128.2 MB (128226017 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bcc6c433b78a2e80e56e7dbdf272051916e46fbd19c1b392d1070babc56b4a0f`  
		Last Modified: Thu, 10 Dec 2026 19:32:37 GMT  
		Size: 541.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6.83.0` - unknown; unknown

```console
$ docker pull ghost@sha256:8f9fa7ff34ca2decd15fe79ca8af2da40bc4795e53a2b3624e010ba0f7d15d2b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4308184 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a27c5cecb46984be192082a2db4bb8595df2e873891b6649802dc74ce9e8534a`

```dockerfile
```

-	Layers:
	-	`sha256:8e23adb2c1750d7d506bb04ff60bb8d2b718747d73db420475209c9b82893644`  
		Last Modified: Thu, 10 Dec 2026 19:32:37 GMT  
		Size: 4.3 MB (4273358 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:613b8f178572a606da6437e0c324f315e4d3187f73e6cc48832b9bb7882d9171`  
		Last Modified: Thu, 10 Dec 2026 19:32:36 GMT  
		Size: 34.8 KB (34826 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:6.83.0` - linux; arm64 variant v8

```console
$ docker pull ghost@sha256:3841467d24b3ab024d7337a255a5015ab629a1ddf81cc63c33da9120a9e35c5d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **219.8 MB (219770698 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fc633ef6e382a63ce6d2d1527ac5535392a2336ac6f2a957de19f0345bee09c7`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Wed, 09 Dec 2026 17:24:17 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Wed, 09 Dec 2026 17:25:29 GMT
ENV NODE_VERSION=22.24.0
# Wed, 09 Dec 2026 17:25:29 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       armhf) ARCH='armv7l' OPENSSL_ARCH='linux-armv4';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:25:29 GMT
ENV YARN_VERSION=1.22.22
# Wed, 09 Dec 2026 17:25:40 GMT
RUN set -ex   && savedAptMark="$(apt-mark showmanual)"   && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr --no-install-recommends   && rm -rf /var/lib/apt/lists/*   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apt-mark auto '.*' > /dev/null   && { [ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; }   && find /usr/local -type f -executable -exec ldd '{}' ';'     | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'     | sort -u     | xargs -r dpkg-query --search     | cut -d: -f1     | sort -u     | xargs -r apt-mark manual   && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false   && yarn --version   && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:25:40 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 17:25:40 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 17:25:40 GMT
CMD ["node"]
# Thu, 10 Dec 2026 20:18:16 GMT
ENV GOSU_VERSION=1.19
# Thu, 10 Dec 2026 20:18:16 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 20:18:16 GMT
ENV NODE_ENV=production
# Thu, 10 Dec 2026 20:18:16 GMT
ENV GHOST_CLI_VERSION=1.35.1
# Thu, 10 Dec 2026 20:18:16 GMT
ENV GHOST_CLI_SHA=018b09f41429cdc37ba1abbe2f70081ed6053c99
# Thu, 10 Dec 2026 20:18:16 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Thu, 10 Dec 2026 20:18:30 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Thu, 10 Dec 2026 20:18:30 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Thu, 10 Dec 2026 20:18:30 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Thu, 10 Dec 2026 20:18:30 GMT
ENV GHOST_VERSION=6.83.0
# Thu, 10 Dec 2026 20:19:02 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends g++ make python3; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Thu, 10 Dec 2026 20:19:02 GMT
WORKDIR /var/lib/ghost
# Thu, 10 Dec 2026 20:19:02 GMT
VOLUME [/var/lib/ghost/content]
# Thu, 10 Dec 2026 20:19:02 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 20:19:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 20:19:02 GMT
EXPOSE map[2368/tcp:{}]
# Thu, 10 Dec 2026 20:19:02 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:7f1aa0b5c351d0542b2066749ed47608e5873bcdd1fd14f4df6f0a05cac02f8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:09 GMT  
		Size: 28.1 MB (28144305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9f1a07190f7789b122aeeadea082a17594e185e4b6bae305aeebb7c64f9fefbf`  
		Last Modified: Wed, 09 Dec 2026 17:25:02 GMT  
		Size: 3.3 KB (3306 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:554cc9c9e5e90c368e66d57d56486b797934001b3f96ba29d6d42e28f32c2d66`  
		Last Modified: Wed, 09 Dec 2026 17:25:57 GMT  
		Size: 50.0 MB (50036354 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48f3ae953b87f8924b2da80c24ff9f34f2c3afaf79a6c6c5cf8b9b259bf940d4`  
		Last Modified: Wed, 09 Dec 2026 17:25:55 GMT  
		Size: 1.7 MB (1713005 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5f81229bf5eee445a8ea39a34f37c04afd2fcba7268570b9d6787a02d2d50027`  
		Last Modified: Wed, 09 Dec 2026 17:25:55 GMT  
		Size: 446.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7e16d362278e99dd685aa082f750f99e4e345fc18012f50897134ea343ddb876`  
		Last Modified: Thu, 10 Dec 2026 20:19:43 GMT  
		Size: 1.2 MB (1202085 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7b85a37203f5c90a7a5181eff5e055e988182dd05f584d86250178c58318cb40`  
		Last Modified: Thu, 10 Dec 2026 20:19:43 GMT  
		Size: 10.8 MB (10814394 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa6de437bd1e63a7719da6999bac8788257dd988841d7375ab0ef9c620467bc3`  
		Last Modified: Thu, 10 Dec 2026 20:19:46 GMT  
		Size: 127.9 MB (127856230 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7d49284c4c9ff258d76435d083ffda3dc750bbdabe0a97cc66e873d0d1bebb29`  
		Last Modified: Thu, 10 Dec 2026 20:19:43 GMT  
		Size: 541.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6.83.0` - unknown; unknown

```console
$ docker pull ghost@sha256:5c2daa112fba369ea467d10ceefd38f4c1b1fb5a74aba9ab3af9929afda6f785
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4272225 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d07f4c7423a29e37f2d9291615a162021aeb5a673d70cf532a543bc04462bcaf`

```dockerfile
```

-	Layers:
	-	`sha256:45b5abcf67bbaf2b39c75c44eb5c4c0868d56461c0a2b2bb045af006bb5e1171`  
		Last Modified: Thu, 10 Dec 2026 20:19:43 GMT  
		Size: 4.2 MB (4237355 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:05dd90ad58e7c9307368da65fed5c3c9140de5b465ba6117599f9c8a9bd53411`  
		Last Modified: Thu, 10 Dec 2026 20:19:42 GMT  
		Size: 34.9 KB (34870 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:6.83.0-alpine`

```console
$ docker pull ghost@sha256:0d2903584d629ddf5bad6e78557ecdceff5a3ecacefba01844ee858f152a920e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ghost:6.83.0-alpine` - linux; amd64

```console
$ docker pull ghost@sha256:c2c258ae4be3a5dd238d9080927a00b9b05102062d8556dde19beb3b60583f08
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **194.8 MB (194818211 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:129934b7975e17d18a7a0b846bb16d61ba276bfa35069f821170fe95f37ef2c4`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Wed, 09 Dec 2026 17:25:03 GMT
ENV NODE_VERSION=22.24.0
# Wed, 09 Dec 2026 17:25:03 GMT
RUN addgroup -g 1000 node     && adduser -u 1000 -G node -s /bin/sh -D node     && apk add --no-cache         libatomic         libstdc++     && apk add --no-cache --virtual .build-deps         gnupg         curl     && ARCH= OPENSSL_ARCH='linux*' && alpineArch="$(apk --print-arch)"       && case "${alpineArch##*-}" in         x86_64) ARCH='x64' OPENSSL_ARCH=linux-x86_64;;         aarch64) OPENSSL_ARCH=linux-aarch64;;         arm*) OPENSSL_ARCH=linux-armv4;;         s390x) OPENSSL_ARCH=linux-s390x;;         *) echo "unsupported architecture"; exit 1 ;;       esac     && export GNUPGHOME="$(mktemp -d)"     && set -ex     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do         { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||         { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done   && if [ "$ARCH" = "x64" ]; then     curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && ln -s /usr/local/bin/node /usr/local/bin/nodejs;   else     echo "Building from source"     && apk add --no-cache --virtual .build-deps-full         binutils-gold         g++         gcc         libgcc         linux-headers         make         python3         py-setuptools     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xf "node-v$NODE_VERSION.tar.xz"     && cd "node-v$NODE_VERSION"     && ./configure     && make -j$(getconf _NPROCESSORS_ONLN) V=     && make install     && apk del .build-deps-full     && cd ..     && rm -Rf "node-v$NODE_VERSION"     && rm "node-v$NODE_VERSION.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt;   fi   && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;   && apk del .build-deps   && node --version   && npm --version   && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:25:03 GMT
ENV YARN_VERSION=1.22.22
# Wed, 09 Dec 2026 17:25:06 GMT
RUN apk add --no-cache --virtual .build-deps-yarn curl gnupg tar   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apk del .build-deps-yarn   && yarn --version   && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:25:06 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 17:25:06 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 17:25:06 GMT
CMD ["node"]
# Thu, 10 Dec 2026 19:29:03 GMT
RUN apk add --no-cache 		bash # buildkit
# Thu, 10 Dec 2026 19:29:06 GMT
ENV GOSU_VERSION=1.19
# Thu, 10 Dec 2026 19:29:06 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 19:29:06 GMT
ENV NODE_ENV=production
# Thu, 10 Dec 2026 19:29:06 GMT
ENV GHOST_CLI_VERSION=1.35.1
# Thu, 10 Dec 2026 19:29:06 GMT
ENV GHOST_CLI_SHA=018b09f41429cdc37ba1abbe2f70081ed6053c99
# Thu, 10 Dec 2026 19:29:06 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Thu, 10 Dec 2026 19:29:10 GMT
RUN set -eux; 		apk add --no-cache --virtual .ghost-cli-deps git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apk del --no-network .ghost-cli-deps; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Thu, 10 Dec 2026 19:29:10 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Thu, 10 Dec 2026 19:29:10 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Thu, 10 Dec 2026 19:29:10 GMT
ENV GHOST_VERSION=6.83.0
# Thu, 10 Dec 2026 19:29:24 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		apk add --no-cache --virtual .build-deps-ghost g++ linux-headers make python3 py3-setuptools; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apk del --no-network .build-deps-ghost; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Thu, 10 Dec 2026 19:29:24 GMT
WORKDIR /var/lib/ghost
# Thu, 10 Dec 2026 19:29:24 GMT
VOLUME [/var/lib/ghost/content]
# Thu, 10 Dec 2026 19:29:24 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 19:29:24 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 19:29:24 GMT
EXPOSE map[2368/tcp:{}]
# Thu, 10 Dec 2026 19:29:24 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c299b0bb26d527a3da680c9ff8d64699bdcfb00619377a368bb8c01f53d3b4e0`  
		Last Modified: Wed, 09 Dec 2026 17:25:21 GMT  
		Size: 56.4 MB (56403204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:40229a0f4d8fa4e237f05fd5ee73ed2729a2f482512196ce61b599f899a3007f`  
		Last Modified: Wed, 09 Dec 2026 17:25:20 GMT  
		Size: 1.3 MB (1262436 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:02b1451cc68539df1e51221074e5743d7596c0769acbb9b077b845035c261e92`  
		Last Modified: Wed, 09 Dec 2026 17:25:20 GMT  
		Size: 442.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0aa1aa3faa75bbd340f98e3a0787095e22b3192c10b2862d243e355f8ea83d7d`  
		Last Modified: Thu, 10 Dec 2026 19:29:57 GMT  
		Size: 823.4 KB (823447 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:384a95db7cad4864258aae4222c6fe38b4a90d4c45a7be892d5dea7d4cb82a5c`  
		Last Modified: Thu, 10 Dec 2026 19:29:57 GMT  
		Size: 904.1 KB (904103 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:223174954cc0d21be71e40c303803752e6ecf491814ce479521199ab279b22a3`  
		Last Modified: Thu, 10 Dec 2026 19:29:57 GMT  
		Size: 10.4 MB (10358591 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64a7a05e7fa6db4b96bb5c023088c923210f0c1d8f9e7efba3ca9e0cd051cdf7`  
		Last Modified: Thu, 10 Dec 2026 19:30:00 GMT  
		Size: 121.2 MB (121211743 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b140ae954e2a4840c641a2674b387fd7e82ca23916e4ac819fd085a0101e951b`  
		Last Modified: Thu, 10 Dec 2026 19:29:58 GMT  
		Size: 540.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6.83.0-alpine` - unknown; unknown

```console
$ docker pull ghost@sha256:ddae8f928494815bfbbc63ec0c8c73beab0eaf4401f37f809eceaba697b0b9bd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2060801 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6b3737bfa9beb28d24db0306ded791d695b4ffbe53e32c5fd7dd5e924f4b3fb7`

```dockerfile
```

-	Layers:
	-	`sha256:25ff92549a0655ca13a55d63f40f3a77a60c76cdcae6262153d5ed6dc4a7cf22`  
		Last Modified: Thu, 10 Dec 2026 19:29:57 GMT  
		Size: 2.0 MB (2026888 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e006a48eb603a00bf2c4fbe53bcaeab9be8741144dd9f0b0f35844d47de9d5a2`  
		Last Modified: Thu, 10 Dec 2026 19:29:57 GMT  
		Size: 33.9 KB (33913 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:6.83.0-alpine` - linux; arm64 variant v8

```console
$ docker pull ghost@sha256:440e1373e304912cfc2bfa17201f2c1844eb6433ac6cc362f6f87cb43da03f60
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **194.9 MB (194916824 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:665679c1fed1346c89ab14c8cc05d24585dad3a30edaf0691b0491c6175450db`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Wed, 09 Dec 2026 21:21:44 GMT
ENV NODE_VERSION=22.24.0
# Wed, 09 Dec 2026 21:21:44 GMT
RUN addgroup -g 1000 node     && adduser -u 1000 -G node -s /bin/sh -D node     && apk add --no-cache         libatomic         libstdc++     && apk add --no-cache --virtual .build-deps         gnupg         curl     && ARCH= OPENSSL_ARCH='linux*' && alpineArch="$(apk --print-arch)"       && case "${alpineArch##*-}" in         x86_64) ARCH='x64' OPENSSL_ARCH=linux-x86_64;;         aarch64) OPENSSL_ARCH=linux-aarch64;;         arm*) OPENSSL_ARCH=linux-armv4;;         s390x) OPENSSL_ARCH=linux-s390x;;         *) echo "unsupported architecture"; exit 1 ;;       esac     && export GNUPGHOME="$(mktemp -d)"     && set -ex     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do         { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||         { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done   && if [ "$ARCH" = "x64" ]; then     curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && ln -s /usr/local/bin/node /usr/local/bin/nodejs;   else     echo "Building from source"     && apk add --no-cache --virtual .build-deps-full         binutils-gold         g++         gcc         libgcc         linux-headers         make         python3         py-setuptools     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xf "node-v$NODE_VERSION.tar.xz"     && cd "node-v$NODE_VERSION"     && ./configure     && make -j$(getconf _NPROCESSORS_ONLN) V=     && make install     && apk del .build-deps-full     && cd ..     && rm -Rf "node-v$NODE_VERSION"     && rm "node-v$NODE_VERSION.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt;   fi   && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;   && apk del .build-deps   && node --version   && npm --version   && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 21:21:44 GMT
ENV YARN_VERSION=1.22.22
# Wed, 09 Dec 2026 21:21:48 GMT
RUN apk add --no-cache --virtual .build-deps-yarn curl gnupg tar   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apk del .build-deps-yarn   && yarn --version   && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 21:21:48 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 21:21:48 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 21:21:48 GMT
CMD ["node"]
# Thu, 10 Dec 2026 20:22:31 GMT
RUN apk add --no-cache 		bash # buildkit
# Thu, 10 Dec 2026 20:22:34 GMT
ENV GOSU_VERSION=1.19
# Thu, 10 Dec 2026 20:22:34 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 20:22:34 GMT
ENV NODE_ENV=production
# Thu, 10 Dec 2026 20:22:34 GMT
ENV GHOST_CLI_VERSION=1.35.1
# Thu, 10 Dec 2026 20:22:34 GMT
ENV GHOST_CLI_SHA=018b09f41429cdc37ba1abbe2f70081ed6053c99
# Thu, 10 Dec 2026 20:22:34 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Thu, 10 Dec 2026 20:22:39 GMT
RUN set -eux; 		apk add --no-cache --virtual .ghost-cli-deps git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apk del --no-network .ghost-cli-deps; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Thu, 10 Dec 2026 20:22:39 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Thu, 10 Dec 2026 20:22:39 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Thu, 10 Dec 2026 20:22:39 GMT
ENV GHOST_VERSION=6.83.0
# Thu, 10 Dec 2026 20:22:55 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		apk add --no-cache --virtual .build-deps-ghost g++ linux-headers make python3 py3-setuptools; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apk del --no-network .build-deps-ghost; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Thu, 10 Dec 2026 20:22:56 GMT
WORKDIR /var/lib/ghost
# Thu, 10 Dec 2026 20:22:56 GMT
VOLUME [/var/lib/ghost/content]
# Thu, 10 Dec 2026 20:22:56 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 20:22:56 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 20:22:56 GMT
EXPOSE map[2368/tcp:{}]
# Thu, 10 Dec 2026 20:22:56 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:acbdfc15d4be08f1678f8f3d4a86694dd96c4cc18647ccc0fa531cb94298c89a`  
		Last Modified: Wed, 09 Dec 2026 21:22:05 GMT  
		Size: 55.7 MB (55713077 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98637400e9061ecee530a4a30bfc94d165cf12fab0f3f298f073c0d1b4545e50`  
		Last Modified: Wed, 09 Dec 2026 21:22:04 GMT  
		Size: 1.3 MB (1262934 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62d24227c86c27d43434214a6015fa406c1d0413d5628bfb7d21d3252ee49824`  
		Last Modified: Wed, 09 Dec 2026 21:22:04 GMT  
		Size: 443.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e6a59485b9973d7f463eb16f2e23b72af242beb30894ca2005fef885d90ad20`  
		Last Modified: Thu, 10 Dec 2026 20:23:36 GMT  
		Size: 892.0 KB (891993 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2aa8b98c2fcd6ba1787a29ced60281da2cac1768b22ce26a0ba3b03876ac3777`  
		Last Modified: Thu, 10 Dec 2026 20:23:36 GMT  
		Size: 857.7 KB (857731 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:86516717f65cee03f0a0d8974c9e3c31aca6ac4f4371c4bd99982e4556f6bd2d`  
		Last Modified: Thu, 10 Dec 2026 20:23:36 GMT  
		Size: 10.4 MB (10359334 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e35d7d9de712ed5fb5479b2e000c7290deed66e7666a11091d7acfa064b0423`  
		Last Modified: Thu, 10 Dec 2026 20:23:39 GMT  
		Size: 121.6 MB (121640144 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64c74166e3502ded68da8b389c2ed545c431882ace7b8cae7271fd99746684eb`  
		Last Modified: Thu, 10 Dec 2026 20:23:37 GMT  
		Size: 541.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6.83.0-alpine` - unknown; unknown

```console
$ docker pull ghost@sha256:93d76f1731084939d31eff2d0b4af4672bca69c3a88c016fdc8d951cb3f1f95f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2060482 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:78fd422f705c3558929d5067acf5a39245c7e724b320216a0fecf6cc8c06bab2`

```dockerfile
```

-	Layers:
	-	`sha256:c884c9ff61700875f63316ec01efba1ad06c313248a5937228134bf31ef70991`  
		Last Modified: Thu, 10 Dec 2026 20:23:36 GMT  
		Size: 2.0 MB (2026372 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:90b3e409bcefdbe60535f8dc560f4a0c65d6d1880d12ed5bc381d1695f1eaf60`  
		Last Modified: Thu, 10 Dec 2026 20:23:36 GMT  
		Size: 34.1 KB (34110 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:6.83.0-alpine3.24`

```console
$ docker pull ghost@sha256:0d2903584d629ddf5bad6e78557ecdceff5a3ecacefba01844ee858f152a920e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ghost:6.83.0-alpine3.24` - linux; amd64

```console
$ docker pull ghost@sha256:c2c258ae4be3a5dd238d9080927a00b9b05102062d8556dde19beb3b60583f08
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **194.8 MB (194818211 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:129934b7975e17d18a7a0b846bb16d61ba276bfa35069f821170fe95f37ef2c4`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Wed, 09 Dec 2026 17:25:03 GMT
ENV NODE_VERSION=22.24.0
# Wed, 09 Dec 2026 17:25:03 GMT
RUN addgroup -g 1000 node     && adduser -u 1000 -G node -s /bin/sh -D node     && apk add --no-cache         libatomic         libstdc++     && apk add --no-cache --virtual .build-deps         gnupg         curl     && ARCH= OPENSSL_ARCH='linux*' && alpineArch="$(apk --print-arch)"       && case "${alpineArch##*-}" in         x86_64) ARCH='x64' OPENSSL_ARCH=linux-x86_64;;         aarch64) OPENSSL_ARCH=linux-aarch64;;         arm*) OPENSSL_ARCH=linux-armv4;;         s390x) OPENSSL_ARCH=linux-s390x;;         *) echo "unsupported architecture"; exit 1 ;;       esac     && export GNUPGHOME="$(mktemp -d)"     && set -ex     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do         { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||         { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done   && if [ "$ARCH" = "x64" ]; then     curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && ln -s /usr/local/bin/node /usr/local/bin/nodejs;   else     echo "Building from source"     && apk add --no-cache --virtual .build-deps-full         binutils-gold         g++         gcc         libgcc         linux-headers         make         python3         py-setuptools     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xf "node-v$NODE_VERSION.tar.xz"     && cd "node-v$NODE_VERSION"     && ./configure     && make -j$(getconf _NPROCESSORS_ONLN) V=     && make install     && apk del .build-deps-full     && cd ..     && rm -Rf "node-v$NODE_VERSION"     && rm "node-v$NODE_VERSION.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt;   fi   && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;   && apk del .build-deps   && node --version   && npm --version   && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:25:03 GMT
ENV YARN_VERSION=1.22.22
# Wed, 09 Dec 2026 17:25:06 GMT
RUN apk add --no-cache --virtual .build-deps-yarn curl gnupg tar   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apk del .build-deps-yarn   && yarn --version   && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:25:06 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 17:25:06 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 17:25:06 GMT
CMD ["node"]
# Thu, 10 Dec 2026 19:29:03 GMT
RUN apk add --no-cache 		bash # buildkit
# Thu, 10 Dec 2026 19:29:06 GMT
ENV GOSU_VERSION=1.19
# Thu, 10 Dec 2026 19:29:06 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 19:29:06 GMT
ENV NODE_ENV=production
# Thu, 10 Dec 2026 19:29:06 GMT
ENV GHOST_CLI_VERSION=1.35.1
# Thu, 10 Dec 2026 19:29:06 GMT
ENV GHOST_CLI_SHA=018b09f41429cdc37ba1abbe2f70081ed6053c99
# Thu, 10 Dec 2026 19:29:06 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Thu, 10 Dec 2026 19:29:10 GMT
RUN set -eux; 		apk add --no-cache --virtual .ghost-cli-deps git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apk del --no-network .ghost-cli-deps; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Thu, 10 Dec 2026 19:29:10 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Thu, 10 Dec 2026 19:29:10 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Thu, 10 Dec 2026 19:29:10 GMT
ENV GHOST_VERSION=6.83.0
# Thu, 10 Dec 2026 19:29:24 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		apk add --no-cache --virtual .build-deps-ghost g++ linux-headers make python3 py3-setuptools; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apk del --no-network .build-deps-ghost; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Thu, 10 Dec 2026 19:29:24 GMT
WORKDIR /var/lib/ghost
# Thu, 10 Dec 2026 19:29:24 GMT
VOLUME [/var/lib/ghost/content]
# Thu, 10 Dec 2026 19:29:24 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 19:29:24 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 19:29:24 GMT
EXPOSE map[2368/tcp:{}]
# Thu, 10 Dec 2026 19:29:24 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c299b0bb26d527a3da680c9ff8d64699bdcfb00619377a368bb8c01f53d3b4e0`  
		Last Modified: Wed, 09 Dec 2026 17:25:21 GMT  
		Size: 56.4 MB (56403204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:40229a0f4d8fa4e237f05fd5ee73ed2729a2f482512196ce61b599f899a3007f`  
		Last Modified: Wed, 09 Dec 2026 17:25:20 GMT  
		Size: 1.3 MB (1262436 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:02b1451cc68539df1e51221074e5743d7596c0769acbb9b077b845035c261e92`  
		Last Modified: Wed, 09 Dec 2026 17:25:20 GMT  
		Size: 442.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0aa1aa3faa75bbd340f98e3a0787095e22b3192c10b2862d243e355f8ea83d7d`  
		Last Modified: Thu, 10 Dec 2026 19:29:57 GMT  
		Size: 823.4 KB (823447 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:384a95db7cad4864258aae4222c6fe38b4a90d4c45a7be892d5dea7d4cb82a5c`  
		Last Modified: Thu, 10 Dec 2026 19:29:57 GMT  
		Size: 904.1 KB (904103 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:223174954cc0d21be71e40c303803752e6ecf491814ce479521199ab279b22a3`  
		Last Modified: Thu, 10 Dec 2026 19:29:57 GMT  
		Size: 10.4 MB (10358591 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64a7a05e7fa6db4b96bb5c023088c923210f0c1d8f9e7efba3ca9e0cd051cdf7`  
		Last Modified: Thu, 10 Dec 2026 19:30:00 GMT  
		Size: 121.2 MB (121211743 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b140ae954e2a4840c641a2674b387fd7e82ca23916e4ac819fd085a0101e951b`  
		Last Modified: Thu, 10 Dec 2026 19:29:58 GMT  
		Size: 540.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6.83.0-alpine3.24` - unknown; unknown

```console
$ docker pull ghost@sha256:ddae8f928494815bfbbc63ec0c8c73beab0eaf4401f37f809eceaba697b0b9bd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2060801 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6b3737bfa9beb28d24db0306ded791d695b4ffbe53e32c5fd7dd5e924f4b3fb7`

```dockerfile
```

-	Layers:
	-	`sha256:25ff92549a0655ca13a55d63f40f3a77a60c76cdcae6262153d5ed6dc4a7cf22`  
		Last Modified: Thu, 10 Dec 2026 19:29:57 GMT  
		Size: 2.0 MB (2026888 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e006a48eb603a00bf2c4fbe53bcaeab9be8741144dd9f0b0f35844d47de9d5a2`  
		Last Modified: Thu, 10 Dec 2026 19:29:57 GMT  
		Size: 33.9 KB (33913 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:6.83.0-alpine3.24` - linux; arm64 variant v8

```console
$ docker pull ghost@sha256:440e1373e304912cfc2bfa17201f2c1844eb6433ac6cc362f6f87cb43da03f60
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **194.9 MB (194916824 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:665679c1fed1346c89ab14c8cc05d24585dad3a30edaf0691b0491c6175450db`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Wed, 09 Dec 2026 21:21:44 GMT
ENV NODE_VERSION=22.24.0
# Wed, 09 Dec 2026 21:21:44 GMT
RUN addgroup -g 1000 node     && adduser -u 1000 -G node -s /bin/sh -D node     && apk add --no-cache         libatomic         libstdc++     && apk add --no-cache --virtual .build-deps         gnupg         curl     && ARCH= OPENSSL_ARCH='linux*' && alpineArch="$(apk --print-arch)"       && case "${alpineArch##*-}" in         x86_64) ARCH='x64' OPENSSL_ARCH=linux-x86_64;;         aarch64) OPENSSL_ARCH=linux-aarch64;;         arm*) OPENSSL_ARCH=linux-armv4;;         s390x) OPENSSL_ARCH=linux-s390x;;         *) echo "unsupported architecture"; exit 1 ;;       esac     && export GNUPGHOME="$(mktemp -d)"     && set -ex     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do         { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||         { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done   && if [ "$ARCH" = "x64" ]; then     curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && ln -s /usr/local/bin/node /usr/local/bin/nodejs;   else     echo "Building from source"     && apk add --no-cache --virtual .build-deps-full         binutils-gold         g++         gcc         libgcc         linux-headers         make         python3         py-setuptools     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xf "node-v$NODE_VERSION.tar.xz"     && cd "node-v$NODE_VERSION"     && ./configure     && make -j$(getconf _NPROCESSORS_ONLN) V=     && make install     && apk del .build-deps-full     && cd ..     && rm -Rf "node-v$NODE_VERSION"     && rm "node-v$NODE_VERSION.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt;   fi   && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;   && apk del .build-deps   && node --version   && npm --version   && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 21:21:44 GMT
ENV YARN_VERSION=1.22.22
# Wed, 09 Dec 2026 21:21:48 GMT
RUN apk add --no-cache --virtual .build-deps-yarn curl gnupg tar   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apk del .build-deps-yarn   && yarn --version   && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 21:21:48 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 21:21:48 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 21:21:48 GMT
CMD ["node"]
# Thu, 10 Dec 2026 20:22:31 GMT
RUN apk add --no-cache 		bash # buildkit
# Thu, 10 Dec 2026 20:22:34 GMT
ENV GOSU_VERSION=1.19
# Thu, 10 Dec 2026 20:22:34 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 20:22:34 GMT
ENV NODE_ENV=production
# Thu, 10 Dec 2026 20:22:34 GMT
ENV GHOST_CLI_VERSION=1.35.1
# Thu, 10 Dec 2026 20:22:34 GMT
ENV GHOST_CLI_SHA=018b09f41429cdc37ba1abbe2f70081ed6053c99
# Thu, 10 Dec 2026 20:22:34 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Thu, 10 Dec 2026 20:22:39 GMT
RUN set -eux; 		apk add --no-cache --virtual .ghost-cli-deps git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apk del --no-network .ghost-cli-deps; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Thu, 10 Dec 2026 20:22:39 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Thu, 10 Dec 2026 20:22:39 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Thu, 10 Dec 2026 20:22:39 GMT
ENV GHOST_VERSION=6.83.0
# Thu, 10 Dec 2026 20:22:55 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		apk add --no-cache --virtual .build-deps-ghost g++ linux-headers make python3 py3-setuptools; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apk del --no-network .build-deps-ghost; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Thu, 10 Dec 2026 20:22:56 GMT
WORKDIR /var/lib/ghost
# Thu, 10 Dec 2026 20:22:56 GMT
VOLUME [/var/lib/ghost/content]
# Thu, 10 Dec 2026 20:22:56 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 20:22:56 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 20:22:56 GMT
EXPOSE map[2368/tcp:{}]
# Thu, 10 Dec 2026 20:22:56 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:acbdfc15d4be08f1678f8f3d4a86694dd96c4cc18647ccc0fa531cb94298c89a`  
		Last Modified: Wed, 09 Dec 2026 21:22:05 GMT  
		Size: 55.7 MB (55713077 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98637400e9061ecee530a4a30bfc94d165cf12fab0f3f298f073c0d1b4545e50`  
		Last Modified: Wed, 09 Dec 2026 21:22:04 GMT  
		Size: 1.3 MB (1262934 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62d24227c86c27d43434214a6015fa406c1d0413d5628bfb7d21d3252ee49824`  
		Last Modified: Wed, 09 Dec 2026 21:22:04 GMT  
		Size: 443.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e6a59485b9973d7f463eb16f2e23b72af242beb30894ca2005fef885d90ad20`  
		Last Modified: Thu, 10 Dec 2026 20:23:36 GMT  
		Size: 892.0 KB (891993 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2aa8b98c2fcd6ba1787a29ced60281da2cac1768b22ce26a0ba3b03876ac3777`  
		Last Modified: Thu, 10 Dec 2026 20:23:36 GMT  
		Size: 857.7 KB (857731 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:86516717f65cee03f0a0d8974c9e3c31aca6ac4f4371c4bd99982e4556f6bd2d`  
		Last Modified: Thu, 10 Dec 2026 20:23:36 GMT  
		Size: 10.4 MB (10359334 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e35d7d9de712ed5fb5479b2e000c7290deed66e7666a11091d7acfa064b0423`  
		Last Modified: Thu, 10 Dec 2026 20:23:39 GMT  
		Size: 121.6 MB (121640144 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64c74166e3502ded68da8b389c2ed545c431882ace7b8cae7271fd99746684eb`  
		Last Modified: Thu, 10 Dec 2026 20:23:37 GMT  
		Size: 541.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6.83.0-alpine3.24` - unknown; unknown

```console
$ docker pull ghost@sha256:93d76f1731084939d31eff2d0b4af4672bca69c3a88c016fdc8d951cb3f1f95f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2060482 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:78fd422f705c3558929d5067acf5a39245c7e724b320216a0fecf6cc8c06bab2`

```dockerfile
```

-	Layers:
	-	`sha256:c884c9ff61700875f63316ec01efba1ad06c313248a5937228134bf31ef70991`  
		Last Modified: Thu, 10 Dec 2026 20:23:36 GMT  
		Size: 2.0 MB (2026372 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:90b3e409bcefdbe60535f8dc560f4a0c65d6d1880d12ed5bc381d1695f1eaf60`  
		Last Modified: Thu, 10 Dec 2026 20:23:36 GMT  
		Size: 34.1 KB (34110 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:6.83.0-bookworm`

```console
$ docker pull ghost@sha256:1f3545a63dfe20096963b93d7afd12ac6eae06c8db6381ca30b90391928e9f0c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ghost:6.83.0-bookworm` - linux; amd64

```console
$ docker pull ghost@sha256:504880b038fd6b89e50e6556449590bc3612a6c7aa5555fa81f35135610b1d01
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **219.6 MB (219642371 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:85c74556d5a28f73a3e0143fa44fa0cbd1562b98a4c1ba683782a4b6293978a2`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Wed, 09 Dec 2026 17:25:08 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Wed, 09 Dec 2026 17:25:29 GMT
ENV NODE_VERSION=22.24.0
# Wed, 09 Dec 2026 17:25:29 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       armhf) ARCH='armv7l' OPENSSL_ARCH='linux-armv4';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:25:29 GMT
ENV YARN_VERSION=1.22.22
# Wed, 09 Dec 2026 17:25:41 GMT
RUN set -ex   && savedAptMark="$(apt-mark showmanual)"   && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr --no-install-recommends   && rm -rf /var/lib/apt/lists/*   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apt-mark auto '.*' > /dev/null   && { [ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; }   && find /usr/local -type f -executable -exec ldd '{}' ';'     | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'     | sort -u     | xargs -r dpkg-query --search     | cut -d: -f1     | sort -u     | xargs -r apt-mark manual   && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false   && yarn --version   && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:25:41 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 17:25:41 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 17:25:41 GMT
CMD ["node"]
# Thu, 10 Dec 2026 19:29:20 GMT
ENV GOSU_VERSION=1.19
# Thu, 10 Dec 2026 19:29:20 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 19:29:20 GMT
ENV NODE_ENV=production
# Thu, 10 Dec 2026 19:29:20 GMT
ENV GHOST_CLI_VERSION=1.35.1
# Thu, 10 Dec 2026 19:29:20 GMT
ENV GHOST_CLI_SHA=018b09f41429cdc37ba1abbe2f70081ed6053c99
# Thu, 10 Dec 2026 19:29:20 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Thu, 10 Dec 2026 19:29:34 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Thu, 10 Dec 2026 19:29:34 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Thu, 10 Dec 2026 19:29:34 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Thu, 10 Dec 2026 19:29:34 GMT
ENV GHOST_VERSION=6.83.0
# Thu, 10 Dec 2026 19:30:07 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends g++ make python3; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Thu, 10 Dec 2026 19:30:07 GMT
WORKDIR /var/lib/ghost
# Thu, 10 Dec 2026 19:30:07 GMT
VOLUME [/var/lib/ghost/content]
# Thu, 10 Dec 2026 19:30:07 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 19:30:07 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 19:30:07 GMT
EXPOSE map[2368/tcp:{}]
# Thu, 10 Dec 2026 19:30:07 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:113023ab6545606ccc0fcf29598f6665fa4aaa13b1aaecdb10e3fcdf9ac840d5`  
		Last Modified: Wed, 09 Dec 2026 17:25:55 GMT  
		Size: 3.3 KB (3312 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7b4a092553c14a2eae49a3208c5837b7ab0098e5972998e626cc438149f4f83d`  
		Last Modified: Wed, 09 Dec 2026 17:25:57 GMT  
		Size: 50.0 MB (50003103 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6eed964225b62fcb4e68304a67925c25f0d7097b5bf171b966b7b4df3792b979`  
		Last Modified: Wed, 09 Dec 2026 17:25:55 GMT  
		Size: 1.7 MB (1713069 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:71b5e3e9b03795687c571302d377aae0a55313ccb8323bcbb42a7ca27aeb070c`  
		Last Modified: Wed, 09 Dec 2026 17:25:55 GMT  
		Size: 448.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bed064274a6a1ba4d02174e0220993d1cbfe8ba4f5fed9f56828fe65dbe00c4f`  
		Last Modified: Thu, 10 Dec 2026 19:30:46 GMT  
		Size: 1.2 MB (1247985 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5c82e3640d443c00e1ae9f43c293cc447d248bc341424a6c0adebef4814b522d`  
		Last Modified: Thu, 10 Dec 2026 19:30:47 GMT  
		Size: 10.8 MB (10814459 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:58f27923b6b0772de61d8be57746370c344218d238f24b19c7d1073b255a3aea`  
		Last Modified: Thu, 10 Dec 2026 19:30:50 GMT  
		Size: 127.6 MB (127611464 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e3ac34fa8b0fe5101c75e5354712bd4a5a3110b85b2be926d83dcd49c5ca7355`  
		Last Modified: Thu, 10 Dec 2026 19:30:46 GMT  
		Size: 539.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6.83.0-bookworm` - unknown; unknown

```console
$ docker pull ghost@sha256:945af86868e5089c4eb68be56b9a2bbade2aec78a72807659944c1c3ae3a0dd3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4271713 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7eaf259e2a7601542c46d2a08f9d037085f3a9baa8528ca0bca1617383b571b1`

```dockerfile
```

-	Layers:
	-	`sha256:1d5ef70d824ad37bf9d58b994cf203998df0c79da7c4c03e570aba485df5b1f6`  
		Last Modified: Thu, 10 Dec 2026 19:30:47 GMT  
		Size: 4.2 MB (4237026 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:29dfdc37541d409d4a73fe2fb09e0ce0c0200720c47ec6a9120331a566565dec`  
		Last Modified: Thu, 10 Dec 2026 19:30:46 GMT  
		Size: 34.7 KB (34687 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:6.83.0-bookworm` - linux; arm variant v7

```console
$ docker pull ghost@sha256:891c9dbd2d4752d1a79e326768504ad18cd947c4603338f4147bacb2df2b38f2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **217.5 MB (217489074 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:406fff662969dcd3a43043cdd3d13440a6124d3878048ab982c1a38db96489ed`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1795392000'
# Wed, 09 Dec 2026 17:25:08 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Wed, 09 Dec 2026 17:25:31 GMT
ENV NODE_VERSION=22.24.0
# Wed, 09 Dec 2026 17:25:31 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       armhf) ARCH='armv7l' OPENSSL_ARCH='linux-armv4';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:25:31 GMT
ENV YARN_VERSION=1.22.22
# Wed, 09 Dec 2026 17:25:44 GMT
RUN set -ex   && savedAptMark="$(apt-mark showmanual)"   && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr --no-install-recommends   && rm -rf /var/lib/apt/lists/*   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apt-mark auto '.*' > /dev/null   && { [ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; }   && find /usr/local -type f -executable -exec ldd '{}' ';'     | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'     | sort -u     | xargs -r dpkg-query --search     | cut -d: -f1     | sort -u     | xargs -r apt-mark manual   && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false   && yarn --version   && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:25:44 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 17:25:44 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 17:25:44 GMT
CMD ["node"]
# Thu, 10 Dec 2026 19:30:54 GMT
ENV GOSU_VERSION=1.19
# Thu, 10 Dec 2026 19:30:54 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 19:30:54 GMT
ENV NODE_ENV=production
# Thu, 10 Dec 2026 19:30:54 GMT
ENV GHOST_CLI_VERSION=1.35.1
# Thu, 10 Dec 2026 19:30:54 GMT
ENV GHOST_CLI_SHA=018b09f41429cdc37ba1abbe2f70081ed6053c99
# Thu, 10 Dec 2026 19:30:54 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Thu, 10 Dec 2026 19:31:14 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Thu, 10 Dec 2026 19:31:14 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Thu, 10 Dec 2026 19:31:14 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Thu, 10 Dec 2026 19:31:14 GMT
ENV GHOST_VERSION=6.83.0
# Thu, 10 Dec 2026 19:31:57 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends g++ make python3; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Thu, 10 Dec 2026 19:31:57 GMT
WORKDIR /var/lib/ghost
# Thu, 10 Dec 2026 19:31:57 GMT
VOLUME [/var/lib/ghost/content]
# Thu, 10 Dec 2026 19:31:57 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 19:31:57 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 19:31:57 GMT
EXPOSE map[2368/tcp:{}]
# Thu, 10 Dec 2026 19:31:57 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:dbe4636f037e07987ed4c9269c75a4aa8678e0b031a1905bc2239bdd57cdf136`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 24.0 MB (23961330 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad2cc1b5745a08b0f1fd0be503d92d0eccf59f9d25506a689cf0fa6869b26324`  
		Last Modified: Wed, 09 Dec 2026 17:25:57 GMT  
		Size: 3.3 KB (3309 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:983448ba72a64d56c726b1a2a81ae45ee1ef375df4e234aefcff39d41ed6e1a1`  
		Last Modified: Wed, 09 Dec 2026 17:25:59 GMT  
		Size: 44.6 MB (44613348 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:94d847e5516e5becc6ebd6740ff964ceef4a20971db1dfc9d4a22aebe6d483fe`  
		Last Modified: Wed, 09 Dec 2026 17:25:58 GMT  
		Size: 1.7 MB (1713193 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd9551215a38153cb1f561da21eda4eeda24d4bbc4b7eafd5047b9de9505fa1b`  
		Last Modified: Wed, 09 Dec 2026 17:25:57 GMT  
		Size: 449.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bb959cf529e1b60d6d0660ae1f5cf2ad60b0812ca07ecc86dceabd24bb1625fa`  
		Last Modified: Thu, 10 Dec 2026 19:32:37 GMT  
		Size: 1.2 MB (1214822 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fd6cde820f023213f9548a246600530ec90e752245cbd7312d376a00872c99ad`  
		Last Modified: Thu, 10 Dec 2026 19:32:37 GMT  
		Size: 17.8 MB (17756033 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24b83f6de6595f32ff0388a85dcafb121c4759a5e6e9f4a93db2d8b215a18869`  
		Last Modified: Thu, 10 Dec 2026 19:32:39 GMT  
		Size: 128.2 MB (128226017 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bcc6c433b78a2e80e56e7dbdf272051916e46fbd19c1b392d1070babc56b4a0f`  
		Last Modified: Thu, 10 Dec 2026 19:32:37 GMT  
		Size: 541.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6.83.0-bookworm` - unknown; unknown

```console
$ docker pull ghost@sha256:8f9fa7ff34ca2decd15fe79ca8af2da40bc4795e53a2b3624e010ba0f7d15d2b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4308184 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a27c5cecb46984be192082a2db4bb8595df2e873891b6649802dc74ce9e8534a`

```dockerfile
```

-	Layers:
	-	`sha256:8e23adb2c1750d7d506bb04ff60bb8d2b718747d73db420475209c9b82893644`  
		Last Modified: Thu, 10 Dec 2026 19:32:37 GMT  
		Size: 4.3 MB (4273358 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:613b8f178572a606da6437e0c324f315e4d3187f73e6cc48832b9bb7882d9171`  
		Last Modified: Thu, 10 Dec 2026 19:32:36 GMT  
		Size: 34.8 KB (34826 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:6.83.0-bookworm` - linux; arm64 variant v8

```console
$ docker pull ghost@sha256:3841467d24b3ab024d7337a255a5015ab629a1ddf81cc63c33da9120a9e35c5d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **219.8 MB (219770698 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fc633ef6e382a63ce6d2d1527ac5535392a2336ac6f2a957de19f0345bee09c7`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Wed, 09 Dec 2026 17:24:17 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Wed, 09 Dec 2026 17:25:29 GMT
ENV NODE_VERSION=22.24.0
# Wed, 09 Dec 2026 17:25:29 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       armhf) ARCH='armv7l' OPENSSL_ARCH='linux-armv4';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:25:29 GMT
ENV YARN_VERSION=1.22.22
# Wed, 09 Dec 2026 17:25:40 GMT
RUN set -ex   && savedAptMark="$(apt-mark showmanual)"   && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr --no-install-recommends   && rm -rf /var/lib/apt/lists/*   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apt-mark auto '.*' > /dev/null   && { [ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; }   && find /usr/local -type f -executable -exec ldd '{}' ';'     | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'     | sort -u     | xargs -r dpkg-query --search     | cut -d: -f1     | sort -u     | xargs -r apt-mark manual   && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false   && yarn --version   && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:25:40 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 17:25:40 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 17:25:40 GMT
CMD ["node"]
# Thu, 10 Dec 2026 20:18:16 GMT
ENV GOSU_VERSION=1.19
# Thu, 10 Dec 2026 20:18:16 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 20:18:16 GMT
ENV NODE_ENV=production
# Thu, 10 Dec 2026 20:18:16 GMT
ENV GHOST_CLI_VERSION=1.35.1
# Thu, 10 Dec 2026 20:18:16 GMT
ENV GHOST_CLI_SHA=018b09f41429cdc37ba1abbe2f70081ed6053c99
# Thu, 10 Dec 2026 20:18:16 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Thu, 10 Dec 2026 20:18:30 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Thu, 10 Dec 2026 20:18:30 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Thu, 10 Dec 2026 20:18:30 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Thu, 10 Dec 2026 20:18:30 GMT
ENV GHOST_VERSION=6.83.0
# Thu, 10 Dec 2026 20:19:02 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends g++ make python3; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Thu, 10 Dec 2026 20:19:02 GMT
WORKDIR /var/lib/ghost
# Thu, 10 Dec 2026 20:19:02 GMT
VOLUME [/var/lib/ghost/content]
# Thu, 10 Dec 2026 20:19:02 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 20:19:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 20:19:02 GMT
EXPOSE map[2368/tcp:{}]
# Thu, 10 Dec 2026 20:19:02 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:7f1aa0b5c351d0542b2066749ed47608e5873bcdd1fd14f4df6f0a05cac02f8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:09 GMT  
		Size: 28.1 MB (28144305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9f1a07190f7789b122aeeadea082a17594e185e4b6bae305aeebb7c64f9fefbf`  
		Last Modified: Wed, 09 Dec 2026 17:25:02 GMT  
		Size: 3.3 KB (3306 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:554cc9c9e5e90c368e66d57d56486b797934001b3f96ba29d6d42e28f32c2d66`  
		Last Modified: Wed, 09 Dec 2026 17:25:57 GMT  
		Size: 50.0 MB (50036354 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48f3ae953b87f8924b2da80c24ff9f34f2c3afaf79a6c6c5cf8b9b259bf940d4`  
		Last Modified: Wed, 09 Dec 2026 17:25:55 GMT  
		Size: 1.7 MB (1713005 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5f81229bf5eee445a8ea39a34f37c04afd2fcba7268570b9d6787a02d2d50027`  
		Last Modified: Wed, 09 Dec 2026 17:25:55 GMT  
		Size: 446.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7e16d362278e99dd685aa082f750f99e4e345fc18012f50897134ea343ddb876`  
		Last Modified: Thu, 10 Dec 2026 20:19:43 GMT  
		Size: 1.2 MB (1202085 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7b85a37203f5c90a7a5181eff5e055e988182dd05f584d86250178c58318cb40`  
		Last Modified: Thu, 10 Dec 2026 20:19:43 GMT  
		Size: 10.8 MB (10814394 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa6de437bd1e63a7719da6999bac8788257dd988841d7375ab0ef9c620467bc3`  
		Last Modified: Thu, 10 Dec 2026 20:19:46 GMT  
		Size: 127.9 MB (127856230 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7d49284c4c9ff258d76435d083ffda3dc750bbdabe0a97cc66e873d0d1bebb29`  
		Last Modified: Thu, 10 Dec 2026 20:19:43 GMT  
		Size: 541.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6.83.0-bookworm` - unknown; unknown

```console
$ docker pull ghost@sha256:5c2daa112fba369ea467d10ceefd38f4c1b1fb5a74aba9ab3af9929afda6f785
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4272225 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d07f4c7423a29e37f2d9291615a162021aeb5a673d70cf532a543bc04462bcaf`

```dockerfile
```

-	Layers:
	-	`sha256:45b5abcf67bbaf2b39c75c44eb5c4c0868d56461c0a2b2bb045af006bb5e1171`  
		Last Modified: Thu, 10 Dec 2026 20:19:43 GMT  
		Size: 4.2 MB (4237355 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:05dd90ad58e7c9307368da65fed5c3c9140de5b465ba6117599f9c8a9bd53411`  
		Last Modified: Thu, 10 Dec 2026 20:19:42 GMT  
		Size: 34.9 KB (34870 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:6.83.0-next`

```console
$ docker pull ghost@sha256:f0ae7d6f2898fcfa8db882b7f3ac5a2bf40e1744d00d158f790995fdcd32384d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ghost:6.83.0-next` - linux; amd64

```console
$ docker pull ghost@sha256:6a4f5f8e86282ad7004c34e1d7cb4054df89db01a12b40e5b2048ac1d76ca2a2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **148.5 MB (148480464 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c7aef83a32da4f99a3c7ababffb1ee607421535560967cf3d90e86474d369b70`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Wed, 09 Dec 2026 17:24:22 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Wed, 09 Dec 2026 17:24:44 GMT
ENV NODE_VERSION=26.15.0
# Wed, 09 Dec 2026 17:24:44 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       s390x) ARCH='s390x' OPENSSL_ARCH='linux*-s390x';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:24:44 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 17:24:44 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 17:24:44 GMT
CMD ["node"]
# Thu, 10 Dec 2026 19:29:18 GMT
ENV GOSU_VERSION=1.19
# Thu, 10 Dec 2026 19:29:18 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-mark manual ca-certificates > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 19:29:18 GMT
RUN set -eux; 	deluser node; 	rm -rf /home/node; 	groupadd --gid 1000 ghost; 	useradd --uid 1000 --gid 1000 --home-dir /home/ghost --no-create-home --shell /bin/bash ghost # buildkit
# Thu, 10 Dec 2026 19:29:18 GMT
ENV GHOST_INSTALL=/home/ghost
# Thu, 10 Dec 2026 19:29:18 GMT
ENV GHOST_CONTENT=/home/ghost/content
# Thu, 10 Dec 2026 19:29:18 GMT
ENV GHOST_VERSION=6.83.0
# Thu, 10 Dec 2026 19:29:18 GMT
ENV GHOST_SOURCE=https://github.com/TryGhost/Ghost/archive/refs/tags/v6.83.0.tar.gz
# Thu, 10 Dec 2026 19:29:18 GMT
ENV GHOST_SOURCE_SHA256=d78480d9e7001d768515e18bf78633001984bd7fe8875c906c54792efd418738
# Thu, 10 Dec 2026 19:29:18 GMT
ENV GHOST_THEME_SOURCE_VERSION=1.7.7
# Thu, 10 Dec 2026 19:29:18 GMT
ENV GHOST_THEME_SOURCE=https://github.com/TryGhost/Source/archive/refs/tags/v1.7.7.tar.gz
# Thu, 10 Dec 2026 19:29:18 GMT
ENV GHOST_THEME_SOURCE_SHA256=cac7a6b0406a73bf62333d53a4955eed88f7ec9713abffd62a974435bd815056
# Thu, 10 Dec 2026 19:30:20 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates wget; 		preBuild="$(find /root /tmp -mindepth 1 | sort)"; 	buildTmp="$(mktemp -d)"; 	mkdir "$buildTmp/home" "$buildTmp/tmp"; 	export HOME="$buildTmp/home" TMPDIR="$buildTmp/tmp" XDG_CACHE_HOME="$buildTmp/cache" XDG_DATA_HOME="$buildTmp/data" npm_config_cache="$buildTmp/npm"; 		npm install --global --prefix "$buildTmp/corepack" corepack@0.37.0; 	export PATH="$buildTmp/corepack/bin:$PATH"; 	corepack enable --install-directory "$buildTmp/corepack/bin"; 		src=/usr/src/ghost; 	mkdir -p "$src"; 	cd "$src"; 	wget -O ghost.tar.gz "$GHOST_SOURCE"; 	echo "$GHOST_SOURCE_SHA256  ghost.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file ghost.tar.gz --strip-components=1; 	rm ghost.tar.gz; 	[ "$(node -p 'require("./ghost/package.json").version')" = "$GHOST_VERSION" ]; 		themeDir='ghost/content/themes/source'; 	mkdir -p "$themeDir"; 	wget -O source.tar.gz "$GHOST_THEME_SOURCE"; 	echo "$GHOST_THEME_SOURCE_SHA256  source.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file source.tar.gz --strip-components=1 --directory "$themeDir"; 	rm source.tar.gz; 	[ "$(node -p 'require(process.argv[1]).version' "./$themeDir/package.json")" = "$GHOST_THEME_SOURCE_VERSION" ]; 		export pnpm_config_enable_global_virtual_store=false CI=true NX_NO_CLOUD=true NX_DAEMON=false NX_TUI=false HUSKY=0; 		pnpm install --frozen-lockfile --no-runtime; 		pnpm --filter-prod 'ghost^...' --recursive run build; 	pnpm --filter ghost run build:tsc; 	pnpm --filter ghost run build:assets; 	GHOST_BUILD_VERSION="$GHOST_VERSION" pnpm nx run @tryghost/admin:build; 	[ -f ghost/core/built/admin/index.html ]; 	[ -d ghost/core/built/embed-renderer ]; 		pnpm --filter ghost --config.inject-workspace-packages=true deploy --prod "$GHOST_INSTALL"; 		cd /; 	rm -rf "$src" "$buildTmp"; 		cd "$GHOST_INSTALL"; 	node scripts/prune.mts "$GHOST_INSTALL" --profile=image; 		ln -s config.production.json config.development.json; 		mv content content.orig; 	mkdir content; 	[ -f content.orig/themes/source/package.json ]; 		chown -R ghost:ghost "$GHOST_INSTALL"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		unset HOME TMPDIR; 	newTmp="$(find /tmp -mindepth 1 -maxdepth 1 | grep -vxF "$preBuild" || :)"; 	[ -z "$newTmp" ] || rm -rf $newTmp; 	leftovers="$(find /root /tmp -mindepth 1 | grep -vxF "$preBuild" || :)"; 	if [ -n "$leftovers" ]; then echo >&2 "error: the build left files behind:"; echo >&2 "$leftovers"; exit 1; fi; 		node --version; 	gosu ghost node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Thu, 10 Dec 2026 19:30:20 GMT
ENV NODE_ENV=production
# Thu, 10 Dec 2026 19:30:20 GMT
COPY --chown=ghost:ghost config.production.json /home/ghost/ # buildkit
# Thu, 10 Dec 2026 19:30:20 GMT
RUN set -eux; 	chmod 1777 "$GHOST_CONTENT"; 	cd "$GHOST_INSTALL"; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_VERSION" ]; 	node -e 'JSON.parse(require("fs").readFileSync("config.production.json"))'; 	[ "$(readlink -f config.development.json)" = "$GHOST_INSTALL/config.production.json" ] # buildkit
# Thu, 10 Dec 2026 19:30:20 GMT
WORKDIR /home/ghost
# Thu, 10 Dec 2026 19:30:20 GMT
VOLUME [/home/ghost/content]
# Thu, 10 Dec 2026 19:30:20 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 19:30:20 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 19:30:20 GMT
EXPOSE map[2368/tcp:{}]
# Thu, 10 Dec 2026 19:30:20 GMT
CMD ["node" "index.js"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6f7f5bb49fcfebe8508ca4d64985af88ee0a00a900231b56f20ab2884e38acd1`  
		Last Modified: Wed, 09 Dec 2026 17:24:59 GMT  
		Size: 3.3 KB (3308 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ee02a3b7c47c7722a7c9776c95f4d6bfe10d6da3a202709cf9b4d2bf9b4297f`  
		Last Modified: Wed, 09 Dec 2026 17:25:02 GMT  
		Size: 60.0 MB (59956244 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d164993d51b2b1a1190534ab2b501cdc94f208c0d1915fbc7ab35fcfcbf26b32`  
		Last Modified: Wed, 09 Dec 2026 17:24:59 GMT  
		Size: 443.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a39fabdde5a61973563777c05e1c50db8c5fc64411c751871d4efde207a1972a`  
		Last Modified: Thu, 10 Dec 2026 19:30:41 GMT  
		Size: 2.1 MB (2075443 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f795b9bfdb7aa80dd11359acb1784b4d8995ae5f1429dbc1959f9e38b4ae8ca5`  
		Last Modified: Thu, 10 Dec 2026 19:30:41 GMT  
		Size: 1.2 KB (1243 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ccf43de707f3a34d51af3c54617313325151e2e7ae44ef584b5cbfbd024830ec`  
		Last Modified: Thu, 10 Dec 2026 19:30:42 GMT  
		Size: 56.6 MB (56599215 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:21c848cf6be425456e3b18db783b08fde1c277d57355e44929987fbdcb75ec1c`  
		Last Modified: Thu, 10 Dec 2026 19:30:41 GMT  
		Size: 378.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:874daff06d032d10fcf9f3fe6413869a209f81d1a4837bd85b1334c02d001108`  
		Last Modified: Thu, 10 Dec 2026 19:30:42 GMT  
		Size: 148.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55de00855af68d636b1db4ed028d7ee6375aab41f72bafd8c59e558ccd3e25bd`  
		Last Modified: Thu, 10 Dec 2026 19:30:42 GMT  
		Size: 1.8 KB (1828 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6.83.0-next` - unknown; unknown

```console
$ docker pull ghost@sha256:a8ea319fc8efa8cefadb3f962ae63c4478359170124be06e225216b7810c3432
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.6 MB (3606652 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3eeea1e27d3d3a54768fa422689fc39586f8487e2ba9f178baa4316d8930fd6b`

```dockerfile
```

-	Layers:
	-	`sha256:758e8853635bb62c89d7921587329bb45c16b555590962333d8176bda6751d3b`  
		Last Modified: Thu, 10 Dec 2026 19:30:41 GMT  
		Size: 3.6 MB (3562651 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6782547b7db27a61fffbbe53ecbf1c5de0a23e7aa2538bdd642a76e58861af6f`  
		Last Modified: Thu, 10 Dec 2026 19:30:41 GMT  
		Size: 44.0 KB (44001 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:6.83.0-next` - linux; arm64 variant v8

```console
$ docker pull ghost@sha256:d720e976dd0ddbeba33063627018a52b7c8729924cc0f378a0c085b1c3fbb6a0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **148.9 MB (148905080 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ac4e78859c01c88589fe1fdaab6fed5b2ba0e54768842cec697beb0780a9b9de`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Wed, 09 Dec 2026 17:23:29 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Wed, 09 Dec 2026 17:23:52 GMT
ENV NODE_VERSION=26.15.0
# Wed, 09 Dec 2026 17:23:52 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       s390x) ARCH='s390x' OPENSSL_ARCH='linux*-s390x';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:23:52 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 17:23:52 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 17:23:52 GMT
CMD ["node"]
# Thu, 10 Dec 2026 20:18:29 GMT
ENV GOSU_VERSION=1.19
# Thu, 10 Dec 2026 20:18:29 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-mark manual ca-certificates > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 20:18:29 GMT
RUN set -eux; 	deluser node; 	rm -rf /home/node; 	groupadd --gid 1000 ghost; 	useradd --uid 1000 --gid 1000 --home-dir /home/ghost --no-create-home --shell /bin/bash ghost # buildkit
# Thu, 10 Dec 2026 20:18:29 GMT
ENV GHOST_INSTALL=/home/ghost
# Thu, 10 Dec 2026 20:18:29 GMT
ENV GHOST_CONTENT=/home/ghost/content
# Thu, 10 Dec 2026 20:18:29 GMT
ENV GHOST_VERSION=6.83.0
# Thu, 10 Dec 2026 20:18:29 GMT
ENV GHOST_SOURCE=https://github.com/TryGhost/Ghost/archive/refs/tags/v6.83.0.tar.gz
# Thu, 10 Dec 2026 20:18:29 GMT
ENV GHOST_SOURCE_SHA256=d78480d9e7001d768515e18bf78633001984bd7fe8875c906c54792efd418738
# Thu, 10 Dec 2026 20:18:29 GMT
ENV GHOST_THEME_SOURCE_VERSION=1.7.7
# Thu, 10 Dec 2026 20:18:29 GMT
ENV GHOST_THEME_SOURCE=https://github.com/TryGhost/Source/archive/refs/tags/v1.7.7.tar.gz
# Thu, 10 Dec 2026 20:18:29 GMT
ENV GHOST_THEME_SOURCE_SHA256=cac7a6b0406a73bf62333d53a4955eed88f7ec9713abffd62a974435bd815056
# Thu, 10 Dec 2026 20:19:33 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates wget; 		preBuild="$(find /root /tmp -mindepth 1 | sort)"; 	buildTmp="$(mktemp -d)"; 	mkdir "$buildTmp/home" "$buildTmp/tmp"; 	export HOME="$buildTmp/home" TMPDIR="$buildTmp/tmp" XDG_CACHE_HOME="$buildTmp/cache" XDG_DATA_HOME="$buildTmp/data" npm_config_cache="$buildTmp/npm"; 		npm install --global --prefix "$buildTmp/corepack" corepack@0.37.0; 	export PATH="$buildTmp/corepack/bin:$PATH"; 	corepack enable --install-directory "$buildTmp/corepack/bin"; 		src=/usr/src/ghost; 	mkdir -p "$src"; 	cd "$src"; 	wget -O ghost.tar.gz "$GHOST_SOURCE"; 	echo "$GHOST_SOURCE_SHA256  ghost.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file ghost.tar.gz --strip-components=1; 	rm ghost.tar.gz; 	[ "$(node -p 'require("./ghost/package.json").version')" = "$GHOST_VERSION" ]; 		themeDir='ghost/content/themes/source'; 	mkdir -p "$themeDir"; 	wget -O source.tar.gz "$GHOST_THEME_SOURCE"; 	echo "$GHOST_THEME_SOURCE_SHA256  source.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file source.tar.gz --strip-components=1 --directory "$themeDir"; 	rm source.tar.gz; 	[ "$(node -p 'require(process.argv[1]).version' "./$themeDir/package.json")" = "$GHOST_THEME_SOURCE_VERSION" ]; 		export pnpm_config_enable_global_virtual_store=false CI=true NX_NO_CLOUD=true NX_DAEMON=false NX_TUI=false HUSKY=0; 		pnpm install --frozen-lockfile --no-runtime; 		pnpm --filter-prod 'ghost^...' --recursive run build; 	pnpm --filter ghost run build:tsc; 	pnpm --filter ghost run build:assets; 	GHOST_BUILD_VERSION="$GHOST_VERSION" pnpm nx run @tryghost/admin:build; 	[ -f ghost/core/built/admin/index.html ]; 	[ -d ghost/core/built/embed-renderer ]; 		pnpm --filter ghost --config.inject-workspace-packages=true deploy --prod "$GHOST_INSTALL"; 		cd /; 	rm -rf "$src" "$buildTmp"; 		cd "$GHOST_INSTALL"; 	node scripts/prune.mts "$GHOST_INSTALL" --profile=image; 		ln -s config.production.json config.development.json; 		mv content content.orig; 	mkdir content; 	[ -f content.orig/themes/source/package.json ]; 		chown -R ghost:ghost "$GHOST_INSTALL"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		unset HOME TMPDIR; 	newTmp="$(find /tmp -mindepth 1 -maxdepth 1 | grep -vxF "$preBuild" || :)"; 	[ -z "$newTmp" ] || rm -rf $newTmp; 	leftovers="$(find /root /tmp -mindepth 1 | grep -vxF "$preBuild" || :)"; 	if [ -n "$leftovers" ]; then echo >&2 "error: the build left files behind:"; echo >&2 "$leftovers"; exit 1; fi; 		node --version; 	gosu ghost node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Thu, 10 Dec 2026 20:19:33 GMT
ENV NODE_ENV=production
# Thu, 10 Dec 2026 20:19:33 GMT
COPY --chown=ghost:ghost config.production.json /home/ghost/ # buildkit
# Thu, 10 Dec 2026 20:19:33 GMT
RUN set -eux; 	chmod 1777 "$GHOST_CONTENT"; 	cd "$GHOST_INSTALL"; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_VERSION" ]; 	node -e 'JSON.parse(require("fs").readFileSync("config.production.json"))'; 	[ "$(readlink -f config.development.json)" = "$GHOST_INSTALL/config.production.json" ] # buildkit
# Thu, 10 Dec 2026 20:19:33 GMT
WORKDIR /home/ghost
# Thu, 10 Dec 2026 20:19:33 GMT
VOLUME [/home/ghost/content]
# Thu, 10 Dec 2026 20:19:33 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 20:19:33 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 20:19:33 GMT
EXPOSE map[2368/tcp:{}]
# Thu, 10 Dec 2026 20:19:33 GMT
CMD ["node" "index.js"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:428cea4ca6d1d895f3c950d70fc5f20ca1b2be9e5371cd363d2c88c206898740`  
		Last Modified: Wed, 09 Dec 2026 17:24:08 GMT  
		Size: 3.3 KB (3313 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a4f8f92a169592b4c21a3544f3bd0195be4414717abe09953fac5a3777636e9`  
		Last Modified: Wed, 09 Dec 2026 17:24:10 GMT  
		Size: 59.8 MB (59824380 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:01d87699a5baa01ed2059cd3b365e19cef7088139445c7c63ee15173308d7181`  
		Last Modified: Wed, 09 Dec 2026 17:24:08 GMT  
		Size: 446.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84a7627e016c1c120340abd1fd677752b84623b8ac955ac0309718dfc7af88ce`  
		Last Modified: Thu, 10 Dec 2026 20:19:59 GMT  
		Size: 2.0 MB (2010588 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7dcee769c45d06cbb99e98c45cd8efd8b2be491750916597a02b99657142c8e5`  
		Last Modified: Thu, 10 Dec 2026 20:19:59 GMT  
		Size: 1.2 KB (1243 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0778fdc1ab781fa0ea92557d79421b1a3db8d0e13edef98ae8b08ff7cba7c0b2`  
		Last Modified: Thu, 10 Dec 2026 20:20:01 GMT  
		Size: 56.9 MB (56864688 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:00c74e3f4ce78ac58ffeee17692213ab559268606522b3dcd619740d37448665`  
		Last Modified: Thu, 10 Dec 2026 20:19:59 GMT  
		Size: 378.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc6b99e8a1fe711990d2613df70b8513670c4921b90d26afa3d02de95395ca68`  
		Last Modified: Thu, 10 Dec 2026 20:20:00 GMT  
		Size: 147.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24113e048dc2cafe6ceca99579a876b032b9fbe5b3fadbf5e0ed09c7a5403d81`  
		Last Modified: Thu, 10 Dec 2026 20:20:00 GMT  
		Size: 1.8 KB (1831 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6.83.0-next` - unknown; unknown

```console
$ docker pull ghost@sha256:e3466ccbe468b953390b598fe9f05f55bbb448cc9fd8165f3842837a117a2c3d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.6 MB (3607178 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2c5e3f79bc6de842db876e85f452c2614608c211ee3881690bfc748428ab4e3d`

```dockerfile
```

-	Layers:
	-	`sha256:d1633163145072fca2b88dd62a06611b17c25993f7ada34d340a86de2d05e0a3`  
		Last Modified: Thu, 10 Dec 2026 20:19:59 GMT  
		Size: 3.6 MB (3562980 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8e6e0837ea2f404070513d5549e25072689760e06227f786f6d8ca08f3877835`  
		Last Modified: Thu, 10 Dec 2026 20:19:59 GMT  
		Size: 44.2 KB (44198 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:6.83.0-next-alpine`

```console
$ docker pull ghost@sha256:9e32ab9c26edc6dd0c383a3e077620d9c34b606dfde27f95c4f624ce26452b3e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ghost:6.83.0-next-alpine` - linux; amd64

```console
$ docker pull ghost@sha256:212dc72e418750b94d01be9dfe72bd1f4ee41b5cee543f182611f50ed3b5d1b9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **120.4 MB (120431926 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1e15f141eda52b7a2d1eea333170745c5b4fd3e10542a1226312f26ea26fdfad`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","index.js"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Wed, 09 Dec 2026 17:24:06 GMT
ENV NODE_VERSION=26.15.0
# Wed, 09 Dec 2026 17:24:06 GMT
RUN addgroup -g 1000 node     && adduser -u 1000 -G node -s /bin/sh -D node     && apk add --no-cache         libatomic         libstdc++     && apk add --no-cache --virtual .build-deps         gnupg         curl     && ARCH= OPENSSL_ARCH='linux*' && alpineArch="$(apk --print-arch)"       && case "${alpineArch##*-}" in         x86_64) ARCH='x64' OPENSSL_ARCH=linux-x86_64;;         aarch64) OPENSSL_ARCH=linux-aarch64;;         *) echo "unsupported architecture"; exit 1 ;;       esac     && export GNUPGHOME="$(mktemp -d)"     && set -ex     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do         { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||         { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done   && if [ "$ARCH" = "x64" ]; then     curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && ln -s /usr/local/bin/node /usr/local/bin/nodejs;   else     echo "Building from source"     && apk add --no-cache --virtual .build-deps-full         binutils-gold         g++         gcc         libgcc         linux-headers         make         python3         py-setuptools         rust         cargo     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xf "node-v$NODE_VERSION.tar.xz"     && cd "node-v$NODE_VERSION"     && ./configure     && make -j$(getconf _NPROCESSORS_ONLN) V=     && make install     && apk del .build-deps-full     && cd ..     && rm -Rf "node-v$NODE_VERSION"     && rm "node-v$NODE_VERSION.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt;   fi   && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;   && apk del .build-deps   && node --version   && npm --version   && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:24:06 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 17:24:06 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 17:24:06 GMT
CMD ["node"]
# Thu, 10 Dec 2026 19:29:16 GMT
ENV GOSU_VERSION=1.19
# Thu, 10 Dec 2026 19:29:16 GMT
RUN set -eux; 	apk add --no-cache --virtual .gosu-deps ca-certificates dpkg gnupg; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 19:29:16 GMT
RUN set -eux; 	deluser node; 	rm -rf /home/node; 	addgroup -g 1000 ghost; 	adduser -u 1000 -G ghost -h /home/ghost -s /bin/sh -H -D ghost # buildkit
# Thu, 10 Dec 2026 19:29:16 GMT
ENV GHOST_INSTALL=/home/ghost
# Thu, 10 Dec 2026 19:29:16 GMT
ENV GHOST_CONTENT=/home/ghost/content
# Thu, 10 Dec 2026 19:29:16 GMT
ENV GHOST_VERSION=6.83.0
# Thu, 10 Dec 2026 19:29:16 GMT
ENV GHOST_SOURCE=https://github.com/TryGhost/Ghost/archive/refs/tags/v6.83.0.tar.gz
# Thu, 10 Dec 2026 19:29:16 GMT
ENV GHOST_SOURCE_SHA256=d78480d9e7001d768515e18bf78633001984bd7fe8875c906c54792efd418738
# Thu, 10 Dec 2026 19:29:16 GMT
ENV GHOST_THEME_SOURCE_VERSION=1.7.7
# Thu, 10 Dec 2026 19:29:16 GMT
ENV GHOST_THEME_SOURCE=https://github.com/TryGhost/Source/archive/refs/tags/v1.7.7.tar.gz
# Thu, 10 Dec 2026 19:29:16 GMT
ENV GHOST_THEME_SOURCE_SHA256=cac7a6b0406a73bf62333d53a4955eed88f7ec9713abffd62a974435bd815056
# Thu, 10 Dec 2026 19:30:08 GMT
RUN set -eux; 	preBuild="$(find /root /tmp -mindepth 1 | sort)"; 	buildTmp="$(mktemp -d)"; 	mkdir "$buildTmp/home" "$buildTmp/tmp"; 	export HOME="$buildTmp/home" TMPDIR="$buildTmp/tmp" XDG_CACHE_HOME="$buildTmp/cache" XDG_DATA_HOME="$buildTmp/data" npm_config_cache="$buildTmp/npm"; 		npm install --global --prefix "$buildTmp/corepack" corepack@0.37.0; 	export PATH="$buildTmp/corepack/bin:$PATH"; 	corepack enable --install-directory "$buildTmp/corepack/bin"; 		src=/usr/src/ghost; 	mkdir -p "$src"; 	cd "$src"; 	wget -O ghost.tar.gz "$GHOST_SOURCE"; 	echo "$GHOST_SOURCE_SHA256  ghost.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file ghost.tar.gz --strip-components=1; 	rm ghost.tar.gz; 	[ "$(node -p 'require("./ghost/package.json").version')" = "$GHOST_VERSION" ]; 		themeDir='ghost/content/themes/source'; 	mkdir -p "$themeDir"; 	wget -O source.tar.gz "$GHOST_THEME_SOURCE"; 	echo "$GHOST_THEME_SOURCE_SHA256  source.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file source.tar.gz --strip-components=1 --directory "$themeDir"; 	rm source.tar.gz; 	[ "$(node -p 'require(process.argv[1]).version' "./$themeDir/package.json")" = "$GHOST_THEME_SOURCE_VERSION" ]; 		export pnpm_config_enable_global_virtual_store=false CI=true NX_NO_CLOUD=true NX_DAEMON=false NX_TUI=false HUSKY=0; 		pnpm install --frozen-lockfile --no-runtime; 		pnpm --filter-prod 'ghost^...' --recursive run build; 	pnpm --filter ghost run build:tsc; 	pnpm --filter ghost run build:assets; 	GHOST_BUILD_VERSION="$GHOST_VERSION" pnpm nx run @tryghost/admin:build; 	[ -f ghost/core/built/admin/index.html ]; 	[ -d ghost/core/built/embed-renderer ]; 		pnpm --filter ghost --config.inject-workspace-packages=true deploy --prod "$GHOST_INSTALL"; 		cd /; 	rm -rf "$src" "$buildTmp"; 		cd "$GHOST_INSTALL"; 	node scripts/prune.mts "$GHOST_INSTALL" --profile=image; 		ln -s config.production.json config.development.json; 		mv content content.orig; 	mkdir content; 	[ -f content.orig/themes/source/package.json ]; 		chown -R ghost:ghost "$GHOST_INSTALL"; 		unset HOME TMPDIR; 	newTmp="$(find /tmp -mindepth 1 -maxdepth 1 | grep -vxF "$preBuild" || :)"; 	[ -z "$newTmp" ] || rm -rf $newTmp; 	leftovers="$(find /root /tmp -mindepth 1 | grep -vxF "$preBuild" || :)"; 	if [ -n "$leftovers" ]; then echo >&2 "error: the build left files behind:"; echo >&2 "$leftovers"; exit 1; fi; 		node --version; 	gosu ghost node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Thu, 10 Dec 2026 19:30:08 GMT
ENV NODE_ENV=production
# Thu, 10 Dec 2026 19:30:08 GMT
COPY --chown=ghost:ghost config.production.json /home/ghost/ # buildkit
# Thu, 10 Dec 2026 19:30:08 GMT
RUN set -eux; 	chmod 1777 "$GHOST_CONTENT"; 	cd "$GHOST_INSTALL"; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_VERSION" ]; 	node -e 'JSON.parse(require("fs").readFileSync("config.production.json"))'; 	[ "$(readlink -f config.development.json)" = "$GHOST_INSTALL/config.production.json" ] # buildkit
# Thu, 10 Dec 2026 19:30:08 GMT
WORKDIR /home/ghost
# Thu, 10 Dec 2026 19:30:08 GMT
VOLUME [/home/ghost/content]
# Thu, 10 Dec 2026 19:30:08 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 19:30:08 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 19:30:08 GMT
EXPOSE map[2368/tcp:{}]
# Thu, 10 Dec 2026 19:30:08 GMT
CMD ["node" "index.js"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4eddd44c54e8b76eeb3b86777e06e40afe6eb8bfe97a9a3008615f6e12095dc`  
		Last Modified: Wed, 09 Dec 2026 17:24:21 GMT  
		Size: 59.2 MB (59191923 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6d7c0bf830a5a1438a63954d3bdb82545ab103108b5ed1a516010af703dcba1`  
		Last Modified: Wed, 09 Dec 2026 17:24:19 GMT  
		Size: 442.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d771e9bb25ca60e418ac6a0ff88ea9572c9e96ae812e3107df927f502b129e2`  
		Last Modified: Thu, 10 Dec 2026 19:30:26 GMT  
		Size: 901.0 KB (900998 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de39220eae42f60313ba5350c3fcd0f50f42c6b3264f69b354a248dda353accd`  
		Last Modified: Thu, 10 Dec 2026 19:30:26 GMT  
		Size: 934.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f051fa408b802af46c4709d724a984d9687e9f2ac9a64981ac9a07b6d651edf7`  
		Last Modified: Thu, 10 Dec 2026 19:30:28 GMT  
		Size: 56.5 MB (56481572 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c49db44ac7d34471f29094492850bf32e25d90016a4427d2b7ce72a3cfe8fd3`  
		Last Modified: Thu, 10 Dec 2026 19:30:26 GMT  
		Size: 377.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a29df8da9227d4af47b6aef236967661dd9aea4e2c982b6eb317abcb8bcb1dbe`  
		Last Modified: Thu, 10 Dec 2026 19:30:27 GMT  
		Size: 149.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4719e1668523e38abb6fa13403d71c486393a70f215d4eb29022fe62f5fd6ab`  
		Last Modified: Thu, 10 Dec 2026 19:30:28 GMT  
		Size: 1.8 KB (1826 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6.83.0-next-alpine` - unknown; unknown

```console
$ docker pull ghost@sha256:99fa27eb352ad61ea95b436880e0d14eb6d2d35646220ba4cf918c614c9452fc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.6 MB (1580097 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bcaf25ebf8e666803ed44be3d30508fb41c125727c0ea2a2cb487f7cd16bb032`

```dockerfile
```

-	Layers:
	-	`sha256:4c430f691e1d30bbdfb6d5db1a52176502bbb6117625f9e12558460d8aca6259`  
		Last Modified: Thu, 10 Dec 2026 19:30:26 GMT  
		Size: 1.5 MB (1539943 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:eaf3e8f8d82892cfac5c3afa99d3fcf14473bebf0f14d263f850380a5aa853f2`  
		Last Modified: Thu, 10 Dec 2026 19:30:26 GMT  
		Size: 40.2 KB (40154 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:6.83.0-next-alpine` - linux; arm64 variant v8

```console
$ docker pull ghost@sha256:a1bda2d8d403cd255b31fd8536cb2f7eefcc85ad40d0930bcbc9495549d98097
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **125.8 MB (125836704 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e488f814fa3d41cbf088ee0789c3fe5a3e86aacfa4c288db97eebe530c198990`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","index.js"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Wed, 09 Dec 2026 18:44:38 GMT
ENV NODE_VERSION=26.15.0
# Wed, 09 Dec 2026 18:44:38 GMT
RUN addgroup -g 1000 node     && adduser -u 1000 -G node -s /bin/sh -D node     && apk add --no-cache         libatomic         libstdc++     && apk add --no-cache --virtual .build-deps         gnupg         curl     && ARCH= OPENSSL_ARCH='linux*' && alpineArch="$(apk --print-arch)"       && case "${alpineArch##*-}" in         x86_64) ARCH='x64' OPENSSL_ARCH=linux-x86_64;;         aarch64) OPENSSL_ARCH=linux-aarch64;;         *) echo "unsupported architecture"; exit 1 ;;       esac     && export GNUPGHOME="$(mktemp -d)"     && set -ex     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do         { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||         { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done   && if [ "$ARCH" = "x64" ]; then     curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && ln -s /usr/local/bin/node /usr/local/bin/nodejs;   else     echo "Building from source"     && apk add --no-cache --virtual .build-deps-full         binutils-gold         g++         gcc         libgcc         linux-headers         make         python3         py-setuptools         rust         cargo     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xf "node-v$NODE_VERSION.tar.xz"     && cd "node-v$NODE_VERSION"     && ./configure     && make -j$(getconf _NPROCESSORS_ONLN) V=     && make install     && apk del .build-deps-full     && cd ..     && rm -Rf "node-v$NODE_VERSION"     && rm "node-v$NODE_VERSION.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt;   fi   && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;   && apk del .build-deps   && node --version   && npm --version   && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 18:44:38 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 18:44:38 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 18:44:38 GMT
CMD ["node"]
# Thu, 10 Dec 2026 20:18:24 GMT
ENV GOSU_VERSION=1.19
# Thu, 10 Dec 2026 20:18:24 GMT
RUN set -eux; 	apk add --no-cache --virtual .gosu-deps ca-certificates dpkg gnupg; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 20:18:24 GMT
RUN set -eux; 	deluser node; 	rm -rf /home/node; 	addgroup -g 1000 ghost; 	adduser -u 1000 -G ghost -h /home/ghost -s /bin/sh -H -D ghost # buildkit
# Thu, 10 Dec 2026 20:18:24 GMT
ENV GHOST_INSTALL=/home/ghost
# Thu, 10 Dec 2026 20:18:24 GMT
ENV GHOST_CONTENT=/home/ghost/content
# Thu, 10 Dec 2026 20:18:24 GMT
ENV GHOST_VERSION=6.83.0
# Thu, 10 Dec 2026 20:18:24 GMT
ENV GHOST_SOURCE=https://github.com/TryGhost/Ghost/archive/refs/tags/v6.83.0.tar.gz
# Thu, 10 Dec 2026 20:18:24 GMT
ENV GHOST_SOURCE_SHA256=d78480d9e7001d768515e18bf78633001984bd7fe8875c906c54792efd418738
# Thu, 10 Dec 2026 20:18:24 GMT
ENV GHOST_THEME_SOURCE_VERSION=1.7.7
# Thu, 10 Dec 2026 20:18:24 GMT
ENV GHOST_THEME_SOURCE=https://github.com/TryGhost/Source/archive/refs/tags/v1.7.7.tar.gz
# Thu, 10 Dec 2026 20:18:24 GMT
ENV GHOST_THEME_SOURCE_SHA256=cac7a6b0406a73bf62333d53a4955eed88f7ec9713abffd62a974435bd815056
# Thu, 10 Dec 2026 20:19:23 GMT
RUN set -eux; 	preBuild="$(find /root /tmp -mindepth 1 | sort)"; 	buildTmp="$(mktemp -d)"; 	mkdir "$buildTmp/home" "$buildTmp/tmp"; 	export HOME="$buildTmp/home" TMPDIR="$buildTmp/tmp" XDG_CACHE_HOME="$buildTmp/cache" XDG_DATA_HOME="$buildTmp/data" npm_config_cache="$buildTmp/npm"; 		npm install --global --prefix "$buildTmp/corepack" corepack@0.37.0; 	export PATH="$buildTmp/corepack/bin:$PATH"; 	corepack enable --install-directory "$buildTmp/corepack/bin"; 		src=/usr/src/ghost; 	mkdir -p "$src"; 	cd "$src"; 	wget -O ghost.tar.gz "$GHOST_SOURCE"; 	echo "$GHOST_SOURCE_SHA256  ghost.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file ghost.tar.gz --strip-components=1; 	rm ghost.tar.gz; 	[ "$(node -p 'require("./ghost/package.json").version')" = "$GHOST_VERSION" ]; 		themeDir='ghost/content/themes/source'; 	mkdir -p "$themeDir"; 	wget -O source.tar.gz "$GHOST_THEME_SOURCE"; 	echo "$GHOST_THEME_SOURCE_SHA256  source.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file source.tar.gz --strip-components=1 --directory "$themeDir"; 	rm source.tar.gz; 	[ "$(node -p 'require(process.argv[1]).version' "./$themeDir/package.json")" = "$GHOST_THEME_SOURCE_VERSION" ]; 		export pnpm_config_enable_global_virtual_store=false CI=true NX_NO_CLOUD=true NX_DAEMON=false NX_TUI=false HUSKY=0; 		pnpm install --frozen-lockfile --no-runtime; 		pnpm --filter-prod 'ghost^...' --recursive run build; 	pnpm --filter ghost run build:tsc; 	pnpm --filter ghost run build:assets; 	GHOST_BUILD_VERSION="$GHOST_VERSION" pnpm nx run @tryghost/admin:build; 	[ -f ghost/core/built/admin/index.html ]; 	[ -d ghost/core/built/embed-renderer ]; 		pnpm --filter ghost --config.inject-workspace-packages=true deploy --prod "$GHOST_INSTALL"; 		cd /; 	rm -rf "$src" "$buildTmp"; 		cd "$GHOST_INSTALL"; 	node scripts/prune.mts "$GHOST_INSTALL" --profile=image; 		ln -s config.production.json config.development.json; 		mv content content.orig; 	mkdir content; 	[ -f content.orig/themes/source/package.json ]; 		chown -R ghost:ghost "$GHOST_INSTALL"; 		unset HOME TMPDIR; 	newTmp="$(find /tmp -mindepth 1 -maxdepth 1 | grep -vxF "$preBuild" || :)"; 	[ -z "$newTmp" ] || rm -rf $newTmp; 	leftovers="$(find /root /tmp -mindepth 1 | grep -vxF "$preBuild" || :)"; 	if [ -n "$leftovers" ]; then echo >&2 "error: the build left files behind:"; echo >&2 "$leftovers"; exit 1; fi; 		node --version; 	gosu ghost node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Thu, 10 Dec 2026 20:19:23 GMT
ENV NODE_ENV=production
# Thu, 10 Dec 2026 20:19:24 GMT
COPY --chown=ghost:ghost config.production.json /home/ghost/ # buildkit
# Thu, 10 Dec 2026 20:19:24 GMT
RUN set -eux; 	chmod 1777 "$GHOST_CONTENT"; 	cd "$GHOST_INSTALL"; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_VERSION" ]; 	node -e 'JSON.parse(require("fs").readFileSync("config.production.json"))'; 	[ "$(readlink -f config.development.json)" = "$GHOST_INSTALL/config.production.json" ] # buildkit
# Thu, 10 Dec 2026 20:19:24 GMT
WORKDIR /home/ghost
# Thu, 10 Dec 2026 20:19:24 GMT
VOLUME [/home/ghost/content]
# Thu, 10 Dec 2026 20:19:24 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 20:19:24 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 20:19:24 GMT
EXPOSE map[2368/tcp:{}]
# Thu, 10 Dec 2026 20:19:24 GMT
CMD ["node" "index.js"]
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d3dc208ba784127c1569d245df1d3fb3d38dc9176b3b9ee7b20083a50438364`  
		Last Modified: Wed, 09 Dec 2026 18:44:57 GMT  
		Size: 63.8 MB (63836640 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff88c14cc433b5594d7e27ac4a744c04a759fc63cf24ce98d32cdab996c02e7b`  
		Last Modified: Wed, 09 Dec 2026 18:44:54 GMT  
		Size: 445.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c116d6912d46f935d4912a827b359a45c2c823ba32b15a4543a53ea5a399727e`  
		Last Modified: Thu, 10 Dec 2026 20:19:46 GMT  
		Size: 853.8 KB (853758 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c3b090c419e9a99ce916ab21e29d6038dc9e4af81663f0097eea658c2cfe9433`  
		Last Modified: Thu, 10 Dec 2026 20:19:46 GMT  
		Size: 935.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5b48d379acd8ce6a7c144a1839cea99df62d7da0ce162b7809b947e6dc17632`  
		Last Modified: Thu, 10 Dec 2026 20:19:48 GMT  
		Size: 57.0 MB (56951945 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:853c3f6c31a2cdfcc0092a9ec0ef3afbbad71139d0130ed1f413bfe68b39d387`  
		Last Modified: Thu, 10 Dec 2026 20:19:46 GMT  
		Size: 378.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:50f1e6f9acef9902f6647674310859918ed4ba1b2789f6ab8227e8afd571efea`  
		Last Modified: Thu, 10 Dec 2026 20:19:48 GMT  
		Size: 148.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ae4932100702ffb57be7a30838d9d68ce53ad7f72980760115bb7aaeaa965a04`  
		Last Modified: Thu, 10 Dec 2026 20:19:48 GMT  
		Size: 1.8 KB (1828 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6.83.0-next-alpine` - unknown; unknown

```console
$ docker pull ghost@sha256:0b90ef05c8fa91f1fcac6c90cda6e72cc5dab4ee36474ee5db147e9e1d70bc25
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.6 MB (1579778 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fd4bd2fb1eef6d15a167baf8aae231331bcd59f91728479ea71b66562b7ac756`

```dockerfile
```

-	Layers:
	-	`sha256:f94c43b416a358a7b73616c942de26846a6ff5bd58dd49ded82aa947d3ecd59a`  
		Last Modified: Thu, 10 Dec 2026 20:19:46 GMT  
		Size: 1.5 MB (1539427 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:104ee735375f24c14db001d05c6a64249deb92b9cab16f103d2c6cec42931185`  
		Last Modified: Thu, 10 Dec 2026 20:19:46 GMT  
		Size: 40.4 KB (40351 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:6.83.0-next-alpine3.24`

```console
$ docker pull ghost@sha256:9e32ab9c26edc6dd0c383a3e077620d9c34b606dfde27f95c4f624ce26452b3e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ghost:6.83.0-next-alpine3.24` - linux; amd64

```console
$ docker pull ghost@sha256:212dc72e418750b94d01be9dfe72bd1f4ee41b5cee543f182611f50ed3b5d1b9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **120.4 MB (120431926 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1e15f141eda52b7a2d1eea333170745c5b4fd3e10542a1226312f26ea26fdfad`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","index.js"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Wed, 09 Dec 2026 17:24:06 GMT
ENV NODE_VERSION=26.15.0
# Wed, 09 Dec 2026 17:24:06 GMT
RUN addgroup -g 1000 node     && adduser -u 1000 -G node -s /bin/sh -D node     && apk add --no-cache         libatomic         libstdc++     && apk add --no-cache --virtual .build-deps         gnupg         curl     && ARCH= OPENSSL_ARCH='linux*' && alpineArch="$(apk --print-arch)"       && case "${alpineArch##*-}" in         x86_64) ARCH='x64' OPENSSL_ARCH=linux-x86_64;;         aarch64) OPENSSL_ARCH=linux-aarch64;;         *) echo "unsupported architecture"; exit 1 ;;       esac     && export GNUPGHOME="$(mktemp -d)"     && set -ex     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do         { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||         { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done   && if [ "$ARCH" = "x64" ]; then     curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && ln -s /usr/local/bin/node /usr/local/bin/nodejs;   else     echo "Building from source"     && apk add --no-cache --virtual .build-deps-full         binutils-gold         g++         gcc         libgcc         linux-headers         make         python3         py-setuptools         rust         cargo     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xf "node-v$NODE_VERSION.tar.xz"     && cd "node-v$NODE_VERSION"     && ./configure     && make -j$(getconf _NPROCESSORS_ONLN) V=     && make install     && apk del .build-deps-full     && cd ..     && rm -Rf "node-v$NODE_VERSION"     && rm "node-v$NODE_VERSION.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt;   fi   && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;   && apk del .build-deps   && node --version   && npm --version   && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:24:06 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 17:24:06 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 17:24:06 GMT
CMD ["node"]
# Thu, 10 Dec 2026 19:29:16 GMT
ENV GOSU_VERSION=1.19
# Thu, 10 Dec 2026 19:29:16 GMT
RUN set -eux; 	apk add --no-cache --virtual .gosu-deps ca-certificates dpkg gnupg; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 19:29:16 GMT
RUN set -eux; 	deluser node; 	rm -rf /home/node; 	addgroup -g 1000 ghost; 	adduser -u 1000 -G ghost -h /home/ghost -s /bin/sh -H -D ghost # buildkit
# Thu, 10 Dec 2026 19:29:16 GMT
ENV GHOST_INSTALL=/home/ghost
# Thu, 10 Dec 2026 19:29:16 GMT
ENV GHOST_CONTENT=/home/ghost/content
# Thu, 10 Dec 2026 19:29:16 GMT
ENV GHOST_VERSION=6.83.0
# Thu, 10 Dec 2026 19:29:16 GMT
ENV GHOST_SOURCE=https://github.com/TryGhost/Ghost/archive/refs/tags/v6.83.0.tar.gz
# Thu, 10 Dec 2026 19:29:16 GMT
ENV GHOST_SOURCE_SHA256=d78480d9e7001d768515e18bf78633001984bd7fe8875c906c54792efd418738
# Thu, 10 Dec 2026 19:29:16 GMT
ENV GHOST_THEME_SOURCE_VERSION=1.7.7
# Thu, 10 Dec 2026 19:29:16 GMT
ENV GHOST_THEME_SOURCE=https://github.com/TryGhost/Source/archive/refs/tags/v1.7.7.tar.gz
# Thu, 10 Dec 2026 19:29:16 GMT
ENV GHOST_THEME_SOURCE_SHA256=cac7a6b0406a73bf62333d53a4955eed88f7ec9713abffd62a974435bd815056
# Thu, 10 Dec 2026 19:30:08 GMT
RUN set -eux; 	preBuild="$(find /root /tmp -mindepth 1 | sort)"; 	buildTmp="$(mktemp -d)"; 	mkdir "$buildTmp/home" "$buildTmp/tmp"; 	export HOME="$buildTmp/home" TMPDIR="$buildTmp/tmp" XDG_CACHE_HOME="$buildTmp/cache" XDG_DATA_HOME="$buildTmp/data" npm_config_cache="$buildTmp/npm"; 		npm install --global --prefix "$buildTmp/corepack" corepack@0.37.0; 	export PATH="$buildTmp/corepack/bin:$PATH"; 	corepack enable --install-directory "$buildTmp/corepack/bin"; 		src=/usr/src/ghost; 	mkdir -p "$src"; 	cd "$src"; 	wget -O ghost.tar.gz "$GHOST_SOURCE"; 	echo "$GHOST_SOURCE_SHA256  ghost.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file ghost.tar.gz --strip-components=1; 	rm ghost.tar.gz; 	[ "$(node -p 'require("./ghost/package.json").version')" = "$GHOST_VERSION" ]; 		themeDir='ghost/content/themes/source'; 	mkdir -p "$themeDir"; 	wget -O source.tar.gz "$GHOST_THEME_SOURCE"; 	echo "$GHOST_THEME_SOURCE_SHA256  source.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file source.tar.gz --strip-components=1 --directory "$themeDir"; 	rm source.tar.gz; 	[ "$(node -p 'require(process.argv[1]).version' "./$themeDir/package.json")" = "$GHOST_THEME_SOURCE_VERSION" ]; 		export pnpm_config_enable_global_virtual_store=false CI=true NX_NO_CLOUD=true NX_DAEMON=false NX_TUI=false HUSKY=0; 		pnpm install --frozen-lockfile --no-runtime; 		pnpm --filter-prod 'ghost^...' --recursive run build; 	pnpm --filter ghost run build:tsc; 	pnpm --filter ghost run build:assets; 	GHOST_BUILD_VERSION="$GHOST_VERSION" pnpm nx run @tryghost/admin:build; 	[ -f ghost/core/built/admin/index.html ]; 	[ -d ghost/core/built/embed-renderer ]; 		pnpm --filter ghost --config.inject-workspace-packages=true deploy --prod "$GHOST_INSTALL"; 		cd /; 	rm -rf "$src" "$buildTmp"; 		cd "$GHOST_INSTALL"; 	node scripts/prune.mts "$GHOST_INSTALL" --profile=image; 		ln -s config.production.json config.development.json; 		mv content content.orig; 	mkdir content; 	[ -f content.orig/themes/source/package.json ]; 		chown -R ghost:ghost "$GHOST_INSTALL"; 		unset HOME TMPDIR; 	newTmp="$(find /tmp -mindepth 1 -maxdepth 1 | grep -vxF "$preBuild" || :)"; 	[ -z "$newTmp" ] || rm -rf $newTmp; 	leftovers="$(find /root /tmp -mindepth 1 | grep -vxF "$preBuild" || :)"; 	if [ -n "$leftovers" ]; then echo >&2 "error: the build left files behind:"; echo >&2 "$leftovers"; exit 1; fi; 		node --version; 	gosu ghost node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Thu, 10 Dec 2026 19:30:08 GMT
ENV NODE_ENV=production
# Thu, 10 Dec 2026 19:30:08 GMT
COPY --chown=ghost:ghost config.production.json /home/ghost/ # buildkit
# Thu, 10 Dec 2026 19:30:08 GMT
RUN set -eux; 	chmod 1777 "$GHOST_CONTENT"; 	cd "$GHOST_INSTALL"; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_VERSION" ]; 	node -e 'JSON.parse(require("fs").readFileSync("config.production.json"))'; 	[ "$(readlink -f config.development.json)" = "$GHOST_INSTALL/config.production.json" ] # buildkit
# Thu, 10 Dec 2026 19:30:08 GMT
WORKDIR /home/ghost
# Thu, 10 Dec 2026 19:30:08 GMT
VOLUME [/home/ghost/content]
# Thu, 10 Dec 2026 19:30:08 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 19:30:08 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 19:30:08 GMT
EXPOSE map[2368/tcp:{}]
# Thu, 10 Dec 2026 19:30:08 GMT
CMD ["node" "index.js"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4eddd44c54e8b76eeb3b86777e06e40afe6eb8bfe97a9a3008615f6e12095dc`  
		Last Modified: Wed, 09 Dec 2026 17:24:21 GMT  
		Size: 59.2 MB (59191923 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6d7c0bf830a5a1438a63954d3bdb82545ab103108b5ed1a516010af703dcba1`  
		Last Modified: Wed, 09 Dec 2026 17:24:19 GMT  
		Size: 442.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d771e9bb25ca60e418ac6a0ff88ea9572c9e96ae812e3107df927f502b129e2`  
		Last Modified: Thu, 10 Dec 2026 19:30:26 GMT  
		Size: 901.0 KB (900998 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de39220eae42f60313ba5350c3fcd0f50f42c6b3264f69b354a248dda353accd`  
		Last Modified: Thu, 10 Dec 2026 19:30:26 GMT  
		Size: 934.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f051fa408b802af46c4709d724a984d9687e9f2ac9a64981ac9a07b6d651edf7`  
		Last Modified: Thu, 10 Dec 2026 19:30:28 GMT  
		Size: 56.5 MB (56481572 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c49db44ac7d34471f29094492850bf32e25d90016a4427d2b7ce72a3cfe8fd3`  
		Last Modified: Thu, 10 Dec 2026 19:30:26 GMT  
		Size: 377.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a29df8da9227d4af47b6aef236967661dd9aea4e2c982b6eb317abcb8bcb1dbe`  
		Last Modified: Thu, 10 Dec 2026 19:30:27 GMT  
		Size: 149.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4719e1668523e38abb6fa13403d71c486393a70f215d4eb29022fe62f5fd6ab`  
		Last Modified: Thu, 10 Dec 2026 19:30:28 GMT  
		Size: 1.8 KB (1826 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6.83.0-next-alpine3.24` - unknown; unknown

```console
$ docker pull ghost@sha256:99fa27eb352ad61ea95b436880e0d14eb6d2d35646220ba4cf918c614c9452fc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.6 MB (1580097 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bcaf25ebf8e666803ed44be3d30508fb41c125727c0ea2a2cb487f7cd16bb032`

```dockerfile
```

-	Layers:
	-	`sha256:4c430f691e1d30bbdfb6d5db1a52176502bbb6117625f9e12558460d8aca6259`  
		Last Modified: Thu, 10 Dec 2026 19:30:26 GMT  
		Size: 1.5 MB (1539943 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:eaf3e8f8d82892cfac5c3afa99d3fcf14473bebf0f14d263f850380a5aa853f2`  
		Last Modified: Thu, 10 Dec 2026 19:30:26 GMT  
		Size: 40.2 KB (40154 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:6.83.0-next-alpine3.24` - linux; arm64 variant v8

```console
$ docker pull ghost@sha256:a1bda2d8d403cd255b31fd8536cb2f7eefcc85ad40d0930bcbc9495549d98097
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **125.8 MB (125836704 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e488f814fa3d41cbf088ee0789c3fe5a3e86aacfa4c288db97eebe530c198990`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","index.js"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Wed, 09 Dec 2026 18:44:38 GMT
ENV NODE_VERSION=26.15.0
# Wed, 09 Dec 2026 18:44:38 GMT
RUN addgroup -g 1000 node     && adduser -u 1000 -G node -s /bin/sh -D node     && apk add --no-cache         libatomic         libstdc++     && apk add --no-cache --virtual .build-deps         gnupg         curl     && ARCH= OPENSSL_ARCH='linux*' && alpineArch="$(apk --print-arch)"       && case "${alpineArch##*-}" in         x86_64) ARCH='x64' OPENSSL_ARCH=linux-x86_64;;         aarch64) OPENSSL_ARCH=linux-aarch64;;         *) echo "unsupported architecture"; exit 1 ;;       esac     && export GNUPGHOME="$(mktemp -d)"     && set -ex     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do         { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||         { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done   && if [ "$ARCH" = "x64" ]; then     curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && ln -s /usr/local/bin/node /usr/local/bin/nodejs;   else     echo "Building from source"     && apk add --no-cache --virtual .build-deps-full         binutils-gold         g++         gcc         libgcc         linux-headers         make         python3         py-setuptools         rust         cargo     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xf "node-v$NODE_VERSION.tar.xz"     && cd "node-v$NODE_VERSION"     && ./configure     && make -j$(getconf _NPROCESSORS_ONLN) V=     && make install     && apk del .build-deps-full     && cd ..     && rm -Rf "node-v$NODE_VERSION"     && rm "node-v$NODE_VERSION.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt;   fi   && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;   && apk del .build-deps   && node --version   && npm --version   && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 18:44:38 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 18:44:38 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 18:44:38 GMT
CMD ["node"]
# Thu, 10 Dec 2026 20:18:24 GMT
ENV GOSU_VERSION=1.19
# Thu, 10 Dec 2026 20:18:24 GMT
RUN set -eux; 	apk add --no-cache --virtual .gosu-deps ca-certificates dpkg gnupg; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 20:18:24 GMT
RUN set -eux; 	deluser node; 	rm -rf /home/node; 	addgroup -g 1000 ghost; 	adduser -u 1000 -G ghost -h /home/ghost -s /bin/sh -H -D ghost # buildkit
# Thu, 10 Dec 2026 20:18:24 GMT
ENV GHOST_INSTALL=/home/ghost
# Thu, 10 Dec 2026 20:18:24 GMT
ENV GHOST_CONTENT=/home/ghost/content
# Thu, 10 Dec 2026 20:18:24 GMT
ENV GHOST_VERSION=6.83.0
# Thu, 10 Dec 2026 20:18:24 GMT
ENV GHOST_SOURCE=https://github.com/TryGhost/Ghost/archive/refs/tags/v6.83.0.tar.gz
# Thu, 10 Dec 2026 20:18:24 GMT
ENV GHOST_SOURCE_SHA256=d78480d9e7001d768515e18bf78633001984bd7fe8875c906c54792efd418738
# Thu, 10 Dec 2026 20:18:24 GMT
ENV GHOST_THEME_SOURCE_VERSION=1.7.7
# Thu, 10 Dec 2026 20:18:24 GMT
ENV GHOST_THEME_SOURCE=https://github.com/TryGhost/Source/archive/refs/tags/v1.7.7.tar.gz
# Thu, 10 Dec 2026 20:18:24 GMT
ENV GHOST_THEME_SOURCE_SHA256=cac7a6b0406a73bf62333d53a4955eed88f7ec9713abffd62a974435bd815056
# Thu, 10 Dec 2026 20:19:23 GMT
RUN set -eux; 	preBuild="$(find /root /tmp -mindepth 1 | sort)"; 	buildTmp="$(mktemp -d)"; 	mkdir "$buildTmp/home" "$buildTmp/tmp"; 	export HOME="$buildTmp/home" TMPDIR="$buildTmp/tmp" XDG_CACHE_HOME="$buildTmp/cache" XDG_DATA_HOME="$buildTmp/data" npm_config_cache="$buildTmp/npm"; 		npm install --global --prefix "$buildTmp/corepack" corepack@0.37.0; 	export PATH="$buildTmp/corepack/bin:$PATH"; 	corepack enable --install-directory "$buildTmp/corepack/bin"; 		src=/usr/src/ghost; 	mkdir -p "$src"; 	cd "$src"; 	wget -O ghost.tar.gz "$GHOST_SOURCE"; 	echo "$GHOST_SOURCE_SHA256  ghost.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file ghost.tar.gz --strip-components=1; 	rm ghost.tar.gz; 	[ "$(node -p 'require("./ghost/package.json").version')" = "$GHOST_VERSION" ]; 		themeDir='ghost/content/themes/source'; 	mkdir -p "$themeDir"; 	wget -O source.tar.gz "$GHOST_THEME_SOURCE"; 	echo "$GHOST_THEME_SOURCE_SHA256  source.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file source.tar.gz --strip-components=1 --directory "$themeDir"; 	rm source.tar.gz; 	[ "$(node -p 'require(process.argv[1]).version' "./$themeDir/package.json")" = "$GHOST_THEME_SOURCE_VERSION" ]; 		export pnpm_config_enable_global_virtual_store=false CI=true NX_NO_CLOUD=true NX_DAEMON=false NX_TUI=false HUSKY=0; 		pnpm install --frozen-lockfile --no-runtime; 		pnpm --filter-prod 'ghost^...' --recursive run build; 	pnpm --filter ghost run build:tsc; 	pnpm --filter ghost run build:assets; 	GHOST_BUILD_VERSION="$GHOST_VERSION" pnpm nx run @tryghost/admin:build; 	[ -f ghost/core/built/admin/index.html ]; 	[ -d ghost/core/built/embed-renderer ]; 		pnpm --filter ghost --config.inject-workspace-packages=true deploy --prod "$GHOST_INSTALL"; 		cd /; 	rm -rf "$src" "$buildTmp"; 		cd "$GHOST_INSTALL"; 	node scripts/prune.mts "$GHOST_INSTALL" --profile=image; 		ln -s config.production.json config.development.json; 		mv content content.orig; 	mkdir content; 	[ -f content.orig/themes/source/package.json ]; 		chown -R ghost:ghost "$GHOST_INSTALL"; 		unset HOME TMPDIR; 	newTmp="$(find /tmp -mindepth 1 -maxdepth 1 | grep -vxF "$preBuild" || :)"; 	[ -z "$newTmp" ] || rm -rf $newTmp; 	leftovers="$(find /root /tmp -mindepth 1 | grep -vxF "$preBuild" || :)"; 	if [ -n "$leftovers" ]; then echo >&2 "error: the build left files behind:"; echo >&2 "$leftovers"; exit 1; fi; 		node --version; 	gosu ghost node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Thu, 10 Dec 2026 20:19:23 GMT
ENV NODE_ENV=production
# Thu, 10 Dec 2026 20:19:24 GMT
COPY --chown=ghost:ghost config.production.json /home/ghost/ # buildkit
# Thu, 10 Dec 2026 20:19:24 GMT
RUN set -eux; 	chmod 1777 "$GHOST_CONTENT"; 	cd "$GHOST_INSTALL"; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_VERSION" ]; 	node -e 'JSON.parse(require("fs").readFileSync("config.production.json"))'; 	[ "$(readlink -f config.development.json)" = "$GHOST_INSTALL/config.production.json" ] # buildkit
# Thu, 10 Dec 2026 20:19:24 GMT
WORKDIR /home/ghost
# Thu, 10 Dec 2026 20:19:24 GMT
VOLUME [/home/ghost/content]
# Thu, 10 Dec 2026 20:19:24 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 20:19:24 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 20:19:24 GMT
EXPOSE map[2368/tcp:{}]
# Thu, 10 Dec 2026 20:19:24 GMT
CMD ["node" "index.js"]
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d3dc208ba784127c1569d245df1d3fb3d38dc9176b3b9ee7b20083a50438364`  
		Last Modified: Wed, 09 Dec 2026 18:44:57 GMT  
		Size: 63.8 MB (63836640 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff88c14cc433b5594d7e27ac4a744c04a759fc63cf24ce98d32cdab996c02e7b`  
		Last Modified: Wed, 09 Dec 2026 18:44:54 GMT  
		Size: 445.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c116d6912d46f935d4912a827b359a45c2c823ba32b15a4543a53ea5a399727e`  
		Last Modified: Thu, 10 Dec 2026 20:19:46 GMT  
		Size: 853.8 KB (853758 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c3b090c419e9a99ce916ab21e29d6038dc9e4af81663f0097eea658c2cfe9433`  
		Last Modified: Thu, 10 Dec 2026 20:19:46 GMT  
		Size: 935.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5b48d379acd8ce6a7c144a1839cea99df62d7da0ce162b7809b947e6dc17632`  
		Last Modified: Thu, 10 Dec 2026 20:19:48 GMT  
		Size: 57.0 MB (56951945 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:853c3f6c31a2cdfcc0092a9ec0ef3afbbad71139d0130ed1f413bfe68b39d387`  
		Last Modified: Thu, 10 Dec 2026 20:19:46 GMT  
		Size: 378.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:50f1e6f9acef9902f6647674310859918ed4ba1b2789f6ab8227e8afd571efea`  
		Last Modified: Thu, 10 Dec 2026 20:19:48 GMT  
		Size: 148.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ae4932100702ffb57be7a30838d9d68ce53ad7f72980760115bb7aaeaa965a04`  
		Last Modified: Thu, 10 Dec 2026 20:19:48 GMT  
		Size: 1.8 KB (1828 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6.83.0-next-alpine3.24` - unknown; unknown

```console
$ docker pull ghost@sha256:0b90ef05c8fa91f1fcac6c90cda6e72cc5dab4ee36474ee5db147e9e1d70bc25
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.6 MB (1579778 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fd4bd2fb1eef6d15a167baf8aae231331bcd59f91728479ea71b66562b7ac756`

```dockerfile
```

-	Layers:
	-	`sha256:f94c43b416a358a7b73616c942de26846a6ff5bd58dd49ded82aa947d3ecd59a`  
		Last Modified: Thu, 10 Dec 2026 20:19:46 GMT  
		Size: 1.5 MB (1539427 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:104ee735375f24c14db001d05c6a64249deb92b9cab16f103d2c6cec42931185`  
		Last Modified: Thu, 10 Dec 2026 20:19:46 GMT  
		Size: 40.4 KB (40351 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:6.83.0-next-trixie`

```console
$ docker pull ghost@sha256:f0ae7d6f2898fcfa8db882b7f3ac5a2bf40e1744d00d158f790995fdcd32384d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ghost:6.83.0-next-trixie` - linux; amd64

```console
$ docker pull ghost@sha256:6a4f5f8e86282ad7004c34e1d7cb4054df89db01a12b40e5b2048ac1d76ca2a2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **148.5 MB (148480464 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c7aef83a32da4f99a3c7ababffb1ee607421535560967cf3d90e86474d369b70`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Wed, 09 Dec 2026 17:24:22 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Wed, 09 Dec 2026 17:24:44 GMT
ENV NODE_VERSION=26.15.0
# Wed, 09 Dec 2026 17:24:44 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       s390x) ARCH='s390x' OPENSSL_ARCH='linux*-s390x';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:24:44 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 17:24:44 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 17:24:44 GMT
CMD ["node"]
# Thu, 10 Dec 2026 19:29:18 GMT
ENV GOSU_VERSION=1.19
# Thu, 10 Dec 2026 19:29:18 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-mark manual ca-certificates > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 19:29:18 GMT
RUN set -eux; 	deluser node; 	rm -rf /home/node; 	groupadd --gid 1000 ghost; 	useradd --uid 1000 --gid 1000 --home-dir /home/ghost --no-create-home --shell /bin/bash ghost # buildkit
# Thu, 10 Dec 2026 19:29:18 GMT
ENV GHOST_INSTALL=/home/ghost
# Thu, 10 Dec 2026 19:29:18 GMT
ENV GHOST_CONTENT=/home/ghost/content
# Thu, 10 Dec 2026 19:29:18 GMT
ENV GHOST_VERSION=6.83.0
# Thu, 10 Dec 2026 19:29:18 GMT
ENV GHOST_SOURCE=https://github.com/TryGhost/Ghost/archive/refs/tags/v6.83.0.tar.gz
# Thu, 10 Dec 2026 19:29:18 GMT
ENV GHOST_SOURCE_SHA256=d78480d9e7001d768515e18bf78633001984bd7fe8875c906c54792efd418738
# Thu, 10 Dec 2026 19:29:18 GMT
ENV GHOST_THEME_SOURCE_VERSION=1.7.7
# Thu, 10 Dec 2026 19:29:18 GMT
ENV GHOST_THEME_SOURCE=https://github.com/TryGhost/Source/archive/refs/tags/v1.7.7.tar.gz
# Thu, 10 Dec 2026 19:29:18 GMT
ENV GHOST_THEME_SOURCE_SHA256=cac7a6b0406a73bf62333d53a4955eed88f7ec9713abffd62a974435bd815056
# Thu, 10 Dec 2026 19:30:20 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates wget; 		preBuild="$(find /root /tmp -mindepth 1 | sort)"; 	buildTmp="$(mktemp -d)"; 	mkdir "$buildTmp/home" "$buildTmp/tmp"; 	export HOME="$buildTmp/home" TMPDIR="$buildTmp/tmp" XDG_CACHE_HOME="$buildTmp/cache" XDG_DATA_HOME="$buildTmp/data" npm_config_cache="$buildTmp/npm"; 		npm install --global --prefix "$buildTmp/corepack" corepack@0.37.0; 	export PATH="$buildTmp/corepack/bin:$PATH"; 	corepack enable --install-directory "$buildTmp/corepack/bin"; 		src=/usr/src/ghost; 	mkdir -p "$src"; 	cd "$src"; 	wget -O ghost.tar.gz "$GHOST_SOURCE"; 	echo "$GHOST_SOURCE_SHA256  ghost.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file ghost.tar.gz --strip-components=1; 	rm ghost.tar.gz; 	[ "$(node -p 'require("./ghost/package.json").version')" = "$GHOST_VERSION" ]; 		themeDir='ghost/content/themes/source'; 	mkdir -p "$themeDir"; 	wget -O source.tar.gz "$GHOST_THEME_SOURCE"; 	echo "$GHOST_THEME_SOURCE_SHA256  source.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file source.tar.gz --strip-components=1 --directory "$themeDir"; 	rm source.tar.gz; 	[ "$(node -p 'require(process.argv[1]).version' "./$themeDir/package.json")" = "$GHOST_THEME_SOURCE_VERSION" ]; 		export pnpm_config_enable_global_virtual_store=false CI=true NX_NO_CLOUD=true NX_DAEMON=false NX_TUI=false HUSKY=0; 		pnpm install --frozen-lockfile --no-runtime; 		pnpm --filter-prod 'ghost^...' --recursive run build; 	pnpm --filter ghost run build:tsc; 	pnpm --filter ghost run build:assets; 	GHOST_BUILD_VERSION="$GHOST_VERSION" pnpm nx run @tryghost/admin:build; 	[ -f ghost/core/built/admin/index.html ]; 	[ -d ghost/core/built/embed-renderer ]; 		pnpm --filter ghost --config.inject-workspace-packages=true deploy --prod "$GHOST_INSTALL"; 		cd /; 	rm -rf "$src" "$buildTmp"; 		cd "$GHOST_INSTALL"; 	node scripts/prune.mts "$GHOST_INSTALL" --profile=image; 		ln -s config.production.json config.development.json; 		mv content content.orig; 	mkdir content; 	[ -f content.orig/themes/source/package.json ]; 		chown -R ghost:ghost "$GHOST_INSTALL"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		unset HOME TMPDIR; 	newTmp="$(find /tmp -mindepth 1 -maxdepth 1 | grep -vxF "$preBuild" || :)"; 	[ -z "$newTmp" ] || rm -rf $newTmp; 	leftovers="$(find /root /tmp -mindepth 1 | grep -vxF "$preBuild" || :)"; 	if [ -n "$leftovers" ]; then echo >&2 "error: the build left files behind:"; echo >&2 "$leftovers"; exit 1; fi; 		node --version; 	gosu ghost node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Thu, 10 Dec 2026 19:30:20 GMT
ENV NODE_ENV=production
# Thu, 10 Dec 2026 19:30:20 GMT
COPY --chown=ghost:ghost config.production.json /home/ghost/ # buildkit
# Thu, 10 Dec 2026 19:30:20 GMT
RUN set -eux; 	chmod 1777 "$GHOST_CONTENT"; 	cd "$GHOST_INSTALL"; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_VERSION" ]; 	node -e 'JSON.parse(require("fs").readFileSync("config.production.json"))'; 	[ "$(readlink -f config.development.json)" = "$GHOST_INSTALL/config.production.json" ] # buildkit
# Thu, 10 Dec 2026 19:30:20 GMT
WORKDIR /home/ghost
# Thu, 10 Dec 2026 19:30:20 GMT
VOLUME [/home/ghost/content]
# Thu, 10 Dec 2026 19:30:20 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 19:30:20 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 19:30:20 GMT
EXPOSE map[2368/tcp:{}]
# Thu, 10 Dec 2026 19:30:20 GMT
CMD ["node" "index.js"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6f7f5bb49fcfebe8508ca4d64985af88ee0a00a900231b56f20ab2884e38acd1`  
		Last Modified: Wed, 09 Dec 2026 17:24:59 GMT  
		Size: 3.3 KB (3308 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ee02a3b7c47c7722a7c9776c95f4d6bfe10d6da3a202709cf9b4d2bf9b4297f`  
		Last Modified: Wed, 09 Dec 2026 17:25:02 GMT  
		Size: 60.0 MB (59956244 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d164993d51b2b1a1190534ab2b501cdc94f208c0d1915fbc7ab35fcfcbf26b32`  
		Last Modified: Wed, 09 Dec 2026 17:24:59 GMT  
		Size: 443.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a39fabdde5a61973563777c05e1c50db8c5fc64411c751871d4efde207a1972a`  
		Last Modified: Thu, 10 Dec 2026 19:30:41 GMT  
		Size: 2.1 MB (2075443 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f795b9bfdb7aa80dd11359acb1784b4d8995ae5f1429dbc1959f9e38b4ae8ca5`  
		Last Modified: Thu, 10 Dec 2026 19:30:41 GMT  
		Size: 1.2 KB (1243 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ccf43de707f3a34d51af3c54617313325151e2e7ae44ef584b5cbfbd024830ec`  
		Last Modified: Thu, 10 Dec 2026 19:30:42 GMT  
		Size: 56.6 MB (56599215 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:21c848cf6be425456e3b18db783b08fde1c277d57355e44929987fbdcb75ec1c`  
		Last Modified: Thu, 10 Dec 2026 19:30:41 GMT  
		Size: 378.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:874daff06d032d10fcf9f3fe6413869a209f81d1a4837bd85b1334c02d001108`  
		Last Modified: Thu, 10 Dec 2026 19:30:42 GMT  
		Size: 148.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55de00855af68d636b1db4ed028d7ee6375aab41f72bafd8c59e558ccd3e25bd`  
		Last Modified: Thu, 10 Dec 2026 19:30:42 GMT  
		Size: 1.8 KB (1828 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6.83.0-next-trixie` - unknown; unknown

```console
$ docker pull ghost@sha256:a8ea319fc8efa8cefadb3f962ae63c4478359170124be06e225216b7810c3432
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.6 MB (3606652 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3eeea1e27d3d3a54768fa422689fc39586f8487e2ba9f178baa4316d8930fd6b`

```dockerfile
```

-	Layers:
	-	`sha256:758e8853635bb62c89d7921587329bb45c16b555590962333d8176bda6751d3b`  
		Last Modified: Thu, 10 Dec 2026 19:30:41 GMT  
		Size: 3.6 MB (3562651 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6782547b7db27a61fffbbe53ecbf1c5de0a23e7aa2538bdd642a76e58861af6f`  
		Last Modified: Thu, 10 Dec 2026 19:30:41 GMT  
		Size: 44.0 KB (44001 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:6.83.0-next-trixie` - linux; arm64 variant v8

```console
$ docker pull ghost@sha256:d720e976dd0ddbeba33063627018a52b7c8729924cc0f378a0c085b1c3fbb6a0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **148.9 MB (148905080 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ac4e78859c01c88589fe1fdaab6fed5b2ba0e54768842cec697beb0780a9b9de`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Wed, 09 Dec 2026 17:23:29 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Wed, 09 Dec 2026 17:23:52 GMT
ENV NODE_VERSION=26.15.0
# Wed, 09 Dec 2026 17:23:52 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       s390x) ARCH='s390x' OPENSSL_ARCH='linux*-s390x';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:23:52 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 17:23:52 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 17:23:52 GMT
CMD ["node"]
# Thu, 10 Dec 2026 20:18:29 GMT
ENV GOSU_VERSION=1.19
# Thu, 10 Dec 2026 20:18:29 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-mark manual ca-certificates > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 20:18:29 GMT
RUN set -eux; 	deluser node; 	rm -rf /home/node; 	groupadd --gid 1000 ghost; 	useradd --uid 1000 --gid 1000 --home-dir /home/ghost --no-create-home --shell /bin/bash ghost # buildkit
# Thu, 10 Dec 2026 20:18:29 GMT
ENV GHOST_INSTALL=/home/ghost
# Thu, 10 Dec 2026 20:18:29 GMT
ENV GHOST_CONTENT=/home/ghost/content
# Thu, 10 Dec 2026 20:18:29 GMT
ENV GHOST_VERSION=6.83.0
# Thu, 10 Dec 2026 20:18:29 GMT
ENV GHOST_SOURCE=https://github.com/TryGhost/Ghost/archive/refs/tags/v6.83.0.tar.gz
# Thu, 10 Dec 2026 20:18:29 GMT
ENV GHOST_SOURCE_SHA256=d78480d9e7001d768515e18bf78633001984bd7fe8875c906c54792efd418738
# Thu, 10 Dec 2026 20:18:29 GMT
ENV GHOST_THEME_SOURCE_VERSION=1.7.7
# Thu, 10 Dec 2026 20:18:29 GMT
ENV GHOST_THEME_SOURCE=https://github.com/TryGhost/Source/archive/refs/tags/v1.7.7.tar.gz
# Thu, 10 Dec 2026 20:18:29 GMT
ENV GHOST_THEME_SOURCE_SHA256=cac7a6b0406a73bf62333d53a4955eed88f7ec9713abffd62a974435bd815056
# Thu, 10 Dec 2026 20:19:33 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates wget; 		preBuild="$(find /root /tmp -mindepth 1 | sort)"; 	buildTmp="$(mktemp -d)"; 	mkdir "$buildTmp/home" "$buildTmp/tmp"; 	export HOME="$buildTmp/home" TMPDIR="$buildTmp/tmp" XDG_CACHE_HOME="$buildTmp/cache" XDG_DATA_HOME="$buildTmp/data" npm_config_cache="$buildTmp/npm"; 		npm install --global --prefix "$buildTmp/corepack" corepack@0.37.0; 	export PATH="$buildTmp/corepack/bin:$PATH"; 	corepack enable --install-directory "$buildTmp/corepack/bin"; 		src=/usr/src/ghost; 	mkdir -p "$src"; 	cd "$src"; 	wget -O ghost.tar.gz "$GHOST_SOURCE"; 	echo "$GHOST_SOURCE_SHA256  ghost.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file ghost.tar.gz --strip-components=1; 	rm ghost.tar.gz; 	[ "$(node -p 'require("./ghost/package.json").version')" = "$GHOST_VERSION" ]; 		themeDir='ghost/content/themes/source'; 	mkdir -p "$themeDir"; 	wget -O source.tar.gz "$GHOST_THEME_SOURCE"; 	echo "$GHOST_THEME_SOURCE_SHA256  source.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file source.tar.gz --strip-components=1 --directory "$themeDir"; 	rm source.tar.gz; 	[ "$(node -p 'require(process.argv[1]).version' "./$themeDir/package.json")" = "$GHOST_THEME_SOURCE_VERSION" ]; 		export pnpm_config_enable_global_virtual_store=false CI=true NX_NO_CLOUD=true NX_DAEMON=false NX_TUI=false HUSKY=0; 		pnpm install --frozen-lockfile --no-runtime; 		pnpm --filter-prod 'ghost^...' --recursive run build; 	pnpm --filter ghost run build:tsc; 	pnpm --filter ghost run build:assets; 	GHOST_BUILD_VERSION="$GHOST_VERSION" pnpm nx run @tryghost/admin:build; 	[ -f ghost/core/built/admin/index.html ]; 	[ -d ghost/core/built/embed-renderer ]; 		pnpm --filter ghost --config.inject-workspace-packages=true deploy --prod "$GHOST_INSTALL"; 		cd /; 	rm -rf "$src" "$buildTmp"; 		cd "$GHOST_INSTALL"; 	node scripts/prune.mts "$GHOST_INSTALL" --profile=image; 		ln -s config.production.json config.development.json; 		mv content content.orig; 	mkdir content; 	[ -f content.orig/themes/source/package.json ]; 		chown -R ghost:ghost "$GHOST_INSTALL"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		unset HOME TMPDIR; 	newTmp="$(find /tmp -mindepth 1 -maxdepth 1 | grep -vxF "$preBuild" || :)"; 	[ -z "$newTmp" ] || rm -rf $newTmp; 	leftovers="$(find /root /tmp -mindepth 1 | grep -vxF "$preBuild" || :)"; 	if [ -n "$leftovers" ]; then echo >&2 "error: the build left files behind:"; echo >&2 "$leftovers"; exit 1; fi; 		node --version; 	gosu ghost node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Thu, 10 Dec 2026 20:19:33 GMT
ENV NODE_ENV=production
# Thu, 10 Dec 2026 20:19:33 GMT
COPY --chown=ghost:ghost config.production.json /home/ghost/ # buildkit
# Thu, 10 Dec 2026 20:19:33 GMT
RUN set -eux; 	chmod 1777 "$GHOST_CONTENT"; 	cd "$GHOST_INSTALL"; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_VERSION" ]; 	node -e 'JSON.parse(require("fs").readFileSync("config.production.json"))'; 	[ "$(readlink -f config.development.json)" = "$GHOST_INSTALL/config.production.json" ] # buildkit
# Thu, 10 Dec 2026 20:19:33 GMT
WORKDIR /home/ghost
# Thu, 10 Dec 2026 20:19:33 GMT
VOLUME [/home/ghost/content]
# Thu, 10 Dec 2026 20:19:33 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 20:19:33 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 20:19:33 GMT
EXPOSE map[2368/tcp:{}]
# Thu, 10 Dec 2026 20:19:33 GMT
CMD ["node" "index.js"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:428cea4ca6d1d895f3c950d70fc5f20ca1b2be9e5371cd363d2c88c206898740`  
		Last Modified: Wed, 09 Dec 2026 17:24:08 GMT  
		Size: 3.3 KB (3313 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a4f8f92a169592b4c21a3544f3bd0195be4414717abe09953fac5a3777636e9`  
		Last Modified: Wed, 09 Dec 2026 17:24:10 GMT  
		Size: 59.8 MB (59824380 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:01d87699a5baa01ed2059cd3b365e19cef7088139445c7c63ee15173308d7181`  
		Last Modified: Wed, 09 Dec 2026 17:24:08 GMT  
		Size: 446.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84a7627e016c1c120340abd1fd677752b84623b8ac955ac0309718dfc7af88ce`  
		Last Modified: Thu, 10 Dec 2026 20:19:59 GMT  
		Size: 2.0 MB (2010588 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7dcee769c45d06cbb99e98c45cd8efd8b2be491750916597a02b99657142c8e5`  
		Last Modified: Thu, 10 Dec 2026 20:19:59 GMT  
		Size: 1.2 KB (1243 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0778fdc1ab781fa0ea92557d79421b1a3db8d0e13edef98ae8b08ff7cba7c0b2`  
		Last Modified: Thu, 10 Dec 2026 20:20:01 GMT  
		Size: 56.9 MB (56864688 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:00c74e3f4ce78ac58ffeee17692213ab559268606522b3dcd619740d37448665`  
		Last Modified: Thu, 10 Dec 2026 20:19:59 GMT  
		Size: 378.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc6b99e8a1fe711990d2613df70b8513670c4921b90d26afa3d02de95395ca68`  
		Last Modified: Thu, 10 Dec 2026 20:20:00 GMT  
		Size: 147.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24113e048dc2cafe6ceca99579a876b032b9fbe5b3fadbf5e0ed09c7a5403d81`  
		Last Modified: Thu, 10 Dec 2026 20:20:00 GMT  
		Size: 1.8 KB (1831 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6.83.0-next-trixie` - unknown; unknown

```console
$ docker pull ghost@sha256:e3466ccbe468b953390b598fe9f05f55bbb448cc9fd8165f3842837a117a2c3d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.6 MB (3607178 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2c5e3f79bc6de842db876e85f452c2614608c211ee3881690bfc748428ab4e3d`

```dockerfile
```

-	Layers:
	-	`sha256:d1633163145072fca2b88dd62a06611b17c25993f7ada34d340a86de2d05e0a3`  
		Last Modified: Thu, 10 Dec 2026 20:19:59 GMT  
		Size: 3.6 MB (3562980 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8e6e0837ea2f404070513d5549e25072689760e06227f786f6d8ca08f3877835`  
		Last Modified: Thu, 10 Dec 2026 20:19:59 GMT  
		Size: 44.2 KB (44198 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:alpine`

```console
$ docker pull ghost@sha256:0d2903584d629ddf5bad6e78557ecdceff5a3ecacefba01844ee858f152a920e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ghost:alpine` - linux; amd64

```console
$ docker pull ghost@sha256:c2c258ae4be3a5dd238d9080927a00b9b05102062d8556dde19beb3b60583f08
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **194.8 MB (194818211 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:129934b7975e17d18a7a0b846bb16d61ba276bfa35069f821170fe95f37ef2c4`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Wed, 09 Dec 2026 17:25:03 GMT
ENV NODE_VERSION=22.24.0
# Wed, 09 Dec 2026 17:25:03 GMT
RUN addgroup -g 1000 node     && adduser -u 1000 -G node -s /bin/sh -D node     && apk add --no-cache         libatomic         libstdc++     && apk add --no-cache --virtual .build-deps         gnupg         curl     && ARCH= OPENSSL_ARCH='linux*' && alpineArch="$(apk --print-arch)"       && case "${alpineArch##*-}" in         x86_64) ARCH='x64' OPENSSL_ARCH=linux-x86_64;;         aarch64) OPENSSL_ARCH=linux-aarch64;;         arm*) OPENSSL_ARCH=linux-armv4;;         s390x) OPENSSL_ARCH=linux-s390x;;         *) echo "unsupported architecture"; exit 1 ;;       esac     && export GNUPGHOME="$(mktemp -d)"     && set -ex     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do         { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||         { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done   && if [ "$ARCH" = "x64" ]; then     curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && ln -s /usr/local/bin/node /usr/local/bin/nodejs;   else     echo "Building from source"     && apk add --no-cache --virtual .build-deps-full         binutils-gold         g++         gcc         libgcc         linux-headers         make         python3         py-setuptools     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xf "node-v$NODE_VERSION.tar.xz"     && cd "node-v$NODE_VERSION"     && ./configure     && make -j$(getconf _NPROCESSORS_ONLN) V=     && make install     && apk del .build-deps-full     && cd ..     && rm -Rf "node-v$NODE_VERSION"     && rm "node-v$NODE_VERSION.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt;   fi   && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;   && apk del .build-deps   && node --version   && npm --version   && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:25:03 GMT
ENV YARN_VERSION=1.22.22
# Wed, 09 Dec 2026 17:25:06 GMT
RUN apk add --no-cache --virtual .build-deps-yarn curl gnupg tar   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apk del .build-deps-yarn   && yarn --version   && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:25:06 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 17:25:06 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 17:25:06 GMT
CMD ["node"]
# Thu, 10 Dec 2026 19:29:03 GMT
RUN apk add --no-cache 		bash # buildkit
# Thu, 10 Dec 2026 19:29:06 GMT
ENV GOSU_VERSION=1.19
# Thu, 10 Dec 2026 19:29:06 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 19:29:06 GMT
ENV NODE_ENV=production
# Thu, 10 Dec 2026 19:29:06 GMT
ENV GHOST_CLI_VERSION=1.35.1
# Thu, 10 Dec 2026 19:29:06 GMT
ENV GHOST_CLI_SHA=018b09f41429cdc37ba1abbe2f70081ed6053c99
# Thu, 10 Dec 2026 19:29:06 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Thu, 10 Dec 2026 19:29:10 GMT
RUN set -eux; 		apk add --no-cache --virtual .ghost-cli-deps git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apk del --no-network .ghost-cli-deps; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Thu, 10 Dec 2026 19:29:10 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Thu, 10 Dec 2026 19:29:10 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Thu, 10 Dec 2026 19:29:10 GMT
ENV GHOST_VERSION=6.83.0
# Thu, 10 Dec 2026 19:29:24 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		apk add --no-cache --virtual .build-deps-ghost g++ linux-headers make python3 py3-setuptools; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apk del --no-network .build-deps-ghost; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Thu, 10 Dec 2026 19:29:24 GMT
WORKDIR /var/lib/ghost
# Thu, 10 Dec 2026 19:29:24 GMT
VOLUME [/var/lib/ghost/content]
# Thu, 10 Dec 2026 19:29:24 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 19:29:24 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 19:29:24 GMT
EXPOSE map[2368/tcp:{}]
# Thu, 10 Dec 2026 19:29:24 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c299b0bb26d527a3da680c9ff8d64699bdcfb00619377a368bb8c01f53d3b4e0`  
		Last Modified: Wed, 09 Dec 2026 17:25:21 GMT  
		Size: 56.4 MB (56403204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:40229a0f4d8fa4e237f05fd5ee73ed2729a2f482512196ce61b599f899a3007f`  
		Last Modified: Wed, 09 Dec 2026 17:25:20 GMT  
		Size: 1.3 MB (1262436 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:02b1451cc68539df1e51221074e5743d7596c0769acbb9b077b845035c261e92`  
		Last Modified: Wed, 09 Dec 2026 17:25:20 GMT  
		Size: 442.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0aa1aa3faa75bbd340f98e3a0787095e22b3192c10b2862d243e355f8ea83d7d`  
		Last Modified: Thu, 10 Dec 2026 19:29:57 GMT  
		Size: 823.4 KB (823447 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:384a95db7cad4864258aae4222c6fe38b4a90d4c45a7be892d5dea7d4cb82a5c`  
		Last Modified: Thu, 10 Dec 2026 19:29:57 GMT  
		Size: 904.1 KB (904103 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:223174954cc0d21be71e40c303803752e6ecf491814ce479521199ab279b22a3`  
		Last Modified: Thu, 10 Dec 2026 19:29:57 GMT  
		Size: 10.4 MB (10358591 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64a7a05e7fa6db4b96bb5c023088c923210f0c1d8f9e7efba3ca9e0cd051cdf7`  
		Last Modified: Thu, 10 Dec 2026 19:30:00 GMT  
		Size: 121.2 MB (121211743 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b140ae954e2a4840c641a2674b387fd7e82ca23916e4ac819fd085a0101e951b`  
		Last Modified: Thu, 10 Dec 2026 19:29:58 GMT  
		Size: 540.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:alpine` - unknown; unknown

```console
$ docker pull ghost@sha256:ddae8f928494815bfbbc63ec0c8c73beab0eaf4401f37f809eceaba697b0b9bd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2060801 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6b3737bfa9beb28d24db0306ded791d695b4ffbe53e32c5fd7dd5e924f4b3fb7`

```dockerfile
```

-	Layers:
	-	`sha256:25ff92549a0655ca13a55d63f40f3a77a60c76cdcae6262153d5ed6dc4a7cf22`  
		Last Modified: Thu, 10 Dec 2026 19:29:57 GMT  
		Size: 2.0 MB (2026888 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e006a48eb603a00bf2c4fbe53bcaeab9be8741144dd9f0b0f35844d47de9d5a2`  
		Last Modified: Thu, 10 Dec 2026 19:29:57 GMT  
		Size: 33.9 KB (33913 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:alpine` - linux; arm64 variant v8

```console
$ docker pull ghost@sha256:440e1373e304912cfc2bfa17201f2c1844eb6433ac6cc362f6f87cb43da03f60
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **194.9 MB (194916824 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:665679c1fed1346c89ab14c8cc05d24585dad3a30edaf0691b0491c6175450db`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Wed, 09 Dec 2026 21:21:44 GMT
ENV NODE_VERSION=22.24.0
# Wed, 09 Dec 2026 21:21:44 GMT
RUN addgroup -g 1000 node     && adduser -u 1000 -G node -s /bin/sh -D node     && apk add --no-cache         libatomic         libstdc++     && apk add --no-cache --virtual .build-deps         gnupg         curl     && ARCH= OPENSSL_ARCH='linux*' && alpineArch="$(apk --print-arch)"       && case "${alpineArch##*-}" in         x86_64) ARCH='x64' OPENSSL_ARCH=linux-x86_64;;         aarch64) OPENSSL_ARCH=linux-aarch64;;         arm*) OPENSSL_ARCH=linux-armv4;;         s390x) OPENSSL_ARCH=linux-s390x;;         *) echo "unsupported architecture"; exit 1 ;;       esac     && export GNUPGHOME="$(mktemp -d)"     && set -ex     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do         { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||         { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done   && if [ "$ARCH" = "x64" ]; then     curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && ln -s /usr/local/bin/node /usr/local/bin/nodejs;   else     echo "Building from source"     && apk add --no-cache --virtual .build-deps-full         binutils-gold         g++         gcc         libgcc         linux-headers         make         python3         py-setuptools     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xf "node-v$NODE_VERSION.tar.xz"     && cd "node-v$NODE_VERSION"     && ./configure     && make -j$(getconf _NPROCESSORS_ONLN) V=     && make install     && apk del .build-deps-full     && cd ..     && rm -Rf "node-v$NODE_VERSION"     && rm "node-v$NODE_VERSION.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt;   fi   && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;   && apk del .build-deps   && node --version   && npm --version   && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 21:21:44 GMT
ENV YARN_VERSION=1.22.22
# Wed, 09 Dec 2026 21:21:48 GMT
RUN apk add --no-cache --virtual .build-deps-yarn curl gnupg tar   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apk del .build-deps-yarn   && yarn --version   && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 21:21:48 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 21:21:48 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 21:21:48 GMT
CMD ["node"]
# Thu, 10 Dec 2026 20:22:31 GMT
RUN apk add --no-cache 		bash # buildkit
# Thu, 10 Dec 2026 20:22:34 GMT
ENV GOSU_VERSION=1.19
# Thu, 10 Dec 2026 20:22:34 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 20:22:34 GMT
ENV NODE_ENV=production
# Thu, 10 Dec 2026 20:22:34 GMT
ENV GHOST_CLI_VERSION=1.35.1
# Thu, 10 Dec 2026 20:22:34 GMT
ENV GHOST_CLI_SHA=018b09f41429cdc37ba1abbe2f70081ed6053c99
# Thu, 10 Dec 2026 20:22:34 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Thu, 10 Dec 2026 20:22:39 GMT
RUN set -eux; 		apk add --no-cache --virtual .ghost-cli-deps git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apk del --no-network .ghost-cli-deps; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Thu, 10 Dec 2026 20:22:39 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Thu, 10 Dec 2026 20:22:39 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Thu, 10 Dec 2026 20:22:39 GMT
ENV GHOST_VERSION=6.83.0
# Thu, 10 Dec 2026 20:22:55 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		apk add --no-cache --virtual .build-deps-ghost g++ linux-headers make python3 py3-setuptools; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apk del --no-network .build-deps-ghost; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Thu, 10 Dec 2026 20:22:56 GMT
WORKDIR /var/lib/ghost
# Thu, 10 Dec 2026 20:22:56 GMT
VOLUME [/var/lib/ghost/content]
# Thu, 10 Dec 2026 20:22:56 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 20:22:56 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 20:22:56 GMT
EXPOSE map[2368/tcp:{}]
# Thu, 10 Dec 2026 20:22:56 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:acbdfc15d4be08f1678f8f3d4a86694dd96c4cc18647ccc0fa531cb94298c89a`  
		Last Modified: Wed, 09 Dec 2026 21:22:05 GMT  
		Size: 55.7 MB (55713077 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98637400e9061ecee530a4a30bfc94d165cf12fab0f3f298f073c0d1b4545e50`  
		Last Modified: Wed, 09 Dec 2026 21:22:04 GMT  
		Size: 1.3 MB (1262934 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62d24227c86c27d43434214a6015fa406c1d0413d5628bfb7d21d3252ee49824`  
		Last Modified: Wed, 09 Dec 2026 21:22:04 GMT  
		Size: 443.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e6a59485b9973d7f463eb16f2e23b72af242beb30894ca2005fef885d90ad20`  
		Last Modified: Thu, 10 Dec 2026 20:23:36 GMT  
		Size: 892.0 KB (891993 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2aa8b98c2fcd6ba1787a29ced60281da2cac1768b22ce26a0ba3b03876ac3777`  
		Last Modified: Thu, 10 Dec 2026 20:23:36 GMT  
		Size: 857.7 KB (857731 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:86516717f65cee03f0a0d8974c9e3c31aca6ac4f4371c4bd99982e4556f6bd2d`  
		Last Modified: Thu, 10 Dec 2026 20:23:36 GMT  
		Size: 10.4 MB (10359334 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e35d7d9de712ed5fb5479b2e000c7290deed66e7666a11091d7acfa064b0423`  
		Last Modified: Thu, 10 Dec 2026 20:23:39 GMT  
		Size: 121.6 MB (121640144 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64c74166e3502ded68da8b389c2ed545c431882ace7b8cae7271fd99746684eb`  
		Last Modified: Thu, 10 Dec 2026 20:23:37 GMT  
		Size: 541.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:alpine` - unknown; unknown

```console
$ docker pull ghost@sha256:93d76f1731084939d31eff2d0b4af4672bca69c3a88c016fdc8d951cb3f1f95f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2060482 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:78fd422f705c3558929d5067acf5a39245c7e724b320216a0fecf6cc8c06bab2`

```dockerfile
```

-	Layers:
	-	`sha256:c884c9ff61700875f63316ec01efba1ad06c313248a5937228134bf31ef70991`  
		Last Modified: Thu, 10 Dec 2026 20:23:36 GMT  
		Size: 2.0 MB (2026372 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:90b3e409bcefdbe60535f8dc560f4a0c65d6d1880d12ed5bc381d1695f1eaf60`  
		Last Modified: Thu, 10 Dec 2026 20:23:36 GMT  
		Size: 34.1 KB (34110 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:alpine3.24`

```console
$ docker pull ghost@sha256:0d2903584d629ddf5bad6e78557ecdceff5a3ecacefba01844ee858f152a920e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ghost:alpine3.24` - linux; amd64

```console
$ docker pull ghost@sha256:c2c258ae4be3a5dd238d9080927a00b9b05102062d8556dde19beb3b60583f08
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **194.8 MB (194818211 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:129934b7975e17d18a7a0b846bb16d61ba276bfa35069f821170fe95f37ef2c4`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Wed, 09 Dec 2026 17:25:03 GMT
ENV NODE_VERSION=22.24.0
# Wed, 09 Dec 2026 17:25:03 GMT
RUN addgroup -g 1000 node     && adduser -u 1000 -G node -s /bin/sh -D node     && apk add --no-cache         libatomic         libstdc++     && apk add --no-cache --virtual .build-deps         gnupg         curl     && ARCH= OPENSSL_ARCH='linux*' && alpineArch="$(apk --print-arch)"       && case "${alpineArch##*-}" in         x86_64) ARCH='x64' OPENSSL_ARCH=linux-x86_64;;         aarch64) OPENSSL_ARCH=linux-aarch64;;         arm*) OPENSSL_ARCH=linux-armv4;;         s390x) OPENSSL_ARCH=linux-s390x;;         *) echo "unsupported architecture"; exit 1 ;;       esac     && export GNUPGHOME="$(mktemp -d)"     && set -ex     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do         { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||         { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done   && if [ "$ARCH" = "x64" ]; then     curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && ln -s /usr/local/bin/node /usr/local/bin/nodejs;   else     echo "Building from source"     && apk add --no-cache --virtual .build-deps-full         binutils-gold         g++         gcc         libgcc         linux-headers         make         python3         py-setuptools     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xf "node-v$NODE_VERSION.tar.xz"     && cd "node-v$NODE_VERSION"     && ./configure     && make -j$(getconf _NPROCESSORS_ONLN) V=     && make install     && apk del .build-deps-full     && cd ..     && rm -Rf "node-v$NODE_VERSION"     && rm "node-v$NODE_VERSION.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt;   fi   && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;   && apk del .build-deps   && node --version   && npm --version   && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:25:03 GMT
ENV YARN_VERSION=1.22.22
# Wed, 09 Dec 2026 17:25:06 GMT
RUN apk add --no-cache --virtual .build-deps-yarn curl gnupg tar   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apk del .build-deps-yarn   && yarn --version   && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:25:06 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 17:25:06 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 17:25:06 GMT
CMD ["node"]
# Thu, 10 Dec 2026 19:29:03 GMT
RUN apk add --no-cache 		bash # buildkit
# Thu, 10 Dec 2026 19:29:06 GMT
ENV GOSU_VERSION=1.19
# Thu, 10 Dec 2026 19:29:06 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 19:29:06 GMT
ENV NODE_ENV=production
# Thu, 10 Dec 2026 19:29:06 GMT
ENV GHOST_CLI_VERSION=1.35.1
# Thu, 10 Dec 2026 19:29:06 GMT
ENV GHOST_CLI_SHA=018b09f41429cdc37ba1abbe2f70081ed6053c99
# Thu, 10 Dec 2026 19:29:06 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Thu, 10 Dec 2026 19:29:10 GMT
RUN set -eux; 		apk add --no-cache --virtual .ghost-cli-deps git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apk del --no-network .ghost-cli-deps; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Thu, 10 Dec 2026 19:29:10 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Thu, 10 Dec 2026 19:29:10 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Thu, 10 Dec 2026 19:29:10 GMT
ENV GHOST_VERSION=6.83.0
# Thu, 10 Dec 2026 19:29:24 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		apk add --no-cache --virtual .build-deps-ghost g++ linux-headers make python3 py3-setuptools; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apk del --no-network .build-deps-ghost; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Thu, 10 Dec 2026 19:29:24 GMT
WORKDIR /var/lib/ghost
# Thu, 10 Dec 2026 19:29:24 GMT
VOLUME [/var/lib/ghost/content]
# Thu, 10 Dec 2026 19:29:24 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 19:29:24 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 19:29:24 GMT
EXPOSE map[2368/tcp:{}]
# Thu, 10 Dec 2026 19:29:24 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c299b0bb26d527a3da680c9ff8d64699bdcfb00619377a368bb8c01f53d3b4e0`  
		Last Modified: Wed, 09 Dec 2026 17:25:21 GMT  
		Size: 56.4 MB (56403204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:40229a0f4d8fa4e237f05fd5ee73ed2729a2f482512196ce61b599f899a3007f`  
		Last Modified: Wed, 09 Dec 2026 17:25:20 GMT  
		Size: 1.3 MB (1262436 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:02b1451cc68539df1e51221074e5743d7596c0769acbb9b077b845035c261e92`  
		Last Modified: Wed, 09 Dec 2026 17:25:20 GMT  
		Size: 442.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0aa1aa3faa75bbd340f98e3a0787095e22b3192c10b2862d243e355f8ea83d7d`  
		Last Modified: Thu, 10 Dec 2026 19:29:57 GMT  
		Size: 823.4 KB (823447 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:384a95db7cad4864258aae4222c6fe38b4a90d4c45a7be892d5dea7d4cb82a5c`  
		Last Modified: Thu, 10 Dec 2026 19:29:57 GMT  
		Size: 904.1 KB (904103 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:223174954cc0d21be71e40c303803752e6ecf491814ce479521199ab279b22a3`  
		Last Modified: Thu, 10 Dec 2026 19:29:57 GMT  
		Size: 10.4 MB (10358591 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64a7a05e7fa6db4b96bb5c023088c923210f0c1d8f9e7efba3ca9e0cd051cdf7`  
		Last Modified: Thu, 10 Dec 2026 19:30:00 GMT  
		Size: 121.2 MB (121211743 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b140ae954e2a4840c641a2674b387fd7e82ca23916e4ac819fd085a0101e951b`  
		Last Modified: Thu, 10 Dec 2026 19:29:58 GMT  
		Size: 540.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:alpine3.24` - unknown; unknown

```console
$ docker pull ghost@sha256:ddae8f928494815bfbbc63ec0c8c73beab0eaf4401f37f809eceaba697b0b9bd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2060801 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6b3737bfa9beb28d24db0306ded791d695b4ffbe53e32c5fd7dd5e924f4b3fb7`

```dockerfile
```

-	Layers:
	-	`sha256:25ff92549a0655ca13a55d63f40f3a77a60c76cdcae6262153d5ed6dc4a7cf22`  
		Last Modified: Thu, 10 Dec 2026 19:29:57 GMT  
		Size: 2.0 MB (2026888 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e006a48eb603a00bf2c4fbe53bcaeab9be8741144dd9f0b0f35844d47de9d5a2`  
		Last Modified: Thu, 10 Dec 2026 19:29:57 GMT  
		Size: 33.9 KB (33913 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:alpine3.24` - linux; arm64 variant v8

```console
$ docker pull ghost@sha256:440e1373e304912cfc2bfa17201f2c1844eb6433ac6cc362f6f87cb43da03f60
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **194.9 MB (194916824 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:665679c1fed1346c89ab14c8cc05d24585dad3a30edaf0691b0491c6175450db`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Wed, 09 Dec 2026 21:21:44 GMT
ENV NODE_VERSION=22.24.0
# Wed, 09 Dec 2026 21:21:44 GMT
RUN addgroup -g 1000 node     && adduser -u 1000 -G node -s /bin/sh -D node     && apk add --no-cache         libatomic         libstdc++     && apk add --no-cache --virtual .build-deps         gnupg         curl     && ARCH= OPENSSL_ARCH='linux*' && alpineArch="$(apk --print-arch)"       && case "${alpineArch##*-}" in         x86_64) ARCH='x64' OPENSSL_ARCH=linux-x86_64;;         aarch64) OPENSSL_ARCH=linux-aarch64;;         arm*) OPENSSL_ARCH=linux-armv4;;         s390x) OPENSSL_ARCH=linux-s390x;;         *) echo "unsupported architecture"; exit 1 ;;       esac     && export GNUPGHOME="$(mktemp -d)"     && set -ex     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do         { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||         { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done   && if [ "$ARCH" = "x64" ]; then     curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && ln -s /usr/local/bin/node /usr/local/bin/nodejs;   else     echo "Building from source"     && apk add --no-cache --virtual .build-deps-full         binutils-gold         g++         gcc         libgcc         linux-headers         make         python3         py-setuptools     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xf "node-v$NODE_VERSION.tar.xz"     && cd "node-v$NODE_VERSION"     && ./configure     && make -j$(getconf _NPROCESSORS_ONLN) V=     && make install     && apk del .build-deps-full     && cd ..     && rm -Rf "node-v$NODE_VERSION"     && rm "node-v$NODE_VERSION.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt;   fi   && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;   && apk del .build-deps   && node --version   && npm --version   && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 21:21:44 GMT
ENV YARN_VERSION=1.22.22
# Wed, 09 Dec 2026 21:21:48 GMT
RUN apk add --no-cache --virtual .build-deps-yarn curl gnupg tar   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apk del .build-deps-yarn   && yarn --version   && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 21:21:48 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 21:21:48 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 21:21:48 GMT
CMD ["node"]
# Thu, 10 Dec 2026 20:22:31 GMT
RUN apk add --no-cache 		bash # buildkit
# Thu, 10 Dec 2026 20:22:34 GMT
ENV GOSU_VERSION=1.19
# Thu, 10 Dec 2026 20:22:34 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 20:22:34 GMT
ENV NODE_ENV=production
# Thu, 10 Dec 2026 20:22:34 GMT
ENV GHOST_CLI_VERSION=1.35.1
# Thu, 10 Dec 2026 20:22:34 GMT
ENV GHOST_CLI_SHA=018b09f41429cdc37ba1abbe2f70081ed6053c99
# Thu, 10 Dec 2026 20:22:34 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Thu, 10 Dec 2026 20:22:39 GMT
RUN set -eux; 		apk add --no-cache --virtual .ghost-cli-deps git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apk del --no-network .ghost-cli-deps; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Thu, 10 Dec 2026 20:22:39 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Thu, 10 Dec 2026 20:22:39 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Thu, 10 Dec 2026 20:22:39 GMT
ENV GHOST_VERSION=6.83.0
# Thu, 10 Dec 2026 20:22:55 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		apk add --no-cache --virtual .build-deps-ghost g++ linux-headers make python3 py3-setuptools; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apk del --no-network .build-deps-ghost; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Thu, 10 Dec 2026 20:22:56 GMT
WORKDIR /var/lib/ghost
# Thu, 10 Dec 2026 20:22:56 GMT
VOLUME [/var/lib/ghost/content]
# Thu, 10 Dec 2026 20:22:56 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 20:22:56 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 20:22:56 GMT
EXPOSE map[2368/tcp:{}]
# Thu, 10 Dec 2026 20:22:56 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:acbdfc15d4be08f1678f8f3d4a86694dd96c4cc18647ccc0fa531cb94298c89a`  
		Last Modified: Wed, 09 Dec 2026 21:22:05 GMT  
		Size: 55.7 MB (55713077 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98637400e9061ecee530a4a30bfc94d165cf12fab0f3f298f073c0d1b4545e50`  
		Last Modified: Wed, 09 Dec 2026 21:22:04 GMT  
		Size: 1.3 MB (1262934 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62d24227c86c27d43434214a6015fa406c1d0413d5628bfb7d21d3252ee49824`  
		Last Modified: Wed, 09 Dec 2026 21:22:04 GMT  
		Size: 443.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e6a59485b9973d7f463eb16f2e23b72af242beb30894ca2005fef885d90ad20`  
		Last Modified: Thu, 10 Dec 2026 20:23:36 GMT  
		Size: 892.0 KB (891993 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2aa8b98c2fcd6ba1787a29ced60281da2cac1768b22ce26a0ba3b03876ac3777`  
		Last Modified: Thu, 10 Dec 2026 20:23:36 GMT  
		Size: 857.7 KB (857731 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:86516717f65cee03f0a0d8974c9e3c31aca6ac4f4371c4bd99982e4556f6bd2d`  
		Last Modified: Thu, 10 Dec 2026 20:23:36 GMT  
		Size: 10.4 MB (10359334 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e35d7d9de712ed5fb5479b2e000c7290deed66e7666a11091d7acfa064b0423`  
		Last Modified: Thu, 10 Dec 2026 20:23:39 GMT  
		Size: 121.6 MB (121640144 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64c74166e3502ded68da8b389c2ed545c431882ace7b8cae7271fd99746684eb`  
		Last Modified: Thu, 10 Dec 2026 20:23:37 GMT  
		Size: 541.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:alpine3.24` - unknown; unknown

```console
$ docker pull ghost@sha256:93d76f1731084939d31eff2d0b4af4672bca69c3a88c016fdc8d951cb3f1f95f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2060482 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:78fd422f705c3558929d5067acf5a39245c7e724b320216a0fecf6cc8c06bab2`

```dockerfile
```

-	Layers:
	-	`sha256:c884c9ff61700875f63316ec01efba1ad06c313248a5937228134bf31ef70991`  
		Last Modified: Thu, 10 Dec 2026 20:23:36 GMT  
		Size: 2.0 MB (2026372 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:90b3e409bcefdbe60535f8dc560f4a0c65d6d1880d12ed5bc381d1695f1eaf60`  
		Last Modified: Thu, 10 Dec 2026 20:23:36 GMT  
		Size: 34.1 KB (34110 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:bookworm`

```console
$ docker pull ghost@sha256:1f3545a63dfe20096963b93d7afd12ac6eae06c8db6381ca30b90391928e9f0c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ghost:bookworm` - linux; amd64

```console
$ docker pull ghost@sha256:504880b038fd6b89e50e6556449590bc3612a6c7aa5555fa81f35135610b1d01
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **219.6 MB (219642371 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:85c74556d5a28f73a3e0143fa44fa0cbd1562b98a4c1ba683782a4b6293978a2`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Wed, 09 Dec 2026 17:25:08 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Wed, 09 Dec 2026 17:25:29 GMT
ENV NODE_VERSION=22.24.0
# Wed, 09 Dec 2026 17:25:29 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       armhf) ARCH='armv7l' OPENSSL_ARCH='linux-armv4';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:25:29 GMT
ENV YARN_VERSION=1.22.22
# Wed, 09 Dec 2026 17:25:41 GMT
RUN set -ex   && savedAptMark="$(apt-mark showmanual)"   && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr --no-install-recommends   && rm -rf /var/lib/apt/lists/*   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apt-mark auto '.*' > /dev/null   && { [ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; }   && find /usr/local -type f -executable -exec ldd '{}' ';'     | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'     | sort -u     | xargs -r dpkg-query --search     | cut -d: -f1     | sort -u     | xargs -r apt-mark manual   && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false   && yarn --version   && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:25:41 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 17:25:41 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 17:25:41 GMT
CMD ["node"]
# Thu, 10 Dec 2026 19:29:20 GMT
ENV GOSU_VERSION=1.19
# Thu, 10 Dec 2026 19:29:20 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 19:29:20 GMT
ENV NODE_ENV=production
# Thu, 10 Dec 2026 19:29:20 GMT
ENV GHOST_CLI_VERSION=1.35.1
# Thu, 10 Dec 2026 19:29:20 GMT
ENV GHOST_CLI_SHA=018b09f41429cdc37ba1abbe2f70081ed6053c99
# Thu, 10 Dec 2026 19:29:20 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Thu, 10 Dec 2026 19:29:34 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Thu, 10 Dec 2026 19:29:34 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Thu, 10 Dec 2026 19:29:34 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Thu, 10 Dec 2026 19:29:34 GMT
ENV GHOST_VERSION=6.83.0
# Thu, 10 Dec 2026 19:30:07 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends g++ make python3; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Thu, 10 Dec 2026 19:30:07 GMT
WORKDIR /var/lib/ghost
# Thu, 10 Dec 2026 19:30:07 GMT
VOLUME [/var/lib/ghost/content]
# Thu, 10 Dec 2026 19:30:07 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 19:30:07 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 19:30:07 GMT
EXPOSE map[2368/tcp:{}]
# Thu, 10 Dec 2026 19:30:07 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:113023ab6545606ccc0fcf29598f6665fa4aaa13b1aaecdb10e3fcdf9ac840d5`  
		Last Modified: Wed, 09 Dec 2026 17:25:55 GMT  
		Size: 3.3 KB (3312 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7b4a092553c14a2eae49a3208c5837b7ab0098e5972998e626cc438149f4f83d`  
		Last Modified: Wed, 09 Dec 2026 17:25:57 GMT  
		Size: 50.0 MB (50003103 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6eed964225b62fcb4e68304a67925c25f0d7097b5bf171b966b7b4df3792b979`  
		Last Modified: Wed, 09 Dec 2026 17:25:55 GMT  
		Size: 1.7 MB (1713069 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:71b5e3e9b03795687c571302d377aae0a55313ccb8323bcbb42a7ca27aeb070c`  
		Last Modified: Wed, 09 Dec 2026 17:25:55 GMT  
		Size: 448.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bed064274a6a1ba4d02174e0220993d1cbfe8ba4f5fed9f56828fe65dbe00c4f`  
		Last Modified: Thu, 10 Dec 2026 19:30:46 GMT  
		Size: 1.2 MB (1247985 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5c82e3640d443c00e1ae9f43c293cc447d248bc341424a6c0adebef4814b522d`  
		Last Modified: Thu, 10 Dec 2026 19:30:47 GMT  
		Size: 10.8 MB (10814459 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:58f27923b6b0772de61d8be57746370c344218d238f24b19c7d1073b255a3aea`  
		Last Modified: Thu, 10 Dec 2026 19:30:50 GMT  
		Size: 127.6 MB (127611464 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e3ac34fa8b0fe5101c75e5354712bd4a5a3110b85b2be926d83dcd49c5ca7355`  
		Last Modified: Thu, 10 Dec 2026 19:30:46 GMT  
		Size: 539.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:bookworm` - unknown; unknown

```console
$ docker pull ghost@sha256:945af86868e5089c4eb68be56b9a2bbade2aec78a72807659944c1c3ae3a0dd3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4271713 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7eaf259e2a7601542c46d2a08f9d037085f3a9baa8528ca0bca1617383b571b1`

```dockerfile
```

-	Layers:
	-	`sha256:1d5ef70d824ad37bf9d58b994cf203998df0c79da7c4c03e570aba485df5b1f6`  
		Last Modified: Thu, 10 Dec 2026 19:30:47 GMT  
		Size: 4.2 MB (4237026 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:29dfdc37541d409d4a73fe2fb09e0ce0c0200720c47ec6a9120331a566565dec`  
		Last Modified: Thu, 10 Dec 2026 19:30:46 GMT  
		Size: 34.7 KB (34687 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:bookworm` - linux; arm variant v7

```console
$ docker pull ghost@sha256:891c9dbd2d4752d1a79e326768504ad18cd947c4603338f4147bacb2df2b38f2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **217.5 MB (217489074 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:406fff662969dcd3a43043cdd3d13440a6124d3878048ab982c1a38db96489ed`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1795392000'
# Wed, 09 Dec 2026 17:25:08 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Wed, 09 Dec 2026 17:25:31 GMT
ENV NODE_VERSION=22.24.0
# Wed, 09 Dec 2026 17:25:31 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       armhf) ARCH='armv7l' OPENSSL_ARCH='linux-armv4';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:25:31 GMT
ENV YARN_VERSION=1.22.22
# Wed, 09 Dec 2026 17:25:44 GMT
RUN set -ex   && savedAptMark="$(apt-mark showmanual)"   && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr --no-install-recommends   && rm -rf /var/lib/apt/lists/*   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apt-mark auto '.*' > /dev/null   && { [ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; }   && find /usr/local -type f -executable -exec ldd '{}' ';'     | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'     | sort -u     | xargs -r dpkg-query --search     | cut -d: -f1     | sort -u     | xargs -r apt-mark manual   && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false   && yarn --version   && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:25:44 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 17:25:44 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 17:25:44 GMT
CMD ["node"]
# Thu, 10 Dec 2026 19:30:54 GMT
ENV GOSU_VERSION=1.19
# Thu, 10 Dec 2026 19:30:54 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 19:30:54 GMT
ENV NODE_ENV=production
# Thu, 10 Dec 2026 19:30:54 GMT
ENV GHOST_CLI_VERSION=1.35.1
# Thu, 10 Dec 2026 19:30:54 GMT
ENV GHOST_CLI_SHA=018b09f41429cdc37ba1abbe2f70081ed6053c99
# Thu, 10 Dec 2026 19:30:54 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Thu, 10 Dec 2026 19:31:14 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Thu, 10 Dec 2026 19:31:14 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Thu, 10 Dec 2026 19:31:14 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Thu, 10 Dec 2026 19:31:14 GMT
ENV GHOST_VERSION=6.83.0
# Thu, 10 Dec 2026 19:31:57 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends g++ make python3; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Thu, 10 Dec 2026 19:31:57 GMT
WORKDIR /var/lib/ghost
# Thu, 10 Dec 2026 19:31:57 GMT
VOLUME [/var/lib/ghost/content]
# Thu, 10 Dec 2026 19:31:57 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 19:31:57 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 19:31:57 GMT
EXPOSE map[2368/tcp:{}]
# Thu, 10 Dec 2026 19:31:57 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:dbe4636f037e07987ed4c9269c75a4aa8678e0b031a1905bc2239bdd57cdf136`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 24.0 MB (23961330 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad2cc1b5745a08b0f1fd0be503d92d0eccf59f9d25506a689cf0fa6869b26324`  
		Last Modified: Wed, 09 Dec 2026 17:25:57 GMT  
		Size: 3.3 KB (3309 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:983448ba72a64d56c726b1a2a81ae45ee1ef375df4e234aefcff39d41ed6e1a1`  
		Last Modified: Wed, 09 Dec 2026 17:25:59 GMT  
		Size: 44.6 MB (44613348 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:94d847e5516e5becc6ebd6740ff964ceef4a20971db1dfc9d4a22aebe6d483fe`  
		Last Modified: Wed, 09 Dec 2026 17:25:58 GMT  
		Size: 1.7 MB (1713193 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd9551215a38153cb1f561da21eda4eeda24d4bbc4b7eafd5047b9de9505fa1b`  
		Last Modified: Wed, 09 Dec 2026 17:25:57 GMT  
		Size: 449.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bb959cf529e1b60d6d0660ae1f5cf2ad60b0812ca07ecc86dceabd24bb1625fa`  
		Last Modified: Thu, 10 Dec 2026 19:32:37 GMT  
		Size: 1.2 MB (1214822 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fd6cde820f023213f9548a246600530ec90e752245cbd7312d376a00872c99ad`  
		Last Modified: Thu, 10 Dec 2026 19:32:37 GMT  
		Size: 17.8 MB (17756033 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24b83f6de6595f32ff0388a85dcafb121c4759a5e6e9f4a93db2d8b215a18869`  
		Last Modified: Thu, 10 Dec 2026 19:32:39 GMT  
		Size: 128.2 MB (128226017 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bcc6c433b78a2e80e56e7dbdf272051916e46fbd19c1b392d1070babc56b4a0f`  
		Last Modified: Thu, 10 Dec 2026 19:32:37 GMT  
		Size: 541.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:bookworm` - unknown; unknown

```console
$ docker pull ghost@sha256:8f9fa7ff34ca2decd15fe79ca8af2da40bc4795e53a2b3624e010ba0f7d15d2b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4308184 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a27c5cecb46984be192082a2db4bb8595df2e873891b6649802dc74ce9e8534a`

```dockerfile
```

-	Layers:
	-	`sha256:8e23adb2c1750d7d506bb04ff60bb8d2b718747d73db420475209c9b82893644`  
		Last Modified: Thu, 10 Dec 2026 19:32:37 GMT  
		Size: 4.3 MB (4273358 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:613b8f178572a606da6437e0c324f315e4d3187f73e6cc48832b9bb7882d9171`  
		Last Modified: Thu, 10 Dec 2026 19:32:36 GMT  
		Size: 34.8 KB (34826 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:bookworm` - linux; arm64 variant v8

```console
$ docker pull ghost@sha256:3841467d24b3ab024d7337a255a5015ab629a1ddf81cc63c33da9120a9e35c5d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **219.8 MB (219770698 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fc633ef6e382a63ce6d2d1527ac5535392a2336ac6f2a957de19f0345bee09c7`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Wed, 09 Dec 2026 17:24:17 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Wed, 09 Dec 2026 17:25:29 GMT
ENV NODE_VERSION=22.24.0
# Wed, 09 Dec 2026 17:25:29 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       armhf) ARCH='armv7l' OPENSSL_ARCH='linux-armv4';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:25:29 GMT
ENV YARN_VERSION=1.22.22
# Wed, 09 Dec 2026 17:25:40 GMT
RUN set -ex   && savedAptMark="$(apt-mark showmanual)"   && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr --no-install-recommends   && rm -rf /var/lib/apt/lists/*   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apt-mark auto '.*' > /dev/null   && { [ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; }   && find /usr/local -type f -executable -exec ldd '{}' ';'     | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'     | sort -u     | xargs -r dpkg-query --search     | cut -d: -f1     | sort -u     | xargs -r apt-mark manual   && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false   && yarn --version   && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:25:40 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 17:25:40 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 17:25:40 GMT
CMD ["node"]
# Thu, 10 Dec 2026 20:18:16 GMT
ENV GOSU_VERSION=1.19
# Thu, 10 Dec 2026 20:18:16 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 20:18:16 GMT
ENV NODE_ENV=production
# Thu, 10 Dec 2026 20:18:16 GMT
ENV GHOST_CLI_VERSION=1.35.1
# Thu, 10 Dec 2026 20:18:16 GMT
ENV GHOST_CLI_SHA=018b09f41429cdc37ba1abbe2f70081ed6053c99
# Thu, 10 Dec 2026 20:18:16 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Thu, 10 Dec 2026 20:18:30 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Thu, 10 Dec 2026 20:18:30 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Thu, 10 Dec 2026 20:18:30 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Thu, 10 Dec 2026 20:18:30 GMT
ENV GHOST_VERSION=6.83.0
# Thu, 10 Dec 2026 20:19:02 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends g++ make python3; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Thu, 10 Dec 2026 20:19:02 GMT
WORKDIR /var/lib/ghost
# Thu, 10 Dec 2026 20:19:02 GMT
VOLUME [/var/lib/ghost/content]
# Thu, 10 Dec 2026 20:19:02 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 20:19:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 20:19:02 GMT
EXPOSE map[2368/tcp:{}]
# Thu, 10 Dec 2026 20:19:02 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:7f1aa0b5c351d0542b2066749ed47608e5873bcdd1fd14f4df6f0a05cac02f8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:09 GMT  
		Size: 28.1 MB (28144305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9f1a07190f7789b122aeeadea082a17594e185e4b6bae305aeebb7c64f9fefbf`  
		Last Modified: Wed, 09 Dec 2026 17:25:02 GMT  
		Size: 3.3 KB (3306 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:554cc9c9e5e90c368e66d57d56486b797934001b3f96ba29d6d42e28f32c2d66`  
		Last Modified: Wed, 09 Dec 2026 17:25:57 GMT  
		Size: 50.0 MB (50036354 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48f3ae953b87f8924b2da80c24ff9f34f2c3afaf79a6c6c5cf8b9b259bf940d4`  
		Last Modified: Wed, 09 Dec 2026 17:25:55 GMT  
		Size: 1.7 MB (1713005 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5f81229bf5eee445a8ea39a34f37c04afd2fcba7268570b9d6787a02d2d50027`  
		Last Modified: Wed, 09 Dec 2026 17:25:55 GMT  
		Size: 446.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7e16d362278e99dd685aa082f750f99e4e345fc18012f50897134ea343ddb876`  
		Last Modified: Thu, 10 Dec 2026 20:19:43 GMT  
		Size: 1.2 MB (1202085 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7b85a37203f5c90a7a5181eff5e055e988182dd05f584d86250178c58318cb40`  
		Last Modified: Thu, 10 Dec 2026 20:19:43 GMT  
		Size: 10.8 MB (10814394 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa6de437bd1e63a7719da6999bac8788257dd988841d7375ab0ef9c620467bc3`  
		Last Modified: Thu, 10 Dec 2026 20:19:46 GMT  
		Size: 127.9 MB (127856230 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7d49284c4c9ff258d76435d083ffda3dc750bbdabe0a97cc66e873d0d1bebb29`  
		Last Modified: Thu, 10 Dec 2026 20:19:43 GMT  
		Size: 541.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:bookworm` - unknown; unknown

```console
$ docker pull ghost@sha256:5c2daa112fba369ea467d10ceefd38f4c1b1fb5a74aba9ab3af9929afda6f785
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4272225 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d07f4c7423a29e37f2d9291615a162021aeb5a673d70cf532a543bc04462bcaf`

```dockerfile
```

-	Layers:
	-	`sha256:45b5abcf67bbaf2b39c75c44eb5c4c0868d56461c0a2b2bb045af006bb5e1171`  
		Last Modified: Thu, 10 Dec 2026 20:19:43 GMT  
		Size: 4.2 MB (4237355 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:05dd90ad58e7c9307368da65fed5c3c9140de5b465ba6117599f9c8a9bd53411`  
		Last Modified: Thu, 10 Dec 2026 20:19:42 GMT  
		Size: 34.9 KB (34870 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:latest`

```console
$ docker pull ghost@sha256:1f3545a63dfe20096963b93d7afd12ac6eae06c8db6381ca30b90391928e9f0c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ghost:latest` - linux; amd64

```console
$ docker pull ghost@sha256:504880b038fd6b89e50e6556449590bc3612a6c7aa5555fa81f35135610b1d01
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **219.6 MB (219642371 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:85c74556d5a28f73a3e0143fa44fa0cbd1562b98a4c1ba683782a4b6293978a2`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Wed, 09 Dec 2026 17:25:08 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Wed, 09 Dec 2026 17:25:29 GMT
ENV NODE_VERSION=22.24.0
# Wed, 09 Dec 2026 17:25:29 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       armhf) ARCH='armv7l' OPENSSL_ARCH='linux-armv4';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:25:29 GMT
ENV YARN_VERSION=1.22.22
# Wed, 09 Dec 2026 17:25:41 GMT
RUN set -ex   && savedAptMark="$(apt-mark showmanual)"   && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr --no-install-recommends   && rm -rf /var/lib/apt/lists/*   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apt-mark auto '.*' > /dev/null   && { [ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; }   && find /usr/local -type f -executable -exec ldd '{}' ';'     | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'     | sort -u     | xargs -r dpkg-query --search     | cut -d: -f1     | sort -u     | xargs -r apt-mark manual   && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false   && yarn --version   && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:25:41 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 17:25:41 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 17:25:41 GMT
CMD ["node"]
# Thu, 10 Dec 2026 19:29:20 GMT
ENV GOSU_VERSION=1.19
# Thu, 10 Dec 2026 19:29:20 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 19:29:20 GMT
ENV NODE_ENV=production
# Thu, 10 Dec 2026 19:29:20 GMT
ENV GHOST_CLI_VERSION=1.35.1
# Thu, 10 Dec 2026 19:29:20 GMT
ENV GHOST_CLI_SHA=018b09f41429cdc37ba1abbe2f70081ed6053c99
# Thu, 10 Dec 2026 19:29:20 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Thu, 10 Dec 2026 19:29:34 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Thu, 10 Dec 2026 19:29:34 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Thu, 10 Dec 2026 19:29:34 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Thu, 10 Dec 2026 19:29:34 GMT
ENV GHOST_VERSION=6.83.0
# Thu, 10 Dec 2026 19:30:07 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends g++ make python3; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Thu, 10 Dec 2026 19:30:07 GMT
WORKDIR /var/lib/ghost
# Thu, 10 Dec 2026 19:30:07 GMT
VOLUME [/var/lib/ghost/content]
# Thu, 10 Dec 2026 19:30:07 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 19:30:07 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 19:30:07 GMT
EXPOSE map[2368/tcp:{}]
# Thu, 10 Dec 2026 19:30:07 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:113023ab6545606ccc0fcf29598f6665fa4aaa13b1aaecdb10e3fcdf9ac840d5`  
		Last Modified: Wed, 09 Dec 2026 17:25:55 GMT  
		Size: 3.3 KB (3312 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7b4a092553c14a2eae49a3208c5837b7ab0098e5972998e626cc438149f4f83d`  
		Last Modified: Wed, 09 Dec 2026 17:25:57 GMT  
		Size: 50.0 MB (50003103 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6eed964225b62fcb4e68304a67925c25f0d7097b5bf171b966b7b4df3792b979`  
		Last Modified: Wed, 09 Dec 2026 17:25:55 GMT  
		Size: 1.7 MB (1713069 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:71b5e3e9b03795687c571302d377aae0a55313ccb8323bcbb42a7ca27aeb070c`  
		Last Modified: Wed, 09 Dec 2026 17:25:55 GMT  
		Size: 448.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bed064274a6a1ba4d02174e0220993d1cbfe8ba4f5fed9f56828fe65dbe00c4f`  
		Last Modified: Thu, 10 Dec 2026 19:30:46 GMT  
		Size: 1.2 MB (1247985 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5c82e3640d443c00e1ae9f43c293cc447d248bc341424a6c0adebef4814b522d`  
		Last Modified: Thu, 10 Dec 2026 19:30:47 GMT  
		Size: 10.8 MB (10814459 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:58f27923b6b0772de61d8be57746370c344218d238f24b19c7d1073b255a3aea`  
		Last Modified: Thu, 10 Dec 2026 19:30:50 GMT  
		Size: 127.6 MB (127611464 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e3ac34fa8b0fe5101c75e5354712bd4a5a3110b85b2be926d83dcd49c5ca7355`  
		Last Modified: Thu, 10 Dec 2026 19:30:46 GMT  
		Size: 539.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:latest` - unknown; unknown

```console
$ docker pull ghost@sha256:945af86868e5089c4eb68be56b9a2bbade2aec78a72807659944c1c3ae3a0dd3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4271713 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7eaf259e2a7601542c46d2a08f9d037085f3a9baa8528ca0bca1617383b571b1`

```dockerfile
```

-	Layers:
	-	`sha256:1d5ef70d824ad37bf9d58b994cf203998df0c79da7c4c03e570aba485df5b1f6`  
		Last Modified: Thu, 10 Dec 2026 19:30:47 GMT  
		Size: 4.2 MB (4237026 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:29dfdc37541d409d4a73fe2fb09e0ce0c0200720c47ec6a9120331a566565dec`  
		Last Modified: Thu, 10 Dec 2026 19:30:46 GMT  
		Size: 34.7 KB (34687 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:latest` - linux; arm variant v7

```console
$ docker pull ghost@sha256:891c9dbd2d4752d1a79e326768504ad18cd947c4603338f4147bacb2df2b38f2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **217.5 MB (217489074 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:406fff662969dcd3a43043cdd3d13440a6124d3878048ab982c1a38db96489ed`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1795392000'
# Wed, 09 Dec 2026 17:25:08 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Wed, 09 Dec 2026 17:25:31 GMT
ENV NODE_VERSION=22.24.0
# Wed, 09 Dec 2026 17:25:31 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       armhf) ARCH='armv7l' OPENSSL_ARCH='linux-armv4';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:25:31 GMT
ENV YARN_VERSION=1.22.22
# Wed, 09 Dec 2026 17:25:44 GMT
RUN set -ex   && savedAptMark="$(apt-mark showmanual)"   && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr --no-install-recommends   && rm -rf /var/lib/apt/lists/*   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apt-mark auto '.*' > /dev/null   && { [ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; }   && find /usr/local -type f -executable -exec ldd '{}' ';'     | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'     | sort -u     | xargs -r dpkg-query --search     | cut -d: -f1     | sort -u     | xargs -r apt-mark manual   && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false   && yarn --version   && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:25:44 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 17:25:44 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 17:25:44 GMT
CMD ["node"]
# Thu, 10 Dec 2026 19:30:54 GMT
ENV GOSU_VERSION=1.19
# Thu, 10 Dec 2026 19:30:54 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 19:30:54 GMT
ENV NODE_ENV=production
# Thu, 10 Dec 2026 19:30:54 GMT
ENV GHOST_CLI_VERSION=1.35.1
# Thu, 10 Dec 2026 19:30:54 GMT
ENV GHOST_CLI_SHA=018b09f41429cdc37ba1abbe2f70081ed6053c99
# Thu, 10 Dec 2026 19:30:54 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Thu, 10 Dec 2026 19:31:14 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Thu, 10 Dec 2026 19:31:14 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Thu, 10 Dec 2026 19:31:14 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Thu, 10 Dec 2026 19:31:14 GMT
ENV GHOST_VERSION=6.83.0
# Thu, 10 Dec 2026 19:31:57 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends g++ make python3; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Thu, 10 Dec 2026 19:31:57 GMT
WORKDIR /var/lib/ghost
# Thu, 10 Dec 2026 19:31:57 GMT
VOLUME [/var/lib/ghost/content]
# Thu, 10 Dec 2026 19:31:57 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 19:31:57 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 19:31:57 GMT
EXPOSE map[2368/tcp:{}]
# Thu, 10 Dec 2026 19:31:57 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:dbe4636f037e07987ed4c9269c75a4aa8678e0b031a1905bc2239bdd57cdf136`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 24.0 MB (23961330 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad2cc1b5745a08b0f1fd0be503d92d0eccf59f9d25506a689cf0fa6869b26324`  
		Last Modified: Wed, 09 Dec 2026 17:25:57 GMT  
		Size: 3.3 KB (3309 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:983448ba72a64d56c726b1a2a81ae45ee1ef375df4e234aefcff39d41ed6e1a1`  
		Last Modified: Wed, 09 Dec 2026 17:25:59 GMT  
		Size: 44.6 MB (44613348 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:94d847e5516e5becc6ebd6740ff964ceef4a20971db1dfc9d4a22aebe6d483fe`  
		Last Modified: Wed, 09 Dec 2026 17:25:58 GMT  
		Size: 1.7 MB (1713193 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd9551215a38153cb1f561da21eda4eeda24d4bbc4b7eafd5047b9de9505fa1b`  
		Last Modified: Wed, 09 Dec 2026 17:25:57 GMT  
		Size: 449.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bb959cf529e1b60d6d0660ae1f5cf2ad60b0812ca07ecc86dceabd24bb1625fa`  
		Last Modified: Thu, 10 Dec 2026 19:32:37 GMT  
		Size: 1.2 MB (1214822 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fd6cde820f023213f9548a246600530ec90e752245cbd7312d376a00872c99ad`  
		Last Modified: Thu, 10 Dec 2026 19:32:37 GMT  
		Size: 17.8 MB (17756033 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24b83f6de6595f32ff0388a85dcafb121c4759a5e6e9f4a93db2d8b215a18869`  
		Last Modified: Thu, 10 Dec 2026 19:32:39 GMT  
		Size: 128.2 MB (128226017 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bcc6c433b78a2e80e56e7dbdf272051916e46fbd19c1b392d1070babc56b4a0f`  
		Last Modified: Thu, 10 Dec 2026 19:32:37 GMT  
		Size: 541.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:latest` - unknown; unknown

```console
$ docker pull ghost@sha256:8f9fa7ff34ca2decd15fe79ca8af2da40bc4795e53a2b3624e010ba0f7d15d2b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4308184 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a27c5cecb46984be192082a2db4bb8595df2e873891b6649802dc74ce9e8534a`

```dockerfile
```

-	Layers:
	-	`sha256:8e23adb2c1750d7d506bb04ff60bb8d2b718747d73db420475209c9b82893644`  
		Last Modified: Thu, 10 Dec 2026 19:32:37 GMT  
		Size: 4.3 MB (4273358 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:613b8f178572a606da6437e0c324f315e4d3187f73e6cc48832b9bb7882d9171`  
		Last Modified: Thu, 10 Dec 2026 19:32:36 GMT  
		Size: 34.8 KB (34826 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:latest` - linux; arm64 variant v8

```console
$ docker pull ghost@sha256:3841467d24b3ab024d7337a255a5015ab629a1ddf81cc63c33da9120a9e35c5d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **219.8 MB (219770698 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fc633ef6e382a63ce6d2d1527ac5535392a2336ac6f2a957de19f0345bee09c7`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Wed, 09 Dec 2026 17:24:17 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Wed, 09 Dec 2026 17:25:29 GMT
ENV NODE_VERSION=22.24.0
# Wed, 09 Dec 2026 17:25:29 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       armhf) ARCH='armv7l' OPENSSL_ARCH='linux-armv4';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:25:29 GMT
ENV YARN_VERSION=1.22.22
# Wed, 09 Dec 2026 17:25:40 GMT
RUN set -ex   && savedAptMark="$(apt-mark showmanual)"   && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr --no-install-recommends   && rm -rf /var/lib/apt/lists/*   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apt-mark auto '.*' > /dev/null   && { [ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; }   && find /usr/local -type f -executable -exec ldd '{}' ';'     | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'     | sort -u     | xargs -r dpkg-query --search     | cut -d: -f1     | sort -u     | xargs -r apt-mark manual   && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false   && yarn --version   && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:25:40 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 17:25:40 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 17:25:40 GMT
CMD ["node"]
# Thu, 10 Dec 2026 20:18:16 GMT
ENV GOSU_VERSION=1.19
# Thu, 10 Dec 2026 20:18:16 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 20:18:16 GMT
ENV NODE_ENV=production
# Thu, 10 Dec 2026 20:18:16 GMT
ENV GHOST_CLI_VERSION=1.35.1
# Thu, 10 Dec 2026 20:18:16 GMT
ENV GHOST_CLI_SHA=018b09f41429cdc37ba1abbe2f70081ed6053c99
# Thu, 10 Dec 2026 20:18:16 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Thu, 10 Dec 2026 20:18:30 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Thu, 10 Dec 2026 20:18:30 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Thu, 10 Dec 2026 20:18:30 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Thu, 10 Dec 2026 20:18:30 GMT
ENV GHOST_VERSION=6.83.0
# Thu, 10 Dec 2026 20:19:02 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends g++ make python3; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Thu, 10 Dec 2026 20:19:02 GMT
WORKDIR /var/lib/ghost
# Thu, 10 Dec 2026 20:19:02 GMT
VOLUME [/var/lib/ghost/content]
# Thu, 10 Dec 2026 20:19:02 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 20:19:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 20:19:02 GMT
EXPOSE map[2368/tcp:{}]
# Thu, 10 Dec 2026 20:19:02 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:7f1aa0b5c351d0542b2066749ed47608e5873bcdd1fd14f4df6f0a05cac02f8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:09 GMT  
		Size: 28.1 MB (28144305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9f1a07190f7789b122aeeadea082a17594e185e4b6bae305aeebb7c64f9fefbf`  
		Last Modified: Wed, 09 Dec 2026 17:25:02 GMT  
		Size: 3.3 KB (3306 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:554cc9c9e5e90c368e66d57d56486b797934001b3f96ba29d6d42e28f32c2d66`  
		Last Modified: Wed, 09 Dec 2026 17:25:57 GMT  
		Size: 50.0 MB (50036354 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48f3ae953b87f8924b2da80c24ff9f34f2c3afaf79a6c6c5cf8b9b259bf940d4`  
		Last Modified: Wed, 09 Dec 2026 17:25:55 GMT  
		Size: 1.7 MB (1713005 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5f81229bf5eee445a8ea39a34f37c04afd2fcba7268570b9d6787a02d2d50027`  
		Last Modified: Wed, 09 Dec 2026 17:25:55 GMT  
		Size: 446.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7e16d362278e99dd685aa082f750f99e4e345fc18012f50897134ea343ddb876`  
		Last Modified: Thu, 10 Dec 2026 20:19:43 GMT  
		Size: 1.2 MB (1202085 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7b85a37203f5c90a7a5181eff5e055e988182dd05f584d86250178c58318cb40`  
		Last Modified: Thu, 10 Dec 2026 20:19:43 GMT  
		Size: 10.8 MB (10814394 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa6de437bd1e63a7719da6999bac8788257dd988841d7375ab0ef9c620467bc3`  
		Last Modified: Thu, 10 Dec 2026 20:19:46 GMT  
		Size: 127.9 MB (127856230 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7d49284c4c9ff258d76435d083ffda3dc750bbdabe0a97cc66e873d0d1bebb29`  
		Last Modified: Thu, 10 Dec 2026 20:19:43 GMT  
		Size: 541.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:latest` - unknown; unknown

```console
$ docker pull ghost@sha256:5c2daa112fba369ea467d10ceefd38f4c1b1fb5a74aba9ab3af9929afda6f785
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4272225 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d07f4c7423a29e37f2d9291615a162021aeb5a673d70cf532a543bc04462bcaf`

```dockerfile
```

-	Layers:
	-	`sha256:45b5abcf67bbaf2b39c75c44eb5c4c0868d56461c0a2b2bb045af006bb5e1171`  
		Last Modified: Thu, 10 Dec 2026 20:19:43 GMT  
		Size: 4.2 MB (4237355 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:05dd90ad58e7c9307368da65fed5c3c9140de5b465ba6117599f9c8a9bd53411`  
		Last Modified: Thu, 10 Dec 2026 20:19:42 GMT  
		Size: 34.9 KB (34870 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:next`

```console
$ docker pull ghost@sha256:f0ae7d6f2898fcfa8db882b7f3ac5a2bf40e1744d00d158f790995fdcd32384d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ghost:next` - linux; amd64

```console
$ docker pull ghost@sha256:6a4f5f8e86282ad7004c34e1d7cb4054df89db01a12b40e5b2048ac1d76ca2a2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **148.5 MB (148480464 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c7aef83a32da4f99a3c7ababffb1ee607421535560967cf3d90e86474d369b70`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Wed, 09 Dec 2026 17:24:22 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Wed, 09 Dec 2026 17:24:44 GMT
ENV NODE_VERSION=26.15.0
# Wed, 09 Dec 2026 17:24:44 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       s390x) ARCH='s390x' OPENSSL_ARCH='linux*-s390x';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:24:44 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 17:24:44 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 17:24:44 GMT
CMD ["node"]
# Thu, 10 Dec 2026 19:29:18 GMT
ENV GOSU_VERSION=1.19
# Thu, 10 Dec 2026 19:29:18 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-mark manual ca-certificates > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 19:29:18 GMT
RUN set -eux; 	deluser node; 	rm -rf /home/node; 	groupadd --gid 1000 ghost; 	useradd --uid 1000 --gid 1000 --home-dir /home/ghost --no-create-home --shell /bin/bash ghost # buildkit
# Thu, 10 Dec 2026 19:29:18 GMT
ENV GHOST_INSTALL=/home/ghost
# Thu, 10 Dec 2026 19:29:18 GMT
ENV GHOST_CONTENT=/home/ghost/content
# Thu, 10 Dec 2026 19:29:18 GMT
ENV GHOST_VERSION=6.83.0
# Thu, 10 Dec 2026 19:29:18 GMT
ENV GHOST_SOURCE=https://github.com/TryGhost/Ghost/archive/refs/tags/v6.83.0.tar.gz
# Thu, 10 Dec 2026 19:29:18 GMT
ENV GHOST_SOURCE_SHA256=d78480d9e7001d768515e18bf78633001984bd7fe8875c906c54792efd418738
# Thu, 10 Dec 2026 19:29:18 GMT
ENV GHOST_THEME_SOURCE_VERSION=1.7.7
# Thu, 10 Dec 2026 19:29:18 GMT
ENV GHOST_THEME_SOURCE=https://github.com/TryGhost/Source/archive/refs/tags/v1.7.7.tar.gz
# Thu, 10 Dec 2026 19:29:18 GMT
ENV GHOST_THEME_SOURCE_SHA256=cac7a6b0406a73bf62333d53a4955eed88f7ec9713abffd62a974435bd815056
# Thu, 10 Dec 2026 19:30:20 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates wget; 		preBuild="$(find /root /tmp -mindepth 1 | sort)"; 	buildTmp="$(mktemp -d)"; 	mkdir "$buildTmp/home" "$buildTmp/tmp"; 	export HOME="$buildTmp/home" TMPDIR="$buildTmp/tmp" XDG_CACHE_HOME="$buildTmp/cache" XDG_DATA_HOME="$buildTmp/data" npm_config_cache="$buildTmp/npm"; 		npm install --global --prefix "$buildTmp/corepack" corepack@0.37.0; 	export PATH="$buildTmp/corepack/bin:$PATH"; 	corepack enable --install-directory "$buildTmp/corepack/bin"; 		src=/usr/src/ghost; 	mkdir -p "$src"; 	cd "$src"; 	wget -O ghost.tar.gz "$GHOST_SOURCE"; 	echo "$GHOST_SOURCE_SHA256  ghost.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file ghost.tar.gz --strip-components=1; 	rm ghost.tar.gz; 	[ "$(node -p 'require("./ghost/package.json").version')" = "$GHOST_VERSION" ]; 		themeDir='ghost/content/themes/source'; 	mkdir -p "$themeDir"; 	wget -O source.tar.gz "$GHOST_THEME_SOURCE"; 	echo "$GHOST_THEME_SOURCE_SHA256  source.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file source.tar.gz --strip-components=1 --directory "$themeDir"; 	rm source.tar.gz; 	[ "$(node -p 'require(process.argv[1]).version' "./$themeDir/package.json")" = "$GHOST_THEME_SOURCE_VERSION" ]; 		export pnpm_config_enable_global_virtual_store=false CI=true NX_NO_CLOUD=true NX_DAEMON=false NX_TUI=false HUSKY=0; 		pnpm install --frozen-lockfile --no-runtime; 		pnpm --filter-prod 'ghost^...' --recursive run build; 	pnpm --filter ghost run build:tsc; 	pnpm --filter ghost run build:assets; 	GHOST_BUILD_VERSION="$GHOST_VERSION" pnpm nx run @tryghost/admin:build; 	[ -f ghost/core/built/admin/index.html ]; 	[ -d ghost/core/built/embed-renderer ]; 		pnpm --filter ghost --config.inject-workspace-packages=true deploy --prod "$GHOST_INSTALL"; 		cd /; 	rm -rf "$src" "$buildTmp"; 		cd "$GHOST_INSTALL"; 	node scripts/prune.mts "$GHOST_INSTALL" --profile=image; 		ln -s config.production.json config.development.json; 		mv content content.orig; 	mkdir content; 	[ -f content.orig/themes/source/package.json ]; 		chown -R ghost:ghost "$GHOST_INSTALL"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		unset HOME TMPDIR; 	newTmp="$(find /tmp -mindepth 1 -maxdepth 1 | grep -vxF "$preBuild" || :)"; 	[ -z "$newTmp" ] || rm -rf $newTmp; 	leftovers="$(find /root /tmp -mindepth 1 | grep -vxF "$preBuild" || :)"; 	if [ -n "$leftovers" ]; then echo >&2 "error: the build left files behind:"; echo >&2 "$leftovers"; exit 1; fi; 		node --version; 	gosu ghost node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Thu, 10 Dec 2026 19:30:20 GMT
ENV NODE_ENV=production
# Thu, 10 Dec 2026 19:30:20 GMT
COPY --chown=ghost:ghost config.production.json /home/ghost/ # buildkit
# Thu, 10 Dec 2026 19:30:20 GMT
RUN set -eux; 	chmod 1777 "$GHOST_CONTENT"; 	cd "$GHOST_INSTALL"; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_VERSION" ]; 	node -e 'JSON.parse(require("fs").readFileSync("config.production.json"))'; 	[ "$(readlink -f config.development.json)" = "$GHOST_INSTALL/config.production.json" ] # buildkit
# Thu, 10 Dec 2026 19:30:20 GMT
WORKDIR /home/ghost
# Thu, 10 Dec 2026 19:30:20 GMT
VOLUME [/home/ghost/content]
# Thu, 10 Dec 2026 19:30:20 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 19:30:20 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 19:30:20 GMT
EXPOSE map[2368/tcp:{}]
# Thu, 10 Dec 2026 19:30:20 GMT
CMD ["node" "index.js"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6f7f5bb49fcfebe8508ca4d64985af88ee0a00a900231b56f20ab2884e38acd1`  
		Last Modified: Wed, 09 Dec 2026 17:24:59 GMT  
		Size: 3.3 KB (3308 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ee02a3b7c47c7722a7c9776c95f4d6bfe10d6da3a202709cf9b4d2bf9b4297f`  
		Last Modified: Wed, 09 Dec 2026 17:25:02 GMT  
		Size: 60.0 MB (59956244 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d164993d51b2b1a1190534ab2b501cdc94f208c0d1915fbc7ab35fcfcbf26b32`  
		Last Modified: Wed, 09 Dec 2026 17:24:59 GMT  
		Size: 443.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a39fabdde5a61973563777c05e1c50db8c5fc64411c751871d4efde207a1972a`  
		Last Modified: Thu, 10 Dec 2026 19:30:41 GMT  
		Size: 2.1 MB (2075443 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f795b9bfdb7aa80dd11359acb1784b4d8995ae5f1429dbc1959f9e38b4ae8ca5`  
		Last Modified: Thu, 10 Dec 2026 19:30:41 GMT  
		Size: 1.2 KB (1243 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ccf43de707f3a34d51af3c54617313325151e2e7ae44ef584b5cbfbd024830ec`  
		Last Modified: Thu, 10 Dec 2026 19:30:42 GMT  
		Size: 56.6 MB (56599215 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:21c848cf6be425456e3b18db783b08fde1c277d57355e44929987fbdcb75ec1c`  
		Last Modified: Thu, 10 Dec 2026 19:30:41 GMT  
		Size: 378.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:874daff06d032d10fcf9f3fe6413869a209f81d1a4837bd85b1334c02d001108`  
		Last Modified: Thu, 10 Dec 2026 19:30:42 GMT  
		Size: 148.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55de00855af68d636b1db4ed028d7ee6375aab41f72bafd8c59e558ccd3e25bd`  
		Last Modified: Thu, 10 Dec 2026 19:30:42 GMT  
		Size: 1.8 KB (1828 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:next` - unknown; unknown

```console
$ docker pull ghost@sha256:a8ea319fc8efa8cefadb3f962ae63c4478359170124be06e225216b7810c3432
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.6 MB (3606652 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3eeea1e27d3d3a54768fa422689fc39586f8487e2ba9f178baa4316d8930fd6b`

```dockerfile
```

-	Layers:
	-	`sha256:758e8853635bb62c89d7921587329bb45c16b555590962333d8176bda6751d3b`  
		Last Modified: Thu, 10 Dec 2026 19:30:41 GMT  
		Size: 3.6 MB (3562651 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6782547b7db27a61fffbbe53ecbf1c5de0a23e7aa2538bdd642a76e58861af6f`  
		Last Modified: Thu, 10 Dec 2026 19:30:41 GMT  
		Size: 44.0 KB (44001 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:next` - linux; arm64 variant v8

```console
$ docker pull ghost@sha256:d720e976dd0ddbeba33063627018a52b7c8729924cc0f378a0c085b1c3fbb6a0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **148.9 MB (148905080 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ac4e78859c01c88589fe1fdaab6fed5b2ba0e54768842cec697beb0780a9b9de`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Wed, 09 Dec 2026 17:23:29 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Wed, 09 Dec 2026 17:23:52 GMT
ENV NODE_VERSION=26.15.0
# Wed, 09 Dec 2026 17:23:52 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       s390x) ARCH='s390x' OPENSSL_ARCH='linux*-s390x';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:23:52 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 17:23:52 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 17:23:52 GMT
CMD ["node"]
# Thu, 10 Dec 2026 20:18:29 GMT
ENV GOSU_VERSION=1.19
# Thu, 10 Dec 2026 20:18:29 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-mark manual ca-certificates > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 20:18:29 GMT
RUN set -eux; 	deluser node; 	rm -rf /home/node; 	groupadd --gid 1000 ghost; 	useradd --uid 1000 --gid 1000 --home-dir /home/ghost --no-create-home --shell /bin/bash ghost # buildkit
# Thu, 10 Dec 2026 20:18:29 GMT
ENV GHOST_INSTALL=/home/ghost
# Thu, 10 Dec 2026 20:18:29 GMT
ENV GHOST_CONTENT=/home/ghost/content
# Thu, 10 Dec 2026 20:18:29 GMT
ENV GHOST_VERSION=6.83.0
# Thu, 10 Dec 2026 20:18:29 GMT
ENV GHOST_SOURCE=https://github.com/TryGhost/Ghost/archive/refs/tags/v6.83.0.tar.gz
# Thu, 10 Dec 2026 20:18:29 GMT
ENV GHOST_SOURCE_SHA256=d78480d9e7001d768515e18bf78633001984bd7fe8875c906c54792efd418738
# Thu, 10 Dec 2026 20:18:29 GMT
ENV GHOST_THEME_SOURCE_VERSION=1.7.7
# Thu, 10 Dec 2026 20:18:29 GMT
ENV GHOST_THEME_SOURCE=https://github.com/TryGhost/Source/archive/refs/tags/v1.7.7.tar.gz
# Thu, 10 Dec 2026 20:18:29 GMT
ENV GHOST_THEME_SOURCE_SHA256=cac7a6b0406a73bf62333d53a4955eed88f7ec9713abffd62a974435bd815056
# Thu, 10 Dec 2026 20:19:33 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates wget; 		preBuild="$(find /root /tmp -mindepth 1 | sort)"; 	buildTmp="$(mktemp -d)"; 	mkdir "$buildTmp/home" "$buildTmp/tmp"; 	export HOME="$buildTmp/home" TMPDIR="$buildTmp/tmp" XDG_CACHE_HOME="$buildTmp/cache" XDG_DATA_HOME="$buildTmp/data" npm_config_cache="$buildTmp/npm"; 		npm install --global --prefix "$buildTmp/corepack" corepack@0.37.0; 	export PATH="$buildTmp/corepack/bin:$PATH"; 	corepack enable --install-directory "$buildTmp/corepack/bin"; 		src=/usr/src/ghost; 	mkdir -p "$src"; 	cd "$src"; 	wget -O ghost.tar.gz "$GHOST_SOURCE"; 	echo "$GHOST_SOURCE_SHA256  ghost.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file ghost.tar.gz --strip-components=1; 	rm ghost.tar.gz; 	[ "$(node -p 'require("./ghost/package.json").version')" = "$GHOST_VERSION" ]; 		themeDir='ghost/content/themes/source'; 	mkdir -p "$themeDir"; 	wget -O source.tar.gz "$GHOST_THEME_SOURCE"; 	echo "$GHOST_THEME_SOURCE_SHA256  source.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file source.tar.gz --strip-components=1 --directory "$themeDir"; 	rm source.tar.gz; 	[ "$(node -p 'require(process.argv[1]).version' "./$themeDir/package.json")" = "$GHOST_THEME_SOURCE_VERSION" ]; 		export pnpm_config_enable_global_virtual_store=false CI=true NX_NO_CLOUD=true NX_DAEMON=false NX_TUI=false HUSKY=0; 		pnpm install --frozen-lockfile --no-runtime; 		pnpm --filter-prod 'ghost^...' --recursive run build; 	pnpm --filter ghost run build:tsc; 	pnpm --filter ghost run build:assets; 	GHOST_BUILD_VERSION="$GHOST_VERSION" pnpm nx run @tryghost/admin:build; 	[ -f ghost/core/built/admin/index.html ]; 	[ -d ghost/core/built/embed-renderer ]; 		pnpm --filter ghost --config.inject-workspace-packages=true deploy --prod "$GHOST_INSTALL"; 		cd /; 	rm -rf "$src" "$buildTmp"; 		cd "$GHOST_INSTALL"; 	node scripts/prune.mts "$GHOST_INSTALL" --profile=image; 		ln -s config.production.json config.development.json; 		mv content content.orig; 	mkdir content; 	[ -f content.orig/themes/source/package.json ]; 		chown -R ghost:ghost "$GHOST_INSTALL"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		unset HOME TMPDIR; 	newTmp="$(find /tmp -mindepth 1 -maxdepth 1 | grep -vxF "$preBuild" || :)"; 	[ -z "$newTmp" ] || rm -rf $newTmp; 	leftovers="$(find /root /tmp -mindepth 1 | grep -vxF "$preBuild" || :)"; 	if [ -n "$leftovers" ]; then echo >&2 "error: the build left files behind:"; echo >&2 "$leftovers"; exit 1; fi; 		node --version; 	gosu ghost node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Thu, 10 Dec 2026 20:19:33 GMT
ENV NODE_ENV=production
# Thu, 10 Dec 2026 20:19:33 GMT
COPY --chown=ghost:ghost config.production.json /home/ghost/ # buildkit
# Thu, 10 Dec 2026 20:19:33 GMT
RUN set -eux; 	chmod 1777 "$GHOST_CONTENT"; 	cd "$GHOST_INSTALL"; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_VERSION" ]; 	node -e 'JSON.parse(require("fs").readFileSync("config.production.json"))'; 	[ "$(readlink -f config.development.json)" = "$GHOST_INSTALL/config.production.json" ] # buildkit
# Thu, 10 Dec 2026 20:19:33 GMT
WORKDIR /home/ghost
# Thu, 10 Dec 2026 20:19:33 GMT
VOLUME [/home/ghost/content]
# Thu, 10 Dec 2026 20:19:33 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 20:19:33 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 20:19:33 GMT
EXPOSE map[2368/tcp:{}]
# Thu, 10 Dec 2026 20:19:33 GMT
CMD ["node" "index.js"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:428cea4ca6d1d895f3c950d70fc5f20ca1b2be9e5371cd363d2c88c206898740`  
		Last Modified: Wed, 09 Dec 2026 17:24:08 GMT  
		Size: 3.3 KB (3313 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a4f8f92a169592b4c21a3544f3bd0195be4414717abe09953fac5a3777636e9`  
		Last Modified: Wed, 09 Dec 2026 17:24:10 GMT  
		Size: 59.8 MB (59824380 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:01d87699a5baa01ed2059cd3b365e19cef7088139445c7c63ee15173308d7181`  
		Last Modified: Wed, 09 Dec 2026 17:24:08 GMT  
		Size: 446.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84a7627e016c1c120340abd1fd677752b84623b8ac955ac0309718dfc7af88ce`  
		Last Modified: Thu, 10 Dec 2026 20:19:59 GMT  
		Size: 2.0 MB (2010588 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7dcee769c45d06cbb99e98c45cd8efd8b2be491750916597a02b99657142c8e5`  
		Last Modified: Thu, 10 Dec 2026 20:19:59 GMT  
		Size: 1.2 KB (1243 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0778fdc1ab781fa0ea92557d79421b1a3db8d0e13edef98ae8b08ff7cba7c0b2`  
		Last Modified: Thu, 10 Dec 2026 20:20:01 GMT  
		Size: 56.9 MB (56864688 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:00c74e3f4ce78ac58ffeee17692213ab559268606522b3dcd619740d37448665`  
		Last Modified: Thu, 10 Dec 2026 20:19:59 GMT  
		Size: 378.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc6b99e8a1fe711990d2613df70b8513670c4921b90d26afa3d02de95395ca68`  
		Last Modified: Thu, 10 Dec 2026 20:20:00 GMT  
		Size: 147.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24113e048dc2cafe6ceca99579a876b032b9fbe5b3fadbf5e0ed09c7a5403d81`  
		Last Modified: Thu, 10 Dec 2026 20:20:00 GMT  
		Size: 1.8 KB (1831 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:next` - unknown; unknown

```console
$ docker pull ghost@sha256:e3466ccbe468b953390b598fe9f05f55bbb448cc9fd8165f3842837a117a2c3d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.6 MB (3607178 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2c5e3f79bc6de842db876e85f452c2614608c211ee3881690bfc748428ab4e3d`

```dockerfile
```

-	Layers:
	-	`sha256:d1633163145072fca2b88dd62a06611b17c25993f7ada34d340a86de2d05e0a3`  
		Last Modified: Thu, 10 Dec 2026 20:19:59 GMT  
		Size: 3.6 MB (3562980 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8e6e0837ea2f404070513d5549e25072689760e06227f786f6d8ca08f3877835`  
		Last Modified: Thu, 10 Dec 2026 20:19:59 GMT  
		Size: 44.2 KB (44198 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:next-alpine`

```console
$ docker pull ghost@sha256:9e32ab9c26edc6dd0c383a3e077620d9c34b606dfde27f95c4f624ce26452b3e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ghost:next-alpine` - linux; amd64

```console
$ docker pull ghost@sha256:212dc72e418750b94d01be9dfe72bd1f4ee41b5cee543f182611f50ed3b5d1b9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **120.4 MB (120431926 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1e15f141eda52b7a2d1eea333170745c5b4fd3e10542a1226312f26ea26fdfad`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","index.js"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Wed, 09 Dec 2026 17:24:06 GMT
ENV NODE_VERSION=26.15.0
# Wed, 09 Dec 2026 17:24:06 GMT
RUN addgroup -g 1000 node     && adduser -u 1000 -G node -s /bin/sh -D node     && apk add --no-cache         libatomic         libstdc++     && apk add --no-cache --virtual .build-deps         gnupg         curl     && ARCH= OPENSSL_ARCH='linux*' && alpineArch="$(apk --print-arch)"       && case "${alpineArch##*-}" in         x86_64) ARCH='x64' OPENSSL_ARCH=linux-x86_64;;         aarch64) OPENSSL_ARCH=linux-aarch64;;         *) echo "unsupported architecture"; exit 1 ;;       esac     && export GNUPGHOME="$(mktemp -d)"     && set -ex     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do         { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||         { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done   && if [ "$ARCH" = "x64" ]; then     curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && ln -s /usr/local/bin/node /usr/local/bin/nodejs;   else     echo "Building from source"     && apk add --no-cache --virtual .build-deps-full         binutils-gold         g++         gcc         libgcc         linux-headers         make         python3         py-setuptools         rust         cargo     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xf "node-v$NODE_VERSION.tar.xz"     && cd "node-v$NODE_VERSION"     && ./configure     && make -j$(getconf _NPROCESSORS_ONLN) V=     && make install     && apk del .build-deps-full     && cd ..     && rm -Rf "node-v$NODE_VERSION"     && rm "node-v$NODE_VERSION.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt;   fi   && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;   && apk del .build-deps   && node --version   && npm --version   && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:24:06 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 17:24:06 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 17:24:06 GMT
CMD ["node"]
# Thu, 10 Dec 2026 19:29:16 GMT
ENV GOSU_VERSION=1.19
# Thu, 10 Dec 2026 19:29:16 GMT
RUN set -eux; 	apk add --no-cache --virtual .gosu-deps ca-certificates dpkg gnupg; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 19:29:16 GMT
RUN set -eux; 	deluser node; 	rm -rf /home/node; 	addgroup -g 1000 ghost; 	adduser -u 1000 -G ghost -h /home/ghost -s /bin/sh -H -D ghost # buildkit
# Thu, 10 Dec 2026 19:29:16 GMT
ENV GHOST_INSTALL=/home/ghost
# Thu, 10 Dec 2026 19:29:16 GMT
ENV GHOST_CONTENT=/home/ghost/content
# Thu, 10 Dec 2026 19:29:16 GMT
ENV GHOST_VERSION=6.83.0
# Thu, 10 Dec 2026 19:29:16 GMT
ENV GHOST_SOURCE=https://github.com/TryGhost/Ghost/archive/refs/tags/v6.83.0.tar.gz
# Thu, 10 Dec 2026 19:29:16 GMT
ENV GHOST_SOURCE_SHA256=d78480d9e7001d768515e18bf78633001984bd7fe8875c906c54792efd418738
# Thu, 10 Dec 2026 19:29:16 GMT
ENV GHOST_THEME_SOURCE_VERSION=1.7.7
# Thu, 10 Dec 2026 19:29:16 GMT
ENV GHOST_THEME_SOURCE=https://github.com/TryGhost/Source/archive/refs/tags/v1.7.7.tar.gz
# Thu, 10 Dec 2026 19:29:16 GMT
ENV GHOST_THEME_SOURCE_SHA256=cac7a6b0406a73bf62333d53a4955eed88f7ec9713abffd62a974435bd815056
# Thu, 10 Dec 2026 19:30:08 GMT
RUN set -eux; 	preBuild="$(find /root /tmp -mindepth 1 | sort)"; 	buildTmp="$(mktemp -d)"; 	mkdir "$buildTmp/home" "$buildTmp/tmp"; 	export HOME="$buildTmp/home" TMPDIR="$buildTmp/tmp" XDG_CACHE_HOME="$buildTmp/cache" XDG_DATA_HOME="$buildTmp/data" npm_config_cache="$buildTmp/npm"; 		npm install --global --prefix "$buildTmp/corepack" corepack@0.37.0; 	export PATH="$buildTmp/corepack/bin:$PATH"; 	corepack enable --install-directory "$buildTmp/corepack/bin"; 		src=/usr/src/ghost; 	mkdir -p "$src"; 	cd "$src"; 	wget -O ghost.tar.gz "$GHOST_SOURCE"; 	echo "$GHOST_SOURCE_SHA256  ghost.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file ghost.tar.gz --strip-components=1; 	rm ghost.tar.gz; 	[ "$(node -p 'require("./ghost/package.json").version')" = "$GHOST_VERSION" ]; 		themeDir='ghost/content/themes/source'; 	mkdir -p "$themeDir"; 	wget -O source.tar.gz "$GHOST_THEME_SOURCE"; 	echo "$GHOST_THEME_SOURCE_SHA256  source.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file source.tar.gz --strip-components=1 --directory "$themeDir"; 	rm source.tar.gz; 	[ "$(node -p 'require(process.argv[1]).version' "./$themeDir/package.json")" = "$GHOST_THEME_SOURCE_VERSION" ]; 		export pnpm_config_enable_global_virtual_store=false CI=true NX_NO_CLOUD=true NX_DAEMON=false NX_TUI=false HUSKY=0; 		pnpm install --frozen-lockfile --no-runtime; 		pnpm --filter-prod 'ghost^...' --recursive run build; 	pnpm --filter ghost run build:tsc; 	pnpm --filter ghost run build:assets; 	GHOST_BUILD_VERSION="$GHOST_VERSION" pnpm nx run @tryghost/admin:build; 	[ -f ghost/core/built/admin/index.html ]; 	[ -d ghost/core/built/embed-renderer ]; 		pnpm --filter ghost --config.inject-workspace-packages=true deploy --prod "$GHOST_INSTALL"; 		cd /; 	rm -rf "$src" "$buildTmp"; 		cd "$GHOST_INSTALL"; 	node scripts/prune.mts "$GHOST_INSTALL" --profile=image; 		ln -s config.production.json config.development.json; 		mv content content.orig; 	mkdir content; 	[ -f content.orig/themes/source/package.json ]; 		chown -R ghost:ghost "$GHOST_INSTALL"; 		unset HOME TMPDIR; 	newTmp="$(find /tmp -mindepth 1 -maxdepth 1 | grep -vxF "$preBuild" || :)"; 	[ -z "$newTmp" ] || rm -rf $newTmp; 	leftovers="$(find /root /tmp -mindepth 1 | grep -vxF "$preBuild" || :)"; 	if [ -n "$leftovers" ]; then echo >&2 "error: the build left files behind:"; echo >&2 "$leftovers"; exit 1; fi; 		node --version; 	gosu ghost node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Thu, 10 Dec 2026 19:30:08 GMT
ENV NODE_ENV=production
# Thu, 10 Dec 2026 19:30:08 GMT
COPY --chown=ghost:ghost config.production.json /home/ghost/ # buildkit
# Thu, 10 Dec 2026 19:30:08 GMT
RUN set -eux; 	chmod 1777 "$GHOST_CONTENT"; 	cd "$GHOST_INSTALL"; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_VERSION" ]; 	node -e 'JSON.parse(require("fs").readFileSync("config.production.json"))'; 	[ "$(readlink -f config.development.json)" = "$GHOST_INSTALL/config.production.json" ] # buildkit
# Thu, 10 Dec 2026 19:30:08 GMT
WORKDIR /home/ghost
# Thu, 10 Dec 2026 19:30:08 GMT
VOLUME [/home/ghost/content]
# Thu, 10 Dec 2026 19:30:08 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 19:30:08 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 19:30:08 GMT
EXPOSE map[2368/tcp:{}]
# Thu, 10 Dec 2026 19:30:08 GMT
CMD ["node" "index.js"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4eddd44c54e8b76eeb3b86777e06e40afe6eb8bfe97a9a3008615f6e12095dc`  
		Last Modified: Wed, 09 Dec 2026 17:24:21 GMT  
		Size: 59.2 MB (59191923 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6d7c0bf830a5a1438a63954d3bdb82545ab103108b5ed1a516010af703dcba1`  
		Last Modified: Wed, 09 Dec 2026 17:24:19 GMT  
		Size: 442.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d771e9bb25ca60e418ac6a0ff88ea9572c9e96ae812e3107df927f502b129e2`  
		Last Modified: Thu, 10 Dec 2026 19:30:26 GMT  
		Size: 901.0 KB (900998 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de39220eae42f60313ba5350c3fcd0f50f42c6b3264f69b354a248dda353accd`  
		Last Modified: Thu, 10 Dec 2026 19:30:26 GMT  
		Size: 934.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f051fa408b802af46c4709d724a984d9687e9f2ac9a64981ac9a07b6d651edf7`  
		Last Modified: Thu, 10 Dec 2026 19:30:28 GMT  
		Size: 56.5 MB (56481572 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c49db44ac7d34471f29094492850bf32e25d90016a4427d2b7ce72a3cfe8fd3`  
		Last Modified: Thu, 10 Dec 2026 19:30:26 GMT  
		Size: 377.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a29df8da9227d4af47b6aef236967661dd9aea4e2c982b6eb317abcb8bcb1dbe`  
		Last Modified: Thu, 10 Dec 2026 19:30:27 GMT  
		Size: 149.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4719e1668523e38abb6fa13403d71c486393a70f215d4eb29022fe62f5fd6ab`  
		Last Modified: Thu, 10 Dec 2026 19:30:28 GMT  
		Size: 1.8 KB (1826 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:next-alpine` - unknown; unknown

```console
$ docker pull ghost@sha256:99fa27eb352ad61ea95b436880e0d14eb6d2d35646220ba4cf918c614c9452fc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.6 MB (1580097 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bcaf25ebf8e666803ed44be3d30508fb41c125727c0ea2a2cb487f7cd16bb032`

```dockerfile
```

-	Layers:
	-	`sha256:4c430f691e1d30bbdfb6d5db1a52176502bbb6117625f9e12558460d8aca6259`  
		Last Modified: Thu, 10 Dec 2026 19:30:26 GMT  
		Size: 1.5 MB (1539943 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:eaf3e8f8d82892cfac5c3afa99d3fcf14473bebf0f14d263f850380a5aa853f2`  
		Last Modified: Thu, 10 Dec 2026 19:30:26 GMT  
		Size: 40.2 KB (40154 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:next-alpine` - linux; arm64 variant v8

```console
$ docker pull ghost@sha256:a1bda2d8d403cd255b31fd8536cb2f7eefcc85ad40d0930bcbc9495549d98097
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **125.8 MB (125836704 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e488f814fa3d41cbf088ee0789c3fe5a3e86aacfa4c288db97eebe530c198990`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","index.js"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Wed, 09 Dec 2026 18:44:38 GMT
ENV NODE_VERSION=26.15.0
# Wed, 09 Dec 2026 18:44:38 GMT
RUN addgroup -g 1000 node     && adduser -u 1000 -G node -s /bin/sh -D node     && apk add --no-cache         libatomic         libstdc++     && apk add --no-cache --virtual .build-deps         gnupg         curl     && ARCH= OPENSSL_ARCH='linux*' && alpineArch="$(apk --print-arch)"       && case "${alpineArch##*-}" in         x86_64) ARCH='x64' OPENSSL_ARCH=linux-x86_64;;         aarch64) OPENSSL_ARCH=linux-aarch64;;         *) echo "unsupported architecture"; exit 1 ;;       esac     && export GNUPGHOME="$(mktemp -d)"     && set -ex     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do         { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||         { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done   && if [ "$ARCH" = "x64" ]; then     curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && ln -s /usr/local/bin/node /usr/local/bin/nodejs;   else     echo "Building from source"     && apk add --no-cache --virtual .build-deps-full         binutils-gold         g++         gcc         libgcc         linux-headers         make         python3         py-setuptools         rust         cargo     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xf "node-v$NODE_VERSION.tar.xz"     && cd "node-v$NODE_VERSION"     && ./configure     && make -j$(getconf _NPROCESSORS_ONLN) V=     && make install     && apk del .build-deps-full     && cd ..     && rm -Rf "node-v$NODE_VERSION"     && rm "node-v$NODE_VERSION.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt;   fi   && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;   && apk del .build-deps   && node --version   && npm --version   && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 18:44:38 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 18:44:38 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 18:44:38 GMT
CMD ["node"]
# Thu, 10 Dec 2026 20:18:24 GMT
ENV GOSU_VERSION=1.19
# Thu, 10 Dec 2026 20:18:24 GMT
RUN set -eux; 	apk add --no-cache --virtual .gosu-deps ca-certificates dpkg gnupg; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 20:18:24 GMT
RUN set -eux; 	deluser node; 	rm -rf /home/node; 	addgroup -g 1000 ghost; 	adduser -u 1000 -G ghost -h /home/ghost -s /bin/sh -H -D ghost # buildkit
# Thu, 10 Dec 2026 20:18:24 GMT
ENV GHOST_INSTALL=/home/ghost
# Thu, 10 Dec 2026 20:18:24 GMT
ENV GHOST_CONTENT=/home/ghost/content
# Thu, 10 Dec 2026 20:18:24 GMT
ENV GHOST_VERSION=6.83.0
# Thu, 10 Dec 2026 20:18:24 GMT
ENV GHOST_SOURCE=https://github.com/TryGhost/Ghost/archive/refs/tags/v6.83.0.tar.gz
# Thu, 10 Dec 2026 20:18:24 GMT
ENV GHOST_SOURCE_SHA256=d78480d9e7001d768515e18bf78633001984bd7fe8875c906c54792efd418738
# Thu, 10 Dec 2026 20:18:24 GMT
ENV GHOST_THEME_SOURCE_VERSION=1.7.7
# Thu, 10 Dec 2026 20:18:24 GMT
ENV GHOST_THEME_SOURCE=https://github.com/TryGhost/Source/archive/refs/tags/v1.7.7.tar.gz
# Thu, 10 Dec 2026 20:18:24 GMT
ENV GHOST_THEME_SOURCE_SHA256=cac7a6b0406a73bf62333d53a4955eed88f7ec9713abffd62a974435bd815056
# Thu, 10 Dec 2026 20:19:23 GMT
RUN set -eux; 	preBuild="$(find /root /tmp -mindepth 1 | sort)"; 	buildTmp="$(mktemp -d)"; 	mkdir "$buildTmp/home" "$buildTmp/tmp"; 	export HOME="$buildTmp/home" TMPDIR="$buildTmp/tmp" XDG_CACHE_HOME="$buildTmp/cache" XDG_DATA_HOME="$buildTmp/data" npm_config_cache="$buildTmp/npm"; 		npm install --global --prefix "$buildTmp/corepack" corepack@0.37.0; 	export PATH="$buildTmp/corepack/bin:$PATH"; 	corepack enable --install-directory "$buildTmp/corepack/bin"; 		src=/usr/src/ghost; 	mkdir -p "$src"; 	cd "$src"; 	wget -O ghost.tar.gz "$GHOST_SOURCE"; 	echo "$GHOST_SOURCE_SHA256  ghost.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file ghost.tar.gz --strip-components=1; 	rm ghost.tar.gz; 	[ "$(node -p 'require("./ghost/package.json").version')" = "$GHOST_VERSION" ]; 		themeDir='ghost/content/themes/source'; 	mkdir -p "$themeDir"; 	wget -O source.tar.gz "$GHOST_THEME_SOURCE"; 	echo "$GHOST_THEME_SOURCE_SHA256  source.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file source.tar.gz --strip-components=1 --directory "$themeDir"; 	rm source.tar.gz; 	[ "$(node -p 'require(process.argv[1]).version' "./$themeDir/package.json")" = "$GHOST_THEME_SOURCE_VERSION" ]; 		export pnpm_config_enable_global_virtual_store=false CI=true NX_NO_CLOUD=true NX_DAEMON=false NX_TUI=false HUSKY=0; 		pnpm install --frozen-lockfile --no-runtime; 		pnpm --filter-prod 'ghost^...' --recursive run build; 	pnpm --filter ghost run build:tsc; 	pnpm --filter ghost run build:assets; 	GHOST_BUILD_VERSION="$GHOST_VERSION" pnpm nx run @tryghost/admin:build; 	[ -f ghost/core/built/admin/index.html ]; 	[ -d ghost/core/built/embed-renderer ]; 		pnpm --filter ghost --config.inject-workspace-packages=true deploy --prod "$GHOST_INSTALL"; 		cd /; 	rm -rf "$src" "$buildTmp"; 		cd "$GHOST_INSTALL"; 	node scripts/prune.mts "$GHOST_INSTALL" --profile=image; 		ln -s config.production.json config.development.json; 		mv content content.orig; 	mkdir content; 	[ -f content.orig/themes/source/package.json ]; 		chown -R ghost:ghost "$GHOST_INSTALL"; 		unset HOME TMPDIR; 	newTmp="$(find /tmp -mindepth 1 -maxdepth 1 | grep -vxF "$preBuild" || :)"; 	[ -z "$newTmp" ] || rm -rf $newTmp; 	leftovers="$(find /root /tmp -mindepth 1 | grep -vxF "$preBuild" || :)"; 	if [ -n "$leftovers" ]; then echo >&2 "error: the build left files behind:"; echo >&2 "$leftovers"; exit 1; fi; 		node --version; 	gosu ghost node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Thu, 10 Dec 2026 20:19:23 GMT
ENV NODE_ENV=production
# Thu, 10 Dec 2026 20:19:24 GMT
COPY --chown=ghost:ghost config.production.json /home/ghost/ # buildkit
# Thu, 10 Dec 2026 20:19:24 GMT
RUN set -eux; 	chmod 1777 "$GHOST_CONTENT"; 	cd "$GHOST_INSTALL"; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_VERSION" ]; 	node -e 'JSON.parse(require("fs").readFileSync("config.production.json"))'; 	[ "$(readlink -f config.development.json)" = "$GHOST_INSTALL/config.production.json" ] # buildkit
# Thu, 10 Dec 2026 20:19:24 GMT
WORKDIR /home/ghost
# Thu, 10 Dec 2026 20:19:24 GMT
VOLUME [/home/ghost/content]
# Thu, 10 Dec 2026 20:19:24 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 20:19:24 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 20:19:24 GMT
EXPOSE map[2368/tcp:{}]
# Thu, 10 Dec 2026 20:19:24 GMT
CMD ["node" "index.js"]
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d3dc208ba784127c1569d245df1d3fb3d38dc9176b3b9ee7b20083a50438364`  
		Last Modified: Wed, 09 Dec 2026 18:44:57 GMT  
		Size: 63.8 MB (63836640 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff88c14cc433b5594d7e27ac4a744c04a759fc63cf24ce98d32cdab996c02e7b`  
		Last Modified: Wed, 09 Dec 2026 18:44:54 GMT  
		Size: 445.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c116d6912d46f935d4912a827b359a45c2c823ba32b15a4543a53ea5a399727e`  
		Last Modified: Thu, 10 Dec 2026 20:19:46 GMT  
		Size: 853.8 KB (853758 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c3b090c419e9a99ce916ab21e29d6038dc9e4af81663f0097eea658c2cfe9433`  
		Last Modified: Thu, 10 Dec 2026 20:19:46 GMT  
		Size: 935.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5b48d379acd8ce6a7c144a1839cea99df62d7da0ce162b7809b947e6dc17632`  
		Last Modified: Thu, 10 Dec 2026 20:19:48 GMT  
		Size: 57.0 MB (56951945 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:853c3f6c31a2cdfcc0092a9ec0ef3afbbad71139d0130ed1f413bfe68b39d387`  
		Last Modified: Thu, 10 Dec 2026 20:19:46 GMT  
		Size: 378.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:50f1e6f9acef9902f6647674310859918ed4ba1b2789f6ab8227e8afd571efea`  
		Last Modified: Thu, 10 Dec 2026 20:19:48 GMT  
		Size: 148.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ae4932100702ffb57be7a30838d9d68ce53ad7f72980760115bb7aaeaa965a04`  
		Last Modified: Thu, 10 Dec 2026 20:19:48 GMT  
		Size: 1.8 KB (1828 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:next-alpine` - unknown; unknown

```console
$ docker pull ghost@sha256:0b90ef05c8fa91f1fcac6c90cda6e72cc5dab4ee36474ee5db147e9e1d70bc25
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.6 MB (1579778 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fd4bd2fb1eef6d15a167baf8aae231331bcd59f91728479ea71b66562b7ac756`

```dockerfile
```

-	Layers:
	-	`sha256:f94c43b416a358a7b73616c942de26846a6ff5bd58dd49ded82aa947d3ecd59a`  
		Last Modified: Thu, 10 Dec 2026 20:19:46 GMT  
		Size: 1.5 MB (1539427 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:104ee735375f24c14db001d05c6a64249deb92b9cab16f103d2c6cec42931185`  
		Last Modified: Thu, 10 Dec 2026 20:19:46 GMT  
		Size: 40.4 KB (40351 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:next-alpine3.24`

```console
$ docker pull ghost@sha256:9e32ab9c26edc6dd0c383a3e077620d9c34b606dfde27f95c4f624ce26452b3e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ghost:next-alpine3.24` - linux; amd64

```console
$ docker pull ghost@sha256:212dc72e418750b94d01be9dfe72bd1f4ee41b5cee543f182611f50ed3b5d1b9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **120.4 MB (120431926 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1e15f141eda52b7a2d1eea333170745c5b4fd3e10542a1226312f26ea26fdfad`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","index.js"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Wed, 09 Dec 2026 17:24:06 GMT
ENV NODE_VERSION=26.15.0
# Wed, 09 Dec 2026 17:24:06 GMT
RUN addgroup -g 1000 node     && adduser -u 1000 -G node -s /bin/sh -D node     && apk add --no-cache         libatomic         libstdc++     && apk add --no-cache --virtual .build-deps         gnupg         curl     && ARCH= OPENSSL_ARCH='linux*' && alpineArch="$(apk --print-arch)"       && case "${alpineArch##*-}" in         x86_64) ARCH='x64' OPENSSL_ARCH=linux-x86_64;;         aarch64) OPENSSL_ARCH=linux-aarch64;;         *) echo "unsupported architecture"; exit 1 ;;       esac     && export GNUPGHOME="$(mktemp -d)"     && set -ex     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do         { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||         { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done   && if [ "$ARCH" = "x64" ]; then     curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && ln -s /usr/local/bin/node /usr/local/bin/nodejs;   else     echo "Building from source"     && apk add --no-cache --virtual .build-deps-full         binutils-gold         g++         gcc         libgcc         linux-headers         make         python3         py-setuptools         rust         cargo     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xf "node-v$NODE_VERSION.tar.xz"     && cd "node-v$NODE_VERSION"     && ./configure     && make -j$(getconf _NPROCESSORS_ONLN) V=     && make install     && apk del .build-deps-full     && cd ..     && rm -Rf "node-v$NODE_VERSION"     && rm "node-v$NODE_VERSION.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt;   fi   && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;   && apk del .build-deps   && node --version   && npm --version   && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:24:06 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 17:24:06 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 17:24:06 GMT
CMD ["node"]
# Thu, 10 Dec 2026 19:29:16 GMT
ENV GOSU_VERSION=1.19
# Thu, 10 Dec 2026 19:29:16 GMT
RUN set -eux; 	apk add --no-cache --virtual .gosu-deps ca-certificates dpkg gnupg; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 19:29:16 GMT
RUN set -eux; 	deluser node; 	rm -rf /home/node; 	addgroup -g 1000 ghost; 	adduser -u 1000 -G ghost -h /home/ghost -s /bin/sh -H -D ghost # buildkit
# Thu, 10 Dec 2026 19:29:16 GMT
ENV GHOST_INSTALL=/home/ghost
# Thu, 10 Dec 2026 19:29:16 GMT
ENV GHOST_CONTENT=/home/ghost/content
# Thu, 10 Dec 2026 19:29:16 GMT
ENV GHOST_VERSION=6.83.0
# Thu, 10 Dec 2026 19:29:16 GMT
ENV GHOST_SOURCE=https://github.com/TryGhost/Ghost/archive/refs/tags/v6.83.0.tar.gz
# Thu, 10 Dec 2026 19:29:16 GMT
ENV GHOST_SOURCE_SHA256=d78480d9e7001d768515e18bf78633001984bd7fe8875c906c54792efd418738
# Thu, 10 Dec 2026 19:29:16 GMT
ENV GHOST_THEME_SOURCE_VERSION=1.7.7
# Thu, 10 Dec 2026 19:29:16 GMT
ENV GHOST_THEME_SOURCE=https://github.com/TryGhost/Source/archive/refs/tags/v1.7.7.tar.gz
# Thu, 10 Dec 2026 19:29:16 GMT
ENV GHOST_THEME_SOURCE_SHA256=cac7a6b0406a73bf62333d53a4955eed88f7ec9713abffd62a974435bd815056
# Thu, 10 Dec 2026 19:30:08 GMT
RUN set -eux; 	preBuild="$(find /root /tmp -mindepth 1 | sort)"; 	buildTmp="$(mktemp -d)"; 	mkdir "$buildTmp/home" "$buildTmp/tmp"; 	export HOME="$buildTmp/home" TMPDIR="$buildTmp/tmp" XDG_CACHE_HOME="$buildTmp/cache" XDG_DATA_HOME="$buildTmp/data" npm_config_cache="$buildTmp/npm"; 		npm install --global --prefix "$buildTmp/corepack" corepack@0.37.0; 	export PATH="$buildTmp/corepack/bin:$PATH"; 	corepack enable --install-directory "$buildTmp/corepack/bin"; 		src=/usr/src/ghost; 	mkdir -p "$src"; 	cd "$src"; 	wget -O ghost.tar.gz "$GHOST_SOURCE"; 	echo "$GHOST_SOURCE_SHA256  ghost.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file ghost.tar.gz --strip-components=1; 	rm ghost.tar.gz; 	[ "$(node -p 'require("./ghost/package.json").version')" = "$GHOST_VERSION" ]; 		themeDir='ghost/content/themes/source'; 	mkdir -p "$themeDir"; 	wget -O source.tar.gz "$GHOST_THEME_SOURCE"; 	echo "$GHOST_THEME_SOURCE_SHA256  source.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file source.tar.gz --strip-components=1 --directory "$themeDir"; 	rm source.tar.gz; 	[ "$(node -p 'require(process.argv[1]).version' "./$themeDir/package.json")" = "$GHOST_THEME_SOURCE_VERSION" ]; 		export pnpm_config_enable_global_virtual_store=false CI=true NX_NO_CLOUD=true NX_DAEMON=false NX_TUI=false HUSKY=0; 		pnpm install --frozen-lockfile --no-runtime; 		pnpm --filter-prod 'ghost^...' --recursive run build; 	pnpm --filter ghost run build:tsc; 	pnpm --filter ghost run build:assets; 	GHOST_BUILD_VERSION="$GHOST_VERSION" pnpm nx run @tryghost/admin:build; 	[ -f ghost/core/built/admin/index.html ]; 	[ -d ghost/core/built/embed-renderer ]; 		pnpm --filter ghost --config.inject-workspace-packages=true deploy --prod "$GHOST_INSTALL"; 		cd /; 	rm -rf "$src" "$buildTmp"; 		cd "$GHOST_INSTALL"; 	node scripts/prune.mts "$GHOST_INSTALL" --profile=image; 		ln -s config.production.json config.development.json; 		mv content content.orig; 	mkdir content; 	[ -f content.orig/themes/source/package.json ]; 		chown -R ghost:ghost "$GHOST_INSTALL"; 		unset HOME TMPDIR; 	newTmp="$(find /tmp -mindepth 1 -maxdepth 1 | grep -vxF "$preBuild" || :)"; 	[ -z "$newTmp" ] || rm -rf $newTmp; 	leftovers="$(find /root /tmp -mindepth 1 | grep -vxF "$preBuild" || :)"; 	if [ -n "$leftovers" ]; then echo >&2 "error: the build left files behind:"; echo >&2 "$leftovers"; exit 1; fi; 		node --version; 	gosu ghost node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Thu, 10 Dec 2026 19:30:08 GMT
ENV NODE_ENV=production
# Thu, 10 Dec 2026 19:30:08 GMT
COPY --chown=ghost:ghost config.production.json /home/ghost/ # buildkit
# Thu, 10 Dec 2026 19:30:08 GMT
RUN set -eux; 	chmod 1777 "$GHOST_CONTENT"; 	cd "$GHOST_INSTALL"; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_VERSION" ]; 	node -e 'JSON.parse(require("fs").readFileSync("config.production.json"))'; 	[ "$(readlink -f config.development.json)" = "$GHOST_INSTALL/config.production.json" ] # buildkit
# Thu, 10 Dec 2026 19:30:08 GMT
WORKDIR /home/ghost
# Thu, 10 Dec 2026 19:30:08 GMT
VOLUME [/home/ghost/content]
# Thu, 10 Dec 2026 19:30:08 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 19:30:08 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 19:30:08 GMT
EXPOSE map[2368/tcp:{}]
# Thu, 10 Dec 2026 19:30:08 GMT
CMD ["node" "index.js"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4eddd44c54e8b76eeb3b86777e06e40afe6eb8bfe97a9a3008615f6e12095dc`  
		Last Modified: Wed, 09 Dec 2026 17:24:21 GMT  
		Size: 59.2 MB (59191923 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6d7c0bf830a5a1438a63954d3bdb82545ab103108b5ed1a516010af703dcba1`  
		Last Modified: Wed, 09 Dec 2026 17:24:19 GMT  
		Size: 442.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d771e9bb25ca60e418ac6a0ff88ea9572c9e96ae812e3107df927f502b129e2`  
		Last Modified: Thu, 10 Dec 2026 19:30:26 GMT  
		Size: 901.0 KB (900998 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de39220eae42f60313ba5350c3fcd0f50f42c6b3264f69b354a248dda353accd`  
		Last Modified: Thu, 10 Dec 2026 19:30:26 GMT  
		Size: 934.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f051fa408b802af46c4709d724a984d9687e9f2ac9a64981ac9a07b6d651edf7`  
		Last Modified: Thu, 10 Dec 2026 19:30:28 GMT  
		Size: 56.5 MB (56481572 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c49db44ac7d34471f29094492850bf32e25d90016a4427d2b7ce72a3cfe8fd3`  
		Last Modified: Thu, 10 Dec 2026 19:30:26 GMT  
		Size: 377.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a29df8da9227d4af47b6aef236967661dd9aea4e2c982b6eb317abcb8bcb1dbe`  
		Last Modified: Thu, 10 Dec 2026 19:30:27 GMT  
		Size: 149.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4719e1668523e38abb6fa13403d71c486393a70f215d4eb29022fe62f5fd6ab`  
		Last Modified: Thu, 10 Dec 2026 19:30:28 GMT  
		Size: 1.8 KB (1826 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:next-alpine3.24` - unknown; unknown

```console
$ docker pull ghost@sha256:99fa27eb352ad61ea95b436880e0d14eb6d2d35646220ba4cf918c614c9452fc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.6 MB (1580097 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bcaf25ebf8e666803ed44be3d30508fb41c125727c0ea2a2cb487f7cd16bb032`

```dockerfile
```

-	Layers:
	-	`sha256:4c430f691e1d30bbdfb6d5db1a52176502bbb6117625f9e12558460d8aca6259`  
		Last Modified: Thu, 10 Dec 2026 19:30:26 GMT  
		Size: 1.5 MB (1539943 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:eaf3e8f8d82892cfac5c3afa99d3fcf14473bebf0f14d263f850380a5aa853f2`  
		Last Modified: Thu, 10 Dec 2026 19:30:26 GMT  
		Size: 40.2 KB (40154 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:next-alpine3.24` - linux; arm64 variant v8

```console
$ docker pull ghost@sha256:a1bda2d8d403cd255b31fd8536cb2f7eefcc85ad40d0930bcbc9495549d98097
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **125.8 MB (125836704 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e488f814fa3d41cbf088ee0789c3fe5a3e86aacfa4c288db97eebe530c198990`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","index.js"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Wed, 09 Dec 2026 18:44:38 GMT
ENV NODE_VERSION=26.15.0
# Wed, 09 Dec 2026 18:44:38 GMT
RUN addgroup -g 1000 node     && adduser -u 1000 -G node -s /bin/sh -D node     && apk add --no-cache         libatomic         libstdc++     && apk add --no-cache --virtual .build-deps         gnupg         curl     && ARCH= OPENSSL_ARCH='linux*' && alpineArch="$(apk --print-arch)"       && case "${alpineArch##*-}" in         x86_64) ARCH='x64' OPENSSL_ARCH=linux-x86_64;;         aarch64) OPENSSL_ARCH=linux-aarch64;;         *) echo "unsupported architecture"; exit 1 ;;       esac     && export GNUPGHOME="$(mktemp -d)"     && set -ex     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do         { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||         { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done   && if [ "$ARCH" = "x64" ]; then     curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && ln -s /usr/local/bin/node /usr/local/bin/nodejs;   else     echo "Building from source"     && apk add --no-cache --virtual .build-deps-full         binutils-gold         g++         gcc         libgcc         linux-headers         make         python3         py-setuptools         rust         cargo     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xf "node-v$NODE_VERSION.tar.xz"     && cd "node-v$NODE_VERSION"     && ./configure     && make -j$(getconf _NPROCESSORS_ONLN) V=     && make install     && apk del .build-deps-full     && cd ..     && rm -Rf "node-v$NODE_VERSION"     && rm "node-v$NODE_VERSION.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt;   fi   && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;   && apk del .build-deps   && node --version   && npm --version   && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 18:44:38 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 18:44:38 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 18:44:38 GMT
CMD ["node"]
# Thu, 10 Dec 2026 20:18:24 GMT
ENV GOSU_VERSION=1.19
# Thu, 10 Dec 2026 20:18:24 GMT
RUN set -eux; 	apk add --no-cache --virtual .gosu-deps ca-certificates dpkg gnupg; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 20:18:24 GMT
RUN set -eux; 	deluser node; 	rm -rf /home/node; 	addgroup -g 1000 ghost; 	adduser -u 1000 -G ghost -h /home/ghost -s /bin/sh -H -D ghost # buildkit
# Thu, 10 Dec 2026 20:18:24 GMT
ENV GHOST_INSTALL=/home/ghost
# Thu, 10 Dec 2026 20:18:24 GMT
ENV GHOST_CONTENT=/home/ghost/content
# Thu, 10 Dec 2026 20:18:24 GMT
ENV GHOST_VERSION=6.83.0
# Thu, 10 Dec 2026 20:18:24 GMT
ENV GHOST_SOURCE=https://github.com/TryGhost/Ghost/archive/refs/tags/v6.83.0.tar.gz
# Thu, 10 Dec 2026 20:18:24 GMT
ENV GHOST_SOURCE_SHA256=d78480d9e7001d768515e18bf78633001984bd7fe8875c906c54792efd418738
# Thu, 10 Dec 2026 20:18:24 GMT
ENV GHOST_THEME_SOURCE_VERSION=1.7.7
# Thu, 10 Dec 2026 20:18:24 GMT
ENV GHOST_THEME_SOURCE=https://github.com/TryGhost/Source/archive/refs/tags/v1.7.7.tar.gz
# Thu, 10 Dec 2026 20:18:24 GMT
ENV GHOST_THEME_SOURCE_SHA256=cac7a6b0406a73bf62333d53a4955eed88f7ec9713abffd62a974435bd815056
# Thu, 10 Dec 2026 20:19:23 GMT
RUN set -eux; 	preBuild="$(find /root /tmp -mindepth 1 | sort)"; 	buildTmp="$(mktemp -d)"; 	mkdir "$buildTmp/home" "$buildTmp/tmp"; 	export HOME="$buildTmp/home" TMPDIR="$buildTmp/tmp" XDG_CACHE_HOME="$buildTmp/cache" XDG_DATA_HOME="$buildTmp/data" npm_config_cache="$buildTmp/npm"; 		npm install --global --prefix "$buildTmp/corepack" corepack@0.37.0; 	export PATH="$buildTmp/corepack/bin:$PATH"; 	corepack enable --install-directory "$buildTmp/corepack/bin"; 		src=/usr/src/ghost; 	mkdir -p "$src"; 	cd "$src"; 	wget -O ghost.tar.gz "$GHOST_SOURCE"; 	echo "$GHOST_SOURCE_SHA256  ghost.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file ghost.tar.gz --strip-components=1; 	rm ghost.tar.gz; 	[ "$(node -p 'require("./ghost/package.json").version')" = "$GHOST_VERSION" ]; 		themeDir='ghost/content/themes/source'; 	mkdir -p "$themeDir"; 	wget -O source.tar.gz "$GHOST_THEME_SOURCE"; 	echo "$GHOST_THEME_SOURCE_SHA256  source.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file source.tar.gz --strip-components=1 --directory "$themeDir"; 	rm source.tar.gz; 	[ "$(node -p 'require(process.argv[1]).version' "./$themeDir/package.json")" = "$GHOST_THEME_SOURCE_VERSION" ]; 		export pnpm_config_enable_global_virtual_store=false CI=true NX_NO_CLOUD=true NX_DAEMON=false NX_TUI=false HUSKY=0; 		pnpm install --frozen-lockfile --no-runtime; 		pnpm --filter-prod 'ghost^...' --recursive run build; 	pnpm --filter ghost run build:tsc; 	pnpm --filter ghost run build:assets; 	GHOST_BUILD_VERSION="$GHOST_VERSION" pnpm nx run @tryghost/admin:build; 	[ -f ghost/core/built/admin/index.html ]; 	[ -d ghost/core/built/embed-renderer ]; 		pnpm --filter ghost --config.inject-workspace-packages=true deploy --prod "$GHOST_INSTALL"; 		cd /; 	rm -rf "$src" "$buildTmp"; 		cd "$GHOST_INSTALL"; 	node scripts/prune.mts "$GHOST_INSTALL" --profile=image; 		ln -s config.production.json config.development.json; 		mv content content.orig; 	mkdir content; 	[ -f content.orig/themes/source/package.json ]; 		chown -R ghost:ghost "$GHOST_INSTALL"; 		unset HOME TMPDIR; 	newTmp="$(find /tmp -mindepth 1 -maxdepth 1 | grep -vxF "$preBuild" || :)"; 	[ -z "$newTmp" ] || rm -rf $newTmp; 	leftovers="$(find /root /tmp -mindepth 1 | grep -vxF "$preBuild" || :)"; 	if [ -n "$leftovers" ]; then echo >&2 "error: the build left files behind:"; echo >&2 "$leftovers"; exit 1; fi; 		node --version; 	gosu ghost node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Thu, 10 Dec 2026 20:19:23 GMT
ENV NODE_ENV=production
# Thu, 10 Dec 2026 20:19:24 GMT
COPY --chown=ghost:ghost config.production.json /home/ghost/ # buildkit
# Thu, 10 Dec 2026 20:19:24 GMT
RUN set -eux; 	chmod 1777 "$GHOST_CONTENT"; 	cd "$GHOST_INSTALL"; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_VERSION" ]; 	node -e 'JSON.parse(require("fs").readFileSync("config.production.json"))'; 	[ "$(readlink -f config.development.json)" = "$GHOST_INSTALL/config.production.json" ] # buildkit
# Thu, 10 Dec 2026 20:19:24 GMT
WORKDIR /home/ghost
# Thu, 10 Dec 2026 20:19:24 GMT
VOLUME [/home/ghost/content]
# Thu, 10 Dec 2026 20:19:24 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 20:19:24 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 20:19:24 GMT
EXPOSE map[2368/tcp:{}]
# Thu, 10 Dec 2026 20:19:24 GMT
CMD ["node" "index.js"]
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d3dc208ba784127c1569d245df1d3fb3d38dc9176b3b9ee7b20083a50438364`  
		Last Modified: Wed, 09 Dec 2026 18:44:57 GMT  
		Size: 63.8 MB (63836640 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff88c14cc433b5594d7e27ac4a744c04a759fc63cf24ce98d32cdab996c02e7b`  
		Last Modified: Wed, 09 Dec 2026 18:44:54 GMT  
		Size: 445.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c116d6912d46f935d4912a827b359a45c2c823ba32b15a4543a53ea5a399727e`  
		Last Modified: Thu, 10 Dec 2026 20:19:46 GMT  
		Size: 853.8 KB (853758 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c3b090c419e9a99ce916ab21e29d6038dc9e4af81663f0097eea658c2cfe9433`  
		Last Modified: Thu, 10 Dec 2026 20:19:46 GMT  
		Size: 935.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5b48d379acd8ce6a7c144a1839cea99df62d7da0ce162b7809b947e6dc17632`  
		Last Modified: Thu, 10 Dec 2026 20:19:48 GMT  
		Size: 57.0 MB (56951945 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:853c3f6c31a2cdfcc0092a9ec0ef3afbbad71139d0130ed1f413bfe68b39d387`  
		Last Modified: Thu, 10 Dec 2026 20:19:46 GMT  
		Size: 378.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:50f1e6f9acef9902f6647674310859918ed4ba1b2789f6ab8227e8afd571efea`  
		Last Modified: Thu, 10 Dec 2026 20:19:48 GMT  
		Size: 148.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ae4932100702ffb57be7a30838d9d68ce53ad7f72980760115bb7aaeaa965a04`  
		Last Modified: Thu, 10 Dec 2026 20:19:48 GMT  
		Size: 1.8 KB (1828 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:next-alpine3.24` - unknown; unknown

```console
$ docker pull ghost@sha256:0b90ef05c8fa91f1fcac6c90cda6e72cc5dab4ee36474ee5db147e9e1d70bc25
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.6 MB (1579778 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fd4bd2fb1eef6d15a167baf8aae231331bcd59f91728479ea71b66562b7ac756`

```dockerfile
```

-	Layers:
	-	`sha256:f94c43b416a358a7b73616c942de26846a6ff5bd58dd49ded82aa947d3ecd59a`  
		Last Modified: Thu, 10 Dec 2026 20:19:46 GMT  
		Size: 1.5 MB (1539427 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:104ee735375f24c14db001d05c6a64249deb92b9cab16f103d2c6cec42931185`  
		Last Modified: Thu, 10 Dec 2026 20:19:46 GMT  
		Size: 40.4 KB (40351 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:next-trixie`

```console
$ docker pull ghost@sha256:f0ae7d6f2898fcfa8db882b7f3ac5a2bf40e1744d00d158f790995fdcd32384d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ghost:next-trixie` - linux; amd64

```console
$ docker pull ghost@sha256:6a4f5f8e86282ad7004c34e1d7cb4054df89db01a12b40e5b2048ac1d76ca2a2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **148.5 MB (148480464 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c7aef83a32da4f99a3c7ababffb1ee607421535560967cf3d90e86474d369b70`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Wed, 09 Dec 2026 17:24:22 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Wed, 09 Dec 2026 17:24:44 GMT
ENV NODE_VERSION=26.15.0
# Wed, 09 Dec 2026 17:24:44 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       s390x) ARCH='s390x' OPENSSL_ARCH='linux*-s390x';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:24:44 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 17:24:44 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 17:24:44 GMT
CMD ["node"]
# Thu, 10 Dec 2026 19:29:18 GMT
ENV GOSU_VERSION=1.19
# Thu, 10 Dec 2026 19:29:18 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-mark manual ca-certificates > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 19:29:18 GMT
RUN set -eux; 	deluser node; 	rm -rf /home/node; 	groupadd --gid 1000 ghost; 	useradd --uid 1000 --gid 1000 --home-dir /home/ghost --no-create-home --shell /bin/bash ghost # buildkit
# Thu, 10 Dec 2026 19:29:18 GMT
ENV GHOST_INSTALL=/home/ghost
# Thu, 10 Dec 2026 19:29:18 GMT
ENV GHOST_CONTENT=/home/ghost/content
# Thu, 10 Dec 2026 19:29:18 GMT
ENV GHOST_VERSION=6.83.0
# Thu, 10 Dec 2026 19:29:18 GMT
ENV GHOST_SOURCE=https://github.com/TryGhost/Ghost/archive/refs/tags/v6.83.0.tar.gz
# Thu, 10 Dec 2026 19:29:18 GMT
ENV GHOST_SOURCE_SHA256=d78480d9e7001d768515e18bf78633001984bd7fe8875c906c54792efd418738
# Thu, 10 Dec 2026 19:29:18 GMT
ENV GHOST_THEME_SOURCE_VERSION=1.7.7
# Thu, 10 Dec 2026 19:29:18 GMT
ENV GHOST_THEME_SOURCE=https://github.com/TryGhost/Source/archive/refs/tags/v1.7.7.tar.gz
# Thu, 10 Dec 2026 19:29:18 GMT
ENV GHOST_THEME_SOURCE_SHA256=cac7a6b0406a73bf62333d53a4955eed88f7ec9713abffd62a974435bd815056
# Thu, 10 Dec 2026 19:30:20 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates wget; 		preBuild="$(find /root /tmp -mindepth 1 | sort)"; 	buildTmp="$(mktemp -d)"; 	mkdir "$buildTmp/home" "$buildTmp/tmp"; 	export HOME="$buildTmp/home" TMPDIR="$buildTmp/tmp" XDG_CACHE_HOME="$buildTmp/cache" XDG_DATA_HOME="$buildTmp/data" npm_config_cache="$buildTmp/npm"; 		npm install --global --prefix "$buildTmp/corepack" corepack@0.37.0; 	export PATH="$buildTmp/corepack/bin:$PATH"; 	corepack enable --install-directory "$buildTmp/corepack/bin"; 		src=/usr/src/ghost; 	mkdir -p "$src"; 	cd "$src"; 	wget -O ghost.tar.gz "$GHOST_SOURCE"; 	echo "$GHOST_SOURCE_SHA256  ghost.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file ghost.tar.gz --strip-components=1; 	rm ghost.tar.gz; 	[ "$(node -p 'require("./ghost/package.json").version')" = "$GHOST_VERSION" ]; 		themeDir='ghost/content/themes/source'; 	mkdir -p "$themeDir"; 	wget -O source.tar.gz "$GHOST_THEME_SOURCE"; 	echo "$GHOST_THEME_SOURCE_SHA256  source.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file source.tar.gz --strip-components=1 --directory "$themeDir"; 	rm source.tar.gz; 	[ "$(node -p 'require(process.argv[1]).version' "./$themeDir/package.json")" = "$GHOST_THEME_SOURCE_VERSION" ]; 		export pnpm_config_enable_global_virtual_store=false CI=true NX_NO_CLOUD=true NX_DAEMON=false NX_TUI=false HUSKY=0; 		pnpm install --frozen-lockfile --no-runtime; 		pnpm --filter-prod 'ghost^...' --recursive run build; 	pnpm --filter ghost run build:tsc; 	pnpm --filter ghost run build:assets; 	GHOST_BUILD_VERSION="$GHOST_VERSION" pnpm nx run @tryghost/admin:build; 	[ -f ghost/core/built/admin/index.html ]; 	[ -d ghost/core/built/embed-renderer ]; 		pnpm --filter ghost --config.inject-workspace-packages=true deploy --prod "$GHOST_INSTALL"; 		cd /; 	rm -rf "$src" "$buildTmp"; 		cd "$GHOST_INSTALL"; 	node scripts/prune.mts "$GHOST_INSTALL" --profile=image; 		ln -s config.production.json config.development.json; 		mv content content.orig; 	mkdir content; 	[ -f content.orig/themes/source/package.json ]; 		chown -R ghost:ghost "$GHOST_INSTALL"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		unset HOME TMPDIR; 	newTmp="$(find /tmp -mindepth 1 -maxdepth 1 | grep -vxF "$preBuild" || :)"; 	[ -z "$newTmp" ] || rm -rf $newTmp; 	leftovers="$(find /root /tmp -mindepth 1 | grep -vxF "$preBuild" || :)"; 	if [ -n "$leftovers" ]; then echo >&2 "error: the build left files behind:"; echo >&2 "$leftovers"; exit 1; fi; 		node --version; 	gosu ghost node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Thu, 10 Dec 2026 19:30:20 GMT
ENV NODE_ENV=production
# Thu, 10 Dec 2026 19:30:20 GMT
COPY --chown=ghost:ghost config.production.json /home/ghost/ # buildkit
# Thu, 10 Dec 2026 19:30:20 GMT
RUN set -eux; 	chmod 1777 "$GHOST_CONTENT"; 	cd "$GHOST_INSTALL"; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_VERSION" ]; 	node -e 'JSON.parse(require("fs").readFileSync("config.production.json"))'; 	[ "$(readlink -f config.development.json)" = "$GHOST_INSTALL/config.production.json" ] # buildkit
# Thu, 10 Dec 2026 19:30:20 GMT
WORKDIR /home/ghost
# Thu, 10 Dec 2026 19:30:20 GMT
VOLUME [/home/ghost/content]
# Thu, 10 Dec 2026 19:30:20 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 19:30:20 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 19:30:20 GMT
EXPOSE map[2368/tcp:{}]
# Thu, 10 Dec 2026 19:30:20 GMT
CMD ["node" "index.js"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6f7f5bb49fcfebe8508ca4d64985af88ee0a00a900231b56f20ab2884e38acd1`  
		Last Modified: Wed, 09 Dec 2026 17:24:59 GMT  
		Size: 3.3 KB (3308 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ee02a3b7c47c7722a7c9776c95f4d6bfe10d6da3a202709cf9b4d2bf9b4297f`  
		Last Modified: Wed, 09 Dec 2026 17:25:02 GMT  
		Size: 60.0 MB (59956244 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d164993d51b2b1a1190534ab2b501cdc94f208c0d1915fbc7ab35fcfcbf26b32`  
		Last Modified: Wed, 09 Dec 2026 17:24:59 GMT  
		Size: 443.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a39fabdde5a61973563777c05e1c50db8c5fc64411c751871d4efde207a1972a`  
		Last Modified: Thu, 10 Dec 2026 19:30:41 GMT  
		Size: 2.1 MB (2075443 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f795b9bfdb7aa80dd11359acb1784b4d8995ae5f1429dbc1959f9e38b4ae8ca5`  
		Last Modified: Thu, 10 Dec 2026 19:30:41 GMT  
		Size: 1.2 KB (1243 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ccf43de707f3a34d51af3c54617313325151e2e7ae44ef584b5cbfbd024830ec`  
		Last Modified: Thu, 10 Dec 2026 19:30:42 GMT  
		Size: 56.6 MB (56599215 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:21c848cf6be425456e3b18db783b08fde1c277d57355e44929987fbdcb75ec1c`  
		Last Modified: Thu, 10 Dec 2026 19:30:41 GMT  
		Size: 378.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:874daff06d032d10fcf9f3fe6413869a209f81d1a4837bd85b1334c02d001108`  
		Last Modified: Thu, 10 Dec 2026 19:30:42 GMT  
		Size: 148.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55de00855af68d636b1db4ed028d7ee6375aab41f72bafd8c59e558ccd3e25bd`  
		Last Modified: Thu, 10 Dec 2026 19:30:42 GMT  
		Size: 1.8 KB (1828 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:next-trixie` - unknown; unknown

```console
$ docker pull ghost@sha256:a8ea319fc8efa8cefadb3f962ae63c4478359170124be06e225216b7810c3432
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.6 MB (3606652 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3eeea1e27d3d3a54768fa422689fc39586f8487e2ba9f178baa4316d8930fd6b`

```dockerfile
```

-	Layers:
	-	`sha256:758e8853635bb62c89d7921587329bb45c16b555590962333d8176bda6751d3b`  
		Last Modified: Thu, 10 Dec 2026 19:30:41 GMT  
		Size: 3.6 MB (3562651 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6782547b7db27a61fffbbe53ecbf1c5de0a23e7aa2538bdd642a76e58861af6f`  
		Last Modified: Thu, 10 Dec 2026 19:30:41 GMT  
		Size: 44.0 KB (44001 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:next-trixie` - linux; arm64 variant v8

```console
$ docker pull ghost@sha256:d720e976dd0ddbeba33063627018a52b7c8729924cc0f378a0c085b1c3fbb6a0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **148.9 MB (148905080 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ac4e78859c01c88589fe1fdaab6fed5b2ba0e54768842cec697beb0780a9b9de`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Wed, 09 Dec 2026 17:23:29 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Wed, 09 Dec 2026 17:23:52 GMT
ENV NODE_VERSION=26.15.0
# Wed, 09 Dec 2026 17:23:52 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       s390x) ARCH='s390x' OPENSSL_ARCH='linux*-s390x';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Wed, 09 Dec 2026 17:23:52 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 17:23:52 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 17:23:52 GMT
CMD ["node"]
# Thu, 10 Dec 2026 20:18:29 GMT
ENV GOSU_VERSION=1.19
# Thu, 10 Dec 2026 20:18:29 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-mark manual ca-certificates > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 20:18:29 GMT
RUN set -eux; 	deluser node; 	rm -rf /home/node; 	groupadd --gid 1000 ghost; 	useradd --uid 1000 --gid 1000 --home-dir /home/ghost --no-create-home --shell /bin/bash ghost # buildkit
# Thu, 10 Dec 2026 20:18:29 GMT
ENV GHOST_INSTALL=/home/ghost
# Thu, 10 Dec 2026 20:18:29 GMT
ENV GHOST_CONTENT=/home/ghost/content
# Thu, 10 Dec 2026 20:18:29 GMT
ENV GHOST_VERSION=6.83.0
# Thu, 10 Dec 2026 20:18:29 GMT
ENV GHOST_SOURCE=https://github.com/TryGhost/Ghost/archive/refs/tags/v6.83.0.tar.gz
# Thu, 10 Dec 2026 20:18:29 GMT
ENV GHOST_SOURCE_SHA256=d78480d9e7001d768515e18bf78633001984bd7fe8875c906c54792efd418738
# Thu, 10 Dec 2026 20:18:29 GMT
ENV GHOST_THEME_SOURCE_VERSION=1.7.7
# Thu, 10 Dec 2026 20:18:29 GMT
ENV GHOST_THEME_SOURCE=https://github.com/TryGhost/Source/archive/refs/tags/v1.7.7.tar.gz
# Thu, 10 Dec 2026 20:18:29 GMT
ENV GHOST_THEME_SOURCE_SHA256=cac7a6b0406a73bf62333d53a4955eed88f7ec9713abffd62a974435bd815056
# Thu, 10 Dec 2026 20:19:33 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates wget; 		preBuild="$(find /root /tmp -mindepth 1 | sort)"; 	buildTmp="$(mktemp -d)"; 	mkdir "$buildTmp/home" "$buildTmp/tmp"; 	export HOME="$buildTmp/home" TMPDIR="$buildTmp/tmp" XDG_CACHE_HOME="$buildTmp/cache" XDG_DATA_HOME="$buildTmp/data" npm_config_cache="$buildTmp/npm"; 		npm install --global --prefix "$buildTmp/corepack" corepack@0.37.0; 	export PATH="$buildTmp/corepack/bin:$PATH"; 	corepack enable --install-directory "$buildTmp/corepack/bin"; 		src=/usr/src/ghost; 	mkdir -p "$src"; 	cd "$src"; 	wget -O ghost.tar.gz "$GHOST_SOURCE"; 	echo "$GHOST_SOURCE_SHA256  ghost.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file ghost.tar.gz --strip-components=1; 	rm ghost.tar.gz; 	[ "$(node -p 'require("./ghost/package.json").version')" = "$GHOST_VERSION" ]; 		themeDir='ghost/content/themes/source'; 	mkdir -p "$themeDir"; 	wget -O source.tar.gz "$GHOST_THEME_SOURCE"; 	echo "$GHOST_THEME_SOURCE_SHA256  source.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file source.tar.gz --strip-components=1 --directory "$themeDir"; 	rm source.tar.gz; 	[ "$(node -p 'require(process.argv[1]).version' "./$themeDir/package.json")" = "$GHOST_THEME_SOURCE_VERSION" ]; 		export pnpm_config_enable_global_virtual_store=false CI=true NX_NO_CLOUD=true NX_DAEMON=false NX_TUI=false HUSKY=0; 		pnpm install --frozen-lockfile --no-runtime; 		pnpm --filter-prod 'ghost^...' --recursive run build; 	pnpm --filter ghost run build:tsc; 	pnpm --filter ghost run build:assets; 	GHOST_BUILD_VERSION="$GHOST_VERSION" pnpm nx run @tryghost/admin:build; 	[ -f ghost/core/built/admin/index.html ]; 	[ -d ghost/core/built/embed-renderer ]; 		pnpm --filter ghost --config.inject-workspace-packages=true deploy --prod "$GHOST_INSTALL"; 		cd /; 	rm -rf "$src" "$buildTmp"; 		cd "$GHOST_INSTALL"; 	node scripts/prune.mts "$GHOST_INSTALL" --profile=image; 		ln -s config.production.json config.development.json; 		mv content content.orig; 	mkdir content; 	[ -f content.orig/themes/source/package.json ]; 		chown -R ghost:ghost "$GHOST_INSTALL"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		unset HOME TMPDIR; 	newTmp="$(find /tmp -mindepth 1 -maxdepth 1 | grep -vxF "$preBuild" || :)"; 	[ -z "$newTmp" ] || rm -rf $newTmp; 	leftovers="$(find /root /tmp -mindepth 1 | grep -vxF "$preBuild" || :)"; 	if [ -n "$leftovers" ]; then echo >&2 "error: the build left files behind:"; echo >&2 "$leftovers"; exit 1; fi; 		node --version; 	gosu ghost node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Thu, 10 Dec 2026 20:19:33 GMT
ENV NODE_ENV=production
# Thu, 10 Dec 2026 20:19:33 GMT
COPY --chown=ghost:ghost config.production.json /home/ghost/ # buildkit
# Thu, 10 Dec 2026 20:19:33 GMT
RUN set -eux; 	chmod 1777 "$GHOST_CONTENT"; 	cd "$GHOST_INSTALL"; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_VERSION" ]; 	node -e 'JSON.parse(require("fs").readFileSync("config.production.json"))'; 	[ "$(readlink -f config.development.json)" = "$GHOST_INSTALL/config.production.json" ] # buildkit
# Thu, 10 Dec 2026 20:19:33 GMT
WORKDIR /home/ghost
# Thu, 10 Dec 2026 20:19:33 GMT
VOLUME [/home/ghost/content]
# Thu, 10 Dec 2026 20:19:33 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 20:19:33 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 20:19:33 GMT
EXPOSE map[2368/tcp:{}]
# Thu, 10 Dec 2026 20:19:33 GMT
CMD ["node" "index.js"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:428cea4ca6d1d895f3c950d70fc5f20ca1b2be9e5371cd363d2c88c206898740`  
		Last Modified: Wed, 09 Dec 2026 17:24:08 GMT  
		Size: 3.3 KB (3313 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a4f8f92a169592b4c21a3544f3bd0195be4414717abe09953fac5a3777636e9`  
		Last Modified: Wed, 09 Dec 2026 17:24:10 GMT  
		Size: 59.8 MB (59824380 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:01d87699a5baa01ed2059cd3b365e19cef7088139445c7c63ee15173308d7181`  
		Last Modified: Wed, 09 Dec 2026 17:24:08 GMT  
		Size: 446.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84a7627e016c1c120340abd1fd677752b84623b8ac955ac0309718dfc7af88ce`  
		Last Modified: Thu, 10 Dec 2026 20:19:59 GMT  
		Size: 2.0 MB (2010588 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7dcee769c45d06cbb99e98c45cd8efd8b2be491750916597a02b99657142c8e5`  
		Last Modified: Thu, 10 Dec 2026 20:19:59 GMT  
		Size: 1.2 KB (1243 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0778fdc1ab781fa0ea92557d79421b1a3db8d0e13edef98ae8b08ff7cba7c0b2`  
		Last Modified: Thu, 10 Dec 2026 20:20:01 GMT  
		Size: 56.9 MB (56864688 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:00c74e3f4ce78ac58ffeee17692213ab559268606522b3dcd619740d37448665`  
		Last Modified: Thu, 10 Dec 2026 20:19:59 GMT  
		Size: 378.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc6b99e8a1fe711990d2613df70b8513670c4921b90d26afa3d02de95395ca68`  
		Last Modified: Thu, 10 Dec 2026 20:20:00 GMT  
		Size: 147.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24113e048dc2cafe6ceca99579a876b032b9fbe5b3fadbf5e0ed09c7a5403d81`  
		Last Modified: Thu, 10 Dec 2026 20:20:00 GMT  
		Size: 1.8 KB (1831 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:next-trixie` - unknown; unknown

```console
$ docker pull ghost@sha256:e3466ccbe468b953390b598fe9f05f55bbb448cc9fd8165f3842837a117a2c3d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.6 MB (3607178 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2c5e3f79bc6de842db876e85f452c2614608c211ee3881690bfc748428ab4e3d`

```dockerfile
```

-	Layers:
	-	`sha256:d1633163145072fca2b88dd62a06611b17c25993f7ada34d340a86de2d05e0a3`  
		Last Modified: Thu, 10 Dec 2026 20:19:59 GMT  
		Size: 3.6 MB (3562980 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8e6e0837ea2f404070513d5549e25072689760e06227f786f6d8ca08f3877835`  
		Last Modified: Thu, 10 Dec 2026 20:19:59 GMT  
		Size: 44.2 KB (44198 bytes)  
		MIME: application/vnd.in-toto+json
