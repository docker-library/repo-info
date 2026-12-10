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
$ docker pull ghost@sha256:21bb990c6a72c181814574396739692a8702874fe5a4780e50e0864862c9002a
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
$ docker pull ghost@sha256:0926d68c8ee9cff2d2eb341897ab7e8fbb22374ad78221badca1a58612d1cd35
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **220.1 MB (220081625 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:047295c1aafda8e3b30eb467f80446eb09c8ef3e4260fe0c15aa15b6b33c3c57`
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
# Wed, 09 Dec 2026 17:53:01 GMT
ENV GOSU_VERSION=1.19
# Wed, 09 Dec 2026 17:53:01 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 09 Dec 2026 17:53:01 GMT
ENV NODE_ENV=production
# Wed, 09 Dec 2026 17:53:01 GMT
ENV GHOST_CLI_VERSION=1.35.0
# Wed, 09 Dec 2026 17:53:01 GMT
ENV GHOST_CLI_SHA=afc4ce08a018be8bbf8592c86af1cafc94a40cee
# Wed, 09 Dec 2026 17:53:01 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Wed, 09 Dec 2026 17:53:14 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Wed, 09 Dec 2026 17:53:14 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Wed, 09 Dec 2026 17:53:14 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Wed, 09 Dec 2026 17:53:14 GMT
ENV GHOST_VERSION=6.82.0
# Wed, 09 Dec 2026 17:53:45 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends g++ make python3; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Wed, 09 Dec 2026 17:53:46 GMT
WORKDIR /var/lib/ghost
# Wed, 09 Dec 2026 17:53:46 GMT
VOLUME [/var/lib/ghost/content]
# Wed, 09 Dec 2026 17:53:46 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 17:53:46 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 17:53:46 GMT
EXPOSE map[2368/tcp:{}]
# Wed, 09 Dec 2026 17:53:46 GMT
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
	-	`sha256:6f011dbc16c0aef616f7928a0ce4b01c5e77b97f43a00bc4d6116de6caec048a`  
		Last Modified: Wed, 09 Dec 2026 17:54:27 GMT  
		Size: 1.2 MB (1201994 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0432388eebe78639df6e4327ea0d4d87eca1e57fb0adc4ae9bedb67ef4bef994`  
		Last Modified: Wed, 09 Dec 2026 17:54:27 GMT  
		Size: 10.7 MB (10655313 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:07d17948954b8cd7052b61fa290f05a82a84e3e97006e4ca209e8ae9561fd4d6`  
		Last Modified: Wed, 09 Dec 2026 17:54:30 GMT  
		Size: 128.3 MB (128326330 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7932e1a14984436a89d4c9eaab123bf537f0e140e3a7e9ba04132bae82ea47d4`  
		Last Modified: Wed, 09 Dec 2026 17:54:26 GMT  
		Size: 540.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6` - unknown; unknown

```console
$ docker pull ghost@sha256:8a5a0df0f8553da8c97ead29a8c74f24b08fab7aed17086e5a6231f477cba041
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4335765 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ad9068f324d621d9ab182794018063e74d2389c5b82a82da31b91795e29b501a`

```dockerfile
```

-	Layers:
	-	`sha256:3da14d18b619df45b0780e3ac3474ff11c245309c0cd55319f1d9c476017b2f1`  
		Last Modified: Wed, 09 Dec 2026 17:54:27 GMT  
		Size: 4.3 MB (4300896 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ab61efded603236dad7cfb93847f92d519c6b857ef4b6be5a8ac8a3668b119b1`  
		Last Modified: Wed, 09 Dec 2026 17:54:26 GMT  
		Size: 34.9 KB (34869 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:6-alpine`

```console
$ docker pull ghost@sha256:411d33101a3833ab6a12656234ce9c64cd2fec3670579e5bff79fdac539a65ba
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
$ docker pull ghost@sha256:cc2a5df81593f72b68106b275e0fe2221546aabb74411ee1e3553317dd5e9581
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **195.2 MB (195181095 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:99d25bf9bc4c18714b6d53dd97765e14de5dc019b59699935bf5038930854eab`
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
# Wed, 09 Dec 2026 21:29:44 GMT
RUN apk add --no-cache 		bash # buildkit
# Wed, 09 Dec 2026 21:29:48 GMT
ENV GOSU_VERSION=1.19
# Wed, 09 Dec 2026 21:29:48 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 09 Dec 2026 21:29:48 GMT
ENV NODE_ENV=production
# Wed, 09 Dec 2026 21:29:48 GMT
ENV GHOST_CLI_VERSION=1.35.0
# Wed, 09 Dec 2026 21:29:48 GMT
ENV GHOST_CLI_SHA=afc4ce08a018be8bbf8592c86af1cafc94a40cee
# Wed, 09 Dec 2026 21:29:48 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Wed, 09 Dec 2026 21:29:53 GMT
RUN set -eux; 		apk add --no-cache --virtual .ghost-cli-deps git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apk del --no-network .ghost-cli-deps; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Wed, 09 Dec 2026 21:29:53 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Wed, 09 Dec 2026 21:29:53 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Wed, 09 Dec 2026 21:29:53 GMT
ENV GHOST_VERSION=6.82.0
# Wed, 09 Dec 2026 21:30:09 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		apk add --no-cache --virtual .build-deps-ghost g++ linux-headers make python3 py3-setuptools; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apk del --no-network .build-deps-ghost; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Wed, 09 Dec 2026 21:30:09 GMT
WORKDIR /var/lib/ghost
# Wed, 09 Dec 2026 21:30:09 GMT
VOLUME [/var/lib/ghost/content]
# Wed, 09 Dec 2026 21:30:09 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 21:30:09 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 21:30:09 GMT
EXPOSE map[2368/tcp:{}]
# Wed, 09 Dec 2026 21:30:09 GMT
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
	-	`sha256:c71bece605a42ae98863a56a0543ca12e0da291849d67f3ff0d72ab7bc7bbef9`  
		Last Modified: Wed, 09 Dec 2026 21:30:50 GMT  
		Size: 892.0 KB (891985 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:27d35973c65db252feb07ad2b8af3dbca9c1c80db7af9f4230b97435bf4b863d`  
		Last Modified: Wed, 09 Dec 2026 21:30:50 GMT  
		Size: 857.7 KB (857709 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:83a3eaa13960b7a1bfc22f1ea18e37c8051e654cc59fd0df9a2a56db55c81d91`  
		Last Modified: Wed, 09 Dec 2026 21:30:51 GMT  
		Size: 10.2 MB (10200635 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:890f37c0f76ca789c4eb05f74ac3b85baee3c519c6a44e1c4a5eaa4e2a2fc540`  
		Last Modified: Wed, 09 Dec 2026 21:30:54 GMT  
		Size: 122.1 MB (122063149 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:32bd0d6fb907d49bb162cc68218de01a860b7de1a234323fe1183bf6e8cd3468`  
		Last Modified: Wed, 09 Dec 2026 21:30:52 GMT  
		Size: 536.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6-alpine` - unknown; unknown

```console
$ docker pull ghost@sha256:1e2ce9718bbd8e8aa7400a220c14250e028bb1c5a4ed87d65a69ac6844b92a0e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2124023 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:997dd157d6adba1e64c1c577a14172e040ed458c332ef397cacd1276171c0b87`

```dockerfile
```

-	Layers:
	-	`sha256:0282122d348868ab0f53b9da73541983bc570827657cb21c9c67e88fdf1bd494`  
		Last Modified: Wed, 09 Dec 2026 21:30:50 GMT  
		Size: 2.1 MB (2089913 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0f8b06e09769cfc294ec7ec61b2c70b8fddcc75047dc73b49d8518dde00e66d5`  
		Last Modified: Wed, 09 Dec 2026 21:30:50 GMT  
		Size: 34.1 KB (34110 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:6-alpine3.24`

```console
$ docker pull ghost@sha256:411d33101a3833ab6a12656234ce9c64cd2fec3670579e5bff79fdac539a65ba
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
$ docker pull ghost@sha256:cc2a5df81593f72b68106b275e0fe2221546aabb74411ee1e3553317dd5e9581
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **195.2 MB (195181095 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:99d25bf9bc4c18714b6d53dd97765e14de5dc019b59699935bf5038930854eab`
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
# Wed, 09 Dec 2026 21:29:44 GMT
RUN apk add --no-cache 		bash # buildkit
# Wed, 09 Dec 2026 21:29:48 GMT
ENV GOSU_VERSION=1.19
# Wed, 09 Dec 2026 21:29:48 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 09 Dec 2026 21:29:48 GMT
ENV NODE_ENV=production
# Wed, 09 Dec 2026 21:29:48 GMT
ENV GHOST_CLI_VERSION=1.35.0
# Wed, 09 Dec 2026 21:29:48 GMT
ENV GHOST_CLI_SHA=afc4ce08a018be8bbf8592c86af1cafc94a40cee
# Wed, 09 Dec 2026 21:29:48 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Wed, 09 Dec 2026 21:29:53 GMT
RUN set -eux; 		apk add --no-cache --virtual .ghost-cli-deps git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apk del --no-network .ghost-cli-deps; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Wed, 09 Dec 2026 21:29:53 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Wed, 09 Dec 2026 21:29:53 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Wed, 09 Dec 2026 21:29:53 GMT
ENV GHOST_VERSION=6.82.0
# Wed, 09 Dec 2026 21:30:09 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		apk add --no-cache --virtual .build-deps-ghost g++ linux-headers make python3 py3-setuptools; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apk del --no-network .build-deps-ghost; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Wed, 09 Dec 2026 21:30:09 GMT
WORKDIR /var/lib/ghost
# Wed, 09 Dec 2026 21:30:09 GMT
VOLUME [/var/lib/ghost/content]
# Wed, 09 Dec 2026 21:30:09 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 21:30:09 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 21:30:09 GMT
EXPOSE map[2368/tcp:{}]
# Wed, 09 Dec 2026 21:30:09 GMT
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
	-	`sha256:c71bece605a42ae98863a56a0543ca12e0da291849d67f3ff0d72ab7bc7bbef9`  
		Last Modified: Wed, 09 Dec 2026 21:30:50 GMT  
		Size: 892.0 KB (891985 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:27d35973c65db252feb07ad2b8af3dbca9c1c80db7af9f4230b97435bf4b863d`  
		Last Modified: Wed, 09 Dec 2026 21:30:50 GMT  
		Size: 857.7 KB (857709 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:83a3eaa13960b7a1bfc22f1ea18e37c8051e654cc59fd0df9a2a56db55c81d91`  
		Last Modified: Wed, 09 Dec 2026 21:30:51 GMT  
		Size: 10.2 MB (10200635 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:890f37c0f76ca789c4eb05f74ac3b85baee3c519c6a44e1c4a5eaa4e2a2fc540`  
		Last Modified: Wed, 09 Dec 2026 21:30:54 GMT  
		Size: 122.1 MB (122063149 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:32bd0d6fb907d49bb162cc68218de01a860b7de1a234323fe1183bf6e8cd3468`  
		Last Modified: Wed, 09 Dec 2026 21:30:52 GMT  
		Size: 536.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6-alpine3.24` - unknown; unknown

```console
$ docker pull ghost@sha256:1e2ce9718bbd8e8aa7400a220c14250e028bb1c5a4ed87d65a69ac6844b92a0e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2124023 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:997dd157d6adba1e64c1c577a14172e040ed458c332ef397cacd1276171c0b87`

```dockerfile
```

-	Layers:
	-	`sha256:0282122d348868ab0f53b9da73541983bc570827657cb21c9c67e88fdf1bd494`  
		Last Modified: Wed, 09 Dec 2026 21:30:50 GMT  
		Size: 2.1 MB (2089913 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0f8b06e09769cfc294ec7ec61b2c70b8fddcc75047dc73b49d8518dde00e66d5`  
		Last Modified: Wed, 09 Dec 2026 21:30:50 GMT  
		Size: 34.1 KB (34110 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:6-bookworm`

```console
$ docker pull ghost@sha256:21bb990c6a72c181814574396739692a8702874fe5a4780e50e0864862c9002a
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
$ docker pull ghost@sha256:0926d68c8ee9cff2d2eb341897ab7e8fbb22374ad78221badca1a58612d1cd35
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **220.1 MB (220081625 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:047295c1aafda8e3b30eb467f80446eb09c8ef3e4260fe0c15aa15b6b33c3c57`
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
# Wed, 09 Dec 2026 17:53:01 GMT
ENV GOSU_VERSION=1.19
# Wed, 09 Dec 2026 17:53:01 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 09 Dec 2026 17:53:01 GMT
ENV NODE_ENV=production
# Wed, 09 Dec 2026 17:53:01 GMT
ENV GHOST_CLI_VERSION=1.35.0
# Wed, 09 Dec 2026 17:53:01 GMT
ENV GHOST_CLI_SHA=afc4ce08a018be8bbf8592c86af1cafc94a40cee
# Wed, 09 Dec 2026 17:53:01 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Wed, 09 Dec 2026 17:53:14 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Wed, 09 Dec 2026 17:53:14 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Wed, 09 Dec 2026 17:53:14 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Wed, 09 Dec 2026 17:53:14 GMT
ENV GHOST_VERSION=6.82.0
# Wed, 09 Dec 2026 17:53:45 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends g++ make python3; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Wed, 09 Dec 2026 17:53:46 GMT
WORKDIR /var/lib/ghost
# Wed, 09 Dec 2026 17:53:46 GMT
VOLUME [/var/lib/ghost/content]
# Wed, 09 Dec 2026 17:53:46 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 17:53:46 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 17:53:46 GMT
EXPOSE map[2368/tcp:{}]
# Wed, 09 Dec 2026 17:53:46 GMT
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
	-	`sha256:6f011dbc16c0aef616f7928a0ce4b01c5e77b97f43a00bc4d6116de6caec048a`  
		Last Modified: Wed, 09 Dec 2026 17:54:27 GMT  
		Size: 1.2 MB (1201994 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0432388eebe78639df6e4327ea0d4d87eca1e57fb0adc4ae9bedb67ef4bef994`  
		Last Modified: Wed, 09 Dec 2026 17:54:27 GMT  
		Size: 10.7 MB (10655313 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:07d17948954b8cd7052b61fa290f05a82a84e3e97006e4ca209e8ae9561fd4d6`  
		Last Modified: Wed, 09 Dec 2026 17:54:30 GMT  
		Size: 128.3 MB (128326330 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7932e1a14984436a89d4c9eaab123bf537f0e140e3a7e9ba04132bae82ea47d4`  
		Last Modified: Wed, 09 Dec 2026 17:54:26 GMT  
		Size: 540.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6-bookworm` - unknown; unknown

```console
$ docker pull ghost@sha256:8a5a0df0f8553da8c97ead29a8c74f24b08fab7aed17086e5a6231f477cba041
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4335765 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ad9068f324d621d9ab182794018063e74d2389c5b82a82da31b91795e29b501a`

```dockerfile
```

-	Layers:
	-	`sha256:3da14d18b619df45b0780e3ac3474ff11c245309c0cd55319f1d9c476017b2f1`  
		Last Modified: Wed, 09 Dec 2026 17:54:27 GMT  
		Size: 4.3 MB (4300896 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ab61efded603236dad7cfb93847f92d519c6b857ef4b6be5a8ac8a3668b119b1`  
		Last Modified: Wed, 09 Dec 2026 17:54:26 GMT  
		Size: 34.9 KB (34869 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:6-next`

```console
$ docker pull ghost@sha256:e9636af8be0d04f3d73140cf97a9d35c63086a16e6b4de2710f1df600372207b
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
$ docker pull ghost@sha256:61fddf176cff52c299f30815023dc4fdd9909695655629b147a7e7f66d8efdaa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **149.2 MB (149190149 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3e12c5c198a7be92cfa5a53748ebecb5185ee12394ef6560547d723394b56dd5`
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
# Wed, 09 Dec 2026 17:53:05 GMT
ENV GOSU_VERSION=1.19
# Wed, 09 Dec 2026 17:53:05 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-mark manual ca-certificates > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 09 Dec 2026 17:53:05 GMT
RUN set -eux; 	deluser node; 	rm -rf /home/node; 	groupadd --gid 1000 ghost; 	useradd --uid 1000 --gid 1000 --home-dir /home/ghost --no-create-home --shell /bin/bash ghost # buildkit
# Wed, 09 Dec 2026 17:53:05 GMT
ENV GHOST_INSTALL=/home/ghost
# Wed, 09 Dec 2026 17:53:05 GMT
ENV GHOST_CONTENT=/home/ghost/content
# Wed, 09 Dec 2026 17:53:05 GMT
ENV GHOST_VERSION=6.82.0
# Wed, 09 Dec 2026 17:53:05 GMT
ENV GHOST_SOURCE=https://github.com/TryGhost/Ghost/archive/refs/tags/v6.82.0.tar.gz
# Wed, 09 Dec 2026 17:53:05 GMT
ENV GHOST_SOURCE_SHA256=d48fe2608cfcb4d31c4e883e6cae460d586e8d718c559bee067c2657f245b70c
# Wed, 09 Dec 2026 17:53:05 GMT
ENV GHOST_THEME_SOURCE_VERSION=1.7.7
# Wed, 09 Dec 2026 17:53:05 GMT
ENV GHOST_THEME_SOURCE=https://github.com/TryGhost/Source/archive/refs/tags/v1.7.7.tar.gz
# Wed, 09 Dec 2026 17:53:05 GMT
ENV GHOST_THEME_SOURCE_SHA256=cac7a6b0406a73bf62333d53a4955eed88f7ec9713abffd62a974435bd815056
# Wed, 09 Dec 2026 17:54:13 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates wget; 		preBuild="$(find /root /tmp -mindepth 1 | sort)"; 	buildTmp="$(mktemp -d)"; 	mkdir "$buildTmp/home" "$buildTmp/tmp"; 	export HOME="$buildTmp/home" TMPDIR="$buildTmp/tmp" XDG_CACHE_HOME="$buildTmp/cache" XDG_DATA_HOME="$buildTmp/data" npm_config_cache="$buildTmp/npm"; 		npm install --global --prefix "$buildTmp/corepack" corepack@0.37.0; 	export PATH="$buildTmp/corepack/bin:$PATH"; 	corepack enable --install-directory "$buildTmp/corepack/bin"; 		src=/usr/src/ghost; 	mkdir -p "$src"; 	cd "$src"; 	wget -O ghost.tar.gz "$GHOST_SOURCE"; 	echo "$GHOST_SOURCE_SHA256  ghost.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file ghost.tar.gz --strip-components=1; 	rm ghost.tar.gz; 	[ "$(node -p 'require("./ghost/package.json").version')" = "$GHOST_VERSION" ]; 		themeDir='ghost/content/themes/source'; 	mkdir -p "$themeDir"; 	wget -O source.tar.gz "$GHOST_THEME_SOURCE"; 	echo "$GHOST_THEME_SOURCE_SHA256  source.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file source.tar.gz --strip-components=1 --directory "$themeDir"; 	rm source.tar.gz; 	[ "$(node -p 'require(process.argv[1]).version' "./$themeDir/package.json")" = "$GHOST_THEME_SOURCE_VERSION" ]; 		export pnpm_config_enable_global_virtual_store=false CI=true NX_NO_CLOUD=true NX_DAEMON=false NX_TUI=false HUSKY=0; 		pnpm install --frozen-lockfile --no-runtime; 		pnpm --filter-prod 'ghost^...' --recursive run build; 	pnpm --filter ghost run build:tsc; 	pnpm --filter ghost run build:assets; 	GHOST_BUILD_VERSION="$GHOST_VERSION" pnpm nx run @tryghost/admin:build; 	[ -f ghost/core/built/admin/index.html ]; 	[ -d ghost/core/built/embed-renderer ]; 		pnpm --filter ghost --config.inject-workspace-packages=true deploy --prod "$GHOST_INSTALL"; 		cd /; 	rm -rf "$src" "$buildTmp"; 		cd "$GHOST_INSTALL"; 	node scripts/prune.mts "$GHOST_INSTALL" --profile=image; 		ln -s config.production.json config.development.json; 		mv content content.orig; 	mkdir content; 	[ -f content.orig/themes/source/package.json ]; 		chown -R ghost:ghost "$GHOST_INSTALL"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		unset HOME TMPDIR; 	newTmp="$(find /tmp -mindepth 1 -maxdepth 1 | grep -vxF "$preBuild" || :)"; 	[ -z "$newTmp" ] || rm -rf $newTmp; 	leftovers="$(find /root /tmp -mindepth 1 | grep -vxF "$preBuild" || :)"; 	if [ -n "$leftovers" ]; then echo >&2 "error: the build left files behind:"; echo >&2 "$leftovers"; exit 1; fi; 		node --version; 	gosu ghost node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Wed, 09 Dec 2026 17:54:13 GMT
ENV NODE_ENV=production
# Wed, 09 Dec 2026 17:54:13 GMT
COPY --chown=ghost:ghost config.production.json /home/ghost/ # buildkit
# Wed, 09 Dec 2026 17:54:13 GMT
RUN set -eux; 	chmod 1777 "$GHOST_CONTENT"; 	cd "$GHOST_INSTALL"; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_VERSION" ]; 	node -e 'JSON.parse(require("fs").readFileSync("config.production.json"))'; 	[ "$(readlink -f config.development.json)" = "$GHOST_INSTALL/config.production.json" ] # buildkit
# Wed, 09 Dec 2026 17:54:13 GMT
WORKDIR /home/ghost
# Wed, 09 Dec 2026 17:54:13 GMT
VOLUME [/home/ghost/content]
# Wed, 09 Dec 2026 17:54:13 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 17:54:13 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 17:54:13 GMT
EXPOSE map[2368/tcp:{}]
# Wed, 09 Dec 2026 17:54:13 GMT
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
	-	`sha256:1f9e0db39b43194bd40caa32eeec9f6d5efe9489288c8547014392693b8a1a3f`  
		Last Modified: Wed, 09 Dec 2026 17:54:36 GMT  
		Size: 2.0 MB (2010582 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fef68fcdd0b7a0d77802824690af1c3e962657fc6b40593ad74560bb61f0d444`  
		Last Modified: Wed, 09 Dec 2026 17:54:36 GMT  
		Size: 1.2 KB (1243 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0a620ab3e63a185bc6130843f04e2dd8b7a3a650e7e697eb138274950f4eb3a6`  
		Last Modified: Wed, 09 Dec 2026 17:54:38 GMT  
		Size: 57.1 MB (57149763 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:43cce0b44627d4ec29d67158a7dcb529d391359275b9e133d2bf3aec4d74c0f3`  
		Last Modified: Wed, 09 Dec 2026 17:54:36 GMT  
		Size: 379.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7786eebc87c976eeb43c009d201c1b4de4684cb885b9e11485207e75fb0188e2`  
		Last Modified: Wed, 09 Dec 2026 17:54:37 GMT  
		Size: 147.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f04784e70c3f4b92314b8b99670f0d0fcd97ffe29dfd26b7391146a1c6444529`  
		Last Modified: Wed, 09 Dec 2026 17:54:37 GMT  
		Size: 1.8 KB (1830 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6-next` - unknown; unknown

```console
$ docker pull ghost@sha256:cffd91400ca9c08705aeccb89f18147d4824c7a75029bc37eb4f5322a8ae5ba9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3664653 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d9b7c1a878a7a3dd332daee226eb79f016387178f557134cb6ce61a02d65050b`

```dockerfile
```

-	Layers:
	-	`sha256:47f1ece6336dea13d864e3ca6b138c54f0ecc37dee320867c42413f7a5985d40`  
		Last Modified: Wed, 09 Dec 2026 17:54:36 GMT  
		Size: 3.6 MB (3620456 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f8f63014427869a1c8f89f9eee2e4a938b0246a27bc1e4d04aeb3d2959696291`  
		Last Modified: Wed, 09 Dec 2026 17:54:36 GMT  
		Size: 44.2 KB (44197 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:6-next-alpine`

```console
$ docker pull ghost@sha256:b3dec5714e828a6d4b10a9bd0492a1f1cfa33b81d091596f2f201e08a4f7f97a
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
$ docker pull ghost@sha256:9aada51bcd3baa1473193175416df2725b072c8e34a940d5d13995711d28d201
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **126.1 MB (126128127 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4c4f374606bf28b737d34b1b295629d4550d14b674a8ac39a69d17809edd24f0`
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
# Wed, 09 Dec 2026 19:38:02 GMT
ENV GOSU_VERSION=1.19
# Wed, 09 Dec 2026 19:38:02 GMT
RUN set -eux; 	apk add --no-cache --virtual .gosu-deps ca-certificates dpkg gnupg; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 09 Dec 2026 19:38:02 GMT
RUN set -eux; 	deluser node; 	rm -rf /home/node; 	addgroup -g 1000 ghost; 	adduser -u 1000 -G ghost -h /home/ghost -s /bin/sh -H -D ghost # buildkit
# Wed, 09 Dec 2026 19:38:02 GMT
ENV GHOST_INSTALL=/home/ghost
# Wed, 09 Dec 2026 19:38:02 GMT
ENV GHOST_CONTENT=/home/ghost/content
# Wed, 09 Dec 2026 19:38:02 GMT
ENV GHOST_VERSION=6.82.0
# Wed, 09 Dec 2026 19:38:02 GMT
ENV GHOST_SOURCE=https://github.com/TryGhost/Ghost/archive/refs/tags/v6.82.0.tar.gz
# Wed, 09 Dec 2026 19:38:02 GMT
ENV GHOST_SOURCE_SHA256=d48fe2608cfcb4d31c4e883e6cae460d586e8d718c559bee067c2657f245b70c
# Wed, 09 Dec 2026 19:38:02 GMT
ENV GHOST_THEME_SOURCE_VERSION=1.7.7
# Wed, 09 Dec 2026 19:38:02 GMT
ENV GHOST_THEME_SOURCE=https://github.com/TryGhost/Source/archive/refs/tags/v1.7.7.tar.gz
# Wed, 09 Dec 2026 19:38:02 GMT
ENV GHOST_THEME_SOURCE_SHA256=cac7a6b0406a73bf62333d53a4955eed88f7ec9713abffd62a974435bd815056
# Wed, 09 Dec 2026 19:39:07 GMT
RUN set -eux; 	preBuild="$(find /root /tmp -mindepth 1 | sort)"; 	buildTmp="$(mktemp -d)"; 	mkdir "$buildTmp/home" "$buildTmp/tmp"; 	export HOME="$buildTmp/home" TMPDIR="$buildTmp/tmp" XDG_CACHE_HOME="$buildTmp/cache" XDG_DATA_HOME="$buildTmp/data" npm_config_cache="$buildTmp/npm"; 		npm install --global --prefix "$buildTmp/corepack" corepack@0.37.0; 	export PATH="$buildTmp/corepack/bin:$PATH"; 	corepack enable --install-directory "$buildTmp/corepack/bin"; 		src=/usr/src/ghost; 	mkdir -p "$src"; 	cd "$src"; 	wget -O ghost.tar.gz "$GHOST_SOURCE"; 	echo "$GHOST_SOURCE_SHA256  ghost.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file ghost.tar.gz --strip-components=1; 	rm ghost.tar.gz; 	[ "$(node -p 'require("./ghost/package.json").version')" = "$GHOST_VERSION" ]; 		themeDir='ghost/content/themes/source'; 	mkdir -p "$themeDir"; 	wget -O source.tar.gz "$GHOST_THEME_SOURCE"; 	echo "$GHOST_THEME_SOURCE_SHA256  source.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file source.tar.gz --strip-components=1 --directory "$themeDir"; 	rm source.tar.gz; 	[ "$(node -p 'require(process.argv[1]).version' "./$themeDir/package.json")" = "$GHOST_THEME_SOURCE_VERSION" ]; 		export pnpm_config_enable_global_virtual_store=false CI=true NX_NO_CLOUD=true NX_DAEMON=false NX_TUI=false HUSKY=0; 		pnpm install --frozen-lockfile --no-runtime; 		pnpm --filter-prod 'ghost^...' --recursive run build; 	pnpm --filter ghost run build:tsc; 	pnpm --filter ghost run build:assets; 	GHOST_BUILD_VERSION="$GHOST_VERSION" pnpm nx run @tryghost/admin:build; 	[ -f ghost/core/built/admin/index.html ]; 	[ -d ghost/core/built/embed-renderer ]; 		pnpm --filter ghost --config.inject-workspace-packages=true deploy --prod "$GHOST_INSTALL"; 		cd /; 	rm -rf "$src" "$buildTmp"; 		cd "$GHOST_INSTALL"; 	node scripts/prune.mts "$GHOST_INSTALL" --profile=image; 		ln -s config.production.json config.development.json; 		mv content content.orig; 	mkdir content; 	[ -f content.orig/themes/source/package.json ]; 		chown -R ghost:ghost "$GHOST_INSTALL"; 		unset HOME TMPDIR; 	newTmp="$(find /tmp -mindepth 1 -maxdepth 1 | grep -vxF "$preBuild" || :)"; 	[ -z "$newTmp" ] || rm -rf $newTmp; 	leftovers="$(find /root /tmp -mindepth 1 | grep -vxF "$preBuild" || :)"; 	if [ -n "$leftovers" ]; then echo >&2 "error: the build left files behind:"; echo >&2 "$leftovers"; exit 1; fi; 		node --version; 	gosu ghost node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Wed, 09 Dec 2026 19:39:07 GMT
ENV NODE_ENV=production
# Wed, 09 Dec 2026 19:39:07 GMT
COPY --chown=ghost:ghost config.production.json /home/ghost/ # buildkit
# Wed, 09 Dec 2026 19:39:07 GMT
RUN set -eux; 	chmod 1777 "$GHOST_CONTENT"; 	cd "$GHOST_INSTALL"; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_VERSION" ]; 	node -e 'JSON.parse(require("fs").readFileSync("config.production.json"))'; 	[ "$(readlink -f config.development.json)" = "$GHOST_INSTALL/config.production.json" ] # buildkit
# Wed, 09 Dec 2026 19:39:07 GMT
WORKDIR /home/ghost
# Wed, 09 Dec 2026 19:39:07 GMT
VOLUME [/home/ghost/content]
# Wed, 09 Dec 2026 19:39:07 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 19:39:07 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 19:39:07 GMT
EXPOSE map[2368/tcp:{}]
# Wed, 09 Dec 2026 19:39:07 GMT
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
	-	`sha256:2c5d7bfdb97ea39dbe0d698c8dc3a74f76ff6ff95f0b5ce899dac825cdb7b40b`  
		Last Modified: Wed, 09 Dec 2026 19:39:29 GMT  
		Size: 853.8 KB (853759 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8366bbf04e4c3b1919b732f173e4e300c83458bb46884115f891d364f16caaa5`  
		Last Modified: Wed, 09 Dec 2026 19:39:29 GMT  
		Size: 933.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4fc175271dd1fac9fdb9a5c3467639719406f30f04ebbfc6720c90fa506c52e9`  
		Last Modified: Wed, 09 Dec 2026 19:39:31 GMT  
		Size: 57.2 MB (57243374 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4bc9ab595c71b94b3592707b38651412c3d46cde0e918f9e6376f6fdc98a7013`  
		Last Modified: Wed, 09 Dec 2026 19:39:29 GMT  
		Size: 377.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a80e7e87bf2a5710228c5e514c1902e8767ee319ea7b5fedccb7925d7080e840`  
		Last Modified: Wed, 09 Dec 2026 19:39:30 GMT  
		Size: 146.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c3cbf4d346bcfaa2912c6535d4629de5164477341bafb2a672e99e8caa0412ce`  
		Last Modified: Wed, 09 Dec 2026 19:39:31 GMT  
		Size: 1.8 KB (1826 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6-next-alpine` - unknown; unknown

```console
$ docker pull ghost@sha256:4dad875b98fc5a408f6d1e7363b6281c7a22b6458861a7bbd7fa5f12f8143448
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.6 MB (1637254 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f591ba0f2486f9a04af1922b5ebb27dcb31f1294fd33cb8af9a14a94c964fe1f`

```dockerfile
```

-	Layers:
	-	`sha256:79688fc60463d0fb2ab4edb56b3aeb164246e962c909f21cb2f6adffc1630fb7`  
		Last Modified: Wed, 09 Dec 2026 19:39:30 GMT  
		Size: 1.6 MB (1596903 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2d3aa4846538942ed7f2c7cba960b308b3b8f9c51e982a37e175432cfefdb40d`  
		Last Modified: Wed, 09 Dec 2026 19:39:29 GMT  
		Size: 40.4 KB (40351 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:6-next-alpine3.24`

```console
$ docker pull ghost@sha256:b3dec5714e828a6d4b10a9bd0492a1f1cfa33b81d091596f2f201e08a4f7f97a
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
$ docker pull ghost@sha256:9aada51bcd3baa1473193175416df2725b072c8e34a940d5d13995711d28d201
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **126.1 MB (126128127 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4c4f374606bf28b737d34b1b295629d4550d14b674a8ac39a69d17809edd24f0`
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
# Wed, 09 Dec 2026 19:38:02 GMT
ENV GOSU_VERSION=1.19
# Wed, 09 Dec 2026 19:38:02 GMT
RUN set -eux; 	apk add --no-cache --virtual .gosu-deps ca-certificates dpkg gnupg; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 09 Dec 2026 19:38:02 GMT
RUN set -eux; 	deluser node; 	rm -rf /home/node; 	addgroup -g 1000 ghost; 	adduser -u 1000 -G ghost -h /home/ghost -s /bin/sh -H -D ghost # buildkit
# Wed, 09 Dec 2026 19:38:02 GMT
ENV GHOST_INSTALL=/home/ghost
# Wed, 09 Dec 2026 19:38:02 GMT
ENV GHOST_CONTENT=/home/ghost/content
# Wed, 09 Dec 2026 19:38:02 GMT
ENV GHOST_VERSION=6.82.0
# Wed, 09 Dec 2026 19:38:02 GMT
ENV GHOST_SOURCE=https://github.com/TryGhost/Ghost/archive/refs/tags/v6.82.0.tar.gz
# Wed, 09 Dec 2026 19:38:02 GMT
ENV GHOST_SOURCE_SHA256=d48fe2608cfcb4d31c4e883e6cae460d586e8d718c559bee067c2657f245b70c
# Wed, 09 Dec 2026 19:38:02 GMT
ENV GHOST_THEME_SOURCE_VERSION=1.7.7
# Wed, 09 Dec 2026 19:38:02 GMT
ENV GHOST_THEME_SOURCE=https://github.com/TryGhost/Source/archive/refs/tags/v1.7.7.tar.gz
# Wed, 09 Dec 2026 19:38:02 GMT
ENV GHOST_THEME_SOURCE_SHA256=cac7a6b0406a73bf62333d53a4955eed88f7ec9713abffd62a974435bd815056
# Wed, 09 Dec 2026 19:39:07 GMT
RUN set -eux; 	preBuild="$(find /root /tmp -mindepth 1 | sort)"; 	buildTmp="$(mktemp -d)"; 	mkdir "$buildTmp/home" "$buildTmp/tmp"; 	export HOME="$buildTmp/home" TMPDIR="$buildTmp/tmp" XDG_CACHE_HOME="$buildTmp/cache" XDG_DATA_HOME="$buildTmp/data" npm_config_cache="$buildTmp/npm"; 		npm install --global --prefix "$buildTmp/corepack" corepack@0.37.0; 	export PATH="$buildTmp/corepack/bin:$PATH"; 	corepack enable --install-directory "$buildTmp/corepack/bin"; 		src=/usr/src/ghost; 	mkdir -p "$src"; 	cd "$src"; 	wget -O ghost.tar.gz "$GHOST_SOURCE"; 	echo "$GHOST_SOURCE_SHA256  ghost.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file ghost.tar.gz --strip-components=1; 	rm ghost.tar.gz; 	[ "$(node -p 'require("./ghost/package.json").version')" = "$GHOST_VERSION" ]; 		themeDir='ghost/content/themes/source'; 	mkdir -p "$themeDir"; 	wget -O source.tar.gz "$GHOST_THEME_SOURCE"; 	echo "$GHOST_THEME_SOURCE_SHA256  source.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file source.tar.gz --strip-components=1 --directory "$themeDir"; 	rm source.tar.gz; 	[ "$(node -p 'require(process.argv[1]).version' "./$themeDir/package.json")" = "$GHOST_THEME_SOURCE_VERSION" ]; 		export pnpm_config_enable_global_virtual_store=false CI=true NX_NO_CLOUD=true NX_DAEMON=false NX_TUI=false HUSKY=0; 		pnpm install --frozen-lockfile --no-runtime; 		pnpm --filter-prod 'ghost^...' --recursive run build; 	pnpm --filter ghost run build:tsc; 	pnpm --filter ghost run build:assets; 	GHOST_BUILD_VERSION="$GHOST_VERSION" pnpm nx run @tryghost/admin:build; 	[ -f ghost/core/built/admin/index.html ]; 	[ -d ghost/core/built/embed-renderer ]; 		pnpm --filter ghost --config.inject-workspace-packages=true deploy --prod "$GHOST_INSTALL"; 		cd /; 	rm -rf "$src" "$buildTmp"; 		cd "$GHOST_INSTALL"; 	node scripts/prune.mts "$GHOST_INSTALL" --profile=image; 		ln -s config.production.json config.development.json; 		mv content content.orig; 	mkdir content; 	[ -f content.orig/themes/source/package.json ]; 		chown -R ghost:ghost "$GHOST_INSTALL"; 		unset HOME TMPDIR; 	newTmp="$(find /tmp -mindepth 1 -maxdepth 1 | grep -vxF "$preBuild" || :)"; 	[ -z "$newTmp" ] || rm -rf $newTmp; 	leftovers="$(find /root /tmp -mindepth 1 | grep -vxF "$preBuild" || :)"; 	if [ -n "$leftovers" ]; then echo >&2 "error: the build left files behind:"; echo >&2 "$leftovers"; exit 1; fi; 		node --version; 	gosu ghost node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Wed, 09 Dec 2026 19:39:07 GMT
ENV NODE_ENV=production
# Wed, 09 Dec 2026 19:39:07 GMT
COPY --chown=ghost:ghost config.production.json /home/ghost/ # buildkit
# Wed, 09 Dec 2026 19:39:07 GMT
RUN set -eux; 	chmod 1777 "$GHOST_CONTENT"; 	cd "$GHOST_INSTALL"; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_VERSION" ]; 	node -e 'JSON.parse(require("fs").readFileSync("config.production.json"))'; 	[ "$(readlink -f config.development.json)" = "$GHOST_INSTALL/config.production.json" ] # buildkit
# Wed, 09 Dec 2026 19:39:07 GMT
WORKDIR /home/ghost
# Wed, 09 Dec 2026 19:39:07 GMT
VOLUME [/home/ghost/content]
# Wed, 09 Dec 2026 19:39:07 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 19:39:07 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 19:39:07 GMT
EXPOSE map[2368/tcp:{}]
# Wed, 09 Dec 2026 19:39:07 GMT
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
	-	`sha256:2c5d7bfdb97ea39dbe0d698c8dc3a74f76ff6ff95f0b5ce899dac825cdb7b40b`  
		Last Modified: Wed, 09 Dec 2026 19:39:29 GMT  
		Size: 853.8 KB (853759 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8366bbf04e4c3b1919b732f173e4e300c83458bb46884115f891d364f16caaa5`  
		Last Modified: Wed, 09 Dec 2026 19:39:29 GMT  
		Size: 933.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4fc175271dd1fac9fdb9a5c3467639719406f30f04ebbfc6720c90fa506c52e9`  
		Last Modified: Wed, 09 Dec 2026 19:39:31 GMT  
		Size: 57.2 MB (57243374 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4bc9ab595c71b94b3592707b38651412c3d46cde0e918f9e6376f6fdc98a7013`  
		Last Modified: Wed, 09 Dec 2026 19:39:29 GMT  
		Size: 377.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a80e7e87bf2a5710228c5e514c1902e8767ee319ea7b5fedccb7925d7080e840`  
		Last Modified: Wed, 09 Dec 2026 19:39:30 GMT  
		Size: 146.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c3cbf4d346bcfaa2912c6535d4629de5164477341bafb2a672e99e8caa0412ce`  
		Last Modified: Wed, 09 Dec 2026 19:39:31 GMT  
		Size: 1.8 KB (1826 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6-next-alpine3.24` - unknown; unknown

```console
$ docker pull ghost@sha256:4dad875b98fc5a408f6d1e7363b6281c7a22b6458861a7bbd7fa5f12f8143448
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.6 MB (1637254 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f591ba0f2486f9a04af1922b5ebb27dcb31f1294fd33cb8af9a14a94c964fe1f`

```dockerfile
```

-	Layers:
	-	`sha256:79688fc60463d0fb2ab4edb56b3aeb164246e962c909f21cb2f6adffc1630fb7`  
		Last Modified: Wed, 09 Dec 2026 19:39:30 GMT  
		Size: 1.6 MB (1596903 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2d3aa4846538942ed7f2c7cba960b308b3b8f9c51e982a37e175432cfefdb40d`  
		Last Modified: Wed, 09 Dec 2026 19:39:29 GMT  
		Size: 40.4 KB (40351 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:6-next-trixie`

```console
$ docker pull ghost@sha256:e9636af8be0d04f3d73140cf97a9d35c63086a16e6b4de2710f1df600372207b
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
$ docker pull ghost@sha256:61fddf176cff52c299f30815023dc4fdd9909695655629b147a7e7f66d8efdaa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **149.2 MB (149190149 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3e12c5c198a7be92cfa5a53748ebecb5185ee12394ef6560547d723394b56dd5`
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
# Wed, 09 Dec 2026 17:53:05 GMT
ENV GOSU_VERSION=1.19
# Wed, 09 Dec 2026 17:53:05 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-mark manual ca-certificates > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 09 Dec 2026 17:53:05 GMT
RUN set -eux; 	deluser node; 	rm -rf /home/node; 	groupadd --gid 1000 ghost; 	useradd --uid 1000 --gid 1000 --home-dir /home/ghost --no-create-home --shell /bin/bash ghost # buildkit
# Wed, 09 Dec 2026 17:53:05 GMT
ENV GHOST_INSTALL=/home/ghost
# Wed, 09 Dec 2026 17:53:05 GMT
ENV GHOST_CONTENT=/home/ghost/content
# Wed, 09 Dec 2026 17:53:05 GMT
ENV GHOST_VERSION=6.82.0
# Wed, 09 Dec 2026 17:53:05 GMT
ENV GHOST_SOURCE=https://github.com/TryGhost/Ghost/archive/refs/tags/v6.82.0.tar.gz
# Wed, 09 Dec 2026 17:53:05 GMT
ENV GHOST_SOURCE_SHA256=d48fe2608cfcb4d31c4e883e6cae460d586e8d718c559bee067c2657f245b70c
# Wed, 09 Dec 2026 17:53:05 GMT
ENV GHOST_THEME_SOURCE_VERSION=1.7.7
# Wed, 09 Dec 2026 17:53:05 GMT
ENV GHOST_THEME_SOURCE=https://github.com/TryGhost/Source/archive/refs/tags/v1.7.7.tar.gz
# Wed, 09 Dec 2026 17:53:05 GMT
ENV GHOST_THEME_SOURCE_SHA256=cac7a6b0406a73bf62333d53a4955eed88f7ec9713abffd62a974435bd815056
# Wed, 09 Dec 2026 17:54:13 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates wget; 		preBuild="$(find /root /tmp -mindepth 1 | sort)"; 	buildTmp="$(mktemp -d)"; 	mkdir "$buildTmp/home" "$buildTmp/tmp"; 	export HOME="$buildTmp/home" TMPDIR="$buildTmp/tmp" XDG_CACHE_HOME="$buildTmp/cache" XDG_DATA_HOME="$buildTmp/data" npm_config_cache="$buildTmp/npm"; 		npm install --global --prefix "$buildTmp/corepack" corepack@0.37.0; 	export PATH="$buildTmp/corepack/bin:$PATH"; 	corepack enable --install-directory "$buildTmp/corepack/bin"; 		src=/usr/src/ghost; 	mkdir -p "$src"; 	cd "$src"; 	wget -O ghost.tar.gz "$GHOST_SOURCE"; 	echo "$GHOST_SOURCE_SHA256  ghost.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file ghost.tar.gz --strip-components=1; 	rm ghost.tar.gz; 	[ "$(node -p 'require("./ghost/package.json").version')" = "$GHOST_VERSION" ]; 		themeDir='ghost/content/themes/source'; 	mkdir -p "$themeDir"; 	wget -O source.tar.gz "$GHOST_THEME_SOURCE"; 	echo "$GHOST_THEME_SOURCE_SHA256  source.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file source.tar.gz --strip-components=1 --directory "$themeDir"; 	rm source.tar.gz; 	[ "$(node -p 'require(process.argv[1]).version' "./$themeDir/package.json")" = "$GHOST_THEME_SOURCE_VERSION" ]; 		export pnpm_config_enable_global_virtual_store=false CI=true NX_NO_CLOUD=true NX_DAEMON=false NX_TUI=false HUSKY=0; 		pnpm install --frozen-lockfile --no-runtime; 		pnpm --filter-prod 'ghost^...' --recursive run build; 	pnpm --filter ghost run build:tsc; 	pnpm --filter ghost run build:assets; 	GHOST_BUILD_VERSION="$GHOST_VERSION" pnpm nx run @tryghost/admin:build; 	[ -f ghost/core/built/admin/index.html ]; 	[ -d ghost/core/built/embed-renderer ]; 		pnpm --filter ghost --config.inject-workspace-packages=true deploy --prod "$GHOST_INSTALL"; 		cd /; 	rm -rf "$src" "$buildTmp"; 		cd "$GHOST_INSTALL"; 	node scripts/prune.mts "$GHOST_INSTALL" --profile=image; 		ln -s config.production.json config.development.json; 		mv content content.orig; 	mkdir content; 	[ -f content.orig/themes/source/package.json ]; 		chown -R ghost:ghost "$GHOST_INSTALL"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		unset HOME TMPDIR; 	newTmp="$(find /tmp -mindepth 1 -maxdepth 1 | grep -vxF "$preBuild" || :)"; 	[ -z "$newTmp" ] || rm -rf $newTmp; 	leftovers="$(find /root /tmp -mindepth 1 | grep -vxF "$preBuild" || :)"; 	if [ -n "$leftovers" ]; then echo >&2 "error: the build left files behind:"; echo >&2 "$leftovers"; exit 1; fi; 		node --version; 	gosu ghost node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Wed, 09 Dec 2026 17:54:13 GMT
ENV NODE_ENV=production
# Wed, 09 Dec 2026 17:54:13 GMT
COPY --chown=ghost:ghost config.production.json /home/ghost/ # buildkit
# Wed, 09 Dec 2026 17:54:13 GMT
RUN set -eux; 	chmod 1777 "$GHOST_CONTENT"; 	cd "$GHOST_INSTALL"; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_VERSION" ]; 	node -e 'JSON.parse(require("fs").readFileSync("config.production.json"))'; 	[ "$(readlink -f config.development.json)" = "$GHOST_INSTALL/config.production.json" ] # buildkit
# Wed, 09 Dec 2026 17:54:13 GMT
WORKDIR /home/ghost
# Wed, 09 Dec 2026 17:54:13 GMT
VOLUME [/home/ghost/content]
# Wed, 09 Dec 2026 17:54:13 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 17:54:13 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 17:54:13 GMT
EXPOSE map[2368/tcp:{}]
# Wed, 09 Dec 2026 17:54:13 GMT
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
	-	`sha256:1f9e0db39b43194bd40caa32eeec9f6d5efe9489288c8547014392693b8a1a3f`  
		Last Modified: Wed, 09 Dec 2026 17:54:36 GMT  
		Size: 2.0 MB (2010582 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fef68fcdd0b7a0d77802824690af1c3e962657fc6b40593ad74560bb61f0d444`  
		Last Modified: Wed, 09 Dec 2026 17:54:36 GMT  
		Size: 1.2 KB (1243 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0a620ab3e63a185bc6130843f04e2dd8b7a3a650e7e697eb138274950f4eb3a6`  
		Last Modified: Wed, 09 Dec 2026 17:54:38 GMT  
		Size: 57.1 MB (57149763 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:43cce0b44627d4ec29d67158a7dcb529d391359275b9e133d2bf3aec4d74c0f3`  
		Last Modified: Wed, 09 Dec 2026 17:54:36 GMT  
		Size: 379.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7786eebc87c976eeb43c009d201c1b4de4684cb885b9e11485207e75fb0188e2`  
		Last Modified: Wed, 09 Dec 2026 17:54:37 GMT  
		Size: 147.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f04784e70c3f4b92314b8b99670f0d0fcd97ffe29dfd26b7391146a1c6444529`  
		Last Modified: Wed, 09 Dec 2026 17:54:37 GMT  
		Size: 1.8 KB (1830 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6-next-trixie` - unknown; unknown

```console
$ docker pull ghost@sha256:cffd91400ca9c08705aeccb89f18147d4824c7a75029bc37eb4f5322a8ae5ba9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3664653 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d9b7c1a878a7a3dd332daee226eb79f016387178f557134cb6ce61a02d65050b`

```dockerfile
```

-	Layers:
	-	`sha256:47f1ece6336dea13d864e3ca6b138c54f0ecc37dee320867c42413f7a5985d40`  
		Last Modified: Wed, 09 Dec 2026 17:54:36 GMT  
		Size: 3.6 MB (3620456 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f8f63014427869a1c8f89f9eee2e4a938b0246a27bc1e4d04aeb3d2959696291`  
		Last Modified: Wed, 09 Dec 2026 17:54:36 GMT  
		Size: 44.2 KB (44197 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:6.83`

```console
$ docker pull ghost@sha256:ec68779e0aa0a9c508eddc2470df544a7939ef25f804f8f76c1e54b3dfbb06cd
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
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

## `ghost:6.83-alpine`

```console
$ docker pull ghost@sha256:bdc73517da4ad186eac5908afcddb185068e81955896b98217bbc096ed70fbac
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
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

## `ghost:6.83-alpine3.24`

```console
$ docker pull ghost@sha256:bdc73517da4ad186eac5908afcddb185068e81955896b98217bbc096ed70fbac
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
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

## `ghost:6.83-bookworm`

```console
$ docker pull ghost@sha256:ec68779e0aa0a9c508eddc2470df544a7939ef25f804f8f76c1e54b3dfbb06cd
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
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

## `ghost:6.83-next`

```console
$ docker pull ghost@sha256:9c569d7cb1d68c4d3b50a5f4c8c098d019a401cf1a07b456c7f61d80d6b0e576
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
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

## `ghost:6.83-next-alpine`

```console
$ docker pull ghost@sha256:e320a1c9e2bc279c82c006dc8ca8ee6cd337c6be15179d36a1f7c98b289cb059
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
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

## `ghost:6.83-next-alpine3.24`

```console
$ docker pull ghost@sha256:e320a1c9e2bc279c82c006dc8ca8ee6cd337c6be15179d36a1f7c98b289cb059
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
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

## `ghost:6.83-next-trixie`

```console
$ docker pull ghost@sha256:9c569d7cb1d68c4d3b50a5f4c8c098d019a401cf1a07b456c7f61d80d6b0e576
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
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

## `ghost:6.83.0`

```console
$ docker pull ghost@sha256:ec68779e0aa0a9c508eddc2470df544a7939ef25f804f8f76c1e54b3dfbb06cd
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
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

## `ghost:6.83.0-alpine`

```console
$ docker pull ghost@sha256:bdc73517da4ad186eac5908afcddb185068e81955896b98217bbc096ed70fbac
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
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

## `ghost:6.83.0-alpine3.24`

```console
$ docker pull ghost@sha256:bdc73517da4ad186eac5908afcddb185068e81955896b98217bbc096ed70fbac
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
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

## `ghost:6.83.0-bookworm`

```console
$ docker pull ghost@sha256:ec68779e0aa0a9c508eddc2470df544a7939ef25f804f8f76c1e54b3dfbb06cd
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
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

## `ghost:6.83.0-next`

```console
$ docker pull ghost@sha256:9c569d7cb1d68c4d3b50a5f4c8c098d019a401cf1a07b456c7f61d80d6b0e576
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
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

## `ghost:6.83.0-next-alpine`

```console
$ docker pull ghost@sha256:e320a1c9e2bc279c82c006dc8ca8ee6cd337c6be15179d36a1f7c98b289cb059
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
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

## `ghost:6.83.0-next-alpine3.24`

```console
$ docker pull ghost@sha256:e320a1c9e2bc279c82c006dc8ca8ee6cd337c6be15179d36a1f7c98b289cb059
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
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

## `ghost:6.83.0-next-trixie`

```console
$ docker pull ghost@sha256:9c569d7cb1d68c4d3b50a5f4c8c098d019a401cf1a07b456c7f61d80d6b0e576
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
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

## `ghost:alpine`

```console
$ docker pull ghost@sha256:411d33101a3833ab6a12656234ce9c64cd2fec3670579e5bff79fdac539a65ba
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
$ docker pull ghost@sha256:cc2a5df81593f72b68106b275e0fe2221546aabb74411ee1e3553317dd5e9581
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **195.2 MB (195181095 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:99d25bf9bc4c18714b6d53dd97765e14de5dc019b59699935bf5038930854eab`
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
# Wed, 09 Dec 2026 21:29:44 GMT
RUN apk add --no-cache 		bash # buildkit
# Wed, 09 Dec 2026 21:29:48 GMT
ENV GOSU_VERSION=1.19
# Wed, 09 Dec 2026 21:29:48 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 09 Dec 2026 21:29:48 GMT
ENV NODE_ENV=production
# Wed, 09 Dec 2026 21:29:48 GMT
ENV GHOST_CLI_VERSION=1.35.0
# Wed, 09 Dec 2026 21:29:48 GMT
ENV GHOST_CLI_SHA=afc4ce08a018be8bbf8592c86af1cafc94a40cee
# Wed, 09 Dec 2026 21:29:48 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Wed, 09 Dec 2026 21:29:53 GMT
RUN set -eux; 		apk add --no-cache --virtual .ghost-cli-deps git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apk del --no-network .ghost-cli-deps; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Wed, 09 Dec 2026 21:29:53 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Wed, 09 Dec 2026 21:29:53 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Wed, 09 Dec 2026 21:29:53 GMT
ENV GHOST_VERSION=6.82.0
# Wed, 09 Dec 2026 21:30:09 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		apk add --no-cache --virtual .build-deps-ghost g++ linux-headers make python3 py3-setuptools; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apk del --no-network .build-deps-ghost; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Wed, 09 Dec 2026 21:30:09 GMT
WORKDIR /var/lib/ghost
# Wed, 09 Dec 2026 21:30:09 GMT
VOLUME [/var/lib/ghost/content]
# Wed, 09 Dec 2026 21:30:09 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 21:30:09 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 21:30:09 GMT
EXPOSE map[2368/tcp:{}]
# Wed, 09 Dec 2026 21:30:09 GMT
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
	-	`sha256:c71bece605a42ae98863a56a0543ca12e0da291849d67f3ff0d72ab7bc7bbef9`  
		Last Modified: Wed, 09 Dec 2026 21:30:50 GMT  
		Size: 892.0 KB (891985 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:27d35973c65db252feb07ad2b8af3dbca9c1c80db7af9f4230b97435bf4b863d`  
		Last Modified: Wed, 09 Dec 2026 21:30:50 GMT  
		Size: 857.7 KB (857709 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:83a3eaa13960b7a1bfc22f1ea18e37c8051e654cc59fd0df9a2a56db55c81d91`  
		Last Modified: Wed, 09 Dec 2026 21:30:51 GMT  
		Size: 10.2 MB (10200635 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:890f37c0f76ca789c4eb05f74ac3b85baee3c519c6a44e1c4a5eaa4e2a2fc540`  
		Last Modified: Wed, 09 Dec 2026 21:30:54 GMT  
		Size: 122.1 MB (122063149 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:32bd0d6fb907d49bb162cc68218de01a860b7de1a234323fe1183bf6e8cd3468`  
		Last Modified: Wed, 09 Dec 2026 21:30:52 GMT  
		Size: 536.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:alpine` - unknown; unknown

```console
$ docker pull ghost@sha256:1e2ce9718bbd8e8aa7400a220c14250e028bb1c5a4ed87d65a69ac6844b92a0e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2124023 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:997dd157d6adba1e64c1c577a14172e040ed458c332ef397cacd1276171c0b87`

```dockerfile
```

-	Layers:
	-	`sha256:0282122d348868ab0f53b9da73541983bc570827657cb21c9c67e88fdf1bd494`  
		Last Modified: Wed, 09 Dec 2026 21:30:50 GMT  
		Size: 2.1 MB (2089913 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0f8b06e09769cfc294ec7ec61b2c70b8fddcc75047dc73b49d8518dde00e66d5`  
		Last Modified: Wed, 09 Dec 2026 21:30:50 GMT  
		Size: 34.1 KB (34110 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:alpine3.24`

```console
$ docker pull ghost@sha256:411d33101a3833ab6a12656234ce9c64cd2fec3670579e5bff79fdac539a65ba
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
$ docker pull ghost@sha256:cc2a5df81593f72b68106b275e0fe2221546aabb74411ee1e3553317dd5e9581
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **195.2 MB (195181095 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:99d25bf9bc4c18714b6d53dd97765e14de5dc019b59699935bf5038930854eab`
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
# Wed, 09 Dec 2026 21:29:44 GMT
RUN apk add --no-cache 		bash # buildkit
# Wed, 09 Dec 2026 21:29:48 GMT
ENV GOSU_VERSION=1.19
# Wed, 09 Dec 2026 21:29:48 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 09 Dec 2026 21:29:48 GMT
ENV NODE_ENV=production
# Wed, 09 Dec 2026 21:29:48 GMT
ENV GHOST_CLI_VERSION=1.35.0
# Wed, 09 Dec 2026 21:29:48 GMT
ENV GHOST_CLI_SHA=afc4ce08a018be8bbf8592c86af1cafc94a40cee
# Wed, 09 Dec 2026 21:29:48 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Wed, 09 Dec 2026 21:29:53 GMT
RUN set -eux; 		apk add --no-cache --virtual .ghost-cli-deps git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apk del --no-network .ghost-cli-deps; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Wed, 09 Dec 2026 21:29:53 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Wed, 09 Dec 2026 21:29:53 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Wed, 09 Dec 2026 21:29:53 GMT
ENV GHOST_VERSION=6.82.0
# Wed, 09 Dec 2026 21:30:09 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		apk add --no-cache --virtual .build-deps-ghost g++ linux-headers make python3 py3-setuptools; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apk del --no-network .build-deps-ghost; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Wed, 09 Dec 2026 21:30:09 GMT
WORKDIR /var/lib/ghost
# Wed, 09 Dec 2026 21:30:09 GMT
VOLUME [/var/lib/ghost/content]
# Wed, 09 Dec 2026 21:30:09 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 21:30:09 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 21:30:09 GMT
EXPOSE map[2368/tcp:{}]
# Wed, 09 Dec 2026 21:30:09 GMT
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
	-	`sha256:c71bece605a42ae98863a56a0543ca12e0da291849d67f3ff0d72ab7bc7bbef9`  
		Last Modified: Wed, 09 Dec 2026 21:30:50 GMT  
		Size: 892.0 KB (891985 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:27d35973c65db252feb07ad2b8af3dbca9c1c80db7af9f4230b97435bf4b863d`  
		Last Modified: Wed, 09 Dec 2026 21:30:50 GMT  
		Size: 857.7 KB (857709 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:83a3eaa13960b7a1bfc22f1ea18e37c8051e654cc59fd0df9a2a56db55c81d91`  
		Last Modified: Wed, 09 Dec 2026 21:30:51 GMT  
		Size: 10.2 MB (10200635 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:890f37c0f76ca789c4eb05f74ac3b85baee3c519c6a44e1c4a5eaa4e2a2fc540`  
		Last Modified: Wed, 09 Dec 2026 21:30:54 GMT  
		Size: 122.1 MB (122063149 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:32bd0d6fb907d49bb162cc68218de01a860b7de1a234323fe1183bf6e8cd3468`  
		Last Modified: Wed, 09 Dec 2026 21:30:52 GMT  
		Size: 536.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:alpine3.24` - unknown; unknown

```console
$ docker pull ghost@sha256:1e2ce9718bbd8e8aa7400a220c14250e028bb1c5a4ed87d65a69ac6844b92a0e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2124023 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:997dd157d6adba1e64c1c577a14172e040ed458c332ef397cacd1276171c0b87`

```dockerfile
```

-	Layers:
	-	`sha256:0282122d348868ab0f53b9da73541983bc570827657cb21c9c67e88fdf1bd494`  
		Last Modified: Wed, 09 Dec 2026 21:30:50 GMT  
		Size: 2.1 MB (2089913 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0f8b06e09769cfc294ec7ec61b2c70b8fddcc75047dc73b49d8518dde00e66d5`  
		Last Modified: Wed, 09 Dec 2026 21:30:50 GMT  
		Size: 34.1 KB (34110 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:bookworm`

```console
$ docker pull ghost@sha256:21bb990c6a72c181814574396739692a8702874fe5a4780e50e0864862c9002a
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
$ docker pull ghost@sha256:0926d68c8ee9cff2d2eb341897ab7e8fbb22374ad78221badca1a58612d1cd35
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **220.1 MB (220081625 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:047295c1aafda8e3b30eb467f80446eb09c8ef3e4260fe0c15aa15b6b33c3c57`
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
# Wed, 09 Dec 2026 17:53:01 GMT
ENV GOSU_VERSION=1.19
# Wed, 09 Dec 2026 17:53:01 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 09 Dec 2026 17:53:01 GMT
ENV NODE_ENV=production
# Wed, 09 Dec 2026 17:53:01 GMT
ENV GHOST_CLI_VERSION=1.35.0
# Wed, 09 Dec 2026 17:53:01 GMT
ENV GHOST_CLI_SHA=afc4ce08a018be8bbf8592c86af1cafc94a40cee
# Wed, 09 Dec 2026 17:53:01 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Wed, 09 Dec 2026 17:53:14 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Wed, 09 Dec 2026 17:53:14 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Wed, 09 Dec 2026 17:53:14 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Wed, 09 Dec 2026 17:53:14 GMT
ENV GHOST_VERSION=6.82.0
# Wed, 09 Dec 2026 17:53:45 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends g++ make python3; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Wed, 09 Dec 2026 17:53:46 GMT
WORKDIR /var/lib/ghost
# Wed, 09 Dec 2026 17:53:46 GMT
VOLUME [/var/lib/ghost/content]
# Wed, 09 Dec 2026 17:53:46 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 17:53:46 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 17:53:46 GMT
EXPOSE map[2368/tcp:{}]
# Wed, 09 Dec 2026 17:53:46 GMT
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
	-	`sha256:6f011dbc16c0aef616f7928a0ce4b01c5e77b97f43a00bc4d6116de6caec048a`  
		Last Modified: Wed, 09 Dec 2026 17:54:27 GMT  
		Size: 1.2 MB (1201994 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0432388eebe78639df6e4327ea0d4d87eca1e57fb0adc4ae9bedb67ef4bef994`  
		Last Modified: Wed, 09 Dec 2026 17:54:27 GMT  
		Size: 10.7 MB (10655313 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:07d17948954b8cd7052b61fa290f05a82a84e3e97006e4ca209e8ae9561fd4d6`  
		Last Modified: Wed, 09 Dec 2026 17:54:30 GMT  
		Size: 128.3 MB (128326330 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7932e1a14984436a89d4c9eaab123bf537f0e140e3a7e9ba04132bae82ea47d4`  
		Last Modified: Wed, 09 Dec 2026 17:54:26 GMT  
		Size: 540.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:bookworm` - unknown; unknown

```console
$ docker pull ghost@sha256:8a5a0df0f8553da8c97ead29a8c74f24b08fab7aed17086e5a6231f477cba041
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4335765 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ad9068f324d621d9ab182794018063e74d2389c5b82a82da31b91795e29b501a`

```dockerfile
```

-	Layers:
	-	`sha256:3da14d18b619df45b0780e3ac3474ff11c245309c0cd55319f1d9c476017b2f1`  
		Last Modified: Wed, 09 Dec 2026 17:54:27 GMT  
		Size: 4.3 MB (4300896 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ab61efded603236dad7cfb93847f92d519c6b857ef4b6be5a8ac8a3668b119b1`  
		Last Modified: Wed, 09 Dec 2026 17:54:26 GMT  
		Size: 34.9 KB (34869 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:latest`

```console
$ docker pull ghost@sha256:21bb990c6a72c181814574396739692a8702874fe5a4780e50e0864862c9002a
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
$ docker pull ghost@sha256:0926d68c8ee9cff2d2eb341897ab7e8fbb22374ad78221badca1a58612d1cd35
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **220.1 MB (220081625 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:047295c1aafda8e3b30eb467f80446eb09c8ef3e4260fe0c15aa15b6b33c3c57`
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
# Wed, 09 Dec 2026 17:53:01 GMT
ENV GOSU_VERSION=1.19
# Wed, 09 Dec 2026 17:53:01 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 09 Dec 2026 17:53:01 GMT
ENV NODE_ENV=production
# Wed, 09 Dec 2026 17:53:01 GMT
ENV GHOST_CLI_VERSION=1.35.0
# Wed, 09 Dec 2026 17:53:01 GMT
ENV GHOST_CLI_SHA=afc4ce08a018be8bbf8592c86af1cafc94a40cee
# Wed, 09 Dec 2026 17:53:01 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Wed, 09 Dec 2026 17:53:14 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Wed, 09 Dec 2026 17:53:14 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Wed, 09 Dec 2026 17:53:14 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Wed, 09 Dec 2026 17:53:14 GMT
ENV GHOST_VERSION=6.82.0
# Wed, 09 Dec 2026 17:53:45 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends g++ make python3; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Wed, 09 Dec 2026 17:53:46 GMT
WORKDIR /var/lib/ghost
# Wed, 09 Dec 2026 17:53:46 GMT
VOLUME [/var/lib/ghost/content]
# Wed, 09 Dec 2026 17:53:46 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 17:53:46 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 17:53:46 GMT
EXPOSE map[2368/tcp:{}]
# Wed, 09 Dec 2026 17:53:46 GMT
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
	-	`sha256:6f011dbc16c0aef616f7928a0ce4b01c5e77b97f43a00bc4d6116de6caec048a`  
		Last Modified: Wed, 09 Dec 2026 17:54:27 GMT  
		Size: 1.2 MB (1201994 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0432388eebe78639df6e4327ea0d4d87eca1e57fb0adc4ae9bedb67ef4bef994`  
		Last Modified: Wed, 09 Dec 2026 17:54:27 GMT  
		Size: 10.7 MB (10655313 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:07d17948954b8cd7052b61fa290f05a82a84e3e97006e4ca209e8ae9561fd4d6`  
		Last Modified: Wed, 09 Dec 2026 17:54:30 GMT  
		Size: 128.3 MB (128326330 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7932e1a14984436a89d4c9eaab123bf537f0e140e3a7e9ba04132bae82ea47d4`  
		Last Modified: Wed, 09 Dec 2026 17:54:26 GMT  
		Size: 540.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:latest` - unknown; unknown

```console
$ docker pull ghost@sha256:8a5a0df0f8553da8c97ead29a8c74f24b08fab7aed17086e5a6231f477cba041
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4335765 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ad9068f324d621d9ab182794018063e74d2389c5b82a82da31b91795e29b501a`

```dockerfile
```

-	Layers:
	-	`sha256:3da14d18b619df45b0780e3ac3474ff11c245309c0cd55319f1d9c476017b2f1`  
		Last Modified: Wed, 09 Dec 2026 17:54:27 GMT  
		Size: 4.3 MB (4300896 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ab61efded603236dad7cfb93847f92d519c6b857ef4b6be5a8ac8a3668b119b1`  
		Last Modified: Wed, 09 Dec 2026 17:54:26 GMT  
		Size: 34.9 KB (34869 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:next`

```console
$ docker pull ghost@sha256:e9636af8be0d04f3d73140cf97a9d35c63086a16e6b4de2710f1df600372207b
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
$ docker pull ghost@sha256:61fddf176cff52c299f30815023dc4fdd9909695655629b147a7e7f66d8efdaa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **149.2 MB (149190149 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3e12c5c198a7be92cfa5a53748ebecb5185ee12394ef6560547d723394b56dd5`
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
# Wed, 09 Dec 2026 17:53:05 GMT
ENV GOSU_VERSION=1.19
# Wed, 09 Dec 2026 17:53:05 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-mark manual ca-certificates > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 09 Dec 2026 17:53:05 GMT
RUN set -eux; 	deluser node; 	rm -rf /home/node; 	groupadd --gid 1000 ghost; 	useradd --uid 1000 --gid 1000 --home-dir /home/ghost --no-create-home --shell /bin/bash ghost # buildkit
# Wed, 09 Dec 2026 17:53:05 GMT
ENV GHOST_INSTALL=/home/ghost
# Wed, 09 Dec 2026 17:53:05 GMT
ENV GHOST_CONTENT=/home/ghost/content
# Wed, 09 Dec 2026 17:53:05 GMT
ENV GHOST_VERSION=6.82.0
# Wed, 09 Dec 2026 17:53:05 GMT
ENV GHOST_SOURCE=https://github.com/TryGhost/Ghost/archive/refs/tags/v6.82.0.tar.gz
# Wed, 09 Dec 2026 17:53:05 GMT
ENV GHOST_SOURCE_SHA256=d48fe2608cfcb4d31c4e883e6cae460d586e8d718c559bee067c2657f245b70c
# Wed, 09 Dec 2026 17:53:05 GMT
ENV GHOST_THEME_SOURCE_VERSION=1.7.7
# Wed, 09 Dec 2026 17:53:05 GMT
ENV GHOST_THEME_SOURCE=https://github.com/TryGhost/Source/archive/refs/tags/v1.7.7.tar.gz
# Wed, 09 Dec 2026 17:53:05 GMT
ENV GHOST_THEME_SOURCE_SHA256=cac7a6b0406a73bf62333d53a4955eed88f7ec9713abffd62a974435bd815056
# Wed, 09 Dec 2026 17:54:13 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates wget; 		preBuild="$(find /root /tmp -mindepth 1 | sort)"; 	buildTmp="$(mktemp -d)"; 	mkdir "$buildTmp/home" "$buildTmp/tmp"; 	export HOME="$buildTmp/home" TMPDIR="$buildTmp/tmp" XDG_CACHE_HOME="$buildTmp/cache" XDG_DATA_HOME="$buildTmp/data" npm_config_cache="$buildTmp/npm"; 		npm install --global --prefix "$buildTmp/corepack" corepack@0.37.0; 	export PATH="$buildTmp/corepack/bin:$PATH"; 	corepack enable --install-directory "$buildTmp/corepack/bin"; 		src=/usr/src/ghost; 	mkdir -p "$src"; 	cd "$src"; 	wget -O ghost.tar.gz "$GHOST_SOURCE"; 	echo "$GHOST_SOURCE_SHA256  ghost.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file ghost.tar.gz --strip-components=1; 	rm ghost.tar.gz; 	[ "$(node -p 'require("./ghost/package.json").version')" = "$GHOST_VERSION" ]; 		themeDir='ghost/content/themes/source'; 	mkdir -p "$themeDir"; 	wget -O source.tar.gz "$GHOST_THEME_SOURCE"; 	echo "$GHOST_THEME_SOURCE_SHA256  source.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file source.tar.gz --strip-components=1 --directory "$themeDir"; 	rm source.tar.gz; 	[ "$(node -p 'require(process.argv[1]).version' "./$themeDir/package.json")" = "$GHOST_THEME_SOURCE_VERSION" ]; 		export pnpm_config_enable_global_virtual_store=false CI=true NX_NO_CLOUD=true NX_DAEMON=false NX_TUI=false HUSKY=0; 		pnpm install --frozen-lockfile --no-runtime; 		pnpm --filter-prod 'ghost^...' --recursive run build; 	pnpm --filter ghost run build:tsc; 	pnpm --filter ghost run build:assets; 	GHOST_BUILD_VERSION="$GHOST_VERSION" pnpm nx run @tryghost/admin:build; 	[ -f ghost/core/built/admin/index.html ]; 	[ -d ghost/core/built/embed-renderer ]; 		pnpm --filter ghost --config.inject-workspace-packages=true deploy --prod "$GHOST_INSTALL"; 		cd /; 	rm -rf "$src" "$buildTmp"; 		cd "$GHOST_INSTALL"; 	node scripts/prune.mts "$GHOST_INSTALL" --profile=image; 		ln -s config.production.json config.development.json; 		mv content content.orig; 	mkdir content; 	[ -f content.orig/themes/source/package.json ]; 		chown -R ghost:ghost "$GHOST_INSTALL"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		unset HOME TMPDIR; 	newTmp="$(find /tmp -mindepth 1 -maxdepth 1 | grep -vxF "$preBuild" || :)"; 	[ -z "$newTmp" ] || rm -rf $newTmp; 	leftovers="$(find /root /tmp -mindepth 1 | grep -vxF "$preBuild" || :)"; 	if [ -n "$leftovers" ]; then echo >&2 "error: the build left files behind:"; echo >&2 "$leftovers"; exit 1; fi; 		node --version; 	gosu ghost node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Wed, 09 Dec 2026 17:54:13 GMT
ENV NODE_ENV=production
# Wed, 09 Dec 2026 17:54:13 GMT
COPY --chown=ghost:ghost config.production.json /home/ghost/ # buildkit
# Wed, 09 Dec 2026 17:54:13 GMT
RUN set -eux; 	chmod 1777 "$GHOST_CONTENT"; 	cd "$GHOST_INSTALL"; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_VERSION" ]; 	node -e 'JSON.parse(require("fs").readFileSync("config.production.json"))'; 	[ "$(readlink -f config.development.json)" = "$GHOST_INSTALL/config.production.json" ] # buildkit
# Wed, 09 Dec 2026 17:54:13 GMT
WORKDIR /home/ghost
# Wed, 09 Dec 2026 17:54:13 GMT
VOLUME [/home/ghost/content]
# Wed, 09 Dec 2026 17:54:13 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 17:54:13 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 17:54:13 GMT
EXPOSE map[2368/tcp:{}]
# Wed, 09 Dec 2026 17:54:13 GMT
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
	-	`sha256:1f9e0db39b43194bd40caa32eeec9f6d5efe9489288c8547014392693b8a1a3f`  
		Last Modified: Wed, 09 Dec 2026 17:54:36 GMT  
		Size: 2.0 MB (2010582 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fef68fcdd0b7a0d77802824690af1c3e962657fc6b40593ad74560bb61f0d444`  
		Last Modified: Wed, 09 Dec 2026 17:54:36 GMT  
		Size: 1.2 KB (1243 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0a620ab3e63a185bc6130843f04e2dd8b7a3a650e7e697eb138274950f4eb3a6`  
		Last Modified: Wed, 09 Dec 2026 17:54:38 GMT  
		Size: 57.1 MB (57149763 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:43cce0b44627d4ec29d67158a7dcb529d391359275b9e133d2bf3aec4d74c0f3`  
		Last Modified: Wed, 09 Dec 2026 17:54:36 GMT  
		Size: 379.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7786eebc87c976eeb43c009d201c1b4de4684cb885b9e11485207e75fb0188e2`  
		Last Modified: Wed, 09 Dec 2026 17:54:37 GMT  
		Size: 147.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f04784e70c3f4b92314b8b99670f0d0fcd97ffe29dfd26b7391146a1c6444529`  
		Last Modified: Wed, 09 Dec 2026 17:54:37 GMT  
		Size: 1.8 KB (1830 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:next` - unknown; unknown

```console
$ docker pull ghost@sha256:cffd91400ca9c08705aeccb89f18147d4824c7a75029bc37eb4f5322a8ae5ba9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3664653 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d9b7c1a878a7a3dd332daee226eb79f016387178f557134cb6ce61a02d65050b`

```dockerfile
```

-	Layers:
	-	`sha256:47f1ece6336dea13d864e3ca6b138c54f0ecc37dee320867c42413f7a5985d40`  
		Last Modified: Wed, 09 Dec 2026 17:54:36 GMT  
		Size: 3.6 MB (3620456 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f8f63014427869a1c8f89f9eee2e4a938b0246a27bc1e4d04aeb3d2959696291`  
		Last Modified: Wed, 09 Dec 2026 17:54:36 GMT  
		Size: 44.2 KB (44197 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:next-alpine`

```console
$ docker pull ghost@sha256:b3dec5714e828a6d4b10a9bd0492a1f1cfa33b81d091596f2f201e08a4f7f97a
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
$ docker pull ghost@sha256:9aada51bcd3baa1473193175416df2725b072c8e34a940d5d13995711d28d201
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **126.1 MB (126128127 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4c4f374606bf28b737d34b1b295629d4550d14b674a8ac39a69d17809edd24f0`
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
# Wed, 09 Dec 2026 19:38:02 GMT
ENV GOSU_VERSION=1.19
# Wed, 09 Dec 2026 19:38:02 GMT
RUN set -eux; 	apk add --no-cache --virtual .gosu-deps ca-certificates dpkg gnupg; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 09 Dec 2026 19:38:02 GMT
RUN set -eux; 	deluser node; 	rm -rf /home/node; 	addgroup -g 1000 ghost; 	adduser -u 1000 -G ghost -h /home/ghost -s /bin/sh -H -D ghost # buildkit
# Wed, 09 Dec 2026 19:38:02 GMT
ENV GHOST_INSTALL=/home/ghost
# Wed, 09 Dec 2026 19:38:02 GMT
ENV GHOST_CONTENT=/home/ghost/content
# Wed, 09 Dec 2026 19:38:02 GMT
ENV GHOST_VERSION=6.82.0
# Wed, 09 Dec 2026 19:38:02 GMT
ENV GHOST_SOURCE=https://github.com/TryGhost/Ghost/archive/refs/tags/v6.82.0.tar.gz
# Wed, 09 Dec 2026 19:38:02 GMT
ENV GHOST_SOURCE_SHA256=d48fe2608cfcb4d31c4e883e6cae460d586e8d718c559bee067c2657f245b70c
# Wed, 09 Dec 2026 19:38:02 GMT
ENV GHOST_THEME_SOURCE_VERSION=1.7.7
# Wed, 09 Dec 2026 19:38:02 GMT
ENV GHOST_THEME_SOURCE=https://github.com/TryGhost/Source/archive/refs/tags/v1.7.7.tar.gz
# Wed, 09 Dec 2026 19:38:02 GMT
ENV GHOST_THEME_SOURCE_SHA256=cac7a6b0406a73bf62333d53a4955eed88f7ec9713abffd62a974435bd815056
# Wed, 09 Dec 2026 19:39:07 GMT
RUN set -eux; 	preBuild="$(find /root /tmp -mindepth 1 | sort)"; 	buildTmp="$(mktemp -d)"; 	mkdir "$buildTmp/home" "$buildTmp/tmp"; 	export HOME="$buildTmp/home" TMPDIR="$buildTmp/tmp" XDG_CACHE_HOME="$buildTmp/cache" XDG_DATA_HOME="$buildTmp/data" npm_config_cache="$buildTmp/npm"; 		npm install --global --prefix "$buildTmp/corepack" corepack@0.37.0; 	export PATH="$buildTmp/corepack/bin:$PATH"; 	corepack enable --install-directory "$buildTmp/corepack/bin"; 		src=/usr/src/ghost; 	mkdir -p "$src"; 	cd "$src"; 	wget -O ghost.tar.gz "$GHOST_SOURCE"; 	echo "$GHOST_SOURCE_SHA256  ghost.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file ghost.tar.gz --strip-components=1; 	rm ghost.tar.gz; 	[ "$(node -p 'require("./ghost/package.json").version')" = "$GHOST_VERSION" ]; 		themeDir='ghost/content/themes/source'; 	mkdir -p "$themeDir"; 	wget -O source.tar.gz "$GHOST_THEME_SOURCE"; 	echo "$GHOST_THEME_SOURCE_SHA256  source.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file source.tar.gz --strip-components=1 --directory "$themeDir"; 	rm source.tar.gz; 	[ "$(node -p 'require(process.argv[1]).version' "./$themeDir/package.json")" = "$GHOST_THEME_SOURCE_VERSION" ]; 		export pnpm_config_enable_global_virtual_store=false CI=true NX_NO_CLOUD=true NX_DAEMON=false NX_TUI=false HUSKY=0; 		pnpm install --frozen-lockfile --no-runtime; 		pnpm --filter-prod 'ghost^...' --recursive run build; 	pnpm --filter ghost run build:tsc; 	pnpm --filter ghost run build:assets; 	GHOST_BUILD_VERSION="$GHOST_VERSION" pnpm nx run @tryghost/admin:build; 	[ -f ghost/core/built/admin/index.html ]; 	[ -d ghost/core/built/embed-renderer ]; 		pnpm --filter ghost --config.inject-workspace-packages=true deploy --prod "$GHOST_INSTALL"; 		cd /; 	rm -rf "$src" "$buildTmp"; 		cd "$GHOST_INSTALL"; 	node scripts/prune.mts "$GHOST_INSTALL" --profile=image; 		ln -s config.production.json config.development.json; 		mv content content.orig; 	mkdir content; 	[ -f content.orig/themes/source/package.json ]; 		chown -R ghost:ghost "$GHOST_INSTALL"; 		unset HOME TMPDIR; 	newTmp="$(find /tmp -mindepth 1 -maxdepth 1 | grep -vxF "$preBuild" || :)"; 	[ -z "$newTmp" ] || rm -rf $newTmp; 	leftovers="$(find /root /tmp -mindepth 1 | grep -vxF "$preBuild" || :)"; 	if [ -n "$leftovers" ]; then echo >&2 "error: the build left files behind:"; echo >&2 "$leftovers"; exit 1; fi; 		node --version; 	gosu ghost node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Wed, 09 Dec 2026 19:39:07 GMT
ENV NODE_ENV=production
# Wed, 09 Dec 2026 19:39:07 GMT
COPY --chown=ghost:ghost config.production.json /home/ghost/ # buildkit
# Wed, 09 Dec 2026 19:39:07 GMT
RUN set -eux; 	chmod 1777 "$GHOST_CONTENT"; 	cd "$GHOST_INSTALL"; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_VERSION" ]; 	node -e 'JSON.parse(require("fs").readFileSync("config.production.json"))'; 	[ "$(readlink -f config.development.json)" = "$GHOST_INSTALL/config.production.json" ] # buildkit
# Wed, 09 Dec 2026 19:39:07 GMT
WORKDIR /home/ghost
# Wed, 09 Dec 2026 19:39:07 GMT
VOLUME [/home/ghost/content]
# Wed, 09 Dec 2026 19:39:07 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 19:39:07 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 19:39:07 GMT
EXPOSE map[2368/tcp:{}]
# Wed, 09 Dec 2026 19:39:07 GMT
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
	-	`sha256:2c5d7bfdb97ea39dbe0d698c8dc3a74f76ff6ff95f0b5ce899dac825cdb7b40b`  
		Last Modified: Wed, 09 Dec 2026 19:39:29 GMT  
		Size: 853.8 KB (853759 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8366bbf04e4c3b1919b732f173e4e300c83458bb46884115f891d364f16caaa5`  
		Last Modified: Wed, 09 Dec 2026 19:39:29 GMT  
		Size: 933.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4fc175271dd1fac9fdb9a5c3467639719406f30f04ebbfc6720c90fa506c52e9`  
		Last Modified: Wed, 09 Dec 2026 19:39:31 GMT  
		Size: 57.2 MB (57243374 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4bc9ab595c71b94b3592707b38651412c3d46cde0e918f9e6376f6fdc98a7013`  
		Last Modified: Wed, 09 Dec 2026 19:39:29 GMT  
		Size: 377.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a80e7e87bf2a5710228c5e514c1902e8767ee319ea7b5fedccb7925d7080e840`  
		Last Modified: Wed, 09 Dec 2026 19:39:30 GMT  
		Size: 146.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c3cbf4d346bcfaa2912c6535d4629de5164477341bafb2a672e99e8caa0412ce`  
		Last Modified: Wed, 09 Dec 2026 19:39:31 GMT  
		Size: 1.8 KB (1826 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:next-alpine` - unknown; unknown

```console
$ docker pull ghost@sha256:4dad875b98fc5a408f6d1e7363b6281c7a22b6458861a7bbd7fa5f12f8143448
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.6 MB (1637254 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f591ba0f2486f9a04af1922b5ebb27dcb31f1294fd33cb8af9a14a94c964fe1f`

```dockerfile
```

-	Layers:
	-	`sha256:79688fc60463d0fb2ab4edb56b3aeb164246e962c909f21cb2f6adffc1630fb7`  
		Last Modified: Wed, 09 Dec 2026 19:39:30 GMT  
		Size: 1.6 MB (1596903 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2d3aa4846538942ed7f2c7cba960b308b3b8f9c51e982a37e175432cfefdb40d`  
		Last Modified: Wed, 09 Dec 2026 19:39:29 GMT  
		Size: 40.4 KB (40351 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:next-alpine3.24`

```console
$ docker pull ghost@sha256:b3dec5714e828a6d4b10a9bd0492a1f1cfa33b81d091596f2f201e08a4f7f97a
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
$ docker pull ghost@sha256:9aada51bcd3baa1473193175416df2725b072c8e34a940d5d13995711d28d201
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **126.1 MB (126128127 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4c4f374606bf28b737d34b1b295629d4550d14b674a8ac39a69d17809edd24f0`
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
# Wed, 09 Dec 2026 19:38:02 GMT
ENV GOSU_VERSION=1.19
# Wed, 09 Dec 2026 19:38:02 GMT
RUN set -eux; 	apk add --no-cache --virtual .gosu-deps ca-certificates dpkg gnupg; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 09 Dec 2026 19:38:02 GMT
RUN set -eux; 	deluser node; 	rm -rf /home/node; 	addgroup -g 1000 ghost; 	adduser -u 1000 -G ghost -h /home/ghost -s /bin/sh -H -D ghost # buildkit
# Wed, 09 Dec 2026 19:38:02 GMT
ENV GHOST_INSTALL=/home/ghost
# Wed, 09 Dec 2026 19:38:02 GMT
ENV GHOST_CONTENT=/home/ghost/content
# Wed, 09 Dec 2026 19:38:02 GMT
ENV GHOST_VERSION=6.82.0
# Wed, 09 Dec 2026 19:38:02 GMT
ENV GHOST_SOURCE=https://github.com/TryGhost/Ghost/archive/refs/tags/v6.82.0.tar.gz
# Wed, 09 Dec 2026 19:38:02 GMT
ENV GHOST_SOURCE_SHA256=d48fe2608cfcb4d31c4e883e6cae460d586e8d718c559bee067c2657f245b70c
# Wed, 09 Dec 2026 19:38:02 GMT
ENV GHOST_THEME_SOURCE_VERSION=1.7.7
# Wed, 09 Dec 2026 19:38:02 GMT
ENV GHOST_THEME_SOURCE=https://github.com/TryGhost/Source/archive/refs/tags/v1.7.7.tar.gz
# Wed, 09 Dec 2026 19:38:02 GMT
ENV GHOST_THEME_SOURCE_SHA256=cac7a6b0406a73bf62333d53a4955eed88f7ec9713abffd62a974435bd815056
# Wed, 09 Dec 2026 19:39:07 GMT
RUN set -eux; 	preBuild="$(find /root /tmp -mindepth 1 | sort)"; 	buildTmp="$(mktemp -d)"; 	mkdir "$buildTmp/home" "$buildTmp/tmp"; 	export HOME="$buildTmp/home" TMPDIR="$buildTmp/tmp" XDG_CACHE_HOME="$buildTmp/cache" XDG_DATA_HOME="$buildTmp/data" npm_config_cache="$buildTmp/npm"; 		npm install --global --prefix "$buildTmp/corepack" corepack@0.37.0; 	export PATH="$buildTmp/corepack/bin:$PATH"; 	corepack enable --install-directory "$buildTmp/corepack/bin"; 		src=/usr/src/ghost; 	mkdir -p "$src"; 	cd "$src"; 	wget -O ghost.tar.gz "$GHOST_SOURCE"; 	echo "$GHOST_SOURCE_SHA256  ghost.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file ghost.tar.gz --strip-components=1; 	rm ghost.tar.gz; 	[ "$(node -p 'require("./ghost/package.json").version')" = "$GHOST_VERSION" ]; 		themeDir='ghost/content/themes/source'; 	mkdir -p "$themeDir"; 	wget -O source.tar.gz "$GHOST_THEME_SOURCE"; 	echo "$GHOST_THEME_SOURCE_SHA256  source.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file source.tar.gz --strip-components=1 --directory "$themeDir"; 	rm source.tar.gz; 	[ "$(node -p 'require(process.argv[1]).version' "./$themeDir/package.json")" = "$GHOST_THEME_SOURCE_VERSION" ]; 		export pnpm_config_enable_global_virtual_store=false CI=true NX_NO_CLOUD=true NX_DAEMON=false NX_TUI=false HUSKY=0; 		pnpm install --frozen-lockfile --no-runtime; 		pnpm --filter-prod 'ghost^...' --recursive run build; 	pnpm --filter ghost run build:tsc; 	pnpm --filter ghost run build:assets; 	GHOST_BUILD_VERSION="$GHOST_VERSION" pnpm nx run @tryghost/admin:build; 	[ -f ghost/core/built/admin/index.html ]; 	[ -d ghost/core/built/embed-renderer ]; 		pnpm --filter ghost --config.inject-workspace-packages=true deploy --prod "$GHOST_INSTALL"; 		cd /; 	rm -rf "$src" "$buildTmp"; 		cd "$GHOST_INSTALL"; 	node scripts/prune.mts "$GHOST_INSTALL" --profile=image; 		ln -s config.production.json config.development.json; 		mv content content.orig; 	mkdir content; 	[ -f content.orig/themes/source/package.json ]; 		chown -R ghost:ghost "$GHOST_INSTALL"; 		unset HOME TMPDIR; 	newTmp="$(find /tmp -mindepth 1 -maxdepth 1 | grep -vxF "$preBuild" || :)"; 	[ -z "$newTmp" ] || rm -rf $newTmp; 	leftovers="$(find /root /tmp -mindepth 1 | grep -vxF "$preBuild" || :)"; 	if [ -n "$leftovers" ]; then echo >&2 "error: the build left files behind:"; echo >&2 "$leftovers"; exit 1; fi; 		node --version; 	gosu ghost node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Wed, 09 Dec 2026 19:39:07 GMT
ENV NODE_ENV=production
# Wed, 09 Dec 2026 19:39:07 GMT
COPY --chown=ghost:ghost config.production.json /home/ghost/ # buildkit
# Wed, 09 Dec 2026 19:39:07 GMT
RUN set -eux; 	chmod 1777 "$GHOST_CONTENT"; 	cd "$GHOST_INSTALL"; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_VERSION" ]; 	node -e 'JSON.parse(require("fs").readFileSync("config.production.json"))'; 	[ "$(readlink -f config.development.json)" = "$GHOST_INSTALL/config.production.json" ] # buildkit
# Wed, 09 Dec 2026 19:39:07 GMT
WORKDIR /home/ghost
# Wed, 09 Dec 2026 19:39:07 GMT
VOLUME [/home/ghost/content]
# Wed, 09 Dec 2026 19:39:07 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 19:39:07 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 19:39:07 GMT
EXPOSE map[2368/tcp:{}]
# Wed, 09 Dec 2026 19:39:07 GMT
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
	-	`sha256:2c5d7bfdb97ea39dbe0d698c8dc3a74f76ff6ff95f0b5ce899dac825cdb7b40b`  
		Last Modified: Wed, 09 Dec 2026 19:39:29 GMT  
		Size: 853.8 KB (853759 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8366bbf04e4c3b1919b732f173e4e300c83458bb46884115f891d364f16caaa5`  
		Last Modified: Wed, 09 Dec 2026 19:39:29 GMT  
		Size: 933.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4fc175271dd1fac9fdb9a5c3467639719406f30f04ebbfc6720c90fa506c52e9`  
		Last Modified: Wed, 09 Dec 2026 19:39:31 GMT  
		Size: 57.2 MB (57243374 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4bc9ab595c71b94b3592707b38651412c3d46cde0e918f9e6376f6fdc98a7013`  
		Last Modified: Wed, 09 Dec 2026 19:39:29 GMT  
		Size: 377.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a80e7e87bf2a5710228c5e514c1902e8767ee319ea7b5fedccb7925d7080e840`  
		Last Modified: Wed, 09 Dec 2026 19:39:30 GMT  
		Size: 146.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c3cbf4d346bcfaa2912c6535d4629de5164477341bafb2a672e99e8caa0412ce`  
		Last Modified: Wed, 09 Dec 2026 19:39:31 GMT  
		Size: 1.8 KB (1826 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:next-alpine3.24` - unknown; unknown

```console
$ docker pull ghost@sha256:4dad875b98fc5a408f6d1e7363b6281c7a22b6458861a7bbd7fa5f12f8143448
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.6 MB (1637254 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f591ba0f2486f9a04af1922b5ebb27dcb31f1294fd33cb8af9a14a94c964fe1f`

```dockerfile
```

-	Layers:
	-	`sha256:79688fc60463d0fb2ab4edb56b3aeb164246e962c909f21cb2f6adffc1630fb7`  
		Last Modified: Wed, 09 Dec 2026 19:39:30 GMT  
		Size: 1.6 MB (1596903 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2d3aa4846538942ed7f2c7cba960b308b3b8f9c51e982a37e175432cfefdb40d`  
		Last Modified: Wed, 09 Dec 2026 19:39:29 GMT  
		Size: 40.4 KB (40351 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:next-trixie`

```console
$ docker pull ghost@sha256:e9636af8be0d04f3d73140cf97a9d35c63086a16e6b4de2710f1df600372207b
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
$ docker pull ghost@sha256:61fddf176cff52c299f30815023dc4fdd9909695655629b147a7e7f66d8efdaa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **149.2 MB (149190149 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3e12c5c198a7be92cfa5a53748ebecb5185ee12394ef6560547d723394b56dd5`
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
# Wed, 09 Dec 2026 17:53:05 GMT
ENV GOSU_VERSION=1.19
# Wed, 09 Dec 2026 17:53:05 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-mark manual ca-certificates > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 09 Dec 2026 17:53:05 GMT
RUN set -eux; 	deluser node; 	rm -rf /home/node; 	groupadd --gid 1000 ghost; 	useradd --uid 1000 --gid 1000 --home-dir /home/ghost --no-create-home --shell /bin/bash ghost # buildkit
# Wed, 09 Dec 2026 17:53:05 GMT
ENV GHOST_INSTALL=/home/ghost
# Wed, 09 Dec 2026 17:53:05 GMT
ENV GHOST_CONTENT=/home/ghost/content
# Wed, 09 Dec 2026 17:53:05 GMT
ENV GHOST_VERSION=6.82.0
# Wed, 09 Dec 2026 17:53:05 GMT
ENV GHOST_SOURCE=https://github.com/TryGhost/Ghost/archive/refs/tags/v6.82.0.tar.gz
# Wed, 09 Dec 2026 17:53:05 GMT
ENV GHOST_SOURCE_SHA256=d48fe2608cfcb4d31c4e883e6cae460d586e8d718c559bee067c2657f245b70c
# Wed, 09 Dec 2026 17:53:05 GMT
ENV GHOST_THEME_SOURCE_VERSION=1.7.7
# Wed, 09 Dec 2026 17:53:05 GMT
ENV GHOST_THEME_SOURCE=https://github.com/TryGhost/Source/archive/refs/tags/v1.7.7.tar.gz
# Wed, 09 Dec 2026 17:53:05 GMT
ENV GHOST_THEME_SOURCE_SHA256=cac7a6b0406a73bf62333d53a4955eed88f7ec9713abffd62a974435bd815056
# Wed, 09 Dec 2026 17:54:13 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates wget; 		preBuild="$(find /root /tmp -mindepth 1 | sort)"; 	buildTmp="$(mktemp -d)"; 	mkdir "$buildTmp/home" "$buildTmp/tmp"; 	export HOME="$buildTmp/home" TMPDIR="$buildTmp/tmp" XDG_CACHE_HOME="$buildTmp/cache" XDG_DATA_HOME="$buildTmp/data" npm_config_cache="$buildTmp/npm"; 		npm install --global --prefix "$buildTmp/corepack" corepack@0.37.0; 	export PATH="$buildTmp/corepack/bin:$PATH"; 	corepack enable --install-directory "$buildTmp/corepack/bin"; 		src=/usr/src/ghost; 	mkdir -p "$src"; 	cd "$src"; 	wget -O ghost.tar.gz "$GHOST_SOURCE"; 	echo "$GHOST_SOURCE_SHA256  ghost.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file ghost.tar.gz --strip-components=1; 	rm ghost.tar.gz; 	[ "$(node -p 'require("./ghost/package.json").version')" = "$GHOST_VERSION" ]; 		themeDir='ghost/content/themes/source'; 	mkdir -p "$themeDir"; 	wget -O source.tar.gz "$GHOST_THEME_SOURCE"; 	echo "$GHOST_THEME_SOURCE_SHA256  source.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file source.tar.gz --strip-components=1 --directory "$themeDir"; 	rm source.tar.gz; 	[ "$(node -p 'require(process.argv[1]).version' "./$themeDir/package.json")" = "$GHOST_THEME_SOURCE_VERSION" ]; 		export pnpm_config_enable_global_virtual_store=false CI=true NX_NO_CLOUD=true NX_DAEMON=false NX_TUI=false HUSKY=0; 		pnpm install --frozen-lockfile --no-runtime; 		pnpm --filter-prod 'ghost^...' --recursive run build; 	pnpm --filter ghost run build:tsc; 	pnpm --filter ghost run build:assets; 	GHOST_BUILD_VERSION="$GHOST_VERSION" pnpm nx run @tryghost/admin:build; 	[ -f ghost/core/built/admin/index.html ]; 	[ -d ghost/core/built/embed-renderer ]; 		pnpm --filter ghost --config.inject-workspace-packages=true deploy --prod "$GHOST_INSTALL"; 		cd /; 	rm -rf "$src" "$buildTmp"; 		cd "$GHOST_INSTALL"; 	node scripts/prune.mts "$GHOST_INSTALL" --profile=image; 		ln -s config.production.json config.development.json; 		mv content content.orig; 	mkdir content; 	[ -f content.orig/themes/source/package.json ]; 		chown -R ghost:ghost "$GHOST_INSTALL"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		unset HOME TMPDIR; 	newTmp="$(find /tmp -mindepth 1 -maxdepth 1 | grep -vxF "$preBuild" || :)"; 	[ -z "$newTmp" ] || rm -rf $newTmp; 	leftovers="$(find /root /tmp -mindepth 1 | grep -vxF "$preBuild" || :)"; 	if [ -n "$leftovers" ]; then echo >&2 "error: the build left files behind:"; echo >&2 "$leftovers"; exit 1; fi; 		node --version; 	gosu ghost node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Wed, 09 Dec 2026 17:54:13 GMT
ENV NODE_ENV=production
# Wed, 09 Dec 2026 17:54:13 GMT
COPY --chown=ghost:ghost config.production.json /home/ghost/ # buildkit
# Wed, 09 Dec 2026 17:54:13 GMT
RUN set -eux; 	chmod 1777 "$GHOST_CONTENT"; 	cd "$GHOST_INSTALL"; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_VERSION" ]; 	node -e 'JSON.parse(require("fs").readFileSync("config.production.json"))'; 	[ "$(readlink -f config.development.json)" = "$GHOST_INSTALL/config.production.json" ] # buildkit
# Wed, 09 Dec 2026 17:54:13 GMT
WORKDIR /home/ghost
# Wed, 09 Dec 2026 17:54:13 GMT
VOLUME [/home/ghost/content]
# Wed, 09 Dec 2026 17:54:13 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 17:54:13 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 17:54:13 GMT
EXPOSE map[2368/tcp:{}]
# Wed, 09 Dec 2026 17:54:13 GMT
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
	-	`sha256:1f9e0db39b43194bd40caa32eeec9f6d5efe9489288c8547014392693b8a1a3f`  
		Last Modified: Wed, 09 Dec 2026 17:54:36 GMT  
		Size: 2.0 MB (2010582 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fef68fcdd0b7a0d77802824690af1c3e962657fc6b40593ad74560bb61f0d444`  
		Last Modified: Wed, 09 Dec 2026 17:54:36 GMT  
		Size: 1.2 KB (1243 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0a620ab3e63a185bc6130843f04e2dd8b7a3a650e7e697eb138274950f4eb3a6`  
		Last Modified: Wed, 09 Dec 2026 17:54:38 GMT  
		Size: 57.1 MB (57149763 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:43cce0b44627d4ec29d67158a7dcb529d391359275b9e133d2bf3aec4d74c0f3`  
		Last Modified: Wed, 09 Dec 2026 17:54:36 GMT  
		Size: 379.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7786eebc87c976eeb43c009d201c1b4de4684cb885b9e11485207e75fb0188e2`  
		Last Modified: Wed, 09 Dec 2026 17:54:37 GMT  
		Size: 147.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f04784e70c3f4b92314b8b99670f0d0fcd97ffe29dfd26b7391146a1c6444529`  
		Last Modified: Wed, 09 Dec 2026 17:54:37 GMT  
		Size: 1.8 KB (1830 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:next-trixie` - unknown; unknown

```console
$ docker pull ghost@sha256:cffd91400ca9c08705aeccb89f18147d4824c7a75029bc37eb4f5322a8ae5ba9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3664653 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d9b7c1a878a7a3dd332daee226eb79f016387178f557134cb6ce61a02d65050b`

```dockerfile
```

-	Layers:
	-	`sha256:47f1ece6336dea13d864e3ca6b138c54f0ecc37dee320867c42413f7a5985d40`  
		Last Modified: Wed, 09 Dec 2026 17:54:36 GMT  
		Size: 3.6 MB (3620456 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f8f63014427869a1c8f89f9eee2e4a938b0246a27bc1e4d04aeb3d2959696291`  
		Last Modified: Wed, 09 Dec 2026 17:54:36 GMT  
		Size: 44.2 KB (44197 bytes)  
		MIME: application/vnd.in-toto+json
