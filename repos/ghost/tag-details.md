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
-	[`ghost:6.82`](#ghost682)
-	[`ghost:6.82-alpine`](#ghost682-alpine)
-	[`ghost:6.82-alpine3.24`](#ghost682-alpine324)
-	[`ghost:6.82-bookworm`](#ghost682-bookworm)
-	[`ghost:6.82-next`](#ghost682-next)
-	[`ghost:6.82-next-alpine`](#ghost682-next-alpine)
-	[`ghost:6.82-next-alpine3.24`](#ghost682-next-alpine324)
-	[`ghost:6.82-next-trixie`](#ghost682-next-trixie)
-	[`ghost:6.82.0`](#ghost6820)
-	[`ghost:6.82.0-alpine`](#ghost6820-alpine)
-	[`ghost:6.82.0-alpine3.24`](#ghost6820-alpine324)
-	[`ghost:6.82.0-bookworm`](#ghost6820-bookworm)
-	[`ghost:6.82.0-next`](#ghost6820-next)
-	[`ghost:6.82.0-next-alpine`](#ghost6820-next-alpine)
-	[`ghost:6.82.0-next-alpine3.24`](#ghost6820-next-alpine324)
-	[`ghost:6.82.0-next-trixie`](#ghost6820-next-trixie)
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
$ docker pull ghost@sha256:c4f0b76ce67a6c27fd603215f971cdedb4c605e5448deb1dd6337f34a3abcce1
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
$ docker pull ghost@sha256:b7bb2e3240aaf417dac18b7e58d2c20abdfe96b0a69fc1b8ea6159ed2d696d23
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **219.8 MB (219791271 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:30ba547e556e31fef0f216b4e8c7ed09e6a7b5aa1d8e876ff720438c0f91640a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:42:46 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Tue, 24 Nov 2026 04:43:06 GMT
ENV NODE_VERSION=22.23.5
# Tue, 24 Nov 2026 04:43:06 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       armhf) ARCH='armv7l' OPENSSL_ARCH='linux-armv4';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Tue, 24 Nov 2026 04:43:06 GMT
ENV YARN_VERSION=1.22.22
# Tue, 24 Nov 2026 04:43:18 GMT
RUN set -ex   && savedAptMark="$(apt-mark showmanual)"   && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr --no-install-recommends   && rm -rf /var/lib/apt/lists/*   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apt-mark auto '.*' > /dev/null   && { [ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; }   && find /usr/local -type f -executable -exec ldd '{}' ';'     | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'     | sort -u     | xargs -r dpkg-query --search     | cut -d: -f1     | sort -u     | xargs -r apt-mark manual   && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false   && yarn --version   && rm -rf /tmp/* # buildkit
# Tue, 24 Nov 2026 04:43:18 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 24 Nov 2026 04:43:18 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 24 Nov 2026 04:43:18 GMT
CMD ["node"]
# Tue, 08 Dec 2026 20:23:28 GMT
ENV GOSU_VERSION=1.19
# Tue, 08 Dec 2026 20:23:28 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 20:23:28 GMT
ENV NODE_ENV=production
# Tue, 08 Dec 2026 20:23:28 GMT
ENV GHOST_CLI_VERSION=1.35.0
# Tue, 08 Dec 2026 20:23:28 GMT
ENV GHOST_CLI_SHA=afc4ce08a018be8bbf8592c86af1cafc94a40cee
# Tue, 08 Dec 2026 20:23:28 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Tue, 08 Dec 2026 20:23:40 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Tue, 08 Dec 2026 20:23:40 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Tue, 08 Dec 2026 20:23:40 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Tue, 08 Dec 2026 20:23:40 GMT
ENV GHOST_VERSION=6.82.0
# Tue, 08 Dec 2026 20:24:10 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends g++ make python3; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Tue, 08 Dec 2026 20:24:11 GMT
WORKDIR /var/lib/ghost
# Tue, 08 Dec 2026 20:24:11 GMT
VOLUME [/var/lib/ghost/content]
# Tue, 08 Dec 2026 20:24:11 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 20:24:11 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 20:24:11 GMT
EXPOSE map[2368/tcp:{}]
# Tue, 08 Dec 2026 20:24:11 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a91b0b7a87666b52e2c664aeb242d0c929b898fe8c4bc5ee8493095c175dd00a`  
		Last Modified: Tue, 24 Nov 2026 04:43:33 GMT  
		Size: 3.3 KB (3305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39c6e77e2b8aaac8c41e361d47146661fa582ed40100519f225c9ad04fe27c79`  
		Last Modified: Tue, 24 Nov 2026 04:43:34 GMT  
		Size: 49.9 MB (49903742 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f1ba352bd2d94c2e4431afde1b4b13e4769ae9d655d8008a076f5098a62a08e1`  
		Last Modified: Tue, 24 Nov 2026 04:43:33 GMT  
		Size: 1.7 MB (1713023 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ab344e3c84533fcae757b7e9524cd91782fb54b556b1c646fbed525c778fb21`  
		Last Modified: Tue, 24 Nov 2026 04:43:33 GMT  
		Size: 445.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d77cf3771082d1698a6a0aa8f172e14392bf368e370e1e9b1f15217cdee4702f`  
		Last Modified: Tue, 08 Dec 2026 20:24:44 GMT  
		Size: 1.2 MB (1247970 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48a57de6235e4aee33320abdea9316518c7682bdd78a01d475d7b81486baf25f`  
		Last Modified: Tue, 08 Dec 2026 20:24:44 GMT  
		Size: 10.7 MB (10659966 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4da4c5ac3f27d62096787b42be09d72777d9ecd53f3a78b207317b42689fe132`  
		Last Modified: Tue, 08 Dec 2026 20:24:47 GMT  
		Size: 128.0 MB (128014286 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:530734955606488dcf0af6264c6aaff160a4e43b96be41689a9641a297718b87`  
		Last Modified: Tue, 08 Dec 2026 20:24:44 GMT  
		Size: 542.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6` - unknown; unknown

```console
$ docker pull ghost@sha256:1c0db8b9449e2b3f8f48dbd0c75c4b0fd50ada6f4eb48eadc87792cda4a3e724
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4335255 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eaa604b7a3159ce8b325d8e903691d7e2f2d635e81b6c22ea4cb3f5f1bdbf788`

```dockerfile
```

-	Layers:
	-	`sha256:f0046295c2b9502f13c0861ab65866ac08418a61e04af129198e06ffe541a0a4`  
		Last Modified: Tue, 08 Dec 2026 20:24:44 GMT  
		Size: 4.3 MB (4300567 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8110ccaff80d07422475a4f2f8e23bcc3758da9f11c98bb6d12b80a44271d8f4`  
		Last Modified: Tue, 08 Dec 2026 20:24:44 GMT  
		Size: 34.7 KB (34688 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:6` - linux; arm variant v7

```console
$ docker pull ghost@sha256:bcb81d805b15d1478b832488df0b9504af8546f73f65a07112a672da4b9ce0d2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **217.7 MB (217719626 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1781dd4b9a101c3ed3647d16ec265f975f489c94b582d6b2d8b2724b91e0c1e1`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 05:18:58 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Tue, 24 Nov 2026 05:19:20 GMT
ENV NODE_VERSION=22.23.5
# Tue, 24 Nov 2026 05:19:20 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       armhf) ARCH='armv7l' OPENSSL_ARCH='linux-armv4';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Tue, 24 Nov 2026 05:19:20 GMT
ENV YARN_VERSION=1.22.22
# Tue, 24 Nov 2026 05:19:34 GMT
RUN set -ex   && savedAptMark="$(apt-mark showmanual)"   && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr --no-install-recommends   && rm -rf /var/lib/apt/lists/*   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apt-mark auto '.*' > /dev/null   && { [ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; }   && find /usr/local -type f -executable -exec ldd '{}' ';'     | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'     | sort -u     | xargs -r dpkg-query --search     | cut -d: -f1     | sort -u     | xargs -r apt-mark manual   && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false   && yarn --version   && rm -rf /tmp/* # buildkit
# Tue, 24 Nov 2026 05:19:34 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 24 Nov 2026 05:19:34 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 24 Nov 2026 05:19:34 GMT
CMD ["node"]
# Tue, 08 Dec 2026 20:23:21 GMT
ENV GOSU_VERSION=1.19
# Tue, 08 Dec 2026 20:23:21 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 20:23:21 GMT
ENV NODE_ENV=production
# Tue, 08 Dec 2026 20:23:21 GMT
ENV GHOST_CLI_VERSION=1.35.0
# Tue, 08 Dec 2026 20:23:21 GMT
ENV GHOST_CLI_SHA=afc4ce08a018be8bbf8592c86af1cafc94a40cee
# Tue, 08 Dec 2026 20:23:21 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Tue, 08 Dec 2026 20:23:40 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Tue, 08 Dec 2026 20:23:40 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Tue, 08 Dec 2026 20:23:40 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Tue, 08 Dec 2026 20:23:40 GMT
ENV GHOST_VERSION=6.82.0
# Tue, 08 Dec 2026 20:24:23 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends g++ make python3; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Tue, 08 Dec 2026 20:24:23 GMT
WORKDIR /var/lib/ghost
# Tue, 08 Dec 2026 20:24:23 GMT
VOLUME [/var/lib/ghost/content]
# Tue, 08 Dec 2026 20:24:23 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 20:24:23 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 20:24:23 GMT
EXPOSE map[2368/tcp:{}]
# Tue, 08 Dec 2026 20:24:23 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:dbe4636f037e07987ed4c9269c75a4aa8678e0b031a1905bc2239bdd57cdf136`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 24.0 MB (23961330 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:33c45e435b05eb96cb4f3b76e6c9cf972efd06801e430db19557c988e6187cad`  
		Last Modified: Tue, 24 Nov 2026 05:19:47 GMT  
		Size: 3.3 KB (3307 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2694c8756acc2c87bbe88a85b7841c94803903314706ebdbb2b6da44ddad8853`  
		Last Modified: Tue, 24 Nov 2026 05:19:49 GMT  
		Size: 44.6 MB (44598478 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:95d11a0a8ed4de877349467f3599b98584772f5eb7ae856f38850d1d8852a9dd`  
		Last Modified: Tue, 24 Nov 2026 05:19:47 GMT  
		Size: 1.7 MB (1713188 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ab0fd6d432b8ead439ea7f99f89bbbfbf8e4e6c9f15eeb44f1f9270e6b99fac`  
		Last Modified: Tue, 24 Nov 2026 05:19:48 GMT  
		Size: 446.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7807291b59917b10d35c5b5af7e5aac881d5205a9f5e7ae967d467f2d6fce286`  
		Last Modified: Tue, 08 Dec 2026 20:25:03 GMT  
		Size: 1.2 MB (1214831 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:92c760d820e2fd3ad686065e46e557542a3e47e794facc60f83bfd7c00a9ad91`  
		Last Modified: Tue, 08 Dec 2026 20:25:04 GMT  
		Size: 17.6 MB (17592668 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4c9da0f433d26233b69d601bfac61628f5d74d2c3fa8e3206b1dce62c42ef924`  
		Last Modified: Tue, 08 Dec 2026 20:25:06 GMT  
		Size: 128.6 MB (128634805 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f9e8dad9e23f05ddb4f0753dcc9975496d21e493f2c1861976cb828bde4e837e`  
		Last Modified: Tue, 08 Dec 2026 20:25:03 GMT  
		Size: 541.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6` - unknown; unknown

```console
$ docker pull ghost@sha256:aa2345d0f83f0a14832aaea9e708bb00468d3a42741493967ac37e2c989f6fba
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.4 MB (4371725 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7587725bfb9d1e58982205248277140acd1b2face6e1ee7bcf504a010acb83ab`

```dockerfile
```

-	Layers:
	-	`sha256:72da2b51d4cd8b7aa3a8236904333a0e2f8fa149c4a0a701fdef96d7520a4bfe`  
		Last Modified: Tue, 08 Dec 2026 20:25:03 GMT  
		Size: 4.3 MB (4336899 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e64e6c64512d8afdea86a8201b7db75d74b3cb7bc9157058577987a7ffc58f9c`  
		Last Modified: Tue, 08 Dec 2026 20:25:03 GMT  
		Size: 34.8 KB (34826 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:6` - linux; arm64 variant v8

```console
$ docker pull ghost@sha256:f9605f8efaa7c04111df29e8894e9c8fa8f02b0743af7cf0008639d83bc9e47f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **220.1 MB (220055819 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9b9f3d65f4d39d39d9a326611e99701476f0faf02b2e4fa21954fa5454d4379d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:46:55 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Tue, 24 Nov 2026 04:47:15 GMT
ENV NODE_VERSION=22.23.5
# Tue, 24 Nov 2026 04:47:15 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       armhf) ARCH='armv7l' OPENSSL_ARCH='linux-armv4';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Tue, 24 Nov 2026 04:47:15 GMT
ENV YARN_VERSION=1.22.22
# Tue, 24 Nov 2026 04:47:28 GMT
RUN set -ex   && savedAptMark="$(apt-mark showmanual)"   && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr --no-install-recommends   && rm -rf /var/lib/apt/lists/*   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apt-mark auto '.*' > /dev/null   && { [ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; }   && find /usr/local -type f -executable -exec ldd '{}' ';'     | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'     | sort -u     | xargs -r dpkg-query --search     | cut -d: -f1     | sort -u     | xargs -r apt-mark manual   && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false   && yarn --version   && rm -rf /tmp/* # buildkit
# Tue, 24 Nov 2026 04:47:28 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 24 Nov 2026 04:47:28 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 24 Nov 2026 04:47:28 GMT
CMD ["node"]
# Tue, 08 Dec 2026 20:23:21 GMT
ENV GOSU_VERSION=1.19
# Tue, 08 Dec 2026 20:23:21 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 20:23:21 GMT
ENV NODE_ENV=production
# Tue, 08 Dec 2026 20:23:21 GMT
ENV GHOST_CLI_VERSION=1.35.0
# Tue, 08 Dec 2026 20:23:21 GMT
ENV GHOST_CLI_SHA=afc4ce08a018be8bbf8592c86af1cafc94a40cee
# Tue, 08 Dec 2026 20:23:21 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Tue, 08 Dec 2026 20:23:35 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Tue, 08 Dec 2026 20:23:35 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Tue, 08 Dec 2026 20:23:35 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Tue, 08 Dec 2026 20:23:35 GMT
ENV GHOST_VERSION=6.82.0
# Tue, 08 Dec 2026 20:24:04 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends g++ make python3; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Tue, 08 Dec 2026 20:24:05 GMT
WORKDIR /var/lib/ghost
# Tue, 08 Dec 2026 20:24:05 GMT
VOLUME [/var/lib/ghost/content]
# Tue, 08 Dec 2026 20:24:05 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 20:24:05 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 20:24:05 GMT
EXPOSE map[2368/tcp:{}]
# Tue, 08 Dec 2026 20:24:05 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:7f1aa0b5c351d0542b2066749ed47608e5873bcdd1fd14f4df6f0a05cac02f8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:09 GMT  
		Size: 28.1 MB (28144305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ffa9850d80ac251f798759e70d13f5b23247104cdbc29529ac33da67803dc709`  
		Last Modified: Tue, 24 Nov 2026 04:47:43 GMT  
		Size: 3.3 KB (3303 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8bb20b278fc7393990169b04560e84cec5828651fc1a4a2d22be8db47adac174`  
		Last Modified: Tue, 24 Nov 2026 04:47:45 GMT  
		Size: 50.0 MB (50044390 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:554452bf9594dae031b6e20e06e2df5ca7da3a17616a5ffb88c74d50d7acffa8`  
		Last Modified: Tue, 24 Nov 2026 04:47:44 GMT  
		Size: 1.7 MB (1713007 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9fe1c356e323ea430bdf1f8946cf3a3bb4ce90445f22aefeb16b63f931d0f007`  
		Last Modified: Tue, 24 Nov 2026 04:47:44 GMT  
		Size: 446.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:76e0a76a74c2f5f08ab71dcd75c70f6c745da06f407671dea9413824e62b4869`  
		Last Modified: Tue, 08 Dec 2026 20:24:46 GMT  
		Size: 1.2 MB (1201957 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eb14063b8a4518241f03743b12a081e15d43239729086f241114c99e43071a11`  
		Last Modified: Tue, 08 Dec 2026 20:24:47 GMT  
		Size: 10.7 MB (10661459 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2ca3930163adfe9bf2503c2a39bf32d1a5acea599287b4b334ecc46ae9564b1d`  
		Last Modified: Tue, 08 Dec 2026 20:24:49 GMT  
		Size: 128.3 MB (128286380 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ee9aa77f3548aed05eeab455a44a2e176e23c0e572f91e4ec009693a61d693c`  
		Last Modified: Tue, 08 Dec 2026 20:24:46 GMT  
		Size: 540.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6` - unknown; unknown

```console
$ docker pull ghost@sha256:e4cfc6bf91e2c7592dae780221e7cf2cccbeacbf320c0dc134358dd812c85561
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4335766 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3845f257dcaf4dd108c814b3802dab554677d9f03e0c5cdf5640cbed6c148b42`

```dockerfile
```

-	Layers:
	-	`sha256:6116af5170a2071e79d8aa461f71f31629a99a04d4a327161ad60127c10ede7a`  
		Last Modified: Tue, 08 Dec 2026 20:24:46 GMT  
		Size: 4.3 MB (4300896 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4667fb7da3f24da856187feaec928e665c4a09621d73184613a64de11f09cab3`  
		Last Modified: Tue, 08 Dec 2026 20:24:46 GMT  
		Size: 34.9 KB (34870 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:6-alpine`

```console
$ docker pull ghost@sha256:ac451ed6e53063fdffe119d7b5e85cfedfa65ee11ec4cc9ad7b2741ff52d3dc1
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ghost:6-alpine` - linux; amd64

```console
$ docker pull ghost@sha256:456b944fd29e0e038fc8a5dd455a2fa9dee31b20f694cc1de5af0fd64121cf2b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **194.9 MB (194922442 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7de4e5088f651c5d7ab4ea08eb10f0ef40cdbdaff3f39d3e6e9f129e1752345f`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Wed, 11 Nov 2026 18:43:13 GMT
ENV NODE_VERSION=22.23.5
# Wed, 11 Nov 2026 18:43:13 GMT
RUN addgroup -g 1000 node     && adduser -u 1000 -G node -s /bin/sh -D node     && apk add --no-cache         libatomic         libstdc++     && apk add --no-cache --virtual .build-deps         gnupg         curl     && ARCH= OPENSSL_ARCH='linux*' && alpineArch="$(apk --print-arch)"       && case "${alpineArch##*-}" in         x86_64) ARCH='x64' OPENSSL_ARCH=linux-x86_64;;         aarch64) OPENSSL_ARCH=linux-aarch64;;         arm*) OPENSSL_ARCH=linux-armv4;;         s390x) OPENSSL_ARCH=linux-s390x;;         *) echo "unsupported architecture"; exit 1 ;;       esac     && export GNUPGHOME="$(mktemp -d)"     && set -ex     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do         { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||         { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done   && if [ "$ARCH" = "x64" ]; then     curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && ln -s /usr/local/bin/node /usr/local/bin/nodejs;   else     echo "Building from source"     && apk add --no-cache --virtual .build-deps-full         binutils-gold         g++         gcc         libgcc         linux-headers         make         python3         py-setuptools     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xf "node-v$NODE_VERSION.tar.xz"     && cd "node-v$NODE_VERSION"     && ./configure     && make -j$(getconf _NPROCESSORS_ONLN) V=     && make install     && apk del .build-deps-full     && cd ..     && rm -Rf "node-v$NODE_VERSION"     && rm "node-v$NODE_VERSION.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt;   fi   && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;   && apk del .build-deps   && node --version   && npm --version   && rm -rf /tmp/* # buildkit
# Wed, 11 Nov 2026 18:43:13 GMT
ENV YARN_VERSION=1.22.22
# Wed, 11 Nov 2026 18:43:17 GMT
RUN apk add --no-cache --virtual .build-deps-yarn curl gnupg tar   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apk del .build-deps-yarn   && yarn --version   && rm -rf /tmp/* # buildkit
# Wed, 11 Nov 2026 18:43:17 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 11 Nov 2026 18:43:17 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 11 Nov 2026 18:43:17 GMT
CMD ["node"]
# Tue, 08 Dec 2026 20:24:32 GMT
RUN apk add --no-cache 		bash # buildkit
# Tue, 08 Dec 2026 20:24:35 GMT
ENV GOSU_VERSION=1.19
# Tue, 08 Dec 2026 20:24:35 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 20:24:35 GMT
ENV NODE_ENV=production
# Tue, 08 Dec 2026 20:24:35 GMT
ENV GHOST_CLI_VERSION=1.35.0
# Tue, 08 Dec 2026 20:24:35 GMT
ENV GHOST_CLI_SHA=afc4ce08a018be8bbf8592c86af1cafc94a40cee
# Tue, 08 Dec 2026 20:24:35 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Tue, 08 Dec 2026 20:24:39 GMT
RUN set -eux; 		apk add --no-cache --virtual .ghost-cli-deps git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apk del --no-network .ghost-cli-deps; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Tue, 08 Dec 2026 20:24:39 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Tue, 08 Dec 2026 20:24:39 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Tue, 08 Dec 2026 20:24:39 GMT
ENV GHOST_VERSION=6.82.0
# Tue, 08 Dec 2026 20:24:53 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		apk add --no-cache --virtual .build-deps-ghost g++ linux-headers make python3 py3-setuptools; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apk del --no-network .build-deps-ghost; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Tue, 08 Dec 2026 20:24:53 GMT
WORKDIR /var/lib/ghost
# Tue, 08 Dec 2026 20:24:53 GMT
VOLUME [/var/lib/ghost/content]
# Tue, 08 Dec 2026 20:24:54 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 20:24:54 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 20:24:54 GMT
EXPOSE map[2368/tcp:{}]
# Tue, 08 Dec 2026 20:24:54 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:87aaee1f6667374a3b8e33a252954e01b1fac9749bb0c570022533b9120d13a1`  
		Last Modified: Wed, 11 Nov 2026 18:43:31 GMT  
		Size: 56.2 MB (56249638 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e868d1035e5072f0e369d44b840e8532b9500f7cc74aa8c908ccd2e1b9898eb3`  
		Last Modified: Wed, 11 Nov 2026 18:43:30 GMT  
		Size: 1.3 MB (1262428 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:177fffbd7f516ce769745a38154a76ab1cc31d9f87f1c4ea5e448f6548fea4c4`  
		Last Modified: Wed, 11 Nov 2026 18:43:30 GMT  
		Size: 443.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7b301c32ed7313a7f8cfdfe4a9f8342f3f5820df2949b79425fe946b04b5e96c`  
		Last Modified: Tue, 08 Dec 2026 20:25:28 GMT  
		Size: 823.5 KB (823453 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:21cb3b6135196b15a14af92972850b40c5981e23fa17fca62ca413ab2e056f5a`  
		Last Modified: Tue, 08 Dec 2026 20:25:28 GMT  
		Size: 904.1 KB (904121 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f42bda73a71aec9dc59a4b957dbb328085032b7e930bca37bb1874ebee78ef1`  
		Last Modified: Tue, 08 Dec 2026 20:25:28 GMT  
		Size: 10.2 MB (10201128 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:666ee9b0bff8e32bc964127158c534cf311e60c407954cf41d4ea54a8d55ccb6`  
		Last Modified: Tue, 08 Dec 2026 20:25:31 GMT  
		Size: 121.6 MB (121626983 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:978fd424cfcc4d8d469ce6e5629b08bdbac584d58d4fa1a1be5f5aa905292bee`  
		Last Modified: Tue, 08 Dec 2026 20:25:29 GMT  
		Size: 543.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6-alpine` - unknown; unknown

```console
$ docker pull ghost@sha256:66dc7baefb220ef74b2c4daf035f6d548cf09e1407f9257f48504a62ec72589b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2124342 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:941cb60bc888bc60f750ca319a547524810029f77ae0dc0f68d47b96269492ca`

```dockerfile
```

-	Layers:
	-	`sha256:c06bf8862687ac0cd3c3f498258fc3d2822c2e425796d1816e1b774f2a28e6b9`  
		Last Modified: Tue, 08 Dec 2026 20:25:28 GMT  
		Size: 2.1 MB (2090429 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:df7154073e3f0343acb8f3a61a0be75cb8d4b4db19efff3184b6417c8677ecb7`  
		Last Modified: Tue, 08 Dec 2026 20:25:28 GMT  
		Size: 33.9 KB (33913 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:6-alpine` - linux; arm64 variant v8

```console
$ docker pull ghost@sha256:57bdbff503ee595ec1efeca743028a6877fa3d02ffd6965428f990ffd0672d75
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **195.2 MB (195152238 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:69f5de487720bd7b24f5caceb51ee812a4e65e2214b105c9fde61d189df09742`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Thu, 12 Nov 2026 00:28:57 GMT
ENV NODE_VERSION=22.23.5
# Thu, 12 Nov 2026 00:28:57 GMT
RUN addgroup -g 1000 node     && adduser -u 1000 -G node -s /bin/sh -D node     && apk add --no-cache         libatomic         libstdc++     && apk add --no-cache --virtual .build-deps         gnupg         curl     && ARCH= OPENSSL_ARCH='linux*' && alpineArch="$(apk --print-arch)"       && case "${alpineArch##*-}" in         x86_64) ARCH='x64' OPENSSL_ARCH=linux-x86_64;;         aarch64) OPENSSL_ARCH=linux-aarch64;;         arm*) OPENSSL_ARCH=linux-armv4;;         s390x) OPENSSL_ARCH=linux-s390x;;         *) echo "unsupported architecture"; exit 1 ;;       esac     && export GNUPGHOME="$(mktemp -d)"     && set -ex     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do         { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||         { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done   && if [ "$ARCH" = "x64" ]; then     curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && ln -s /usr/local/bin/node /usr/local/bin/nodejs;   else     echo "Building from source"     && apk add --no-cache --virtual .build-deps-full         binutils-gold         g++         gcc         libgcc         linux-headers         make         python3         py-setuptools     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xf "node-v$NODE_VERSION.tar.xz"     && cd "node-v$NODE_VERSION"     && ./configure     && make -j$(getconf _NPROCESSORS_ONLN) V=     && make install     && apk del .build-deps-full     && cd ..     && rm -Rf "node-v$NODE_VERSION"     && rm "node-v$NODE_VERSION.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt;   fi   && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;   && apk del .build-deps   && node --version   && npm --version   && rm -rf /tmp/* # buildkit
# Thu, 12 Nov 2026 00:28:57 GMT
ENV YARN_VERSION=1.22.22
# Thu, 12 Nov 2026 00:29:01 GMT
RUN apk add --no-cache --virtual .build-deps-yarn curl gnupg tar   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apk del .build-deps-yarn   && yarn --version   && rm -rf /tmp/* # buildkit
# Thu, 12 Nov 2026 00:29:01 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 12 Nov 2026 00:29:01 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 12 Nov 2026 00:29:01 GMT
CMD ["node"]
# Tue, 08 Dec 2026 20:24:58 GMT
RUN apk add --no-cache 		bash # buildkit
# Tue, 08 Dec 2026 20:25:01 GMT
ENV GOSU_VERSION=1.19
# Tue, 08 Dec 2026 20:25:01 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 20:25:01 GMT
ENV NODE_ENV=production
# Tue, 08 Dec 2026 20:25:01 GMT
ENV GHOST_CLI_VERSION=1.35.0
# Tue, 08 Dec 2026 20:25:01 GMT
ENV GHOST_CLI_SHA=afc4ce08a018be8bbf8592c86af1cafc94a40cee
# Tue, 08 Dec 2026 20:25:01 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Tue, 08 Dec 2026 20:25:06 GMT
RUN set -eux; 		apk add --no-cache --virtual .ghost-cli-deps git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apk del --no-network .ghost-cli-deps; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Tue, 08 Dec 2026 20:25:06 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Tue, 08 Dec 2026 20:25:06 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Tue, 08 Dec 2026 20:25:06 GMT
ENV GHOST_VERSION=6.82.0
# Tue, 08 Dec 2026 20:25:21 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		apk add --no-cache --virtual .build-deps-ghost g++ linux-headers make python3 py3-setuptools; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apk del --no-network .build-deps-ghost; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Tue, 08 Dec 2026 20:25:22 GMT
WORKDIR /var/lib/ghost
# Tue, 08 Dec 2026 20:25:22 GMT
VOLUME [/var/lib/ghost/content]
# Tue, 08 Dec 2026 20:25:22 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 20:25:22 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 20:25:22 GMT
EXPOSE map[2368/tcp:{}]
# Tue, 08 Dec 2026 20:25:22 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d0a7305242947ff5acc28f1d1658e557b48f99d0f8173d83cdb90950dd8a154`  
		Last Modified: Thu, 12 Nov 2026 00:29:19 GMT  
		Size: 55.7 MB (55699454 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bec7aaabd7f9f12cfce96e50f7ed6cca9da43db1dcce21d8b302e2d16db7cd6e`  
		Last Modified: Thu, 12 Nov 2026 00:29:17 GMT  
		Size: 1.3 MB (1262921 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d7c36ecc3656baea124618f97c50a789bc3876090882a45ef8fb1d053deb7c38`  
		Last Modified: Thu, 12 Nov 2026 00:29:17 GMT  
		Size: 443.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7cccb6b848d35db8271d9b14eba4e6fcdffd959f0cab7152ad654afc426db948`  
		Last Modified: Tue, 08 Dec 2026 20:26:01 GMT  
		Size: 892.0 KB (891994 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64b2fde5ce5a1d66ee240a282e29510533a525d783324031c513532d4d1ef978`  
		Last Modified: Tue, 08 Dec 2026 20:26:01 GMT  
		Size: 857.7 KB (857738 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e71a9db2fa54047ce2a05bef07bea06d193307bb8f410e5dd5c6492a890a0df5`  
		Last Modified: Tue, 08 Dec 2026 20:26:01 GMT  
		Size: 10.2 MB (10201794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:046754e7fc37ce504793e082a60f98f196a34d3a25047b091a4cde5a51969eda`  
		Last Modified: Tue, 08 Dec 2026 20:26:04 GMT  
		Size: 122.0 MB (122046727 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:925ce0c2e5a2d83b2c0c7baae4b76ac97bfc29d60caa45d501db878adb22c76f`  
		Last Modified: Tue, 08 Dec 2026 20:26:03 GMT  
		Size: 540.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6-alpine` - unknown; unknown

```console
$ docker pull ghost@sha256:37ec1e7c0588ee9bb0fc25de6efda5b87e47ae96a3a0c117d26a4e56f898480a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2124023 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:05530aa832756bcde6ce4d66e93560cd6de8da7e48ba93395c08a554ba954f6f`

```dockerfile
```

-	Layers:
	-	`sha256:188ddbbe544c4b6e9597719864e76c93260324e8dc218442171f0844b729db89`  
		Last Modified: Tue, 08 Dec 2026 20:26:01 GMT  
		Size: 2.1 MB (2089913 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b5487e3b7b7c2cbc855d889bf8647db23d5d793c356e08512997c80bdfdd39ae`  
		Last Modified: Tue, 08 Dec 2026 20:26:01 GMT  
		Size: 34.1 KB (34110 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:6-alpine3.24`

```console
$ docker pull ghost@sha256:ac451ed6e53063fdffe119d7b5e85cfedfa65ee11ec4cc9ad7b2741ff52d3dc1
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ghost:6-alpine3.24` - linux; amd64

```console
$ docker pull ghost@sha256:456b944fd29e0e038fc8a5dd455a2fa9dee31b20f694cc1de5af0fd64121cf2b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **194.9 MB (194922442 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7de4e5088f651c5d7ab4ea08eb10f0ef40cdbdaff3f39d3e6e9f129e1752345f`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Wed, 11 Nov 2026 18:43:13 GMT
ENV NODE_VERSION=22.23.5
# Wed, 11 Nov 2026 18:43:13 GMT
RUN addgroup -g 1000 node     && adduser -u 1000 -G node -s /bin/sh -D node     && apk add --no-cache         libatomic         libstdc++     && apk add --no-cache --virtual .build-deps         gnupg         curl     && ARCH= OPENSSL_ARCH='linux*' && alpineArch="$(apk --print-arch)"       && case "${alpineArch##*-}" in         x86_64) ARCH='x64' OPENSSL_ARCH=linux-x86_64;;         aarch64) OPENSSL_ARCH=linux-aarch64;;         arm*) OPENSSL_ARCH=linux-armv4;;         s390x) OPENSSL_ARCH=linux-s390x;;         *) echo "unsupported architecture"; exit 1 ;;       esac     && export GNUPGHOME="$(mktemp -d)"     && set -ex     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do         { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||         { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done   && if [ "$ARCH" = "x64" ]; then     curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && ln -s /usr/local/bin/node /usr/local/bin/nodejs;   else     echo "Building from source"     && apk add --no-cache --virtual .build-deps-full         binutils-gold         g++         gcc         libgcc         linux-headers         make         python3         py-setuptools     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xf "node-v$NODE_VERSION.tar.xz"     && cd "node-v$NODE_VERSION"     && ./configure     && make -j$(getconf _NPROCESSORS_ONLN) V=     && make install     && apk del .build-deps-full     && cd ..     && rm -Rf "node-v$NODE_VERSION"     && rm "node-v$NODE_VERSION.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt;   fi   && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;   && apk del .build-deps   && node --version   && npm --version   && rm -rf /tmp/* # buildkit
# Wed, 11 Nov 2026 18:43:13 GMT
ENV YARN_VERSION=1.22.22
# Wed, 11 Nov 2026 18:43:17 GMT
RUN apk add --no-cache --virtual .build-deps-yarn curl gnupg tar   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apk del .build-deps-yarn   && yarn --version   && rm -rf /tmp/* # buildkit
# Wed, 11 Nov 2026 18:43:17 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 11 Nov 2026 18:43:17 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 11 Nov 2026 18:43:17 GMT
CMD ["node"]
# Tue, 08 Dec 2026 20:24:32 GMT
RUN apk add --no-cache 		bash # buildkit
# Tue, 08 Dec 2026 20:24:35 GMT
ENV GOSU_VERSION=1.19
# Tue, 08 Dec 2026 20:24:35 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 20:24:35 GMT
ENV NODE_ENV=production
# Tue, 08 Dec 2026 20:24:35 GMT
ENV GHOST_CLI_VERSION=1.35.0
# Tue, 08 Dec 2026 20:24:35 GMT
ENV GHOST_CLI_SHA=afc4ce08a018be8bbf8592c86af1cafc94a40cee
# Tue, 08 Dec 2026 20:24:35 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Tue, 08 Dec 2026 20:24:39 GMT
RUN set -eux; 		apk add --no-cache --virtual .ghost-cli-deps git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apk del --no-network .ghost-cli-deps; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Tue, 08 Dec 2026 20:24:39 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Tue, 08 Dec 2026 20:24:39 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Tue, 08 Dec 2026 20:24:39 GMT
ENV GHOST_VERSION=6.82.0
# Tue, 08 Dec 2026 20:24:53 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		apk add --no-cache --virtual .build-deps-ghost g++ linux-headers make python3 py3-setuptools; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apk del --no-network .build-deps-ghost; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Tue, 08 Dec 2026 20:24:53 GMT
WORKDIR /var/lib/ghost
# Tue, 08 Dec 2026 20:24:53 GMT
VOLUME [/var/lib/ghost/content]
# Tue, 08 Dec 2026 20:24:54 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 20:24:54 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 20:24:54 GMT
EXPOSE map[2368/tcp:{}]
# Tue, 08 Dec 2026 20:24:54 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:87aaee1f6667374a3b8e33a252954e01b1fac9749bb0c570022533b9120d13a1`  
		Last Modified: Wed, 11 Nov 2026 18:43:31 GMT  
		Size: 56.2 MB (56249638 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e868d1035e5072f0e369d44b840e8532b9500f7cc74aa8c908ccd2e1b9898eb3`  
		Last Modified: Wed, 11 Nov 2026 18:43:30 GMT  
		Size: 1.3 MB (1262428 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:177fffbd7f516ce769745a38154a76ab1cc31d9f87f1c4ea5e448f6548fea4c4`  
		Last Modified: Wed, 11 Nov 2026 18:43:30 GMT  
		Size: 443.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7b301c32ed7313a7f8cfdfe4a9f8342f3f5820df2949b79425fe946b04b5e96c`  
		Last Modified: Tue, 08 Dec 2026 20:25:28 GMT  
		Size: 823.5 KB (823453 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:21cb3b6135196b15a14af92972850b40c5981e23fa17fca62ca413ab2e056f5a`  
		Last Modified: Tue, 08 Dec 2026 20:25:28 GMT  
		Size: 904.1 KB (904121 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f42bda73a71aec9dc59a4b957dbb328085032b7e930bca37bb1874ebee78ef1`  
		Last Modified: Tue, 08 Dec 2026 20:25:28 GMT  
		Size: 10.2 MB (10201128 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:666ee9b0bff8e32bc964127158c534cf311e60c407954cf41d4ea54a8d55ccb6`  
		Last Modified: Tue, 08 Dec 2026 20:25:31 GMT  
		Size: 121.6 MB (121626983 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:978fd424cfcc4d8d469ce6e5629b08bdbac584d58d4fa1a1be5f5aa905292bee`  
		Last Modified: Tue, 08 Dec 2026 20:25:29 GMT  
		Size: 543.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6-alpine3.24` - unknown; unknown

```console
$ docker pull ghost@sha256:66dc7baefb220ef74b2c4daf035f6d548cf09e1407f9257f48504a62ec72589b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2124342 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:941cb60bc888bc60f750ca319a547524810029f77ae0dc0f68d47b96269492ca`

```dockerfile
```

-	Layers:
	-	`sha256:c06bf8862687ac0cd3c3f498258fc3d2822c2e425796d1816e1b774f2a28e6b9`  
		Last Modified: Tue, 08 Dec 2026 20:25:28 GMT  
		Size: 2.1 MB (2090429 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:df7154073e3f0343acb8f3a61a0be75cb8d4b4db19efff3184b6417c8677ecb7`  
		Last Modified: Tue, 08 Dec 2026 20:25:28 GMT  
		Size: 33.9 KB (33913 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:6-alpine3.24` - linux; arm64 variant v8

```console
$ docker pull ghost@sha256:57bdbff503ee595ec1efeca743028a6877fa3d02ffd6965428f990ffd0672d75
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **195.2 MB (195152238 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:69f5de487720bd7b24f5caceb51ee812a4e65e2214b105c9fde61d189df09742`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Thu, 12 Nov 2026 00:28:57 GMT
ENV NODE_VERSION=22.23.5
# Thu, 12 Nov 2026 00:28:57 GMT
RUN addgroup -g 1000 node     && adduser -u 1000 -G node -s /bin/sh -D node     && apk add --no-cache         libatomic         libstdc++     && apk add --no-cache --virtual .build-deps         gnupg         curl     && ARCH= OPENSSL_ARCH='linux*' && alpineArch="$(apk --print-arch)"       && case "${alpineArch##*-}" in         x86_64) ARCH='x64' OPENSSL_ARCH=linux-x86_64;;         aarch64) OPENSSL_ARCH=linux-aarch64;;         arm*) OPENSSL_ARCH=linux-armv4;;         s390x) OPENSSL_ARCH=linux-s390x;;         *) echo "unsupported architecture"; exit 1 ;;       esac     && export GNUPGHOME="$(mktemp -d)"     && set -ex     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do         { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||         { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done   && if [ "$ARCH" = "x64" ]; then     curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && ln -s /usr/local/bin/node /usr/local/bin/nodejs;   else     echo "Building from source"     && apk add --no-cache --virtual .build-deps-full         binutils-gold         g++         gcc         libgcc         linux-headers         make         python3         py-setuptools     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xf "node-v$NODE_VERSION.tar.xz"     && cd "node-v$NODE_VERSION"     && ./configure     && make -j$(getconf _NPROCESSORS_ONLN) V=     && make install     && apk del .build-deps-full     && cd ..     && rm -Rf "node-v$NODE_VERSION"     && rm "node-v$NODE_VERSION.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt;   fi   && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;   && apk del .build-deps   && node --version   && npm --version   && rm -rf /tmp/* # buildkit
# Thu, 12 Nov 2026 00:28:57 GMT
ENV YARN_VERSION=1.22.22
# Thu, 12 Nov 2026 00:29:01 GMT
RUN apk add --no-cache --virtual .build-deps-yarn curl gnupg tar   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apk del .build-deps-yarn   && yarn --version   && rm -rf /tmp/* # buildkit
# Thu, 12 Nov 2026 00:29:01 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 12 Nov 2026 00:29:01 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 12 Nov 2026 00:29:01 GMT
CMD ["node"]
# Tue, 08 Dec 2026 20:24:58 GMT
RUN apk add --no-cache 		bash # buildkit
# Tue, 08 Dec 2026 20:25:01 GMT
ENV GOSU_VERSION=1.19
# Tue, 08 Dec 2026 20:25:01 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 20:25:01 GMT
ENV NODE_ENV=production
# Tue, 08 Dec 2026 20:25:01 GMT
ENV GHOST_CLI_VERSION=1.35.0
# Tue, 08 Dec 2026 20:25:01 GMT
ENV GHOST_CLI_SHA=afc4ce08a018be8bbf8592c86af1cafc94a40cee
# Tue, 08 Dec 2026 20:25:01 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Tue, 08 Dec 2026 20:25:06 GMT
RUN set -eux; 		apk add --no-cache --virtual .ghost-cli-deps git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apk del --no-network .ghost-cli-deps; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Tue, 08 Dec 2026 20:25:06 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Tue, 08 Dec 2026 20:25:06 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Tue, 08 Dec 2026 20:25:06 GMT
ENV GHOST_VERSION=6.82.0
# Tue, 08 Dec 2026 20:25:21 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		apk add --no-cache --virtual .build-deps-ghost g++ linux-headers make python3 py3-setuptools; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apk del --no-network .build-deps-ghost; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Tue, 08 Dec 2026 20:25:22 GMT
WORKDIR /var/lib/ghost
# Tue, 08 Dec 2026 20:25:22 GMT
VOLUME [/var/lib/ghost/content]
# Tue, 08 Dec 2026 20:25:22 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 20:25:22 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 20:25:22 GMT
EXPOSE map[2368/tcp:{}]
# Tue, 08 Dec 2026 20:25:22 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d0a7305242947ff5acc28f1d1658e557b48f99d0f8173d83cdb90950dd8a154`  
		Last Modified: Thu, 12 Nov 2026 00:29:19 GMT  
		Size: 55.7 MB (55699454 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bec7aaabd7f9f12cfce96e50f7ed6cca9da43db1dcce21d8b302e2d16db7cd6e`  
		Last Modified: Thu, 12 Nov 2026 00:29:17 GMT  
		Size: 1.3 MB (1262921 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d7c36ecc3656baea124618f97c50a789bc3876090882a45ef8fb1d053deb7c38`  
		Last Modified: Thu, 12 Nov 2026 00:29:17 GMT  
		Size: 443.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7cccb6b848d35db8271d9b14eba4e6fcdffd959f0cab7152ad654afc426db948`  
		Last Modified: Tue, 08 Dec 2026 20:26:01 GMT  
		Size: 892.0 KB (891994 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64b2fde5ce5a1d66ee240a282e29510533a525d783324031c513532d4d1ef978`  
		Last Modified: Tue, 08 Dec 2026 20:26:01 GMT  
		Size: 857.7 KB (857738 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e71a9db2fa54047ce2a05bef07bea06d193307bb8f410e5dd5c6492a890a0df5`  
		Last Modified: Tue, 08 Dec 2026 20:26:01 GMT  
		Size: 10.2 MB (10201794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:046754e7fc37ce504793e082a60f98f196a34d3a25047b091a4cde5a51969eda`  
		Last Modified: Tue, 08 Dec 2026 20:26:04 GMT  
		Size: 122.0 MB (122046727 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:925ce0c2e5a2d83b2c0c7baae4b76ac97bfc29d60caa45d501db878adb22c76f`  
		Last Modified: Tue, 08 Dec 2026 20:26:03 GMT  
		Size: 540.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6-alpine3.24` - unknown; unknown

```console
$ docker pull ghost@sha256:37ec1e7c0588ee9bb0fc25de6efda5b87e47ae96a3a0c117d26a4e56f898480a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2124023 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:05530aa832756bcde6ce4d66e93560cd6de8da7e48ba93395c08a554ba954f6f`

```dockerfile
```

-	Layers:
	-	`sha256:188ddbbe544c4b6e9597719864e76c93260324e8dc218442171f0844b729db89`  
		Last Modified: Tue, 08 Dec 2026 20:26:01 GMT  
		Size: 2.1 MB (2089913 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b5487e3b7b7c2cbc855d889bf8647db23d5d793c356e08512997c80bdfdd39ae`  
		Last Modified: Tue, 08 Dec 2026 20:26:01 GMT  
		Size: 34.1 KB (34110 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:6-bookworm`

```console
$ docker pull ghost@sha256:c4f0b76ce67a6c27fd603215f971cdedb4c605e5448deb1dd6337f34a3abcce1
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
$ docker pull ghost@sha256:b7bb2e3240aaf417dac18b7e58d2c20abdfe96b0a69fc1b8ea6159ed2d696d23
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **219.8 MB (219791271 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:30ba547e556e31fef0f216b4e8c7ed09e6a7b5aa1d8e876ff720438c0f91640a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:42:46 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Tue, 24 Nov 2026 04:43:06 GMT
ENV NODE_VERSION=22.23.5
# Tue, 24 Nov 2026 04:43:06 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       armhf) ARCH='armv7l' OPENSSL_ARCH='linux-armv4';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Tue, 24 Nov 2026 04:43:06 GMT
ENV YARN_VERSION=1.22.22
# Tue, 24 Nov 2026 04:43:18 GMT
RUN set -ex   && savedAptMark="$(apt-mark showmanual)"   && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr --no-install-recommends   && rm -rf /var/lib/apt/lists/*   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apt-mark auto '.*' > /dev/null   && { [ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; }   && find /usr/local -type f -executable -exec ldd '{}' ';'     | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'     | sort -u     | xargs -r dpkg-query --search     | cut -d: -f1     | sort -u     | xargs -r apt-mark manual   && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false   && yarn --version   && rm -rf /tmp/* # buildkit
# Tue, 24 Nov 2026 04:43:18 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 24 Nov 2026 04:43:18 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 24 Nov 2026 04:43:18 GMT
CMD ["node"]
# Tue, 08 Dec 2026 20:23:28 GMT
ENV GOSU_VERSION=1.19
# Tue, 08 Dec 2026 20:23:28 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 20:23:28 GMT
ENV NODE_ENV=production
# Tue, 08 Dec 2026 20:23:28 GMT
ENV GHOST_CLI_VERSION=1.35.0
# Tue, 08 Dec 2026 20:23:28 GMT
ENV GHOST_CLI_SHA=afc4ce08a018be8bbf8592c86af1cafc94a40cee
# Tue, 08 Dec 2026 20:23:28 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Tue, 08 Dec 2026 20:23:40 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Tue, 08 Dec 2026 20:23:40 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Tue, 08 Dec 2026 20:23:40 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Tue, 08 Dec 2026 20:23:40 GMT
ENV GHOST_VERSION=6.82.0
# Tue, 08 Dec 2026 20:24:10 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends g++ make python3; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Tue, 08 Dec 2026 20:24:11 GMT
WORKDIR /var/lib/ghost
# Tue, 08 Dec 2026 20:24:11 GMT
VOLUME [/var/lib/ghost/content]
# Tue, 08 Dec 2026 20:24:11 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 20:24:11 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 20:24:11 GMT
EXPOSE map[2368/tcp:{}]
# Tue, 08 Dec 2026 20:24:11 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a91b0b7a87666b52e2c664aeb242d0c929b898fe8c4bc5ee8493095c175dd00a`  
		Last Modified: Tue, 24 Nov 2026 04:43:33 GMT  
		Size: 3.3 KB (3305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39c6e77e2b8aaac8c41e361d47146661fa582ed40100519f225c9ad04fe27c79`  
		Last Modified: Tue, 24 Nov 2026 04:43:34 GMT  
		Size: 49.9 MB (49903742 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f1ba352bd2d94c2e4431afde1b4b13e4769ae9d655d8008a076f5098a62a08e1`  
		Last Modified: Tue, 24 Nov 2026 04:43:33 GMT  
		Size: 1.7 MB (1713023 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ab344e3c84533fcae757b7e9524cd91782fb54b556b1c646fbed525c778fb21`  
		Last Modified: Tue, 24 Nov 2026 04:43:33 GMT  
		Size: 445.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d77cf3771082d1698a6a0aa8f172e14392bf368e370e1e9b1f15217cdee4702f`  
		Last Modified: Tue, 08 Dec 2026 20:24:44 GMT  
		Size: 1.2 MB (1247970 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48a57de6235e4aee33320abdea9316518c7682bdd78a01d475d7b81486baf25f`  
		Last Modified: Tue, 08 Dec 2026 20:24:44 GMT  
		Size: 10.7 MB (10659966 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4da4c5ac3f27d62096787b42be09d72777d9ecd53f3a78b207317b42689fe132`  
		Last Modified: Tue, 08 Dec 2026 20:24:47 GMT  
		Size: 128.0 MB (128014286 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:530734955606488dcf0af6264c6aaff160a4e43b96be41689a9641a297718b87`  
		Last Modified: Tue, 08 Dec 2026 20:24:44 GMT  
		Size: 542.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6-bookworm` - unknown; unknown

```console
$ docker pull ghost@sha256:1c0db8b9449e2b3f8f48dbd0c75c4b0fd50ada6f4eb48eadc87792cda4a3e724
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4335255 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eaa604b7a3159ce8b325d8e903691d7e2f2d635e81b6c22ea4cb3f5f1bdbf788`

```dockerfile
```

-	Layers:
	-	`sha256:f0046295c2b9502f13c0861ab65866ac08418a61e04af129198e06ffe541a0a4`  
		Last Modified: Tue, 08 Dec 2026 20:24:44 GMT  
		Size: 4.3 MB (4300567 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8110ccaff80d07422475a4f2f8e23bcc3758da9f11c98bb6d12b80a44271d8f4`  
		Last Modified: Tue, 08 Dec 2026 20:24:44 GMT  
		Size: 34.7 KB (34688 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:6-bookworm` - linux; arm variant v7

```console
$ docker pull ghost@sha256:bcb81d805b15d1478b832488df0b9504af8546f73f65a07112a672da4b9ce0d2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **217.7 MB (217719626 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1781dd4b9a101c3ed3647d16ec265f975f489c94b582d6b2d8b2724b91e0c1e1`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 05:18:58 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Tue, 24 Nov 2026 05:19:20 GMT
ENV NODE_VERSION=22.23.5
# Tue, 24 Nov 2026 05:19:20 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       armhf) ARCH='armv7l' OPENSSL_ARCH='linux-armv4';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Tue, 24 Nov 2026 05:19:20 GMT
ENV YARN_VERSION=1.22.22
# Tue, 24 Nov 2026 05:19:34 GMT
RUN set -ex   && savedAptMark="$(apt-mark showmanual)"   && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr --no-install-recommends   && rm -rf /var/lib/apt/lists/*   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apt-mark auto '.*' > /dev/null   && { [ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; }   && find /usr/local -type f -executable -exec ldd '{}' ';'     | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'     | sort -u     | xargs -r dpkg-query --search     | cut -d: -f1     | sort -u     | xargs -r apt-mark manual   && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false   && yarn --version   && rm -rf /tmp/* # buildkit
# Tue, 24 Nov 2026 05:19:34 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 24 Nov 2026 05:19:34 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 24 Nov 2026 05:19:34 GMT
CMD ["node"]
# Tue, 08 Dec 2026 20:23:21 GMT
ENV GOSU_VERSION=1.19
# Tue, 08 Dec 2026 20:23:21 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 20:23:21 GMT
ENV NODE_ENV=production
# Tue, 08 Dec 2026 20:23:21 GMT
ENV GHOST_CLI_VERSION=1.35.0
# Tue, 08 Dec 2026 20:23:21 GMT
ENV GHOST_CLI_SHA=afc4ce08a018be8bbf8592c86af1cafc94a40cee
# Tue, 08 Dec 2026 20:23:21 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Tue, 08 Dec 2026 20:23:40 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Tue, 08 Dec 2026 20:23:40 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Tue, 08 Dec 2026 20:23:40 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Tue, 08 Dec 2026 20:23:40 GMT
ENV GHOST_VERSION=6.82.0
# Tue, 08 Dec 2026 20:24:23 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends g++ make python3; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Tue, 08 Dec 2026 20:24:23 GMT
WORKDIR /var/lib/ghost
# Tue, 08 Dec 2026 20:24:23 GMT
VOLUME [/var/lib/ghost/content]
# Tue, 08 Dec 2026 20:24:23 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 20:24:23 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 20:24:23 GMT
EXPOSE map[2368/tcp:{}]
# Tue, 08 Dec 2026 20:24:23 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:dbe4636f037e07987ed4c9269c75a4aa8678e0b031a1905bc2239bdd57cdf136`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 24.0 MB (23961330 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:33c45e435b05eb96cb4f3b76e6c9cf972efd06801e430db19557c988e6187cad`  
		Last Modified: Tue, 24 Nov 2026 05:19:47 GMT  
		Size: 3.3 KB (3307 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2694c8756acc2c87bbe88a85b7841c94803903314706ebdbb2b6da44ddad8853`  
		Last Modified: Tue, 24 Nov 2026 05:19:49 GMT  
		Size: 44.6 MB (44598478 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:95d11a0a8ed4de877349467f3599b98584772f5eb7ae856f38850d1d8852a9dd`  
		Last Modified: Tue, 24 Nov 2026 05:19:47 GMT  
		Size: 1.7 MB (1713188 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ab0fd6d432b8ead439ea7f99f89bbbfbf8e4e6c9f15eeb44f1f9270e6b99fac`  
		Last Modified: Tue, 24 Nov 2026 05:19:48 GMT  
		Size: 446.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7807291b59917b10d35c5b5af7e5aac881d5205a9f5e7ae967d467f2d6fce286`  
		Last Modified: Tue, 08 Dec 2026 20:25:03 GMT  
		Size: 1.2 MB (1214831 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:92c760d820e2fd3ad686065e46e557542a3e47e794facc60f83bfd7c00a9ad91`  
		Last Modified: Tue, 08 Dec 2026 20:25:04 GMT  
		Size: 17.6 MB (17592668 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4c9da0f433d26233b69d601bfac61628f5d74d2c3fa8e3206b1dce62c42ef924`  
		Last Modified: Tue, 08 Dec 2026 20:25:06 GMT  
		Size: 128.6 MB (128634805 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f9e8dad9e23f05ddb4f0753dcc9975496d21e493f2c1861976cb828bde4e837e`  
		Last Modified: Tue, 08 Dec 2026 20:25:03 GMT  
		Size: 541.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6-bookworm` - unknown; unknown

```console
$ docker pull ghost@sha256:aa2345d0f83f0a14832aaea9e708bb00468d3a42741493967ac37e2c989f6fba
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.4 MB (4371725 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7587725bfb9d1e58982205248277140acd1b2face6e1ee7bcf504a010acb83ab`

```dockerfile
```

-	Layers:
	-	`sha256:72da2b51d4cd8b7aa3a8236904333a0e2f8fa149c4a0a701fdef96d7520a4bfe`  
		Last Modified: Tue, 08 Dec 2026 20:25:03 GMT  
		Size: 4.3 MB (4336899 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e64e6c64512d8afdea86a8201b7db75d74b3cb7bc9157058577987a7ffc58f9c`  
		Last Modified: Tue, 08 Dec 2026 20:25:03 GMT  
		Size: 34.8 KB (34826 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:6-bookworm` - linux; arm64 variant v8

```console
$ docker pull ghost@sha256:f9605f8efaa7c04111df29e8894e9c8fa8f02b0743af7cf0008639d83bc9e47f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **220.1 MB (220055819 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9b9f3d65f4d39d39d9a326611e99701476f0faf02b2e4fa21954fa5454d4379d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:46:55 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Tue, 24 Nov 2026 04:47:15 GMT
ENV NODE_VERSION=22.23.5
# Tue, 24 Nov 2026 04:47:15 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       armhf) ARCH='armv7l' OPENSSL_ARCH='linux-armv4';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Tue, 24 Nov 2026 04:47:15 GMT
ENV YARN_VERSION=1.22.22
# Tue, 24 Nov 2026 04:47:28 GMT
RUN set -ex   && savedAptMark="$(apt-mark showmanual)"   && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr --no-install-recommends   && rm -rf /var/lib/apt/lists/*   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apt-mark auto '.*' > /dev/null   && { [ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; }   && find /usr/local -type f -executable -exec ldd '{}' ';'     | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'     | sort -u     | xargs -r dpkg-query --search     | cut -d: -f1     | sort -u     | xargs -r apt-mark manual   && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false   && yarn --version   && rm -rf /tmp/* # buildkit
# Tue, 24 Nov 2026 04:47:28 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 24 Nov 2026 04:47:28 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 24 Nov 2026 04:47:28 GMT
CMD ["node"]
# Tue, 08 Dec 2026 20:23:21 GMT
ENV GOSU_VERSION=1.19
# Tue, 08 Dec 2026 20:23:21 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 20:23:21 GMT
ENV NODE_ENV=production
# Tue, 08 Dec 2026 20:23:21 GMT
ENV GHOST_CLI_VERSION=1.35.0
# Tue, 08 Dec 2026 20:23:21 GMT
ENV GHOST_CLI_SHA=afc4ce08a018be8bbf8592c86af1cafc94a40cee
# Tue, 08 Dec 2026 20:23:21 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Tue, 08 Dec 2026 20:23:35 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Tue, 08 Dec 2026 20:23:35 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Tue, 08 Dec 2026 20:23:35 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Tue, 08 Dec 2026 20:23:35 GMT
ENV GHOST_VERSION=6.82.0
# Tue, 08 Dec 2026 20:24:04 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends g++ make python3; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Tue, 08 Dec 2026 20:24:05 GMT
WORKDIR /var/lib/ghost
# Tue, 08 Dec 2026 20:24:05 GMT
VOLUME [/var/lib/ghost/content]
# Tue, 08 Dec 2026 20:24:05 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 20:24:05 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 20:24:05 GMT
EXPOSE map[2368/tcp:{}]
# Tue, 08 Dec 2026 20:24:05 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:7f1aa0b5c351d0542b2066749ed47608e5873bcdd1fd14f4df6f0a05cac02f8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:09 GMT  
		Size: 28.1 MB (28144305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ffa9850d80ac251f798759e70d13f5b23247104cdbc29529ac33da67803dc709`  
		Last Modified: Tue, 24 Nov 2026 04:47:43 GMT  
		Size: 3.3 KB (3303 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8bb20b278fc7393990169b04560e84cec5828651fc1a4a2d22be8db47adac174`  
		Last Modified: Tue, 24 Nov 2026 04:47:45 GMT  
		Size: 50.0 MB (50044390 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:554452bf9594dae031b6e20e06e2df5ca7da3a17616a5ffb88c74d50d7acffa8`  
		Last Modified: Tue, 24 Nov 2026 04:47:44 GMT  
		Size: 1.7 MB (1713007 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9fe1c356e323ea430bdf1f8946cf3a3bb4ce90445f22aefeb16b63f931d0f007`  
		Last Modified: Tue, 24 Nov 2026 04:47:44 GMT  
		Size: 446.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:76e0a76a74c2f5f08ab71dcd75c70f6c745da06f407671dea9413824e62b4869`  
		Last Modified: Tue, 08 Dec 2026 20:24:46 GMT  
		Size: 1.2 MB (1201957 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eb14063b8a4518241f03743b12a081e15d43239729086f241114c99e43071a11`  
		Last Modified: Tue, 08 Dec 2026 20:24:47 GMT  
		Size: 10.7 MB (10661459 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2ca3930163adfe9bf2503c2a39bf32d1a5acea599287b4b334ecc46ae9564b1d`  
		Last Modified: Tue, 08 Dec 2026 20:24:49 GMT  
		Size: 128.3 MB (128286380 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ee9aa77f3548aed05eeab455a44a2e176e23c0e572f91e4ec009693a61d693c`  
		Last Modified: Tue, 08 Dec 2026 20:24:46 GMT  
		Size: 540.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6-bookworm` - unknown; unknown

```console
$ docker pull ghost@sha256:e4cfc6bf91e2c7592dae780221e7cf2cccbeacbf320c0dc134358dd812c85561
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4335766 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3845f257dcaf4dd108c814b3802dab554677d9f03e0c5cdf5640cbed6c148b42`

```dockerfile
```

-	Layers:
	-	`sha256:6116af5170a2071e79d8aa461f71f31629a99a04d4a327161ad60127c10ede7a`  
		Last Modified: Tue, 08 Dec 2026 20:24:46 GMT  
		Size: 4.3 MB (4300896 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4667fb7da3f24da856187feaec928e665c4a09621d73184613a64de11f09cab3`  
		Last Modified: Tue, 08 Dec 2026 20:24:46 GMT  
		Size: 34.9 KB (34870 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:6-next`

```console
$ docker pull ghost@sha256:335d35172f34f222261b5bef2d01aea7751554d119039c50abfd263e916b639c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ghost:6-next` - linux; amd64

```console
$ docker pull ghost@sha256:700e0038070b43c9f00c3102c2ded3586b63efce7857110211cf59436cf6abc7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **148.7 MB (148703219 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c8cc445df0af16fdee794c4d59c6c090c1da589357ca9c660ffd7c76e384ae1a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Tue, 01 Dec 2026 00:19:38 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Tue, 01 Dec 2026 00:20:00 GMT
ENV NODE_VERSION=26.14.0
# Tue, 01 Dec 2026 00:20:00 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       s390x) ARCH='s390x' OPENSSL_ARCH='linux*-s390x';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Tue, 01 Dec 2026 00:20:00 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 01 Dec 2026 00:20:00 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 01 Dec 2026 00:20:00 GMT
CMD ["node"]
# Tue, 08 Dec 2026 20:24:47 GMT
ENV GOSU_VERSION=1.19
# Tue, 08 Dec 2026 20:24:47 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-mark manual ca-certificates > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 20:24:47 GMT
RUN set -eux; 	deluser node; 	rm -rf /home/node; 	groupadd --gid 1000 ghost; 	useradd --uid 1000 --gid 1000 --home-dir /home/ghost --no-create-home --shell /bin/bash ghost # buildkit
# Tue, 08 Dec 2026 20:24:47 GMT
ENV GHOST_INSTALL=/home/ghost
# Tue, 08 Dec 2026 20:24:47 GMT
ENV GHOST_CONTENT=/home/ghost/content
# Tue, 08 Dec 2026 20:24:47 GMT
ENV GHOST_VERSION=6.82.0
# Tue, 08 Dec 2026 20:24:47 GMT
ENV GHOST_SOURCE=https://github.com/TryGhost/Ghost/archive/refs/tags/v6.82.0.tar.gz
# Tue, 08 Dec 2026 20:24:47 GMT
ENV GHOST_SOURCE_SHA256=d48fe2608cfcb4d31c4e883e6cae460d586e8d718c559bee067c2657f245b70c
# Tue, 08 Dec 2026 20:24:47 GMT
ENV GHOST_THEME_SOURCE_VERSION=1.7.7
# Tue, 08 Dec 2026 20:24:47 GMT
ENV GHOST_THEME_SOURCE=https://github.com/TryGhost/Source/archive/refs/tags/v1.7.7.tar.gz
# Tue, 08 Dec 2026 20:24:47 GMT
ENV GHOST_THEME_SOURCE_SHA256=cac7a6b0406a73bf62333d53a4955eed88f7ec9713abffd62a974435bd815056
# Tue, 08 Dec 2026 20:25:48 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates wget; 		preBuild="$(find /root /tmp -mindepth 1 | sort)"; 	buildTmp="$(mktemp -d)"; 	mkdir "$buildTmp/home" "$buildTmp/tmp"; 	export HOME="$buildTmp/home" TMPDIR="$buildTmp/tmp" XDG_CACHE_HOME="$buildTmp/cache" XDG_DATA_HOME="$buildTmp/data" npm_config_cache="$buildTmp/npm"; 		npm install --global --prefix "$buildTmp/corepack" corepack@0.37.0; 	export PATH="$buildTmp/corepack/bin:$PATH"; 	corepack enable --install-directory "$buildTmp/corepack/bin"; 		src=/usr/src/ghost; 	mkdir -p "$src"; 	cd "$src"; 	wget -O ghost.tar.gz "$GHOST_SOURCE"; 	echo "$GHOST_SOURCE_SHA256  ghost.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file ghost.tar.gz --strip-components=1; 	rm ghost.tar.gz; 	[ "$(node -p 'require("./ghost/package.json").version')" = "$GHOST_VERSION" ]; 		themeDir='ghost/content/themes/source'; 	mkdir -p "$themeDir"; 	wget -O source.tar.gz "$GHOST_THEME_SOURCE"; 	echo "$GHOST_THEME_SOURCE_SHA256  source.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file source.tar.gz --strip-components=1 --directory "$themeDir"; 	rm source.tar.gz; 	[ "$(node -p 'require(process.argv[1]).version' "./$themeDir/package.json")" = "$GHOST_THEME_SOURCE_VERSION" ]; 		export pnpm_config_enable_global_virtual_store=false CI=true NX_NO_CLOUD=true NX_DAEMON=false NX_TUI=false HUSKY=0; 		pnpm install --frozen-lockfile --no-runtime; 		pnpm --filter-prod 'ghost^...' --recursive run build; 	pnpm --filter ghost run build:tsc; 	pnpm --filter ghost run build:assets; 	GHOST_BUILD_VERSION="$GHOST_VERSION" pnpm nx run @tryghost/admin:build; 	[ -f ghost/core/built/admin/index.html ]; 	[ -d ghost/core/built/embed-renderer ]; 		pnpm --filter ghost --config.inject-workspace-packages=true deploy --prod "$GHOST_INSTALL"; 		cd /; 	rm -rf "$src" "$buildTmp"; 		cd "$GHOST_INSTALL"; 	node scripts/prune.mts "$GHOST_INSTALL" --profile=image; 		ln -s config.production.json config.development.json; 		mv content content.orig; 	mkdir content; 	[ -f content.orig/themes/source/package.json ]; 		chown -R ghost:ghost "$GHOST_INSTALL"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		unset HOME TMPDIR; 	newTmp="$(find /tmp -mindepth 1 -maxdepth 1 | grep -vxF "$preBuild" || :)"; 	[ -z "$newTmp" ] || rm -rf $newTmp; 	leftovers="$(find /root /tmp -mindepth 1 | grep -vxF "$preBuild" || :)"; 	if [ -n "$leftovers" ]; then echo >&2 "error: the build left files behind:"; echo >&2 "$leftovers"; exit 1; fi; 		node --version; 	gosu ghost node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Tue, 08 Dec 2026 20:25:48 GMT
ENV NODE_ENV=production
# Tue, 08 Dec 2026 20:25:48 GMT
COPY --chown=ghost:ghost config.production.json /home/ghost/ # buildkit
# Tue, 08 Dec 2026 20:25:49 GMT
RUN set -eux; 	chmod 1777 "$GHOST_CONTENT"; 	cd "$GHOST_INSTALL"; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_VERSION" ]; 	node -e 'JSON.parse(require("fs").readFileSync("config.production.json"))'; 	[ "$(readlink -f config.development.json)" = "$GHOST_INSTALL/config.production.json" ] # buildkit
# Tue, 08 Dec 2026 20:25:49 GMT
WORKDIR /home/ghost
# Tue, 08 Dec 2026 20:25:49 GMT
VOLUME [/home/ghost/content]
# Tue, 08 Dec 2026 20:25:49 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 20:25:49 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 20:25:49 GMT
EXPOSE map[2368/tcp:{}]
# Tue, 08 Dec 2026 20:25:49 GMT
CMD ["node" "index.js"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2cb86a4eb5284ec72da809ad977e4d13686f0966363c99464bf9139cc327d11b`  
		Last Modified: Tue, 01 Dec 2026 00:20:15 GMT  
		Size: 3.3 KB (3305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79c0f528fa703486624b632f3e0029a5cc32ac4af417a77eda368d42b9284577`  
		Last Modified: Tue, 01 Dec 2026 00:20:17 GMT  
		Size: 56.9 MB (56918157 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a09c8d128be6c84ebc2b6c36ff70b00dea548a447cf039f9b777a805444dd2a1`  
		Last Modified: Tue, 01 Dec 2026 00:20:15 GMT  
		Size: 447.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9a71eb21e97c1c5929c3063f3fd54c24bcbb0d34d349ae42cd904ee8aa216847`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 5.1 MB (5051845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fcd9c641bea7e1381cf5fdeda74d98f0961661bd94a71e1dba8805e19b2b8b1e`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 1.2 KB (1242 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ff539f1d52a16fe54cd7630f81a7e17d4351f201ad1c36f242213ef63d98cc9`  
		Last Modified: Tue, 08 Dec 2026 20:26:11 GMT  
		Size: 56.9 MB (56883654 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a255b44bc1d9242950fda9b4d1e770324614fe75b0480d6beb0d7cfb86ece09`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 379.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:810382727b913c8b1cb1503bc69d17042cdbb830adf0589807d7328507e45cdd`  
		Last Modified: Tue, 08 Dec 2026 20:26:10 GMT  
		Size: 147.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:17aa05fbec53c9baa2e91f80d274d7dd0377f2e0c5b3e08621194080cd5e8ae4`  
		Last Modified: Tue, 08 Dec 2026 20:26:11 GMT  
		Size: 1.8 KB (1829 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6-next` - unknown; unknown

```console
$ docker pull ghost@sha256:c3a2020bc125723dda325c316cde983ca02a7069d4c563535395b1ca8c0646db
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3664128 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7d4e1567ee12aef6718eb894c2bea837cd83e86c72af0428259bd07713f332df`

```dockerfile
```

-	Layers:
	-	`sha256:06099b9ba7131e17f5836ebd7b5733a042f43fa1fbfee5078f9f68c75055fe3d`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 3.6 MB (3620127 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:89dc135f7cf2f94265051279604b8667f7b880f3ce7d73433564d847e693d45e`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 44.0 KB (44001 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:6-next` - linux; arm64 variant v8

```console
$ docker pull ghost@sha256:a32796e774f0cb6d4cc3a65c7fa79241f289f36cbf7dfaf1a40de6d2a72f449b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **149.2 MB (149155015 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8e5eba44cadcf1d51c2f8c06cc670b62950554559d2bf74dd183778997ef016a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Tue, 01 Dec 2026 00:19:19 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Tue, 01 Dec 2026 00:19:43 GMT
ENV NODE_VERSION=26.14.0
# Tue, 01 Dec 2026 00:19:43 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       s390x) ARCH='s390x' OPENSSL_ARCH='linux*-s390x';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Tue, 01 Dec 2026 00:19:43 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 01 Dec 2026 00:19:43 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 01 Dec 2026 00:19:43 GMT
CMD ["node"]
# Tue, 08 Dec 2026 20:26:36 GMT
ENV GOSU_VERSION=1.19
# Tue, 08 Dec 2026 20:26:36 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-mark manual ca-certificates > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 20:26:37 GMT
RUN set -eux; 	deluser node; 	rm -rf /home/node; 	groupadd --gid 1000 ghost; 	useradd --uid 1000 --gid 1000 --home-dir /home/ghost --no-create-home --shell /bin/bash ghost # buildkit
# Tue, 08 Dec 2026 20:26:37 GMT
ENV GHOST_INSTALL=/home/ghost
# Tue, 08 Dec 2026 20:26:37 GMT
ENV GHOST_CONTENT=/home/ghost/content
# Tue, 08 Dec 2026 20:26:37 GMT
ENV GHOST_VERSION=6.82.0
# Tue, 08 Dec 2026 20:26:37 GMT
ENV GHOST_SOURCE=https://github.com/TryGhost/Ghost/archive/refs/tags/v6.82.0.tar.gz
# Tue, 08 Dec 2026 20:26:37 GMT
ENV GHOST_SOURCE_SHA256=d48fe2608cfcb4d31c4e883e6cae460d586e8d718c559bee067c2657f245b70c
# Tue, 08 Dec 2026 20:26:37 GMT
ENV GHOST_THEME_SOURCE_VERSION=1.7.7
# Tue, 08 Dec 2026 20:26:37 GMT
ENV GHOST_THEME_SOURCE=https://github.com/TryGhost/Source/archive/refs/tags/v1.7.7.tar.gz
# Tue, 08 Dec 2026 20:26:37 GMT
ENV GHOST_THEME_SOURCE_SHA256=cac7a6b0406a73bf62333d53a4955eed88f7ec9713abffd62a974435bd815056
# Tue, 08 Dec 2026 20:27:40 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates wget; 		preBuild="$(find /root /tmp -mindepth 1 | sort)"; 	buildTmp="$(mktemp -d)"; 	mkdir "$buildTmp/home" "$buildTmp/tmp"; 	export HOME="$buildTmp/home" TMPDIR="$buildTmp/tmp" XDG_CACHE_HOME="$buildTmp/cache" XDG_DATA_HOME="$buildTmp/data" npm_config_cache="$buildTmp/npm"; 		npm install --global --prefix "$buildTmp/corepack" corepack@0.37.0; 	export PATH="$buildTmp/corepack/bin:$PATH"; 	corepack enable --install-directory "$buildTmp/corepack/bin"; 		src=/usr/src/ghost; 	mkdir -p "$src"; 	cd "$src"; 	wget -O ghost.tar.gz "$GHOST_SOURCE"; 	echo "$GHOST_SOURCE_SHA256  ghost.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file ghost.tar.gz --strip-components=1; 	rm ghost.tar.gz; 	[ "$(node -p 'require("./ghost/package.json").version')" = "$GHOST_VERSION" ]; 		themeDir='ghost/content/themes/source'; 	mkdir -p "$themeDir"; 	wget -O source.tar.gz "$GHOST_THEME_SOURCE"; 	echo "$GHOST_THEME_SOURCE_SHA256  source.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file source.tar.gz --strip-components=1 --directory "$themeDir"; 	rm source.tar.gz; 	[ "$(node -p 'require(process.argv[1]).version' "./$themeDir/package.json")" = "$GHOST_THEME_SOURCE_VERSION" ]; 		export pnpm_config_enable_global_virtual_store=false CI=true NX_NO_CLOUD=true NX_DAEMON=false NX_TUI=false HUSKY=0; 		pnpm install --frozen-lockfile --no-runtime; 		pnpm --filter-prod 'ghost^...' --recursive run build; 	pnpm --filter ghost run build:tsc; 	pnpm --filter ghost run build:assets; 	GHOST_BUILD_VERSION="$GHOST_VERSION" pnpm nx run @tryghost/admin:build; 	[ -f ghost/core/built/admin/index.html ]; 	[ -d ghost/core/built/embed-renderer ]; 		pnpm --filter ghost --config.inject-workspace-packages=true deploy --prod "$GHOST_INSTALL"; 		cd /; 	rm -rf "$src" "$buildTmp"; 		cd "$GHOST_INSTALL"; 	node scripts/prune.mts "$GHOST_INSTALL" --profile=image; 		ln -s config.production.json config.development.json; 		mv content content.orig; 	mkdir content; 	[ -f content.orig/themes/source/package.json ]; 		chown -R ghost:ghost "$GHOST_INSTALL"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		unset HOME TMPDIR; 	newTmp="$(find /tmp -mindepth 1 -maxdepth 1 | grep -vxF "$preBuild" || :)"; 	[ -z "$newTmp" ] || rm -rf $newTmp; 	leftovers="$(find /root /tmp -mindepth 1 | grep -vxF "$preBuild" || :)"; 	if [ -n "$leftovers" ]; then echo >&2 "error: the build left files behind:"; echo >&2 "$leftovers"; exit 1; fi; 		node --version; 	gosu ghost node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Tue, 08 Dec 2026 20:27:40 GMT
ENV NODE_ENV=production
# Tue, 08 Dec 2026 20:27:40 GMT
COPY --chown=ghost:ghost config.production.json /home/ghost/ # buildkit
# Tue, 08 Dec 2026 20:27:40 GMT
RUN set -eux; 	chmod 1777 "$GHOST_CONTENT"; 	cd "$GHOST_INSTALL"; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_VERSION" ]; 	node -e 'JSON.parse(require("fs").readFileSync("config.production.json"))'; 	[ "$(readlink -f config.development.json)" = "$GHOST_INSTALL/config.production.json" ] # buildkit
# Tue, 08 Dec 2026 20:27:40 GMT
WORKDIR /home/ghost
# Tue, 08 Dec 2026 20:27:40 GMT
VOLUME [/home/ghost/content]
# Tue, 08 Dec 2026 20:27:40 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 20:27:40 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 20:27:40 GMT
EXPOSE map[2368/tcp:{}]
# Tue, 08 Dec 2026 20:27:40 GMT
CMD ["node" "index.js"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:05f189f030f5abacf831d8639b56e84bbdcf20fb84bae5ed0445659f03c7f90e`  
		Last Modified: Tue, 01 Dec 2026 00:20:00 GMT  
		Size: 3.3 KB (3308 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79acb826898ffaeb4849920518c87d9b727c4483db40d3751741fb815d8e6d36`  
		Last Modified: Tue, 01 Dec 2026 00:20:02 GMT  
		Size: 56.5 MB (56451698 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4ab6a07618aa405e652bfd11b9ac70f2977fdec60132c4e1124f1a774399ae33`  
		Last Modified: Tue, 01 Dec 2026 00:20:00 GMT  
		Size: 448.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3ab5e033191ec3b025ae6e87d38c40891c9f484414540225f773a3b42dc6626f`  
		Last Modified: Tue, 08 Dec 2026 20:28:03 GMT  
		Size: 5.3 MB (5347213 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:854cde0e57db4944fbfd3757d49548d132ef015c2cc24eff48bcbdedd9c3f0a8`  
		Last Modified: Tue, 08 Dec 2026 20:28:03 GMT  
		Size: 1.3 KB (1253 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8ac8123a5891a9fe6ca3c962efeeaa5a5ca9a2aa3c6bfcfa991423a6959689d`  
		Last Modified: Tue, 08 Dec 2026 20:28:05 GMT  
		Size: 57.2 MB (57150675 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:412ab927d9387c62919528573ad836aa590a4fc0b99b8577b5ac9dde77d3a176`  
		Last Modified: Tue, 08 Dec 2026 20:28:03 GMT  
		Size: 378.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9c236ceae8b1b3b45fb599a7b80397e1797bdf4908db65c063abe5ed29579ee`  
		Last Modified: Tue, 08 Dec 2026 20:28:04 GMT  
		Size: 146.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1b12a141a6615880ffcfbd246822450b1e6e58cfde93cf29962b3a25f0d59cb1`  
		Last Modified: Tue, 08 Dec 2026 20:28:04 GMT  
		Size: 1.8 KB (1830 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6-next` - unknown; unknown

```console
$ docker pull ghost@sha256:8644705ffdf51223b19e8db540864fc6a101b0f1c0dee24dccba15ff0d7a7257
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3664652 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c0117c07432c05ae0216f7a903215a66b2604e179a2f3998037f330654de6efb`

```dockerfile
```

-	Layers:
	-	`sha256:b4913fcf81a54b27d181cd30df7f473da939a53ee2b83f3051303a2d406ea10d`  
		Last Modified: Tue, 08 Dec 2026 20:28:03 GMT  
		Size: 3.6 MB (3620456 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9b9ff70b230e67fbc850d0f59e28ac415af6c71a78ad5dd675113aa7ef60adec`  
		Last Modified: Tue, 08 Dec 2026 20:28:03 GMT  
		Size: 44.2 KB (44196 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:6-next-alpine`

```console
$ docker pull ghost@sha256:7d97dc6a97a23327cf49b0fb778f64f766ad3a576d6da89859a8689b009c89b5
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ghost:6-next-alpine` - linux; amd64

```console
$ docker pull ghost@sha256:db86725ac2c821e2f47abecb6f1238e3bec46217b1aaefc27956cac5cb42bf7e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **120.7 MB (120668398 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a4a4d6ecc46ba5e8c987e091de50349d88eb393e35fdbddc077bce3cab4f32a7`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","index.js"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Tue, 01 Dec 2026 00:18:52 GMT
ENV NODE_VERSION=26.14.0
# Tue, 01 Dec 2026 00:18:52 GMT
RUN addgroup -g 1000 node     && adduser -u 1000 -G node -s /bin/sh -D node     && apk add --no-cache         libatomic         libstdc++     && apk add --no-cache --virtual .build-deps         gnupg         curl     && ARCH= OPENSSL_ARCH='linux*' && alpineArch="$(apk --print-arch)"       && case "${alpineArch##*-}" in         x86_64) ARCH='x64' OPENSSL_ARCH=linux-x86_64;;         aarch64) OPENSSL_ARCH=linux-aarch64;;         *) echo "unsupported architecture"; exit 1 ;;       esac     && export GNUPGHOME="$(mktemp -d)"     && set -ex     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do         { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||         { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done   && if [ "$ARCH" = "x64" ]; then     curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && ln -s /usr/local/bin/node /usr/local/bin/nodejs;   else     echo "Building from source"     && apk add --no-cache --virtual .build-deps-full         binutils-gold         g++         gcc         libgcc         linux-headers         make         python3         py-setuptools         rust         cargo     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xf "node-v$NODE_VERSION.tar.xz"     && cd "node-v$NODE_VERSION"     && ./configure     && make -j$(getconf _NPROCESSORS_ONLN) V=     && make install     && apk del .build-deps-full     && cd ..     && rm -Rf "node-v$NODE_VERSION"     && rm "node-v$NODE_VERSION.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt;   fi   && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;   && apk del .build-deps   && node --version   && npm --version   && rm -rf /tmp/* # buildkit
# Tue, 01 Dec 2026 00:18:52 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 01 Dec 2026 00:18:52 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 01 Dec 2026 00:18:52 GMT
CMD ["node"]
# Tue, 08 Dec 2026 20:24:57 GMT
ENV GOSU_VERSION=1.19
# Tue, 08 Dec 2026 20:24:57 GMT
RUN set -eux; 	apk add --no-cache --virtual .gosu-deps ca-certificates dpkg gnupg; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 20:24:57 GMT
RUN set -eux; 	deluser node; 	rm -rf /home/node; 	addgroup -g 1000 ghost; 	adduser -u 1000 -G ghost -h /home/ghost -s /bin/sh -H -D ghost # buildkit
# Tue, 08 Dec 2026 20:24:57 GMT
ENV GHOST_INSTALL=/home/ghost
# Tue, 08 Dec 2026 20:24:57 GMT
ENV GHOST_CONTENT=/home/ghost/content
# Tue, 08 Dec 2026 20:24:57 GMT
ENV GHOST_VERSION=6.82.0
# Tue, 08 Dec 2026 20:24:57 GMT
ENV GHOST_SOURCE=https://github.com/TryGhost/Ghost/archive/refs/tags/v6.82.0.tar.gz
# Tue, 08 Dec 2026 20:24:57 GMT
ENV GHOST_SOURCE_SHA256=d48fe2608cfcb4d31c4e883e6cae460d586e8d718c559bee067c2657f245b70c
# Tue, 08 Dec 2026 20:24:57 GMT
ENV GHOST_THEME_SOURCE_VERSION=1.7.7
# Tue, 08 Dec 2026 20:24:57 GMT
ENV GHOST_THEME_SOURCE=https://github.com/TryGhost/Source/archive/refs/tags/v1.7.7.tar.gz
# Tue, 08 Dec 2026 20:24:57 GMT
ENV GHOST_THEME_SOURCE_SHA256=cac7a6b0406a73bf62333d53a4955eed88f7ec9713abffd62a974435bd815056
# Tue, 08 Dec 2026 20:25:51 GMT
RUN set -eux; 	preBuild="$(find /root /tmp -mindepth 1 | sort)"; 	buildTmp="$(mktemp -d)"; 	mkdir "$buildTmp/home" "$buildTmp/tmp"; 	export HOME="$buildTmp/home" TMPDIR="$buildTmp/tmp" XDG_CACHE_HOME="$buildTmp/cache" XDG_DATA_HOME="$buildTmp/data" npm_config_cache="$buildTmp/npm"; 		npm install --global --prefix "$buildTmp/corepack" corepack@0.37.0; 	export PATH="$buildTmp/corepack/bin:$PATH"; 	corepack enable --install-directory "$buildTmp/corepack/bin"; 		src=/usr/src/ghost; 	mkdir -p "$src"; 	cd "$src"; 	wget -O ghost.tar.gz "$GHOST_SOURCE"; 	echo "$GHOST_SOURCE_SHA256  ghost.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file ghost.tar.gz --strip-components=1; 	rm ghost.tar.gz; 	[ "$(node -p 'require("./ghost/package.json").version')" = "$GHOST_VERSION" ]; 		themeDir='ghost/content/themes/source'; 	mkdir -p "$themeDir"; 	wget -O source.tar.gz "$GHOST_THEME_SOURCE"; 	echo "$GHOST_THEME_SOURCE_SHA256  source.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file source.tar.gz --strip-components=1 --directory "$themeDir"; 	rm source.tar.gz; 	[ "$(node -p 'require(process.argv[1]).version' "./$themeDir/package.json")" = "$GHOST_THEME_SOURCE_VERSION" ]; 		export pnpm_config_enable_global_virtual_store=false CI=true NX_NO_CLOUD=true NX_DAEMON=false NX_TUI=false HUSKY=0; 		pnpm install --frozen-lockfile --no-runtime; 		pnpm --filter-prod 'ghost^...' --recursive run build; 	pnpm --filter ghost run build:tsc; 	pnpm --filter ghost run build:assets; 	GHOST_BUILD_VERSION="$GHOST_VERSION" pnpm nx run @tryghost/admin:build; 	[ -f ghost/core/built/admin/index.html ]; 	[ -d ghost/core/built/embed-renderer ]; 		pnpm --filter ghost --config.inject-workspace-packages=true deploy --prod "$GHOST_INSTALL"; 		cd /; 	rm -rf "$src" "$buildTmp"; 		cd "$GHOST_INSTALL"; 	node scripts/prune.mts "$GHOST_INSTALL" --profile=image; 		ln -s config.production.json config.development.json; 		mv content content.orig; 	mkdir content; 	[ -f content.orig/themes/source/package.json ]; 		chown -R ghost:ghost "$GHOST_INSTALL"; 		unset HOME TMPDIR; 	newTmp="$(find /tmp -mindepth 1 -maxdepth 1 | grep -vxF "$preBuild" || :)"; 	[ -z "$newTmp" ] || rm -rf $newTmp; 	leftovers="$(find /root /tmp -mindepth 1 | grep -vxF "$preBuild" || :)"; 	if [ -n "$leftovers" ]; then echo >&2 "error: the build left files behind:"; echo >&2 "$leftovers"; exit 1; fi; 		node --version; 	gosu ghost node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Tue, 08 Dec 2026 20:25:51 GMT
ENV NODE_ENV=production
# Tue, 08 Dec 2026 20:25:51 GMT
COPY --chown=ghost:ghost config.production.json /home/ghost/ # buildkit
# Tue, 08 Dec 2026 20:25:51 GMT
RUN set -eux; 	chmod 1777 "$GHOST_CONTENT"; 	cd "$GHOST_INSTALL"; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_VERSION" ]; 	node -e 'JSON.parse(require("fs").readFileSync("config.production.json"))'; 	[ "$(readlink -f config.development.json)" = "$GHOST_INSTALL/config.production.json" ] # buildkit
# Tue, 08 Dec 2026 20:25:52 GMT
WORKDIR /home/ghost
# Tue, 08 Dec 2026 20:25:52 GMT
VOLUME [/home/ghost/content]
# Tue, 08 Dec 2026 20:25:52 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 20:25:52 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 20:25:52 GMT
EXPOSE map[2368/tcp:{}]
# Tue, 08 Dec 2026 20:25:52 GMT
CMD ["node" "index.js"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ae9428408b03347bfe6137c1f1cbad3e22a19f17db154b2aefff7d1e29407d47`  
		Last Modified: Tue, 01 Dec 2026 00:19:07 GMT  
		Size: 59.1 MB (59142696 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a40554055df01ee5ac7e87cb43526cdb0d8542d23668a0b32f1ee1a889779a9c`  
		Last Modified: Tue, 01 Dec 2026 00:19:05 GMT  
		Size: 443.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ae7a614b24d43b48a5a8508e16d3a2c1e8a84029e17bc61e840ffd79611c160`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 901.0 KB (901003 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:263645e07b63d9eed1f8eabec6bbd4a900b7dc37c5d736d51391d20380d8883d`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 934.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8b692e9013a66b1ef63e72e4a28b88602a1ca7c57a5fbf23b31b38cc8be1c2d5`  
		Last Modified: Tue, 08 Dec 2026 20:26:10 GMT  
		Size: 56.8 MB (56767270 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8844f4b10750f9b1d1003f61b221e0a766aef26446bb57c195ef087932056cc6`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 377.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:db1af3eb145e631a84e9c5aef630c44f65ad39690a8497898f1462e7faf76e87`  
		Last Modified: Tue, 08 Dec 2026 20:26:10 GMT  
		Size: 144.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:10fbf0eb0e06c31d1c702bd3d2f40731e34532109520fcd9e25f2b4d4ce13325`  
		Last Modified: Tue, 08 Dec 2026 20:26:10 GMT  
		Size: 1.8 KB (1826 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6-next-alpine` - unknown; unknown

```console
$ docker pull ghost@sha256:c35d70c81f34c89349b3900c9438af8a4d20b158c4eb81110ea73211fc8316d9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.6 MB (1637573 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8c2fc4b7ebe7fcabe312a0a5313babcd401084bc7bbac1aa7c080c3070dbd847`

```dockerfile
```

-	Layers:
	-	`sha256:d3e6236d617532ea0b178f36f9c0acb545e5bd57167611942c9adb9414c8ffa3`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 1.6 MB (1597419 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c3c24069efc78f96fc0f0c4b2f0c17cb27e2dccb41df0b4294bb5524a84978d9`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 40.2 KB (40154 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:6-next-alpine` - linux; arm64 variant v8

```console
$ docker pull ghost@sha256:940234305e2b241d3b2e4f8c45525a480661818d5c39fb25ad15a47ea8aec26c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **126.1 MB (126087140 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e35cee72700a5ade1f3c54eedf757cc0cec4472d1be559c3e46db69bb312d6b3`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","index.js"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Tue, 01 Dec 2026 01:08:09 GMT
ENV NODE_VERSION=26.14.0
# Tue, 01 Dec 2026 01:08:09 GMT
RUN addgroup -g 1000 node     && adduser -u 1000 -G node -s /bin/sh -D node     && apk add --no-cache         libatomic         libstdc++     && apk add --no-cache --virtual .build-deps         gnupg         curl     && ARCH= OPENSSL_ARCH='linux*' && alpineArch="$(apk --print-arch)"       && case "${alpineArch##*-}" in         x86_64) ARCH='x64' OPENSSL_ARCH=linux-x86_64;;         aarch64) OPENSSL_ARCH=linux-aarch64;;         *) echo "unsupported architecture"; exit 1 ;;       esac     && export GNUPGHOME="$(mktemp -d)"     && set -ex     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do         { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||         { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done   && if [ "$ARCH" = "x64" ]; then     curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && ln -s /usr/local/bin/node /usr/local/bin/nodejs;   else     echo "Building from source"     && apk add --no-cache --virtual .build-deps-full         binutils-gold         g++         gcc         libgcc         linux-headers         make         python3         py-setuptools         rust         cargo     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xf "node-v$NODE_VERSION.tar.xz"     && cd "node-v$NODE_VERSION"     && ./configure     && make -j$(getconf _NPROCESSORS_ONLN) V=     && make install     && apk del .build-deps-full     && cd ..     && rm -Rf "node-v$NODE_VERSION"     && rm "node-v$NODE_VERSION.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt;   fi   && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;   && apk del .build-deps   && node --version   && npm --version   && rm -rf /tmp/* # buildkit
# Tue, 01 Dec 2026 01:08:09 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 01 Dec 2026 01:08:09 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 01 Dec 2026 01:08:09 GMT
CMD ["node"]
# Tue, 08 Dec 2026 20:26:25 GMT
ENV GOSU_VERSION=1.19
# Tue, 08 Dec 2026 20:26:25 GMT
RUN set -eux; 	apk add --no-cache --virtual .gosu-deps ca-certificates dpkg gnupg; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 20:26:25 GMT
RUN set -eux; 	deluser node; 	rm -rf /home/node; 	addgroup -g 1000 ghost; 	adduser -u 1000 -G ghost -h /home/ghost -s /bin/sh -H -D ghost # buildkit
# Tue, 08 Dec 2026 20:26:25 GMT
ENV GHOST_INSTALL=/home/ghost
# Tue, 08 Dec 2026 20:26:25 GMT
ENV GHOST_CONTENT=/home/ghost/content
# Tue, 08 Dec 2026 20:26:25 GMT
ENV GHOST_VERSION=6.82.0
# Tue, 08 Dec 2026 20:26:25 GMT
ENV GHOST_SOURCE=https://github.com/TryGhost/Ghost/archive/refs/tags/v6.82.0.tar.gz
# Tue, 08 Dec 2026 20:26:25 GMT
ENV GHOST_SOURCE_SHA256=d48fe2608cfcb4d31c4e883e6cae460d586e8d718c559bee067c2657f245b70c
# Tue, 08 Dec 2026 20:26:25 GMT
ENV GHOST_THEME_SOURCE_VERSION=1.7.7
# Tue, 08 Dec 2026 20:26:25 GMT
ENV GHOST_THEME_SOURCE=https://github.com/TryGhost/Source/archive/refs/tags/v1.7.7.tar.gz
# Tue, 08 Dec 2026 20:26:25 GMT
ENV GHOST_THEME_SOURCE_SHA256=cac7a6b0406a73bf62333d53a4955eed88f7ec9713abffd62a974435bd815056
# Tue, 08 Dec 2026 20:27:28 GMT
RUN set -eux; 	preBuild="$(find /root /tmp -mindepth 1 | sort)"; 	buildTmp="$(mktemp -d)"; 	mkdir "$buildTmp/home" "$buildTmp/tmp"; 	export HOME="$buildTmp/home" TMPDIR="$buildTmp/tmp" XDG_CACHE_HOME="$buildTmp/cache" XDG_DATA_HOME="$buildTmp/data" npm_config_cache="$buildTmp/npm"; 		npm install --global --prefix "$buildTmp/corepack" corepack@0.37.0; 	export PATH="$buildTmp/corepack/bin:$PATH"; 	corepack enable --install-directory "$buildTmp/corepack/bin"; 		src=/usr/src/ghost; 	mkdir -p "$src"; 	cd "$src"; 	wget -O ghost.tar.gz "$GHOST_SOURCE"; 	echo "$GHOST_SOURCE_SHA256  ghost.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file ghost.tar.gz --strip-components=1; 	rm ghost.tar.gz; 	[ "$(node -p 'require("./ghost/package.json").version')" = "$GHOST_VERSION" ]; 		themeDir='ghost/content/themes/source'; 	mkdir -p "$themeDir"; 	wget -O source.tar.gz "$GHOST_THEME_SOURCE"; 	echo "$GHOST_THEME_SOURCE_SHA256  source.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file source.tar.gz --strip-components=1 --directory "$themeDir"; 	rm source.tar.gz; 	[ "$(node -p 'require(process.argv[1]).version' "./$themeDir/package.json")" = "$GHOST_THEME_SOURCE_VERSION" ]; 		export pnpm_config_enable_global_virtual_store=false CI=true NX_NO_CLOUD=true NX_DAEMON=false NX_TUI=false HUSKY=0; 		pnpm install --frozen-lockfile --no-runtime; 		pnpm --filter-prod 'ghost^...' --recursive run build; 	pnpm --filter ghost run build:tsc; 	pnpm --filter ghost run build:assets; 	GHOST_BUILD_VERSION="$GHOST_VERSION" pnpm nx run @tryghost/admin:build; 	[ -f ghost/core/built/admin/index.html ]; 	[ -d ghost/core/built/embed-renderer ]; 		pnpm --filter ghost --config.inject-workspace-packages=true deploy --prod "$GHOST_INSTALL"; 		cd /; 	rm -rf "$src" "$buildTmp"; 		cd "$GHOST_INSTALL"; 	node scripts/prune.mts "$GHOST_INSTALL" --profile=image; 		ln -s config.production.json config.development.json; 		mv content content.orig; 	mkdir content; 	[ -f content.orig/themes/source/package.json ]; 		chown -R ghost:ghost "$GHOST_INSTALL"; 		unset HOME TMPDIR; 	newTmp="$(find /tmp -mindepth 1 -maxdepth 1 | grep -vxF "$preBuild" || :)"; 	[ -z "$newTmp" ] || rm -rf $newTmp; 	leftovers="$(find /root /tmp -mindepth 1 | grep -vxF "$preBuild" || :)"; 	if [ -n "$leftovers" ]; then echo >&2 "error: the build left files behind:"; echo >&2 "$leftovers"; exit 1; fi; 		node --version; 	gosu ghost node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Tue, 08 Dec 2026 20:27:28 GMT
ENV NODE_ENV=production
# Tue, 08 Dec 2026 20:27:28 GMT
COPY --chown=ghost:ghost config.production.json /home/ghost/ # buildkit
# Tue, 08 Dec 2026 20:27:28 GMT
RUN set -eux; 	chmod 1777 "$GHOST_CONTENT"; 	cd "$GHOST_INSTALL"; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_VERSION" ]; 	node -e 'JSON.parse(require("fs").readFileSync("config.production.json"))'; 	[ "$(readlink -f config.development.json)" = "$GHOST_INSTALL/config.production.json" ] # buildkit
# Tue, 08 Dec 2026 20:27:28 GMT
WORKDIR /home/ghost
# Tue, 08 Dec 2026 20:27:28 GMT
VOLUME [/home/ghost/content]
# Tue, 08 Dec 2026 20:27:28 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 20:27:28 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 20:27:28 GMT
EXPOSE map[2368/tcp:{}]
# Tue, 08 Dec 2026 20:27:28 GMT
CMD ["node" "index.js"]
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:82f41a0d30d4fb2c37d376918dc7f5f1479968e0c4cbb1d83d24fdf37c5c0ec5`  
		Last Modified: Tue, 01 Dec 2026 01:08:27 GMT  
		Size: 63.8 MB (63796373 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed01061633b9e28173e24148976c7e694294b97a3b52888e280fa273ed9706b9`  
		Last Modified: Tue, 01 Dec 2026 01:08:25 GMT  
		Size: 444.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9a8eeadee66af4728ddba5c49b8dd08ed31e404111d4cfc926cc766dc1755d0`  
		Last Modified: Tue, 08 Dec 2026 20:27:49 GMT  
		Size: 853.8 KB (853756 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b0c8cc2fe4ef7325eb659edc1ffb369faaf9694b8d4a14ddca2b69af6afa21c9`  
		Last Modified: Tue, 08 Dec 2026 20:27:49 GMT  
		Size: 935.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3b6f36ddb3a20f4120157e05b3625e521b6973ec9c02761cf3d9925248463222`  
		Last Modified: Tue, 08 Dec 2026 20:27:51 GMT  
		Size: 57.2 MB (57242650 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3431d4e921931a05de60e8def8e2bacbbca12c5ea0ef8cf7355c76331ffef640`  
		Last Modified: Tue, 08 Dec 2026 20:27:49 GMT  
		Size: 378.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd34ed1cce3550b729576bac50565a39eee6d8f41e4e23865a336e6d734d6c36`  
		Last Modified: Tue, 08 Dec 2026 20:27:50 GMT  
		Size: 147.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2510c840bcfe4de7d4298996b57bb64bb0812bd85d34168455bd2950b05ef484`  
		Last Modified: Tue, 08 Dec 2026 20:27:51 GMT  
		Size: 1.8 KB (1830 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6-next-alpine` - unknown; unknown

```console
$ docker pull ghost@sha256:3b7754b37fbd9ddae844a5ea40f1d55f4a218fb6d644aa608ae944c8a18d2ea6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.6 MB (1637254 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b7e45d802138df8b439bfcd257b1cb20068365e8857685dea867726dc11895fa`

```dockerfile
```

-	Layers:
	-	`sha256:3c08ace28bee208635e2fbf8bf04d8e25c2ae822014ad89a3a4caadc7903ef35`  
		Last Modified: Tue, 08 Dec 2026 20:27:50 GMT  
		Size: 1.6 MB (1596903 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9fe56ad304011aca2eb50715fb7810ba5e06149ae250f412cf776829dccdec39`  
		Last Modified: Tue, 08 Dec 2026 20:27:49 GMT  
		Size: 40.4 KB (40351 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:6-next-alpine3.24`

```console
$ docker pull ghost@sha256:7d97dc6a97a23327cf49b0fb778f64f766ad3a576d6da89859a8689b009c89b5
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ghost:6-next-alpine3.24` - linux; amd64

```console
$ docker pull ghost@sha256:db86725ac2c821e2f47abecb6f1238e3bec46217b1aaefc27956cac5cb42bf7e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **120.7 MB (120668398 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a4a4d6ecc46ba5e8c987e091de50349d88eb393e35fdbddc077bce3cab4f32a7`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","index.js"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Tue, 01 Dec 2026 00:18:52 GMT
ENV NODE_VERSION=26.14.0
# Tue, 01 Dec 2026 00:18:52 GMT
RUN addgroup -g 1000 node     && adduser -u 1000 -G node -s /bin/sh -D node     && apk add --no-cache         libatomic         libstdc++     && apk add --no-cache --virtual .build-deps         gnupg         curl     && ARCH= OPENSSL_ARCH='linux*' && alpineArch="$(apk --print-arch)"       && case "${alpineArch##*-}" in         x86_64) ARCH='x64' OPENSSL_ARCH=linux-x86_64;;         aarch64) OPENSSL_ARCH=linux-aarch64;;         *) echo "unsupported architecture"; exit 1 ;;       esac     && export GNUPGHOME="$(mktemp -d)"     && set -ex     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do         { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||         { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done   && if [ "$ARCH" = "x64" ]; then     curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && ln -s /usr/local/bin/node /usr/local/bin/nodejs;   else     echo "Building from source"     && apk add --no-cache --virtual .build-deps-full         binutils-gold         g++         gcc         libgcc         linux-headers         make         python3         py-setuptools         rust         cargo     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xf "node-v$NODE_VERSION.tar.xz"     && cd "node-v$NODE_VERSION"     && ./configure     && make -j$(getconf _NPROCESSORS_ONLN) V=     && make install     && apk del .build-deps-full     && cd ..     && rm -Rf "node-v$NODE_VERSION"     && rm "node-v$NODE_VERSION.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt;   fi   && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;   && apk del .build-deps   && node --version   && npm --version   && rm -rf /tmp/* # buildkit
# Tue, 01 Dec 2026 00:18:52 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 01 Dec 2026 00:18:52 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 01 Dec 2026 00:18:52 GMT
CMD ["node"]
# Tue, 08 Dec 2026 20:24:57 GMT
ENV GOSU_VERSION=1.19
# Tue, 08 Dec 2026 20:24:57 GMT
RUN set -eux; 	apk add --no-cache --virtual .gosu-deps ca-certificates dpkg gnupg; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 20:24:57 GMT
RUN set -eux; 	deluser node; 	rm -rf /home/node; 	addgroup -g 1000 ghost; 	adduser -u 1000 -G ghost -h /home/ghost -s /bin/sh -H -D ghost # buildkit
# Tue, 08 Dec 2026 20:24:57 GMT
ENV GHOST_INSTALL=/home/ghost
# Tue, 08 Dec 2026 20:24:57 GMT
ENV GHOST_CONTENT=/home/ghost/content
# Tue, 08 Dec 2026 20:24:57 GMT
ENV GHOST_VERSION=6.82.0
# Tue, 08 Dec 2026 20:24:57 GMT
ENV GHOST_SOURCE=https://github.com/TryGhost/Ghost/archive/refs/tags/v6.82.0.tar.gz
# Tue, 08 Dec 2026 20:24:57 GMT
ENV GHOST_SOURCE_SHA256=d48fe2608cfcb4d31c4e883e6cae460d586e8d718c559bee067c2657f245b70c
# Tue, 08 Dec 2026 20:24:57 GMT
ENV GHOST_THEME_SOURCE_VERSION=1.7.7
# Tue, 08 Dec 2026 20:24:57 GMT
ENV GHOST_THEME_SOURCE=https://github.com/TryGhost/Source/archive/refs/tags/v1.7.7.tar.gz
# Tue, 08 Dec 2026 20:24:57 GMT
ENV GHOST_THEME_SOURCE_SHA256=cac7a6b0406a73bf62333d53a4955eed88f7ec9713abffd62a974435bd815056
# Tue, 08 Dec 2026 20:25:51 GMT
RUN set -eux; 	preBuild="$(find /root /tmp -mindepth 1 | sort)"; 	buildTmp="$(mktemp -d)"; 	mkdir "$buildTmp/home" "$buildTmp/tmp"; 	export HOME="$buildTmp/home" TMPDIR="$buildTmp/tmp" XDG_CACHE_HOME="$buildTmp/cache" XDG_DATA_HOME="$buildTmp/data" npm_config_cache="$buildTmp/npm"; 		npm install --global --prefix "$buildTmp/corepack" corepack@0.37.0; 	export PATH="$buildTmp/corepack/bin:$PATH"; 	corepack enable --install-directory "$buildTmp/corepack/bin"; 		src=/usr/src/ghost; 	mkdir -p "$src"; 	cd "$src"; 	wget -O ghost.tar.gz "$GHOST_SOURCE"; 	echo "$GHOST_SOURCE_SHA256  ghost.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file ghost.tar.gz --strip-components=1; 	rm ghost.tar.gz; 	[ "$(node -p 'require("./ghost/package.json").version')" = "$GHOST_VERSION" ]; 		themeDir='ghost/content/themes/source'; 	mkdir -p "$themeDir"; 	wget -O source.tar.gz "$GHOST_THEME_SOURCE"; 	echo "$GHOST_THEME_SOURCE_SHA256  source.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file source.tar.gz --strip-components=1 --directory "$themeDir"; 	rm source.tar.gz; 	[ "$(node -p 'require(process.argv[1]).version' "./$themeDir/package.json")" = "$GHOST_THEME_SOURCE_VERSION" ]; 		export pnpm_config_enable_global_virtual_store=false CI=true NX_NO_CLOUD=true NX_DAEMON=false NX_TUI=false HUSKY=0; 		pnpm install --frozen-lockfile --no-runtime; 		pnpm --filter-prod 'ghost^...' --recursive run build; 	pnpm --filter ghost run build:tsc; 	pnpm --filter ghost run build:assets; 	GHOST_BUILD_VERSION="$GHOST_VERSION" pnpm nx run @tryghost/admin:build; 	[ -f ghost/core/built/admin/index.html ]; 	[ -d ghost/core/built/embed-renderer ]; 		pnpm --filter ghost --config.inject-workspace-packages=true deploy --prod "$GHOST_INSTALL"; 		cd /; 	rm -rf "$src" "$buildTmp"; 		cd "$GHOST_INSTALL"; 	node scripts/prune.mts "$GHOST_INSTALL" --profile=image; 		ln -s config.production.json config.development.json; 		mv content content.orig; 	mkdir content; 	[ -f content.orig/themes/source/package.json ]; 		chown -R ghost:ghost "$GHOST_INSTALL"; 		unset HOME TMPDIR; 	newTmp="$(find /tmp -mindepth 1 -maxdepth 1 | grep -vxF "$preBuild" || :)"; 	[ -z "$newTmp" ] || rm -rf $newTmp; 	leftovers="$(find /root /tmp -mindepth 1 | grep -vxF "$preBuild" || :)"; 	if [ -n "$leftovers" ]; then echo >&2 "error: the build left files behind:"; echo >&2 "$leftovers"; exit 1; fi; 		node --version; 	gosu ghost node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Tue, 08 Dec 2026 20:25:51 GMT
ENV NODE_ENV=production
# Tue, 08 Dec 2026 20:25:51 GMT
COPY --chown=ghost:ghost config.production.json /home/ghost/ # buildkit
# Tue, 08 Dec 2026 20:25:51 GMT
RUN set -eux; 	chmod 1777 "$GHOST_CONTENT"; 	cd "$GHOST_INSTALL"; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_VERSION" ]; 	node -e 'JSON.parse(require("fs").readFileSync("config.production.json"))'; 	[ "$(readlink -f config.development.json)" = "$GHOST_INSTALL/config.production.json" ] # buildkit
# Tue, 08 Dec 2026 20:25:52 GMT
WORKDIR /home/ghost
# Tue, 08 Dec 2026 20:25:52 GMT
VOLUME [/home/ghost/content]
# Tue, 08 Dec 2026 20:25:52 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 20:25:52 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 20:25:52 GMT
EXPOSE map[2368/tcp:{}]
# Tue, 08 Dec 2026 20:25:52 GMT
CMD ["node" "index.js"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ae9428408b03347bfe6137c1f1cbad3e22a19f17db154b2aefff7d1e29407d47`  
		Last Modified: Tue, 01 Dec 2026 00:19:07 GMT  
		Size: 59.1 MB (59142696 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a40554055df01ee5ac7e87cb43526cdb0d8542d23668a0b32f1ee1a889779a9c`  
		Last Modified: Tue, 01 Dec 2026 00:19:05 GMT  
		Size: 443.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ae7a614b24d43b48a5a8508e16d3a2c1e8a84029e17bc61e840ffd79611c160`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 901.0 KB (901003 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:263645e07b63d9eed1f8eabec6bbd4a900b7dc37c5d736d51391d20380d8883d`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 934.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8b692e9013a66b1ef63e72e4a28b88602a1ca7c57a5fbf23b31b38cc8be1c2d5`  
		Last Modified: Tue, 08 Dec 2026 20:26:10 GMT  
		Size: 56.8 MB (56767270 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8844f4b10750f9b1d1003f61b221e0a766aef26446bb57c195ef087932056cc6`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 377.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:db1af3eb145e631a84e9c5aef630c44f65ad39690a8497898f1462e7faf76e87`  
		Last Modified: Tue, 08 Dec 2026 20:26:10 GMT  
		Size: 144.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:10fbf0eb0e06c31d1c702bd3d2f40731e34532109520fcd9e25f2b4d4ce13325`  
		Last Modified: Tue, 08 Dec 2026 20:26:10 GMT  
		Size: 1.8 KB (1826 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6-next-alpine3.24` - unknown; unknown

```console
$ docker pull ghost@sha256:c35d70c81f34c89349b3900c9438af8a4d20b158c4eb81110ea73211fc8316d9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.6 MB (1637573 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8c2fc4b7ebe7fcabe312a0a5313babcd401084bc7bbac1aa7c080c3070dbd847`

```dockerfile
```

-	Layers:
	-	`sha256:d3e6236d617532ea0b178f36f9c0acb545e5bd57167611942c9adb9414c8ffa3`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 1.6 MB (1597419 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c3c24069efc78f96fc0f0c4b2f0c17cb27e2dccb41df0b4294bb5524a84978d9`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 40.2 KB (40154 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:6-next-alpine3.24` - linux; arm64 variant v8

```console
$ docker pull ghost@sha256:940234305e2b241d3b2e4f8c45525a480661818d5c39fb25ad15a47ea8aec26c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **126.1 MB (126087140 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e35cee72700a5ade1f3c54eedf757cc0cec4472d1be559c3e46db69bb312d6b3`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","index.js"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Tue, 01 Dec 2026 01:08:09 GMT
ENV NODE_VERSION=26.14.0
# Tue, 01 Dec 2026 01:08:09 GMT
RUN addgroup -g 1000 node     && adduser -u 1000 -G node -s /bin/sh -D node     && apk add --no-cache         libatomic         libstdc++     && apk add --no-cache --virtual .build-deps         gnupg         curl     && ARCH= OPENSSL_ARCH='linux*' && alpineArch="$(apk --print-arch)"       && case "${alpineArch##*-}" in         x86_64) ARCH='x64' OPENSSL_ARCH=linux-x86_64;;         aarch64) OPENSSL_ARCH=linux-aarch64;;         *) echo "unsupported architecture"; exit 1 ;;       esac     && export GNUPGHOME="$(mktemp -d)"     && set -ex     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do         { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||         { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done   && if [ "$ARCH" = "x64" ]; then     curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && ln -s /usr/local/bin/node /usr/local/bin/nodejs;   else     echo "Building from source"     && apk add --no-cache --virtual .build-deps-full         binutils-gold         g++         gcc         libgcc         linux-headers         make         python3         py-setuptools         rust         cargo     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xf "node-v$NODE_VERSION.tar.xz"     && cd "node-v$NODE_VERSION"     && ./configure     && make -j$(getconf _NPROCESSORS_ONLN) V=     && make install     && apk del .build-deps-full     && cd ..     && rm -Rf "node-v$NODE_VERSION"     && rm "node-v$NODE_VERSION.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt;   fi   && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;   && apk del .build-deps   && node --version   && npm --version   && rm -rf /tmp/* # buildkit
# Tue, 01 Dec 2026 01:08:09 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 01 Dec 2026 01:08:09 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 01 Dec 2026 01:08:09 GMT
CMD ["node"]
# Tue, 08 Dec 2026 20:26:25 GMT
ENV GOSU_VERSION=1.19
# Tue, 08 Dec 2026 20:26:25 GMT
RUN set -eux; 	apk add --no-cache --virtual .gosu-deps ca-certificates dpkg gnupg; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 20:26:25 GMT
RUN set -eux; 	deluser node; 	rm -rf /home/node; 	addgroup -g 1000 ghost; 	adduser -u 1000 -G ghost -h /home/ghost -s /bin/sh -H -D ghost # buildkit
# Tue, 08 Dec 2026 20:26:25 GMT
ENV GHOST_INSTALL=/home/ghost
# Tue, 08 Dec 2026 20:26:25 GMT
ENV GHOST_CONTENT=/home/ghost/content
# Tue, 08 Dec 2026 20:26:25 GMT
ENV GHOST_VERSION=6.82.0
# Tue, 08 Dec 2026 20:26:25 GMT
ENV GHOST_SOURCE=https://github.com/TryGhost/Ghost/archive/refs/tags/v6.82.0.tar.gz
# Tue, 08 Dec 2026 20:26:25 GMT
ENV GHOST_SOURCE_SHA256=d48fe2608cfcb4d31c4e883e6cae460d586e8d718c559bee067c2657f245b70c
# Tue, 08 Dec 2026 20:26:25 GMT
ENV GHOST_THEME_SOURCE_VERSION=1.7.7
# Tue, 08 Dec 2026 20:26:25 GMT
ENV GHOST_THEME_SOURCE=https://github.com/TryGhost/Source/archive/refs/tags/v1.7.7.tar.gz
# Tue, 08 Dec 2026 20:26:25 GMT
ENV GHOST_THEME_SOURCE_SHA256=cac7a6b0406a73bf62333d53a4955eed88f7ec9713abffd62a974435bd815056
# Tue, 08 Dec 2026 20:27:28 GMT
RUN set -eux; 	preBuild="$(find /root /tmp -mindepth 1 | sort)"; 	buildTmp="$(mktemp -d)"; 	mkdir "$buildTmp/home" "$buildTmp/tmp"; 	export HOME="$buildTmp/home" TMPDIR="$buildTmp/tmp" XDG_CACHE_HOME="$buildTmp/cache" XDG_DATA_HOME="$buildTmp/data" npm_config_cache="$buildTmp/npm"; 		npm install --global --prefix "$buildTmp/corepack" corepack@0.37.0; 	export PATH="$buildTmp/corepack/bin:$PATH"; 	corepack enable --install-directory "$buildTmp/corepack/bin"; 		src=/usr/src/ghost; 	mkdir -p "$src"; 	cd "$src"; 	wget -O ghost.tar.gz "$GHOST_SOURCE"; 	echo "$GHOST_SOURCE_SHA256  ghost.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file ghost.tar.gz --strip-components=1; 	rm ghost.tar.gz; 	[ "$(node -p 'require("./ghost/package.json").version')" = "$GHOST_VERSION" ]; 		themeDir='ghost/content/themes/source'; 	mkdir -p "$themeDir"; 	wget -O source.tar.gz "$GHOST_THEME_SOURCE"; 	echo "$GHOST_THEME_SOURCE_SHA256  source.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file source.tar.gz --strip-components=1 --directory "$themeDir"; 	rm source.tar.gz; 	[ "$(node -p 'require(process.argv[1]).version' "./$themeDir/package.json")" = "$GHOST_THEME_SOURCE_VERSION" ]; 		export pnpm_config_enable_global_virtual_store=false CI=true NX_NO_CLOUD=true NX_DAEMON=false NX_TUI=false HUSKY=0; 		pnpm install --frozen-lockfile --no-runtime; 		pnpm --filter-prod 'ghost^...' --recursive run build; 	pnpm --filter ghost run build:tsc; 	pnpm --filter ghost run build:assets; 	GHOST_BUILD_VERSION="$GHOST_VERSION" pnpm nx run @tryghost/admin:build; 	[ -f ghost/core/built/admin/index.html ]; 	[ -d ghost/core/built/embed-renderer ]; 		pnpm --filter ghost --config.inject-workspace-packages=true deploy --prod "$GHOST_INSTALL"; 		cd /; 	rm -rf "$src" "$buildTmp"; 		cd "$GHOST_INSTALL"; 	node scripts/prune.mts "$GHOST_INSTALL" --profile=image; 		ln -s config.production.json config.development.json; 		mv content content.orig; 	mkdir content; 	[ -f content.orig/themes/source/package.json ]; 		chown -R ghost:ghost "$GHOST_INSTALL"; 		unset HOME TMPDIR; 	newTmp="$(find /tmp -mindepth 1 -maxdepth 1 | grep -vxF "$preBuild" || :)"; 	[ -z "$newTmp" ] || rm -rf $newTmp; 	leftovers="$(find /root /tmp -mindepth 1 | grep -vxF "$preBuild" || :)"; 	if [ -n "$leftovers" ]; then echo >&2 "error: the build left files behind:"; echo >&2 "$leftovers"; exit 1; fi; 		node --version; 	gosu ghost node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Tue, 08 Dec 2026 20:27:28 GMT
ENV NODE_ENV=production
# Tue, 08 Dec 2026 20:27:28 GMT
COPY --chown=ghost:ghost config.production.json /home/ghost/ # buildkit
# Tue, 08 Dec 2026 20:27:28 GMT
RUN set -eux; 	chmod 1777 "$GHOST_CONTENT"; 	cd "$GHOST_INSTALL"; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_VERSION" ]; 	node -e 'JSON.parse(require("fs").readFileSync("config.production.json"))'; 	[ "$(readlink -f config.development.json)" = "$GHOST_INSTALL/config.production.json" ] # buildkit
# Tue, 08 Dec 2026 20:27:28 GMT
WORKDIR /home/ghost
# Tue, 08 Dec 2026 20:27:28 GMT
VOLUME [/home/ghost/content]
# Tue, 08 Dec 2026 20:27:28 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 20:27:28 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 20:27:28 GMT
EXPOSE map[2368/tcp:{}]
# Tue, 08 Dec 2026 20:27:28 GMT
CMD ["node" "index.js"]
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:82f41a0d30d4fb2c37d376918dc7f5f1479968e0c4cbb1d83d24fdf37c5c0ec5`  
		Last Modified: Tue, 01 Dec 2026 01:08:27 GMT  
		Size: 63.8 MB (63796373 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed01061633b9e28173e24148976c7e694294b97a3b52888e280fa273ed9706b9`  
		Last Modified: Tue, 01 Dec 2026 01:08:25 GMT  
		Size: 444.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9a8eeadee66af4728ddba5c49b8dd08ed31e404111d4cfc926cc766dc1755d0`  
		Last Modified: Tue, 08 Dec 2026 20:27:49 GMT  
		Size: 853.8 KB (853756 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b0c8cc2fe4ef7325eb659edc1ffb369faaf9694b8d4a14ddca2b69af6afa21c9`  
		Last Modified: Tue, 08 Dec 2026 20:27:49 GMT  
		Size: 935.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3b6f36ddb3a20f4120157e05b3625e521b6973ec9c02761cf3d9925248463222`  
		Last Modified: Tue, 08 Dec 2026 20:27:51 GMT  
		Size: 57.2 MB (57242650 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3431d4e921931a05de60e8def8e2bacbbca12c5ea0ef8cf7355c76331ffef640`  
		Last Modified: Tue, 08 Dec 2026 20:27:49 GMT  
		Size: 378.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd34ed1cce3550b729576bac50565a39eee6d8f41e4e23865a336e6d734d6c36`  
		Last Modified: Tue, 08 Dec 2026 20:27:50 GMT  
		Size: 147.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2510c840bcfe4de7d4298996b57bb64bb0812bd85d34168455bd2950b05ef484`  
		Last Modified: Tue, 08 Dec 2026 20:27:51 GMT  
		Size: 1.8 KB (1830 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6-next-alpine3.24` - unknown; unknown

```console
$ docker pull ghost@sha256:3b7754b37fbd9ddae844a5ea40f1d55f4a218fb6d644aa608ae944c8a18d2ea6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.6 MB (1637254 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b7e45d802138df8b439bfcd257b1cb20068365e8857685dea867726dc11895fa`

```dockerfile
```

-	Layers:
	-	`sha256:3c08ace28bee208635e2fbf8bf04d8e25c2ae822014ad89a3a4caadc7903ef35`  
		Last Modified: Tue, 08 Dec 2026 20:27:50 GMT  
		Size: 1.6 MB (1596903 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9fe56ad304011aca2eb50715fb7810ba5e06149ae250f412cf776829dccdec39`  
		Last Modified: Tue, 08 Dec 2026 20:27:49 GMT  
		Size: 40.4 KB (40351 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:6-next-trixie`

```console
$ docker pull ghost@sha256:335d35172f34f222261b5bef2d01aea7751554d119039c50abfd263e916b639c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ghost:6-next-trixie` - linux; amd64

```console
$ docker pull ghost@sha256:700e0038070b43c9f00c3102c2ded3586b63efce7857110211cf59436cf6abc7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **148.7 MB (148703219 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c8cc445df0af16fdee794c4d59c6c090c1da589357ca9c660ffd7c76e384ae1a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Tue, 01 Dec 2026 00:19:38 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Tue, 01 Dec 2026 00:20:00 GMT
ENV NODE_VERSION=26.14.0
# Tue, 01 Dec 2026 00:20:00 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       s390x) ARCH='s390x' OPENSSL_ARCH='linux*-s390x';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Tue, 01 Dec 2026 00:20:00 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 01 Dec 2026 00:20:00 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 01 Dec 2026 00:20:00 GMT
CMD ["node"]
# Tue, 08 Dec 2026 20:24:47 GMT
ENV GOSU_VERSION=1.19
# Tue, 08 Dec 2026 20:24:47 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-mark manual ca-certificates > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 20:24:47 GMT
RUN set -eux; 	deluser node; 	rm -rf /home/node; 	groupadd --gid 1000 ghost; 	useradd --uid 1000 --gid 1000 --home-dir /home/ghost --no-create-home --shell /bin/bash ghost # buildkit
# Tue, 08 Dec 2026 20:24:47 GMT
ENV GHOST_INSTALL=/home/ghost
# Tue, 08 Dec 2026 20:24:47 GMT
ENV GHOST_CONTENT=/home/ghost/content
# Tue, 08 Dec 2026 20:24:47 GMT
ENV GHOST_VERSION=6.82.0
# Tue, 08 Dec 2026 20:24:47 GMT
ENV GHOST_SOURCE=https://github.com/TryGhost/Ghost/archive/refs/tags/v6.82.0.tar.gz
# Tue, 08 Dec 2026 20:24:47 GMT
ENV GHOST_SOURCE_SHA256=d48fe2608cfcb4d31c4e883e6cae460d586e8d718c559bee067c2657f245b70c
# Tue, 08 Dec 2026 20:24:47 GMT
ENV GHOST_THEME_SOURCE_VERSION=1.7.7
# Tue, 08 Dec 2026 20:24:47 GMT
ENV GHOST_THEME_SOURCE=https://github.com/TryGhost/Source/archive/refs/tags/v1.7.7.tar.gz
# Tue, 08 Dec 2026 20:24:47 GMT
ENV GHOST_THEME_SOURCE_SHA256=cac7a6b0406a73bf62333d53a4955eed88f7ec9713abffd62a974435bd815056
# Tue, 08 Dec 2026 20:25:48 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates wget; 		preBuild="$(find /root /tmp -mindepth 1 | sort)"; 	buildTmp="$(mktemp -d)"; 	mkdir "$buildTmp/home" "$buildTmp/tmp"; 	export HOME="$buildTmp/home" TMPDIR="$buildTmp/tmp" XDG_CACHE_HOME="$buildTmp/cache" XDG_DATA_HOME="$buildTmp/data" npm_config_cache="$buildTmp/npm"; 		npm install --global --prefix "$buildTmp/corepack" corepack@0.37.0; 	export PATH="$buildTmp/corepack/bin:$PATH"; 	corepack enable --install-directory "$buildTmp/corepack/bin"; 		src=/usr/src/ghost; 	mkdir -p "$src"; 	cd "$src"; 	wget -O ghost.tar.gz "$GHOST_SOURCE"; 	echo "$GHOST_SOURCE_SHA256  ghost.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file ghost.tar.gz --strip-components=1; 	rm ghost.tar.gz; 	[ "$(node -p 'require("./ghost/package.json").version')" = "$GHOST_VERSION" ]; 		themeDir='ghost/content/themes/source'; 	mkdir -p "$themeDir"; 	wget -O source.tar.gz "$GHOST_THEME_SOURCE"; 	echo "$GHOST_THEME_SOURCE_SHA256  source.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file source.tar.gz --strip-components=1 --directory "$themeDir"; 	rm source.tar.gz; 	[ "$(node -p 'require(process.argv[1]).version' "./$themeDir/package.json")" = "$GHOST_THEME_SOURCE_VERSION" ]; 		export pnpm_config_enable_global_virtual_store=false CI=true NX_NO_CLOUD=true NX_DAEMON=false NX_TUI=false HUSKY=0; 		pnpm install --frozen-lockfile --no-runtime; 		pnpm --filter-prod 'ghost^...' --recursive run build; 	pnpm --filter ghost run build:tsc; 	pnpm --filter ghost run build:assets; 	GHOST_BUILD_VERSION="$GHOST_VERSION" pnpm nx run @tryghost/admin:build; 	[ -f ghost/core/built/admin/index.html ]; 	[ -d ghost/core/built/embed-renderer ]; 		pnpm --filter ghost --config.inject-workspace-packages=true deploy --prod "$GHOST_INSTALL"; 		cd /; 	rm -rf "$src" "$buildTmp"; 		cd "$GHOST_INSTALL"; 	node scripts/prune.mts "$GHOST_INSTALL" --profile=image; 		ln -s config.production.json config.development.json; 		mv content content.orig; 	mkdir content; 	[ -f content.orig/themes/source/package.json ]; 		chown -R ghost:ghost "$GHOST_INSTALL"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		unset HOME TMPDIR; 	newTmp="$(find /tmp -mindepth 1 -maxdepth 1 | grep -vxF "$preBuild" || :)"; 	[ -z "$newTmp" ] || rm -rf $newTmp; 	leftovers="$(find /root /tmp -mindepth 1 | grep -vxF "$preBuild" || :)"; 	if [ -n "$leftovers" ]; then echo >&2 "error: the build left files behind:"; echo >&2 "$leftovers"; exit 1; fi; 		node --version; 	gosu ghost node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Tue, 08 Dec 2026 20:25:48 GMT
ENV NODE_ENV=production
# Tue, 08 Dec 2026 20:25:48 GMT
COPY --chown=ghost:ghost config.production.json /home/ghost/ # buildkit
# Tue, 08 Dec 2026 20:25:49 GMT
RUN set -eux; 	chmod 1777 "$GHOST_CONTENT"; 	cd "$GHOST_INSTALL"; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_VERSION" ]; 	node -e 'JSON.parse(require("fs").readFileSync("config.production.json"))'; 	[ "$(readlink -f config.development.json)" = "$GHOST_INSTALL/config.production.json" ] # buildkit
# Tue, 08 Dec 2026 20:25:49 GMT
WORKDIR /home/ghost
# Tue, 08 Dec 2026 20:25:49 GMT
VOLUME [/home/ghost/content]
# Tue, 08 Dec 2026 20:25:49 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 20:25:49 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 20:25:49 GMT
EXPOSE map[2368/tcp:{}]
# Tue, 08 Dec 2026 20:25:49 GMT
CMD ["node" "index.js"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2cb86a4eb5284ec72da809ad977e4d13686f0966363c99464bf9139cc327d11b`  
		Last Modified: Tue, 01 Dec 2026 00:20:15 GMT  
		Size: 3.3 KB (3305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79c0f528fa703486624b632f3e0029a5cc32ac4af417a77eda368d42b9284577`  
		Last Modified: Tue, 01 Dec 2026 00:20:17 GMT  
		Size: 56.9 MB (56918157 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a09c8d128be6c84ebc2b6c36ff70b00dea548a447cf039f9b777a805444dd2a1`  
		Last Modified: Tue, 01 Dec 2026 00:20:15 GMT  
		Size: 447.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9a71eb21e97c1c5929c3063f3fd54c24bcbb0d34d349ae42cd904ee8aa216847`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 5.1 MB (5051845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fcd9c641bea7e1381cf5fdeda74d98f0961661bd94a71e1dba8805e19b2b8b1e`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 1.2 KB (1242 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ff539f1d52a16fe54cd7630f81a7e17d4351f201ad1c36f242213ef63d98cc9`  
		Last Modified: Tue, 08 Dec 2026 20:26:11 GMT  
		Size: 56.9 MB (56883654 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a255b44bc1d9242950fda9b4d1e770324614fe75b0480d6beb0d7cfb86ece09`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 379.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:810382727b913c8b1cb1503bc69d17042cdbb830adf0589807d7328507e45cdd`  
		Last Modified: Tue, 08 Dec 2026 20:26:10 GMT  
		Size: 147.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:17aa05fbec53c9baa2e91f80d274d7dd0377f2e0c5b3e08621194080cd5e8ae4`  
		Last Modified: Tue, 08 Dec 2026 20:26:11 GMT  
		Size: 1.8 KB (1829 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6-next-trixie` - unknown; unknown

```console
$ docker pull ghost@sha256:c3a2020bc125723dda325c316cde983ca02a7069d4c563535395b1ca8c0646db
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3664128 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7d4e1567ee12aef6718eb894c2bea837cd83e86c72af0428259bd07713f332df`

```dockerfile
```

-	Layers:
	-	`sha256:06099b9ba7131e17f5836ebd7b5733a042f43fa1fbfee5078f9f68c75055fe3d`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 3.6 MB (3620127 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:89dc135f7cf2f94265051279604b8667f7b880f3ce7d73433564d847e693d45e`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 44.0 KB (44001 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:6-next-trixie` - linux; arm64 variant v8

```console
$ docker pull ghost@sha256:a32796e774f0cb6d4cc3a65c7fa79241f289f36cbf7dfaf1a40de6d2a72f449b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **149.2 MB (149155015 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8e5eba44cadcf1d51c2f8c06cc670b62950554559d2bf74dd183778997ef016a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Tue, 01 Dec 2026 00:19:19 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Tue, 01 Dec 2026 00:19:43 GMT
ENV NODE_VERSION=26.14.0
# Tue, 01 Dec 2026 00:19:43 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       s390x) ARCH='s390x' OPENSSL_ARCH='linux*-s390x';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Tue, 01 Dec 2026 00:19:43 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 01 Dec 2026 00:19:43 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 01 Dec 2026 00:19:43 GMT
CMD ["node"]
# Tue, 08 Dec 2026 20:26:36 GMT
ENV GOSU_VERSION=1.19
# Tue, 08 Dec 2026 20:26:36 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-mark manual ca-certificates > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 20:26:37 GMT
RUN set -eux; 	deluser node; 	rm -rf /home/node; 	groupadd --gid 1000 ghost; 	useradd --uid 1000 --gid 1000 --home-dir /home/ghost --no-create-home --shell /bin/bash ghost # buildkit
# Tue, 08 Dec 2026 20:26:37 GMT
ENV GHOST_INSTALL=/home/ghost
# Tue, 08 Dec 2026 20:26:37 GMT
ENV GHOST_CONTENT=/home/ghost/content
# Tue, 08 Dec 2026 20:26:37 GMT
ENV GHOST_VERSION=6.82.0
# Tue, 08 Dec 2026 20:26:37 GMT
ENV GHOST_SOURCE=https://github.com/TryGhost/Ghost/archive/refs/tags/v6.82.0.tar.gz
# Tue, 08 Dec 2026 20:26:37 GMT
ENV GHOST_SOURCE_SHA256=d48fe2608cfcb4d31c4e883e6cae460d586e8d718c559bee067c2657f245b70c
# Tue, 08 Dec 2026 20:26:37 GMT
ENV GHOST_THEME_SOURCE_VERSION=1.7.7
# Tue, 08 Dec 2026 20:26:37 GMT
ENV GHOST_THEME_SOURCE=https://github.com/TryGhost/Source/archive/refs/tags/v1.7.7.tar.gz
# Tue, 08 Dec 2026 20:26:37 GMT
ENV GHOST_THEME_SOURCE_SHA256=cac7a6b0406a73bf62333d53a4955eed88f7ec9713abffd62a974435bd815056
# Tue, 08 Dec 2026 20:27:40 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates wget; 		preBuild="$(find /root /tmp -mindepth 1 | sort)"; 	buildTmp="$(mktemp -d)"; 	mkdir "$buildTmp/home" "$buildTmp/tmp"; 	export HOME="$buildTmp/home" TMPDIR="$buildTmp/tmp" XDG_CACHE_HOME="$buildTmp/cache" XDG_DATA_HOME="$buildTmp/data" npm_config_cache="$buildTmp/npm"; 		npm install --global --prefix "$buildTmp/corepack" corepack@0.37.0; 	export PATH="$buildTmp/corepack/bin:$PATH"; 	corepack enable --install-directory "$buildTmp/corepack/bin"; 		src=/usr/src/ghost; 	mkdir -p "$src"; 	cd "$src"; 	wget -O ghost.tar.gz "$GHOST_SOURCE"; 	echo "$GHOST_SOURCE_SHA256  ghost.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file ghost.tar.gz --strip-components=1; 	rm ghost.tar.gz; 	[ "$(node -p 'require("./ghost/package.json").version')" = "$GHOST_VERSION" ]; 		themeDir='ghost/content/themes/source'; 	mkdir -p "$themeDir"; 	wget -O source.tar.gz "$GHOST_THEME_SOURCE"; 	echo "$GHOST_THEME_SOURCE_SHA256  source.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file source.tar.gz --strip-components=1 --directory "$themeDir"; 	rm source.tar.gz; 	[ "$(node -p 'require(process.argv[1]).version' "./$themeDir/package.json")" = "$GHOST_THEME_SOURCE_VERSION" ]; 		export pnpm_config_enable_global_virtual_store=false CI=true NX_NO_CLOUD=true NX_DAEMON=false NX_TUI=false HUSKY=0; 		pnpm install --frozen-lockfile --no-runtime; 		pnpm --filter-prod 'ghost^...' --recursive run build; 	pnpm --filter ghost run build:tsc; 	pnpm --filter ghost run build:assets; 	GHOST_BUILD_VERSION="$GHOST_VERSION" pnpm nx run @tryghost/admin:build; 	[ -f ghost/core/built/admin/index.html ]; 	[ -d ghost/core/built/embed-renderer ]; 		pnpm --filter ghost --config.inject-workspace-packages=true deploy --prod "$GHOST_INSTALL"; 		cd /; 	rm -rf "$src" "$buildTmp"; 		cd "$GHOST_INSTALL"; 	node scripts/prune.mts "$GHOST_INSTALL" --profile=image; 		ln -s config.production.json config.development.json; 		mv content content.orig; 	mkdir content; 	[ -f content.orig/themes/source/package.json ]; 		chown -R ghost:ghost "$GHOST_INSTALL"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		unset HOME TMPDIR; 	newTmp="$(find /tmp -mindepth 1 -maxdepth 1 | grep -vxF "$preBuild" || :)"; 	[ -z "$newTmp" ] || rm -rf $newTmp; 	leftovers="$(find /root /tmp -mindepth 1 | grep -vxF "$preBuild" || :)"; 	if [ -n "$leftovers" ]; then echo >&2 "error: the build left files behind:"; echo >&2 "$leftovers"; exit 1; fi; 		node --version; 	gosu ghost node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Tue, 08 Dec 2026 20:27:40 GMT
ENV NODE_ENV=production
# Tue, 08 Dec 2026 20:27:40 GMT
COPY --chown=ghost:ghost config.production.json /home/ghost/ # buildkit
# Tue, 08 Dec 2026 20:27:40 GMT
RUN set -eux; 	chmod 1777 "$GHOST_CONTENT"; 	cd "$GHOST_INSTALL"; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_VERSION" ]; 	node -e 'JSON.parse(require("fs").readFileSync("config.production.json"))'; 	[ "$(readlink -f config.development.json)" = "$GHOST_INSTALL/config.production.json" ] # buildkit
# Tue, 08 Dec 2026 20:27:40 GMT
WORKDIR /home/ghost
# Tue, 08 Dec 2026 20:27:40 GMT
VOLUME [/home/ghost/content]
# Tue, 08 Dec 2026 20:27:40 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 20:27:40 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 20:27:40 GMT
EXPOSE map[2368/tcp:{}]
# Tue, 08 Dec 2026 20:27:40 GMT
CMD ["node" "index.js"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:05f189f030f5abacf831d8639b56e84bbdcf20fb84bae5ed0445659f03c7f90e`  
		Last Modified: Tue, 01 Dec 2026 00:20:00 GMT  
		Size: 3.3 KB (3308 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79acb826898ffaeb4849920518c87d9b727c4483db40d3751741fb815d8e6d36`  
		Last Modified: Tue, 01 Dec 2026 00:20:02 GMT  
		Size: 56.5 MB (56451698 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4ab6a07618aa405e652bfd11b9ac70f2977fdec60132c4e1124f1a774399ae33`  
		Last Modified: Tue, 01 Dec 2026 00:20:00 GMT  
		Size: 448.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3ab5e033191ec3b025ae6e87d38c40891c9f484414540225f773a3b42dc6626f`  
		Last Modified: Tue, 08 Dec 2026 20:28:03 GMT  
		Size: 5.3 MB (5347213 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:854cde0e57db4944fbfd3757d49548d132ef015c2cc24eff48bcbdedd9c3f0a8`  
		Last Modified: Tue, 08 Dec 2026 20:28:03 GMT  
		Size: 1.3 KB (1253 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8ac8123a5891a9fe6ca3c962efeeaa5a5ca9a2aa3c6bfcfa991423a6959689d`  
		Last Modified: Tue, 08 Dec 2026 20:28:05 GMT  
		Size: 57.2 MB (57150675 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:412ab927d9387c62919528573ad836aa590a4fc0b99b8577b5ac9dde77d3a176`  
		Last Modified: Tue, 08 Dec 2026 20:28:03 GMT  
		Size: 378.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9c236ceae8b1b3b45fb599a7b80397e1797bdf4908db65c063abe5ed29579ee`  
		Last Modified: Tue, 08 Dec 2026 20:28:04 GMT  
		Size: 146.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1b12a141a6615880ffcfbd246822450b1e6e58cfde93cf29962b3a25f0d59cb1`  
		Last Modified: Tue, 08 Dec 2026 20:28:04 GMT  
		Size: 1.8 KB (1830 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6-next-trixie` - unknown; unknown

```console
$ docker pull ghost@sha256:8644705ffdf51223b19e8db540864fc6a101b0f1c0dee24dccba15ff0d7a7257
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3664652 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c0117c07432c05ae0216f7a903215a66b2604e179a2f3998037f330654de6efb`

```dockerfile
```

-	Layers:
	-	`sha256:b4913fcf81a54b27d181cd30df7f473da939a53ee2b83f3051303a2d406ea10d`  
		Last Modified: Tue, 08 Dec 2026 20:28:03 GMT  
		Size: 3.6 MB (3620456 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9b9ff70b230e67fbc850d0f59e28ac415af6c71a78ad5dd675113aa7ef60adec`  
		Last Modified: Tue, 08 Dec 2026 20:28:03 GMT  
		Size: 44.2 KB (44196 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:6.82`

```console
$ docker pull ghost@sha256:c4f0b76ce67a6c27fd603215f971cdedb4c605e5448deb1dd6337f34a3abcce1
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ghost:6.82` - linux; amd64

```console
$ docker pull ghost@sha256:b7bb2e3240aaf417dac18b7e58d2c20abdfe96b0a69fc1b8ea6159ed2d696d23
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **219.8 MB (219791271 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:30ba547e556e31fef0f216b4e8c7ed09e6a7b5aa1d8e876ff720438c0f91640a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:42:46 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Tue, 24 Nov 2026 04:43:06 GMT
ENV NODE_VERSION=22.23.5
# Tue, 24 Nov 2026 04:43:06 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       armhf) ARCH='armv7l' OPENSSL_ARCH='linux-armv4';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Tue, 24 Nov 2026 04:43:06 GMT
ENV YARN_VERSION=1.22.22
# Tue, 24 Nov 2026 04:43:18 GMT
RUN set -ex   && savedAptMark="$(apt-mark showmanual)"   && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr --no-install-recommends   && rm -rf /var/lib/apt/lists/*   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apt-mark auto '.*' > /dev/null   && { [ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; }   && find /usr/local -type f -executable -exec ldd '{}' ';'     | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'     | sort -u     | xargs -r dpkg-query --search     | cut -d: -f1     | sort -u     | xargs -r apt-mark manual   && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false   && yarn --version   && rm -rf /tmp/* # buildkit
# Tue, 24 Nov 2026 04:43:18 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 24 Nov 2026 04:43:18 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 24 Nov 2026 04:43:18 GMT
CMD ["node"]
# Tue, 08 Dec 2026 20:23:28 GMT
ENV GOSU_VERSION=1.19
# Tue, 08 Dec 2026 20:23:28 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 20:23:28 GMT
ENV NODE_ENV=production
# Tue, 08 Dec 2026 20:23:28 GMT
ENV GHOST_CLI_VERSION=1.35.0
# Tue, 08 Dec 2026 20:23:28 GMT
ENV GHOST_CLI_SHA=afc4ce08a018be8bbf8592c86af1cafc94a40cee
# Tue, 08 Dec 2026 20:23:28 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Tue, 08 Dec 2026 20:23:40 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Tue, 08 Dec 2026 20:23:40 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Tue, 08 Dec 2026 20:23:40 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Tue, 08 Dec 2026 20:23:40 GMT
ENV GHOST_VERSION=6.82.0
# Tue, 08 Dec 2026 20:24:10 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends g++ make python3; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Tue, 08 Dec 2026 20:24:11 GMT
WORKDIR /var/lib/ghost
# Tue, 08 Dec 2026 20:24:11 GMT
VOLUME [/var/lib/ghost/content]
# Tue, 08 Dec 2026 20:24:11 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 20:24:11 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 20:24:11 GMT
EXPOSE map[2368/tcp:{}]
# Tue, 08 Dec 2026 20:24:11 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a91b0b7a87666b52e2c664aeb242d0c929b898fe8c4bc5ee8493095c175dd00a`  
		Last Modified: Tue, 24 Nov 2026 04:43:33 GMT  
		Size: 3.3 KB (3305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39c6e77e2b8aaac8c41e361d47146661fa582ed40100519f225c9ad04fe27c79`  
		Last Modified: Tue, 24 Nov 2026 04:43:34 GMT  
		Size: 49.9 MB (49903742 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f1ba352bd2d94c2e4431afde1b4b13e4769ae9d655d8008a076f5098a62a08e1`  
		Last Modified: Tue, 24 Nov 2026 04:43:33 GMT  
		Size: 1.7 MB (1713023 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ab344e3c84533fcae757b7e9524cd91782fb54b556b1c646fbed525c778fb21`  
		Last Modified: Tue, 24 Nov 2026 04:43:33 GMT  
		Size: 445.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d77cf3771082d1698a6a0aa8f172e14392bf368e370e1e9b1f15217cdee4702f`  
		Last Modified: Tue, 08 Dec 2026 20:24:44 GMT  
		Size: 1.2 MB (1247970 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48a57de6235e4aee33320abdea9316518c7682bdd78a01d475d7b81486baf25f`  
		Last Modified: Tue, 08 Dec 2026 20:24:44 GMT  
		Size: 10.7 MB (10659966 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4da4c5ac3f27d62096787b42be09d72777d9ecd53f3a78b207317b42689fe132`  
		Last Modified: Tue, 08 Dec 2026 20:24:47 GMT  
		Size: 128.0 MB (128014286 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:530734955606488dcf0af6264c6aaff160a4e43b96be41689a9641a297718b87`  
		Last Modified: Tue, 08 Dec 2026 20:24:44 GMT  
		Size: 542.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6.82` - unknown; unknown

```console
$ docker pull ghost@sha256:1c0db8b9449e2b3f8f48dbd0c75c4b0fd50ada6f4eb48eadc87792cda4a3e724
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4335255 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eaa604b7a3159ce8b325d8e903691d7e2f2d635e81b6c22ea4cb3f5f1bdbf788`

```dockerfile
```

-	Layers:
	-	`sha256:f0046295c2b9502f13c0861ab65866ac08418a61e04af129198e06ffe541a0a4`  
		Last Modified: Tue, 08 Dec 2026 20:24:44 GMT  
		Size: 4.3 MB (4300567 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8110ccaff80d07422475a4f2f8e23bcc3758da9f11c98bb6d12b80a44271d8f4`  
		Last Modified: Tue, 08 Dec 2026 20:24:44 GMT  
		Size: 34.7 KB (34688 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:6.82` - linux; arm variant v7

```console
$ docker pull ghost@sha256:bcb81d805b15d1478b832488df0b9504af8546f73f65a07112a672da4b9ce0d2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **217.7 MB (217719626 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1781dd4b9a101c3ed3647d16ec265f975f489c94b582d6b2d8b2724b91e0c1e1`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 05:18:58 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Tue, 24 Nov 2026 05:19:20 GMT
ENV NODE_VERSION=22.23.5
# Tue, 24 Nov 2026 05:19:20 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       armhf) ARCH='armv7l' OPENSSL_ARCH='linux-armv4';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Tue, 24 Nov 2026 05:19:20 GMT
ENV YARN_VERSION=1.22.22
# Tue, 24 Nov 2026 05:19:34 GMT
RUN set -ex   && savedAptMark="$(apt-mark showmanual)"   && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr --no-install-recommends   && rm -rf /var/lib/apt/lists/*   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apt-mark auto '.*' > /dev/null   && { [ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; }   && find /usr/local -type f -executable -exec ldd '{}' ';'     | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'     | sort -u     | xargs -r dpkg-query --search     | cut -d: -f1     | sort -u     | xargs -r apt-mark manual   && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false   && yarn --version   && rm -rf /tmp/* # buildkit
# Tue, 24 Nov 2026 05:19:34 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 24 Nov 2026 05:19:34 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 24 Nov 2026 05:19:34 GMT
CMD ["node"]
# Tue, 08 Dec 2026 20:23:21 GMT
ENV GOSU_VERSION=1.19
# Tue, 08 Dec 2026 20:23:21 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 20:23:21 GMT
ENV NODE_ENV=production
# Tue, 08 Dec 2026 20:23:21 GMT
ENV GHOST_CLI_VERSION=1.35.0
# Tue, 08 Dec 2026 20:23:21 GMT
ENV GHOST_CLI_SHA=afc4ce08a018be8bbf8592c86af1cafc94a40cee
# Tue, 08 Dec 2026 20:23:21 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Tue, 08 Dec 2026 20:23:40 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Tue, 08 Dec 2026 20:23:40 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Tue, 08 Dec 2026 20:23:40 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Tue, 08 Dec 2026 20:23:40 GMT
ENV GHOST_VERSION=6.82.0
# Tue, 08 Dec 2026 20:24:23 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends g++ make python3; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Tue, 08 Dec 2026 20:24:23 GMT
WORKDIR /var/lib/ghost
# Tue, 08 Dec 2026 20:24:23 GMT
VOLUME [/var/lib/ghost/content]
# Tue, 08 Dec 2026 20:24:23 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 20:24:23 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 20:24:23 GMT
EXPOSE map[2368/tcp:{}]
# Tue, 08 Dec 2026 20:24:23 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:dbe4636f037e07987ed4c9269c75a4aa8678e0b031a1905bc2239bdd57cdf136`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 24.0 MB (23961330 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:33c45e435b05eb96cb4f3b76e6c9cf972efd06801e430db19557c988e6187cad`  
		Last Modified: Tue, 24 Nov 2026 05:19:47 GMT  
		Size: 3.3 KB (3307 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2694c8756acc2c87bbe88a85b7841c94803903314706ebdbb2b6da44ddad8853`  
		Last Modified: Tue, 24 Nov 2026 05:19:49 GMT  
		Size: 44.6 MB (44598478 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:95d11a0a8ed4de877349467f3599b98584772f5eb7ae856f38850d1d8852a9dd`  
		Last Modified: Tue, 24 Nov 2026 05:19:47 GMT  
		Size: 1.7 MB (1713188 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ab0fd6d432b8ead439ea7f99f89bbbfbf8e4e6c9f15eeb44f1f9270e6b99fac`  
		Last Modified: Tue, 24 Nov 2026 05:19:48 GMT  
		Size: 446.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7807291b59917b10d35c5b5af7e5aac881d5205a9f5e7ae967d467f2d6fce286`  
		Last Modified: Tue, 08 Dec 2026 20:25:03 GMT  
		Size: 1.2 MB (1214831 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:92c760d820e2fd3ad686065e46e557542a3e47e794facc60f83bfd7c00a9ad91`  
		Last Modified: Tue, 08 Dec 2026 20:25:04 GMT  
		Size: 17.6 MB (17592668 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4c9da0f433d26233b69d601bfac61628f5d74d2c3fa8e3206b1dce62c42ef924`  
		Last Modified: Tue, 08 Dec 2026 20:25:06 GMT  
		Size: 128.6 MB (128634805 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f9e8dad9e23f05ddb4f0753dcc9975496d21e493f2c1861976cb828bde4e837e`  
		Last Modified: Tue, 08 Dec 2026 20:25:03 GMT  
		Size: 541.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6.82` - unknown; unknown

```console
$ docker pull ghost@sha256:aa2345d0f83f0a14832aaea9e708bb00468d3a42741493967ac37e2c989f6fba
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.4 MB (4371725 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7587725bfb9d1e58982205248277140acd1b2face6e1ee7bcf504a010acb83ab`

```dockerfile
```

-	Layers:
	-	`sha256:72da2b51d4cd8b7aa3a8236904333a0e2f8fa149c4a0a701fdef96d7520a4bfe`  
		Last Modified: Tue, 08 Dec 2026 20:25:03 GMT  
		Size: 4.3 MB (4336899 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e64e6c64512d8afdea86a8201b7db75d74b3cb7bc9157058577987a7ffc58f9c`  
		Last Modified: Tue, 08 Dec 2026 20:25:03 GMT  
		Size: 34.8 KB (34826 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:6.82` - linux; arm64 variant v8

```console
$ docker pull ghost@sha256:f9605f8efaa7c04111df29e8894e9c8fa8f02b0743af7cf0008639d83bc9e47f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **220.1 MB (220055819 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9b9f3d65f4d39d39d9a326611e99701476f0faf02b2e4fa21954fa5454d4379d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:46:55 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Tue, 24 Nov 2026 04:47:15 GMT
ENV NODE_VERSION=22.23.5
# Tue, 24 Nov 2026 04:47:15 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       armhf) ARCH='armv7l' OPENSSL_ARCH='linux-armv4';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Tue, 24 Nov 2026 04:47:15 GMT
ENV YARN_VERSION=1.22.22
# Tue, 24 Nov 2026 04:47:28 GMT
RUN set -ex   && savedAptMark="$(apt-mark showmanual)"   && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr --no-install-recommends   && rm -rf /var/lib/apt/lists/*   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apt-mark auto '.*' > /dev/null   && { [ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; }   && find /usr/local -type f -executable -exec ldd '{}' ';'     | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'     | sort -u     | xargs -r dpkg-query --search     | cut -d: -f1     | sort -u     | xargs -r apt-mark manual   && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false   && yarn --version   && rm -rf /tmp/* # buildkit
# Tue, 24 Nov 2026 04:47:28 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 24 Nov 2026 04:47:28 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 24 Nov 2026 04:47:28 GMT
CMD ["node"]
# Tue, 08 Dec 2026 20:23:21 GMT
ENV GOSU_VERSION=1.19
# Tue, 08 Dec 2026 20:23:21 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 20:23:21 GMT
ENV NODE_ENV=production
# Tue, 08 Dec 2026 20:23:21 GMT
ENV GHOST_CLI_VERSION=1.35.0
# Tue, 08 Dec 2026 20:23:21 GMT
ENV GHOST_CLI_SHA=afc4ce08a018be8bbf8592c86af1cafc94a40cee
# Tue, 08 Dec 2026 20:23:21 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Tue, 08 Dec 2026 20:23:35 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Tue, 08 Dec 2026 20:23:35 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Tue, 08 Dec 2026 20:23:35 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Tue, 08 Dec 2026 20:23:35 GMT
ENV GHOST_VERSION=6.82.0
# Tue, 08 Dec 2026 20:24:04 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends g++ make python3; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Tue, 08 Dec 2026 20:24:05 GMT
WORKDIR /var/lib/ghost
# Tue, 08 Dec 2026 20:24:05 GMT
VOLUME [/var/lib/ghost/content]
# Tue, 08 Dec 2026 20:24:05 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 20:24:05 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 20:24:05 GMT
EXPOSE map[2368/tcp:{}]
# Tue, 08 Dec 2026 20:24:05 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:7f1aa0b5c351d0542b2066749ed47608e5873bcdd1fd14f4df6f0a05cac02f8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:09 GMT  
		Size: 28.1 MB (28144305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ffa9850d80ac251f798759e70d13f5b23247104cdbc29529ac33da67803dc709`  
		Last Modified: Tue, 24 Nov 2026 04:47:43 GMT  
		Size: 3.3 KB (3303 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8bb20b278fc7393990169b04560e84cec5828651fc1a4a2d22be8db47adac174`  
		Last Modified: Tue, 24 Nov 2026 04:47:45 GMT  
		Size: 50.0 MB (50044390 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:554452bf9594dae031b6e20e06e2df5ca7da3a17616a5ffb88c74d50d7acffa8`  
		Last Modified: Tue, 24 Nov 2026 04:47:44 GMT  
		Size: 1.7 MB (1713007 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9fe1c356e323ea430bdf1f8946cf3a3bb4ce90445f22aefeb16b63f931d0f007`  
		Last Modified: Tue, 24 Nov 2026 04:47:44 GMT  
		Size: 446.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:76e0a76a74c2f5f08ab71dcd75c70f6c745da06f407671dea9413824e62b4869`  
		Last Modified: Tue, 08 Dec 2026 20:24:46 GMT  
		Size: 1.2 MB (1201957 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eb14063b8a4518241f03743b12a081e15d43239729086f241114c99e43071a11`  
		Last Modified: Tue, 08 Dec 2026 20:24:47 GMT  
		Size: 10.7 MB (10661459 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2ca3930163adfe9bf2503c2a39bf32d1a5acea599287b4b334ecc46ae9564b1d`  
		Last Modified: Tue, 08 Dec 2026 20:24:49 GMT  
		Size: 128.3 MB (128286380 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ee9aa77f3548aed05eeab455a44a2e176e23c0e572f91e4ec009693a61d693c`  
		Last Modified: Tue, 08 Dec 2026 20:24:46 GMT  
		Size: 540.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6.82` - unknown; unknown

```console
$ docker pull ghost@sha256:e4cfc6bf91e2c7592dae780221e7cf2cccbeacbf320c0dc134358dd812c85561
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4335766 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3845f257dcaf4dd108c814b3802dab554677d9f03e0c5cdf5640cbed6c148b42`

```dockerfile
```

-	Layers:
	-	`sha256:6116af5170a2071e79d8aa461f71f31629a99a04d4a327161ad60127c10ede7a`  
		Last Modified: Tue, 08 Dec 2026 20:24:46 GMT  
		Size: 4.3 MB (4300896 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4667fb7da3f24da856187feaec928e665c4a09621d73184613a64de11f09cab3`  
		Last Modified: Tue, 08 Dec 2026 20:24:46 GMT  
		Size: 34.9 KB (34870 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:6.82-alpine`

```console
$ docker pull ghost@sha256:ac451ed6e53063fdffe119d7b5e85cfedfa65ee11ec4cc9ad7b2741ff52d3dc1
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ghost:6.82-alpine` - linux; amd64

```console
$ docker pull ghost@sha256:456b944fd29e0e038fc8a5dd455a2fa9dee31b20f694cc1de5af0fd64121cf2b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **194.9 MB (194922442 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7de4e5088f651c5d7ab4ea08eb10f0ef40cdbdaff3f39d3e6e9f129e1752345f`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Wed, 11 Nov 2026 18:43:13 GMT
ENV NODE_VERSION=22.23.5
# Wed, 11 Nov 2026 18:43:13 GMT
RUN addgroup -g 1000 node     && adduser -u 1000 -G node -s /bin/sh -D node     && apk add --no-cache         libatomic         libstdc++     && apk add --no-cache --virtual .build-deps         gnupg         curl     && ARCH= OPENSSL_ARCH='linux*' && alpineArch="$(apk --print-arch)"       && case "${alpineArch##*-}" in         x86_64) ARCH='x64' OPENSSL_ARCH=linux-x86_64;;         aarch64) OPENSSL_ARCH=linux-aarch64;;         arm*) OPENSSL_ARCH=linux-armv4;;         s390x) OPENSSL_ARCH=linux-s390x;;         *) echo "unsupported architecture"; exit 1 ;;       esac     && export GNUPGHOME="$(mktemp -d)"     && set -ex     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do         { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||         { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done   && if [ "$ARCH" = "x64" ]; then     curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && ln -s /usr/local/bin/node /usr/local/bin/nodejs;   else     echo "Building from source"     && apk add --no-cache --virtual .build-deps-full         binutils-gold         g++         gcc         libgcc         linux-headers         make         python3         py-setuptools     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xf "node-v$NODE_VERSION.tar.xz"     && cd "node-v$NODE_VERSION"     && ./configure     && make -j$(getconf _NPROCESSORS_ONLN) V=     && make install     && apk del .build-deps-full     && cd ..     && rm -Rf "node-v$NODE_VERSION"     && rm "node-v$NODE_VERSION.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt;   fi   && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;   && apk del .build-deps   && node --version   && npm --version   && rm -rf /tmp/* # buildkit
# Wed, 11 Nov 2026 18:43:13 GMT
ENV YARN_VERSION=1.22.22
# Wed, 11 Nov 2026 18:43:17 GMT
RUN apk add --no-cache --virtual .build-deps-yarn curl gnupg tar   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apk del .build-deps-yarn   && yarn --version   && rm -rf /tmp/* # buildkit
# Wed, 11 Nov 2026 18:43:17 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 11 Nov 2026 18:43:17 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 11 Nov 2026 18:43:17 GMT
CMD ["node"]
# Tue, 08 Dec 2026 20:24:32 GMT
RUN apk add --no-cache 		bash # buildkit
# Tue, 08 Dec 2026 20:24:35 GMT
ENV GOSU_VERSION=1.19
# Tue, 08 Dec 2026 20:24:35 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 20:24:35 GMT
ENV NODE_ENV=production
# Tue, 08 Dec 2026 20:24:35 GMT
ENV GHOST_CLI_VERSION=1.35.0
# Tue, 08 Dec 2026 20:24:35 GMT
ENV GHOST_CLI_SHA=afc4ce08a018be8bbf8592c86af1cafc94a40cee
# Tue, 08 Dec 2026 20:24:35 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Tue, 08 Dec 2026 20:24:39 GMT
RUN set -eux; 		apk add --no-cache --virtual .ghost-cli-deps git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apk del --no-network .ghost-cli-deps; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Tue, 08 Dec 2026 20:24:39 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Tue, 08 Dec 2026 20:24:39 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Tue, 08 Dec 2026 20:24:39 GMT
ENV GHOST_VERSION=6.82.0
# Tue, 08 Dec 2026 20:24:53 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		apk add --no-cache --virtual .build-deps-ghost g++ linux-headers make python3 py3-setuptools; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apk del --no-network .build-deps-ghost; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Tue, 08 Dec 2026 20:24:53 GMT
WORKDIR /var/lib/ghost
# Tue, 08 Dec 2026 20:24:53 GMT
VOLUME [/var/lib/ghost/content]
# Tue, 08 Dec 2026 20:24:54 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 20:24:54 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 20:24:54 GMT
EXPOSE map[2368/tcp:{}]
# Tue, 08 Dec 2026 20:24:54 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:87aaee1f6667374a3b8e33a252954e01b1fac9749bb0c570022533b9120d13a1`  
		Last Modified: Wed, 11 Nov 2026 18:43:31 GMT  
		Size: 56.2 MB (56249638 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e868d1035e5072f0e369d44b840e8532b9500f7cc74aa8c908ccd2e1b9898eb3`  
		Last Modified: Wed, 11 Nov 2026 18:43:30 GMT  
		Size: 1.3 MB (1262428 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:177fffbd7f516ce769745a38154a76ab1cc31d9f87f1c4ea5e448f6548fea4c4`  
		Last Modified: Wed, 11 Nov 2026 18:43:30 GMT  
		Size: 443.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7b301c32ed7313a7f8cfdfe4a9f8342f3f5820df2949b79425fe946b04b5e96c`  
		Last Modified: Tue, 08 Dec 2026 20:25:28 GMT  
		Size: 823.5 KB (823453 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:21cb3b6135196b15a14af92972850b40c5981e23fa17fca62ca413ab2e056f5a`  
		Last Modified: Tue, 08 Dec 2026 20:25:28 GMT  
		Size: 904.1 KB (904121 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f42bda73a71aec9dc59a4b957dbb328085032b7e930bca37bb1874ebee78ef1`  
		Last Modified: Tue, 08 Dec 2026 20:25:28 GMT  
		Size: 10.2 MB (10201128 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:666ee9b0bff8e32bc964127158c534cf311e60c407954cf41d4ea54a8d55ccb6`  
		Last Modified: Tue, 08 Dec 2026 20:25:31 GMT  
		Size: 121.6 MB (121626983 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:978fd424cfcc4d8d469ce6e5629b08bdbac584d58d4fa1a1be5f5aa905292bee`  
		Last Modified: Tue, 08 Dec 2026 20:25:29 GMT  
		Size: 543.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6.82-alpine` - unknown; unknown

```console
$ docker pull ghost@sha256:66dc7baefb220ef74b2c4daf035f6d548cf09e1407f9257f48504a62ec72589b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2124342 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:941cb60bc888bc60f750ca319a547524810029f77ae0dc0f68d47b96269492ca`

```dockerfile
```

-	Layers:
	-	`sha256:c06bf8862687ac0cd3c3f498258fc3d2822c2e425796d1816e1b774f2a28e6b9`  
		Last Modified: Tue, 08 Dec 2026 20:25:28 GMT  
		Size: 2.1 MB (2090429 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:df7154073e3f0343acb8f3a61a0be75cb8d4b4db19efff3184b6417c8677ecb7`  
		Last Modified: Tue, 08 Dec 2026 20:25:28 GMT  
		Size: 33.9 KB (33913 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:6.82-alpine` - linux; arm64 variant v8

```console
$ docker pull ghost@sha256:57bdbff503ee595ec1efeca743028a6877fa3d02ffd6965428f990ffd0672d75
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **195.2 MB (195152238 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:69f5de487720bd7b24f5caceb51ee812a4e65e2214b105c9fde61d189df09742`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Thu, 12 Nov 2026 00:28:57 GMT
ENV NODE_VERSION=22.23.5
# Thu, 12 Nov 2026 00:28:57 GMT
RUN addgroup -g 1000 node     && adduser -u 1000 -G node -s /bin/sh -D node     && apk add --no-cache         libatomic         libstdc++     && apk add --no-cache --virtual .build-deps         gnupg         curl     && ARCH= OPENSSL_ARCH='linux*' && alpineArch="$(apk --print-arch)"       && case "${alpineArch##*-}" in         x86_64) ARCH='x64' OPENSSL_ARCH=linux-x86_64;;         aarch64) OPENSSL_ARCH=linux-aarch64;;         arm*) OPENSSL_ARCH=linux-armv4;;         s390x) OPENSSL_ARCH=linux-s390x;;         *) echo "unsupported architecture"; exit 1 ;;       esac     && export GNUPGHOME="$(mktemp -d)"     && set -ex     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do         { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||         { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done   && if [ "$ARCH" = "x64" ]; then     curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && ln -s /usr/local/bin/node /usr/local/bin/nodejs;   else     echo "Building from source"     && apk add --no-cache --virtual .build-deps-full         binutils-gold         g++         gcc         libgcc         linux-headers         make         python3         py-setuptools     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xf "node-v$NODE_VERSION.tar.xz"     && cd "node-v$NODE_VERSION"     && ./configure     && make -j$(getconf _NPROCESSORS_ONLN) V=     && make install     && apk del .build-deps-full     && cd ..     && rm -Rf "node-v$NODE_VERSION"     && rm "node-v$NODE_VERSION.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt;   fi   && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;   && apk del .build-deps   && node --version   && npm --version   && rm -rf /tmp/* # buildkit
# Thu, 12 Nov 2026 00:28:57 GMT
ENV YARN_VERSION=1.22.22
# Thu, 12 Nov 2026 00:29:01 GMT
RUN apk add --no-cache --virtual .build-deps-yarn curl gnupg tar   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apk del .build-deps-yarn   && yarn --version   && rm -rf /tmp/* # buildkit
# Thu, 12 Nov 2026 00:29:01 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 12 Nov 2026 00:29:01 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 12 Nov 2026 00:29:01 GMT
CMD ["node"]
# Tue, 08 Dec 2026 20:24:58 GMT
RUN apk add --no-cache 		bash # buildkit
# Tue, 08 Dec 2026 20:25:01 GMT
ENV GOSU_VERSION=1.19
# Tue, 08 Dec 2026 20:25:01 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 20:25:01 GMT
ENV NODE_ENV=production
# Tue, 08 Dec 2026 20:25:01 GMT
ENV GHOST_CLI_VERSION=1.35.0
# Tue, 08 Dec 2026 20:25:01 GMT
ENV GHOST_CLI_SHA=afc4ce08a018be8bbf8592c86af1cafc94a40cee
# Tue, 08 Dec 2026 20:25:01 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Tue, 08 Dec 2026 20:25:06 GMT
RUN set -eux; 		apk add --no-cache --virtual .ghost-cli-deps git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apk del --no-network .ghost-cli-deps; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Tue, 08 Dec 2026 20:25:06 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Tue, 08 Dec 2026 20:25:06 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Tue, 08 Dec 2026 20:25:06 GMT
ENV GHOST_VERSION=6.82.0
# Tue, 08 Dec 2026 20:25:21 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		apk add --no-cache --virtual .build-deps-ghost g++ linux-headers make python3 py3-setuptools; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apk del --no-network .build-deps-ghost; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Tue, 08 Dec 2026 20:25:22 GMT
WORKDIR /var/lib/ghost
# Tue, 08 Dec 2026 20:25:22 GMT
VOLUME [/var/lib/ghost/content]
# Tue, 08 Dec 2026 20:25:22 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 20:25:22 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 20:25:22 GMT
EXPOSE map[2368/tcp:{}]
# Tue, 08 Dec 2026 20:25:22 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d0a7305242947ff5acc28f1d1658e557b48f99d0f8173d83cdb90950dd8a154`  
		Last Modified: Thu, 12 Nov 2026 00:29:19 GMT  
		Size: 55.7 MB (55699454 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bec7aaabd7f9f12cfce96e50f7ed6cca9da43db1dcce21d8b302e2d16db7cd6e`  
		Last Modified: Thu, 12 Nov 2026 00:29:17 GMT  
		Size: 1.3 MB (1262921 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d7c36ecc3656baea124618f97c50a789bc3876090882a45ef8fb1d053deb7c38`  
		Last Modified: Thu, 12 Nov 2026 00:29:17 GMT  
		Size: 443.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7cccb6b848d35db8271d9b14eba4e6fcdffd959f0cab7152ad654afc426db948`  
		Last Modified: Tue, 08 Dec 2026 20:26:01 GMT  
		Size: 892.0 KB (891994 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64b2fde5ce5a1d66ee240a282e29510533a525d783324031c513532d4d1ef978`  
		Last Modified: Tue, 08 Dec 2026 20:26:01 GMT  
		Size: 857.7 KB (857738 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e71a9db2fa54047ce2a05bef07bea06d193307bb8f410e5dd5c6492a890a0df5`  
		Last Modified: Tue, 08 Dec 2026 20:26:01 GMT  
		Size: 10.2 MB (10201794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:046754e7fc37ce504793e082a60f98f196a34d3a25047b091a4cde5a51969eda`  
		Last Modified: Tue, 08 Dec 2026 20:26:04 GMT  
		Size: 122.0 MB (122046727 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:925ce0c2e5a2d83b2c0c7baae4b76ac97bfc29d60caa45d501db878adb22c76f`  
		Last Modified: Tue, 08 Dec 2026 20:26:03 GMT  
		Size: 540.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6.82-alpine` - unknown; unknown

```console
$ docker pull ghost@sha256:37ec1e7c0588ee9bb0fc25de6efda5b87e47ae96a3a0c117d26a4e56f898480a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2124023 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:05530aa832756bcde6ce4d66e93560cd6de8da7e48ba93395c08a554ba954f6f`

```dockerfile
```

-	Layers:
	-	`sha256:188ddbbe544c4b6e9597719864e76c93260324e8dc218442171f0844b729db89`  
		Last Modified: Tue, 08 Dec 2026 20:26:01 GMT  
		Size: 2.1 MB (2089913 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b5487e3b7b7c2cbc855d889bf8647db23d5d793c356e08512997c80bdfdd39ae`  
		Last Modified: Tue, 08 Dec 2026 20:26:01 GMT  
		Size: 34.1 KB (34110 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:6.82-alpine3.24`

```console
$ docker pull ghost@sha256:ac451ed6e53063fdffe119d7b5e85cfedfa65ee11ec4cc9ad7b2741ff52d3dc1
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ghost:6.82-alpine3.24` - linux; amd64

```console
$ docker pull ghost@sha256:456b944fd29e0e038fc8a5dd455a2fa9dee31b20f694cc1de5af0fd64121cf2b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **194.9 MB (194922442 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7de4e5088f651c5d7ab4ea08eb10f0ef40cdbdaff3f39d3e6e9f129e1752345f`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Wed, 11 Nov 2026 18:43:13 GMT
ENV NODE_VERSION=22.23.5
# Wed, 11 Nov 2026 18:43:13 GMT
RUN addgroup -g 1000 node     && adduser -u 1000 -G node -s /bin/sh -D node     && apk add --no-cache         libatomic         libstdc++     && apk add --no-cache --virtual .build-deps         gnupg         curl     && ARCH= OPENSSL_ARCH='linux*' && alpineArch="$(apk --print-arch)"       && case "${alpineArch##*-}" in         x86_64) ARCH='x64' OPENSSL_ARCH=linux-x86_64;;         aarch64) OPENSSL_ARCH=linux-aarch64;;         arm*) OPENSSL_ARCH=linux-armv4;;         s390x) OPENSSL_ARCH=linux-s390x;;         *) echo "unsupported architecture"; exit 1 ;;       esac     && export GNUPGHOME="$(mktemp -d)"     && set -ex     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do         { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||         { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done   && if [ "$ARCH" = "x64" ]; then     curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && ln -s /usr/local/bin/node /usr/local/bin/nodejs;   else     echo "Building from source"     && apk add --no-cache --virtual .build-deps-full         binutils-gold         g++         gcc         libgcc         linux-headers         make         python3         py-setuptools     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xf "node-v$NODE_VERSION.tar.xz"     && cd "node-v$NODE_VERSION"     && ./configure     && make -j$(getconf _NPROCESSORS_ONLN) V=     && make install     && apk del .build-deps-full     && cd ..     && rm -Rf "node-v$NODE_VERSION"     && rm "node-v$NODE_VERSION.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt;   fi   && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;   && apk del .build-deps   && node --version   && npm --version   && rm -rf /tmp/* # buildkit
# Wed, 11 Nov 2026 18:43:13 GMT
ENV YARN_VERSION=1.22.22
# Wed, 11 Nov 2026 18:43:17 GMT
RUN apk add --no-cache --virtual .build-deps-yarn curl gnupg tar   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apk del .build-deps-yarn   && yarn --version   && rm -rf /tmp/* # buildkit
# Wed, 11 Nov 2026 18:43:17 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 11 Nov 2026 18:43:17 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 11 Nov 2026 18:43:17 GMT
CMD ["node"]
# Tue, 08 Dec 2026 20:24:32 GMT
RUN apk add --no-cache 		bash # buildkit
# Tue, 08 Dec 2026 20:24:35 GMT
ENV GOSU_VERSION=1.19
# Tue, 08 Dec 2026 20:24:35 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 20:24:35 GMT
ENV NODE_ENV=production
# Tue, 08 Dec 2026 20:24:35 GMT
ENV GHOST_CLI_VERSION=1.35.0
# Tue, 08 Dec 2026 20:24:35 GMT
ENV GHOST_CLI_SHA=afc4ce08a018be8bbf8592c86af1cafc94a40cee
# Tue, 08 Dec 2026 20:24:35 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Tue, 08 Dec 2026 20:24:39 GMT
RUN set -eux; 		apk add --no-cache --virtual .ghost-cli-deps git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apk del --no-network .ghost-cli-deps; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Tue, 08 Dec 2026 20:24:39 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Tue, 08 Dec 2026 20:24:39 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Tue, 08 Dec 2026 20:24:39 GMT
ENV GHOST_VERSION=6.82.0
# Tue, 08 Dec 2026 20:24:53 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		apk add --no-cache --virtual .build-deps-ghost g++ linux-headers make python3 py3-setuptools; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apk del --no-network .build-deps-ghost; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Tue, 08 Dec 2026 20:24:53 GMT
WORKDIR /var/lib/ghost
# Tue, 08 Dec 2026 20:24:53 GMT
VOLUME [/var/lib/ghost/content]
# Tue, 08 Dec 2026 20:24:54 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 20:24:54 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 20:24:54 GMT
EXPOSE map[2368/tcp:{}]
# Tue, 08 Dec 2026 20:24:54 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:87aaee1f6667374a3b8e33a252954e01b1fac9749bb0c570022533b9120d13a1`  
		Last Modified: Wed, 11 Nov 2026 18:43:31 GMT  
		Size: 56.2 MB (56249638 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e868d1035e5072f0e369d44b840e8532b9500f7cc74aa8c908ccd2e1b9898eb3`  
		Last Modified: Wed, 11 Nov 2026 18:43:30 GMT  
		Size: 1.3 MB (1262428 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:177fffbd7f516ce769745a38154a76ab1cc31d9f87f1c4ea5e448f6548fea4c4`  
		Last Modified: Wed, 11 Nov 2026 18:43:30 GMT  
		Size: 443.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7b301c32ed7313a7f8cfdfe4a9f8342f3f5820df2949b79425fe946b04b5e96c`  
		Last Modified: Tue, 08 Dec 2026 20:25:28 GMT  
		Size: 823.5 KB (823453 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:21cb3b6135196b15a14af92972850b40c5981e23fa17fca62ca413ab2e056f5a`  
		Last Modified: Tue, 08 Dec 2026 20:25:28 GMT  
		Size: 904.1 KB (904121 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f42bda73a71aec9dc59a4b957dbb328085032b7e930bca37bb1874ebee78ef1`  
		Last Modified: Tue, 08 Dec 2026 20:25:28 GMT  
		Size: 10.2 MB (10201128 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:666ee9b0bff8e32bc964127158c534cf311e60c407954cf41d4ea54a8d55ccb6`  
		Last Modified: Tue, 08 Dec 2026 20:25:31 GMT  
		Size: 121.6 MB (121626983 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:978fd424cfcc4d8d469ce6e5629b08bdbac584d58d4fa1a1be5f5aa905292bee`  
		Last Modified: Tue, 08 Dec 2026 20:25:29 GMT  
		Size: 543.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6.82-alpine3.24` - unknown; unknown

```console
$ docker pull ghost@sha256:66dc7baefb220ef74b2c4daf035f6d548cf09e1407f9257f48504a62ec72589b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2124342 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:941cb60bc888bc60f750ca319a547524810029f77ae0dc0f68d47b96269492ca`

```dockerfile
```

-	Layers:
	-	`sha256:c06bf8862687ac0cd3c3f498258fc3d2822c2e425796d1816e1b774f2a28e6b9`  
		Last Modified: Tue, 08 Dec 2026 20:25:28 GMT  
		Size: 2.1 MB (2090429 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:df7154073e3f0343acb8f3a61a0be75cb8d4b4db19efff3184b6417c8677ecb7`  
		Last Modified: Tue, 08 Dec 2026 20:25:28 GMT  
		Size: 33.9 KB (33913 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:6.82-alpine3.24` - linux; arm64 variant v8

```console
$ docker pull ghost@sha256:57bdbff503ee595ec1efeca743028a6877fa3d02ffd6965428f990ffd0672d75
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **195.2 MB (195152238 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:69f5de487720bd7b24f5caceb51ee812a4e65e2214b105c9fde61d189df09742`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Thu, 12 Nov 2026 00:28:57 GMT
ENV NODE_VERSION=22.23.5
# Thu, 12 Nov 2026 00:28:57 GMT
RUN addgroup -g 1000 node     && adduser -u 1000 -G node -s /bin/sh -D node     && apk add --no-cache         libatomic         libstdc++     && apk add --no-cache --virtual .build-deps         gnupg         curl     && ARCH= OPENSSL_ARCH='linux*' && alpineArch="$(apk --print-arch)"       && case "${alpineArch##*-}" in         x86_64) ARCH='x64' OPENSSL_ARCH=linux-x86_64;;         aarch64) OPENSSL_ARCH=linux-aarch64;;         arm*) OPENSSL_ARCH=linux-armv4;;         s390x) OPENSSL_ARCH=linux-s390x;;         *) echo "unsupported architecture"; exit 1 ;;       esac     && export GNUPGHOME="$(mktemp -d)"     && set -ex     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do         { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||         { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done   && if [ "$ARCH" = "x64" ]; then     curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && ln -s /usr/local/bin/node /usr/local/bin/nodejs;   else     echo "Building from source"     && apk add --no-cache --virtual .build-deps-full         binutils-gold         g++         gcc         libgcc         linux-headers         make         python3         py-setuptools     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xf "node-v$NODE_VERSION.tar.xz"     && cd "node-v$NODE_VERSION"     && ./configure     && make -j$(getconf _NPROCESSORS_ONLN) V=     && make install     && apk del .build-deps-full     && cd ..     && rm -Rf "node-v$NODE_VERSION"     && rm "node-v$NODE_VERSION.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt;   fi   && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;   && apk del .build-deps   && node --version   && npm --version   && rm -rf /tmp/* # buildkit
# Thu, 12 Nov 2026 00:28:57 GMT
ENV YARN_VERSION=1.22.22
# Thu, 12 Nov 2026 00:29:01 GMT
RUN apk add --no-cache --virtual .build-deps-yarn curl gnupg tar   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apk del .build-deps-yarn   && yarn --version   && rm -rf /tmp/* # buildkit
# Thu, 12 Nov 2026 00:29:01 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 12 Nov 2026 00:29:01 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 12 Nov 2026 00:29:01 GMT
CMD ["node"]
# Tue, 08 Dec 2026 20:24:58 GMT
RUN apk add --no-cache 		bash # buildkit
# Tue, 08 Dec 2026 20:25:01 GMT
ENV GOSU_VERSION=1.19
# Tue, 08 Dec 2026 20:25:01 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 20:25:01 GMT
ENV NODE_ENV=production
# Tue, 08 Dec 2026 20:25:01 GMT
ENV GHOST_CLI_VERSION=1.35.0
# Tue, 08 Dec 2026 20:25:01 GMT
ENV GHOST_CLI_SHA=afc4ce08a018be8bbf8592c86af1cafc94a40cee
# Tue, 08 Dec 2026 20:25:01 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Tue, 08 Dec 2026 20:25:06 GMT
RUN set -eux; 		apk add --no-cache --virtual .ghost-cli-deps git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apk del --no-network .ghost-cli-deps; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Tue, 08 Dec 2026 20:25:06 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Tue, 08 Dec 2026 20:25:06 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Tue, 08 Dec 2026 20:25:06 GMT
ENV GHOST_VERSION=6.82.0
# Tue, 08 Dec 2026 20:25:21 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		apk add --no-cache --virtual .build-deps-ghost g++ linux-headers make python3 py3-setuptools; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apk del --no-network .build-deps-ghost; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Tue, 08 Dec 2026 20:25:22 GMT
WORKDIR /var/lib/ghost
# Tue, 08 Dec 2026 20:25:22 GMT
VOLUME [/var/lib/ghost/content]
# Tue, 08 Dec 2026 20:25:22 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 20:25:22 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 20:25:22 GMT
EXPOSE map[2368/tcp:{}]
# Tue, 08 Dec 2026 20:25:22 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d0a7305242947ff5acc28f1d1658e557b48f99d0f8173d83cdb90950dd8a154`  
		Last Modified: Thu, 12 Nov 2026 00:29:19 GMT  
		Size: 55.7 MB (55699454 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bec7aaabd7f9f12cfce96e50f7ed6cca9da43db1dcce21d8b302e2d16db7cd6e`  
		Last Modified: Thu, 12 Nov 2026 00:29:17 GMT  
		Size: 1.3 MB (1262921 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d7c36ecc3656baea124618f97c50a789bc3876090882a45ef8fb1d053deb7c38`  
		Last Modified: Thu, 12 Nov 2026 00:29:17 GMT  
		Size: 443.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7cccb6b848d35db8271d9b14eba4e6fcdffd959f0cab7152ad654afc426db948`  
		Last Modified: Tue, 08 Dec 2026 20:26:01 GMT  
		Size: 892.0 KB (891994 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64b2fde5ce5a1d66ee240a282e29510533a525d783324031c513532d4d1ef978`  
		Last Modified: Tue, 08 Dec 2026 20:26:01 GMT  
		Size: 857.7 KB (857738 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e71a9db2fa54047ce2a05bef07bea06d193307bb8f410e5dd5c6492a890a0df5`  
		Last Modified: Tue, 08 Dec 2026 20:26:01 GMT  
		Size: 10.2 MB (10201794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:046754e7fc37ce504793e082a60f98f196a34d3a25047b091a4cde5a51969eda`  
		Last Modified: Tue, 08 Dec 2026 20:26:04 GMT  
		Size: 122.0 MB (122046727 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:925ce0c2e5a2d83b2c0c7baae4b76ac97bfc29d60caa45d501db878adb22c76f`  
		Last Modified: Tue, 08 Dec 2026 20:26:03 GMT  
		Size: 540.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6.82-alpine3.24` - unknown; unknown

```console
$ docker pull ghost@sha256:37ec1e7c0588ee9bb0fc25de6efda5b87e47ae96a3a0c117d26a4e56f898480a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2124023 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:05530aa832756bcde6ce4d66e93560cd6de8da7e48ba93395c08a554ba954f6f`

```dockerfile
```

-	Layers:
	-	`sha256:188ddbbe544c4b6e9597719864e76c93260324e8dc218442171f0844b729db89`  
		Last Modified: Tue, 08 Dec 2026 20:26:01 GMT  
		Size: 2.1 MB (2089913 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b5487e3b7b7c2cbc855d889bf8647db23d5d793c356e08512997c80bdfdd39ae`  
		Last Modified: Tue, 08 Dec 2026 20:26:01 GMT  
		Size: 34.1 KB (34110 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:6.82-bookworm`

```console
$ docker pull ghost@sha256:c4f0b76ce67a6c27fd603215f971cdedb4c605e5448deb1dd6337f34a3abcce1
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ghost:6.82-bookworm` - linux; amd64

```console
$ docker pull ghost@sha256:b7bb2e3240aaf417dac18b7e58d2c20abdfe96b0a69fc1b8ea6159ed2d696d23
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **219.8 MB (219791271 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:30ba547e556e31fef0f216b4e8c7ed09e6a7b5aa1d8e876ff720438c0f91640a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:42:46 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Tue, 24 Nov 2026 04:43:06 GMT
ENV NODE_VERSION=22.23.5
# Tue, 24 Nov 2026 04:43:06 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       armhf) ARCH='armv7l' OPENSSL_ARCH='linux-armv4';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Tue, 24 Nov 2026 04:43:06 GMT
ENV YARN_VERSION=1.22.22
# Tue, 24 Nov 2026 04:43:18 GMT
RUN set -ex   && savedAptMark="$(apt-mark showmanual)"   && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr --no-install-recommends   && rm -rf /var/lib/apt/lists/*   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apt-mark auto '.*' > /dev/null   && { [ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; }   && find /usr/local -type f -executable -exec ldd '{}' ';'     | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'     | sort -u     | xargs -r dpkg-query --search     | cut -d: -f1     | sort -u     | xargs -r apt-mark manual   && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false   && yarn --version   && rm -rf /tmp/* # buildkit
# Tue, 24 Nov 2026 04:43:18 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 24 Nov 2026 04:43:18 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 24 Nov 2026 04:43:18 GMT
CMD ["node"]
# Tue, 08 Dec 2026 20:23:28 GMT
ENV GOSU_VERSION=1.19
# Tue, 08 Dec 2026 20:23:28 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 20:23:28 GMT
ENV NODE_ENV=production
# Tue, 08 Dec 2026 20:23:28 GMT
ENV GHOST_CLI_VERSION=1.35.0
# Tue, 08 Dec 2026 20:23:28 GMT
ENV GHOST_CLI_SHA=afc4ce08a018be8bbf8592c86af1cafc94a40cee
# Tue, 08 Dec 2026 20:23:28 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Tue, 08 Dec 2026 20:23:40 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Tue, 08 Dec 2026 20:23:40 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Tue, 08 Dec 2026 20:23:40 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Tue, 08 Dec 2026 20:23:40 GMT
ENV GHOST_VERSION=6.82.0
# Tue, 08 Dec 2026 20:24:10 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends g++ make python3; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Tue, 08 Dec 2026 20:24:11 GMT
WORKDIR /var/lib/ghost
# Tue, 08 Dec 2026 20:24:11 GMT
VOLUME [/var/lib/ghost/content]
# Tue, 08 Dec 2026 20:24:11 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 20:24:11 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 20:24:11 GMT
EXPOSE map[2368/tcp:{}]
# Tue, 08 Dec 2026 20:24:11 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a91b0b7a87666b52e2c664aeb242d0c929b898fe8c4bc5ee8493095c175dd00a`  
		Last Modified: Tue, 24 Nov 2026 04:43:33 GMT  
		Size: 3.3 KB (3305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39c6e77e2b8aaac8c41e361d47146661fa582ed40100519f225c9ad04fe27c79`  
		Last Modified: Tue, 24 Nov 2026 04:43:34 GMT  
		Size: 49.9 MB (49903742 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f1ba352bd2d94c2e4431afde1b4b13e4769ae9d655d8008a076f5098a62a08e1`  
		Last Modified: Tue, 24 Nov 2026 04:43:33 GMT  
		Size: 1.7 MB (1713023 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ab344e3c84533fcae757b7e9524cd91782fb54b556b1c646fbed525c778fb21`  
		Last Modified: Tue, 24 Nov 2026 04:43:33 GMT  
		Size: 445.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d77cf3771082d1698a6a0aa8f172e14392bf368e370e1e9b1f15217cdee4702f`  
		Last Modified: Tue, 08 Dec 2026 20:24:44 GMT  
		Size: 1.2 MB (1247970 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48a57de6235e4aee33320abdea9316518c7682bdd78a01d475d7b81486baf25f`  
		Last Modified: Tue, 08 Dec 2026 20:24:44 GMT  
		Size: 10.7 MB (10659966 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4da4c5ac3f27d62096787b42be09d72777d9ecd53f3a78b207317b42689fe132`  
		Last Modified: Tue, 08 Dec 2026 20:24:47 GMT  
		Size: 128.0 MB (128014286 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:530734955606488dcf0af6264c6aaff160a4e43b96be41689a9641a297718b87`  
		Last Modified: Tue, 08 Dec 2026 20:24:44 GMT  
		Size: 542.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6.82-bookworm` - unknown; unknown

```console
$ docker pull ghost@sha256:1c0db8b9449e2b3f8f48dbd0c75c4b0fd50ada6f4eb48eadc87792cda4a3e724
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4335255 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eaa604b7a3159ce8b325d8e903691d7e2f2d635e81b6c22ea4cb3f5f1bdbf788`

```dockerfile
```

-	Layers:
	-	`sha256:f0046295c2b9502f13c0861ab65866ac08418a61e04af129198e06ffe541a0a4`  
		Last Modified: Tue, 08 Dec 2026 20:24:44 GMT  
		Size: 4.3 MB (4300567 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8110ccaff80d07422475a4f2f8e23bcc3758da9f11c98bb6d12b80a44271d8f4`  
		Last Modified: Tue, 08 Dec 2026 20:24:44 GMT  
		Size: 34.7 KB (34688 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:6.82-bookworm` - linux; arm variant v7

```console
$ docker pull ghost@sha256:bcb81d805b15d1478b832488df0b9504af8546f73f65a07112a672da4b9ce0d2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **217.7 MB (217719626 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1781dd4b9a101c3ed3647d16ec265f975f489c94b582d6b2d8b2724b91e0c1e1`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 05:18:58 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Tue, 24 Nov 2026 05:19:20 GMT
ENV NODE_VERSION=22.23.5
# Tue, 24 Nov 2026 05:19:20 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       armhf) ARCH='armv7l' OPENSSL_ARCH='linux-armv4';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Tue, 24 Nov 2026 05:19:20 GMT
ENV YARN_VERSION=1.22.22
# Tue, 24 Nov 2026 05:19:34 GMT
RUN set -ex   && savedAptMark="$(apt-mark showmanual)"   && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr --no-install-recommends   && rm -rf /var/lib/apt/lists/*   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apt-mark auto '.*' > /dev/null   && { [ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; }   && find /usr/local -type f -executable -exec ldd '{}' ';'     | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'     | sort -u     | xargs -r dpkg-query --search     | cut -d: -f1     | sort -u     | xargs -r apt-mark manual   && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false   && yarn --version   && rm -rf /tmp/* # buildkit
# Tue, 24 Nov 2026 05:19:34 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 24 Nov 2026 05:19:34 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 24 Nov 2026 05:19:34 GMT
CMD ["node"]
# Tue, 08 Dec 2026 20:23:21 GMT
ENV GOSU_VERSION=1.19
# Tue, 08 Dec 2026 20:23:21 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 20:23:21 GMT
ENV NODE_ENV=production
# Tue, 08 Dec 2026 20:23:21 GMT
ENV GHOST_CLI_VERSION=1.35.0
# Tue, 08 Dec 2026 20:23:21 GMT
ENV GHOST_CLI_SHA=afc4ce08a018be8bbf8592c86af1cafc94a40cee
# Tue, 08 Dec 2026 20:23:21 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Tue, 08 Dec 2026 20:23:40 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Tue, 08 Dec 2026 20:23:40 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Tue, 08 Dec 2026 20:23:40 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Tue, 08 Dec 2026 20:23:40 GMT
ENV GHOST_VERSION=6.82.0
# Tue, 08 Dec 2026 20:24:23 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends g++ make python3; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Tue, 08 Dec 2026 20:24:23 GMT
WORKDIR /var/lib/ghost
# Tue, 08 Dec 2026 20:24:23 GMT
VOLUME [/var/lib/ghost/content]
# Tue, 08 Dec 2026 20:24:23 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 20:24:23 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 20:24:23 GMT
EXPOSE map[2368/tcp:{}]
# Tue, 08 Dec 2026 20:24:23 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:dbe4636f037e07987ed4c9269c75a4aa8678e0b031a1905bc2239bdd57cdf136`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 24.0 MB (23961330 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:33c45e435b05eb96cb4f3b76e6c9cf972efd06801e430db19557c988e6187cad`  
		Last Modified: Tue, 24 Nov 2026 05:19:47 GMT  
		Size: 3.3 KB (3307 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2694c8756acc2c87bbe88a85b7841c94803903314706ebdbb2b6da44ddad8853`  
		Last Modified: Tue, 24 Nov 2026 05:19:49 GMT  
		Size: 44.6 MB (44598478 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:95d11a0a8ed4de877349467f3599b98584772f5eb7ae856f38850d1d8852a9dd`  
		Last Modified: Tue, 24 Nov 2026 05:19:47 GMT  
		Size: 1.7 MB (1713188 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ab0fd6d432b8ead439ea7f99f89bbbfbf8e4e6c9f15eeb44f1f9270e6b99fac`  
		Last Modified: Tue, 24 Nov 2026 05:19:48 GMT  
		Size: 446.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7807291b59917b10d35c5b5af7e5aac881d5205a9f5e7ae967d467f2d6fce286`  
		Last Modified: Tue, 08 Dec 2026 20:25:03 GMT  
		Size: 1.2 MB (1214831 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:92c760d820e2fd3ad686065e46e557542a3e47e794facc60f83bfd7c00a9ad91`  
		Last Modified: Tue, 08 Dec 2026 20:25:04 GMT  
		Size: 17.6 MB (17592668 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4c9da0f433d26233b69d601bfac61628f5d74d2c3fa8e3206b1dce62c42ef924`  
		Last Modified: Tue, 08 Dec 2026 20:25:06 GMT  
		Size: 128.6 MB (128634805 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f9e8dad9e23f05ddb4f0753dcc9975496d21e493f2c1861976cb828bde4e837e`  
		Last Modified: Tue, 08 Dec 2026 20:25:03 GMT  
		Size: 541.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6.82-bookworm` - unknown; unknown

```console
$ docker pull ghost@sha256:aa2345d0f83f0a14832aaea9e708bb00468d3a42741493967ac37e2c989f6fba
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.4 MB (4371725 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7587725bfb9d1e58982205248277140acd1b2face6e1ee7bcf504a010acb83ab`

```dockerfile
```

-	Layers:
	-	`sha256:72da2b51d4cd8b7aa3a8236904333a0e2f8fa149c4a0a701fdef96d7520a4bfe`  
		Last Modified: Tue, 08 Dec 2026 20:25:03 GMT  
		Size: 4.3 MB (4336899 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e64e6c64512d8afdea86a8201b7db75d74b3cb7bc9157058577987a7ffc58f9c`  
		Last Modified: Tue, 08 Dec 2026 20:25:03 GMT  
		Size: 34.8 KB (34826 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:6.82-bookworm` - linux; arm64 variant v8

```console
$ docker pull ghost@sha256:f9605f8efaa7c04111df29e8894e9c8fa8f02b0743af7cf0008639d83bc9e47f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **220.1 MB (220055819 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9b9f3d65f4d39d39d9a326611e99701476f0faf02b2e4fa21954fa5454d4379d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:46:55 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Tue, 24 Nov 2026 04:47:15 GMT
ENV NODE_VERSION=22.23.5
# Tue, 24 Nov 2026 04:47:15 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       armhf) ARCH='armv7l' OPENSSL_ARCH='linux-armv4';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Tue, 24 Nov 2026 04:47:15 GMT
ENV YARN_VERSION=1.22.22
# Tue, 24 Nov 2026 04:47:28 GMT
RUN set -ex   && savedAptMark="$(apt-mark showmanual)"   && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr --no-install-recommends   && rm -rf /var/lib/apt/lists/*   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apt-mark auto '.*' > /dev/null   && { [ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; }   && find /usr/local -type f -executable -exec ldd '{}' ';'     | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'     | sort -u     | xargs -r dpkg-query --search     | cut -d: -f1     | sort -u     | xargs -r apt-mark manual   && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false   && yarn --version   && rm -rf /tmp/* # buildkit
# Tue, 24 Nov 2026 04:47:28 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 24 Nov 2026 04:47:28 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 24 Nov 2026 04:47:28 GMT
CMD ["node"]
# Tue, 08 Dec 2026 20:23:21 GMT
ENV GOSU_VERSION=1.19
# Tue, 08 Dec 2026 20:23:21 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 20:23:21 GMT
ENV NODE_ENV=production
# Tue, 08 Dec 2026 20:23:21 GMT
ENV GHOST_CLI_VERSION=1.35.0
# Tue, 08 Dec 2026 20:23:21 GMT
ENV GHOST_CLI_SHA=afc4ce08a018be8bbf8592c86af1cafc94a40cee
# Tue, 08 Dec 2026 20:23:21 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Tue, 08 Dec 2026 20:23:35 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Tue, 08 Dec 2026 20:23:35 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Tue, 08 Dec 2026 20:23:35 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Tue, 08 Dec 2026 20:23:35 GMT
ENV GHOST_VERSION=6.82.0
# Tue, 08 Dec 2026 20:24:04 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends g++ make python3; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Tue, 08 Dec 2026 20:24:05 GMT
WORKDIR /var/lib/ghost
# Tue, 08 Dec 2026 20:24:05 GMT
VOLUME [/var/lib/ghost/content]
# Tue, 08 Dec 2026 20:24:05 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 20:24:05 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 20:24:05 GMT
EXPOSE map[2368/tcp:{}]
# Tue, 08 Dec 2026 20:24:05 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:7f1aa0b5c351d0542b2066749ed47608e5873bcdd1fd14f4df6f0a05cac02f8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:09 GMT  
		Size: 28.1 MB (28144305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ffa9850d80ac251f798759e70d13f5b23247104cdbc29529ac33da67803dc709`  
		Last Modified: Tue, 24 Nov 2026 04:47:43 GMT  
		Size: 3.3 KB (3303 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8bb20b278fc7393990169b04560e84cec5828651fc1a4a2d22be8db47adac174`  
		Last Modified: Tue, 24 Nov 2026 04:47:45 GMT  
		Size: 50.0 MB (50044390 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:554452bf9594dae031b6e20e06e2df5ca7da3a17616a5ffb88c74d50d7acffa8`  
		Last Modified: Tue, 24 Nov 2026 04:47:44 GMT  
		Size: 1.7 MB (1713007 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9fe1c356e323ea430bdf1f8946cf3a3bb4ce90445f22aefeb16b63f931d0f007`  
		Last Modified: Tue, 24 Nov 2026 04:47:44 GMT  
		Size: 446.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:76e0a76a74c2f5f08ab71dcd75c70f6c745da06f407671dea9413824e62b4869`  
		Last Modified: Tue, 08 Dec 2026 20:24:46 GMT  
		Size: 1.2 MB (1201957 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eb14063b8a4518241f03743b12a081e15d43239729086f241114c99e43071a11`  
		Last Modified: Tue, 08 Dec 2026 20:24:47 GMT  
		Size: 10.7 MB (10661459 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2ca3930163adfe9bf2503c2a39bf32d1a5acea599287b4b334ecc46ae9564b1d`  
		Last Modified: Tue, 08 Dec 2026 20:24:49 GMT  
		Size: 128.3 MB (128286380 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ee9aa77f3548aed05eeab455a44a2e176e23c0e572f91e4ec009693a61d693c`  
		Last Modified: Tue, 08 Dec 2026 20:24:46 GMT  
		Size: 540.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6.82-bookworm` - unknown; unknown

```console
$ docker pull ghost@sha256:e4cfc6bf91e2c7592dae780221e7cf2cccbeacbf320c0dc134358dd812c85561
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4335766 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3845f257dcaf4dd108c814b3802dab554677d9f03e0c5cdf5640cbed6c148b42`

```dockerfile
```

-	Layers:
	-	`sha256:6116af5170a2071e79d8aa461f71f31629a99a04d4a327161ad60127c10ede7a`  
		Last Modified: Tue, 08 Dec 2026 20:24:46 GMT  
		Size: 4.3 MB (4300896 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4667fb7da3f24da856187feaec928e665c4a09621d73184613a64de11f09cab3`  
		Last Modified: Tue, 08 Dec 2026 20:24:46 GMT  
		Size: 34.9 KB (34870 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:6.82-next`

```console
$ docker pull ghost@sha256:335d35172f34f222261b5bef2d01aea7751554d119039c50abfd263e916b639c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ghost:6.82-next` - linux; amd64

```console
$ docker pull ghost@sha256:700e0038070b43c9f00c3102c2ded3586b63efce7857110211cf59436cf6abc7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **148.7 MB (148703219 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c8cc445df0af16fdee794c4d59c6c090c1da589357ca9c660ffd7c76e384ae1a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Tue, 01 Dec 2026 00:19:38 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Tue, 01 Dec 2026 00:20:00 GMT
ENV NODE_VERSION=26.14.0
# Tue, 01 Dec 2026 00:20:00 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       s390x) ARCH='s390x' OPENSSL_ARCH='linux*-s390x';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Tue, 01 Dec 2026 00:20:00 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 01 Dec 2026 00:20:00 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 01 Dec 2026 00:20:00 GMT
CMD ["node"]
# Tue, 08 Dec 2026 20:24:47 GMT
ENV GOSU_VERSION=1.19
# Tue, 08 Dec 2026 20:24:47 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-mark manual ca-certificates > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 20:24:47 GMT
RUN set -eux; 	deluser node; 	rm -rf /home/node; 	groupadd --gid 1000 ghost; 	useradd --uid 1000 --gid 1000 --home-dir /home/ghost --no-create-home --shell /bin/bash ghost # buildkit
# Tue, 08 Dec 2026 20:24:47 GMT
ENV GHOST_INSTALL=/home/ghost
# Tue, 08 Dec 2026 20:24:47 GMT
ENV GHOST_CONTENT=/home/ghost/content
# Tue, 08 Dec 2026 20:24:47 GMT
ENV GHOST_VERSION=6.82.0
# Tue, 08 Dec 2026 20:24:47 GMT
ENV GHOST_SOURCE=https://github.com/TryGhost/Ghost/archive/refs/tags/v6.82.0.tar.gz
# Tue, 08 Dec 2026 20:24:47 GMT
ENV GHOST_SOURCE_SHA256=d48fe2608cfcb4d31c4e883e6cae460d586e8d718c559bee067c2657f245b70c
# Tue, 08 Dec 2026 20:24:47 GMT
ENV GHOST_THEME_SOURCE_VERSION=1.7.7
# Tue, 08 Dec 2026 20:24:47 GMT
ENV GHOST_THEME_SOURCE=https://github.com/TryGhost/Source/archive/refs/tags/v1.7.7.tar.gz
# Tue, 08 Dec 2026 20:24:47 GMT
ENV GHOST_THEME_SOURCE_SHA256=cac7a6b0406a73bf62333d53a4955eed88f7ec9713abffd62a974435bd815056
# Tue, 08 Dec 2026 20:25:48 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates wget; 		preBuild="$(find /root /tmp -mindepth 1 | sort)"; 	buildTmp="$(mktemp -d)"; 	mkdir "$buildTmp/home" "$buildTmp/tmp"; 	export HOME="$buildTmp/home" TMPDIR="$buildTmp/tmp" XDG_CACHE_HOME="$buildTmp/cache" XDG_DATA_HOME="$buildTmp/data" npm_config_cache="$buildTmp/npm"; 		npm install --global --prefix "$buildTmp/corepack" corepack@0.37.0; 	export PATH="$buildTmp/corepack/bin:$PATH"; 	corepack enable --install-directory "$buildTmp/corepack/bin"; 		src=/usr/src/ghost; 	mkdir -p "$src"; 	cd "$src"; 	wget -O ghost.tar.gz "$GHOST_SOURCE"; 	echo "$GHOST_SOURCE_SHA256  ghost.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file ghost.tar.gz --strip-components=1; 	rm ghost.tar.gz; 	[ "$(node -p 'require("./ghost/package.json").version')" = "$GHOST_VERSION" ]; 		themeDir='ghost/content/themes/source'; 	mkdir -p "$themeDir"; 	wget -O source.tar.gz "$GHOST_THEME_SOURCE"; 	echo "$GHOST_THEME_SOURCE_SHA256  source.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file source.tar.gz --strip-components=1 --directory "$themeDir"; 	rm source.tar.gz; 	[ "$(node -p 'require(process.argv[1]).version' "./$themeDir/package.json")" = "$GHOST_THEME_SOURCE_VERSION" ]; 		export pnpm_config_enable_global_virtual_store=false CI=true NX_NO_CLOUD=true NX_DAEMON=false NX_TUI=false HUSKY=0; 		pnpm install --frozen-lockfile --no-runtime; 		pnpm --filter-prod 'ghost^...' --recursive run build; 	pnpm --filter ghost run build:tsc; 	pnpm --filter ghost run build:assets; 	GHOST_BUILD_VERSION="$GHOST_VERSION" pnpm nx run @tryghost/admin:build; 	[ -f ghost/core/built/admin/index.html ]; 	[ -d ghost/core/built/embed-renderer ]; 		pnpm --filter ghost --config.inject-workspace-packages=true deploy --prod "$GHOST_INSTALL"; 		cd /; 	rm -rf "$src" "$buildTmp"; 		cd "$GHOST_INSTALL"; 	node scripts/prune.mts "$GHOST_INSTALL" --profile=image; 		ln -s config.production.json config.development.json; 		mv content content.orig; 	mkdir content; 	[ -f content.orig/themes/source/package.json ]; 		chown -R ghost:ghost "$GHOST_INSTALL"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		unset HOME TMPDIR; 	newTmp="$(find /tmp -mindepth 1 -maxdepth 1 | grep -vxF "$preBuild" || :)"; 	[ -z "$newTmp" ] || rm -rf $newTmp; 	leftovers="$(find /root /tmp -mindepth 1 | grep -vxF "$preBuild" || :)"; 	if [ -n "$leftovers" ]; then echo >&2 "error: the build left files behind:"; echo >&2 "$leftovers"; exit 1; fi; 		node --version; 	gosu ghost node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Tue, 08 Dec 2026 20:25:48 GMT
ENV NODE_ENV=production
# Tue, 08 Dec 2026 20:25:48 GMT
COPY --chown=ghost:ghost config.production.json /home/ghost/ # buildkit
# Tue, 08 Dec 2026 20:25:49 GMT
RUN set -eux; 	chmod 1777 "$GHOST_CONTENT"; 	cd "$GHOST_INSTALL"; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_VERSION" ]; 	node -e 'JSON.parse(require("fs").readFileSync("config.production.json"))'; 	[ "$(readlink -f config.development.json)" = "$GHOST_INSTALL/config.production.json" ] # buildkit
# Tue, 08 Dec 2026 20:25:49 GMT
WORKDIR /home/ghost
# Tue, 08 Dec 2026 20:25:49 GMT
VOLUME [/home/ghost/content]
# Tue, 08 Dec 2026 20:25:49 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 20:25:49 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 20:25:49 GMT
EXPOSE map[2368/tcp:{}]
# Tue, 08 Dec 2026 20:25:49 GMT
CMD ["node" "index.js"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2cb86a4eb5284ec72da809ad977e4d13686f0966363c99464bf9139cc327d11b`  
		Last Modified: Tue, 01 Dec 2026 00:20:15 GMT  
		Size: 3.3 KB (3305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79c0f528fa703486624b632f3e0029a5cc32ac4af417a77eda368d42b9284577`  
		Last Modified: Tue, 01 Dec 2026 00:20:17 GMT  
		Size: 56.9 MB (56918157 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a09c8d128be6c84ebc2b6c36ff70b00dea548a447cf039f9b777a805444dd2a1`  
		Last Modified: Tue, 01 Dec 2026 00:20:15 GMT  
		Size: 447.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9a71eb21e97c1c5929c3063f3fd54c24bcbb0d34d349ae42cd904ee8aa216847`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 5.1 MB (5051845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fcd9c641bea7e1381cf5fdeda74d98f0961661bd94a71e1dba8805e19b2b8b1e`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 1.2 KB (1242 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ff539f1d52a16fe54cd7630f81a7e17d4351f201ad1c36f242213ef63d98cc9`  
		Last Modified: Tue, 08 Dec 2026 20:26:11 GMT  
		Size: 56.9 MB (56883654 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a255b44bc1d9242950fda9b4d1e770324614fe75b0480d6beb0d7cfb86ece09`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 379.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:810382727b913c8b1cb1503bc69d17042cdbb830adf0589807d7328507e45cdd`  
		Last Modified: Tue, 08 Dec 2026 20:26:10 GMT  
		Size: 147.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:17aa05fbec53c9baa2e91f80d274d7dd0377f2e0c5b3e08621194080cd5e8ae4`  
		Last Modified: Tue, 08 Dec 2026 20:26:11 GMT  
		Size: 1.8 KB (1829 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6.82-next` - unknown; unknown

```console
$ docker pull ghost@sha256:c3a2020bc125723dda325c316cde983ca02a7069d4c563535395b1ca8c0646db
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3664128 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7d4e1567ee12aef6718eb894c2bea837cd83e86c72af0428259bd07713f332df`

```dockerfile
```

-	Layers:
	-	`sha256:06099b9ba7131e17f5836ebd7b5733a042f43fa1fbfee5078f9f68c75055fe3d`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 3.6 MB (3620127 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:89dc135f7cf2f94265051279604b8667f7b880f3ce7d73433564d847e693d45e`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 44.0 KB (44001 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:6.82-next` - linux; arm64 variant v8

```console
$ docker pull ghost@sha256:a32796e774f0cb6d4cc3a65c7fa79241f289f36cbf7dfaf1a40de6d2a72f449b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **149.2 MB (149155015 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8e5eba44cadcf1d51c2f8c06cc670b62950554559d2bf74dd183778997ef016a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Tue, 01 Dec 2026 00:19:19 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Tue, 01 Dec 2026 00:19:43 GMT
ENV NODE_VERSION=26.14.0
# Tue, 01 Dec 2026 00:19:43 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       s390x) ARCH='s390x' OPENSSL_ARCH='linux*-s390x';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Tue, 01 Dec 2026 00:19:43 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 01 Dec 2026 00:19:43 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 01 Dec 2026 00:19:43 GMT
CMD ["node"]
# Tue, 08 Dec 2026 20:26:36 GMT
ENV GOSU_VERSION=1.19
# Tue, 08 Dec 2026 20:26:36 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-mark manual ca-certificates > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 20:26:37 GMT
RUN set -eux; 	deluser node; 	rm -rf /home/node; 	groupadd --gid 1000 ghost; 	useradd --uid 1000 --gid 1000 --home-dir /home/ghost --no-create-home --shell /bin/bash ghost # buildkit
# Tue, 08 Dec 2026 20:26:37 GMT
ENV GHOST_INSTALL=/home/ghost
# Tue, 08 Dec 2026 20:26:37 GMT
ENV GHOST_CONTENT=/home/ghost/content
# Tue, 08 Dec 2026 20:26:37 GMT
ENV GHOST_VERSION=6.82.0
# Tue, 08 Dec 2026 20:26:37 GMT
ENV GHOST_SOURCE=https://github.com/TryGhost/Ghost/archive/refs/tags/v6.82.0.tar.gz
# Tue, 08 Dec 2026 20:26:37 GMT
ENV GHOST_SOURCE_SHA256=d48fe2608cfcb4d31c4e883e6cae460d586e8d718c559bee067c2657f245b70c
# Tue, 08 Dec 2026 20:26:37 GMT
ENV GHOST_THEME_SOURCE_VERSION=1.7.7
# Tue, 08 Dec 2026 20:26:37 GMT
ENV GHOST_THEME_SOURCE=https://github.com/TryGhost/Source/archive/refs/tags/v1.7.7.tar.gz
# Tue, 08 Dec 2026 20:26:37 GMT
ENV GHOST_THEME_SOURCE_SHA256=cac7a6b0406a73bf62333d53a4955eed88f7ec9713abffd62a974435bd815056
# Tue, 08 Dec 2026 20:27:40 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates wget; 		preBuild="$(find /root /tmp -mindepth 1 | sort)"; 	buildTmp="$(mktemp -d)"; 	mkdir "$buildTmp/home" "$buildTmp/tmp"; 	export HOME="$buildTmp/home" TMPDIR="$buildTmp/tmp" XDG_CACHE_HOME="$buildTmp/cache" XDG_DATA_HOME="$buildTmp/data" npm_config_cache="$buildTmp/npm"; 		npm install --global --prefix "$buildTmp/corepack" corepack@0.37.0; 	export PATH="$buildTmp/corepack/bin:$PATH"; 	corepack enable --install-directory "$buildTmp/corepack/bin"; 		src=/usr/src/ghost; 	mkdir -p "$src"; 	cd "$src"; 	wget -O ghost.tar.gz "$GHOST_SOURCE"; 	echo "$GHOST_SOURCE_SHA256  ghost.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file ghost.tar.gz --strip-components=1; 	rm ghost.tar.gz; 	[ "$(node -p 'require("./ghost/package.json").version')" = "$GHOST_VERSION" ]; 		themeDir='ghost/content/themes/source'; 	mkdir -p "$themeDir"; 	wget -O source.tar.gz "$GHOST_THEME_SOURCE"; 	echo "$GHOST_THEME_SOURCE_SHA256  source.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file source.tar.gz --strip-components=1 --directory "$themeDir"; 	rm source.tar.gz; 	[ "$(node -p 'require(process.argv[1]).version' "./$themeDir/package.json")" = "$GHOST_THEME_SOURCE_VERSION" ]; 		export pnpm_config_enable_global_virtual_store=false CI=true NX_NO_CLOUD=true NX_DAEMON=false NX_TUI=false HUSKY=0; 		pnpm install --frozen-lockfile --no-runtime; 		pnpm --filter-prod 'ghost^...' --recursive run build; 	pnpm --filter ghost run build:tsc; 	pnpm --filter ghost run build:assets; 	GHOST_BUILD_VERSION="$GHOST_VERSION" pnpm nx run @tryghost/admin:build; 	[ -f ghost/core/built/admin/index.html ]; 	[ -d ghost/core/built/embed-renderer ]; 		pnpm --filter ghost --config.inject-workspace-packages=true deploy --prod "$GHOST_INSTALL"; 		cd /; 	rm -rf "$src" "$buildTmp"; 		cd "$GHOST_INSTALL"; 	node scripts/prune.mts "$GHOST_INSTALL" --profile=image; 		ln -s config.production.json config.development.json; 		mv content content.orig; 	mkdir content; 	[ -f content.orig/themes/source/package.json ]; 		chown -R ghost:ghost "$GHOST_INSTALL"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		unset HOME TMPDIR; 	newTmp="$(find /tmp -mindepth 1 -maxdepth 1 | grep -vxF "$preBuild" || :)"; 	[ -z "$newTmp" ] || rm -rf $newTmp; 	leftovers="$(find /root /tmp -mindepth 1 | grep -vxF "$preBuild" || :)"; 	if [ -n "$leftovers" ]; then echo >&2 "error: the build left files behind:"; echo >&2 "$leftovers"; exit 1; fi; 		node --version; 	gosu ghost node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Tue, 08 Dec 2026 20:27:40 GMT
ENV NODE_ENV=production
# Tue, 08 Dec 2026 20:27:40 GMT
COPY --chown=ghost:ghost config.production.json /home/ghost/ # buildkit
# Tue, 08 Dec 2026 20:27:40 GMT
RUN set -eux; 	chmod 1777 "$GHOST_CONTENT"; 	cd "$GHOST_INSTALL"; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_VERSION" ]; 	node -e 'JSON.parse(require("fs").readFileSync("config.production.json"))'; 	[ "$(readlink -f config.development.json)" = "$GHOST_INSTALL/config.production.json" ] # buildkit
# Tue, 08 Dec 2026 20:27:40 GMT
WORKDIR /home/ghost
# Tue, 08 Dec 2026 20:27:40 GMT
VOLUME [/home/ghost/content]
# Tue, 08 Dec 2026 20:27:40 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 20:27:40 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 20:27:40 GMT
EXPOSE map[2368/tcp:{}]
# Tue, 08 Dec 2026 20:27:40 GMT
CMD ["node" "index.js"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:05f189f030f5abacf831d8639b56e84bbdcf20fb84bae5ed0445659f03c7f90e`  
		Last Modified: Tue, 01 Dec 2026 00:20:00 GMT  
		Size: 3.3 KB (3308 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79acb826898ffaeb4849920518c87d9b727c4483db40d3751741fb815d8e6d36`  
		Last Modified: Tue, 01 Dec 2026 00:20:02 GMT  
		Size: 56.5 MB (56451698 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4ab6a07618aa405e652bfd11b9ac70f2977fdec60132c4e1124f1a774399ae33`  
		Last Modified: Tue, 01 Dec 2026 00:20:00 GMT  
		Size: 448.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3ab5e033191ec3b025ae6e87d38c40891c9f484414540225f773a3b42dc6626f`  
		Last Modified: Tue, 08 Dec 2026 20:28:03 GMT  
		Size: 5.3 MB (5347213 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:854cde0e57db4944fbfd3757d49548d132ef015c2cc24eff48bcbdedd9c3f0a8`  
		Last Modified: Tue, 08 Dec 2026 20:28:03 GMT  
		Size: 1.3 KB (1253 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8ac8123a5891a9fe6ca3c962efeeaa5a5ca9a2aa3c6bfcfa991423a6959689d`  
		Last Modified: Tue, 08 Dec 2026 20:28:05 GMT  
		Size: 57.2 MB (57150675 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:412ab927d9387c62919528573ad836aa590a4fc0b99b8577b5ac9dde77d3a176`  
		Last Modified: Tue, 08 Dec 2026 20:28:03 GMT  
		Size: 378.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9c236ceae8b1b3b45fb599a7b80397e1797bdf4908db65c063abe5ed29579ee`  
		Last Modified: Tue, 08 Dec 2026 20:28:04 GMT  
		Size: 146.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1b12a141a6615880ffcfbd246822450b1e6e58cfde93cf29962b3a25f0d59cb1`  
		Last Modified: Tue, 08 Dec 2026 20:28:04 GMT  
		Size: 1.8 KB (1830 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6.82-next` - unknown; unknown

```console
$ docker pull ghost@sha256:8644705ffdf51223b19e8db540864fc6a101b0f1c0dee24dccba15ff0d7a7257
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3664652 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c0117c07432c05ae0216f7a903215a66b2604e179a2f3998037f330654de6efb`

```dockerfile
```

-	Layers:
	-	`sha256:b4913fcf81a54b27d181cd30df7f473da939a53ee2b83f3051303a2d406ea10d`  
		Last Modified: Tue, 08 Dec 2026 20:28:03 GMT  
		Size: 3.6 MB (3620456 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9b9ff70b230e67fbc850d0f59e28ac415af6c71a78ad5dd675113aa7ef60adec`  
		Last Modified: Tue, 08 Dec 2026 20:28:03 GMT  
		Size: 44.2 KB (44196 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:6.82-next-alpine`

```console
$ docker pull ghost@sha256:7d97dc6a97a23327cf49b0fb778f64f766ad3a576d6da89859a8689b009c89b5
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ghost:6.82-next-alpine` - linux; amd64

```console
$ docker pull ghost@sha256:db86725ac2c821e2f47abecb6f1238e3bec46217b1aaefc27956cac5cb42bf7e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **120.7 MB (120668398 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a4a4d6ecc46ba5e8c987e091de50349d88eb393e35fdbddc077bce3cab4f32a7`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","index.js"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Tue, 01 Dec 2026 00:18:52 GMT
ENV NODE_VERSION=26.14.0
# Tue, 01 Dec 2026 00:18:52 GMT
RUN addgroup -g 1000 node     && adduser -u 1000 -G node -s /bin/sh -D node     && apk add --no-cache         libatomic         libstdc++     && apk add --no-cache --virtual .build-deps         gnupg         curl     && ARCH= OPENSSL_ARCH='linux*' && alpineArch="$(apk --print-arch)"       && case "${alpineArch##*-}" in         x86_64) ARCH='x64' OPENSSL_ARCH=linux-x86_64;;         aarch64) OPENSSL_ARCH=linux-aarch64;;         *) echo "unsupported architecture"; exit 1 ;;       esac     && export GNUPGHOME="$(mktemp -d)"     && set -ex     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do         { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||         { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done   && if [ "$ARCH" = "x64" ]; then     curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && ln -s /usr/local/bin/node /usr/local/bin/nodejs;   else     echo "Building from source"     && apk add --no-cache --virtual .build-deps-full         binutils-gold         g++         gcc         libgcc         linux-headers         make         python3         py-setuptools         rust         cargo     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xf "node-v$NODE_VERSION.tar.xz"     && cd "node-v$NODE_VERSION"     && ./configure     && make -j$(getconf _NPROCESSORS_ONLN) V=     && make install     && apk del .build-deps-full     && cd ..     && rm -Rf "node-v$NODE_VERSION"     && rm "node-v$NODE_VERSION.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt;   fi   && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;   && apk del .build-deps   && node --version   && npm --version   && rm -rf /tmp/* # buildkit
# Tue, 01 Dec 2026 00:18:52 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 01 Dec 2026 00:18:52 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 01 Dec 2026 00:18:52 GMT
CMD ["node"]
# Tue, 08 Dec 2026 20:24:57 GMT
ENV GOSU_VERSION=1.19
# Tue, 08 Dec 2026 20:24:57 GMT
RUN set -eux; 	apk add --no-cache --virtual .gosu-deps ca-certificates dpkg gnupg; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 20:24:57 GMT
RUN set -eux; 	deluser node; 	rm -rf /home/node; 	addgroup -g 1000 ghost; 	adduser -u 1000 -G ghost -h /home/ghost -s /bin/sh -H -D ghost # buildkit
# Tue, 08 Dec 2026 20:24:57 GMT
ENV GHOST_INSTALL=/home/ghost
# Tue, 08 Dec 2026 20:24:57 GMT
ENV GHOST_CONTENT=/home/ghost/content
# Tue, 08 Dec 2026 20:24:57 GMT
ENV GHOST_VERSION=6.82.0
# Tue, 08 Dec 2026 20:24:57 GMT
ENV GHOST_SOURCE=https://github.com/TryGhost/Ghost/archive/refs/tags/v6.82.0.tar.gz
# Tue, 08 Dec 2026 20:24:57 GMT
ENV GHOST_SOURCE_SHA256=d48fe2608cfcb4d31c4e883e6cae460d586e8d718c559bee067c2657f245b70c
# Tue, 08 Dec 2026 20:24:57 GMT
ENV GHOST_THEME_SOURCE_VERSION=1.7.7
# Tue, 08 Dec 2026 20:24:57 GMT
ENV GHOST_THEME_SOURCE=https://github.com/TryGhost/Source/archive/refs/tags/v1.7.7.tar.gz
# Tue, 08 Dec 2026 20:24:57 GMT
ENV GHOST_THEME_SOURCE_SHA256=cac7a6b0406a73bf62333d53a4955eed88f7ec9713abffd62a974435bd815056
# Tue, 08 Dec 2026 20:25:51 GMT
RUN set -eux; 	preBuild="$(find /root /tmp -mindepth 1 | sort)"; 	buildTmp="$(mktemp -d)"; 	mkdir "$buildTmp/home" "$buildTmp/tmp"; 	export HOME="$buildTmp/home" TMPDIR="$buildTmp/tmp" XDG_CACHE_HOME="$buildTmp/cache" XDG_DATA_HOME="$buildTmp/data" npm_config_cache="$buildTmp/npm"; 		npm install --global --prefix "$buildTmp/corepack" corepack@0.37.0; 	export PATH="$buildTmp/corepack/bin:$PATH"; 	corepack enable --install-directory "$buildTmp/corepack/bin"; 		src=/usr/src/ghost; 	mkdir -p "$src"; 	cd "$src"; 	wget -O ghost.tar.gz "$GHOST_SOURCE"; 	echo "$GHOST_SOURCE_SHA256  ghost.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file ghost.tar.gz --strip-components=1; 	rm ghost.tar.gz; 	[ "$(node -p 'require("./ghost/package.json").version')" = "$GHOST_VERSION" ]; 		themeDir='ghost/content/themes/source'; 	mkdir -p "$themeDir"; 	wget -O source.tar.gz "$GHOST_THEME_SOURCE"; 	echo "$GHOST_THEME_SOURCE_SHA256  source.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file source.tar.gz --strip-components=1 --directory "$themeDir"; 	rm source.tar.gz; 	[ "$(node -p 'require(process.argv[1]).version' "./$themeDir/package.json")" = "$GHOST_THEME_SOURCE_VERSION" ]; 		export pnpm_config_enable_global_virtual_store=false CI=true NX_NO_CLOUD=true NX_DAEMON=false NX_TUI=false HUSKY=0; 		pnpm install --frozen-lockfile --no-runtime; 		pnpm --filter-prod 'ghost^...' --recursive run build; 	pnpm --filter ghost run build:tsc; 	pnpm --filter ghost run build:assets; 	GHOST_BUILD_VERSION="$GHOST_VERSION" pnpm nx run @tryghost/admin:build; 	[ -f ghost/core/built/admin/index.html ]; 	[ -d ghost/core/built/embed-renderer ]; 		pnpm --filter ghost --config.inject-workspace-packages=true deploy --prod "$GHOST_INSTALL"; 		cd /; 	rm -rf "$src" "$buildTmp"; 		cd "$GHOST_INSTALL"; 	node scripts/prune.mts "$GHOST_INSTALL" --profile=image; 		ln -s config.production.json config.development.json; 		mv content content.orig; 	mkdir content; 	[ -f content.orig/themes/source/package.json ]; 		chown -R ghost:ghost "$GHOST_INSTALL"; 		unset HOME TMPDIR; 	newTmp="$(find /tmp -mindepth 1 -maxdepth 1 | grep -vxF "$preBuild" || :)"; 	[ -z "$newTmp" ] || rm -rf $newTmp; 	leftovers="$(find /root /tmp -mindepth 1 | grep -vxF "$preBuild" || :)"; 	if [ -n "$leftovers" ]; then echo >&2 "error: the build left files behind:"; echo >&2 "$leftovers"; exit 1; fi; 		node --version; 	gosu ghost node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Tue, 08 Dec 2026 20:25:51 GMT
ENV NODE_ENV=production
# Tue, 08 Dec 2026 20:25:51 GMT
COPY --chown=ghost:ghost config.production.json /home/ghost/ # buildkit
# Tue, 08 Dec 2026 20:25:51 GMT
RUN set -eux; 	chmod 1777 "$GHOST_CONTENT"; 	cd "$GHOST_INSTALL"; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_VERSION" ]; 	node -e 'JSON.parse(require("fs").readFileSync("config.production.json"))'; 	[ "$(readlink -f config.development.json)" = "$GHOST_INSTALL/config.production.json" ] # buildkit
# Tue, 08 Dec 2026 20:25:52 GMT
WORKDIR /home/ghost
# Tue, 08 Dec 2026 20:25:52 GMT
VOLUME [/home/ghost/content]
# Tue, 08 Dec 2026 20:25:52 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 20:25:52 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 20:25:52 GMT
EXPOSE map[2368/tcp:{}]
# Tue, 08 Dec 2026 20:25:52 GMT
CMD ["node" "index.js"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ae9428408b03347bfe6137c1f1cbad3e22a19f17db154b2aefff7d1e29407d47`  
		Last Modified: Tue, 01 Dec 2026 00:19:07 GMT  
		Size: 59.1 MB (59142696 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a40554055df01ee5ac7e87cb43526cdb0d8542d23668a0b32f1ee1a889779a9c`  
		Last Modified: Tue, 01 Dec 2026 00:19:05 GMT  
		Size: 443.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ae7a614b24d43b48a5a8508e16d3a2c1e8a84029e17bc61e840ffd79611c160`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 901.0 KB (901003 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:263645e07b63d9eed1f8eabec6bbd4a900b7dc37c5d736d51391d20380d8883d`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 934.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8b692e9013a66b1ef63e72e4a28b88602a1ca7c57a5fbf23b31b38cc8be1c2d5`  
		Last Modified: Tue, 08 Dec 2026 20:26:10 GMT  
		Size: 56.8 MB (56767270 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8844f4b10750f9b1d1003f61b221e0a766aef26446bb57c195ef087932056cc6`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 377.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:db1af3eb145e631a84e9c5aef630c44f65ad39690a8497898f1462e7faf76e87`  
		Last Modified: Tue, 08 Dec 2026 20:26:10 GMT  
		Size: 144.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:10fbf0eb0e06c31d1c702bd3d2f40731e34532109520fcd9e25f2b4d4ce13325`  
		Last Modified: Tue, 08 Dec 2026 20:26:10 GMT  
		Size: 1.8 KB (1826 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6.82-next-alpine` - unknown; unknown

```console
$ docker pull ghost@sha256:c35d70c81f34c89349b3900c9438af8a4d20b158c4eb81110ea73211fc8316d9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.6 MB (1637573 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8c2fc4b7ebe7fcabe312a0a5313babcd401084bc7bbac1aa7c080c3070dbd847`

```dockerfile
```

-	Layers:
	-	`sha256:d3e6236d617532ea0b178f36f9c0acb545e5bd57167611942c9adb9414c8ffa3`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 1.6 MB (1597419 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c3c24069efc78f96fc0f0c4b2f0c17cb27e2dccb41df0b4294bb5524a84978d9`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 40.2 KB (40154 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:6.82-next-alpine` - linux; arm64 variant v8

```console
$ docker pull ghost@sha256:940234305e2b241d3b2e4f8c45525a480661818d5c39fb25ad15a47ea8aec26c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **126.1 MB (126087140 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e35cee72700a5ade1f3c54eedf757cc0cec4472d1be559c3e46db69bb312d6b3`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","index.js"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Tue, 01 Dec 2026 01:08:09 GMT
ENV NODE_VERSION=26.14.0
# Tue, 01 Dec 2026 01:08:09 GMT
RUN addgroup -g 1000 node     && adduser -u 1000 -G node -s /bin/sh -D node     && apk add --no-cache         libatomic         libstdc++     && apk add --no-cache --virtual .build-deps         gnupg         curl     && ARCH= OPENSSL_ARCH='linux*' && alpineArch="$(apk --print-arch)"       && case "${alpineArch##*-}" in         x86_64) ARCH='x64' OPENSSL_ARCH=linux-x86_64;;         aarch64) OPENSSL_ARCH=linux-aarch64;;         *) echo "unsupported architecture"; exit 1 ;;       esac     && export GNUPGHOME="$(mktemp -d)"     && set -ex     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do         { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||         { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done   && if [ "$ARCH" = "x64" ]; then     curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && ln -s /usr/local/bin/node /usr/local/bin/nodejs;   else     echo "Building from source"     && apk add --no-cache --virtual .build-deps-full         binutils-gold         g++         gcc         libgcc         linux-headers         make         python3         py-setuptools         rust         cargo     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xf "node-v$NODE_VERSION.tar.xz"     && cd "node-v$NODE_VERSION"     && ./configure     && make -j$(getconf _NPROCESSORS_ONLN) V=     && make install     && apk del .build-deps-full     && cd ..     && rm -Rf "node-v$NODE_VERSION"     && rm "node-v$NODE_VERSION.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt;   fi   && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;   && apk del .build-deps   && node --version   && npm --version   && rm -rf /tmp/* # buildkit
# Tue, 01 Dec 2026 01:08:09 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 01 Dec 2026 01:08:09 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 01 Dec 2026 01:08:09 GMT
CMD ["node"]
# Tue, 08 Dec 2026 20:26:25 GMT
ENV GOSU_VERSION=1.19
# Tue, 08 Dec 2026 20:26:25 GMT
RUN set -eux; 	apk add --no-cache --virtual .gosu-deps ca-certificates dpkg gnupg; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 20:26:25 GMT
RUN set -eux; 	deluser node; 	rm -rf /home/node; 	addgroup -g 1000 ghost; 	adduser -u 1000 -G ghost -h /home/ghost -s /bin/sh -H -D ghost # buildkit
# Tue, 08 Dec 2026 20:26:25 GMT
ENV GHOST_INSTALL=/home/ghost
# Tue, 08 Dec 2026 20:26:25 GMT
ENV GHOST_CONTENT=/home/ghost/content
# Tue, 08 Dec 2026 20:26:25 GMT
ENV GHOST_VERSION=6.82.0
# Tue, 08 Dec 2026 20:26:25 GMT
ENV GHOST_SOURCE=https://github.com/TryGhost/Ghost/archive/refs/tags/v6.82.0.tar.gz
# Tue, 08 Dec 2026 20:26:25 GMT
ENV GHOST_SOURCE_SHA256=d48fe2608cfcb4d31c4e883e6cae460d586e8d718c559bee067c2657f245b70c
# Tue, 08 Dec 2026 20:26:25 GMT
ENV GHOST_THEME_SOURCE_VERSION=1.7.7
# Tue, 08 Dec 2026 20:26:25 GMT
ENV GHOST_THEME_SOURCE=https://github.com/TryGhost/Source/archive/refs/tags/v1.7.7.tar.gz
# Tue, 08 Dec 2026 20:26:25 GMT
ENV GHOST_THEME_SOURCE_SHA256=cac7a6b0406a73bf62333d53a4955eed88f7ec9713abffd62a974435bd815056
# Tue, 08 Dec 2026 20:27:28 GMT
RUN set -eux; 	preBuild="$(find /root /tmp -mindepth 1 | sort)"; 	buildTmp="$(mktemp -d)"; 	mkdir "$buildTmp/home" "$buildTmp/tmp"; 	export HOME="$buildTmp/home" TMPDIR="$buildTmp/tmp" XDG_CACHE_HOME="$buildTmp/cache" XDG_DATA_HOME="$buildTmp/data" npm_config_cache="$buildTmp/npm"; 		npm install --global --prefix "$buildTmp/corepack" corepack@0.37.0; 	export PATH="$buildTmp/corepack/bin:$PATH"; 	corepack enable --install-directory "$buildTmp/corepack/bin"; 		src=/usr/src/ghost; 	mkdir -p "$src"; 	cd "$src"; 	wget -O ghost.tar.gz "$GHOST_SOURCE"; 	echo "$GHOST_SOURCE_SHA256  ghost.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file ghost.tar.gz --strip-components=1; 	rm ghost.tar.gz; 	[ "$(node -p 'require("./ghost/package.json").version')" = "$GHOST_VERSION" ]; 		themeDir='ghost/content/themes/source'; 	mkdir -p "$themeDir"; 	wget -O source.tar.gz "$GHOST_THEME_SOURCE"; 	echo "$GHOST_THEME_SOURCE_SHA256  source.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file source.tar.gz --strip-components=1 --directory "$themeDir"; 	rm source.tar.gz; 	[ "$(node -p 'require(process.argv[1]).version' "./$themeDir/package.json")" = "$GHOST_THEME_SOURCE_VERSION" ]; 		export pnpm_config_enable_global_virtual_store=false CI=true NX_NO_CLOUD=true NX_DAEMON=false NX_TUI=false HUSKY=0; 		pnpm install --frozen-lockfile --no-runtime; 		pnpm --filter-prod 'ghost^...' --recursive run build; 	pnpm --filter ghost run build:tsc; 	pnpm --filter ghost run build:assets; 	GHOST_BUILD_VERSION="$GHOST_VERSION" pnpm nx run @tryghost/admin:build; 	[ -f ghost/core/built/admin/index.html ]; 	[ -d ghost/core/built/embed-renderer ]; 		pnpm --filter ghost --config.inject-workspace-packages=true deploy --prod "$GHOST_INSTALL"; 		cd /; 	rm -rf "$src" "$buildTmp"; 		cd "$GHOST_INSTALL"; 	node scripts/prune.mts "$GHOST_INSTALL" --profile=image; 		ln -s config.production.json config.development.json; 		mv content content.orig; 	mkdir content; 	[ -f content.orig/themes/source/package.json ]; 		chown -R ghost:ghost "$GHOST_INSTALL"; 		unset HOME TMPDIR; 	newTmp="$(find /tmp -mindepth 1 -maxdepth 1 | grep -vxF "$preBuild" || :)"; 	[ -z "$newTmp" ] || rm -rf $newTmp; 	leftovers="$(find /root /tmp -mindepth 1 | grep -vxF "$preBuild" || :)"; 	if [ -n "$leftovers" ]; then echo >&2 "error: the build left files behind:"; echo >&2 "$leftovers"; exit 1; fi; 		node --version; 	gosu ghost node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Tue, 08 Dec 2026 20:27:28 GMT
ENV NODE_ENV=production
# Tue, 08 Dec 2026 20:27:28 GMT
COPY --chown=ghost:ghost config.production.json /home/ghost/ # buildkit
# Tue, 08 Dec 2026 20:27:28 GMT
RUN set -eux; 	chmod 1777 "$GHOST_CONTENT"; 	cd "$GHOST_INSTALL"; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_VERSION" ]; 	node -e 'JSON.parse(require("fs").readFileSync("config.production.json"))'; 	[ "$(readlink -f config.development.json)" = "$GHOST_INSTALL/config.production.json" ] # buildkit
# Tue, 08 Dec 2026 20:27:28 GMT
WORKDIR /home/ghost
# Tue, 08 Dec 2026 20:27:28 GMT
VOLUME [/home/ghost/content]
# Tue, 08 Dec 2026 20:27:28 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 20:27:28 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 20:27:28 GMT
EXPOSE map[2368/tcp:{}]
# Tue, 08 Dec 2026 20:27:28 GMT
CMD ["node" "index.js"]
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:82f41a0d30d4fb2c37d376918dc7f5f1479968e0c4cbb1d83d24fdf37c5c0ec5`  
		Last Modified: Tue, 01 Dec 2026 01:08:27 GMT  
		Size: 63.8 MB (63796373 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed01061633b9e28173e24148976c7e694294b97a3b52888e280fa273ed9706b9`  
		Last Modified: Tue, 01 Dec 2026 01:08:25 GMT  
		Size: 444.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9a8eeadee66af4728ddba5c49b8dd08ed31e404111d4cfc926cc766dc1755d0`  
		Last Modified: Tue, 08 Dec 2026 20:27:49 GMT  
		Size: 853.8 KB (853756 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b0c8cc2fe4ef7325eb659edc1ffb369faaf9694b8d4a14ddca2b69af6afa21c9`  
		Last Modified: Tue, 08 Dec 2026 20:27:49 GMT  
		Size: 935.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3b6f36ddb3a20f4120157e05b3625e521b6973ec9c02761cf3d9925248463222`  
		Last Modified: Tue, 08 Dec 2026 20:27:51 GMT  
		Size: 57.2 MB (57242650 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3431d4e921931a05de60e8def8e2bacbbca12c5ea0ef8cf7355c76331ffef640`  
		Last Modified: Tue, 08 Dec 2026 20:27:49 GMT  
		Size: 378.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd34ed1cce3550b729576bac50565a39eee6d8f41e4e23865a336e6d734d6c36`  
		Last Modified: Tue, 08 Dec 2026 20:27:50 GMT  
		Size: 147.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2510c840bcfe4de7d4298996b57bb64bb0812bd85d34168455bd2950b05ef484`  
		Last Modified: Tue, 08 Dec 2026 20:27:51 GMT  
		Size: 1.8 KB (1830 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6.82-next-alpine` - unknown; unknown

```console
$ docker pull ghost@sha256:3b7754b37fbd9ddae844a5ea40f1d55f4a218fb6d644aa608ae944c8a18d2ea6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.6 MB (1637254 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b7e45d802138df8b439bfcd257b1cb20068365e8857685dea867726dc11895fa`

```dockerfile
```

-	Layers:
	-	`sha256:3c08ace28bee208635e2fbf8bf04d8e25c2ae822014ad89a3a4caadc7903ef35`  
		Last Modified: Tue, 08 Dec 2026 20:27:50 GMT  
		Size: 1.6 MB (1596903 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9fe56ad304011aca2eb50715fb7810ba5e06149ae250f412cf776829dccdec39`  
		Last Modified: Tue, 08 Dec 2026 20:27:49 GMT  
		Size: 40.4 KB (40351 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:6.82-next-alpine3.24`

```console
$ docker pull ghost@sha256:7d97dc6a97a23327cf49b0fb778f64f766ad3a576d6da89859a8689b009c89b5
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ghost:6.82-next-alpine3.24` - linux; amd64

```console
$ docker pull ghost@sha256:db86725ac2c821e2f47abecb6f1238e3bec46217b1aaefc27956cac5cb42bf7e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **120.7 MB (120668398 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a4a4d6ecc46ba5e8c987e091de50349d88eb393e35fdbddc077bce3cab4f32a7`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","index.js"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Tue, 01 Dec 2026 00:18:52 GMT
ENV NODE_VERSION=26.14.0
# Tue, 01 Dec 2026 00:18:52 GMT
RUN addgroup -g 1000 node     && adduser -u 1000 -G node -s /bin/sh -D node     && apk add --no-cache         libatomic         libstdc++     && apk add --no-cache --virtual .build-deps         gnupg         curl     && ARCH= OPENSSL_ARCH='linux*' && alpineArch="$(apk --print-arch)"       && case "${alpineArch##*-}" in         x86_64) ARCH='x64' OPENSSL_ARCH=linux-x86_64;;         aarch64) OPENSSL_ARCH=linux-aarch64;;         *) echo "unsupported architecture"; exit 1 ;;       esac     && export GNUPGHOME="$(mktemp -d)"     && set -ex     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do         { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||         { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done   && if [ "$ARCH" = "x64" ]; then     curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && ln -s /usr/local/bin/node /usr/local/bin/nodejs;   else     echo "Building from source"     && apk add --no-cache --virtual .build-deps-full         binutils-gold         g++         gcc         libgcc         linux-headers         make         python3         py-setuptools         rust         cargo     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xf "node-v$NODE_VERSION.tar.xz"     && cd "node-v$NODE_VERSION"     && ./configure     && make -j$(getconf _NPROCESSORS_ONLN) V=     && make install     && apk del .build-deps-full     && cd ..     && rm -Rf "node-v$NODE_VERSION"     && rm "node-v$NODE_VERSION.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt;   fi   && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;   && apk del .build-deps   && node --version   && npm --version   && rm -rf /tmp/* # buildkit
# Tue, 01 Dec 2026 00:18:52 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 01 Dec 2026 00:18:52 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 01 Dec 2026 00:18:52 GMT
CMD ["node"]
# Tue, 08 Dec 2026 20:24:57 GMT
ENV GOSU_VERSION=1.19
# Tue, 08 Dec 2026 20:24:57 GMT
RUN set -eux; 	apk add --no-cache --virtual .gosu-deps ca-certificates dpkg gnupg; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 20:24:57 GMT
RUN set -eux; 	deluser node; 	rm -rf /home/node; 	addgroup -g 1000 ghost; 	adduser -u 1000 -G ghost -h /home/ghost -s /bin/sh -H -D ghost # buildkit
# Tue, 08 Dec 2026 20:24:57 GMT
ENV GHOST_INSTALL=/home/ghost
# Tue, 08 Dec 2026 20:24:57 GMT
ENV GHOST_CONTENT=/home/ghost/content
# Tue, 08 Dec 2026 20:24:57 GMT
ENV GHOST_VERSION=6.82.0
# Tue, 08 Dec 2026 20:24:57 GMT
ENV GHOST_SOURCE=https://github.com/TryGhost/Ghost/archive/refs/tags/v6.82.0.tar.gz
# Tue, 08 Dec 2026 20:24:57 GMT
ENV GHOST_SOURCE_SHA256=d48fe2608cfcb4d31c4e883e6cae460d586e8d718c559bee067c2657f245b70c
# Tue, 08 Dec 2026 20:24:57 GMT
ENV GHOST_THEME_SOURCE_VERSION=1.7.7
# Tue, 08 Dec 2026 20:24:57 GMT
ENV GHOST_THEME_SOURCE=https://github.com/TryGhost/Source/archive/refs/tags/v1.7.7.tar.gz
# Tue, 08 Dec 2026 20:24:57 GMT
ENV GHOST_THEME_SOURCE_SHA256=cac7a6b0406a73bf62333d53a4955eed88f7ec9713abffd62a974435bd815056
# Tue, 08 Dec 2026 20:25:51 GMT
RUN set -eux; 	preBuild="$(find /root /tmp -mindepth 1 | sort)"; 	buildTmp="$(mktemp -d)"; 	mkdir "$buildTmp/home" "$buildTmp/tmp"; 	export HOME="$buildTmp/home" TMPDIR="$buildTmp/tmp" XDG_CACHE_HOME="$buildTmp/cache" XDG_DATA_HOME="$buildTmp/data" npm_config_cache="$buildTmp/npm"; 		npm install --global --prefix "$buildTmp/corepack" corepack@0.37.0; 	export PATH="$buildTmp/corepack/bin:$PATH"; 	corepack enable --install-directory "$buildTmp/corepack/bin"; 		src=/usr/src/ghost; 	mkdir -p "$src"; 	cd "$src"; 	wget -O ghost.tar.gz "$GHOST_SOURCE"; 	echo "$GHOST_SOURCE_SHA256  ghost.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file ghost.tar.gz --strip-components=1; 	rm ghost.tar.gz; 	[ "$(node -p 'require("./ghost/package.json").version')" = "$GHOST_VERSION" ]; 		themeDir='ghost/content/themes/source'; 	mkdir -p "$themeDir"; 	wget -O source.tar.gz "$GHOST_THEME_SOURCE"; 	echo "$GHOST_THEME_SOURCE_SHA256  source.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file source.tar.gz --strip-components=1 --directory "$themeDir"; 	rm source.tar.gz; 	[ "$(node -p 'require(process.argv[1]).version' "./$themeDir/package.json")" = "$GHOST_THEME_SOURCE_VERSION" ]; 		export pnpm_config_enable_global_virtual_store=false CI=true NX_NO_CLOUD=true NX_DAEMON=false NX_TUI=false HUSKY=0; 		pnpm install --frozen-lockfile --no-runtime; 		pnpm --filter-prod 'ghost^...' --recursive run build; 	pnpm --filter ghost run build:tsc; 	pnpm --filter ghost run build:assets; 	GHOST_BUILD_VERSION="$GHOST_VERSION" pnpm nx run @tryghost/admin:build; 	[ -f ghost/core/built/admin/index.html ]; 	[ -d ghost/core/built/embed-renderer ]; 		pnpm --filter ghost --config.inject-workspace-packages=true deploy --prod "$GHOST_INSTALL"; 		cd /; 	rm -rf "$src" "$buildTmp"; 		cd "$GHOST_INSTALL"; 	node scripts/prune.mts "$GHOST_INSTALL" --profile=image; 		ln -s config.production.json config.development.json; 		mv content content.orig; 	mkdir content; 	[ -f content.orig/themes/source/package.json ]; 		chown -R ghost:ghost "$GHOST_INSTALL"; 		unset HOME TMPDIR; 	newTmp="$(find /tmp -mindepth 1 -maxdepth 1 | grep -vxF "$preBuild" || :)"; 	[ -z "$newTmp" ] || rm -rf $newTmp; 	leftovers="$(find /root /tmp -mindepth 1 | grep -vxF "$preBuild" || :)"; 	if [ -n "$leftovers" ]; then echo >&2 "error: the build left files behind:"; echo >&2 "$leftovers"; exit 1; fi; 		node --version; 	gosu ghost node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Tue, 08 Dec 2026 20:25:51 GMT
ENV NODE_ENV=production
# Tue, 08 Dec 2026 20:25:51 GMT
COPY --chown=ghost:ghost config.production.json /home/ghost/ # buildkit
# Tue, 08 Dec 2026 20:25:51 GMT
RUN set -eux; 	chmod 1777 "$GHOST_CONTENT"; 	cd "$GHOST_INSTALL"; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_VERSION" ]; 	node -e 'JSON.parse(require("fs").readFileSync("config.production.json"))'; 	[ "$(readlink -f config.development.json)" = "$GHOST_INSTALL/config.production.json" ] # buildkit
# Tue, 08 Dec 2026 20:25:52 GMT
WORKDIR /home/ghost
# Tue, 08 Dec 2026 20:25:52 GMT
VOLUME [/home/ghost/content]
# Tue, 08 Dec 2026 20:25:52 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 20:25:52 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 20:25:52 GMT
EXPOSE map[2368/tcp:{}]
# Tue, 08 Dec 2026 20:25:52 GMT
CMD ["node" "index.js"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ae9428408b03347bfe6137c1f1cbad3e22a19f17db154b2aefff7d1e29407d47`  
		Last Modified: Tue, 01 Dec 2026 00:19:07 GMT  
		Size: 59.1 MB (59142696 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a40554055df01ee5ac7e87cb43526cdb0d8542d23668a0b32f1ee1a889779a9c`  
		Last Modified: Tue, 01 Dec 2026 00:19:05 GMT  
		Size: 443.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ae7a614b24d43b48a5a8508e16d3a2c1e8a84029e17bc61e840ffd79611c160`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 901.0 KB (901003 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:263645e07b63d9eed1f8eabec6bbd4a900b7dc37c5d736d51391d20380d8883d`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 934.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8b692e9013a66b1ef63e72e4a28b88602a1ca7c57a5fbf23b31b38cc8be1c2d5`  
		Last Modified: Tue, 08 Dec 2026 20:26:10 GMT  
		Size: 56.8 MB (56767270 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8844f4b10750f9b1d1003f61b221e0a766aef26446bb57c195ef087932056cc6`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 377.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:db1af3eb145e631a84e9c5aef630c44f65ad39690a8497898f1462e7faf76e87`  
		Last Modified: Tue, 08 Dec 2026 20:26:10 GMT  
		Size: 144.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:10fbf0eb0e06c31d1c702bd3d2f40731e34532109520fcd9e25f2b4d4ce13325`  
		Last Modified: Tue, 08 Dec 2026 20:26:10 GMT  
		Size: 1.8 KB (1826 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6.82-next-alpine3.24` - unknown; unknown

```console
$ docker pull ghost@sha256:c35d70c81f34c89349b3900c9438af8a4d20b158c4eb81110ea73211fc8316d9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.6 MB (1637573 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8c2fc4b7ebe7fcabe312a0a5313babcd401084bc7bbac1aa7c080c3070dbd847`

```dockerfile
```

-	Layers:
	-	`sha256:d3e6236d617532ea0b178f36f9c0acb545e5bd57167611942c9adb9414c8ffa3`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 1.6 MB (1597419 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c3c24069efc78f96fc0f0c4b2f0c17cb27e2dccb41df0b4294bb5524a84978d9`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 40.2 KB (40154 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:6.82-next-alpine3.24` - linux; arm64 variant v8

```console
$ docker pull ghost@sha256:940234305e2b241d3b2e4f8c45525a480661818d5c39fb25ad15a47ea8aec26c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **126.1 MB (126087140 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e35cee72700a5ade1f3c54eedf757cc0cec4472d1be559c3e46db69bb312d6b3`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","index.js"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Tue, 01 Dec 2026 01:08:09 GMT
ENV NODE_VERSION=26.14.0
# Tue, 01 Dec 2026 01:08:09 GMT
RUN addgroup -g 1000 node     && adduser -u 1000 -G node -s /bin/sh -D node     && apk add --no-cache         libatomic         libstdc++     && apk add --no-cache --virtual .build-deps         gnupg         curl     && ARCH= OPENSSL_ARCH='linux*' && alpineArch="$(apk --print-arch)"       && case "${alpineArch##*-}" in         x86_64) ARCH='x64' OPENSSL_ARCH=linux-x86_64;;         aarch64) OPENSSL_ARCH=linux-aarch64;;         *) echo "unsupported architecture"; exit 1 ;;       esac     && export GNUPGHOME="$(mktemp -d)"     && set -ex     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do         { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||         { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done   && if [ "$ARCH" = "x64" ]; then     curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && ln -s /usr/local/bin/node /usr/local/bin/nodejs;   else     echo "Building from source"     && apk add --no-cache --virtual .build-deps-full         binutils-gold         g++         gcc         libgcc         linux-headers         make         python3         py-setuptools         rust         cargo     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xf "node-v$NODE_VERSION.tar.xz"     && cd "node-v$NODE_VERSION"     && ./configure     && make -j$(getconf _NPROCESSORS_ONLN) V=     && make install     && apk del .build-deps-full     && cd ..     && rm -Rf "node-v$NODE_VERSION"     && rm "node-v$NODE_VERSION.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt;   fi   && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;   && apk del .build-deps   && node --version   && npm --version   && rm -rf /tmp/* # buildkit
# Tue, 01 Dec 2026 01:08:09 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 01 Dec 2026 01:08:09 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 01 Dec 2026 01:08:09 GMT
CMD ["node"]
# Tue, 08 Dec 2026 20:26:25 GMT
ENV GOSU_VERSION=1.19
# Tue, 08 Dec 2026 20:26:25 GMT
RUN set -eux; 	apk add --no-cache --virtual .gosu-deps ca-certificates dpkg gnupg; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 20:26:25 GMT
RUN set -eux; 	deluser node; 	rm -rf /home/node; 	addgroup -g 1000 ghost; 	adduser -u 1000 -G ghost -h /home/ghost -s /bin/sh -H -D ghost # buildkit
# Tue, 08 Dec 2026 20:26:25 GMT
ENV GHOST_INSTALL=/home/ghost
# Tue, 08 Dec 2026 20:26:25 GMT
ENV GHOST_CONTENT=/home/ghost/content
# Tue, 08 Dec 2026 20:26:25 GMT
ENV GHOST_VERSION=6.82.0
# Tue, 08 Dec 2026 20:26:25 GMT
ENV GHOST_SOURCE=https://github.com/TryGhost/Ghost/archive/refs/tags/v6.82.0.tar.gz
# Tue, 08 Dec 2026 20:26:25 GMT
ENV GHOST_SOURCE_SHA256=d48fe2608cfcb4d31c4e883e6cae460d586e8d718c559bee067c2657f245b70c
# Tue, 08 Dec 2026 20:26:25 GMT
ENV GHOST_THEME_SOURCE_VERSION=1.7.7
# Tue, 08 Dec 2026 20:26:25 GMT
ENV GHOST_THEME_SOURCE=https://github.com/TryGhost/Source/archive/refs/tags/v1.7.7.tar.gz
# Tue, 08 Dec 2026 20:26:25 GMT
ENV GHOST_THEME_SOURCE_SHA256=cac7a6b0406a73bf62333d53a4955eed88f7ec9713abffd62a974435bd815056
# Tue, 08 Dec 2026 20:27:28 GMT
RUN set -eux; 	preBuild="$(find /root /tmp -mindepth 1 | sort)"; 	buildTmp="$(mktemp -d)"; 	mkdir "$buildTmp/home" "$buildTmp/tmp"; 	export HOME="$buildTmp/home" TMPDIR="$buildTmp/tmp" XDG_CACHE_HOME="$buildTmp/cache" XDG_DATA_HOME="$buildTmp/data" npm_config_cache="$buildTmp/npm"; 		npm install --global --prefix "$buildTmp/corepack" corepack@0.37.0; 	export PATH="$buildTmp/corepack/bin:$PATH"; 	corepack enable --install-directory "$buildTmp/corepack/bin"; 		src=/usr/src/ghost; 	mkdir -p "$src"; 	cd "$src"; 	wget -O ghost.tar.gz "$GHOST_SOURCE"; 	echo "$GHOST_SOURCE_SHA256  ghost.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file ghost.tar.gz --strip-components=1; 	rm ghost.tar.gz; 	[ "$(node -p 'require("./ghost/package.json").version')" = "$GHOST_VERSION" ]; 		themeDir='ghost/content/themes/source'; 	mkdir -p "$themeDir"; 	wget -O source.tar.gz "$GHOST_THEME_SOURCE"; 	echo "$GHOST_THEME_SOURCE_SHA256  source.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file source.tar.gz --strip-components=1 --directory "$themeDir"; 	rm source.tar.gz; 	[ "$(node -p 'require(process.argv[1]).version' "./$themeDir/package.json")" = "$GHOST_THEME_SOURCE_VERSION" ]; 		export pnpm_config_enable_global_virtual_store=false CI=true NX_NO_CLOUD=true NX_DAEMON=false NX_TUI=false HUSKY=0; 		pnpm install --frozen-lockfile --no-runtime; 		pnpm --filter-prod 'ghost^...' --recursive run build; 	pnpm --filter ghost run build:tsc; 	pnpm --filter ghost run build:assets; 	GHOST_BUILD_VERSION="$GHOST_VERSION" pnpm nx run @tryghost/admin:build; 	[ -f ghost/core/built/admin/index.html ]; 	[ -d ghost/core/built/embed-renderer ]; 		pnpm --filter ghost --config.inject-workspace-packages=true deploy --prod "$GHOST_INSTALL"; 		cd /; 	rm -rf "$src" "$buildTmp"; 		cd "$GHOST_INSTALL"; 	node scripts/prune.mts "$GHOST_INSTALL" --profile=image; 		ln -s config.production.json config.development.json; 		mv content content.orig; 	mkdir content; 	[ -f content.orig/themes/source/package.json ]; 		chown -R ghost:ghost "$GHOST_INSTALL"; 		unset HOME TMPDIR; 	newTmp="$(find /tmp -mindepth 1 -maxdepth 1 | grep -vxF "$preBuild" || :)"; 	[ -z "$newTmp" ] || rm -rf $newTmp; 	leftovers="$(find /root /tmp -mindepth 1 | grep -vxF "$preBuild" || :)"; 	if [ -n "$leftovers" ]; then echo >&2 "error: the build left files behind:"; echo >&2 "$leftovers"; exit 1; fi; 		node --version; 	gosu ghost node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Tue, 08 Dec 2026 20:27:28 GMT
ENV NODE_ENV=production
# Tue, 08 Dec 2026 20:27:28 GMT
COPY --chown=ghost:ghost config.production.json /home/ghost/ # buildkit
# Tue, 08 Dec 2026 20:27:28 GMT
RUN set -eux; 	chmod 1777 "$GHOST_CONTENT"; 	cd "$GHOST_INSTALL"; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_VERSION" ]; 	node -e 'JSON.parse(require("fs").readFileSync("config.production.json"))'; 	[ "$(readlink -f config.development.json)" = "$GHOST_INSTALL/config.production.json" ] # buildkit
# Tue, 08 Dec 2026 20:27:28 GMT
WORKDIR /home/ghost
# Tue, 08 Dec 2026 20:27:28 GMT
VOLUME [/home/ghost/content]
# Tue, 08 Dec 2026 20:27:28 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 20:27:28 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 20:27:28 GMT
EXPOSE map[2368/tcp:{}]
# Tue, 08 Dec 2026 20:27:28 GMT
CMD ["node" "index.js"]
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:82f41a0d30d4fb2c37d376918dc7f5f1479968e0c4cbb1d83d24fdf37c5c0ec5`  
		Last Modified: Tue, 01 Dec 2026 01:08:27 GMT  
		Size: 63.8 MB (63796373 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed01061633b9e28173e24148976c7e694294b97a3b52888e280fa273ed9706b9`  
		Last Modified: Tue, 01 Dec 2026 01:08:25 GMT  
		Size: 444.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9a8eeadee66af4728ddba5c49b8dd08ed31e404111d4cfc926cc766dc1755d0`  
		Last Modified: Tue, 08 Dec 2026 20:27:49 GMT  
		Size: 853.8 KB (853756 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b0c8cc2fe4ef7325eb659edc1ffb369faaf9694b8d4a14ddca2b69af6afa21c9`  
		Last Modified: Tue, 08 Dec 2026 20:27:49 GMT  
		Size: 935.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3b6f36ddb3a20f4120157e05b3625e521b6973ec9c02761cf3d9925248463222`  
		Last Modified: Tue, 08 Dec 2026 20:27:51 GMT  
		Size: 57.2 MB (57242650 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3431d4e921931a05de60e8def8e2bacbbca12c5ea0ef8cf7355c76331ffef640`  
		Last Modified: Tue, 08 Dec 2026 20:27:49 GMT  
		Size: 378.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd34ed1cce3550b729576bac50565a39eee6d8f41e4e23865a336e6d734d6c36`  
		Last Modified: Tue, 08 Dec 2026 20:27:50 GMT  
		Size: 147.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2510c840bcfe4de7d4298996b57bb64bb0812bd85d34168455bd2950b05ef484`  
		Last Modified: Tue, 08 Dec 2026 20:27:51 GMT  
		Size: 1.8 KB (1830 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6.82-next-alpine3.24` - unknown; unknown

```console
$ docker pull ghost@sha256:3b7754b37fbd9ddae844a5ea40f1d55f4a218fb6d644aa608ae944c8a18d2ea6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.6 MB (1637254 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b7e45d802138df8b439bfcd257b1cb20068365e8857685dea867726dc11895fa`

```dockerfile
```

-	Layers:
	-	`sha256:3c08ace28bee208635e2fbf8bf04d8e25c2ae822014ad89a3a4caadc7903ef35`  
		Last Modified: Tue, 08 Dec 2026 20:27:50 GMT  
		Size: 1.6 MB (1596903 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9fe56ad304011aca2eb50715fb7810ba5e06149ae250f412cf776829dccdec39`  
		Last Modified: Tue, 08 Dec 2026 20:27:49 GMT  
		Size: 40.4 KB (40351 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:6.82-next-trixie`

```console
$ docker pull ghost@sha256:335d35172f34f222261b5bef2d01aea7751554d119039c50abfd263e916b639c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ghost:6.82-next-trixie` - linux; amd64

```console
$ docker pull ghost@sha256:700e0038070b43c9f00c3102c2ded3586b63efce7857110211cf59436cf6abc7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **148.7 MB (148703219 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c8cc445df0af16fdee794c4d59c6c090c1da589357ca9c660ffd7c76e384ae1a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Tue, 01 Dec 2026 00:19:38 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Tue, 01 Dec 2026 00:20:00 GMT
ENV NODE_VERSION=26.14.0
# Tue, 01 Dec 2026 00:20:00 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       s390x) ARCH='s390x' OPENSSL_ARCH='linux*-s390x';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Tue, 01 Dec 2026 00:20:00 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 01 Dec 2026 00:20:00 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 01 Dec 2026 00:20:00 GMT
CMD ["node"]
# Tue, 08 Dec 2026 20:24:47 GMT
ENV GOSU_VERSION=1.19
# Tue, 08 Dec 2026 20:24:47 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-mark manual ca-certificates > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 20:24:47 GMT
RUN set -eux; 	deluser node; 	rm -rf /home/node; 	groupadd --gid 1000 ghost; 	useradd --uid 1000 --gid 1000 --home-dir /home/ghost --no-create-home --shell /bin/bash ghost # buildkit
# Tue, 08 Dec 2026 20:24:47 GMT
ENV GHOST_INSTALL=/home/ghost
# Tue, 08 Dec 2026 20:24:47 GMT
ENV GHOST_CONTENT=/home/ghost/content
# Tue, 08 Dec 2026 20:24:47 GMT
ENV GHOST_VERSION=6.82.0
# Tue, 08 Dec 2026 20:24:47 GMT
ENV GHOST_SOURCE=https://github.com/TryGhost/Ghost/archive/refs/tags/v6.82.0.tar.gz
# Tue, 08 Dec 2026 20:24:47 GMT
ENV GHOST_SOURCE_SHA256=d48fe2608cfcb4d31c4e883e6cae460d586e8d718c559bee067c2657f245b70c
# Tue, 08 Dec 2026 20:24:47 GMT
ENV GHOST_THEME_SOURCE_VERSION=1.7.7
# Tue, 08 Dec 2026 20:24:47 GMT
ENV GHOST_THEME_SOURCE=https://github.com/TryGhost/Source/archive/refs/tags/v1.7.7.tar.gz
# Tue, 08 Dec 2026 20:24:47 GMT
ENV GHOST_THEME_SOURCE_SHA256=cac7a6b0406a73bf62333d53a4955eed88f7ec9713abffd62a974435bd815056
# Tue, 08 Dec 2026 20:25:48 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates wget; 		preBuild="$(find /root /tmp -mindepth 1 | sort)"; 	buildTmp="$(mktemp -d)"; 	mkdir "$buildTmp/home" "$buildTmp/tmp"; 	export HOME="$buildTmp/home" TMPDIR="$buildTmp/tmp" XDG_CACHE_HOME="$buildTmp/cache" XDG_DATA_HOME="$buildTmp/data" npm_config_cache="$buildTmp/npm"; 		npm install --global --prefix "$buildTmp/corepack" corepack@0.37.0; 	export PATH="$buildTmp/corepack/bin:$PATH"; 	corepack enable --install-directory "$buildTmp/corepack/bin"; 		src=/usr/src/ghost; 	mkdir -p "$src"; 	cd "$src"; 	wget -O ghost.tar.gz "$GHOST_SOURCE"; 	echo "$GHOST_SOURCE_SHA256  ghost.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file ghost.tar.gz --strip-components=1; 	rm ghost.tar.gz; 	[ "$(node -p 'require("./ghost/package.json").version')" = "$GHOST_VERSION" ]; 		themeDir='ghost/content/themes/source'; 	mkdir -p "$themeDir"; 	wget -O source.tar.gz "$GHOST_THEME_SOURCE"; 	echo "$GHOST_THEME_SOURCE_SHA256  source.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file source.tar.gz --strip-components=1 --directory "$themeDir"; 	rm source.tar.gz; 	[ "$(node -p 'require(process.argv[1]).version' "./$themeDir/package.json")" = "$GHOST_THEME_SOURCE_VERSION" ]; 		export pnpm_config_enable_global_virtual_store=false CI=true NX_NO_CLOUD=true NX_DAEMON=false NX_TUI=false HUSKY=0; 		pnpm install --frozen-lockfile --no-runtime; 		pnpm --filter-prod 'ghost^...' --recursive run build; 	pnpm --filter ghost run build:tsc; 	pnpm --filter ghost run build:assets; 	GHOST_BUILD_VERSION="$GHOST_VERSION" pnpm nx run @tryghost/admin:build; 	[ -f ghost/core/built/admin/index.html ]; 	[ -d ghost/core/built/embed-renderer ]; 		pnpm --filter ghost --config.inject-workspace-packages=true deploy --prod "$GHOST_INSTALL"; 		cd /; 	rm -rf "$src" "$buildTmp"; 		cd "$GHOST_INSTALL"; 	node scripts/prune.mts "$GHOST_INSTALL" --profile=image; 		ln -s config.production.json config.development.json; 		mv content content.orig; 	mkdir content; 	[ -f content.orig/themes/source/package.json ]; 		chown -R ghost:ghost "$GHOST_INSTALL"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		unset HOME TMPDIR; 	newTmp="$(find /tmp -mindepth 1 -maxdepth 1 | grep -vxF "$preBuild" || :)"; 	[ -z "$newTmp" ] || rm -rf $newTmp; 	leftovers="$(find /root /tmp -mindepth 1 | grep -vxF "$preBuild" || :)"; 	if [ -n "$leftovers" ]; then echo >&2 "error: the build left files behind:"; echo >&2 "$leftovers"; exit 1; fi; 		node --version; 	gosu ghost node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Tue, 08 Dec 2026 20:25:48 GMT
ENV NODE_ENV=production
# Tue, 08 Dec 2026 20:25:48 GMT
COPY --chown=ghost:ghost config.production.json /home/ghost/ # buildkit
# Tue, 08 Dec 2026 20:25:49 GMT
RUN set -eux; 	chmod 1777 "$GHOST_CONTENT"; 	cd "$GHOST_INSTALL"; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_VERSION" ]; 	node -e 'JSON.parse(require("fs").readFileSync("config.production.json"))'; 	[ "$(readlink -f config.development.json)" = "$GHOST_INSTALL/config.production.json" ] # buildkit
# Tue, 08 Dec 2026 20:25:49 GMT
WORKDIR /home/ghost
# Tue, 08 Dec 2026 20:25:49 GMT
VOLUME [/home/ghost/content]
# Tue, 08 Dec 2026 20:25:49 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 20:25:49 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 20:25:49 GMT
EXPOSE map[2368/tcp:{}]
# Tue, 08 Dec 2026 20:25:49 GMT
CMD ["node" "index.js"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2cb86a4eb5284ec72da809ad977e4d13686f0966363c99464bf9139cc327d11b`  
		Last Modified: Tue, 01 Dec 2026 00:20:15 GMT  
		Size: 3.3 KB (3305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79c0f528fa703486624b632f3e0029a5cc32ac4af417a77eda368d42b9284577`  
		Last Modified: Tue, 01 Dec 2026 00:20:17 GMT  
		Size: 56.9 MB (56918157 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a09c8d128be6c84ebc2b6c36ff70b00dea548a447cf039f9b777a805444dd2a1`  
		Last Modified: Tue, 01 Dec 2026 00:20:15 GMT  
		Size: 447.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9a71eb21e97c1c5929c3063f3fd54c24bcbb0d34d349ae42cd904ee8aa216847`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 5.1 MB (5051845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fcd9c641bea7e1381cf5fdeda74d98f0961661bd94a71e1dba8805e19b2b8b1e`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 1.2 KB (1242 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ff539f1d52a16fe54cd7630f81a7e17d4351f201ad1c36f242213ef63d98cc9`  
		Last Modified: Tue, 08 Dec 2026 20:26:11 GMT  
		Size: 56.9 MB (56883654 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a255b44bc1d9242950fda9b4d1e770324614fe75b0480d6beb0d7cfb86ece09`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 379.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:810382727b913c8b1cb1503bc69d17042cdbb830adf0589807d7328507e45cdd`  
		Last Modified: Tue, 08 Dec 2026 20:26:10 GMT  
		Size: 147.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:17aa05fbec53c9baa2e91f80d274d7dd0377f2e0c5b3e08621194080cd5e8ae4`  
		Last Modified: Tue, 08 Dec 2026 20:26:11 GMT  
		Size: 1.8 KB (1829 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6.82-next-trixie` - unknown; unknown

```console
$ docker pull ghost@sha256:c3a2020bc125723dda325c316cde983ca02a7069d4c563535395b1ca8c0646db
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3664128 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7d4e1567ee12aef6718eb894c2bea837cd83e86c72af0428259bd07713f332df`

```dockerfile
```

-	Layers:
	-	`sha256:06099b9ba7131e17f5836ebd7b5733a042f43fa1fbfee5078f9f68c75055fe3d`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 3.6 MB (3620127 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:89dc135f7cf2f94265051279604b8667f7b880f3ce7d73433564d847e693d45e`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 44.0 KB (44001 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:6.82-next-trixie` - linux; arm64 variant v8

```console
$ docker pull ghost@sha256:a32796e774f0cb6d4cc3a65c7fa79241f289f36cbf7dfaf1a40de6d2a72f449b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **149.2 MB (149155015 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8e5eba44cadcf1d51c2f8c06cc670b62950554559d2bf74dd183778997ef016a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Tue, 01 Dec 2026 00:19:19 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Tue, 01 Dec 2026 00:19:43 GMT
ENV NODE_VERSION=26.14.0
# Tue, 01 Dec 2026 00:19:43 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       s390x) ARCH='s390x' OPENSSL_ARCH='linux*-s390x';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Tue, 01 Dec 2026 00:19:43 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 01 Dec 2026 00:19:43 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 01 Dec 2026 00:19:43 GMT
CMD ["node"]
# Tue, 08 Dec 2026 20:26:36 GMT
ENV GOSU_VERSION=1.19
# Tue, 08 Dec 2026 20:26:36 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-mark manual ca-certificates > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 20:26:37 GMT
RUN set -eux; 	deluser node; 	rm -rf /home/node; 	groupadd --gid 1000 ghost; 	useradd --uid 1000 --gid 1000 --home-dir /home/ghost --no-create-home --shell /bin/bash ghost # buildkit
# Tue, 08 Dec 2026 20:26:37 GMT
ENV GHOST_INSTALL=/home/ghost
# Tue, 08 Dec 2026 20:26:37 GMT
ENV GHOST_CONTENT=/home/ghost/content
# Tue, 08 Dec 2026 20:26:37 GMT
ENV GHOST_VERSION=6.82.0
# Tue, 08 Dec 2026 20:26:37 GMT
ENV GHOST_SOURCE=https://github.com/TryGhost/Ghost/archive/refs/tags/v6.82.0.tar.gz
# Tue, 08 Dec 2026 20:26:37 GMT
ENV GHOST_SOURCE_SHA256=d48fe2608cfcb4d31c4e883e6cae460d586e8d718c559bee067c2657f245b70c
# Tue, 08 Dec 2026 20:26:37 GMT
ENV GHOST_THEME_SOURCE_VERSION=1.7.7
# Tue, 08 Dec 2026 20:26:37 GMT
ENV GHOST_THEME_SOURCE=https://github.com/TryGhost/Source/archive/refs/tags/v1.7.7.tar.gz
# Tue, 08 Dec 2026 20:26:37 GMT
ENV GHOST_THEME_SOURCE_SHA256=cac7a6b0406a73bf62333d53a4955eed88f7ec9713abffd62a974435bd815056
# Tue, 08 Dec 2026 20:27:40 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates wget; 		preBuild="$(find /root /tmp -mindepth 1 | sort)"; 	buildTmp="$(mktemp -d)"; 	mkdir "$buildTmp/home" "$buildTmp/tmp"; 	export HOME="$buildTmp/home" TMPDIR="$buildTmp/tmp" XDG_CACHE_HOME="$buildTmp/cache" XDG_DATA_HOME="$buildTmp/data" npm_config_cache="$buildTmp/npm"; 		npm install --global --prefix "$buildTmp/corepack" corepack@0.37.0; 	export PATH="$buildTmp/corepack/bin:$PATH"; 	corepack enable --install-directory "$buildTmp/corepack/bin"; 		src=/usr/src/ghost; 	mkdir -p "$src"; 	cd "$src"; 	wget -O ghost.tar.gz "$GHOST_SOURCE"; 	echo "$GHOST_SOURCE_SHA256  ghost.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file ghost.tar.gz --strip-components=1; 	rm ghost.tar.gz; 	[ "$(node -p 'require("./ghost/package.json").version')" = "$GHOST_VERSION" ]; 		themeDir='ghost/content/themes/source'; 	mkdir -p "$themeDir"; 	wget -O source.tar.gz "$GHOST_THEME_SOURCE"; 	echo "$GHOST_THEME_SOURCE_SHA256  source.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file source.tar.gz --strip-components=1 --directory "$themeDir"; 	rm source.tar.gz; 	[ "$(node -p 'require(process.argv[1]).version' "./$themeDir/package.json")" = "$GHOST_THEME_SOURCE_VERSION" ]; 		export pnpm_config_enable_global_virtual_store=false CI=true NX_NO_CLOUD=true NX_DAEMON=false NX_TUI=false HUSKY=0; 		pnpm install --frozen-lockfile --no-runtime; 		pnpm --filter-prod 'ghost^...' --recursive run build; 	pnpm --filter ghost run build:tsc; 	pnpm --filter ghost run build:assets; 	GHOST_BUILD_VERSION="$GHOST_VERSION" pnpm nx run @tryghost/admin:build; 	[ -f ghost/core/built/admin/index.html ]; 	[ -d ghost/core/built/embed-renderer ]; 		pnpm --filter ghost --config.inject-workspace-packages=true deploy --prod "$GHOST_INSTALL"; 		cd /; 	rm -rf "$src" "$buildTmp"; 		cd "$GHOST_INSTALL"; 	node scripts/prune.mts "$GHOST_INSTALL" --profile=image; 		ln -s config.production.json config.development.json; 		mv content content.orig; 	mkdir content; 	[ -f content.orig/themes/source/package.json ]; 		chown -R ghost:ghost "$GHOST_INSTALL"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		unset HOME TMPDIR; 	newTmp="$(find /tmp -mindepth 1 -maxdepth 1 | grep -vxF "$preBuild" || :)"; 	[ -z "$newTmp" ] || rm -rf $newTmp; 	leftovers="$(find /root /tmp -mindepth 1 | grep -vxF "$preBuild" || :)"; 	if [ -n "$leftovers" ]; then echo >&2 "error: the build left files behind:"; echo >&2 "$leftovers"; exit 1; fi; 		node --version; 	gosu ghost node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Tue, 08 Dec 2026 20:27:40 GMT
ENV NODE_ENV=production
# Tue, 08 Dec 2026 20:27:40 GMT
COPY --chown=ghost:ghost config.production.json /home/ghost/ # buildkit
# Tue, 08 Dec 2026 20:27:40 GMT
RUN set -eux; 	chmod 1777 "$GHOST_CONTENT"; 	cd "$GHOST_INSTALL"; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_VERSION" ]; 	node -e 'JSON.parse(require("fs").readFileSync("config.production.json"))'; 	[ "$(readlink -f config.development.json)" = "$GHOST_INSTALL/config.production.json" ] # buildkit
# Tue, 08 Dec 2026 20:27:40 GMT
WORKDIR /home/ghost
# Tue, 08 Dec 2026 20:27:40 GMT
VOLUME [/home/ghost/content]
# Tue, 08 Dec 2026 20:27:40 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 20:27:40 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 20:27:40 GMT
EXPOSE map[2368/tcp:{}]
# Tue, 08 Dec 2026 20:27:40 GMT
CMD ["node" "index.js"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:05f189f030f5abacf831d8639b56e84bbdcf20fb84bae5ed0445659f03c7f90e`  
		Last Modified: Tue, 01 Dec 2026 00:20:00 GMT  
		Size: 3.3 KB (3308 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79acb826898ffaeb4849920518c87d9b727c4483db40d3751741fb815d8e6d36`  
		Last Modified: Tue, 01 Dec 2026 00:20:02 GMT  
		Size: 56.5 MB (56451698 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4ab6a07618aa405e652bfd11b9ac70f2977fdec60132c4e1124f1a774399ae33`  
		Last Modified: Tue, 01 Dec 2026 00:20:00 GMT  
		Size: 448.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3ab5e033191ec3b025ae6e87d38c40891c9f484414540225f773a3b42dc6626f`  
		Last Modified: Tue, 08 Dec 2026 20:28:03 GMT  
		Size: 5.3 MB (5347213 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:854cde0e57db4944fbfd3757d49548d132ef015c2cc24eff48bcbdedd9c3f0a8`  
		Last Modified: Tue, 08 Dec 2026 20:28:03 GMT  
		Size: 1.3 KB (1253 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8ac8123a5891a9fe6ca3c962efeeaa5a5ca9a2aa3c6bfcfa991423a6959689d`  
		Last Modified: Tue, 08 Dec 2026 20:28:05 GMT  
		Size: 57.2 MB (57150675 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:412ab927d9387c62919528573ad836aa590a4fc0b99b8577b5ac9dde77d3a176`  
		Last Modified: Tue, 08 Dec 2026 20:28:03 GMT  
		Size: 378.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9c236ceae8b1b3b45fb599a7b80397e1797bdf4908db65c063abe5ed29579ee`  
		Last Modified: Tue, 08 Dec 2026 20:28:04 GMT  
		Size: 146.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1b12a141a6615880ffcfbd246822450b1e6e58cfde93cf29962b3a25f0d59cb1`  
		Last Modified: Tue, 08 Dec 2026 20:28:04 GMT  
		Size: 1.8 KB (1830 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6.82-next-trixie` - unknown; unknown

```console
$ docker pull ghost@sha256:8644705ffdf51223b19e8db540864fc6a101b0f1c0dee24dccba15ff0d7a7257
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3664652 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c0117c07432c05ae0216f7a903215a66b2604e179a2f3998037f330654de6efb`

```dockerfile
```

-	Layers:
	-	`sha256:b4913fcf81a54b27d181cd30df7f473da939a53ee2b83f3051303a2d406ea10d`  
		Last Modified: Tue, 08 Dec 2026 20:28:03 GMT  
		Size: 3.6 MB (3620456 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9b9ff70b230e67fbc850d0f59e28ac415af6c71a78ad5dd675113aa7ef60adec`  
		Last Modified: Tue, 08 Dec 2026 20:28:03 GMT  
		Size: 44.2 KB (44196 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:6.82.0`

```console
$ docker pull ghost@sha256:c4f0b76ce67a6c27fd603215f971cdedb4c605e5448deb1dd6337f34a3abcce1
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ghost:6.82.0` - linux; amd64

```console
$ docker pull ghost@sha256:b7bb2e3240aaf417dac18b7e58d2c20abdfe96b0a69fc1b8ea6159ed2d696d23
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **219.8 MB (219791271 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:30ba547e556e31fef0f216b4e8c7ed09e6a7b5aa1d8e876ff720438c0f91640a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:42:46 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Tue, 24 Nov 2026 04:43:06 GMT
ENV NODE_VERSION=22.23.5
# Tue, 24 Nov 2026 04:43:06 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       armhf) ARCH='armv7l' OPENSSL_ARCH='linux-armv4';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Tue, 24 Nov 2026 04:43:06 GMT
ENV YARN_VERSION=1.22.22
# Tue, 24 Nov 2026 04:43:18 GMT
RUN set -ex   && savedAptMark="$(apt-mark showmanual)"   && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr --no-install-recommends   && rm -rf /var/lib/apt/lists/*   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apt-mark auto '.*' > /dev/null   && { [ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; }   && find /usr/local -type f -executable -exec ldd '{}' ';'     | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'     | sort -u     | xargs -r dpkg-query --search     | cut -d: -f1     | sort -u     | xargs -r apt-mark manual   && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false   && yarn --version   && rm -rf /tmp/* # buildkit
# Tue, 24 Nov 2026 04:43:18 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 24 Nov 2026 04:43:18 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 24 Nov 2026 04:43:18 GMT
CMD ["node"]
# Tue, 08 Dec 2026 20:23:28 GMT
ENV GOSU_VERSION=1.19
# Tue, 08 Dec 2026 20:23:28 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 20:23:28 GMT
ENV NODE_ENV=production
# Tue, 08 Dec 2026 20:23:28 GMT
ENV GHOST_CLI_VERSION=1.35.0
# Tue, 08 Dec 2026 20:23:28 GMT
ENV GHOST_CLI_SHA=afc4ce08a018be8bbf8592c86af1cafc94a40cee
# Tue, 08 Dec 2026 20:23:28 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Tue, 08 Dec 2026 20:23:40 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Tue, 08 Dec 2026 20:23:40 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Tue, 08 Dec 2026 20:23:40 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Tue, 08 Dec 2026 20:23:40 GMT
ENV GHOST_VERSION=6.82.0
# Tue, 08 Dec 2026 20:24:10 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends g++ make python3; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Tue, 08 Dec 2026 20:24:11 GMT
WORKDIR /var/lib/ghost
# Tue, 08 Dec 2026 20:24:11 GMT
VOLUME [/var/lib/ghost/content]
# Tue, 08 Dec 2026 20:24:11 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 20:24:11 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 20:24:11 GMT
EXPOSE map[2368/tcp:{}]
# Tue, 08 Dec 2026 20:24:11 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a91b0b7a87666b52e2c664aeb242d0c929b898fe8c4bc5ee8493095c175dd00a`  
		Last Modified: Tue, 24 Nov 2026 04:43:33 GMT  
		Size: 3.3 KB (3305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39c6e77e2b8aaac8c41e361d47146661fa582ed40100519f225c9ad04fe27c79`  
		Last Modified: Tue, 24 Nov 2026 04:43:34 GMT  
		Size: 49.9 MB (49903742 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f1ba352bd2d94c2e4431afde1b4b13e4769ae9d655d8008a076f5098a62a08e1`  
		Last Modified: Tue, 24 Nov 2026 04:43:33 GMT  
		Size: 1.7 MB (1713023 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ab344e3c84533fcae757b7e9524cd91782fb54b556b1c646fbed525c778fb21`  
		Last Modified: Tue, 24 Nov 2026 04:43:33 GMT  
		Size: 445.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d77cf3771082d1698a6a0aa8f172e14392bf368e370e1e9b1f15217cdee4702f`  
		Last Modified: Tue, 08 Dec 2026 20:24:44 GMT  
		Size: 1.2 MB (1247970 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48a57de6235e4aee33320abdea9316518c7682bdd78a01d475d7b81486baf25f`  
		Last Modified: Tue, 08 Dec 2026 20:24:44 GMT  
		Size: 10.7 MB (10659966 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4da4c5ac3f27d62096787b42be09d72777d9ecd53f3a78b207317b42689fe132`  
		Last Modified: Tue, 08 Dec 2026 20:24:47 GMT  
		Size: 128.0 MB (128014286 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:530734955606488dcf0af6264c6aaff160a4e43b96be41689a9641a297718b87`  
		Last Modified: Tue, 08 Dec 2026 20:24:44 GMT  
		Size: 542.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6.82.0` - unknown; unknown

```console
$ docker pull ghost@sha256:1c0db8b9449e2b3f8f48dbd0c75c4b0fd50ada6f4eb48eadc87792cda4a3e724
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4335255 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eaa604b7a3159ce8b325d8e903691d7e2f2d635e81b6c22ea4cb3f5f1bdbf788`

```dockerfile
```

-	Layers:
	-	`sha256:f0046295c2b9502f13c0861ab65866ac08418a61e04af129198e06ffe541a0a4`  
		Last Modified: Tue, 08 Dec 2026 20:24:44 GMT  
		Size: 4.3 MB (4300567 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8110ccaff80d07422475a4f2f8e23bcc3758da9f11c98bb6d12b80a44271d8f4`  
		Last Modified: Tue, 08 Dec 2026 20:24:44 GMT  
		Size: 34.7 KB (34688 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:6.82.0` - linux; arm variant v7

```console
$ docker pull ghost@sha256:bcb81d805b15d1478b832488df0b9504af8546f73f65a07112a672da4b9ce0d2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **217.7 MB (217719626 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1781dd4b9a101c3ed3647d16ec265f975f489c94b582d6b2d8b2724b91e0c1e1`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 05:18:58 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Tue, 24 Nov 2026 05:19:20 GMT
ENV NODE_VERSION=22.23.5
# Tue, 24 Nov 2026 05:19:20 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       armhf) ARCH='armv7l' OPENSSL_ARCH='linux-armv4';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Tue, 24 Nov 2026 05:19:20 GMT
ENV YARN_VERSION=1.22.22
# Tue, 24 Nov 2026 05:19:34 GMT
RUN set -ex   && savedAptMark="$(apt-mark showmanual)"   && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr --no-install-recommends   && rm -rf /var/lib/apt/lists/*   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apt-mark auto '.*' > /dev/null   && { [ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; }   && find /usr/local -type f -executable -exec ldd '{}' ';'     | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'     | sort -u     | xargs -r dpkg-query --search     | cut -d: -f1     | sort -u     | xargs -r apt-mark manual   && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false   && yarn --version   && rm -rf /tmp/* # buildkit
# Tue, 24 Nov 2026 05:19:34 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 24 Nov 2026 05:19:34 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 24 Nov 2026 05:19:34 GMT
CMD ["node"]
# Tue, 08 Dec 2026 20:23:21 GMT
ENV GOSU_VERSION=1.19
# Tue, 08 Dec 2026 20:23:21 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 20:23:21 GMT
ENV NODE_ENV=production
# Tue, 08 Dec 2026 20:23:21 GMT
ENV GHOST_CLI_VERSION=1.35.0
# Tue, 08 Dec 2026 20:23:21 GMT
ENV GHOST_CLI_SHA=afc4ce08a018be8bbf8592c86af1cafc94a40cee
# Tue, 08 Dec 2026 20:23:21 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Tue, 08 Dec 2026 20:23:40 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Tue, 08 Dec 2026 20:23:40 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Tue, 08 Dec 2026 20:23:40 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Tue, 08 Dec 2026 20:23:40 GMT
ENV GHOST_VERSION=6.82.0
# Tue, 08 Dec 2026 20:24:23 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends g++ make python3; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Tue, 08 Dec 2026 20:24:23 GMT
WORKDIR /var/lib/ghost
# Tue, 08 Dec 2026 20:24:23 GMT
VOLUME [/var/lib/ghost/content]
# Tue, 08 Dec 2026 20:24:23 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 20:24:23 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 20:24:23 GMT
EXPOSE map[2368/tcp:{}]
# Tue, 08 Dec 2026 20:24:23 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:dbe4636f037e07987ed4c9269c75a4aa8678e0b031a1905bc2239bdd57cdf136`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 24.0 MB (23961330 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:33c45e435b05eb96cb4f3b76e6c9cf972efd06801e430db19557c988e6187cad`  
		Last Modified: Tue, 24 Nov 2026 05:19:47 GMT  
		Size: 3.3 KB (3307 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2694c8756acc2c87bbe88a85b7841c94803903314706ebdbb2b6da44ddad8853`  
		Last Modified: Tue, 24 Nov 2026 05:19:49 GMT  
		Size: 44.6 MB (44598478 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:95d11a0a8ed4de877349467f3599b98584772f5eb7ae856f38850d1d8852a9dd`  
		Last Modified: Tue, 24 Nov 2026 05:19:47 GMT  
		Size: 1.7 MB (1713188 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ab0fd6d432b8ead439ea7f99f89bbbfbf8e4e6c9f15eeb44f1f9270e6b99fac`  
		Last Modified: Tue, 24 Nov 2026 05:19:48 GMT  
		Size: 446.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7807291b59917b10d35c5b5af7e5aac881d5205a9f5e7ae967d467f2d6fce286`  
		Last Modified: Tue, 08 Dec 2026 20:25:03 GMT  
		Size: 1.2 MB (1214831 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:92c760d820e2fd3ad686065e46e557542a3e47e794facc60f83bfd7c00a9ad91`  
		Last Modified: Tue, 08 Dec 2026 20:25:04 GMT  
		Size: 17.6 MB (17592668 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4c9da0f433d26233b69d601bfac61628f5d74d2c3fa8e3206b1dce62c42ef924`  
		Last Modified: Tue, 08 Dec 2026 20:25:06 GMT  
		Size: 128.6 MB (128634805 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f9e8dad9e23f05ddb4f0753dcc9975496d21e493f2c1861976cb828bde4e837e`  
		Last Modified: Tue, 08 Dec 2026 20:25:03 GMT  
		Size: 541.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6.82.0` - unknown; unknown

```console
$ docker pull ghost@sha256:aa2345d0f83f0a14832aaea9e708bb00468d3a42741493967ac37e2c989f6fba
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.4 MB (4371725 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7587725bfb9d1e58982205248277140acd1b2face6e1ee7bcf504a010acb83ab`

```dockerfile
```

-	Layers:
	-	`sha256:72da2b51d4cd8b7aa3a8236904333a0e2f8fa149c4a0a701fdef96d7520a4bfe`  
		Last Modified: Tue, 08 Dec 2026 20:25:03 GMT  
		Size: 4.3 MB (4336899 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e64e6c64512d8afdea86a8201b7db75d74b3cb7bc9157058577987a7ffc58f9c`  
		Last Modified: Tue, 08 Dec 2026 20:25:03 GMT  
		Size: 34.8 KB (34826 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:6.82.0` - linux; arm64 variant v8

```console
$ docker pull ghost@sha256:f9605f8efaa7c04111df29e8894e9c8fa8f02b0743af7cf0008639d83bc9e47f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **220.1 MB (220055819 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9b9f3d65f4d39d39d9a326611e99701476f0faf02b2e4fa21954fa5454d4379d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:46:55 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Tue, 24 Nov 2026 04:47:15 GMT
ENV NODE_VERSION=22.23.5
# Tue, 24 Nov 2026 04:47:15 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       armhf) ARCH='armv7l' OPENSSL_ARCH='linux-armv4';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Tue, 24 Nov 2026 04:47:15 GMT
ENV YARN_VERSION=1.22.22
# Tue, 24 Nov 2026 04:47:28 GMT
RUN set -ex   && savedAptMark="$(apt-mark showmanual)"   && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr --no-install-recommends   && rm -rf /var/lib/apt/lists/*   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apt-mark auto '.*' > /dev/null   && { [ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; }   && find /usr/local -type f -executable -exec ldd '{}' ';'     | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'     | sort -u     | xargs -r dpkg-query --search     | cut -d: -f1     | sort -u     | xargs -r apt-mark manual   && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false   && yarn --version   && rm -rf /tmp/* # buildkit
# Tue, 24 Nov 2026 04:47:28 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 24 Nov 2026 04:47:28 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 24 Nov 2026 04:47:28 GMT
CMD ["node"]
# Tue, 08 Dec 2026 20:23:21 GMT
ENV GOSU_VERSION=1.19
# Tue, 08 Dec 2026 20:23:21 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 20:23:21 GMT
ENV NODE_ENV=production
# Tue, 08 Dec 2026 20:23:21 GMT
ENV GHOST_CLI_VERSION=1.35.0
# Tue, 08 Dec 2026 20:23:21 GMT
ENV GHOST_CLI_SHA=afc4ce08a018be8bbf8592c86af1cafc94a40cee
# Tue, 08 Dec 2026 20:23:21 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Tue, 08 Dec 2026 20:23:35 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Tue, 08 Dec 2026 20:23:35 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Tue, 08 Dec 2026 20:23:35 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Tue, 08 Dec 2026 20:23:35 GMT
ENV GHOST_VERSION=6.82.0
# Tue, 08 Dec 2026 20:24:04 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends g++ make python3; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Tue, 08 Dec 2026 20:24:05 GMT
WORKDIR /var/lib/ghost
# Tue, 08 Dec 2026 20:24:05 GMT
VOLUME [/var/lib/ghost/content]
# Tue, 08 Dec 2026 20:24:05 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 20:24:05 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 20:24:05 GMT
EXPOSE map[2368/tcp:{}]
# Tue, 08 Dec 2026 20:24:05 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:7f1aa0b5c351d0542b2066749ed47608e5873bcdd1fd14f4df6f0a05cac02f8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:09 GMT  
		Size: 28.1 MB (28144305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ffa9850d80ac251f798759e70d13f5b23247104cdbc29529ac33da67803dc709`  
		Last Modified: Tue, 24 Nov 2026 04:47:43 GMT  
		Size: 3.3 KB (3303 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8bb20b278fc7393990169b04560e84cec5828651fc1a4a2d22be8db47adac174`  
		Last Modified: Tue, 24 Nov 2026 04:47:45 GMT  
		Size: 50.0 MB (50044390 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:554452bf9594dae031b6e20e06e2df5ca7da3a17616a5ffb88c74d50d7acffa8`  
		Last Modified: Tue, 24 Nov 2026 04:47:44 GMT  
		Size: 1.7 MB (1713007 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9fe1c356e323ea430bdf1f8946cf3a3bb4ce90445f22aefeb16b63f931d0f007`  
		Last Modified: Tue, 24 Nov 2026 04:47:44 GMT  
		Size: 446.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:76e0a76a74c2f5f08ab71dcd75c70f6c745da06f407671dea9413824e62b4869`  
		Last Modified: Tue, 08 Dec 2026 20:24:46 GMT  
		Size: 1.2 MB (1201957 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eb14063b8a4518241f03743b12a081e15d43239729086f241114c99e43071a11`  
		Last Modified: Tue, 08 Dec 2026 20:24:47 GMT  
		Size: 10.7 MB (10661459 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2ca3930163adfe9bf2503c2a39bf32d1a5acea599287b4b334ecc46ae9564b1d`  
		Last Modified: Tue, 08 Dec 2026 20:24:49 GMT  
		Size: 128.3 MB (128286380 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ee9aa77f3548aed05eeab455a44a2e176e23c0e572f91e4ec009693a61d693c`  
		Last Modified: Tue, 08 Dec 2026 20:24:46 GMT  
		Size: 540.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6.82.0` - unknown; unknown

```console
$ docker pull ghost@sha256:e4cfc6bf91e2c7592dae780221e7cf2cccbeacbf320c0dc134358dd812c85561
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4335766 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3845f257dcaf4dd108c814b3802dab554677d9f03e0c5cdf5640cbed6c148b42`

```dockerfile
```

-	Layers:
	-	`sha256:6116af5170a2071e79d8aa461f71f31629a99a04d4a327161ad60127c10ede7a`  
		Last Modified: Tue, 08 Dec 2026 20:24:46 GMT  
		Size: 4.3 MB (4300896 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4667fb7da3f24da856187feaec928e665c4a09621d73184613a64de11f09cab3`  
		Last Modified: Tue, 08 Dec 2026 20:24:46 GMT  
		Size: 34.9 KB (34870 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:6.82.0-alpine`

```console
$ docker pull ghost@sha256:ac451ed6e53063fdffe119d7b5e85cfedfa65ee11ec4cc9ad7b2741ff52d3dc1
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ghost:6.82.0-alpine` - linux; amd64

```console
$ docker pull ghost@sha256:456b944fd29e0e038fc8a5dd455a2fa9dee31b20f694cc1de5af0fd64121cf2b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **194.9 MB (194922442 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7de4e5088f651c5d7ab4ea08eb10f0ef40cdbdaff3f39d3e6e9f129e1752345f`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Wed, 11 Nov 2026 18:43:13 GMT
ENV NODE_VERSION=22.23.5
# Wed, 11 Nov 2026 18:43:13 GMT
RUN addgroup -g 1000 node     && adduser -u 1000 -G node -s /bin/sh -D node     && apk add --no-cache         libatomic         libstdc++     && apk add --no-cache --virtual .build-deps         gnupg         curl     && ARCH= OPENSSL_ARCH='linux*' && alpineArch="$(apk --print-arch)"       && case "${alpineArch##*-}" in         x86_64) ARCH='x64' OPENSSL_ARCH=linux-x86_64;;         aarch64) OPENSSL_ARCH=linux-aarch64;;         arm*) OPENSSL_ARCH=linux-armv4;;         s390x) OPENSSL_ARCH=linux-s390x;;         *) echo "unsupported architecture"; exit 1 ;;       esac     && export GNUPGHOME="$(mktemp -d)"     && set -ex     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do         { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||         { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done   && if [ "$ARCH" = "x64" ]; then     curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && ln -s /usr/local/bin/node /usr/local/bin/nodejs;   else     echo "Building from source"     && apk add --no-cache --virtual .build-deps-full         binutils-gold         g++         gcc         libgcc         linux-headers         make         python3         py-setuptools     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xf "node-v$NODE_VERSION.tar.xz"     && cd "node-v$NODE_VERSION"     && ./configure     && make -j$(getconf _NPROCESSORS_ONLN) V=     && make install     && apk del .build-deps-full     && cd ..     && rm -Rf "node-v$NODE_VERSION"     && rm "node-v$NODE_VERSION.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt;   fi   && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;   && apk del .build-deps   && node --version   && npm --version   && rm -rf /tmp/* # buildkit
# Wed, 11 Nov 2026 18:43:13 GMT
ENV YARN_VERSION=1.22.22
# Wed, 11 Nov 2026 18:43:17 GMT
RUN apk add --no-cache --virtual .build-deps-yarn curl gnupg tar   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apk del .build-deps-yarn   && yarn --version   && rm -rf /tmp/* # buildkit
# Wed, 11 Nov 2026 18:43:17 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 11 Nov 2026 18:43:17 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 11 Nov 2026 18:43:17 GMT
CMD ["node"]
# Tue, 08 Dec 2026 20:24:32 GMT
RUN apk add --no-cache 		bash # buildkit
# Tue, 08 Dec 2026 20:24:35 GMT
ENV GOSU_VERSION=1.19
# Tue, 08 Dec 2026 20:24:35 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 20:24:35 GMT
ENV NODE_ENV=production
# Tue, 08 Dec 2026 20:24:35 GMT
ENV GHOST_CLI_VERSION=1.35.0
# Tue, 08 Dec 2026 20:24:35 GMT
ENV GHOST_CLI_SHA=afc4ce08a018be8bbf8592c86af1cafc94a40cee
# Tue, 08 Dec 2026 20:24:35 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Tue, 08 Dec 2026 20:24:39 GMT
RUN set -eux; 		apk add --no-cache --virtual .ghost-cli-deps git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apk del --no-network .ghost-cli-deps; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Tue, 08 Dec 2026 20:24:39 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Tue, 08 Dec 2026 20:24:39 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Tue, 08 Dec 2026 20:24:39 GMT
ENV GHOST_VERSION=6.82.0
# Tue, 08 Dec 2026 20:24:53 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		apk add --no-cache --virtual .build-deps-ghost g++ linux-headers make python3 py3-setuptools; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apk del --no-network .build-deps-ghost; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Tue, 08 Dec 2026 20:24:53 GMT
WORKDIR /var/lib/ghost
# Tue, 08 Dec 2026 20:24:53 GMT
VOLUME [/var/lib/ghost/content]
# Tue, 08 Dec 2026 20:24:54 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 20:24:54 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 20:24:54 GMT
EXPOSE map[2368/tcp:{}]
# Tue, 08 Dec 2026 20:24:54 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:87aaee1f6667374a3b8e33a252954e01b1fac9749bb0c570022533b9120d13a1`  
		Last Modified: Wed, 11 Nov 2026 18:43:31 GMT  
		Size: 56.2 MB (56249638 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e868d1035e5072f0e369d44b840e8532b9500f7cc74aa8c908ccd2e1b9898eb3`  
		Last Modified: Wed, 11 Nov 2026 18:43:30 GMT  
		Size: 1.3 MB (1262428 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:177fffbd7f516ce769745a38154a76ab1cc31d9f87f1c4ea5e448f6548fea4c4`  
		Last Modified: Wed, 11 Nov 2026 18:43:30 GMT  
		Size: 443.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7b301c32ed7313a7f8cfdfe4a9f8342f3f5820df2949b79425fe946b04b5e96c`  
		Last Modified: Tue, 08 Dec 2026 20:25:28 GMT  
		Size: 823.5 KB (823453 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:21cb3b6135196b15a14af92972850b40c5981e23fa17fca62ca413ab2e056f5a`  
		Last Modified: Tue, 08 Dec 2026 20:25:28 GMT  
		Size: 904.1 KB (904121 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f42bda73a71aec9dc59a4b957dbb328085032b7e930bca37bb1874ebee78ef1`  
		Last Modified: Tue, 08 Dec 2026 20:25:28 GMT  
		Size: 10.2 MB (10201128 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:666ee9b0bff8e32bc964127158c534cf311e60c407954cf41d4ea54a8d55ccb6`  
		Last Modified: Tue, 08 Dec 2026 20:25:31 GMT  
		Size: 121.6 MB (121626983 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:978fd424cfcc4d8d469ce6e5629b08bdbac584d58d4fa1a1be5f5aa905292bee`  
		Last Modified: Tue, 08 Dec 2026 20:25:29 GMT  
		Size: 543.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6.82.0-alpine` - unknown; unknown

```console
$ docker pull ghost@sha256:66dc7baefb220ef74b2c4daf035f6d548cf09e1407f9257f48504a62ec72589b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2124342 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:941cb60bc888bc60f750ca319a547524810029f77ae0dc0f68d47b96269492ca`

```dockerfile
```

-	Layers:
	-	`sha256:c06bf8862687ac0cd3c3f498258fc3d2822c2e425796d1816e1b774f2a28e6b9`  
		Last Modified: Tue, 08 Dec 2026 20:25:28 GMT  
		Size: 2.1 MB (2090429 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:df7154073e3f0343acb8f3a61a0be75cb8d4b4db19efff3184b6417c8677ecb7`  
		Last Modified: Tue, 08 Dec 2026 20:25:28 GMT  
		Size: 33.9 KB (33913 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:6.82.0-alpine` - linux; arm64 variant v8

```console
$ docker pull ghost@sha256:57bdbff503ee595ec1efeca743028a6877fa3d02ffd6965428f990ffd0672d75
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **195.2 MB (195152238 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:69f5de487720bd7b24f5caceb51ee812a4e65e2214b105c9fde61d189df09742`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Thu, 12 Nov 2026 00:28:57 GMT
ENV NODE_VERSION=22.23.5
# Thu, 12 Nov 2026 00:28:57 GMT
RUN addgroup -g 1000 node     && adduser -u 1000 -G node -s /bin/sh -D node     && apk add --no-cache         libatomic         libstdc++     && apk add --no-cache --virtual .build-deps         gnupg         curl     && ARCH= OPENSSL_ARCH='linux*' && alpineArch="$(apk --print-arch)"       && case "${alpineArch##*-}" in         x86_64) ARCH='x64' OPENSSL_ARCH=linux-x86_64;;         aarch64) OPENSSL_ARCH=linux-aarch64;;         arm*) OPENSSL_ARCH=linux-armv4;;         s390x) OPENSSL_ARCH=linux-s390x;;         *) echo "unsupported architecture"; exit 1 ;;       esac     && export GNUPGHOME="$(mktemp -d)"     && set -ex     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do         { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||         { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done   && if [ "$ARCH" = "x64" ]; then     curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && ln -s /usr/local/bin/node /usr/local/bin/nodejs;   else     echo "Building from source"     && apk add --no-cache --virtual .build-deps-full         binutils-gold         g++         gcc         libgcc         linux-headers         make         python3         py-setuptools     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xf "node-v$NODE_VERSION.tar.xz"     && cd "node-v$NODE_VERSION"     && ./configure     && make -j$(getconf _NPROCESSORS_ONLN) V=     && make install     && apk del .build-deps-full     && cd ..     && rm -Rf "node-v$NODE_VERSION"     && rm "node-v$NODE_VERSION.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt;   fi   && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;   && apk del .build-deps   && node --version   && npm --version   && rm -rf /tmp/* # buildkit
# Thu, 12 Nov 2026 00:28:57 GMT
ENV YARN_VERSION=1.22.22
# Thu, 12 Nov 2026 00:29:01 GMT
RUN apk add --no-cache --virtual .build-deps-yarn curl gnupg tar   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apk del .build-deps-yarn   && yarn --version   && rm -rf /tmp/* # buildkit
# Thu, 12 Nov 2026 00:29:01 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 12 Nov 2026 00:29:01 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 12 Nov 2026 00:29:01 GMT
CMD ["node"]
# Tue, 08 Dec 2026 20:24:58 GMT
RUN apk add --no-cache 		bash # buildkit
# Tue, 08 Dec 2026 20:25:01 GMT
ENV GOSU_VERSION=1.19
# Tue, 08 Dec 2026 20:25:01 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 20:25:01 GMT
ENV NODE_ENV=production
# Tue, 08 Dec 2026 20:25:01 GMT
ENV GHOST_CLI_VERSION=1.35.0
# Tue, 08 Dec 2026 20:25:01 GMT
ENV GHOST_CLI_SHA=afc4ce08a018be8bbf8592c86af1cafc94a40cee
# Tue, 08 Dec 2026 20:25:01 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Tue, 08 Dec 2026 20:25:06 GMT
RUN set -eux; 		apk add --no-cache --virtual .ghost-cli-deps git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apk del --no-network .ghost-cli-deps; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Tue, 08 Dec 2026 20:25:06 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Tue, 08 Dec 2026 20:25:06 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Tue, 08 Dec 2026 20:25:06 GMT
ENV GHOST_VERSION=6.82.0
# Tue, 08 Dec 2026 20:25:21 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		apk add --no-cache --virtual .build-deps-ghost g++ linux-headers make python3 py3-setuptools; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apk del --no-network .build-deps-ghost; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Tue, 08 Dec 2026 20:25:22 GMT
WORKDIR /var/lib/ghost
# Tue, 08 Dec 2026 20:25:22 GMT
VOLUME [/var/lib/ghost/content]
# Tue, 08 Dec 2026 20:25:22 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 20:25:22 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 20:25:22 GMT
EXPOSE map[2368/tcp:{}]
# Tue, 08 Dec 2026 20:25:22 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d0a7305242947ff5acc28f1d1658e557b48f99d0f8173d83cdb90950dd8a154`  
		Last Modified: Thu, 12 Nov 2026 00:29:19 GMT  
		Size: 55.7 MB (55699454 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bec7aaabd7f9f12cfce96e50f7ed6cca9da43db1dcce21d8b302e2d16db7cd6e`  
		Last Modified: Thu, 12 Nov 2026 00:29:17 GMT  
		Size: 1.3 MB (1262921 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d7c36ecc3656baea124618f97c50a789bc3876090882a45ef8fb1d053deb7c38`  
		Last Modified: Thu, 12 Nov 2026 00:29:17 GMT  
		Size: 443.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7cccb6b848d35db8271d9b14eba4e6fcdffd959f0cab7152ad654afc426db948`  
		Last Modified: Tue, 08 Dec 2026 20:26:01 GMT  
		Size: 892.0 KB (891994 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64b2fde5ce5a1d66ee240a282e29510533a525d783324031c513532d4d1ef978`  
		Last Modified: Tue, 08 Dec 2026 20:26:01 GMT  
		Size: 857.7 KB (857738 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e71a9db2fa54047ce2a05bef07bea06d193307bb8f410e5dd5c6492a890a0df5`  
		Last Modified: Tue, 08 Dec 2026 20:26:01 GMT  
		Size: 10.2 MB (10201794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:046754e7fc37ce504793e082a60f98f196a34d3a25047b091a4cde5a51969eda`  
		Last Modified: Tue, 08 Dec 2026 20:26:04 GMT  
		Size: 122.0 MB (122046727 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:925ce0c2e5a2d83b2c0c7baae4b76ac97bfc29d60caa45d501db878adb22c76f`  
		Last Modified: Tue, 08 Dec 2026 20:26:03 GMT  
		Size: 540.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6.82.0-alpine` - unknown; unknown

```console
$ docker pull ghost@sha256:37ec1e7c0588ee9bb0fc25de6efda5b87e47ae96a3a0c117d26a4e56f898480a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2124023 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:05530aa832756bcde6ce4d66e93560cd6de8da7e48ba93395c08a554ba954f6f`

```dockerfile
```

-	Layers:
	-	`sha256:188ddbbe544c4b6e9597719864e76c93260324e8dc218442171f0844b729db89`  
		Last Modified: Tue, 08 Dec 2026 20:26:01 GMT  
		Size: 2.1 MB (2089913 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b5487e3b7b7c2cbc855d889bf8647db23d5d793c356e08512997c80bdfdd39ae`  
		Last Modified: Tue, 08 Dec 2026 20:26:01 GMT  
		Size: 34.1 KB (34110 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:6.82.0-alpine3.24`

```console
$ docker pull ghost@sha256:ac451ed6e53063fdffe119d7b5e85cfedfa65ee11ec4cc9ad7b2741ff52d3dc1
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ghost:6.82.0-alpine3.24` - linux; amd64

```console
$ docker pull ghost@sha256:456b944fd29e0e038fc8a5dd455a2fa9dee31b20f694cc1de5af0fd64121cf2b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **194.9 MB (194922442 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7de4e5088f651c5d7ab4ea08eb10f0ef40cdbdaff3f39d3e6e9f129e1752345f`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Wed, 11 Nov 2026 18:43:13 GMT
ENV NODE_VERSION=22.23.5
# Wed, 11 Nov 2026 18:43:13 GMT
RUN addgroup -g 1000 node     && adduser -u 1000 -G node -s /bin/sh -D node     && apk add --no-cache         libatomic         libstdc++     && apk add --no-cache --virtual .build-deps         gnupg         curl     && ARCH= OPENSSL_ARCH='linux*' && alpineArch="$(apk --print-arch)"       && case "${alpineArch##*-}" in         x86_64) ARCH='x64' OPENSSL_ARCH=linux-x86_64;;         aarch64) OPENSSL_ARCH=linux-aarch64;;         arm*) OPENSSL_ARCH=linux-armv4;;         s390x) OPENSSL_ARCH=linux-s390x;;         *) echo "unsupported architecture"; exit 1 ;;       esac     && export GNUPGHOME="$(mktemp -d)"     && set -ex     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do         { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||         { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done   && if [ "$ARCH" = "x64" ]; then     curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && ln -s /usr/local/bin/node /usr/local/bin/nodejs;   else     echo "Building from source"     && apk add --no-cache --virtual .build-deps-full         binutils-gold         g++         gcc         libgcc         linux-headers         make         python3         py-setuptools     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xf "node-v$NODE_VERSION.tar.xz"     && cd "node-v$NODE_VERSION"     && ./configure     && make -j$(getconf _NPROCESSORS_ONLN) V=     && make install     && apk del .build-deps-full     && cd ..     && rm -Rf "node-v$NODE_VERSION"     && rm "node-v$NODE_VERSION.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt;   fi   && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;   && apk del .build-deps   && node --version   && npm --version   && rm -rf /tmp/* # buildkit
# Wed, 11 Nov 2026 18:43:13 GMT
ENV YARN_VERSION=1.22.22
# Wed, 11 Nov 2026 18:43:17 GMT
RUN apk add --no-cache --virtual .build-deps-yarn curl gnupg tar   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apk del .build-deps-yarn   && yarn --version   && rm -rf /tmp/* # buildkit
# Wed, 11 Nov 2026 18:43:17 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 11 Nov 2026 18:43:17 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 11 Nov 2026 18:43:17 GMT
CMD ["node"]
# Tue, 08 Dec 2026 20:24:32 GMT
RUN apk add --no-cache 		bash # buildkit
# Tue, 08 Dec 2026 20:24:35 GMT
ENV GOSU_VERSION=1.19
# Tue, 08 Dec 2026 20:24:35 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 20:24:35 GMT
ENV NODE_ENV=production
# Tue, 08 Dec 2026 20:24:35 GMT
ENV GHOST_CLI_VERSION=1.35.0
# Tue, 08 Dec 2026 20:24:35 GMT
ENV GHOST_CLI_SHA=afc4ce08a018be8bbf8592c86af1cafc94a40cee
# Tue, 08 Dec 2026 20:24:35 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Tue, 08 Dec 2026 20:24:39 GMT
RUN set -eux; 		apk add --no-cache --virtual .ghost-cli-deps git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apk del --no-network .ghost-cli-deps; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Tue, 08 Dec 2026 20:24:39 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Tue, 08 Dec 2026 20:24:39 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Tue, 08 Dec 2026 20:24:39 GMT
ENV GHOST_VERSION=6.82.0
# Tue, 08 Dec 2026 20:24:53 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		apk add --no-cache --virtual .build-deps-ghost g++ linux-headers make python3 py3-setuptools; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apk del --no-network .build-deps-ghost; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Tue, 08 Dec 2026 20:24:53 GMT
WORKDIR /var/lib/ghost
# Tue, 08 Dec 2026 20:24:53 GMT
VOLUME [/var/lib/ghost/content]
# Tue, 08 Dec 2026 20:24:54 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 20:24:54 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 20:24:54 GMT
EXPOSE map[2368/tcp:{}]
# Tue, 08 Dec 2026 20:24:54 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:87aaee1f6667374a3b8e33a252954e01b1fac9749bb0c570022533b9120d13a1`  
		Last Modified: Wed, 11 Nov 2026 18:43:31 GMT  
		Size: 56.2 MB (56249638 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e868d1035e5072f0e369d44b840e8532b9500f7cc74aa8c908ccd2e1b9898eb3`  
		Last Modified: Wed, 11 Nov 2026 18:43:30 GMT  
		Size: 1.3 MB (1262428 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:177fffbd7f516ce769745a38154a76ab1cc31d9f87f1c4ea5e448f6548fea4c4`  
		Last Modified: Wed, 11 Nov 2026 18:43:30 GMT  
		Size: 443.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7b301c32ed7313a7f8cfdfe4a9f8342f3f5820df2949b79425fe946b04b5e96c`  
		Last Modified: Tue, 08 Dec 2026 20:25:28 GMT  
		Size: 823.5 KB (823453 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:21cb3b6135196b15a14af92972850b40c5981e23fa17fca62ca413ab2e056f5a`  
		Last Modified: Tue, 08 Dec 2026 20:25:28 GMT  
		Size: 904.1 KB (904121 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f42bda73a71aec9dc59a4b957dbb328085032b7e930bca37bb1874ebee78ef1`  
		Last Modified: Tue, 08 Dec 2026 20:25:28 GMT  
		Size: 10.2 MB (10201128 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:666ee9b0bff8e32bc964127158c534cf311e60c407954cf41d4ea54a8d55ccb6`  
		Last Modified: Tue, 08 Dec 2026 20:25:31 GMT  
		Size: 121.6 MB (121626983 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:978fd424cfcc4d8d469ce6e5629b08bdbac584d58d4fa1a1be5f5aa905292bee`  
		Last Modified: Tue, 08 Dec 2026 20:25:29 GMT  
		Size: 543.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6.82.0-alpine3.24` - unknown; unknown

```console
$ docker pull ghost@sha256:66dc7baefb220ef74b2c4daf035f6d548cf09e1407f9257f48504a62ec72589b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2124342 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:941cb60bc888bc60f750ca319a547524810029f77ae0dc0f68d47b96269492ca`

```dockerfile
```

-	Layers:
	-	`sha256:c06bf8862687ac0cd3c3f498258fc3d2822c2e425796d1816e1b774f2a28e6b9`  
		Last Modified: Tue, 08 Dec 2026 20:25:28 GMT  
		Size: 2.1 MB (2090429 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:df7154073e3f0343acb8f3a61a0be75cb8d4b4db19efff3184b6417c8677ecb7`  
		Last Modified: Tue, 08 Dec 2026 20:25:28 GMT  
		Size: 33.9 KB (33913 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:6.82.0-alpine3.24` - linux; arm64 variant v8

```console
$ docker pull ghost@sha256:57bdbff503ee595ec1efeca743028a6877fa3d02ffd6965428f990ffd0672d75
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **195.2 MB (195152238 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:69f5de487720bd7b24f5caceb51ee812a4e65e2214b105c9fde61d189df09742`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Thu, 12 Nov 2026 00:28:57 GMT
ENV NODE_VERSION=22.23.5
# Thu, 12 Nov 2026 00:28:57 GMT
RUN addgroup -g 1000 node     && adduser -u 1000 -G node -s /bin/sh -D node     && apk add --no-cache         libatomic         libstdc++     && apk add --no-cache --virtual .build-deps         gnupg         curl     && ARCH= OPENSSL_ARCH='linux*' && alpineArch="$(apk --print-arch)"       && case "${alpineArch##*-}" in         x86_64) ARCH='x64' OPENSSL_ARCH=linux-x86_64;;         aarch64) OPENSSL_ARCH=linux-aarch64;;         arm*) OPENSSL_ARCH=linux-armv4;;         s390x) OPENSSL_ARCH=linux-s390x;;         *) echo "unsupported architecture"; exit 1 ;;       esac     && export GNUPGHOME="$(mktemp -d)"     && set -ex     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do         { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||         { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done   && if [ "$ARCH" = "x64" ]; then     curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && ln -s /usr/local/bin/node /usr/local/bin/nodejs;   else     echo "Building from source"     && apk add --no-cache --virtual .build-deps-full         binutils-gold         g++         gcc         libgcc         linux-headers         make         python3         py-setuptools     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xf "node-v$NODE_VERSION.tar.xz"     && cd "node-v$NODE_VERSION"     && ./configure     && make -j$(getconf _NPROCESSORS_ONLN) V=     && make install     && apk del .build-deps-full     && cd ..     && rm -Rf "node-v$NODE_VERSION"     && rm "node-v$NODE_VERSION.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt;   fi   && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;   && apk del .build-deps   && node --version   && npm --version   && rm -rf /tmp/* # buildkit
# Thu, 12 Nov 2026 00:28:57 GMT
ENV YARN_VERSION=1.22.22
# Thu, 12 Nov 2026 00:29:01 GMT
RUN apk add --no-cache --virtual .build-deps-yarn curl gnupg tar   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apk del .build-deps-yarn   && yarn --version   && rm -rf /tmp/* # buildkit
# Thu, 12 Nov 2026 00:29:01 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 12 Nov 2026 00:29:01 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 12 Nov 2026 00:29:01 GMT
CMD ["node"]
# Tue, 08 Dec 2026 20:24:58 GMT
RUN apk add --no-cache 		bash # buildkit
# Tue, 08 Dec 2026 20:25:01 GMT
ENV GOSU_VERSION=1.19
# Tue, 08 Dec 2026 20:25:01 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 20:25:01 GMT
ENV NODE_ENV=production
# Tue, 08 Dec 2026 20:25:01 GMT
ENV GHOST_CLI_VERSION=1.35.0
# Tue, 08 Dec 2026 20:25:01 GMT
ENV GHOST_CLI_SHA=afc4ce08a018be8bbf8592c86af1cafc94a40cee
# Tue, 08 Dec 2026 20:25:01 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Tue, 08 Dec 2026 20:25:06 GMT
RUN set -eux; 		apk add --no-cache --virtual .ghost-cli-deps git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apk del --no-network .ghost-cli-deps; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Tue, 08 Dec 2026 20:25:06 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Tue, 08 Dec 2026 20:25:06 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Tue, 08 Dec 2026 20:25:06 GMT
ENV GHOST_VERSION=6.82.0
# Tue, 08 Dec 2026 20:25:21 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		apk add --no-cache --virtual .build-deps-ghost g++ linux-headers make python3 py3-setuptools; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apk del --no-network .build-deps-ghost; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Tue, 08 Dec 2026 20:25:22 GMT
WORKDIR /var/lib/ghost
# Tue, 08 Dec 2026 20:25:22 GMT
VOLUME [/var/lib/ghost/content]
# Tue, 08 Dec 2026 20:25:22 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 20:25:22 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 20:25:22 GMT
EXPOSE map[2368/tcp:{}]
# Tue, 08 Dec 2026 20:25:22 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d0a7305242947ff5acc28f1d1658e557b48f99d0f8173d83cdb90950dd8a154`  
		Last Modified: Thu, 12 Nov 2026 00:29:19 GMT  
		Size: 55.7 MB (55699454 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bec7aaabd7f9f12cfce96e50f7ed6cca9da43db1dcce21d8b302e2d16db7cd6e`  
		Last Modified: Thu, 12 Nov 2026 00:29:17 GMT  
		Size: 1.3 MB (1262921 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d7c36ecc3656baea124618f97c50a789bc3876090882a45ef8fb1d053deb7c38`  
		Last Modified: Thu, 12 Nov 2026 00:29:17 GMT  
		Size: 443.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7cccb6b848d35db8271d9b14eba4e6fcdffd959f0cab7152ad654afc426db948`  
		Last Modified: Tue, 08 Dec 2026 20:26:01 GMT  
		Size: 892.0 KB (891994 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64b2fde5ce5a1d66ee240a282e29510533a525d783324031c513532d4d1ef978`  
		Last Modified: Tue, 08 Dec 2026 20:26:01 GMT  
		Size: 857.7 KB (857738 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e71a9db2fa54047ce2a05bef07bea06d193307bb8f410e5dd5c6492a890a0df5`  
		Last Modified: Tue, 08 Dec 2026 20:26:01 GMT  
		Size: 10.2 MB (10201794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:046754e7fc37ce504793e082a60f98f196a34d3a25047b091a4cde5a51969eda`  
		Last Modified: Tue, 08 Dec 2026 20:26:04 GMT  
		Size: 122.0 MB (122046727 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:925ce0c2e5a2d83b2c0c7baae4b76ac97bfc29d60caa45d501db878adb22c76f`  
		Last Modified: Tue, 08 Dec 2026 20:26:03 GMT  
		Size: 540.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6.82.0-alpine3.24` - unknown; unknown

```console
$ docker pull ghost@sha256:37ec1e7c0588ee9bb0fc25de6efda5b87e47ae96a3a0c117d26a4e56f898480a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2124023 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:05530aa832756bcde6ce4d66e93560cd6de8da7e48ba93395c08a554ba954f6f`

```dockerfile
```

-	Layers:
	-	`sha256:188ddbbe544c4b6e9597719864e76c93260324e8dc218442171f0844b729db89`  
		Last Modified: Tue, 08 Dec 2026 20:26:01 GMT  
		Size: 2.1 MB (2089913 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b5487e3b7b7c2cbc855d889bf8647db23d5d793c356e08512997c80bdfdd39ae`  
		Last Modified: Tue, 08 Dec 2026 20:26:01 GMT  
		Size: 34.1 KB (34110 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:6.82.0-bookworm`

```console
$ docker pull ghost@sha256:c4f0b76ce67a6c27fd603215f971cdedb4c605e5448deb1dd6337f34a3abcce1
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ghost:6.82.0-bookworm` - linux; amd64

```console
$ docker pull ghost@sha256:b7bb2e3240aaf417dac18b7e58d2c20abdfe96b0a69fc1b8ea6159ed2d696d23
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **219.8 MB (219791271 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:30ba547e556e31fef0f216b4e8c7ed09e6a7b5aa1d8e876ff720438c0f91640a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:42:46 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Tue, 24 Nov 2026 04:43:06 GMT
ENV NODE_VERSION=22.23.5
# Tue, 24 Nov 2026 04:43:06 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       armhf) ARCH='armv7l' OPENSSL_ARCH='linux-armv4';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Tue, 24 Nov 2026 04:43:06 GMT
ENV YARN_VERSION=1.22.22
# Tue, 24 Nov 2026 04:43:18 GMT
RUN set -ex   && savedAptMark="$(apt-mark showmanual)"   && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr --no-install-recommends   && rm -rf /var/lib/apt/lists/*   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apt-mark auto '.*' > /dev/null   && { [ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; }   && find /usr/local -type f -executable -exec ldd '{}' ';'     | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'     | sort -u     | xargs -r dpkg-query --search     | cut -d: -f1     | sort -u     | xargs -r apt-mark manual   && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false   && yarn --version   && rm -rf /tmp/* # buildkit
# Tue, 24 Nov 2026 04:43:18 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 24 Nov 2026 04:43:18 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 24 Nov 2026 04:43:18 GMT
CMD ["node"]
# Tue, 08 Dec 2026 20:23:28 GMT
ENV GOSU_VERSION=1.19
# Tue, 08 Dec 2026 20:23:28 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 20:23:28 GMT
ENV NODE_ENV=production
# Tue, 08 Dec 2026 20:23:28 GMT
ENV GHOST_CLI_VERSION=1.35.0
# Tue, 08 Dec 2026 20:23:28 GMT
ENV GHOST_CLI_SHA=afc4ce08a018be8bbf8592c86af1cafc94a40cee
# Tue, 08 Dec 2026 20:23:28 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Tue, 08 Dec 2026 20:23:40 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Tue, 08 Dec 2026 20:23:40 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Tue, 08 Dec 2026 20:23:40 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Tue, 08 Dec 2026 20:23:40 GMT
ENV GHOST_VERSION=6.82.0
# Tue, 08 Dec 2026 20:24:10 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends g++ make python3; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Tue, 08 Dec 2026 20:24:11 GMT
WORKDIR /var/lib/ghost
# Tue, 08 Dec 2026 20:24:11 GMT
VOLUME [/var/lib/ghost/content]
# Tue, 08 Dec 2026 20:24:11 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 20:24:11 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 20:24:11 GMT
EXPOSE map[2368/tcp:{}]
# Tue, 08 Dec 2026 20:24:11 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a91b0b7a87666b52e2c664aeb242d0c929b898fe8c4bc5ee8493095c175dd00a`  
		Last Modified: Tue, 24 Nov 2026 04:43:33 GMT  
		Size: 3.3 KB (3305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39c6e77e2b8aaac8c41e361d47146661fa582ed40100519f225c9ad04fe27c79`  
		Last Modified: Tue, 24 Nov 2026 04:43:34 GMT  
		Size: 49.9 MB (49903742 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f1ba352bd2d94c2e4431afde1b4b13e4769ae9d655d8008a076f5098a62a08e1`  
		Last Modified: Tue, 24 Nov 2026 04:43:33 GMT  
		Size: 1.7 MB (1713023 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ab344e3c84533fcae757b7e9524cd91782fb54b556b1c646fbed525c778fb21`  
		Last Modified: Tue, 24 Nov 2026 04:43:33 GMT  
		Size: 445.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d77cf3771082d1698a6a0aa8f172e14392bf368e370e1e9b1f15217cdee4702f`  
		Last Modified: Tue, 08 Dec 2026 20:24:44 GMT  
		Size: 1.2 MB (1247970 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48a57de6235e4aee33320abdea9316518c7682bdd78a01d475d7b81486baf25f`  
		Last Modified: Tue, 08 Dec 2026 20:24:44 GMT  
		Size: 10.7 MB (10659966 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4da4c5ac3f27d62096787b42be09d72777d9ecd53f3a78b207317b42689fe132`  
		Last Modified: Tue, 08 Dec 2026 20:24:47 GMT  
		Size: 128.0 MB (128014286 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:530734955606488dcf0af6264c6aaff160a4e43b96be41689a9641a297718b87`  
		Last Modified: Tue, 08 Dec 2026 20:24:44 GMT  
		Size: 542.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6.82.0-bookworm` - unknown; unknown

```console
$ docker pull ghost@sha256:1c0db8b9449e2b3f8f48dbd0c75c4b0fd50ada6f4eb48eadc87792cda4a3e724
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4335255 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eaa604b7a3159ce8b325d8e903691d7e2f2d635e81b6c22ea4cb3f5f1bdbf788`

```dockerfile
```

-	Layers:
	-	`sha256:f0046295c2b9502f13c0861ab65866ac08418a61e04af129198e06ffe541a0a4`  
		Last Modified: Tue, 08 Dec 2026 20:24:44 GMT  
		Size: 4.3 MB (4300567 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8110ccaff80d07422475a4f2f8e23bcc3758da9f11c98bb6d12b80a44271d8f4`  
		Last Modified: Tue, 08 Dec 2026 20:24:44 GMT  
		Size: 34.7 KB (34688 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:6.82.0-bookworm` - linux; arm variant v7

```console
$ docker pull ghost@sha256:bcb81d805b15d1478b832488df0b9504af8546f73f65a07112a672da4b9ce0d2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **217.7 MB (217719626 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1781dd4b9a101c3ed3647d16ec265f975f489c94b582d6b2d8b2724b91e0c1e1`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 05:18:58 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Tue, 24 Nov 2026 05:19:20 GMT
ENV NODE_VERSION=22.23.5
# Tue, 24 Nov 2026 05:19:20 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       armhf) ARCH='armv7l' OPENSSL_ARCH='linux-armv4';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Tue, 24 Nov 2026 05:19:20 GMT
ENV YARN_VERSION=1.22.22
# Tue, 24 Nov 2026 05:19:34 GMT
RUN set -ex   && savedAptMark="$(apt-mark showmanual)"   && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr --no-install-recommends   && rm -rf /var/lib/apt/lists/*   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apt-mark auto '.*' > /dev/null   && { [ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; }   && find /usr/local -type f -executable -exec ldd '{}' ';'     | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'     | sort -u     | xargs -r dpkg-query --search     | cut -d: -f1     | sort -u     | xargs -r apt-mark manual   && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false   && yarn --version   && rm -rf /tmp/* # buildkit
# Tue, 24 Nov 2026 05:19:34 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 24 Nov 2026 05:19:34 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 24 Nov 2026 05:19:34 GMT
CMD ["node"]
# Tue, 08 Dec 2026 20:23:21 GMT
ENV GOSU_VERSION=1.19
# Tue, 08 Dec 2026 20:23:21 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 20:23:21 GMT
ENV NODE_ENV=production
# Tue, 08 Dec 2026 20:23:21 GMT
ENV GHOST_CLI_VERSION=1.35.0
# Tue, 08 Dec 2026 20:23:21 GMT
ENV GHOST_CLI_SHA=afc4ce08a018be8bbf8592c86af1cafc94a40cee
# Tue, 08 Dec 2026 20:23:21 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Tue, 08 Dec 2026 20:23:40 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Tue, 08 Dec 2026 20:23:40 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Tue, 08 Dec 2026 20:23:40 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Tue, 08 Dec 2026 20:23:40 GMT
ENV GHOST_VERSION=6.82.0
# Tue, 08 Dec 2026 20:24:23 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends g++ make python3; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Tue, 08 Dec 2026 20:24:23 GMT
WORKDIR /var/lib/ghost
# Tue, 08 Dec 2026 20:24:23 GMT
VOLUME [/var/lib/ghost/content]
# Tue, 08 Dec 2026 20:24:23 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 20:24:23 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 20:24:23 GMT
EXPOSE map[2368/tcp:{}]
# Tue, 08 Dec 2026 20:24:23 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:dbe4636f037e07987ed4c9269c75a4aa8678e0b031a1905bc2239bdd57cdf136`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 24.0 MB (23961330 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:33c45e435b05eb96cb4f3b76e6c9cf972efd06801e430db19557c988e6187cad`  
		Last Modified: Tue, 24 Nov 2026 05:19:47 GMT  
		Size: 3.3 KB (3307 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2694c8756acc2c87bbe88a85b7841c94803903314706ebdbb2b6da44ddad8853`  
		Last Modified: Tue, 24 Nov 2026 05:19:49 GMT  
		Size: 44.6 MB (44598478 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:95d11a0a8ed4de877349467f3599b98584772f5eb7ae856f38850d1d8852a9dd`  
		Last Modified: Tue, 24 Nov 2026 05:19:47 GMT  
		Size: 1.7 MB (1713188 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ab0fd6d432b8ead439ea7f99f89bbbfbf8e4e6c9f15eeb44f1f9270e6b99fac`  
		Last Modified: Tue, 24 Nov 2026 05:19:48 GMT  
		Size: 446.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7807291b59917b10d35c5b5af7e5aac881d5205a9f5e7ae967d467f2d6fce286`  
		Last Modified: Tue, 08 Dec 2026 20:25:03 GMT  
		Size: 1.2 MB (1214831 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:92c760d820e2fd3ad686065e46e557542a3e47e794facc60f83bfd7c00a9ad91`  
		Last Modified: Tue, 08 Dec 2026 20:25:04 GMT  
		Size: 17.6 MB (17592668 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4c9da0f433d26233b69d601bfac61628f5d74d2c3fa8e3206b1dce62c42ef924`  
		Last Modified: Tue, 08 Dec 2026 20:25:06 GMT  
		Size: 128.6 MB (128634805 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f9e8dad9e23f05ddb4f0753dcc9975496d21e493f2c1861976cb828bde4e837e`  
		Last Modified: Tue, 08 Dec 2026 20:25:03 GMT  
		Size: 541.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6.82.0-bookworm` - unknown; unknown

```console
$ docker pull ghost@sha256:aa2345d0f83f0a14832aaea9e708bb00468d3a42741493967ac37e2c989f6fba
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.4 MB (4371725 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7587725bfb9d1e58982205248277140acd1b2face6e1ee7bcf504a010acb83ab`

```dockerfile
```

-	Layers:
	-	`sha256:72da2b51d4cd8b7aa3a8236904333a0e2f8fa149c4a0a701fdef96d7520a4bfe`  
		Last Modified: Tue, 08 Dec 2026 20:25:03 GMT  
		Size: 4.3 MB (4336899 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e64e6c64512d8afdea86a8201b7db75d74b3cb7bc9157058577987a7ffc58f9c`  
		Last Modified: Tue, 08 Dec 2026 20:25:03 GMT  
		Size: 34.8 KB (34826 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:6.82.0-bookworm` - linux; arm64 variant v8

```console
$ docker pull ghost@sha256:f9605f8efaa7c04111df29e8894e9c8fa8f02b0743af7cf0008639d83bc9e47f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **220.1 MB (220055819 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9b9f3d65f4d39d39d9a326611e99701476f0faf02b2e4fa21954fa5454d4379d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:46:55 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Tue, 24 Nov 2026 04:47:15 GMT
ENV NODE_VERSION=22.23.5
# Tue, 24 Nov 2026 04:47:15 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       armhf) ARCH='armv7l' OPENSSL_ARCH='linux-armv4';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Tue, 24 Nov 2026 04:47:15 GMT
ENV YARN_VERSION=1.22.22
# Tue, 24 Nov 2026 04:47:28 GMT
RUN set -ex   && savedAptMark="$(apt-mark showmanual)"   && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr --no-install-recommends   && rm -rf /var/lib/apt/lists/*   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apt-mark auto '.*' > /dev/null   && { [ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; }   && find /usr/local -type f -executable -exec ldd '{}' ';'     | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'     | sort -u     | xargs -r dpkg-query --search     | cut -d: -f1     | sort -u     | xargs -r apt-mark manual   && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false   && yarn --version   && rm -rf /tmp/* # buildkit
# Tue, 24 Nov 2026 04:47:28 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 24 Nov 2026 04:47:28 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 24 Nov 2026 04:47:28 GMT
CMD ["node"]
# Tue, 08 Dec 2026 20:23:21 GMT
ENV GOSU_VERSION=1.19
# Tue, 08 Dec 2026 20:23:21 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 20:23:21 GMT
ENV NODE_ENV=production
# Tue, 08 Dec 2026 20:23:21 GMT
ENV GHOST_CLI_VERSION=1.35.0
# Tue, 08 Dec 2026 20:23:21 GMT
ENV GHOST_CLI_SHA=afc4ce08a018be8bbf8592c86af1cafc94a40cee
# Tue, 08 Dec 2026 20:23:21 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Tue, 08 Dec 2026 20:23:35 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Tue, 08 Dec 2026 20:23:35 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Tue, 08 Dec 2026 20:23:35 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Tue, 08 Dec 2026 20:23:35 GMT
ENV GHOST_VERSION=6.82.0
# Tue, 08 Dec 2026 20:24:04 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends g++ make python3; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Tue, 08 Dec 2026 20:24:05 GMT
WORKDIR /var/lib/ghost
# Tue, 08 Dec 2026 20:24:05 GMT
VOLUME [/var/lib/ghost/content]
# Tue, 08 Dec 2026 20:24:05 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 20:24:05 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 20:24:05 GMT
EXPOSE map[2368/tcp:{}]
# Tue, 08 Dec 2026 20:24:05 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:7f1aa0b5c351d0542b2066749ed47608e5873bcdd1fd14f4df6f0a05cac02f8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:09 GMT  
		Size: 28.1 MB (28144305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ffa9850d80ac251f798759e70d13f5b23247104cdbc29529ac33da67803dc709`  
		Last Modified: Tue, 24 Nov 2026 04:47:43 GMT  
		Size: 3.3 KB (3303 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8bb20b278fc7393990169b04560e84cec5828651fc1a4a2d22be8db47adac174`  
		Last Modified: Tue, 24 Nov 2026 04:47:45 GMT  
		Size: 50.0 MB (50044390 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:554452bf9594dae031b6e20e06e2df5ca7da3a17616a5ffb88c74d50d7acffa8`  
		Last Modified: Tue, 24 Nov 2026 04:47:44 GMT  
		Size: 1.7 MB (1713007 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9fe1c356e323ea430bdf1f8946cf3a3bb4ce90445f22aefeb16b63f931d0f007`  
		Last Modified: Tue, 24 Nov 2026 04:47:44 GMT  
		Size: 446.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:76e0a76a74c2f5f08ab71dcd75c70f6c745da06f407671dea9413824e62b4869`  
		Last Modified: Tue, 08 Dec 2026 20:24:46 GMT  
		Size: 1.2 MB (1201957 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eb14063b8a4518241f03743b12a081e15d43239729086f241114c99e43071a11`  
		Last Modified: Tue, 08 Dec 2026 20:24:47 GMT  
		Size: 10.7 MB (10661459 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2ca3930163adfe9bf2503c2a39bf32d1a5acea599287b4b334ecc46ae9564b1d`  
		Last Modified: Tue, 08 Dec 2026 20:24:49 GMT  
		Size: 128.3 MB (128286380 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ee9aa77f3548aed05eeab455a44a2e176e23c0e572f91e4ec009693a61d693c`  
		Last Modified: Tue, 08 Dec 2026 20:24:46 GMT  
		Size: 540.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6.82.0-bookworm` - unknown; unknown

```console
$ docker pull ghost@sha256:e4cfc6bf91e2c7592dae780221e7cf2cccbeacbf320c0dc134358dd812c85561
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4335766 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3845f257dcaf4dd108c814b3802dab554677d9f03e0c5cdf5640cbed6c148b42`

```dockerfile
```

-	Layers:
	-	`sha256:6116af5170a2071e79d8aa461f71f31629a99a04d4a327161ad60127c10ede7a`  
		Last Modified: Tue, 08 Dec 2026 20:24:46 GMT  
		Size: 4.3 MB (4300896 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4667fb7da3f24da856187feaec928e665c4a09621d73184613a64de11f09cab3`  
		Last Modified: Tue, 08 Dec 2026 20:24:46 GMT  
		Size: 34.9 KB (34870 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:6.82.0-next`

```console
$ docker pull ghost@sha256:335d35172f34f222261b5bef2d01aea7751554d119039c50abfd263e916b639c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ghost:6.82.0-next` - linux; amd64

```console
$ docker pull ghost@sha256:700e0038070b43c9f00c3102c2ded3586b63efce7857110211cf59436cf6abc7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **148.7 MB (148703219 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c8cc445df0af16fdee794c4d59c6c090c1da589357ca9c660ffd7c76e384ae1a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Tue, 01 Dec 2026 00:19:38 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Tue, 01 Dec 2026 00:20:00 GMT
ENV NODE_VERSION=26.14.0
# Tue, 01 Dec 2026 00:20:00 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       s390x) ARCH='s390x' OPENSSL_ARCH='linux*-s390x';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Tue, 01 Dec 2026 00:20:00 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 01 Dec 2026 00:20:00 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 01 Dec 2026 00:20:00 GMT
CMD ["node"]
# Tue, 08 Dec 2026 20:24:47 GMT
ENV GOSU_VERSION=1.19
# Tue, 08 Dec 2026 20:24:47 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-mark manual ca-certificates > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 20:24:47 GMT
RUN set -eux; 	deluser node; 	rm -rf /home/node; 	groupadd --gid 1000 ghost; 	useradd --uid 1000 --gid 1000 --home-dir /home/ghost --no-create-home --shell /bin/bash ghost # buildkit
# Tue, 08 Dec 2026 20:24:47 GMT
ENV GHOST_INSTALL=/home/ghost
# Tue, 08 Dec 2026 20:24:47 GMT
ENV GHOST_CONTENT=/home/ghost/content
# Tue, 08 Dec 2026 20:24:47 GMT
ENV GHOST_VERSION=6.82.0
# Tue, 08 Dec 2026 20:24:47 GMT
ENV GHOST_SOURCE=https://github.com/TryGhost/Ghost/archive/refs/tags/v6.82.0.tar.gz
# Tue, 08 Dec 2026 20:24:47 GMT
ENV GHOST_SOURCE_SHA256=d48fe2608cfcb4d31c4e883e6cae460d586e8d718c559bee067c2657f245b70c
# Tue, 08 Dec 2026 20:24:47 GMT
ENV GHOST_THEME_SOURCE_VERSION=1.7.7
# Tue, 08 Dec 2026 20:24:47 GMT
ENV GHOST_THEME_SOURCE=https://github.com/TryGhost/Source/archive/refs/tags/v1.7.7.tar.gz
# Tue, 08 Dec 2026 20:24:47 GMT
ENV GHOST_THEME_SOURCE_SHA256=cac7a6b0406a73bf62333d53a4955eed88f7ec9713abffd62a974435bd815056
# Tue, 08 Dec 2026 20:25:48 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates wget; 		preBuild="$(find /root /tmp -mindepth 1 | sort)"; 	buildTmp="$(mktemp -d)"; 	mkdir "$buildTmp/home" "$buildTmp/tmp"; 	export HOME="$buildTmp/home" TMPDIR="$buildTmp/tmp" XDG_CACHE_HOME="$buildTmp/cache" XDG_DATA_HOME="$buildTmp/data" npm_config_cache="$buildTmp/npm"; 		npm install --global --prefix "$buildTmp/corepack" corepack@0.37.0; 	export PATH="$buildTmp/corepack/bin:$PATH"; 	corepack enable --install-directory "$buildTmp/corepack/bin"; 		src=/usr/src/ghost; 	mkdir -p "$src"; 	cd "$src"; 	wget -O ghost.tar.gz "$GHOST_SOURCE"; 	echo "$GHOST_SOURCE_SHA256  ghost.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file ghost.tar.gz --strip-components=1; 	rm ghost.tar.gz; 	[ "$(node -p 'require("./ghost/package.json").version')" = "$GHOST_VERSION" ]; 		themeDir='ghost/content/themes/source'; 	mkdir -p "$themeDir"; 	wget -O source.tar.gz "$GHOST_THEME_SOURCE"; 	echo "$GHOST_THEME_SOURCE_SHA256  source.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file source.tar.gz --strip-components=1 --directory "$themeDir"; 	rm source.tar.gz; 	[ "$(node -p 'require(process.argv[1]).version' "./$themeDir/package.json")" = "$GHOST_THEME_SOURCE_VERSION" ]; 		export pnpm_config_enable_global_virtual_store=false CI=true NX_NO_CLOUD=true NX_DAEMON=false NX_TUI=false HUSKY=0; 		pnpm install --frozen-lockfile --no-runtime; 		pnpm --filter-prod 'ghost^...' --recursive run build; 	pnpm --filter ghost run build:tsc; 	pnpm --filter ghost run build:assets; 	GHOST_BUILD_VERSION="$GHOST_VERSION" pnpm nx run @tryghost/admin:build; 	[ -f ghost/core/built/admin/index.html ]; 	[ -d ghost/core/built/embed-renderer ]; 		pnpm --filter ghost --config.inject-workspace-packages=true deploy --prod "$GHOST_INSTALL"; 		cd /; 	rm -rf "$src" "$buildTmp"; 		cd "$GHOST_INSTALL"; 	node scripts/prune.mts "$GHOST_INSTALL" --profile=image; 		ln -s config.production.json config.development.json; 		mv content content.orig; 	mkdir content; 	[ -f content.orig/themes/source/package.json ]; 		chown -R ghost:ghost "$GHOST_INSTALL"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		unset HOME TMPDIR; 	newTmp="$(find /tmp -mindepth 1 -maxdepth 1 | grep -vxF "$preBuild" || :)"; 	[ -z "$newTmp" ] || rm -rf $newTmp; 	leftovers="$(find /root /tmp -mindepth 1 | grep -vxF "$preBuild" || :)"; 	if [ -n "$leftovers" ]; then echo >&2 "error: the build left files behind:"; echo >&2 "$leftovers"; exit 1; fi; 		node --version; 	gosu ghost node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Tue, 08 Dec 2026 20:25:48 GMT
ENV NODE_ENV=production
# Tue, 08 Dec 2026 20:25:48 GMT
COPY --chown=ghost:ghost config.production.json /home/ghost/ # buildkit
# Tue, 08 Dec 2026 20:25:49 GMT
RUN set -eux; 	chmod 1777 "$GHOST_CONTENT"; 	cd "$GHOST_INSTALL"; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_VERSION" ]; 	node -e 'JSON.parse(require("fs").readFileSync("config.production.json"))'; 	[ "$(readlink -f config.development.json)" = "$GHOST_INSTALL/config.production.json" ] # buildkit
# Tue, 08 Dec 2026 20:25:49 GMT
WORKDIR /home/ghost
# Tue, 08 Dec 2026 20:25:49 GMT
VOLUME [/home/ghost/content]
# Tue, 08 Dec 2026 20:25:49 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 20:25:49 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 20:25:49 GMT
EXPOSE map[2368/tcp:{}]
# Tue, 08 Dec 2026 20:25:49 GMT
CMD ["node" "index.js"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2cb86a4eb5284ec72da809ad977e4d13686f0966363c99464bf9139cc327d11b`  
		Last Modified: Tue, 01 Dec 2026 00:20:15 GMT  
		Size: 3.3 KB (3305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79c0f528fa703486624b632f3e0029a5cc32ac4af417a77eda368d42b9284577`  
		Last Modified: Tue, 01 Dec 2026 00:20:17 GMT  
		Size: 56.9 MB (56918157 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a09c8d128be6c84ebc2b6c36ff70b00dea548a447cf039f9b777a805444dd2a1`  
		Last Modified: Tue, 01 Dec 2026 00:20:15 GMT  
		Size: 447.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9a71eb21e97c1c5929c3063f3fd54c24bcbb0d34d349ae42cd904ee8aa216847`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 5.1 MB (5051845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fcd9c641bea7e1381cf5fdeda74d98f0961661bd94a71e1dba8805e19b2b8b1e`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 1.2 KB (1242 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ff539f1d52a16fe54cd7630f81a7e17d4351f201ad1c36f242213ef63d98cc9`  
		Last Modified: Tue, 08 Dec 2026 20:26:11 GMT  
		Size: 56.9 MB (56883654 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a255b44bc1d9242950fda9b4d1e770324614fe75b0480d6beb0d7cfb86ece09`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 379.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:810382727b913c8b1cb1503bc69d17042cdbb830adf0589807d7328507e45cdd`  
		Last Modified: Tue, 08 Dec 2026 20:26:10 GMT  
		Size: 147.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:17aa05fbec53c9baa2e91f80d274d7dd0377f2e0c5b3e08621194080cd5e8ae4`  
		Last Modified: Tue, 08 Dec 2026 20:26:11 GMT  
		Size: 1.8 KB (1829 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6.82.0-next` - unknown; unknown

```console
$ docker pull ghost@sha256:c3a2020bc125723dda325c316cde983ca02a7069d4c563535395b1ca8c0646db
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3664128 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7d4e1567ee12aef6718eb894c2bea837cd83e86c72af0428259bd07713f332df`

```dockerfile
```

-	Layers:
	-	`sha256:06099b9ba7131e17f5836ebd7b5733a042f43fa1fbfee5078f9f68c75055fe3d`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 3.6 MB (3620127 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:89dc135f7cf2f94265051279604b8667f7b880f3ce7d73433564d847e693d45e`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 44.0 KB (44001 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:6.82.0-next` - linux; arm64 variant v8

```console
$ docker pull ghost@sha256:a32796e774f0cb6d4cc3a65c7fa79241f289f36cbf7dfaf1a40de6d2a72f449b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **149.2 MB (149155015 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8e5eba44cadcf1d51c2f8c06cc670b62950554559d2bf74dd183778997ef016a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Tue, 01 Dec 2026 00:19:19 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Tue, 01 Dec 2026 00:19:43 GMT
ENV NODE_VERSION=26.14.0
# Tue, 01 Dec 2026 00:19:43 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       s390x) ARCH='s390x' OPENSSL_ARCH='linux*-s390x';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Tue, 01 Dec 2026 00:19:43 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 01 Dec 2026 00:19:43 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 01 Dec 2026 00:19:43 GMT
CMD ["node"]
# Tue, 08 Dec 2026 20:26:36 GMT
ENV GOSU_VERSION=1.19
# Tue, 08 Dec 2026 20:26:36 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-mark manual ca-certificates > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 20:26:37 GMT
RUN set -eux; 	deluser node; 	rm -rf /home/node; 	groupadd --gid 1000 ghost; 	useradd --uid 1000 --gid 1000 --home-dir /home/ghost --no-create-home --shell /bin/bash ghost # buildkit
# Tue, 08 Dec 2026 20:26:37 GMT
ENV GHOST_INSTALL=/home/ghost
# Tue, 08 Dec 2026 20:26:37 GMT
ENV GHOST_CONTENT=/home/ghost/content
# Tue, 08 Dec 2026 20:26:37 GMT
ENV GHOST_VERSION=6.82.0
# Tue, 08 Dec 2026 20:26:37 GMT
ENV GHOST_SOURCE=https://github.com/TryGhost/Ghost/archive/refs/tags/v6.82.0.tar.gz
# Tue, 08 Dec 2026 20:26:37 GMT
ENV GHOST_SOURCE_SHA256=d48fe2608cfcb4d31c4e883e6cae460d586e8d718c559bee067c2657f245b70c
# Tue, 08 Dec 2026 20:26:37 GMT
ENV GHOST_THEME_SOURCE_VERSION=1.7.7
# Tue, 08 Dec 2026 20:26:37 GMT
ENV GHOST_THEME_SOURCE=https://github.com/TryGhost/Source/archive/refs/tags/v1.7.7.tar.gz
# Tue, 08 Dec 2026 20:26:37 GMT
ENV GHOST_THEME_SOURCE_SHA256=cac7a6b0406a73bf62333d53a4955eed88f7ec9713abffd62a974435bd815056
# Tue, 08 Dec 2026 20:27:40 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates wget; 		preBuild="$(find /root /tmp -mindepth 1 | sort)"; 	buildTmp="$(mktemp -d)"; 	mkdir "$buildTmp/home" "$buildTmp/tmp"; 	export HOME="$buildTmp/home" TMPDIR="$buildTmp/tmp" XDG_CACHE_HOME="$buildTmp/cache" XDG_DATA_HOME="$buildTmp/data" npm_config_cache="$buildTmp/npm"; 		npm install --global --prefix "$buildTmp/corepack" corepack@0.37.0; 	export PATH="$buildTmp/corepack/bin:$PATH"; 	corepack enable --install-directory "$buildTmp/corepack/bin"; 		src=/usr/src/ghost; 	mkdir -p "$src"; 	cd "$src"; 	wget -O ghost.tar.gz "$GHOST_SOURCE"; 	echo "$GHOST_SOURCE_SHA256  ghost.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file ghost.tar.gz --strip-components=1; 	rm ghost.tar.gz; 	[ "$(node -p 'require("./ghost/package.json").version')" = "$GHOST_VERSION" ]; 		themeDir='ghost/content/themes/source'; 	mkdir -p "$themeDir"; 	wget -O source.tar.gz "$GHOST_THEME_SOURCE"; 	echo "$GHOST_THEME_SOURCE_SHA256  source.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file source.tar.gz --strip-components=1 --directory "$themeDir"; 	rm source.tar.gz; 	[ "$(node -p 'require(process.argv[1]).version' "./$themeDir/package.json")" = "$GHOST_THEME_SOURCE_VERSION" ]; 		export pnpm_config_enable_global_virtual_store=false CI=true NX_NO_CLOUD=true NX_DAEMON=false NX_TUI=false HUSKY=0; 		pnpm install --frozen-lockfile --no-runtime; 		pnpm --filter-prod 'ghost^...' --recursive run build; 	pnpm --filter ghost run build:tsc; 	pnpm --filter ghost run build:assets; 	GHOST_BUILD_VERSION="$GHOST_VERSION" pnpm nx run @tryghost/admin:build; 	[ -f ghost/core/built/admin/index.html ]; 	[ -d ghost/core/built/embed-renderer ]; 		pnpm --filter ghost --config.inject-workspace-packages=true deploy --prod "$GHOST_INSTALL"; 		cd /; 	rm -rf "$src" "$buildTmp"; 		cd "$GHOST_INSTALL"; 	node scripts/prune.mts "$GHOST_INSTALL" --profile=image; 		ln -s config.production.json config.development.json; 		mv content content.orig; 	mkdir content; 	[ -f content.orig/themes/source/package.json ]; 		chown -R ghost:ghost "$GHOST_INSTALL"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		unset HOME TMPDIR; 	newTmp="$(find /tmp -mindepth 1 -maxdepth 1 | grep -vxF "$preBuild" || :)"; 	[ -z "$newTmp" ] || rm -rf $newTmp; 	leftovers="$(find /root /tmp -mindepth 1 | grep -vxF "$preBuild" || :)"; 	if [ -n "$leftovers" ]; then echo >&2 "error: the build left files behind:"; echo >&2 "$leftovers"; exit 1; fi; 		node --version; 	gosu ghost node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Tue, 08 Dec 2026 20:27:40 GMT
ENV NODE_ENV=production
# Tue, 08 Dec 2026 20:27:40 GMT
COPY --chown=ghost:ghost config.production.json /home/ghost/ # buildkit
# Tue, 08 Dec 2026 20:27:40 GMT
RUN set -eux; 	chmod 1777 "$GHOST_CONTENT"; 	cd "$GHOST_INSTALL"; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_VERSION" ]; 	node -e 'JSON.parse(require("fs").readFileSync("config.production.json"))'; 	[ "$(readlink -f config.development.json)" = "$GHOST_INSTALL/config.production.json" ] # buildkit
# Tue, 08 Dec 2026 20:27:40 GMT
WORKDIR /home/ghost
# Tue, 08 Dec 2026 20:27:40 GMT
VOLUME [/home/ghost/content]
# Tue, 08 Dec 2026 20:27:40 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 20:27:40 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 20:27:40 GMT
EXPOSE map[2368/tcp:{}]
# Tue, 08 Dec 2026 20:27:40 GMT
CMD ["node" "index.js"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:05f189f030f5abacf831d8639b56e84bbdcf20fb84bae5ed0445659f03c7f90e`  
		Last Modified: Tue, 01 Dec 2026 00:20:00 GMT  
		Size: 3.3 KB (3308 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79acb826898ffaeb4849920518c87d9b727c4483db40d3751741fb815d8e6d36`  
		Last Modified: Tue, 01 Dec 2026 00:20:02 GMT  
		Size: 56.5 MB (56451698 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4ab6a07618aa405e652bfd11b9ac70f2977fdec60132c4e1124f1a774399ae33`  
		Last Modified: Tue, 01 Dec 2026 00:20:00 GMT  
		Size: 448.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3ab5e033191ec3b025ae6e87d38c40891c9f484414540225f773a3b42dc6626f`  
		Last Modified: Tue, 08 Dec 2026 20:28:03 GMT  
		Size: 5.3 MB (5347213 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:854cde0e57db4944fbfd3757d49548d132ef015c2cc24eff48bcbdedd9c3f0a8`  
		Last Modified: Tue, 08 Dec 2026 20:28:03 GMT  
		Size: 1.3 KB (1253 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8ac8123a5891a9fe6ca3c962efeeaa5a5ca9a2aa3c6bfcfa991423a6959689d`  
		Last Modified: Tue, 08 Dec 2026 20:28:05 GMT  
		Size: 57.2 MB (57150675 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:412ab927d9387c62919528573ad836aa590a4fc0b99b8577b5ac9dde77d3a176`  
		Last Modified: Tue, 08 Dec 2026 20:28:03 GMT  
		Size: 378.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9c236ceae8b1b3b45fb599a7b80397e1797bdf4908db65c063abe5ed29579ee`  
		Last Modified: Tue, 08 Dec 2026 20:28:04 GMT  
		Size: 146.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1b12a141a6615880ffcfbd246822450b1e6e58cfde93cf29962b3a25f0d59cb1`  
		Last Modified: Tue, 08 Dec 2026 20:28:04 GMT  
		Size: 1.8 KB (1830 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6.82.0-next` - unknown; unknown

```console
$ docker pull ghost@sha256:8644705ffdf51223b19e8db540864fc6a101b0f1c0dee24dccba15ff0d7a7257
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3664652 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c0117c07432c05ae0216f7a903215a66b2604e179a2f3998037f330654de6efb`

```dockerfile
```

-	Layers:
	-	`sha256:b4913fcf81a54b27d181cd30df7f473da939a53ee2b83f3051303a2d406ea10d`  
		Last Modified: Tue, 08 Dec 2026 20:28:03 GMT  
		Size: 3.6 MB (3620456 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9b9ff70b230e67fbc850d0f59e28ac415af6c71a78ad5dd675113aa7ef60adec`  
		Last Modified: Tue, 08 Dec 2026 20:28:03 GMT  
		Size: 44.2 KB (44196 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:6.82.0-next-alpine`

```console
$ docker pull ghost@sha256:7d97dc6a97a23327cf49b0fb778f64f766ad3a576d6da89859a8689b009c89b5
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ghost:6.82.0-next-alpine` - linux; amd64

```console
$ docker pull ghost@sha256:db86725ac2c821e2f47abecb6f1238e3bec46217b1aaefc27956cac5cb42bf7e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **120.7 MB (120668398 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a4a4d6ecc46ba5e8c987e091de50349d88eb393e35fdbddc077bce3cab4f32a7`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","index.js"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Tue, 01 Dec 2026 00:18:52 GMT
ENV NODE_VERSION=26.14.0
# Tue, 01 Dec 2026 00:18:52 GMT
RUN addgroup -g 1000 node     && adduser -u 1000 -G node -s /bin/sh -D node     && apk add --no-cache         libatomic         libstdc++     && apk add --no-cache --virtual .build-deps         gnupg         curl     && ARCH= OPENSSL_ARCH='linux*' && alpineArch="$(apk --print-arch)"       && case "${alpineArch##*-}" in         x86_64) ARCH='x64' OPENSSL_ARCH=linux-x86_64;;         aarch64) OPENSSL_ARCH=linux-aarch64;;         *) echo "unsupported architecture"; exit 1 ;;       esac     && export GNUPGHOME="$(mktemp -d)"     && set -ex     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do         { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||         { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done   && if [ "$ARCH" = "x64" ]; then     curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && ln -s /usr/local/bin/node /usr/local/bin/nodejs;   else     echo "Building from source"     && apk add --no-cache --virtual .build-deps-full         binutils-gold         g++         gcc         libgcc         linux-headers         make         python3         py-setuptools         rust         cargo     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xf "node-v$NODE_VERSION.tar.xz"     && cd "node-v$NODE_VERSION"     && ./configure     && make -j$(getconf _NPROCESSORS_ONLN) V=     && make install     && apk del .build-deps-full     && cd ..     && rm -Rf "node-v$NODE_VERSION"     && rm "node-v$NODE_VERSION.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt;   fi   && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;   && apk del .build-deps   && node --version   && npm --version   && rm -rf /tmp/* # buildkit
# Tue, 01 Dec 2026 00:18:52 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 01 Dec 2026 00:18:52 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 01 Dec 2026 00:18:52 GMT
CMD ["node"]
# Tue, 08 Dec 2026 20:24:57 GMT
ENV GOSU_VERSION=1.19
# Tue, 08 Dec 2026 20:24:57 GMT
RUN set -eux; 	apk add --no-cache --virtual .gosu-deps ca-certificates dpkg gnupg; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 20:24:57 GMT
RUN set -eux; 	deluser node; 	rm -rf /home/node; 	addgroup -g 1000 ghost; 	adduser -u 1000 -G ghost -h /home/ghost -s /bin/sh -H -D ghost # buildkit
# Tue, 08 Dec 2026 20:24:57 GMT
ENV GHOST_INSTALL=/home/ghost
# Tue, 08 Dec 2026 20:24:57 GMT
ENV GHOST_CONTENT=/home/ghost/content
# Tue, 08 Dec 2026 20:24:57 GMT
ENV GHOST_VERSION=6.82.0
# Tue, 08 Dec 2026 20:24:57 GMT
ENV GHOST_SOURCE=https://github.com/TryGhost/Ghost/archive/refs/tags/v6.82.0.tar.gz
# Tue, 08 Dec 2026 20:24:57 GMT
ENV GHOST_SOURCE_SHA256=d48fe2608cfcb4d31c4e883e6cae460d586e8d718c559bee067c2657f245b70c
# Tue, 08 Dec 2026 20:24:57 GMT
ENV GHOST_THEME_SOURCE_VERSION=1.7.7
# Tue, 08 Dec 2026 20:24:57 GMT
ENV GHOST_THEME_SOURCE=https://github.com/TryGhost/Source/archive/refs/tags/v1.7.7.tar.gz
# Tue, 08 Dec 2026 20:24:57 GMT
ENV GHOST_THEME_SOURCE_SHA256=cac7a6b0406a73bf62333d53a4955eed88f7ec9713abffd62a974435bd815056
# Tue, 08 Dec 2026 20:25:51 GMT
RUN set -eux; 	preBuild="$(find /root /tmp -mindepth 1 | sort)"; 	buildTmp="$(mktemp -d)"; 	mkdir "$buildTmp/home" "$buildTmp/tmp"; 	export HOME="$buildTmp/home" TMPDIR="$buildTmp/tmp" XDG_CACHE_HOME="$buildTmp/cache" XDG_DATA_HOME="$buildTmp/data" npm_config_cache="$buildTmp/npm"; 		npm install --global --prefix "$buildTmp/corepack" corepack@0.37.0; 	export PATH="$buildTmp/corepack/bin:$PATH"; 	corepack enable --install-directory "$buildTmp/corepack/bin"; 		src=/usr/src/ghost; 	mkdir -p "$src"; 	cd "$src"; 	wget -O ghost.tar.gz "$GHOST_SOURCE"; 	echo "$GHOST_SOURCE_SHA256  ghost.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file ghost.tar.gz --strip-components=1; 	rm ghost.tar.gz; 	[ "$(node -p 'require("./ghost/package.json").version')" = "$GHOST_VERSION" ]; 		themeDir='ghost/content/themes/source'; 	mkdir -p "$themeDir"; 	wget -O source.tar.gz "$GHOST_THEME_SOURCE"; 	echo "$GHOST_THEME_SOURCE_SHA256  source.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file source.tar.gz --strip-components=1 --directory "$themeDir"; 	rm source.tar.gz; 	[ "$(node -p 'require(process.argv[1]).version' "./$themeDir/package.json")" = "$GHOST_THEME_SOURCE_VERSION" ]; 		export pnpm_config_enable_global_virtual_store=false CI=true NX_NO_CLOUD=true NX_DAEMON=false NX_TUI=false HUSKY=0; 		pnpm install --frozen-lockfile --no-runtime; 		pnpm --filter-prod 'ghost^...' --recursive run build; 	pnpm --filter ghost run build:tsc; 	pnpm --filter ghost run build:assets; 	GHOST_BUILD_VERSION="$GHOST_VERSION" pnpm nx run @tryghost/admin:build; 	[ -f ghost/core/built/admin/index.html ]; 	[ -d ghost/core/built/embed-renderer ]; 		pnpm --filter ghost --config.inject-workspace-packages=true deploy --prod "$GHOST_INSTALL"; 		cd /; 	rm -rf "$src" "$buildTmp"; 		cd "$GHOST_INSTALL"; 	node scripts/prune.mts "$GHOST_INSTALL" --profile=image; 		ln -s config.production.json config.development.json; 		mv content content.orig; 	mkdir content; 	[ -f content.orig/themes/source/package.json ]; 		chown -R ghost:ghost "$GHOST_INSTALL"; 		unset HOME TMPDIR; 	newTmp="$(find /tmp -mindepth 1 -maxdepth 1 | grep -vxF "$preBuild" || :)"; 	[ -z "$newTmp" ] || rm -rf $newTmp; 	leftovers="$(find /root /tmp -mindepth 1 | grep -vxF "$preBuild" || :)"; 	if [ -n "$leftovers" ]; then echo >&2 "error: the build left files behind:"; echo >&2 "$leftovers"; exit 1; fi; 		node --version; 	gosu ghost node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Tue, 08 Dec 2026 20:25:51 GMT
ENV NODE_ENV=production
# Tue, 08 Dec 2026 20:25:51 GMT
COPY --chown=ghost:ghost config.production.json /home/ghost/ # buildkit
# Tue, 08 Dec 2026 20:25:51 GMT
RUN set -eux; 	chmod 1777 "$GHOST_CONTENT"; 	cd "$GHOST_INSTALL"; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_VERSION" ]; 	node -e 'JSON.parse(require("fs").readFileSync("config.production.json"))'; 	[ "$(readlink -f config.development.json)" = "$GHOST_INSTALL/config.production.json" ] # buildkit
# Tue, 08 Dec 2026 20:25:52 GMT
WORKDIR /home/ghost
# Tue, 08 Dec 2026 20:25:52 GMT
VOLUME [/home/ghost/content]
# Tue, 08 Dec 2026 20:25:52 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 20:25:52 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 20:25:52 GMT
EXPOSE map[2368/tcp:{}]
# Tue, 08 Dec 2026 20:25:52 GMT
CMD ["node" "index.js"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ae9428408b03347bfe6137c1f1cbad3e22a19f17db154b2aefff7d1e29407d47`  
		Last Modified: Tue, 01 Dec 2026 00:19:07 GMT  
		Size: 59.1 MB (59142696 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a40554055df01ee5ac7e87cb43526cdb0d8542d23668a0b32f1ee1a889779a9c`  
		Last Modified: Tue, 01 Dec 2026 00:19:05 GMT  
		Size: 443.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ae7a614b24d43b48a5a8508e16d3a2c1e8a84029e17bc61e840ffd79611c160`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 901.0 KB (901003 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:263645e07b63d9eed1f8eabec6bbd4a900b7dc37c5d736d51391d20380d8883d`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 934.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8b692e9013a66b1ef63e72e4a28b88602a1ca7c57a5fbf23b31b38cc8be1c2d5`  
		Last Modified: Tue, 08 Dec 2026 20:26:10 GMT  
		Size: 56.8 MB (56767270 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8844f4b10750f9b1d1003f61b221e0a766aef26446bb57c195ef087932056cc6`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 377.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:db1af3eb145e631a84e9c5aef630c44f65ad39690a8497898f1462e7faf76e87`  
		Last Modified: Tue, 08 Dec 2026 20:26:10 GMT  
		Size: 144.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:10fbf0eb0e06c31d1c702bd3d2f40731e34532109520fcd9e25f2b4d4ce13325`  
		Last Modified: Tue, 08 Dec 2026 20:26:10 GMT  
		Size: 1.8 KB (1826 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6.82.0-next-alpine` - unknown; unknown

```console
$ docker pull ghost@sha256:c35d70c81f34c89349b3900c9438af8a4d20b158c4eb81110ea73211fc8316d9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.6 MB (1637573 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8c2fc4b7ebe7fcabe312a0a5313babcd401084bc7bbac1aa7c080c3070dbd847`

```dockerfile
```

-	Layers:
	-	`sha256:d3e6236d617532ea0b178f36f9c0acb545e5bd57167611942c9adb9414c8ffa3`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 1.6 MB (1597419 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c3c24069efc78f96fc0f0c4b2f0c17cb27e2dccb41df0b4294bb5524a84978d9`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 40.2 KB (40154 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:6.82.0-next-alpine` - linux; arm64 variant v8

```console
$ docker pull ghost@sha256:940234305e2b241d3b2e4f8c45525a480661818d5c39fb25ad15a47ea8aec26c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **126.1 MB (126087140 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e35cee72700a5ade1f3c54eedf757cc0cec4472d1be559c3e46db69bb312d6b3`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","index.js"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Tue, 01 Dec 2026 01:08:09 GMT
ENV NODE_VERSION=26.14.0
# Tue, 01 Dec 2026 01:08:09 GMT
RUN addgroup -g 1000 node     && adduser -u 1000 -G node -s /bin/sh -D node     && apk add --no-cache         libatomic         libstdc++     && apk add --no-cache --virtual .build-deps         gnupg         curl     && ARCH= OPENSSL_ARCH='linux*' && alpineArch="$(apk --print-arch)"       && case "${alpineArch##*-}" in         x86_64) ARCH='x64' OPENSSL_ARCH=linux-x86_64;;         aarch64) OPENSSL_ARCH=linux-aarch64;;         *) echo "unsupported architecture"; exit 1 ;;       esac     && export GNUPGHOME="$(mktemp -d)"     && set -ex     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do         { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||         { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done   && if [ "$ARCH" = "x64" ]; then     curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && ln -s /usr/local/bin/node /usr/local/bin/nodejs;   else     echo "Building from source"     && apk add --no-cache --virtual .build-deps-full         binutils-gold         g++         gcc         libgcc         linux-headers         make         python3         py-setuptools         rust         cargo     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xf "node-v$NODE_VERSION.tar.xz"     && cd "node-v$NODE_VERSION"     && ./configure     && make -j$(getconf _NPROCESSORS_ONLN) V=     && make install     && apk del .build-deps-full     && cd ..     && rm -Rf "node-v$NODE_VERSION"     && rm "node-v$NODE_VERSION.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt;   fi   && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;   && apk del .build-deps   && node --version   && npm --version   && rm -rf /tmp/* # buildkit
# Tue, 01 Dec 2026 01:08:09 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 01 Dec 2026 01:08:09 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 01 Dec 2026 01:08:09 GMT
CMD ["node"]
# Tue, 08 Dec 2026 20:26:25 GMT
ENV GOSU_VERSION=1.19
# Tue, 08 Dec 2026 20:26:25 GMT
RUN set -eux; 	apk add --no-cache --virtual .gosu-deps ca-certificates dpkg gnupg; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 20:26:25 GMT
RUN set -eux; 	deluser node; 	rm -rf /home/node; 	addgroup -g 1000 ghost; 	adduser -u 1000 -G ghost -h /home/ghost -s /bin/sh -H -D ghost # buildkit
# Tue, 08 Dec 2026 20:26:25 GMT
ENV GHOST_INSTALL=/home/ghost
# Tue, 08 Dec 2026 20:26:25 GMT
ENV GHOST_CONTENT=/home/ghost/content
# Tue, 08 Dec 2026 20:26:25 GMT
ENV GHOST_VERSION=6.82.0
# Tue, 08 Dec 2026 20:26:25 GMT
ENV GHOST_SOURCE=https://github.com/TryGhost/Ghost/archive/refs/tags/v6.82.0.tar.gz
# Tue, 08 Dec 2026 20:26:25 GMT
ENV GHOST_SOURCE_SHA256=d48fe2608cfcb4d31c4e883e6cae460d586e8d718c559bee067c2657f245b70c
# Tue, 08 Dec 2026 20:26:25 GMT
ENV GHOST_THEME_SOURCE_VERSION=1.7.7
# Tue, 08 Dec 2026 20:26:25 GMT
ENV GHOST_THEME_SOURCE=https://github.com/TryGhost/Source/archive/refs/tags/v1.7.7.tar.gz
# Tue, 08 Dec 2026 20:26:25 GMT
ENV GHOST_THEME_SOURCE_SHA256=cac7a6b0406a73bf62333d53a4955eed88f7ec9713abffd62a974435bd815056
# Tue, 08 Dec 2026 20:27:28 GMT
RUN set -eux; 	preBuild="$(find /root /tmp -mindepth 1 | sort)"; 	buildTmp="$(mktemp -d)"; 	mkdir "$buildTmp/home" "$buildTmp/tmp"; 	export HOME="$buildTmp/home" TMPDIR="$buildTmp/tmp" XDG_CACHE_HOME="$buildTmp/cache" XDG_DATA_HOME="$buildTmp/data" npm_config_cache="$buildTmp/npm"; 		npm install --global --prefix "$buildTmp/corepack" corepack@0.37.0; 	export PATH="$buildTmp/corepack/bin:$PATH"; 	corepack enable --install-directory "$buildTmp/corepack/bin"; 		src=/usr/src/ghost; 	mkdir -p "$src"; 	cd "$src"; 	wget -O ghost.tar.gz "$GHOST_SOURCE"; 	echo "$GHOST_SOURCE_SHA256  ghost.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file ghost.tar.gz --strip-components=1; 	rm ghost.tar.gz; 	[ "$(node -p 'require("./ghost/package.json").version')" = "$GHOST_VERSION" ]; 		themeDir='ghost/content/themes/source'; 	mkdir -p "$themeDir"; 	wget -O source.tar.gz "$GHOST_THEME_SOURCE"; 	echo "$GHOST_THEME_SOURCE_SHA256  source.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file source.tar.gz --strip-components=1 --directory "$themeDir"; 	rm source.tar.gz; 	[ "$(node -p 'require(process.argv[1]).version' "./$themeDir/package.json")" = "$GHOST_THEME_SOURCE_VERSION" ]; 		export pnpm_config_enable_global_virtual_store=false CI=true NX_NO_CLOUD=true NX_DAEMON=false NX_TUI=false HUSKY=0; 		pnpm install --frozen-lockfile --no-runtime; 		pnpm --filter-prod 'ghost^...' --recursive run build; 	pnpm --filter ghost run build:tsc; 	pnpm --filter ghost run build:assets; 	GHOST_BUILD_VERSION="$GHOST_VERSION" pnpm nx run @tryghost/admin:build; 	[ -f ghost/core/built/admin/index.html ]; 	[ -d ghost/core/built/embed-renderer ]; 		pnpm --filter ghost --config.inject-workspace-packages=true deploy --prod "$GHOST_INSTALL"; 		cd /; 	rm -rf "$src" "$buildTmp"; 		cd "$GHOST_INSTALL"; 	node scripts/prune.mts "$GHOST_INSTALL" --profile=image; 		ln -s config.production.json config.development.json; 		mv content content.orig; 	mkdir content; 	[ -f content.orig/themes/source/package.json ]; 		chown -R ghost:ghost "$GHOST_INSTALL"; 		unset HOME TMPDIR; 	newTmp="$(find /tmp -mindepth 1 -maxdepth 1 | grep -vxF "$preBuild" || :)"; 	[ -z "$newTmp" ] || rm -rf $newTmp; 	leftovers="$(find /root /tmp -mindepth 1 | grep -vxF "$preBuild" || :)"; 	if [ -n "$leftovers" ]; then echo >&2 "error: the build left files behind:"; echo >&2 "$leftovers"; exit 1; fi; 		node --version; 	gosu ghost node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Tue, 08 Dec 2026 20:27:28 GMT
ENV NODE_ENV=production
# Tue, 08 Dec 2026 20:27:28 GMT
COPY --chown=ghost:ghost config.production.json /home/ghost/ # buildkit
# Tue, 08 Dec 2026 20:27:28 GMT
RUN set -eux; 	chmod 1777 "$GHOST_CONTENT"; 	cd "$GHOST_INSTALL"; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_VERSION" ]; 	node -e 'JSON.parse(require("fs").readFileSync("config.production.json"))'; 	[ "$(readlink -f config.development.json)" = "$GHOST_INSTALL/config.production.json" ] # buildkit
# Tue, 08 Dec 2026 20:27:28 GMT
WORKDIR /home/ghost
# Tue, 08 Dec 2026 20:27:28 GMT
VOLUME [/home/ghost/content]
# Tue, 08 Dec 2026 20:27:28 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 20:27:28 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 20:27:28 GMT
EXPOSE map[2368/tcp:{}]
# Tue, 08 Dec 2026 20:27:28 GMT
CMD ["node" "index.js"]
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:82f41a0d30d4fb2c37d376918dc7f5f1479968e0c4cbb1d83d24fdf37c5c0ec5`  
		Last Modified: Tue, 01 Dec 2026 01:08:27 GMT  
		Size: 63.8 MB (63796373 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed01061633b9e28173e24148976c7e694294b97a3b52888e280fa273ed9706b9`  
		Last Modified: Tue, 01 Dec 2026 01:08:25 GMT  
		Size: 444.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9a8eeadee66af4728ddba5c49b8dd08ed31e404111d4cfc926cc766dc1755d0`  
		Last Modified: Tue, 08 Dec 2026 20:27:49 GMT  
		Size: 853.8 KB (853756 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b0c8cc2fe4ef7325eb659edc1ffb369faaf9694b8d4a14ddca2b69af6afa21c9`  
		Last Modified: Tue, 08 Dec 2026 20:27:49 GMT  
		Size: 935.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3b6f36ddb3a20f4120157e05b3625e521b6973ec9c02761cf3d9925248463222`  
		Last Modified: Tue, 08 Dec 2026 20:27:51 GMT  
		Size: 57.2 MB (57242650 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3431d4e921931a05de60e8def8e2bacbbca12c5ea0ef8cf7355c76331ffef640`  
		Last Modified: Tue, 08 Dec 2026 20:27:49 GMT  
		Size: 378.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd34ed1cce3550b729576bac50565a39eee6d8f41e4e23865a336e6d734d6c36`  
		Last Modified: Tue, 08 Dec 2026 20:27:50 GMT  
		Size: 147.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2510c840bcfe4de7d4298996b57bb64bb0812bd85d34168455bd2950b05ef484`  
		Last Modified: Tue, 08 Dec 2026 20:27:51 GMT  
		Size: 1.8 KB (1830 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6.82.0-next-alpine` - unknown; unknown

```console
$ docker pull ghost@sha256:3b7754b37fbd9ddae844a5ea40f1d55f4a218fb6d644aa608ae944c8a18d2ea6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.6 MB (1637254 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b7e45d802138df8b439bfcd257b1cb20068365e8857685dea867726dc11895fa`

```dockerfile
```

-	Layers:
	-	`sha256:3c08ace28bee208635e2fbf8bf04d8e25c2ae822014ad89a3a4caadc7903ef35`  
		Last Modified: Tue, 08 Dec 2026 20:27:50 GMT  
		Size: 1.6 MB (1596903 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9fe56ad304011aca2eb50715fb7810ba5e06149ae250f412cf776829dccdec39`  
		Last Modified: Tue, 08 Dec 2026 20:27:49 GMT  
		Size: 40.4 KB (40351 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:6.82.0-next-alpine3.24`

```console
$ docker pull ghost@sha256:7d97dc6a97a23327cf49b0fb778f64f766ad3a576d6da89859a8689b009c89b5
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ghost:6.82.0-next-alpine3.24` - linux; amd64

```console
$ docker pull ghost@sha256:db86725ac2c821e2f47abecb6f1238e3bec46217b1aaefc27956cac5cb42bf7e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **120.7 MB (120668398 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a4a4d6ecc46ba5e8c987e091de50349d88eb393e35fdbddc077bce3cab4f32a7`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","index.js"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Tue, 01 Dec 2026 00:18:52 GMT
ENV NODE_VERSION=26.14.0
# Tue, 01 Dec 2026 00:18:52 GMT
RUN addgroup -g 1000 node     && adduser -u 1000 -G node -s /bin/sh -D node     && apk add --no-cache         libatomic         libstdc++     && apk add --no-cache --virtual .build-deps         gnupg         curl     && ARCH= OPENSSL_ARCH='linux*' && alpineArch="$(apk --print-arch)"       && case "${alpineArch##*-}" in         x86_64) ARCH='x64' OPENSSL_ARCH=linux-x86_64;;         aarch64) OPENSSL_ARCH=linux-aarch64;;         *) echo "unsupported architecture"; exit 1 ;;       esac     && export GNUPGHOME="$(mktemp -d)"     && set -ex     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do         { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||         { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done   && if [ "$ARCH" = "x64" ]; then     curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && ln -s /usr/local/bin/node /usr/local/bin/nodejs;   else     echo "Building from source"     && apk add --no-cache --virtual .build-deps-full         binutils-gold         g++         gcc         libgcc         linux-headers         make         python3         py-setuptools         rust         cargo     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xf "node-v$NODE_VERSION.tar.xz"     && cd "node-v$NODE_VERSION"     && ./configure     && make -j$(getconf _NPROCESSORS_ONLN) V=     && make install     && apk del .build-deps-full     && cd ..     && rm -Rf "node-v$NODE_VERSION"     && rm "node-v$NODE_VERSION.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt;   fi   && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;   && apk del .build-deps   && node --version   && npm --version   && rm -rf /tmp/* # buildkit
# Tue, 01 Dec 2026 00:18:52 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 01 Dec 2026 00:18:52 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 01 Dec 2026 00:18:52 GMT
CMD ["node"]
# Tue, 08 Dec 2026 20:24:57 GMT
ENV GOSU_VERSION=1.19
# Tue, 08 Dec 2026 20:24:57 GMT
RUN set -eux; 	apk add --no-cache --virtual .gosu-deps ca-certificates dpkg gnupg; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 20:24:57 GMT
RUN set -eux; 	deluser node; 	rm -rf /home/node; 	addgroup -g 1000 ghost; 	adduser -u 1000 -G ghost -h /home/ghost -s /bin/sh -H -D ghost # buildkit
# Tue, 08 Dec 2026 20:24:57 GMT
ENV GHOST_INSTALL=/home/ghost
# Tue, 08 Dec 2026 20:24:57 GMT
ENV GHOST_CONTENT=/home/ghost/content
# Tue, 08 Dec 2026 20:24:57 GMT
ENV GHOST_VERSION=6.82.0
# Tue, 08 Dec 2026 20:24:57 GMT
ENV GHOST_SOURCE=https://github.com/TryGhost/Ghost/archive/refs/tags/v6.82.0.tar.gz
# Tue, 08 Dec 2026 20:24:57 GMT
ENV GHOST_SOURCE_SHA256=d48fe2608cfcb4d31c4e883e6cae460d586e8d718c559bee067c2657f245b70c
# Tue, 08 Dec 2026 20:24:57 GMT
ENV GHOST_THEME_SOURCE_VERSION=1.7.7
# Tue, 08 Dec 2026 20:24:57 GMT
ENV GHOST_THEME_SOURCE=https://github.com/TryGhost/Source/archive/refs/tags/v1.7.7.tar.gz
# Tue, 08 Dec 2026 20:24:57 GMT
ENV GHOST_THEME_SOURCE_SHA256=cac7a6b0406a73bf62333d53a4955eed88f7ec9713abffd62a974435bd815056
# Tue, 08 Dec 2026 20:25:51 GMT
RUN set -eux; 	preBuild="$(find /root /tmp -mindepth 1 | sort)"; 	buildTmp="$(mktemp -d)"; 	mkdir "$buildTmp/home" "$buildTmp/tmp"; 	export HOME="$buildTmp/home" TMPDIR="$buildTmp/tmp" XDG_CACHE_HOME="$buildTmp/cache" XDG_DATA_HOME="$buildTmp/data" npm_config_cache="$buildTmp/npm"; 		npm install --global --prefix "$buildTmp/corepack" corepack@0.37.0; 	export PATH="$buildTmp/corepack/bin:$PATH"; 	corepack enable --install-directory "$buildTmp/corepack/bin"; 		src=/usr/src/ghost; 	mkdir -p "$src"; 	cd "$src"; 	wget -O ghost.tar.gz "$GHOST_SOURCE"; 	echo "$GHOST_SOURCE_SHA256  ghost.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file ghost.tar.gz --strip-components=1; 	rm ghost.tar.gz; 	[ "$(node -p 'require("./ghost/package.json").version')" = "$GHOST_VERSION" ]; 		themeDir='ghost/content/themes/source'; 	mkdir -p "$themeDir"; 	wget -O source.tar.gz "$GHOST_THEME_SOURCE"; 	echo "$GHOST_THEME_SOURCE_SHA256  source.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file source.tar.gz --strip-components=1 --directory "$themeDir"; 	rm source.tar.gz; 	[ "$(node -p 'require(process.argv[1]).version' "./$themeDir/package.json")" = "$GHOST_THEME_SOURCE_VERSION" ]; 		export pnpm_config_enable_global_virtual_store=false CI=true NX_NO_CLOUD=true NX_DAEMON=false NX_TUI=false HUSKY=0; 		pnpm install --frozen-lockfile --no-runtime; 		pnpm --filter-prod 'ghost^...' --recursive run build; 	pnpm --filter ghost run build:tsc; 	pnpm --filter ghost run build:assets; 	GHOST_BUILD_VERSION="$GHOST_VERSION" pnpm nx run @tryghost/admin:build; 	[ -f ghost/core/built/admin/index.html ]; 	[ -d ghost/core/built/embed-renderer ]; 		pnpm --filter ghost --config.inject-workspace-packages=true deploy --prod "$GHOST_INSTALL"; 		cd /; 	rm -rf "$src" "$buildTmp"; 		cd "$GHOST_INSTALL"; 	node scripts/prune.mts "$GHOST_INSTALL" --profile=image; 		ln -s config.production.json config.development.json; 		mv content content.orig; 	mkdir content; 	[ -f content.orig/themes/source/package.json ]; 		chown -R ghost:ghost "$GHOST_INSTALL"; 		unset HOME TMPDIR; 	newTmp="$(find /tmp -mindepth 1 -maxdepth 1 | grep -vxF "$preBuild" || :)"; 	[ -z "$newTmp" ] || rm -rf $newTmp; 	leftovers="$(find /root /tmp -mindepth 1 | grep -vxF "$preBuild" || :)"; 	if [ -n "$leftovers" ]; then echo >&2 "error: the build left files behind:"; echo >&2 "$leftovers"; exit 1; fi; 		node --version; 	gosu ghost node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Tue, 08 Dec 2026 20:25:51 GMT
ENV NODE_ENV=production
# Tue, 08 Dec 2026 20:25:51 GMT
COPY --chown=ghost:ghost config.production.json /home/ghost/ # buildkit
# Tue, 08 Dec 2026 20:25:51 GMT
RUN set -eux; 	chmod 1777 "$GHOST_CONTENT"; 	cd "$GHOST_INSTALL"; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_VERSION" ]; 	node -e 'JSON.parse(require("fs").readFileSync("config.production.json"))'; 	[ "$(readlink -f config.development.json)" = "$GHOST_INSTALL/config.production.json" ] # buildkit
# Tue, 08 Dec 2026 20:25:52 GMT
WORKDIR /home/ghost
# Tue, 08 Dec 2026 20:25:52 GMT
VOLUME [/home/ghost/content]
# Tue, 08 Dec 2026 20:25:52 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 20:25:52 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 20:25:52 GMT
EXPOSE map[2368/tcp:{}]
# Tue, 08 Dec 2026 20:25:52 GMT
CMD ["node" "index.js"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ae9428408b03347bfe6137c1f1cbad3e22a19f17db154b2aefff7d1e29407d47`  
		Last Modified: Tue, 01 Dec 2026 00:19:07 GMT  
		Size: 59.1 MB (59142696 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a40554055df01ee5ac7e87cb43526cdb0d8542d23668a0b32f1ee1a889779a9c`  
		Last Modified: Tue, 01 Dec 2026 00:19:05 GMT  
		Size: 443.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ae7a614b24d43b48a5a8508e16d3a2c1e8a84029e17bc61e840ffd79611c160`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 901.0 KB (901003 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:263645e07b63d9eed1f8eabec6bbd4a900b7dc37c5d736d51391d20380d8883d`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 934.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8b692e9013a66b1ef63e72e4a28b88602a1ca7c57a5fbf23b31b38cc8be1c2d5`  
		Last Modified: Tue, 08 Dec 2026 20:26:10 GMT  
		Size: 56.8 MB (56767270 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8844f4b10750f9b1d1003f61b221e0a766aef26446bb57c195ef087932056cc6`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 377.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:db1af3eb145e631a84e9c5aef630c44f65ad39690a8497898f1462e7faf76e87`  
		Last Modified: Tue, 08 Dec 2026 20:26:10 GMT  
		Size: 144.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:10fbf0eb0e06c31d1c702bd3d2f40731e34532109520fcd9e25f2b4d4ce13325`  
		Last Modified: Tue, 08 Dec 2026 20:26:10 GMT  
		Size: 1.8 KB (1826 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6.82.0-next-alpine3.24` - unknown; unknown

```console
$ docker pull ghost@sha256:c35d70c81f34c89349b3900c9438af8a4d20b158c4eb81110ea73211fc8316d9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.6 MB (1637573 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8c2fc4b7ebe7fcabe312a0a5313babcd401084bc7bbac1aa7c080c3070dbd847`

```dockerfile
```

-	Layers:
	-	`sha256:d3e6236d617532ea0b178f36f9c0acb545e5bd57167611942c9adb9414c8ffa3`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 1.6 MB (1597419 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c3c24069efc78f96fc0f0c4b2f0c17cb27e2dccb41df0b4294bb5524a84978d9`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 40.2 KB (40154 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:6.82.0-next-alpine3.24` - linux; arm64 variant v8

```console
$ docker pull ghost@sha256:940234305e2b241d3b2e4f8c45525a480661818d5c39fb25ad15a47ea8aec26c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **126.1 MB (126087140 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e35cee72700a5ade1f3c54eedf757cc0cec4472d1be559c3e46db69bb312d6b3`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","index.js"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Tue, 01 Dec 2026 01:08:09 GMT
ENV NODE_VERSION=26.14.0
# Tue, 01 Dec 2026 01:08:09 GMT
RUN addgroup -g 1000 node     && adduser -u 1000 -G node -s /bin/sh -D node     && apk add --no-cache         libatomic         libstdc++     && apk add --no-cache --virtual .build-deps         gnupg         curl     && ARCH= OPENSSL_ARCH='linux*' && alpineArch="$(apk --print-arch)"       && case "${alpineArch##*-}" in         x86_64) ARCH='x64' OPENSSL_ARCH=linux-x86_64;;         aarch64) OPENSSL_ARCH=linux-aarch64;;         *) echo "unsupported architecture"; exit 1 ;;       esac     && export GNUPGHOME="$(mktemp -d)"     && set -ex     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do         { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||         { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done   && if [ "$ARCH" = "x64" ]; then     curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && ln -s /usr/local/bin/node /usr/local/bin/nodejs;   else     echo "Building from source"     && apk add --no-cache --virtual .build-deps-full         binutils-gold         g++         gcc         libgcc         linux-headers         make         python3         py-setuptools         rust         cargo     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xf "node-v$NODE_VERSION.tar.xz"     && cd "node-v$NODE_VERSION"     && ./configure     && make -j$(getconf _NPROCESSORS_ONLN) V=     && make install     && apk del .build-deps-full     && cd ..     && rm -Rf "node-v$NODE_VERSION"     && rm "node-v$NODE_VERSION.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt;   fi   && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;   && apk del .build-deps   && node --version   && npm --version   && rm -rf /tmp/* # buildkit
# Tue, 01 Dec 2026 01:08:09 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 01 Dec 2026 01:08:09 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 01 Dec 2026 01:08:09 GMT
CMD ["node"]
# Tue, 08 Dec 2026 20:26:25 GMT
ENV GOSU_VERSION=1.19
# Tue, 08 Dec 2026 20:26:25 GMT
RUN set -eux; 	apk add --no-cache --virtual .gosu-deps ca-certificates dpkg gnupg; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 20:26:25 GMT
RUN set -eux; 	deluser node; 	rm -rf /home/node; 	addgroup -g 1000 ghost; 	adduser -u 1000 -G ghost -h /home/ghost -s /bin/sh -H -D ghost # buildkit
# Tue, 08 Dec 2026 20:26:25 GMT
ENV GHOST_INSTALL=/home/ghost
# Tue, 08 Dec 2026 20:26:25 GMT
ENV GHOST_CONTENT=/home/ghost/content
# Tue, 08 Dec 2026 20:26:25 GMT
ENV GHOST_VERSION=6.82.0
# Tue, 08 Dec 2026 20:26:25 GMT
ENV GHOST_SOURCE=https://github.com/TryGhost/Ghost/archive/refs/tags/v6.82.0.tar.gz
# Tue, 08 Dec 2026 20:26:25 GMT
ENV GHOST_SOURCE_SHA256=d48fe2608cfcb4d31c4e883e6cae460d586e8d718c559bee067c2657f245b70c
# Tue, 08 Dec 2026 20:26:25 GMT
ENV GHOST_THEME_SOURCE_VERSION=1.7.7
# Tue, 08 Dec 2026 20:26:25 GMT
ENV GHOST_THEME_SOURCE=https://github.com/TryGhost/Source/archive/refs/tags/v1.7.7.tar.gz
# Tue, 08 Dec 2026 20:26:25 GMT
ENV GHOST_THEME_SOURCE_SHA256=cac7a6b0406a73bf62333d53a4955eed88f7ec9713abffd62a974435bd815056
# Tue, 08 Dec 2026 20:27:28 GMT
RUN set -eux; 	preBuild="$(find /root /tmp -mindepth 1 | sort)"; 	buildTmp="$(mktemp -d)"; 	mkdir "$buildTmp/home" "$buildTmp/tmp"; 	export HOME="$buildTmp/home" TMPDIR="$buildTmp/tmp" XDG_CACHE_HOME="$buildTmp/cache" XDG_DATA_HOME="$buildTmp/data" npm_config_cache="$buildTmp/npm"; 		npm install --global --prefix "$buildTmp/corepack" corepack@0.37.0; 	export PATH="$buildTmp/corepack/bin:$PATH"; 	corepack enable --install-directory "$buildTmp/corepack/bin"; 		src=/usr/src/ghost; 	mkdir -p "$src"; 	cd "$src"; 	wget -O ghost.tar.gz "$GHOST_SOURCE"; 	echo "$GHOST_SOURCE_SHA256  ghost.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file ghost.tar.gz --strip-components=1; 	rm ghost.tar.gz; 	[ "$(node -p 'require("./ghost/package.json").version')" = "$GHOST_VERSION" ]; 		themeDir='ghost/content/themes/source'; 	mkdir -p "$themeDir"; 	wget -O source.tar.gz "$GHOST_THEME_SOURCE"; 	echo "$GHOST_THEME_SOURCE_SHA256  source.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file source.tar.gz --strip-components=1 --directory "$themeDir"; 	rm source.tar.gz; 	[ "$(node -p 'require(process.argv[1]).version' "./$themeDir/package.json")" = "$GHOST_THEME_SOURCE_VERSION" ]; 		export pnpm_config_enable_global_virtual_store=false CI=true NX_NO_CLOUD=true NX_DAEMON=false NX_TUI=false HUSKY=0; 		pnpm install --frozen-lockfile --no-runtime; 		pnpm --filter-prod 'ghost^...' --recursive run build; 	pnpm --filter ghost run build:tsc; 	pnpm --filter ghost run build:assets; 	GHOST_BUILD_VERSION="$GHOST_VERSION" pnpm nx run @tryghost/admin:build; 	[ -f ghost/core/built/admin/index.html ]; 	[ -d ghost/core/built/embed-renderer ]; 		pnpm --filter ghost --config.inject-workspace-packages=true deploy --prod "$GHOST_INSTALL"; 		cd /; 	rm -rf "$src" "$buildTmp"; 		cd "$GHOST_INSTALL"; 	node scripts/prune.mts "$GHOST_INSTALL" --profile=image; 		ln -s config.production.json config.development.json; 		mv content content.orig; 	mkdir content; 	[ -f content.orig/themes/source/package.json ]; 		chown -R ghost:ghost "$GHOST_INSTALL"; 		unset HOME TMPDIR; 	newTmp="$(find /tmp -mindepth 1 -maxdepth 1 | grep -vxF "$preBuild" || :)"; 	[ -z "$newTmp" ] || rm -rf $newTmp; 	leftovers="$(find /root /tmp -mindepth 1 | grep -vxF "$preBuild" || :)"; 	if [ -n "$leftovers" ]; then echo >&2 "error: the build left files behind:"; echo >&2 "$leftovers"; exit 1; fi; 		node --version; 	gosu ghost node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Tue, 08 Dec 2026 20:27:28 GMT
ENV NODE_ENV=production
# Tue, 08 Dec 2026 20:27:28 GMT
COPY --chown=ghost:ghost config.production.json /home/ghost/ # buildkit
# Tue, 08 Dec 2026 20:27:28 GMT
RUN set -eux; 	chmod 1777 "$GHOST_CONTENT"; 	cd "$GHOST_INSTALL"; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_VERSION" ]; 	node -e 'JSON.parse(require("fs").readFileSync("config.production.json"))'; 	[ "$(readlink -f config.development.json)" = "$GHOST_INSTALL/config.production.json" ] # buildkit
# Tue, 08 Dec 2026 20:27:28 GMT
WORKDIR /home/ghost
# Tue, 08 Dec 2026 20:27:28 GMT
VOLUME [/home/ghost/content]
# Tue, 08 Dec 2026 20:27:28 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 20:27:28 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 20:27:28 GMT
EXPOSE map[2368/tcp:{}]
# Tue, 08 Dec 2026 20:27:28 GMT
CMD ["node" "index.js"]
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:82f41a0d30d4fb2c37d376918dc7f5f1479968e0c4cbb1d83d24fdf37c5c0ec5`  
		Last Modified: Tue, 01 Dec 2026 01:08:27 GMT  
		Size: 63.8 MB (63796373 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed01061633b9e28173e24148976c7e694294b97a3b52888e280fa273ed9706b9`  
		Last Modified: Tue, 01 Dec 2026 01:08:25 GMT  
		Size: 444.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9a8eeadee66af4728ddba5c49b8dd08ed31e404111d4cfc926cc766dc1755d0`  
		Last Modified: Tue, 08 Dec 2026 20:27:49 GMT  
		Size: 853.8 KB (853756 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b0c8cc2fe4ef7325eb659edc1ffb369faaf9694b8d4a14ddca2b69af6afa21c9`  
		Last Modified: Tue, 08 Dec 2026 20:27:49 GMT  
		Size: 935.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3b6f36ddb3a20f4120157e05b3625e521b6973ec9c02761cf3d9925248463222`  
		Last Modified: Tue, 08 Dec 2026 20:27:51 GMT  
		Size: 57.2 MB (57242650 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3431d4e921931a05de60e8def8e2bacbbca12c5ea0ef8cf7355c76331ffef640`  
		Last Modified: Tue, 08 Dec 2026 20:27:49 GMT  
		Size: 378.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd34ed1cce3550b729576bac50565a39eee6d8f41e4e23865a336e6d734d6c36`  
		Last Modified: Tue, 08 Dec 2026 20:27:50 GMT  
		Size: 147.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2510c840bcfe4de7d4298996b57bb64bb0812bd85d34168455bd2950b05ef484`  
		Last Modified: Tue, 08 Dec 2026 20:27:51 GMT  
		Size: 1.8 KB (1830 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6.82.0-next-alpine3.24` - unknown; unknown

```console
$ docker pull ghost@sha256:3b7754b37fbd9ddae844a5ea40f1d55f4a218fb6d644aa608ae944c8a18d2ea6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.6 MB (1637254 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b7e45d802138df8b439bfcd257b1cb20068365e8857685dea867726dc11895fa`

```dockerfile
```

-	Layers:
	-	`sha256:3c08ace28bee208635e2fbf8bf04d8e25c2ae822014ad89a3a4caadc7903ef35`  
		Last Modified: Tue, 08 Dec 2026 20:27:50 GMT  
		Size: 1.6 MB (1596903 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9fe56ad304011aca2eb50715fb7810ba5e06149ae250f412cf776829dccdec39`  
		Last Modified: Tue, 08 Dec 2026 20:27:49 GMT  
		Size: 40.4 KB (40351 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:6.82.0-next-trixie`

```console
$ docker pull ghost@sha256:335d35172f34f222261b5bef2d01aea7751554d119039c50abfd263e916b639c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ghost:6.82.0-next-trixie` - linux; amd64

```console
$ docker pull ghost@sha256:700e0038070b43c9f00c3102c2ded3586b63efce7857110211cf59436cf6abc7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **148.7 MB (148703219 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c8cc445df0af16fdee794c4d59c6c090c1da589357ca9c660ffd7c76e384ae1a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Tue, 01 Dec 2026 00:19:38 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Tue, 01 Dec 2026 00:20:00 GMT
ENV NODE_VERSION=26.14.0
# Tue, 01 Dec 2026 00:20:00 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       s390x) ARCH='s390x' OPENSSL_ARCH='linux*-s390x';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Tue, 01 Dec 2026 00:20:00 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 01 Dec 2026 00:20:00 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 01 Dec 2026 00:20:00 GMT
CMD ["node"]
# Tue, 08 Dec 2026 20:24:47 GMT
ENV GOSU_VERSION=1.19
# Tue, 08 Dec 2026 20:24:47 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-mark manual ca-certificates > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 20:24:47 GMT
RUN set -eux; 	deluser node; 	rm -rf /home/node; 	groupadd --gid 1000 ghost; 	useradd --uid 1000 --gid 1000 --home-dir /home/ghost --no-create-home --shell /bin/bash ghost # buildkit
# Tue, 08 Dec 2026 20:24:47 GMT
ENV GHOST_INSTALL=/home/ghost
# Tue, 08 Dec 2026 20:24:47 GMT
ENV GHOST_CONTENT=/home/ghost/content
# Tue, 08 Dec 2026 20:24:47 GMT
ENV GHOST_VERSION=6.82.0
# Tue, 08 Dec 2026 20:24:47 GMT
ENV GHOST_SOURCE=https://github.com/TryGhost/Ghost/archive/refs/tags/v6.82.0.tar.gz
# Tue, 08 Dec 2026 20:24:47 GMT
ENV GHOST_SOURCE_SHA256=d48fe2608cfcb4d31c4e883e6cae460d586e8d718c559bee067c2657f245b70c
# Tue, 08 Dec 2026 20:24:47 GMT
ENV GHOST_THEME_SOURCE_VERSION=1.7.7
# Tue, 08 Dec 2026 20:24:47 GMT
ENV GHOST_THEME_SOURCE=https://github.com/TryGhost/Source/archive/refs/tags/v1.7.7.tar.gz
# Tue, 08 Dec 2026 20:24:47 GMT
ENV GHOST_THEME_SOURCE_SHA256=cac7a6b0406a73bf62333d53a4955eed88f7ec9713abffd62a974435bd815056
# Tue, 08 Dec 2026 20:25:48 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates wget; 		preBuild="$(find /root /tmp -mindepth 1 | sort)"; 	buildTmp="$(mktemp -d)"; 	mkdir "$buildTmp/home" "$buildTmp/tmp"; 	export HOME="$buildTmp/home" TMPDIR="$buildTmp/tmp" XDG_CACHE_HOME="$buildTmp/cache" XDG_DATA_HOME="$buildTmp/data" npm_config_cache="$buildTmp/npm"; 		npm install --global --prefix "$buildTmp/corepack" corepack@0.37.0; 	export PATH="$buildTmp/corepack/bin:$PATH"; 	corepack enable --install-directory "$buildTmp/corepack/bin"; 		src=/usr/src/ghost; 	mkdir -p "$src"; 	cd "$src"; 	wget -O ghost.tar.gz "$GHOST_SOURCE"; 	echo "$GHOST_SOURCE_SHA256  ghost.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file ghost.tar.gz --strip-components=1; 	rm ghost.tar.gz; 	[ "$(node -p 'require("./ghost/package.json").version')" = "$GHOST_VERSION" ]; 		themeDir='ghost/content/themes/source'; 	mkdir -p "$themeDir"; 	wget -O source.tar.gz "$GHOST_THEME_SOURCE"; 	echo "$GHOST_THEME_SOURCE_SHA256  source.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file source.tar.gz --strip-components=1 --directory "$themeDir"; 	rm source.tar.gz; 	[ "$(node -p 'require(process.argv[1]).version' "./$themeDir/package.json")" = "$GHOST_THEME_SOURCE_VERSION" ]; 		export pnpm_config_enable_global_virtual_store=false CI=true NX_NO_CLOUD=true NX_DAEMON=false NX_TUI=false HUSKY=0; 		pnpm install --frozen-lockfile --no-runtime; 		pnpm --filter-prod 'ghost^...' --recursive run build; 	pnpm --filter ghost run build:tsc; 	pnpm --filter ghost run build:assets; 	GHOST_BUILD_VERSION="$GHOST_VERSION" pnpm nx run @tryghost/admin:build; 	[ -f ghost/core/built/admin/index.html ]; 	[ -d ghost/core/built/embed-renderer ]; 		pnpm --filter ghost --config.inject-workspace-packages=true deploy --prod "$GHOST_INSTALL"; 		cd /; 	rm -rf "$src" "$buildTmp"; 		cd "$GHOST_INSTALL"; 	node scripts/prune.mts "$GHOST_INSTALL" --profile=image; 		ln -s config.production.json config.development.json; 		mv content content.orig; 	mkdir content; 	[ -f content.orig/themes/source/package.json ]; 		chown -R ghost:ghost "$GHOST_INSTALL"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		unset HOME TMPDIR; 	newTmp="$(find /tmp -mindepth 1 -maxdepth 1 | grep -vxF "$preBuild" || :)"; 	[ -z "$newTmp" ] || rm -rf $newTmp; 	leftovers="$(find /root /tmp -mindepth 1 | grep -vxF "$preBuild" || :)"; 	if [ -n "$leftovers" ]; then echo >&2 "error: the build left files behind:"; echo >&2 "$leftovers"; exit 1; fi; 		node --version; 	gosu ghost node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Tue, 08 Dec 2026 20:25:48 GMT
ENV NODE_ENV=production
# Tue, 08 Dec 2026 20:25:48 GMT
COPY --chown=ghost:ghost config.production.json /home/ghost/ # buildkit
# Tue, 08 Dec 2026 20:25:49 GMT
RUN set -eux; 	chmod 1777 "$GHOST_CONTENT"; 	cd "$GHOST_INSTALL"; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_VERSION" ]; 	node -e 'JSON.parse(require("fs").readFileSync("config.production.json"))'; 	[ "$(readlink -f config.development.json)" = "$GHOST_INSTALL/config.production.json" ] # buildkit
# Tue, 08 Dec 2026 20:25:49 GMT
WORKDIR /home/ghost
# Tue, 08 Dec 2026 20:25:49 GMT
VOLUME [/home/ghost/content]
# Tue, 08 Dec 2026 20:25:49 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 20:25:49 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 20:25:49 GMT
EXPOSE map[2368/tcp:{}]
# Tue, 08 Dec 2026 20:25:49 GMT
CMD ["node" "index.js"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2cb86a4eb5284ec72da809ad977e4d13686f0966363c99464bf9139cc327d11b`  
		Last Modified: Tue, 01 Dec 2026 00:20:15 GMT  
		Size: 3.3 KB (3305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79c0f528fa703486624b632f3e0029a5cc32ac4af417a77eda368d42b9284577`  
		Last Modified: Tue, 01 Dec 2026 00:20:17 GMT  
		Size: 56.9 MB (56918157 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a09c8d128be6c84ebc2b6c36ff70b00dea548a447cf039f9b777a805444dd2a1`  
		Last Modified: Tue, 01 Dec 2026 00:20:15 GMT  
		Size: 447.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9a71eb21e97c1c5929c3063f3fd54c24bcbb0d34d349ae42cd904ee8aa216847`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 5.1 MB (5051845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fcd9c641bea7e1381cf5fdeda74d98f0961661bd94a71e1dba8805e19b2b8b1e`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 1.2 KB (1242 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ff539f1d52a16fe54cd7630f81a7e17d4351f201ad1c36f242213ef63d98cc9`  
		Last Modified: Tue, 08 Dec 2026 20:26:11 GMT  
		Size: 56.9 MB (56883654 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a255b44bc1d9242950fda9b4d1e770324614fe75b0480d6beb0d7cfb86ece09`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 379.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:810382727b913c8b1cb1503bc69d17042cdbb830adf0589807d7328507e45cdd`  
		Last Modified: Tue, 08 Dec 2026 20:26:10 GMT  
		Size: 147.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:17aa05fbec53c9baa2e91f80d274d7dd0377f2e0c5b3e08621194080cd5e8ae4`  
		Last Modified: Tue, 08 Dec 2026 20:26:11 GMT  
		Size: 1.8 KB (1829 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6.82.0-next-trixie` - unknown; unknown

```console
$ docker pull ghost@sha256:c3a2020bc125723dda325c316cde983ca02a7069d4c563535395b1ca8c0646db
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3664128 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7d4e1567ee12aef6718eb894c2bea837cd83e86c72af0428259bd07713f332df`

```dockerfile
```

-	Layers:
	-	`sha256:06099b9ba7131e17f5836ebd7b5733a042f43fa1fbfee5078f9f68c75055fe3d`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 3.6 MB (3620127 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:89dc135f7cf2f94265051279604b8667f7b880f3ce7d73433564d847e693d45e`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 44.0 KB (44001 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:6.82.0-next-trixie` - linux; arm64 variant v8

```console
$ docker pull ghost@sha256:a32796e774f0cb6d4cc3a65c7fa79241f289f36cbf7dfaf1a40de6d2a72f449b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **149.2 MB (149155015 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8e5eba44cadcf1d51c2f8c06cc670b62950554559d2bf74dd183778997ef016a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Tue, 01 Dec 2026 00:19:19 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Tue, 01 Dec 2026 00:19:43 GMT
ENV NODE_VERSION=26.14.0
# Tue, 01 Dec 2026 00:19:43 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       s390x) ARCH='s390x' OPENSSL_ARCH='linux*-s390x';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Tue, 01 Dec 2026 00:19:43 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 01 Dec 2026 00:19:43 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 01 Dec 2026 00:19:43 GMT
CMD ["node"]
# Tue, 08 Dec 2026 20:26:36 GMT
ENV GOSU_VERSION=1.19
# Tue, 08 Dec 2026 20:26:36 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-mark manual ca-certificates > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 20:26:37 GMT
RUN set -eux; 	deluser node; 	rm -rf /home/node; 	groupadd --gid 1000 ghost; 	useradd --uid 1000 --gid 1000 --home-dir /home/ghost --no-create-home --shell /bin/bash ghost # buildkit
# Tue, 08 Dec 2026 20:26:37 GMT
ENV GHOST_INSTALL=/home/ghost
# Tue, 08 Dec 2026 20:26:37 GMT
ENV GHOST_CONTENT=/home/ghost/content
# Tue, 08 Dec 2026 20:26:37 GMT
ENV GHOST_VERSION=6.82.0
# Tue, 08 Dec 2026 20:26:37 GMT
ENV GHOST_SOURCE=https://github.com/TryGhost/Ghost/archive/refs/tags/v6.82.0.tar.gz
# Tue, 08 Dec 2026 20:26:37 GMT
ENV GHOST_SOURCE_SHA256=d48fe2608cfcb4d31c4e883e6cae460d586e8d718c559bee067c2657f245b70c
# Tue, 08 Dec 2026 20:26:37 GMT
ENV GHOST_THEME_SOURCE_VERSION=1.7.7
# Tue, 08 Dec 2026 20:26:37 GMT
ENV GHOST_THEME_SOURCE=https://github.com/TryGhost/Source/archive/refs/tags/v1.7.7.tar.gz
# Tue, 08 Dec 2026 20:26:37 GMT
ENV GHOST_THEME_SOURCE_SHA256=cac7a6b0406a73bf62333d53a4955eed88f7ec9713abffd62a974435bd815056
# Tue, 08 Dec 2026 20:27:40 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates wget; 		preBuild="$(find /root /tmp -mindepth 1 | sort)"; 	buildTmp="$(mktemp -d)"; 	mkdir "$buildTmp/home" "$buildTmp/tmp"; 	export HOME="$buildTmp/home" TMPDIR="$buildTmp/tmp" XDG_CACHE_HOME="$buildTmp/cache" XDG_DATA_HOME="$buildTmp/data" npm_config_cache="$buildTmp/npm"; 		npm install --global --prefix "$buildTmp/corepack" corepack@0.37.0; 	export PATH="$buildTmp/corepack/bin:$PATH"; 	corepack enable --install-directory "$buildTmp/corepack/bin"; 		src=/usr/src/ghost; 	mkdir -p "$src"; 	cd "$src"; 	wget -O ghost.tar.gz "$GHOST_SOURCE"; 	echo "$GHOST_SOURCE_SHA256  ghost.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file ghost.tar.gz --strip-components=1; 	rm ghost.tar.gz; 	[ "$(node -p 'require("./ghost/package.json").version')" = "$GHOST_VERSION" ]; 		themeDir='ghost/content/themes/source'; 	mkdir -p "$themeDir"; 	wget -O source.tar.gz "$GHOST_THEME_SOURCE"; 	echo "$GHOST_THEME_SOURCE_SHA256  source.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file source.tar.gz --strip-components=1 --directory "$themeDir"; 	rm source.tar.gz; 	[ "$(node -p 'require(process.argv[1]).version' "./$themeDir/package.json")" = "$GHOST_THEME_SOURCE_VERSION" ]; 		export pnpm_config_enable_global_virtual_store=false CI=true NX_NO_CLOUD=true NX_DAEMON=false NX_TUI=false HUSKY=0; 		pnpm install --frozen-lockfile --no-runtime; 		pnpm --filter-prod 'ghost^...' --recursive run build; 	pnpm --filter ghost run build:tsc; 	pnpm --filter ghost run build:assets; 	GHOST_BUILD_VERSION="$GHOST_VERSION" pnpm nx run @tryghost/admin:build; 	[ -f ghost/core/built/admin/index.html ]; 	[ -d ghost/core/built/embed-renderer ]; 		pnpm --filter ghost --config.inject-workspace-packages=true deploy --prod "$GHOST_INSTALL"; 		cd /; 	rm -rf "$src" "$buildTmp"; 		cd "$GHOST_INSTALL"; 	node scripts/prune.mts "$GHOST_INSTALL" --profile=image; 		ln -s config.production.json config.development.json; 		mv content content.orig; 	mkdir content; 	[ -f content.orig/themes/source/package.json ]; 		chown -R ghost:ghost "$GHOST_INSTALL"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		unset HOME TMPDIR; 	newTmp="$(find /tmp -mindepth 1 -maxdepth 1 | grep -vxF "$preBuild" || :)"; 	[ -z "$newTmp" ] || rm -rf $newTmp; 	leftovers="$(find /root /tmp -mindepth 1 | grep -vxF "$preBuild" || :)"; 	if [ -n "$leftovers" ]; then echo >&2 "error: the build left files behind:"; echo >&2 "$leftovers"; exit 1; fi; 		node --version; 	gosu ghost node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Tue, 08 Dec 2026 20:27:40 GMT
ENV NODE_ENV=production
# Tue, 08 Dec 2026 20:27:40 GMT
COPY --chown=ghost:ghost config.production.json /home/ghost/ # buildkit
# Tue, 08 Dec 2026 20:27:40 GMT
RUN set -eux; 	chmod 1777 "$GHOST_CONTENT"; 	cd "$GHOST_INSTALL"; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_VERSION" ]; 	node -e 'JSON.parse(require("fs").readFileSync("config.production.json"))'; 	[ "$(readlink -f config.development.json)" = "$GHOST_INSTALL/config.production.json" ] # buildkit
# Tue, 08 Dec 2026 20:27:40 GMT
WORKDIR /home/ghost
# Tue, 08 Dec 2026 20:27:40 GMT
VOLUME [/home/ghost/content]
# Tue, 08 Dec 2026 20:27:40 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 20:27:40 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 20:27:40 GMT
EXPOSE map[2368/tcp:{}]
# Tue, 08 Dec 2026 20:27:40 GMT
CMD ["node" "index.js"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:05f189f030f5abacf831d8639b56e84bbdcf20fb84bae5ed0445659f03c7f90e`  
		Last Modified: Tue, 01 Dec 2026 00:20:00 GMT  
		Size: 3.3 KB (3308 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79acb826898ffaeb4849920518c87d9b727c4483db40d3751741fb815d8e6d36`  
		Last Modified: Tue, 01 Dec 2026 00:20:02 GMT  
		Size: 56.5 MB (56451698 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4ab6a07618aa405e652bfd11b9ac70f2977fdec60132c4e1124f1a774399ae33`  
		Last Modified: Tue, 01 Dec 2026 00:20:00 GMT  
		Size: 448.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3ab5e033191ec3b025ae6e87d38c40891c9f484414540225f773a3b42dc6626f`  
		Last Modified: Tue, 08 Dec 2026 20:28:03 GMT  
		Size: 5.3 MB (5347213 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:854cde0e57db4944fbfd3757d49548d132ef015c2cc24eff48bcbdedd9c3f0a8`  
		Last Modified: Tue, 08 Dec 2026 20:28:03 GMT  
		Size: 1.3 KB (1253 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8ac8123a5891a9fe6ca3c962efeeaa5a5ca9a2aa3c6bfcfa991423a6959689d`  
		Last Modified: Tue, 08 Dec 2026 20:28:05 GMT  
		Size: 57.2 MB (57150675 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:412ab927d9387c62919528573ad836aa590a4fc0b99b8577b5ac9dde77d3a176`  
		Last Modified: Tue, 08 Dec 2026 20:28:03 GMT  
		Size: 378.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9c236ceae8b1b3b45fb599a7b80397e1797bdf4908db65c063abe5ed29579ee`  
		Last Modified: Tue, 08 Dec 2026 20:28:04 GMT  
		Size: 146.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1b12a141a6615880ffcfbd246822450b1e6e58cfde93cf29962b3a25f0d59cb1`  
		Last Modified: Tue, 08 Dec 2026 20:28:04 GMT  
		Size: 1.8 KB (1830 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6.82.0-next-trixie` - unknown; unknown

```console
$ docker pull ghost@sha256:8644705ffdf51223b19e8db540864fc6a101b0f1c0dee24dccba15ff0d7a7257
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3664652 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c0117c07432c05ae0216f7a903215a66b2604e179a2f3998037f330654de6efb`

```dockerfile
```

-	Layers:
	-	`sha256:b4913fcf81a54b27d181cd30df7f473da939a53ee2b83f3051303a2d406ea10d`  
		Last Modified: Tue, 08 Dec 2026 20:28:03 GMT  
		Size: 3.6 MB (3620456 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9b9ff70b230e67fbc850d0f59e28ac415af6c71a78ad5dd675113aa7ef60adec`  
		Last Modified: Tue, 08 Dec 2026 20:28:03 GMT  
		Size: 44.2 KB (44196 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:alpine`

```console
$ docker pull ghost@sha256:ac451ed6e53063fdffe119d7b5e85cfedfa65ee11ec4cc9ad7b2741ff52d3dc1
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ghost:alpine` - linux; amd64

```console
$ docker pull ghost@sha256:456b944fd29e0e038fc8a5dd455a2fa9dee31b20f694cc1de5af0fd64121cf2b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **194.9 MB (194922442 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7de4e5088f651c5d7ab4ea08eb10f0ef40cdbdaff3f39d3e6e9f129e1752345f`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Wed, 11 Nov 2026 18:43:13 GMT
ENV NODE_VERSION=22.23.5
# Wed, 11 Nov 2026 18:43:13 GMT
RUN addgroup -g 1000 node     && adduser -u 1000 -G node -s /bin/sh -D node     && apk add --no-cache         libatomic         libstdc++     && apk add --no-cache --virtual .build-deps         gnupg         curl     && ARCH= OPENSSL_ARCH='linux*' && alpineArch="$(apk --print-arch)"       && case "${alpineArch##*-}" in         x86_64) ARCH='x64' OPENSSL_ARCH=linux-x86_64;;         aarch64) OPENSSL_ARCH=linux-aarch64;;         arm*) OPENSSL_ARCH=linux-armv4;;         s390x) OPENSSL_ARCH=linux-s390x;;         *) echo "unsupported architecture"; exit 1 ;;       esac     && export GNUPGHOME="$(mktemp -d)"     && set -ex     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do         { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||         { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done   && if [ "$ARCH" = "x64" ]; then     curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && ln -s /usr/local/bin/node /usr/local/bin/nodejs;   else     echo "Building from source"     && apk add --no-cache --virtual .build-deps-full         binutils-gold         g++         gcc         libgcc         linux-headers         make         python3         py-setuptools     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xf "node-v$NODE_VERSION.tar.xz"     && cd "node-v$NODE_VERSION"     && ./configure     && make -j$(getconf _NPROCESSORS_ONLN) V=     && make install     && apk del .build-deps-full     && cd ..     && rm -Rf "node-v$NODE_VERSION"     && rm "node-v$NODE_VERSION.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt;   fi   && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;   && apk del .build-deps   && node --version   && npm --version   && rm -rf /tmp/* # buildkit
# Wed, 11 Nov 2026 18:43:13 GMT
ENV YARN_VERSION=1.22.22
# Wed, 11 Nov 2026 18:43:17 GMT
RUN apk add --no-cache --virtual .build-deps-yarn curl gnupg tar   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apk del .build-deps-yarn   && yarn --version   && rm -rf /tmp/* # buildkit
# Wed, 11 Nov 2026 18:43:17 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 11 Nov 2026 18:43:17 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 11 Nov 2026 18:43:17 GMT
CMD ["node"]
# Tue, 08 Dec 2026 20:24:32 GMT
RUN apk add --no-cache 		bash # buildkit
# Tue, 08 Dec 2026 20:24:35 GMT
ENV GOSU_VERSION=1.19
# Tue, 08 Dec 2026 20:24:35 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 20:24:35 GMT
ENV NODE_ENV=production
# Tue, 08 Dec 2026 20:24:35 GMT
ENV GHOST_CLI_VERSION=1.35.0
# Tue, 08 Dec 2026 20:24:35 GMT
ENV GHOST_CLI_SHA=afc4ce08a018be8bbf8592c86af1cafc94a40cee
# Tue, 08 Dec 2026 20:24:35 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Tue, 08 Dec 2026 20:24:39 GMT
RUN set -eux; 		apk add --no-cache --virtual .ghost-cli-deps git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apk del --no-network .ghost-cli-deps; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Tue, 08 Dec 2026 20:24:39 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Tue, 08 Dec 2026 20:24:39 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Tue, 08 Dec 2026 20:24:39 GMT
ENV GHOST_VERSION=6.82.0
# Tue, 08 Dec 2026 20:24:53 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		apk add --no-cache --virtual .build-deps-ghost g++ linux-headers make python3 py3-setuptools; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apk del --no-network .build-deps-ghost; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Tue, 08 Dec 2026 20:24:53 GMT
WORKDIR /var/lib/ghost
# Tue, 08 Dec 2026 20:24:53 GMT
VOLUME [/var/lib/ghost/content]
# Tue, 08 Dec 2026 20:24:54 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 20:24:54 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 20:24:54 GMT
EXPOSE map[2368/tcp:{}]
# Tue, 08 Dec 2026 20:24:54 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:87aaee1f6667374a3b8e33a252954e01b1fac9749bb0c570022533b9120d13a1`  
		Last Modified: Wed, 11 Nov 2026 18:43:31 GMT  
		Size: 56.2 MB (56249638 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e868d1035e5072f0e369d44b840e8532b9500f7cc74aa8c908ccd2e1b9898eb3`  
		Last Modified: Wed, 11 Nov 2026 18:43:30 GMT  
		Size: 1.3 MB (1262428 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:177fffbd7f516ce769745a38154a76ab1cc31d9f87f1c4ea5e448f6548fea4c4`  
		Last Modified: Wed, 11 Nov 2026 18:43:30 GMT  
		Size: 443.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7b301c32ed7313a7f8cfdfe4a9f8342f3f5820df2949b79425fe946b04b5e96c`  
		Last Modified: Tue, 08 Dec 2026 20:25:28 GMT  
		Size: 823.5 KB (823453 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:21cb3b6135196b15a14af92972850b40c5981e23fa17fca62ca413ab2e056f5a`  
		Last Modified: Tue, 08 Dec 2026 20:25:28 GMT  
		Size: 904.1 KB (904121 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f42bda73a71aec9dc59a4b957dbb328085032b7e930bca37bb1874ebee78ef1`  
		Last Modified: Tue, 08 Dec 2026 20:25:28 GMT  
		Size: 10.2 MB (10201128 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:666ee9b0bff8e32bc964127158c534cf311e60c407954cf41d4ea54a8d55ccb6`  
		Last Modified: Tue, 08 Dec 2026 20:25:31 GMT  
		Size: 121.6 MB (121626983 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:978fd424cfcc4d8d469ce6e5629b08bdbac584d58d4fa1a1be5f5aa905292bee`  
		Last Modified: Tue, 08 Dec 2026 20:25:29 GMT  
		Size: 543.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:alpine` - unknown; unknown

```console
$ docker pull ghost@sha256:66dc7baefb220ef74b2c4daf035f6d548cf09e1407f9257f48504a62ec72589b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2124342 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:941cb60bc888bc60f750ca319a547524810029f77ae0dc0f68d47b96269492ca`

```dockerfile
```

-	Layers:
	-	`sha256:c06bf8862687ac0cd3c3f498258fc3d2822c2e425796d1816e1b774f2a28e6b9`  
		Last Modified: Tue, 08 Dec 2026 20:25:28 GMT  
		Size: 2.1 MB (2090429 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:df7154073e3f0343acb8f3a61a0be75cb8d4b4db19efff3184b6417c8677ecb7`  
		Last Modified: Tue, 08 Dec 2026 20:25:28 GMT  
		Size: 33.9 KB (33913 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:alpine` - linux; arm64 variant v8

```console
$ docker pull ghost@sha256:57bdbff503ee595ec1efeca743028a6877fa3d02ffd6965428f990ffd0672d75
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **195.2 MB (195152238 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:69f5de487720bd7b24f5caceb51ee812a4e65e2214b105c9fde61d189df09742`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Thu, 12 Nov 2026 00:28:57 GMT
ENV NODE_VERSION=22.23.5
# Thu, 12 Nov 2026 00:28:57 GMT
RUN addgroup -g 1000 node     && adduser -u 1000 -G node -s /bin/sh -D node     && apk add --no-cache         libatomic         libstdc++     && apk add --no-cache --virtual .build-deps         gnupg         curl     && ARCH= OPENSSL_ARCH='linux*' && alpineArch="$(apk --print-arch)"       && case "${alpineArch##*-}" in         x86_64) ARCH='x64' OPENSSL_ARCH=linux-x86_64;;         aarch64) OPENSSL_ARCH=linux-aarch64;;         arm*) OPENSSL_ARCH=linux-armv4;;         s390x) OPENSSL_ARCH=linux-s390x;;         *) echo "unsupported architecture"; exit 1 ;;       esac     && export GNUPGHOME="$(mktemp -d)"     && set -ex     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do         { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||         { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done   && if [ "$ARCH" = "x64" ]; then     curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && ln -s /usr/local/bin/node /usr/local/bin/nodejs;   else     echo "Building from source"     && apk add --no-cache --virtual .build-deps-full         binutils-gold         g++         gcc         libgcc         linux-headers         make         python3         py-setuptools     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xf "node-v$NODE_VERSION.tar.xz"     && cd "node-v$NODE_VERSION"     && ./configure     && make -j$(getconf _NPROCESSORS_ONLN) V=     && make install     && apk del .build-deps-full     && cd ..     && rm -Rf "node-v$NODE_VERSION"     && rm "node-v$NODE_VERSION.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt;   fi   && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;   && apk del .build-deps   && node --version   && npm --version   && rm -rf /tmp/* # buildkit
# Thu, 12 Nov 2026 00:28:57 GMT
ENV YARN_VERSION=1.22.22
# Thu, 12 Nov 2026 00:29:01 GMT
RUN apk add --no-cache --virtual .build-deps-yarn curl gnupg tar   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apk del .build-deps-yarn   && yarn --version   && rm -rf /tmp/* # buildkit
# Thu, 12 Nov 2026 00:29:01 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 12 Nov 2026 00:29:01 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 12 Nov 2026 00:29:01 GMT
CMD ["node"]
# Tue, 08 Dec 2026 20:24:58 GMT
RUN apk add --no-cache 		bash # buildkit
# Tue, 08 Dec 2026 20:25:01 GMT
ENV GOSU_VERSION=1.19
# Tue, 08 Dec 2026 20:25:01 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 20:25:01 GMT
ENV NODE_ENV=production
# Tue, 08 Dec 2026 20:25:01 GMT
ENV GHOST_CLI_VERSION=1.35.0
# Tue, 08 Dec 2026 20:25:01 GMT
ENV GHOST_CLI_SHA=afc4ce08a018be8bbf8592c86af1cafc94a40cee
# Tue, 08 Dec 2026 20:25:01 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Tue, 08 Dec 2026 20:25:06 GMT
RUN set -eux; 		apk add --no-cache --virtual .ghost-cli-deps git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apk del --no-network .ghost-cli-deps; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Tue, 08 Dec 2026 20:25:06 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Tue, 08 Dec 2026 20:25:06 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Tue, 08 Dec 2026 20:25:06 GMT
ENV GHOST_VERSION=6.82.0
# Tue, 08 Dec 2026 20:25:21 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		apk add --no-cache --virtual .build-deps-ghost g++ linux-headers make python3 py3-setuptools; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apk del --no-network .build-deps-ghost; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Tue, 08 Dec 2026 20:25:22 GMT
WORKDIR /var/lib/ghost
# Tue, 08 Dec 2026 20:25:22 GMT
VOLUME [/var/lib/ghost/content]
# Tue, 08 Dec 2026 20:25:22 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 20:25:22 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 20:25:22 GMT
EXPOSE map[2368/tcp:{}]
# Tue, 08 Dec 2026 20:25:22 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d0a7305242947ff5acc28f1d1658e557b48f99d0f8173d83cdb90950dd8a154`  
		Last Modified: Thu, 12 Nov 2026 00:29:19 GMT  
		Size: 55.7 MB (55699454 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bec7aaabd7f9f12cfce96e50f7ed6cca9da43db1dcce21d8b302e2d16db7cd6e`  
		Last Modified: Thu, 12 Nov 2026 00:29:17 GMT  
		Size: 1.3 MB (1262921 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d7c36ecc3656baea124618f97c50a789bc3876090882a45ef8fb1d053deb7c38`  
		Last Modified: Thu, 12 Nov 2026 00:29:17 GMT  
		Size: 443.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7cccb6b848d35db8271d9b14eba4e6fcdffd959f0cab7152ad654afc426db948`  
		Last Modified: Tue, 08 Dec 2026 20:26:01 GMT  
		Size: 892.0 KB (891994 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64b2fde5ce5a1d66ee240a282e29510533a525d783324031c513532d4d1ef978`  
		Last Modified: Tue, 08 Dec 2026 20:26:01 GMT  
		Size: 857.7 KB (857738 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e71a9db2fa54047ce2a05bef07bea06d193307bb8f410e5dd5c6492a890a0df5`  
		Last Modified: Tue, 08 Dec 2026 20:26:01 GMT  
		Size: 10.2 MB (10201794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:046754e7fc37ce504793e082a60f98f196a34d3a25047b091a4cde5a51969eda`  
		Last Modified: Tue, 08 Dec 2026 20:26:04 GMT  
		Size: 122.0 MB (122046727 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:925ce0c2e5a2d83b2c0c7baae4b76ac97bfc29d60caa45d501db878adb22c76f`  
		Last Modified: Tue, 08 Dec 2026 20:26:03 GMT  
		Size: 540.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:alpine` - unknown; unknown

```console
$ docker pull ghost@sha256:37ec1e7c0588ee9bb0fc25de6efda5b87e47ae96a3a0c117d26a4e56f898480a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2124023 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:05530aa832756bcde6ce4d66e93560cd6de8da7e48ba93395c08a554ba954f6f`

```dockerfile
```

-	Layers:
	-	`sha256:188ddbbe544c4b6e9597719864e76c93260324e8dc218442171f0844b729db89`  
		Last Modified: Tue, 08 Dec 2026 20:26:01 GMT  
		Size: 2.1 MB (2089913 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b5487e3b7b7c2cbc855d889bf8647db23d5d793c356e08512997c80bdfdd39ae`  
		Last Modified: Tue, 08 Dec 2026 20:26:01 GMT  
		Size: 34.1 KB (34110 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:alpine3.24`

```console
$ docker pull ghost@sha256:ac451ed6e53063fdffe119d7b5e85cfedfa65ee11ec4cc9ad7b2741ff52d3dc1
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ghost:alpine3.24` - linux; amd64

```console
$ docker pull ghost@sha256:456b944fd29e0e038fc8a5dd455a2fa9dee31b20f694cc1de5af0fd64121cf2b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **194.9 MB (194922442 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7de4e5088f651c5d7ab4ea08eb10f0ef40cdbdaff3f39d3e6e9f129e1752345f`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Wed, 11 Nov 2026 18:43:13 GMT
ENV NODE_VERSION=22.23.5
# Wed, 11 Nov 2026 18:43:13 GMT
RUN addgroup -g 1000 node     && adduser -u 1000 -G node -s /bin/sh -D node     && apk add --no-cache         libatomic         libstdc++     && apk add --no-cache --virtual .build-deps         gnupg         curl     && ARCH= OPENSSL_ARCH='linux*' && alpineArch="$(apk --print-arch)"       && case "${alpineArch##*-}" in         x86_64) ARCH='x64' OPENSSL_ARCH=linux-x86_64;;         aarch64) OPENSSL_ARCH=linux-aarch64;;         arm*) OPENSSL_ARCH=linux-armv4;;         s390x) OPENSSL_ARCH=linux-s390x;;         *) echo "unsupported architecture"; exit 1 ;;       esac     && export GNUPGHOME="$(mktemp -d)"     && set -ex     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do         { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||         { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done   && if [ "$ARCH" = "x64" ]; then     curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && ln -s /usr/local/bin/node /usr/local/bin/nodejs;   else     echo "Building from source"     && apk add --no-cache --virtual .build-deps-full         binutils-gold         g++         gcc         libgcc         linux-headers         make         python3         py-setuptools     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xf "node-v$NODE_VERSION.tar.xz"     && cd "node-v$NODE_VERSION"     && ./configure     && make -j$(getconf _NPROCESSORS_ONLN) V=     && make install     && apk del .build-deps-full     && cd ..     && rm -Rf "node-v$NODE_VERSION"     && rm "node-v$NODE_VERSION.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt;   fi   && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;   && apk del .build-deps   && node --version   && npm --version   && rm -rf /tmp/* # buildkit
# Wed, 11 Nov 2026 18:43:13 GMT
ENV YARN_VERSION=1.22.22
# Wed, 11 Nov 2026 18:43:17 GMT
RUN apk add --no-cache --virtual .build-deps-yarn curl gnupg tar   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apk del .build-deps-yarn   && yarn --version   && rm -rf /tmp/* # buildkit
# Wed, 11 Nov 2026 18:43:17 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 11 Nov 2026 18:43:17 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 11 Nov 2026 18:43:17 GMT
CMD ["node"]
# Tue, 08 Dec 2026 20:24:32 GMT
RUN apk add --no-cache 		bash # buildkit
# Tue, 08 Dec 2026 20:24:35 GMT
ENV GOSU_VERSION=1.19
# Tue, 08 Dec 2026 20:24:35 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 20:24:35 GMT
ENV NODE_ENV=production
# Tue, 08 Dec 2026 20:24:35 GMT
ENV GHOST_CLI_VERSION=1.35.0
# Tue, 08 Dec 2026 20:24:35 GMT
ENV GHOST_CLI_SHA=afc4ce08a018be8bbf8592c86af1cafc94a40cee
# Tue, 08 Dec 2026 20:24:35 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Tue, 08 Dec 2026 20:24:39 GMT
RUN set -eux; 		apk add --no-cache --virtual .ghost-cli-deps git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apk del --no-network .ghost-cli-deps; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Tue, 08 Dec 2026 20:24:39 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Tue, 08 Dec 2026 20:24:39 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Tue, 08 Dec 2026 20:24:39 GMT
ENV GHOST_VERSION=6.82.0
# Tue, 08 Dec 2026 20:24:53 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		apk add --no-cache --virtual .build-deps-ghost g++ linux-headers make python3 py3-setuptools; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apk del --no-network .build-deps-ghost; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Tue, 08 Dec 2026 20:24:53 GMT
WORKDIR /var/lib/ghost
# Tue, 08 Dec 2026 20:24:53 GMT
VOLUME [/var/lib/ghost/content]
# Tue, 08 Dec 2026 20:24:54 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 20:24:54 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 20:24:54 GMT
EXPOSE map[2368/tcp:{}]
# Tue, 08 Dec 2026 20:24:54 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:87aaee1f6667374a3b8e33a252954e01b1fac9749bb0c570022533b9120d13a1`  
		Last Modified: Wed, 11 Nov 2026 18:43:31 GMT  
		Size: 56.2 MB (56249638 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e868d1035e5072f0e369d44b840e8532b9500f7cc74aa8c908ccd2e1b9898eb3`  
		Last Modified: Wed, 11 Nov 2026 18:43:30 GMT  
		Size: 1.3 MB (1262428 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:177fffbd7f516ce769745a38154a76ab1cc31d9f87f1c4ea5e448f6548fea4c4`  
		Last Modified: Wed, 11 Nov 2026 18:43:30 GMT  
		Size: 443.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7b301c32ed7313a7f8cfdfe4a9f8342f3f5820df2949b79425fe946b04b5e96c`  
		Last Modified: Tue, 08 Dec 2026 20:25:28 GMT  
		Size: 823.5 KB (823453 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:21cb3b6135196b15a14af92972850b40c5981e23fa17fca62ca413ab2e056f5a`  
		Last Modified: Tue, 08 Dec 2026 20:25:28 GMT  
		Size: 904.1 KB (904121 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f42bda73a71aec9dc59a4b957dbb328085032b7e930bca37bb1874ebee78ef1`  
		Last Modified: Tue, 08 Dec 2026 20:25:28 GMT  
		Size: 10.2 MB (10201128 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:666ee9b0bff8e32bc964127158c534cf311e60c407954cf41d4ea54a8d55ccb6`  
		Last Modified: Tue, 08 Dec 2026 20:25:31 GMT  
		Size: 121.6 MB (121626983 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:978fd424cfcc4d8d469ce6e5629b08bdbac584d58d4fa1a1be5f5aa905292bee`  
		Last Modified: Tue, 08 Dec 2026 20:25:29 GMT  
		Size: 543.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:alpine3.24` - unknown; unknown

```console
$ docker pull ghost@sha256:66dc7baefb220ef74b2c4daf035f6d548cf09e1407f9257f48504a62ec72589b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2124342 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:941cb60bc888bc60f750ca319a547524810029f77ae0dc0f68d47b96269492ca`

```dockerfile
```

-	Layers:
	-	`sha256:c06bf8862687ac0cd3c3f498258fc3d2822c2e425796d1816e1b774f2a28e6b9`  
		Last Modified: Tue, 08 Dec 2026 20:25:28 GMT  
		Size: 2.1 MB (2090429 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:df7154073e3f0343acb8f3a61a0be75cb8d4b4db19efff3184b6417c8677ecb7`  
		Last Modified: Tue, 08 Dec 2026 20:25:28 GMT  
		Size: 33.9 KB (33913 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:alpine3.24` - linux; arm64 variant v8

```console
$ docker pull ghost@sha256:57bdbff503ee595ec1efeca743028a6877fa3d02ffd6965428f990ffd0672d75
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **195.2 MB (195152238 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:69f5de487720bd7b24f5caceb51ee812a4e65e2214b105c9fde61d189df09742`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Thu, 12 Nov 2026 00:28:57 GMT
ENV NODE_VERSION=22.23.5
# Thu, 12 Nov 2026 00:28:57 GMT
RUN addgroup -g 1000 node     && adduser -u 1000 -G node -s /bin/sh -D node     && apk add --no-cache         libatomic         libstdc++     && apk add --no-cache --virtual .build-deps         gnupg         curl     && ARCH= OPENSSL_ARCH='linux*' && alpineArch="$(apk --print-arch)"       && case "${alpineArch##*-}" in         x86_64) ARCH='x64' OPENSSL_ARCH=linux-x86_64;;         aarch64) OPENSSL_ARCH=linux-aarch64;;         arm*) OPENSSL_ARCH=linux-armv4;;         s390x) OPENSSL_ARCH=linux-s390x;;         *) echo "unsupported architecture"; exit 1 ;;       esac     && export GNUPGHOME="$(mktemp -d)"     && set -ex     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do         { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||         { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done   && if [ "$ARCH" = "x64" ]; then     curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && ln -s /usr/local/bin/node /usr/local/bin/nodejs;   else     echo "Building from source"     && apk add --no-cache --virtual .build-deps-full         binutils-gold         g++         gcc         libgcc         linux-headers         make         python3         py-setuptools     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xf "node-v$NODE_VERSION.tar.xz"     && cd "node-v$NODE_VERSION"     && ./configure     && make -j$(getconf _NPROCESSORS_ONLN) V=     && make install     && apk del .build-deps-full     && cd ..     && rm -Rf "node-v$NODE_VERSION"     && rm "node-v$NODE_VERSION.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt;   fi   && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;   && apk del .build-deps   && node --version   && npm --version   && rm -rf /tmp/* # buildkit
# Thu, 12 Nov 2026 00:28:57 GMT
ENV YARN_VERSION=1.22.22
# Thu, 12 Nov 2026 00:29:01 GMT
RUN apk add --no-cache --virtual .build-deps-yarn curl gnupg tar   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apk del .build-deps-yarn   && yarn --version   && rm -rf /tmp/* # buildkit
# Thu, 12 Nov 2026 00:29:01 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 12 Nov 2026 00:29:01 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 12 Nov 2026 00:29:01 GMT
CMD ["node"]
# Tue, 08 Dec 2026 20:24:58 GMT
RUN apk add --no-cache 		bash # buildkit
# Tue, 08 Dec 2026 20:25:01 GMT
ENV GOSU_VERSION=1.19
# Tue, 08 Dec 2026 20:25:01 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 20:25:01 GMT
ENV NODE_ENV=production
# Tue, 08 Dec 2026 20:25:01 GMT
ENV GHOST_CLI_VERSION=1.35.0
# Tue, 08 Dec 2026 20:25:01 GMT
ENV GHOST_CLI_SHA=afc4ce08a018be8bbf8592c86af1cafc94a40cee
# Tue, 08 Dec 2026 20:25:01 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Tue, 08 Dec 2026 20:25:06 GMT
RUN set -eux; 		apk add --no-cache --virtual .ghost-cli-deps git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apk del --no-network .ghost-cli-deps; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Tue, 08 Dec 2026 20:25:06 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Tue, 08 Dec 2026 20:25:06 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Tue, 08 Dec 2026 20:25:06 GMT
ENV GHOST_VERSION=6.82.0
# Tue, 08 Dec 2026 20:25:21 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		apk add --no-cache --virtual .build-deps-ghost g++ linux-headers make python3 py3-setuptools; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apk del --no-network .build-deps-ghost; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Tue, 08 Dec 2026 20:25:22 GMT
WORKDIR /var/lib/ghost
# Tue, 08 Dec 2026 20:25:22 GMT
VOLUME [/var/lib/ghost/content]
# Tue, 08 Dec 2026 20:25:22 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 20:25:22 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 20:25:22 GMT
EXPOSE map[2368/tcp:{}]
# Tue, 08 Dec 2026 20:25:22 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d0a7305242947ff5acc28f1d1658e557b48f99d0f8173d83cdb90950dd8a154`  
		Last Modified: Thu, 12 Nov 2026 00:29:19 GMT  
		Size: 55.7 MB (55699454 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bec7aaabd7f9f12cfce96e50f7ed6cca9da43db1dcce21d8b302e2d16db7cd6e`  
		Last Modified: Thu, 12 Nov 2026 00:29:17 GMT  
		Size: 1.3 MB (1262921 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d7c36ecc3656baea124618f97c50a789bc3876090882a45ef8fb1d053deb7c38`  
		Last Modified: Thu, 12 Nov 2026 00:29:17 GMT  
		Size: 443.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7cccb6b848d35db8271d9b14eba4e6fcdffd959f0cab7152ad654afc426db948`  
		Last Modified: Tue, 08 Dec 2026 20:26:01 GMT  
		Size: 892.0 KB (891994 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64b2fde5ce5a1d66ee240a282e29510533a525d783324031c513532d4d1ef978`  
		Last Modified: Tue, 08 Dec 2026 20:26:01 GMT  
		Size: 857.7 KB (857738 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e71a9db2fa54047ce2a05bef07bea06d193307bb8f410e5dd5c6492a890a0df5`  
		Last Modified: Tue, 08 Dec 2026 20:26:01 GMT  
		Size: 10.2 MB (10201794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:046754e7fc37ce504793e082a60f98f196a34d3a25047b091a4cde5a51969eda`  
		Last Modified: Tue, 08 Dec 2026 20:26:04 GMT  
		Size: 122.0 MB (122046727 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:925ce0c2e5a2d83b2c0c7baae4b76ac97bfc29d60caa45d501db878adb22c76f`  
		Last Modified: Tue, 08 Dec 2026 20:26:03 GMT  
		Size: 540.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:alpine3.24` - unknown; unknown

```console
$ docker pull ghost@sha256:37ec1e7c0588ee9bb0fc25de6efda5b87e47ae96a3a0c117d26a4e56f898480a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2124023 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:05530aa832756bcde6ce4d66e93560cd6de8da7e48ba93395c08a554ba954f6f`

```dockerfile
```

-	Layers:
	-	`sha256:188ddbbe544c4b6e9597719864e76c93260324e8dc218442171f0844b729db89`  
		Last Modified: Tue, 08 Dec 2026 20:26:01 GMT  
		Size: 2.1 MB (2089913 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b5487e3b7b7c2cbc855d889bf8647db23d5d793c356e08512997c80bdfdd39ae`  
		Last Modified: Tue, 08 Dec 2026 20:26:01 GMT  
		Size: 34.1 KB (34110 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:bookworm`

```console
$ docker pull ghost@sha256:c4f0b76ce67a6c27fd603215f971cdedb4c605e5448deb1dd6337f34a3abcce1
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
$ docker pull ghost@sha256:b7bb2e3240aaf417dac18b7e58d2c20abdfe96b0a69fc1b8ea6159ed2d696d23
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **219.8 MB (219791271 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:30ba547e556e31fef0f216b4e8c7ed09e6a7b5aa1d8e876ff720438c0f91640a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:42:46 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Tue, 24 Nov 2026 04:43:06 GMT
ENV NODE_VERSION=22.23.5
# Tue, 24 Nov 2026 04:43:06 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       armhf) ARCH='armv7l' OPENSSL_ARCH='linux-armv4';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Tue, 24 Nov 2026 04:43:06 GMT
ENV YARN_VERSION=1.22.22
# Tue, 24 Nov 2026 04:43:18 GMT
RUN set -ex   && savedAptMark="$(apt-mark showmanual)"   && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr --no-install-recommends   && rm -rf /var/lib/apt/lists/*   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apt-mark auto '.*' > /dev/null   && { [ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; }   && find /usr/local -type f -executable -exec ldd '{}' ';'     | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'     | sort -u     | xargs -r dpkg-query --search     | cut -d: -f1     | sort -u     | xargs -r apt-mark manual   && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false   && yarn --version   && rm -rf /tmp/* # buildkit
# Tue, 24 Nov 2026 04:43:18 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 24 Nov 2026 04:43:18 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 24 Nov 2026 04:43:18 GMT
CMD ["node"]
# Tue, 08 Dec 2026 20:23:28 GMT
ENV GOSU_VERSION=1.19
# Tue, 08 Dec 2026 20:23:28 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 20:23:28 GMT
ENV NODE_ENV=production
# Tue, 08 Dec 2026 20:23:28 GMT
ENV GHOST_CLI_VERSION=1.35.0
# Tue, 08 Dec 2026 20:23:28 GMT
ENV GHOST_CLI_SHA=afc4ce08a018be8bbf8592c86af1cafc94a40cee
# Tue, 08 Dec 2026 20:23:28 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Tue, 08 Dec 2026 20:23:40 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Tue, 08 Dec 2026 20:23:40 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Tue, 08 Dec 2026 20:23:40 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Tue, 08 Dec 2026 20:23:40 GMT
ENV GHOST_VERSION=6.82.0
# Tue, 08 Dec 2026 20:24:10 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends g++ make python3; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Tue, 08 Dec 2026 20:24:11 GMT
WORKDIR /var/lib/ghost
# Tue, 08 Dec 2026 20:24:11 GMT
VOLUME [/var/lib/ghost/content]
# Tue, 08 Dec 2026 20:24:11 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 20:24:11 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 20:24:11 GMT
EXPOSE map[2368/tcp:{}]
# Tue, 08 Dec 2026 20:24:11 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a91b0b7a87666b52e2c664aeb242d0c929b898fe8c4bc5ee8493095c175dd00a`  
		Last Modified: Tue, 24 Nov 2026 04:43:33 GMT  
		Size: 3.3 KB (3305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39c6e77e2b8aaac8c41e361d47146661fa582ed40100519f225c9ad04fe27c79`  
		Last Modified: Tue, 24 Nov 2026 04:43:34 GMT  
		Size: 49.9 MB (49903742 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f1ba352bd2d94c2e4431afde1b4b13e4769ae9d655d8008a076f5098a62a08e1`  
		Last Modified: Tue, 24 Nov 2026 04:43:33 GMT  
		Size: 1.7 MB (1713023 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ab344e3c84533fcae757b7e9524cd91782fb54b556b1c646fbed525c778fb21`  
		Last Modified: Tue, 24 Nov 2026 04:43:33 GMT  
		Size: 445.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d77cf3771082d1698a6a0aa8f172e14392bf368e370e1e9b1f15217cdee4702f`  
		Last Modified: Tue, 08 Dec 2026 20:24:44 GMT  
		Size: 1.2 MB (1247970 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48a57de6235e4aee33320abdea9316518c7682bdd78a01d475d7b81486baf25f`  
		Last Modified: Tue, 08 Dec 2026 20:24:44 GMT  
		Size: 10.7 MB (10659966 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4da4c5ac3f27d62096787b42be09d72777d9ecd53f3a78b207317b42689fe132`  
		Last Modified: Tue, 08 Dec 2026 20:24:47 GMT  
		Size: 128.0 MB (128014286 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:530734955606488dcf0af6264c6aaff160a4e43b96be41689a9641a297718b87`  
		Last Modified: Tue, 08 Dec 2026 20:24:44 GMT  
		Size: 542.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:bookworm` - unknown; unknown

```console
$ docker pull ghost@sha256:1c0db8b9449e2b3f8f48dbd0c75c4b0fd50ada6f4eb48eadc87792cda4a3e724
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4335255 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eaa604b7a3159ce8b325d8e903691d7e2f2d635e81b6c22ea4cb3f5f1bdbf788`

```dockerfile
```

-	Layers:
	-	`sha256:f0046295c2b9502f13c0861ab65866ac08418a61e04af129198e06ffe541a0a4`  
		Last Modified: Tue, 08 Dec 2026 20:24:44 GMT  
		Size: 4.3 MB (4300567 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8110ccaff80d07422475a4f2f8e23bcc3758da9f11c98bb6d12b80a44271d8f4`  
		Last Modified: Tue, 08 Dec 2026 20:24:44 GMT  
		Size: 34.7 KB (34688 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:bookworm` - linux; arm variant v7

```console
$ docker pull ghost@sha256:bcb81d805b15d1478b832488df0b9504af8546f73f65a07112a672da4b9ce0d2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **217.7 MB (217719626 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1781dd4b9a101c3ed3647d16ec265f975f489c94b582d6b2d8b2724b91e0c1e1`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 05:18:58 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Tue, 24 Nov 2026 05:19:20 GMT
ENV NODE_VERSION=22.23.5
# Tue, 24 Nov 2026 05:19:20 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       armhf) ARCH='armv7l' OPENSSL_ARCH='linux-armv4';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Tue, 24 Nov 2026 05:19:20 GMT
ENV YARN_VERSION=1.22.22
# Tue, 24 Nov 2026 05:19:34 GMT
RUN set -ex   && savedAptMark="$(apt-mark showmanual)"   && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr --no-install-recommends   && rm -rf /var/lib/apt/lists/*   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apt-mark auto '.*' > /dev/null   && { [ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; }   && find /usr/local -type f -executable -exec ldd '{}' ';'     | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'     | sort -u     | xargs -r dpkg-query --search     | cut -d: -f1     | sort -u     | xargs -r apt-mark manual   && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false   && yarn --version   && rm -rf /tmp/* # buildkit
# Tue, 24 Nov 2026 05:19:34 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 24 Nov 2026 05:19:34 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 24 Nov 2026 05:19:34 GMT
CMD ["node"]
# Tue, 08 Dec 2026 20:23:21 GMT
ENV GOSU_VERSION=1.19
# Tue, 08 Dec 2026 20:23:21 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 20:23:21 GMT
ENV NODE_ENV=production
# Tue, 08 Dec 2026 20:23:21 GMT
ENV GHOST_CLI_VERSION=1.35.0
# Tue, 08 Dec 2026 20:23:21 GMT
ENV GHOST_CLI_SHA=afc4ce08a018be8bbf8592c86af1cafc94a40cee
# Tue, 08 Dec 2026 20:23:21 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Tue, 08 Dec 2026 20:23:40 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Tue, 08 Dec 2026 20:23:40 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Tue, 08 Dec 2026 20:23:40 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Tue, 08 Dec 2026 20:23:40 GMT
ENV GHOST_VERSION=6.82.0
# Tue, 08 Dec 2026 20:24:23 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends g++ make python3; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Tue, 08 Dec 2026 20:24:23 GMT
WORKDIR /var/lib/ghost
# Tue, 08 Dec 2026 20:24:23 GMT
VOLUME [/var/lib/ghost/content]
# Tue, 08 Dec 2026 20:24:23 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 20:24:23 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 20:24:23 GMT
EXPOSE map[2368/tcp:{}]
# Tue, 08 Dec 2026 20:24:23 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:dbe4636f037e07987ed4c9269c75a4aa8678e0b031a1905bc2239bdd57cdf136`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 24.0 MB (23961330 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:33c45e435b05eb96cb4f3b76e6c9cf972efd06801e430db19557c988e6187cad`  
		Last Modified: Tue, 24 Nov 2026 05:19:47 GMT  
		Size: 3.3 KB (3307 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2694c8756acc2c87bbe88a85b7841c94803903314706ebdbb2b6da44ddad8853`  
		Last Modified: Tue, 24 Nov 2026 05:19:49 GMT  
		Size: 44.6 MB (44598478 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:95d11a0a8ed4de877349467f3599b98584772f5eb7ae856f38850d1d8852a9dd`  
		Last Modified: Tue, 24 Nov 2026 05:19:47 GMT  
		Size: 1.7 MB (1713188 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ab0fd6d432b8ead439ea7f99f89bbbfbf8e4e6c9f15eeb44f1f9270e6b99fac`  
		Last Modified: Tue, 24 Nov 2026 05:19:48 GMT  
		Size: 446.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7807291b59917b10d35c5b5af7e5aac881d5205a9f5e7ae967d467f2d6fce286`  
		Last Modified: Tue, 08 Dec 2026 20:25:03 GMT  
		Size: 1.2 MB (1214831 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:92c760d820e2fd3ad686065e46e557542a3e47e794facc60f83bfd7c00a9ad91`  
		Last Modified: Tue, 08 Dec 2026 20:25:04 GMT  
		Size: 17.6 MB (17592668 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4c9da0f433d26233b69d601bfac61628f5d74d2c3fa8e3206b1dce62c42ef924`  
		Last Modified: Tue, 08 Dec 2026 20:25:06 GMT  
		Size: 128.6 MB (128634805 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f9e8dad9e23f05ddb4f0753dcc9975496d21e493f2c1861976cb828bde4e837e`  
		Last Modified: Tue, 08 Dec 2026 20:25:03 GMT  
		Size: 541.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:bookworm` - unknown; unknown

```console
$ docker pull ghost@sha256:aa2345d0f83f0a14832aaea9e708bb00468d3a42741493967ac37e2c989f6fba
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.4 MB (4371725 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7587725bfb9d1e58982205248277140acd1b2face6e1ee7bcf504a010acb83ab`

```dockerfile
```

-	Layers:
	-	`sha256:72da2b51d4cd8b7aa3a8236904333a0e2f8fa149c4a0a701fdef96d7520a4bfe`  
		Last Modified: Tue, 08 Dec 2026 20:25:03 GMT  
		Size: 4.3 MB (4336899 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e64e6c64512d8afdea86a8201b7db75d74b3cb7bc9157058577987a7ffc58f9c`  
		Last Modified: Tue, 08 Dec 2026 20:25:03 GMT  
		Size: 34.8 KB (34826 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:bookworm` - linux; arm64 variant v8

```console
$ docker pull ghost@sha256:f9605f8efaa7c04111df29e8894e9c8fa8f02b0743af7cf0008639d83bc9e47f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **220.1 MB (220055819 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9b9f3d65f4d39d39d9a326611e99701476f0faf02b2e4fa21954fa5454d4379d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:46:55 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Tue, 24 Nov 2026 04:47:15 GMT
ENV NODE_VERSION=22.23.5
# Tue, 24 Nov 2026 04:47:15 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       armhf) ARCH='armv7l' OPENSSL_ARCH='linux-armv4';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Tue, 24 Nov 2026 04:47:15 GMT
ENV YARN_VERSION=1.22.22
# Tue, 24 Nov 2026 04:47:28 GMT
RUN set -ex   && savedAptMark="$(apt-mark showmanual)"   && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr --no-install-recommends   && rm -rf /var/lib/apt/lists/*   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apt-mark auto '.*' > /dev/null   && { [ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; }   && find /usr/local -type f -executable -exec ldd '{}' ';'     | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'     | sort -u     | xargs -r dpkg-query --search     | cut -d: -f1     | sort -u     | xargs -r apt-mark manual   && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false   && yarn --version   && rm -rf /tmp/* # buildkit
# Tue, 24 Nov 2026 04:47:28 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 24 Nov 2026 04:47:28 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 24 Nov 2026 04:47:28 GMT
CMD ["node"]
# Tue, 08 Dec 2026 20:23:21 GMT
ENV GOSU_VERSION=1.19
# Tue, 08 Dec 2026 20:23:21 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 20:23:21 GMT
ENV NODE_ENV=production
# Tue, 08 Dec 2026 20:23:21 GMT
ENV GHOST_CLI_VERSION=1.35.0
# Tue, 08 Dec 2026 20:23:21 GMT
ENV GHOST_CLI_SHA=afc4ce08a018be8bbf8592c86af1cafc94a40cee
# Tue, 08 Dec 2026 20:23:21 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Tue, 08 Dec 2026 20:23:35 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Tue, 08 Dec 2026 20:23:35 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Tue, 08 Dec 2026 20:23:35 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Tue, 08 Dec 2026 20:23:35 GMT
ENV GHOST_VERSION=6.82.0
# Tue, 08 Dec 2026 20:24:04 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends g++ make python3; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Tue, 08 Dec 2026 20:24:05 GMT
WORKDIR /var/lib/ghost
# Tue, 08 Dec 2026 20:24:05 GMT
VOLUME [/var/lib/ghost/content]
# Tue, 08 Dec 2026 20:24:05 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 20:24:05 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 20:24:05 GMT
EXPOSE map[2368/tcp:{}]
# Tue, 08 Dec 2026 20:24:05 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:7f1aa0b5c351d0542b2066749ed47608e5873bcdd1fd14f4df6f0a05cac02f8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:09 GMT  
		Size: 28.1 MB (28144305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ffa9850d80ac251f798759e70d13f5b23247104cdbc29529ac33da67803dc709`  
		Last Modified: Tue, 24 Nov 2026 04:47:43 GMT  
		Size: 3.3 KB (3303 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8bb20b278fc7393990169b04560e84cec5828651fc1a4a2d22be8db47adac174`  
		Last Modified: Tue, 24 Nov 2026 04:47:45 GMT  
		Size: 50.0 MB (50044390 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:554452bf9594dae031b6e20e06e2df5ca7da3a17616a5ffb88c74d50d7acffa8`  
		Last Modified: Tue, 24 Nov 2026 04:47:44 GMT  
		Size: 1.7 MB (1713007 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9fe1c356e323ea430bdf1f8946cf3a3bb4ce90445f22aefeb16b63f931d0f007`  
		Last Modified: Tue, 24 Nov 2026 04:47:44 GMT  
		Size: 446.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:76e0a76a74c2f5f08ab71dcd75c70f6c745da06f407671dea9413824e62b4869`  
		Last Modified: Tue, 08 Dec 2026 20:24:46 GMT  
		Size: 1.2 MB (1201957 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eb14063b8a4518241f03743b12a081e15d43239729086f241114c99e43071a11`  
		Last Modified: Tue, 08 Dec 2026 20:24:47 GMT  
		Size: 10.7 MB (10661459 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2ca3930163adfe9bf2503c2a39bf32d1a5acea599287b4b334ecc46ae9564b1d`  
		Last Modified: Tue, 08 Dec 2026 20:24:49 GMT  
		Size: 128.3 MB (128286380 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ee9aa77f3548aed05eeab455a44a2e176e23c0e572f91e4ec009693a61d693c`  
		Last Modified: Tue, 08 Dec 2026 20:24:46 GMT  
		Size: 540.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:bookworm` - unknown; unknown

```console
$ docker pull ghost@sha256:e4cfc6bf91e2c7592dae780221e7cf2cccbeacbf320c0dc134358dd812c85561
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4335766 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3845f257dcaf4dd108c814b3802dab554677d9f03e0c5cdf5640cbed6c148b42`

```dockerfile
```

-	Layers:
	-	`sha256:6116af5170a2071e79d8aa461f71f31629a99a04d4a327161ad60127c10ede7a`  
		Last Modified: Tue, 08 Dec 2026 20:24:46 GMT  
		Size: 4.3 MB (4300896 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4667fb7da3f24da856187feaec928e665c4a09621d73184613a64de11f09cab3`  
		Last Modified: Tue, 08 Dec 2026 20:24:46 GMT  
		Size: 34.9 KB (34870 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:latest`

```console
$ docker pull ghost@sha256:c4f0b76ce67a6c27fd603215f971cdedb4c605e5448deb1dd6337f34a3abcce1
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
$ docker pull ghost@sha256:b7bb2e3240aaf417dac18b7e58d2c20abdfe96b0a69fc1b8ea6159ed2d696d23
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **219.8 MB (219791271 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:30ba547e556e31fef0f216b4e8c7ed09e6a7b5aa1d8e876ff720438c0f91640a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:42:46 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Tue, 24 Nov 2026 04:43:06 GMT
ENV NODE_VERSION=22.23.5
# Tue, 24 Nov 2026 04:43:06 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       armhf) ARCH='armv7l' OPENSSL_ARCH='linux-armv4';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Tue, 24 Nov 2026 04:43:06 GMT
ENV YARN_VERSION=1.22.22
# Tue, 24 Nov 2026 04:43:18 GMT
RUN set -ex   && savedAptMark="$(apt-mark showmanual)"   && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr --no-install-recommends   && rm -rf /var/lib/apt/lists/*   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apt-mark auto '.*' > /dev/null   && { [ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; }   && find /usr/local -type f -executable -exec ldd '{}' ';'     | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'     | sort -u     | xargs -r dpkg-query --search     | cut -d: -f1     | sort -u     | xargs -r apt-mark manual   && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false   && yarn --version   && rm -rf /tmp/* # buildkit
# Tue, 24 Nov 2026 04:43:18 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 24 Nov 2026 04:43:18 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 24 Nov 2026 04:43:18 GMT
CMD ["node"]
# Tue, 08 Dec 2026 20:23:28 GMT
ENV GOSU_VERSION=1.19
# Tue, 08 Dec 2026 20:23:28 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 20:23:28 GMT
ENV NODE_ENV=production
# Tue, 08 Dec 2026 20:23:28 GMT
ENV GHOST_CLI_VERSION=1.35.0
# Tue, 08 Dec 2026 20:23:28 GMT
ENV GHOST_CLI_SHA=afc4ce08a018be8bbf8592c86af1cafc94a40cee
# Tue, 08 Dec 2026 20:23:28 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Tue, 08 Dec 2026 20:23:40 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Tue, 08 Dec 2026 20:23:40 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Tue, 08 Dec 2026 20:23:40 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Tue, 08 Dec 2026 20:23:40 GMT
ENV GHOST_VERSION=6.82.0
# Tue, 08 Dec 2026 20:24:10 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends g++ make python3; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Tue, 08 Dec 2026 20:24:11 GMT
WORKDIR /var/lib/ghost
# Tue, 08 Dec 2026 20:24:11 GMT
VOLUME [/var/lib/ghost/content]
# Tue, 08 Dec 2026 20:24:11 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 20:24:11 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 20:24:11 GMT
EXPOSE map[2368/tcp:{}]
# Tue, 08 Dec 2026 20:24:11 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a91b0b7a87666b52e2c664aeb242d0c929b898fe8c4bc5ee8493095c175dd00a`  
		Last Modified: Tue, 24 Nov 2026 04:43:33 GMT  
		Size: 3.3 KB (3305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39c6e77e2b8aaac8c41e361d47146661fa582ed40100519f225c9ad04fe27c79`  
		Last Modified: Tue, 24 Nov 2026 04:43:34 GMT  
		Size: 49.9 MB (49903742 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f1ba352bd2d94c2e4431afde1b4b13e4769ae9d655d8008a076f5098a62a08e1`  
		Last Modified: Tue, 24 Nov 2026 04:43:33 GMT  
		Size: 1.7 MB (1713023 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ab344e3c84533fcae757b7e9524cd91782fb54b556b1c646fbed525c778fb21`  
		Last Modified: Tue, 24 Nov 2026 04:43:33 GMT  
		Size: 445.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d77cf3771082d1698a6a0aa8f172e14392bf368e370e1e9b1f15217cdee4702f`  
		Last Modified: Tue, 08 Dec 2026 20:24:44 GMT  
		Size: 1.2 MB (1247970 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48a57de6235e4aee33320abdea9316518c7682bdd78a01d475d7b81486baf25f`  
		Last Modified: Tue, 08 Dec 2026 20:24:44 GMT  
		Size: 10.7 MB (10659966 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4da4c5ac3f27d62096787b42be09d72777d9ecd53f3a78b207317b42689fe132`  
		Last Modified: Tue, 08 Dec 2026 20:24:47 GMT  
		Size: 128.0 MB (128014286 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:530734955606488dcf0af6264c6aaff160a4e43b96be41689a9641a297718b87`  
		Last Modified: Tue, 08 Dec 2026 20:24:44 GMT  
		Size: 542.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:latest` - unknown; unknown

```console
$ docker pull ghost@sha256:1c0db8b9449e2b3f8f48dbd0c75c4b0fd50ada6f4eb48eadc87792cda4a3e724
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4335255 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eaa604b7a3159ce8b325d8e903691d7e2f2d635e81b6c22ea4cb3f5f1bdbf788`

```dockerfile
```

-	Layers:
	-	`sha256:f0046295c2b9502f13c0861ab65866ac08418a61e04af129198e06ffe541a0a4`  
		Last Modified: Tue, 08 Dec 2026 20:24:44 GMT  
		Size: 4.3 MB (4300567 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8110ccaff80d07422475a4f2f8e23bcc3758da9f11c98bb6d12b80a44271d8f4`  
		Last Modified: Tue, 08 Dec 2026 20:24:44 GMT  
		Size: 34.7 KB (34688 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:latest` - linux; arm variant v7

```console
$ docker pull ghost@sha256:bcb81d805b15d1478b832488df0b9504af8546f73f65a07112a672da4b9ce0d2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **217.7 MB (217719626 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1781dd4b9a101c3ed3647d16ec265f975f489c94b582d6b2d8b2724b91e0c1e1`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 05:18:58 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Tue, 24 Nov 2026 05:19:20 GMT
ENV NODE_VERSION=22.23.5
# Tue, 24 Nov 2026 05:19:20 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       armhf) ARCH='armv7l' OPENSSL_ARCH='linux-armv4';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Tue, 24 Nov 2026 05:19:20 GMT
ENV YARN_VERSION=1.22.22
# Tue, 24 Nov 2026 05:19:34 GMT
RUN set -ex   && savedAptMark="$(apt-mark showmanual)"   && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr --no-install-recommends   && rm -rf /var/lib/apt/lists/*   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apt-mark auto '.*' > /dev/null   && { [ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; }   && find /usr/local -type f -executable -exec ldd '{}' ';'     | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'     | sort -u     | xargs -r dpkg-query --search     | cut -d: -f1     | sort -u     | xargs -r apt-mark manual   && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false   && yarn --version   && rm -rf /tmp/* # buildkit
# Tue, 24 Nov 2026 05:19:34 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 24 Nov 2026 05:19:34 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 24 Nov 2026 05:19:34 GMT
CMD ["node"]
# Tue, 08 Dec 2026 20:23:21 GMT
ENV GOSU_VERSION=1.19
# Tue, 08 Dec 2026 20:23:21 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 20:23:21 GMT
ENV NODE_ENV=production
# Tue, 08 Dec 2026 20:23:21 GMT
ENV GHOST_CLI_VERSION=1.35.0
# Tue, 08 Dec 2026 20:23:21 GMT
ENV GHOST_CLI_SHA=afc4ce08a018be8bbf8592c86af1cafc94a40cee
# Tue, 08 Dec 2026 20:23:21 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Tue, 08 Dec 2026 20:23:40 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Tue, 08 Dec 2026 20:23:40 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Tue, 08 Dec 2026 20:23:40 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Tue, 08 Dec 2026 20:23:40 GMT
ENV GHOST_VERSION=6.82.0
# Tue, 08 Dec 2026 20:24:23 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends g++ make python3; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Tue, 08 Dec 2026 20:24:23 GMT
WORKDIR /var/lib/ghost
# Tue, 08 Dec 2026 20:24:23 GMT
VOLUME [/var/lib/ghost/content]
# Tue, 08 Dec 2026 20:24:23 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 20:24:23 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 20:24:23 GMT
EXPOSE map[2368/tcp:{}]
# Tue, 08 Dec 2026 20:24:23 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:dbe4636f037e07987ed4c9269c75a4aa8678e0b031a1905bc2239bdd57cdf136`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 24.0 MB (23961330 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:33c45e435b05eb96cb4f3b76e6c9cf972efd06801e430db19557c988e6187cad`  
		Last Modified: Tue, 24 Nov 2026 05:19:47 GMT  
		Size: 3.3 KB (3307 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2694c8756acc2c87bbe88a85b7841c94803903314706ebdbb2b6da44ddad8853`  
		Last Modified: Tue, 24 Nov 2026 05:19:49 GMT  
		Size: 44.6 MB (44598478 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:95d11a0a8ed4de877349467f3599b98584772f5eb7ae856f38850d1d8852a9dd`  
		Last Modified: Tue, 24 Nov 2026 05:19:47 GMT  
		Size: 1.7 MB (1713188 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ab0fd6d432b8ead439ea7f99f89bbbfbf8e4e6c9f15eeb44f1f9270e6b99fac`  
		Last Modified: Tue, 24 Nov 2026 05:19:48 GMT  
		Size: 446.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7807291b59917b10d35c5b5af7e5aac881d5205a9f5e7ae967d467f2d6fce286`  
		Last Modified: Tue, 08 Dec 2026 20:25:03 GMT  
		Size: 1.2 MB (1214831 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:92c760d820e2fd3ad686065e46e557542a3e47e794facc60f83bfd7c00a9ad91`  
		Last Modified: Tue, 08 Dec 2026 20:25:04 GMT  
		Size: 17.6 MB (17592668 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4c9da0f433d26233b69d601bfac61628f5d74d2c3fa8e3206b1dce62c42ef924`  
		Last Modified: Tue, 08 Dec 2026 20:25:06 GMT  
		Size: 128.6 MB (128634805 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f9e8dad9e23f05ddb4f0753dcc9975496d21e493f2c1861976cb828bde4e837e`  
		Last Modified: Tue, 08 Dec 2026 20:25:03 GMT  
		Size: 541.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:latest` - unknown; unknown

```console
$ docker pull ghost@sha256:aa2345d0f83f0a14832aaea9e708bb00468d3a42741493967ac37e2c989f6fba
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.4 MB (4371725 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7587725bfb9d1e58982205248277140acd1b2face6e1ee7bcf504a010acb83ab`

```dockerfile
```

-	Layers:
	-	`sha256:72da2b51d4cd8b7aa3a8236904333a0e2f8fa149c4a0a701fdef96d7520a4bfe`  
		Last Modified: Tue, 08 Dec 2026 20:25:03 GMT  
		Size: 4.3 MB (4336899 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e64e6c64512d8afdea86a8201b7db75d74b3cb7bc9157058577987a7ffc58f9c`  
		Last Modified: Tue, 08 Dec 2026 20:25:03 GMT  
		Size: 34.8 KB (34826 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:latest` - linux; arm64 variant v8

```console
$ docker pull ghost@sha256:f9605f8efaa7c04111df29e8894e9c8fa8f02b0743af7cf0008639d83bc9e47f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **220.1 MB (220055819 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9b9f3d65f4d39d39d9a326611e99701476f0faf02b2e4fa21954fa5454d4379d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","current\/index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:46:55 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Tue, 24 Nov 2026 04:47:15 GMT
ENV NODE_VERSION=22.23.5
# Tue, 24 Nov 2026 04:47:15 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       armhf) ARCH='armv7l' OPENSSL_ARCH='linux-armv4';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Tue, 24 Nov 2026 04:47:15 GMT
ENV YARN_VERSION=1.22.22
# Tue, 24 Nov 2026 04:47:28 GMT
RUN set -ex   && savedAptMark="$(apt-mark showmanual)"   && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr --no-install-recommends   && rm -rf /var/lib/apt/lists/*   && export GNUPGHOME="$(mktemp -d)"   && for key in     6A010C5166006599AA17F08146C2130DFD2497F5   ; do     { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||     { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;   done   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz"   && curl -fsSLO --compressed "https://yarnpkg.com/downloads/$YARN_VERSION/yarn-v$YARN_VERSION.tar.gz.asc"   && gpg --batch --verify yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && gpgconf --kill all   && rm -rf "$GNUPGHOME"   && mkdir -p /opt   && tar -xzf yarn-v$YARN_VERSION.tar.gz -C /opt/   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarn /usr/local/bin/yarn   && ln -s /opt/yarn-v$YARN_VERSION/bin/yarnpkg /usr/local/bin/yarnpkg   && rm yarn-v$YARN_VERSION.tar.gz.asc yarn-v$YARN_VERSION.tar.gz   && apt-mark auto '.*' > /dev/null   && { [ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; }   && find /usr/local -type f -executable -exec ldd '{}' ';'     | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'     | sort -u     | xargs -r dpkg-query --search     | cut -d: -f1     | sort -u     | xargs -r apt-mark manual   && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false   && yarn --version   && rm -rf /tmp/* # buildkit
# Tue, 24 Nov 2026 04:47:28 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 24 Nov 2026 04:47:28 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 24 Nov 2026 04:47:28 GMT
CMD ["node"]
# Tue, 08 Dec 2026 20:23:21 GMT
ENV GOSU_VERSION=1.19
# Tue, 08 Dec 2026 20:23:21 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 20:23:21 GMT
ENV NODE_ENV=production
# Tue, 08 Dec 2026 20:23:21 GMT
ENV GHOST_CLI_VERSION=1.35.0
# Tue, 08 Dec 2026 20:23:21 GMT
ENV GHOST_CLI_SHA=afc4ce08a018be8bbf8592c86af1cafc94a40cee
# Tue, 08 Dec 2026 20:23:21 GMT
ENV GHOST_CLI_INSTALL=/usr/local/lib/ghost-cli
# Tue, 08 Dec 2026 20:23:35 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates git; 		if [ "$(node -p 'process.arch')" = 'arm' ]; then 		npm install -g 'pnpm@11.29.0'; 	else 		corepack enable; 	fi; 		export pnpm_config_pm_on_fail=ignore; 		export XDG_CACHE_HOME=/tmp/xdg-cache XDG_DATA_HOME=/tmp/xdg-data; 		mkdir -p "$GHOST_CLI_INSTALL"; 	cd "$GHOST_CLI_INSTALL"; 	git init --quiet .; 	git remote add origin https://github.com/TryGhost/Ghost-CLI.git; 	git fetch --quiet --depth 1 origin "$GHOST_CLI_SHA"; 	git checkout --quiet FETCH_HEAD; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_CLI_VERSION" ]; 		pnpm install --prod --frozen-lockfile; 		ln -s "$GHOST_CLI_INSTALL/bin/ghost" /usr/local/bin/ghost; 		rm -rf .git test .github; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		rm -rf /tmp/xdg-cache /tmp/xdg-data; 	npm cache clean --force; 		ghost --version # buildkit
# Tue, 08 Dec 2026 20:23:35 GMT
ENV GHOST_INSTALL=/var/lib/ghost
# Tue, 08 Dec 2026 20:23:35 GMT
ENV GHOST_CONTENT=/var/lib/ghost/content
# Tue, 08 Dec 2026 20:23:35 GMT
ENV GHOST_VERSION=6.82.0
# Tue, 08 Dec 2026 20:24:04 GMT
RUN set -eux; 	mkdir -p "$GHOST_INSTALL"; 	chown node:node "$GHOST_INSTALL"; 		export pnpm_config_pm_on_fail=ignore; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends g++ make python3; 		gosu node ghost install "$GHOST_VERSION" --db mysql --dbhost mysql --no-prompt --no-stack --no-setup --dir "$GHOST_INSTALL"; 		cd "$GHOST_INSTALL"; 	gosu node ghost config --no-prompt --ip '::' --port 2368 --url 'http://localhost:2368'; 	gosu node ghost config paths.contentPath "$GHOST_CONTENT"; 	gosu node node -e 'const fs = require("fs"); const f = "config.production.json"; const c = JSON.parse(fs.readFileSync(f)); c.createInDevelopmentTables = false; fs.writeFileSync(f, JSON.stringify(c, null, 2) + "\n");'; 		gosu node ln -s config.production.json "$GHOST_INSTALL/config.development.json"; 	readlink -f "$GHOST_INSTALL/config.development.json"; 		mv "$GHOST_CONTENT" "$GHOST_INSTALL/content.orig"; 	mkdir -p "$GHOST_CONTENT"; 	chown node:node "$GHOST_CONTENT"; 	chmod 1777 "$GHOST_CONTENT"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		gosu node pnpm store prune; 	gosu node npm cache clean --force; 	npm cache clean --force; 	rm -rf /home/node/.cache/node/corepack /home/node/.cache/node-gyp /home/node/.cache/pnpm; 		cd current; 	gosu node node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Tue, 08 Dec 2026 20:24:05 GMT
WORKDIR /var/lib/ghost
# Tue, 08 Dec 2026 20:24:05 GMT
VOLUME [/var/lib/ghost/content]
# Tue, 08 Dec 2026 20:24:05 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 20:24:05 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 20:24:05 GMT
EXPOSE map[2368/tcp:{}]
# Tue, 08 Dec 2026 20:24:05 GMT
CMD ["node" "current/index.js"]
```

-	Layers:
	-	`sha256:7f1aa0b5c351d0542b2066749ed47608e5873bcdd1fd14f4df6f0a05cac02f8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:09 GMT  
		Size: 28.1 MB (28144305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ffa9850d80ac251f798759e70d13f5b23247104cdbc29529ac33da67803dc709`  
		Last Modified: Tue, 24 Nov 2026 04:47:43 GMT  
		Size: 3.3 KB (3303 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8bb20b278fc7393990169b04560e84cec5828651fc1a4a2d22be8db47adac174`  
		Last Modified: Tue, 24 Nov 2026 04:47:45 GMT  
		Size: 50.0 MB (50044390 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:554452bf9594dae031b6e20e06e2df5ca7da3a17616a5ffb88c74d50d7acffa8`  
		Last Modified: Tue, 24 Nov 2026 04:47:44 GMT  
		Size: 1.7 MB (1713007 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9fe1c356e323ea430bdf1f8946cf3a3bb4ce90445f22aefeb16b63f931d0f007`  
		Last Modified: Tue, 24 Nov 2026 04:47:44 GMT  
		Size: 446.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:76e0a76a74c2f5f08ab71dcd75c70f6c745da06f407671dea9413824e62b4869`  
		Last Modified: Tue, 08 Dec 2026 20:24:46 GMT  
		Size: 1.2 MB (1201957 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eb14063b8a4518241f03743b12a081e15d43239729086f241114c99e43071a11`  
		Last Modified: Tue, 08 Dec 2026 20:24:47 GMT  
		Size: 10.7 MB (10661459 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2ca3930163adfe9bf2503c2a39bf32d1a5acea599287b4b334ecc46ae9564b1d`  
		Last Modified: Tue, 08 Dec 2026 20:24:49 GMT  
		Size: 128.3 MB (128286380 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ee9aa77f3548aed05eeab455a44a2e176e23c0e572f91e4ec009693a61d693c`  
		Last Modified: Tue, 08 Dec 2026 20:24:46 GMT  
		Size: 540.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:latest` - unknown; unknown

```console
$ docker pull ghost@sha256:e4cfc6bf91e2c7592dae780221e7cf2cccbeacbf320c0dc134358dd812c85561
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4335766 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3845f257dcaf4dd108c814b3802dab554677d9f03e0c5cdf5640cbed6c148b42`

```dockerfile
```

-	Layers:
	-	`sha256:6116af5170a2071e79d8aa461f71f31629a99a04d4a327161ad60127c10ede7a`  
		Last Modified: Tue, 08 Dec 2026 20:24:46 GMT  
		Size: 4.3 MB (4300896 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4667fb7da3f24da856187feaec928e665c4a09621d73184613a64de11f09cab3`  
		Last Modified: Tue, 08 Dec 2026 20:24:46 GMT  
		Size: 34.9 KB (34870 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:next`

```console
$ docker pull ghost@sha256:335d35172f34f222261b5bef2d01aea7751554d119039c50abfd263e916b639c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ghost:next` - linux; amd64

```console
$ docker pull ghost@sha256:700e0038070b43c9f00c3102c2ded3586b63efce7857110211cf59436cf6abc7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **148.7 MB (148703219 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c8cc445df0af16fdee794c4d59c6c090c1da589357ca9c660ffd7c76e384ae1a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Tue, 01 Dec 2026 00:19:38 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Tue, 01 Dec 2026 00:20:00 GMT
ENV NODE_VERSION=26.14.0
# Tue, 01 Dec 2026 00:20:00 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       s390x) ARCH='s390x' OPENSSL_ARCH='linux*-s390x';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Tue, 01 Dec 2026 00:20:00 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 01 Dec 2026 00:20:00 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 01 Dec 2026 00:20:00 GMT
CMD ["node"]
# Tue, 08 Dec 2026 20:24:47 GMT
ENV GOSU_VERSION=1.19
# Tue, 08 Dec 2026 20:24:47 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-mark manual ca-certificates > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 20:24:47 GMT
RUN set -eux; 	deluser node; 	rm -rf /home/node; 	groupadd --gid 1000 ghost; 	useradd --uid 1000 --gid 1000 --home-dir /home/ghost --no-create-home --shell /bin/bash ghost # buildkit
# Tue, 08 Dec 2026 20:24:47 GMT
ENV GHOST_INSTALL=/home/ghost
# Tue, 08 Dec 2026 20:24:47 GMT
ENV GHOST_CONTENT=/home/ghost/content
# Tue, 08 Dec 2026 20:24:47 GMT
ENV GHOST_VERSION=6.82.0
# Tue, 08 Dec 2026 20:24:47 GMT
ENV GHOST_SOURCE=https://github.com/TryGhost/Ghost/archive/refs/tags/v6.82.0.tar.gz
# Tue, 08 Dec 2026 20:24:47 GMT
ENV GHOST_SOURCE_SHA256=d48fe2608cfcb4d31c4e883e6cae460d586e8d718c559bee067c2657f245b70c
# Tue, 08 Dec 2026 20:24:47 GMT
ENV GHOST_THEME_SOURCE_VERSION=1.7.7
# Tue, 08 Dec 2026 20:24:47 GMT
ENV GHOST_THEME_SOURCE=https://github.com/TryGhost/Source/archive/refs/tags/v1.7.7.tar.gz
# Tue, 08 Dec 2026 20:24:47 GMT
ENV GHOST_THEME_SOURCE_SHA256=cac7a6b0406a73bf62333d53a4955eed88f7ec9713abffd62a974435bd815056
# Tue, 08 Dec 2026 20:25:48 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates wget; 		preBuild="$(find /root /tmp -mindepth 1 | sort)"; 	buildTmp="$(mktemp -d)"; 	mkdir "$buildTmp/home" "$buildTmp/tmp"; 	export HOME="$buildTmp/home" TMPDIR="$buildTmp/tmp" XDG_CACHE_HOME="$buildTmp/cache" XDG_DATA_HOME="$buildTmp/data" npm_config_cache="$buildTmp/npm"; 		npm install --global --prefix "$buildTmp/corepack" corepack@0.37.0; 	export PATH="$buildTmp/corepack/bin:$PATH"; 	corepack enable --install-directory "$buildTmp/corepack/bin"; 		src=/usr/src/ghost; 	mkdir -p "$src"; 	cd "$src"; 	wget -O ghost.tar.gz "$GHOST_SOURCE"; 	echo "$GHOST_SOURCE_SHA256  ghost.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file ghost.tar.gz --strip-components=1; 	rm ghost.tar.gz; 	[ "$(node -p 'require("./ghost/package.json").version')" = "$GHOST_VERSION" ]; 		themeDir='ghost/content/themes/source'; 	mkdir -p "$themeDir"; 	wget -O source.tar.gz "$GHOST_THEME_SOURCE"; 	echo "$GHOST_THEME_SOURCE_SHA256  source.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file source.tar.gz --strip-components=1 --directory "$themeDir"; 	rm source.tar.gz; 	[ "$(node -p 'require(process.argv[1]).version' "./$themeDir/package.json")" = "$GHOST_THEME_SOURCE_VERSION" ]; 		export pnpm_config_enable_global_virtual_store=false CI=true NX_NO_CLOUD=true NX_DAEMON=false NX_TUI=false HUSKY=0; 		pnpm install --frozen-lockfile --no-runtime; 		pnpm --filter-prod 'ghost^...' --recursive run build; 	pnpm --filter ghost run build:tsc; 	pnpm --filter ghost run build:assets; 	GHOST_BUILD_VERSION="$GHOST_VERSION" pnpm nx run @tryghost/admin:build; 	[ -f ghost/core/built/admin/index.html ]; 	[ -d ghost/core/built/embed-renderer ]; 		pnpm --filter ghost --config.inject-workspace-packages=true deploy --prod "$GHOST_INSTALL"; 		cd /; 	rm -rf "$src" "$buildTmp"; 		cd "$GHOST_INSTALL"; 	node scripts/prune.mts "$GHOST_INSTALL" --profile=image; 		ln -s config.production.json config.development.json; 		mv content content.orig; 	mkdir content; 	[ -f content.orig/themes/source/package.json ]; 		chown -R ghost:ghost "$GHOST_INSTALL"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		unset HOME TMPDIR; 	newTmp="$(find /tmp -mindepth 1 -maxdepth 1 | grep -vxF "$preBuild" || :)"; 	[ -z "$newTmp" ] || rm -rf $newTmp; 	leftovers="$(find /root /tmp -mindepth 1 | grep -vxF "$preBuild" || :)"; 	if [ -n "$leftovers" ]; then echo >&2 "error: the build left files behind:"; echo >&2 "$leftovers"; exit 1; fi; 		node --version; 	gosu ghost node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Tue, 08 Dec 2026 20:25:48 GMT
ENV NODE_ENV=production
# Tue, 08 Dec 2026 20:25:48 GMT
COPY --chown=ghost:ghost config.production.json /home/ghost/ # buildkit
# Tue, 08 Dec 2026 20:25:49 GMT
RUN set -eux; 	chmod 1777 "$GHOST_CONTENT"; 	cd "$GHOST_INSTALL"; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_VERSION" ]; 	node -e 'JSON.parse(require("fs").readFileSync("config.production.json"))'; 	[ "$(readlink -f config.development.json)" = "$GHOST_INSTALL/config.production.json" ] # buildkit
# Tue, 08 Dec 2026 20:25:49 GMT
WORKDIR /home/ghost
# Tue, 08 Dec 2026 20:25:49 GMT
VOLUME [/home/ghost/content]
# Tue, 08 Dec 2026 20:25:49 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 20:25:49 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 20:25:49 GMT
EXPOSE map[2368/tcp:{}]
# Tue, 08 Dec 2026 20:25:49 GMT
CMD ["node" "index.js"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2cb86a4eb5284ec72da809ad977e4d13686f0966363c99464bf9139cc327d11b`  
		Last Modified: Tue, 01 Dec 2026 00:20:15 GMT  
		Size: 3.3 KB (3305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79c0f528fa703486624b632f3e0029a5cc32ac4af417a77eda368d42b9284577`  
		Last Modified: Tue, 01 Dec 2026 00:20:17 GMT  
		Size: 56.9 MB (56918157 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a09c8d128be6c84ebc2b6c36ff70b00dea548a447cf039f9b777a805444dd2a1`  
		Last Modified: Tue, 01 Dec 2026 00:20:15 GMT  
		Size: 447.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9a71eb21e97c1c5929c3063f3fd54c24bcbb0d34d349ae42cd904ee8aa216847`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 5.1 MB (5051845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fcd9c641bea7e1381cf5fdeda74d98f0961661bd94a71e1dba8805e19b2b8b1e`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 1.2 KB (1242 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ff539f1d52a16fe54cd7630f81a7e17d4351f201ad1c36f242213ef63d98cc9`  
		Last Modified: Tue, 08 Dec 2026 20:26:11 GMT  
		Size: 56.9 MB (56883654 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a255b44bc1d9242950fda9b4d1e770324614fe75b0480d6beb0d7cfb86ece09`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 379.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:810382727b913c8b1cb1503bc69d17042cdbb830adf0589807d7328507e45cdd`  
		Last Modified: Tue, 08 Dec 2026 20:26:10 GMT  
		Size: 147.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:17aa05fbec53c9baa2e91f80d274d7dd0377f2e0c5b3e08621194080cd5e8ae4`  
		Last Modified: Tue, 08 Dec 2026 20:26:11 GMT  
		Size: 1.8 KB (1829 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:next` - unknown; unknown

```console
$ docker pull ghost@sha256:c3a2020bc125723dda325c316cde983ca02a7069d4c563535395b1ca8c0646db
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3664128 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7d4e1567ee12aef6718eb894c2bea837cd83e86c72af0428259bd07713f332df`

```dockerfile
```

-	Layers:
	-	`sha256:06099b9ba7131e17f5836ebd7b5733a042f43fa1fbfee5078f9f68c75055fe3d`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 3.6 MB (3620127 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:89dc135f7cf2f94265051279604b8667f7b880f3ce7d73433564d847e693d45e`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 44.0 KB (44001 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:next` - linux; arm64 variant v8

```console
$ docker pull ghost@sha256:a32796e774f0cb6d4cc3a65c7fa79241f289f36cbf7dfaf1a40de6d2a72f449b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **149.2 MB (149155015 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8e5eba44cadcf1d51c2f8c06cc670b62950554559d2bf74dd183778997ef016a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Tue, 01 Dec 2026 00:19:19 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Tue, 01 Dec 2026 00:19:43 GMT
ENV NODE_VERSION=26.14.0
# Tue, 01 Dec 2026 00:19:43 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       s390x) ARCH='s390x' OPENSSL_ARCH='linux*-s390x';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Tue, 01 Dec 2026 00:19:43 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 01 Dec 2026 00:19:43 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 01 Dec 2026 00:19:43 GMT
CMD ["node"]
# Tue, 08 Dec 2026 20:26:36 GMT
ENV GOSU_VERSION=1.19
# Tue, 08 Dec 2026 20:26:36 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-mark manual ca-certificates > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 20:26:37 GMT
RUN set -eux; 	deluser node; 	rm -rf /home/node; 	groupadd --gid 1000 ghost; 	useradd --uid 1000 --gid 1000 --home-dir /home/ghost --no-create-home --shell /bin/bash ghost # buildkit
# Tue, 08 Dec 2026 20:26:37 GMT
ENV GHOST_INSTALL=/home/ghost
# Tue, 08 Dec 2026 20:26:37 GMT
ENV GHOST_CONTENT=/home/ghost/content
# Tue, 08 Dec 2026 20:26:37 GMT
ENV GHOST_VERSION=6.82.0
# Tue, 08 Dec 2026 20:26:37 GMT
ENV GHOST_SOURCE=https://github.com/TryGhost/Ghost/archive/refs/tags/v6.82.0.tar.gz
# Tue, 08 Dec 2026 20:26:37 GMT
ENV GHOST_SOURCE_SHA256=d48fe2608cfcb4d31c4e883e6cae460d586e8d718c559bee067c2657f245b70c
# Tue, 08 Dec 2026 20:26:37 GMT
ENV GHOST_THEME_SOURCE_VERSION=1.7.7
# Tue, 08 Dec 2026 20:26:37 GMT
ENV GHOST_THEME_SOURCE=https://github.com/TryGhost/Source/archive/refs/tags/v1.7.7.tar.gz
# Tue, 08 Dec 2026 20:26:37 GMT
ENV GHOST_THEME_SOURCE_SHA256=cac7a6b0406a73bf62333d53a4955eed88f7ec9713abffd62a974435bd815056
# Tue, 08 Dec 2026 20:27:40 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates wget; 		preBuild="$(find /root /tmp -mindepth 1 | sort)"; 	buildTmp="$(mktemp -d)"; 	mkdir "$buildTmp/home" "$buildTmp/tmp"; 	export HOME="$buildTmp/home" TMPDIR="$buildTmp/tmp" XDG_CACHE_HOME="$buildTmp/cache" XDG_DATA_HOME="$buildTmp/data" npm_config_cache="$buildTmp/npm"; 		npm install --global --prefix "$buildTmp/corepack" corepack@0.37.0; 	export PATH="$buildTmp/corepack/bin:$PATH"; 	corepack enable --install-directory "$buildTmp/corepack/bin"; 		src=/usr/src/ghost; 	mkdir -p "$src"; 	cd "$src"; 	wget -O ghost.tar.gz "$GHOST_SOURCE"; 	echo "$GHOST_SOURCE_SHA256  ghost.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file ghost.tar.gz --strip-components=1; 	rm ghost.tar.gz; 	[ "$(node -p 'require("./ghost/package.json").version')" = "$GHOST_VERSION" ]; 		themeDir='ghost/content/themes/source'; 	mkdir -p "$themeDir"; 	wget -O source.tar.gz "$GHOST_THEME_SOURCE"; 	echo "$GHOST_THEME_SOURCE_SHA256  source.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file source.tar.gz --strip-components=1 --directory "$themeDir"; 	rm source.tar.gz; 	[ "$(node -p 'require(process.argv[1]).version' "./$themeDir/package.json")" = "$GHOST_THEME_SOURCE_VERSION" ]; 		export pnpm_config_enable_global_virtual_store=false CI=true NX_NO_CLOUD=true NX_DAEMON=false NX_TUI=false HUSKY=0; 		pnpm install --frozen-lockfile --no-runtime; 		pnpm --filter-prod 'ghost^...' --recursive run build; 	pnpm --filter ghost run build:tsc; 	pnpm --filter ghost run build:assets; 	GHOST_BUILD_VERSION="$GHOST_VERSION" pnpm nx run @tryghost/admin:build; 	[ -f ghost/core/built/admin/index.html ]; 	[ -d ghost/core/built/embed-renderer ]; 		pnpm --filter ghost --config.inject-workspace-packages=true deploy --prod "$GHOST_INSTALL"; 		cd /; 	rm -rf "$src" "$buildTmp"; 		cd "$GHOST_INSTALL"; 	node scripts/prune.mts "$GHOST_INSTALL" --profile=image; 		ln -s config.production.json config.development.json; 		mv content content.orig; 	mkdir content; 	[ -f content.orig/themes/source/package.json ]; 		chown -R ghost:ghost "$GHOST_INSTALL"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		unset HOME TMPDIR; 	newTmp="$(find /tmp -mindepth 1 -maxdepth 1 | grep -vxF "$preBuild" || :)"; 	[ -z "$newTmp" ] || rm -rf $newTmp; 	leftovers="$(find /root /tmp -mindepth 1 | grep -vxF "$preBuild" || :)"; 	if [ -n "$leftovers" ]; then echo >&2 "error: the build left files behind:"; echo >&2 "$leftovers"; exit 1; fi; 		node --version; 	gosu ghost node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Tue, 08 Dec 2026 20:27:40 GMT
ENV NODE_ENV=production
# Tue, 08 Dec 2026 20:27:40 GMT
COPY --chown=ghost:ghost config.production.json /home/ghost/ # buildkit
# Tue, 08 Dec 2026 20:27:40 GMT
RUN set -eux; 	chmod 1777 "$GHOST_CONTENT"; 	cd "$GHOST_INSTALL"; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_VERSION" ]; 	node -e 'JSON.parse(require("fs").readFileSync("config.production.json"))'; 	[ "$(readlink -f config.development.json)" = "$GHOST_INSTALL/config.production.json" ] # buildkit
# Tue, 08 Dec 2026 20:27:40 GMT
WORKDIR /home/ghost
# Tue, 08 Dec 2026 20:27:40 GMT
VOLUME [/home/ghost/content]
# Tue, 08 Dec 2026 20:27:40 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 20:27:40 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 20:27:40 GMT
EXPOSE map[2368/tcp:{}]
# Tue, 08 Dec 2026 20:27:40 GMT
CMD ["node" "index.js"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:05f189f030f5abacf831d8639b56e84bbdcf20fb84bae5ed0445659f03c7f90e`  
		Last Modified: Tue, 01 Dec 2026 00:20:00 GMT  
		Size: 3.3 KB (3308 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79acb826898ffaeb4849920518c87d9b727c4483db40d3751741fb815d8e6d36`  
		Last Modified: Tue, 01 Dec 2026 00:20:02 GMT  
		Size: 56.5 MB (56451698 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4ab6a07618aa405e652bfd11b9ac70f2977fdec60132c4e1124f1a774399ae33`  
		Last Modified: Tue, 01 Dec 2026 00:20:00 GMT  
		Size: 448.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3ab5e033191ec3b025ae6e87d38c40891c9f484414540225f773a3b42dc6626f`  
		Last Modified: Tue, 08 Dec 2026 20:28:03 GMT  
		Size: 5.3 MB (5347213 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:854cde0e57db4944fbfd3757d49548d132ef015c2cc24eff48bcbdedd9c3f0a8`  
		Last Modified: Tue, 08 Dec 2026 20:28:03 GMT  
		Size: 1.3 KB (1253 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8ac8123a5891a9fe6ca3c962efeeaa5a5ca9a2aa3c6bfcfa991423a6959689d`  
		Last Modified: Tue, 08 Dec 2026 20:28:05 GMT  
		Size: 57.2 MB (57150675 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:412ab927d9387c62919528573ad836aa590a4fc0b99b8577b5ac9dde77d3a176`  
		Last Modified: Tue, 08 Dec 2026 20:28:03 GMT  
		Size: 378.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9c236ceae8b1b3b45fb599a7b80397e1797bdf4908db65c063abe5ed29579ee`  
		Last Modified: Tue, 08 Dec 2026 20:28:04 GMT  
		Size: 146.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1b12a141a6615880ffcfbd246822450b1e6e58cfde93cf29962b3a25f0d59cb1`  
		Last Modified: Tue, 08 Dec 2026 20:28:04 GMT  
		Size: 1.8 KB (1830 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:next` - unknown; unknown

```console
$ docker pull ghost@sha256:8644705ffdf51223b19e8db540864fc6a101b0f1c0dee24dccba15ff0d7a7257
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3664652 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c0117c07432c05ae0216f7a903215a66b2604e179a2f3998037f330654de6efb`

```dockerfile
```

-	Layers:
	-	`sha256:b4913fcf81a54b27d181cd30df7f473da939a53ee2b83f3051303a2d406ea10d`  
		Last Modified: Tue, 08 Dec 2026 20:28:03 GMT  
		Size: 3.6 MB (3620456 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9b9ff70b230e67fbc850d0f59e28ac415af6c71a78ad5dd675113aa7ef60adec`  
		Last Modified: Tue, 08 Dec 2026 20:28:03 GMT  
		Size: 44.2 KB (44196 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:next-alpine`

```console
$ docker pull ghost@sha256:7d97dc6a97a23327cf49b0fb778f64f766ad3a576d6da89859a8689b009c89b5
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ghost:next-alpine` - linux; amd64

```console
$ docker pull ghost@sha256:db86725ac2c821e2f47abecb6f1238e3bec46217b1aaefc27956cac5cb42bf7e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **120.7 MB (120668398 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a4a4d6ecc46ba5e8c987e091de50349d88eb393e35fdbddc077bce3cab4f32a7`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","index.js"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Tue, 01 Dec 2026 00:18:52 GMT
ENV NODE_VERSION=26.14.0
# Tue, 01 Dec 2026 00:18:52 GMT
RUN addgroup -g 1000 node     && adduser -u 1000 -G node -s /bin/sh -D node     && apk add --no-cache         libatomic         libstdc++     && apk add --no-cache --virtual .build-deps         gnupg         curl     && ARCH= OPENSSL_ARCH='linux*' && alpineArch="$(apk --print-arch)"       && case "${alpineArch##*-}" in         x86_64) ARCH='x64' OPENSSL_ARCH=linux-x86_64;;         aarch64) OPENSSL_ARCH=linux-aarch64;;         *) echo "unsupported architecture"; exit 1 ;;       esac     && export GNUPGHOME="$(mktemp -d)"     && set -ex     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do         { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||         { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done   && if [ "$ARCH" = "x64" ]; then     curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && ln -s /usr/local/bin/node /usr/local/bin/nodejs;   else     echo "Building from source"     && apk add --no-cache --virtual .build-deps-full         binutils-gold         g++         gcc         libgcc         linux-headers         make         python3         py-setuptools         rust         cargo     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xf "node-v$NODE_VERSION.tar.xz"     && cd "node-v$NODE_VERSION"     && ./configure     && make -j$(getconf _NPROCESSORS_ONLN) V=     && make install     && apk del .build-deps-full     && cd ..     && rm -Rf "node-v$NODE_VERSION"     && rm "node-v$NODE_VERSION.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt;   fi   && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;   && apk del .build-deps   && node --version   && npm --version   && rm -rf /tmp/* # buildkit
# Tue, 01 Dec 2026 00:18:52 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 01 Dec 2026 00:18:52 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 01 Dec 2026 00:18:52 GMT
CMD ["node"]
# Tue, 08 Dec 2026 20:24:57 GMT
ENV GOSU_VERSION=1.19
# Tue, 08 Dec 2026 20:24:57 GMT
RUN set -eux; 	apk add --no-cache --virtual .gosu-deps ca-certificates dpkg gnupg; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 20:24:57 GMT
RUN set -eux; 	deluser node; 	rm -rf /home/node; 	addgroup -g 1000 ghost; 	adduser -u 1000 -G ghost -h /home/ghost -s /bin/sh -H -D ghost # buildkit
# Tue, 08 Dec 2026 20:24:57 GMT
ENV GHOST_INSTALL=/home/ghost
# Tue, 08 Dec 2026 20:24:57 GMT
ENV GHOST_CONTENT=/home/ghost/content
# Tue, 08 Dec 2026 20:24:57 GMT
ENV GHOST_VERSION=6.82.0
# Tue, 08 Dec 2026 20:24:57 GMT
ENV GHOST_SOURCE=https://github.com/TryGhost/Ghost/archive/refs/tags/v6.82.0.tar.gz
# Tue, 08 Dec 2026 20:24:57 GMT
ENV GHOST_SOURCE_SHA256=d48fe2608cfcb4d31c4e883e6cae460d586e8d718c559bee067c2657f245b70c
# Tue, 08 Dec 2026 20:24:57 GMT
ENV GHOST_THEME_SOURCE_VERSION=1.7.7
# Tue, 08 Dec 2026 20:24:57 GMT
ENV GHOST_THEME_SOURCE=https://github.com/TryGhost/Source/archive/refs/tags/v1.7.7.tar.gz
# Tue, 08 Dec 2026 20:24:57 GMT
ENV GHOST_THEME_SOURCE_SHA256=cac7a6b0406a73bf62333d53a4955eed88f7ec9713abffd62a974435bd815056
# Tue, 08 Dec 2026 20:25:51 GMT
RUN set -eux; 	preBuild="$(find /root /tmp -mindepth 1 | sort)"; 	buildTmp="$(mktemp -d)"; 	mkdir "$buildTmp/home" "$buildTmp/tmp"; 	export HOME="$buildTmp/home" TMPDIR="$buildTmp/tmp" XDG_CACHE_HOME="$buildTmp/cache" XDG_DATA_HOME="$buildTmp/data" npm_config_cache="$buildTmp/npm"; 		npm install --global --prefix "$buildTmp/corepack" corepack@0.37.0; 	export PATH="$buildTmp/corepack/bin:$PATH"; 	corepack enable --install-directory "$buildTmp/corepack/bin"; 		src=/usr/src/ghost; 	mkdir -p "$src"; 	cd "$src"; 	wget -O ghost.tar.gz "$GHOST_SOURCE"; 	echo "$GHOST_SOURCE_SHA256  ghost.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file ghost.tar.gz --strip-components=1; 	rm ghost.tar.gz; 	[ "$(node -p 'require("./ghost/package.json").version')" = "$GHOST_VERSION" ]; 		themeDir='ghost/content/themes/source'; 	mkdir -p "$themeDir"; 	wget -O source.tar.gz "$GHOST_THEME_SOURCE"; 	echo "$GHOST_THEME_SOURCE_SHA256  source.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file source.tar.gz --strip-components=1 --directory "$themeDir"; 	rm source.tar.gz; 	[ "$(node -p 'require(process.argv[1]).version' "./$themeDir/package.json")" = "$GHOST_THEME_SOURCE_VERSION" ]; 		export pnpm_config_enable_global_virtual_store=false CI=true NX_NO_CLOUD=true NX_DAEMON=false NX_TUI=false HUSKY=0; 		pnpm install --frozen-lockfile --no-runtime; 		pnpm --filter-prod 'ghost^...' --recursive run build; 	pnpm --filter ghost run build:tsc; 	pnpm --filter ghost run build:assets; 	GHOST_BUILD_VERSION="$GHOST_VERSION" pnpm nx run @tryghost/admin:build; 	[ -f ghost/core/built/admin/index.html ]; 	[ -d ghost/core/built/embed-renderer ]; 		pnpm --filter ghost --config.inject-workspace-packages=true deploy --prod "$GHOST_INSTALL"; 		cd /; 	rm -rf "$src" "$buildTmp"; 		cd "$GHOST_INSTALL"; 	node scripts/prune.mts "$GHOST_INSTALL" --profile=image; 		ln -s config.production.json config.development.json; 		mv content content.orig; 	mkdir content; 	[ -f content.orig/themes/source/package.json ]; 		chown -R ghost:ghost "$GHOST_INSTALL"; 		unset HOME TMPDIR; 	newTmp="$(find /tmp -mindepth 1 -maxdepth 1 | grep -vxF "$preBuild" || :)"; 	[ -z "$newTmp" ] || rm -rf $newTmp; 	leftovers="$(find /root /tmp -mindepth 1 | grep -vxF "$preBuild" || :)"; 	if [ -n "$leftovers" ]; then echo >&2 "error: the build left files behind:"; echo >&2 "$leftovers"; exit 1; fi; 		node --version; 	gosu ghost node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Tue, 08 Dec 2026 20:25:51 GMT
ENV NODE_ENV=production
# Tue, 08 Dec 2026 20:25:51 GMT
COPY --chown=ghost:ghost config.production.json /home/ghost/ # buildkit
# Tue, 08 Dec 2026 20:25:51 GMT
RUN set -eux; 	chmod 1777 "$GHOST_CONTENT"; 	cd "$GHOST_INSTALL"; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_VERSION" ]; 	node -e 'JSON.parse(require("fs").readFileSync("config.production.json"))'; 	[ "$(readlink -f config.development.json)" = "$GHOST_INSTALL/config.production.json" ] # buildkit
# Tue, 08 Dec 2026 20:25:52 GMT
WORKDIR /home/ghost
# Tue, 08 Dec 2026 20:25:52 GMT
VOLUME [/home/ghost/content]
# Tue, 08 Dec 2026 20:25:52 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 20:25:52 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 20:25:52 GMT
EXPOSE map[2368/tcp:{}]
# Tue, 08 Dec 2026 20:25:52 GMT
CMD ["node" "index.js"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ae9428408b03347bfe6137c1f1cbad3e22a19f17db154b2aefff7d1e29407d47`  
		Last Modified: Tue, 01 Dec 2026 00:19:07 GMT  
		Size: 59.1 MB (59142696 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a40554055df01ee5ac7e87cb43526cdb0d8542d23668a0b32f1ee1a889779a9c`  
		Last Modified: Tue, 01 Dec 2026 00:19:05 GMT  
		Size: 443.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ae7a614b24d43b48a5a8508e16d3a2c1e8a84029e17bc61e840ffd79611c160`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 901.0 KB (901003 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:263645e07b63d9eed1f8eabec6bbd4a900b7dc37c5d736d51391d20380d8883d`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 934.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8b692e9013a66b1ef63e72e4a28b88602a1ca7c57a5fbf23b31b38cc8be1c2d5`  
		Last Modified: Tue, 08 Dec 2026 20:26:10 GMT  
		Size: 56.8 MB (56767270 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8844f4b10750f9b1d1003f61b221e0a766aef26446bb57c195ef087932056cc6`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 377.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:db1af3eb145e631a84e9c5aef630c44f65ad39690a8497898f1462e7faf76e87`  
		Last Modified: Tue, 08 Dec 2026 20:26:10 GMT  
		Size: 144.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:10fbf0eb0e06c31d1c702bd3d2f40731e34532109520fcd9e25f2b4d4ce13325`  
		Last Modified: Tue, 08 Dec 2026 20:26:10 GMT  
		Size: 1.8 KB (1826 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:next-alpine` - unknown; unknown

```console
$ docker pull ghost@sha256:c35d70c81f34c89349b3900c9438af8a4d20b158c4eb81110ea73211fc8316d9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.6 MB (1637573 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8c2fc4b7ebe7fcabe312a0a5313babcd401084bc7bbac1aa7c080c3070dbd847`

```dockerfile
```

-	Layers:
	-	`sha256:d3e6236d617532ea0b178f36f9c0acb545e5bd57167611942c9adb9414c8ffa3`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 1.6 MB (1597419 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c3c24069efc78f96fc0f0c4b2f0c17cb27e2dccb41df0b4294bb5524a84978d9`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 40.2 KB (40154 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:next-alpine` - linux; arm64 variant v8

```console
$ docker pull ghost@sha256:940234305e2b241d3b2e4f8c45525a480661818d5c39fb25ad15a47ea8aec26c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **126.1 MB (126087140 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e35cee72700a5ade1f3c54eedf757cc0cec4472d1be559c3e46db69bb312d6b3`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","index.js"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Tue, 01 Dec 2026 01:08:09 GMT
ENV NODE_VERSION=26.14.0
# Tue, 01 Dec 2026 01:08:09 GMT
RUN addgroup -g 1000 node     && adduser -u 1000 -G node -s /bin/sh -D node     && apk add --no-cache         libatomic         libstdc++     && apk add --no-cache --virtual .build-deps         gnupg         curl     && ARCH= OPENSSL_ARCH='linux*' && alpineArch="$(apk --print-arch)"       && case "${alpineArch##*-}" in         x86_64) ARCH='x64' OPENSSL_ARCH=linux-x86_64;;         aarch64) OPENSSL_ARCH=linux-aarch64;;         *) echo "unsupported architecture"; exit 1 ;;       esac     && export GNUPGHOME="$(mktemp -d)"     && set -ex     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do         { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||         { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done   && if [ "$ARCH" = "x64" ]; then     curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && ln -s /usr/local/bin/node /usr/local/bin/nodejs;   else     echo "Building from source"     && apk add --no-cache --virtual .build-deps-full         binutils-gold         g++         gcc         libgcc         linux-headers         make         python3         py-setuptools         rust         cargo     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xf "node-v$NODE_VERSION.tar.xz"     && cd "node-v$NODE_VERSION"     && ./configure     && make -j$(getconf _NPROCESSORS_ONLN) V=     && make install     && apk del .build-deps-full     && cd ..     && rm -Rf "node-v$NODE_VERSION"     && rm "node-v$NODE_VERSION.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt;   fi   && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;   && apk del .build-deps   && node --version   && npm --version   && rm -rf /tmp/* # buildkit
# Tue, 01 Dec 2026 01:08:09 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 01 Dec 2026 01:08:09 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 01 Dec 2026 01:08:09 GMT
CMD ["node"]
# Tue, 08 Dec 2026 20:26:25 GMT
ENV GOSU_VERSION=1.19
# Tue, 08 Dec 2026 20:26:25 GMT
RUN set -eux; 	apk add --no-cache --virtual .gosu-deps ca-certificates dpkg gnupg; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 20:26:25 GMT
RUN set -eux; 	deluser node; 	rm -rf /home/node; 	addgroup -g 1000 ghost; 	adduser -u 1000 -G ghost -h /home/ghost -s /bin/sh -H -D ghost # buildkit
# Tue, 08 Dec 2026 20:26:25 GMT
ENV GHOST_INSTALL=/home/ghost
# Tue, 08 Dec 2026 20:26:25 GMT
ENV GHOST_CONTENT=/home/ghost/content
# Tue, 08 Dec 2026 20:26:25 GMT
ENV GHOST_VERSION=6.82.0
# Tue, 08 Dec 2026 20:26:25 GMT
ENV GHOST_SOURCE=https://github.com/TryGhost/Ghost/archive/refs/tags/v6.82.0.tar.gz
# Tue, 08 Dec 2026 20:26:25 GMT
ENV GHOST_SOURCE_SHA256=d48fe2608cfcb4d31c4e883e6cae460d586e8d718c559bee067c2657f245b70c
# Tue, 08 Dec 2026 20:26:25 GMT
ENV GHOST_THEME_SOURCE_VERSION=1.7.7
# Tue, 08 Dec 2026 20:26:25 GMT
ENV GHOST_THEME_SOURCE=https://github.com/TryGhost/Source/archive/refs/tags/v1.7.7.tar.gz
# Tue, 08 Dec 2026 20:26:25 GMT
ENV GHOST_THEME_SOURCE_SHA256=cac7a6b0406a73bf62333d53a4955eed88f7ec9713abffd62a974435bd815056
# Tue, 08 Dec 2026 20:27:28 GMT
RUN set -eux; 	preBuild="$(find /root /tmp -mindepth 1 | sort)"; 	buildTmp="$(mktemp -d)"; 	mkdir "$buildTmp/home" "$buildTmp/tmp"; 	export HOME="$buildTmp/home" TMPDIR="$buildTmp/tmp" XDG_CACHE_HOME="$buildTmp/cache" XDG_DATA_HOME="$buildTmp/data" npm_config_cache="$buildTmp/npm"; 		npm install --global --prefix "$buildTmp/corepack" corepack@0.37.0; 	export PATH="$buildTmp/corepack/bin:$PATH"; 	corepack enable --install-directory "$buildTmp/corepack/bin"; 		src=/usr/src/ghost; 	mkdir -p "$src"; 	cd "$src"; 	wget -O ghost.tar.gz "$GHOST_SOURCE"; 	echo "$GHOST_SOURCE_SHA256  ghost.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file ghost.tar.gz --strip-components=1; 	rm ghost.tar.gz; 	[ "$(node -p 'require("./ghost/package.json").version')" = "$GHOST_VERSION" ]; 		themeDir='ghost/content/themes/source'; 	mkdir -p "$themeDir"; 	wget -O source.tar.gz "$GHOST_THEME_SOURCE"; 	echo "$GHOST_THEME_SOURCE_SHA256  source.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file source.tar.gz --strip-components=1 --directory "$themeDir"; 	rm source.tar.gz; 	[ "$(node -p 'require(process.argv[1]).version' "./$themeDir/package.json")" = "$GHOST_THEME_SOURCE_VERSION" ]; 		export pnpm_config_enable_global_virtual_store=false CI=true NX_NO_CLOUD=true NX_DAEMON=false NX_TUI=false HUSKY=0; 		pnpm install --frozen-lockfile --no-runtime; 		pnpm --filter-prod 'ghost^...' --recursive run build; 	pnpm --filter ghost run build:tsc; 	pnpm --filter ghost run build:assets; 	GHOST_BUILD_VERSION="$GHOST_VERSION" pnpm nx run @tryghost/admin:build; 	[ -f ghost/core/built/admin/index.html ]; 	[ -d ghost/core/built/embed-renderer ]; 		pnpm --filter ghost --config.inject-workspace-packages=true deploy --prod "$GHOST_INSTALL"; 		cd /; 	rm -rf "$src" "$buildTmp"; 		cd "$GHOST_INSTALL"; 	node scripts/prune.mts "$GHOST_INSTALL" --profile=image; 		ln -s config.production.json config.development.json; 		mv content content.orig; 	mkdir content; 	[ -f content.orig/themes/source/package.json ]; 		chown -R ghost:ghost "$GHOST_INSTALL"; 		unset HOME TMPDIR; 	newTmp="$(find /tmp -mindepth 1 -maxdepth 1 | grep -vxF "$preBuild" || :)"; 	[ -z "$newTmp" ] || rm -rf $newTmp; 	leftovers="$(find /root /tmp -mindepth 1 | grep -vxF "$preBuild" || :)"; 	if [ -n "$leftovers" ]; then echo >&2 "error: the build left files behind:"; echo >&2 "$leftovers"; exit 1; fi; 		node --version; 	gosu ghost node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Tue, 08 Dec 2026 20:27:28 GMT
ENV NODE_ENV=production
# Tue, 08 Dec 2026 20:27:28 GMT
COPY --chown=ghost:ghost config.production.json /home/ghost/ # buildkit
# Tue, 08 Dec 2026 20:27:28 GMT
RUN set -eux; 	chmod 1777 "$GHOST_CONTENT"; 	cd "$GHOST_INSTALL"; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_VERSION" ]; 	node -e 'JSON.parse(require("fs").readFileSync("config.production.json"))'; 	[ "$(readlink -f config.development.json)" = "$GHOST_INSTALL/config.production.json" ] # buildkit
# Tue, 08 Dec 2026 20:27:28 GMT
WORKDIR /home/ghost
# Tue, 08 Dec 2026 20:27:28 GMT
VOLUME [/home/ghost/content]
# Tue, 08 Dec 2026 20:27:28 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 20:27:28 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 20:27:28 GMT
EXPOSE map[2368/tcp:{}]
# Tue, 08 Dec 2026 20:27:28 GMT
CMD ["node" "index.js"]
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:82f41a0d30d4fb2c37d376918dc7f5f1479968e0c4cbb1d83d24fdf37c5c0ec5`  
		Last Modified: Tue, 01 Dec 2026 01:08:27 GMT  
		Size: 63.8 MB (63796373 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed01061633b9e28173e24148976c7e694294b97a3b52888e280fa273ed9706b9`  
		Last Modified: Tue, 01 Dec 2026 01:08:25 GMT  
		Size: 444.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9a8eeadee66af4728ddba5c49b8dd08ed31e404111d4cfc926cc766dc1755d0`  
		Last Modified: Tue, 08 Dec 2026 20:27:49 GMT  
		Size: 853.8 KB (853756 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b0c8cc2fe4ef7325eb659edc1ffb369faaf9694b8d4a14ddca2b69af6afa21c9`  
		Last Modified: Tue, 08 Dec 2026 20:27:49 GMT  
		Size: 935.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3b6f36ddb3a20f4120157e05b3625e521b6973ec9c02761cf3d9925248463222`  
		Last Modified: Tue, 08 Dec 2026 20:27:51 GMT  
		Size: 57.2 MB (57242650 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3431d4e921931a05de60e8def8e2bacbbca12c5ea0ef8cf7355c76331ffef640`  
		Last Modified: Tue, 08 Dec 2026 20:27:49 GMT  
		Size: 378.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd34ed1cce3550b729576bac50565a39eee6d8f41e4e23865a336e6d734d6c36`  
		Last Modified: Tue, 08 Dec 2026 20:27:50 GMT  
		Size: 147.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2510c840bcfe4de7d4298996b57bb64bb0812bd85d34168455bd2950b05ef484`  
		Last Modified: Tue, 08 Dec 2026 20:27:51 GMT  
		Size: 1.8 KB (1830 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:next-alpine` - unknown; unknown

```console
$ docker pull ghost@sha256:3b7754b37fbd9ddae844a5ea40f1d55f4a218fb6d644aa608ae944c8a18d2ea6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.6 MB (1637254 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b7e45d802138df8b439bfcd257b1cb20068365e8857685dea867726dc11895fa`

```dockerfile
```

-	Layers:
	-	`sha256:3c08ace28bee208635e2fbf8bf04d8e25c2ae822014ad89a3a4caadc7903ef35`  
		Last Modified: Tue, 08 Dec 2026 20:27:50 GMT  
		Size: 1.6 MB (1596903 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9fe56ad304011aca2eb50715fb7810ba5e06149ae250f412cf776829dccdec39`  
		Last Modified: Tue, 08 Dec 2026 20:27:49 GMT  
		Size: 40.4 KB (40351 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:next-alpine3.24`

```console
$ docker pull ghost@sha256:7d97dc6a97a23327cf49b0fb778f64f766ad3a576d6da89859a8689b009c89b5
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ghost:next-alpine3.24` - linux; amd64

```console
$ docker pull ghost@sha256:db86725ac2c821e2f47abecb6f1238e3bec46217b1aaefc27956cac5cb42bf7e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **120.7 MB (120668398 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a4a4d6ecc46ba5e8c987e091de50349d88eb393e35fdbddc077bce3cab4f32a7`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","index.js"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Tue, 01 Dec 2026 00:18:52 GMT
ENV NODE_VERSION=26.14.0
# Tue, 01 Dec 2026 00:18:52 GMT
RUN addgroup -g 1000 node     && adduser -u 1000 -G node -s /bin/sh -D node     && apk add --no-cache         libatomic         libstdc++     && apk add --no-cache --virtual .build-deps         gnupg         curl     && ARCH= OPENSSL_ARCH='linux*' && alpineArch="$(apk --print-arch)"       && case "${alpineArch##*-}" in         x86_64) ARCH='x64' OPENSSL_ARCH=linux-x86_64;;         aarch64) OPENSSL_ARCH=linux-aarch64;;         *) echo "unsupported architecture"; exit 1 ;;       esac     && export GNUPGHOME="$(mktemp -d)"     && set -ex     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do         { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||         { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done   && if [ "$ARCH" = "x64" ]; then     curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && ln -s /usr/local/bin/node /usr/local/bin/nodejs;   else     echo "Building from source"     && apk add --no-cache --virtual .build-deps-full         binutils-gold         g++         gcc         libgcc         linux-headers         make         python3         py-setuptools         rust         cargo     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xf "node-v$NODE_VERSION.tar.xz"     && cd "node-v$NODE_VERSION"     && ./configure     && make -j$(getconf _NPROCESSORS_ONLN) V=     && make install     && apk del .build-deps-full     && cd ..     && rm -Rf "node-v$NODE_VERSION"     && rm "node-v$NODE_VERSION.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt;   fi   && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;   && apk del .build-deps   && node --version   && npm --version   && rm -rf /tmp/* # buildkit
# Tue, 01 Dec 2026 00:18:52 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 01 Dec 2026 00:18:52 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 01 Dec 2026 00:18:52 GMT
CMD ["node"]
# Tue, 08 Dec 2026 20:24:57 GMT
ENV GOSU_VERSION=1.19
# Tue, 08 Dec 2026 20:24:57 GMT
RUN set -eux; 	apk add --no-cache --virtual .gosu-deps ca-certificates dpkg gnupg; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 20:24:57 GMT
RUN set -eux; 	deluser node; 	rm -rf /home/node; 	addgroup -g 1000 ghost; 	adduser -u 1000 -G ghost -h /home/ghost -s /bin/sh -H -D ghost # buildkit
# Tue, 08 Dec 2026 20:24:57 GMT
ENV GHOST_INSTALL=/home/ghost
# Tue, 08 Dec 2026 20:24:57 GMT
ENV GHOST_CONTENT=/home/ghost/content
# Tue, 08 Dec 2026 20:24:57 GMT
ENV GHOST_VERSION=6.82.0
# Tue, 08 Dec 2026 20:24:57 GMT
ENV GHOST_SOURCE=https://github.com/TryGhost/Ghost/archive/refs/tags/v6.82.0.tar.gz
# Tue, 08 Dec 2026 20:24:57 GMT
ENV GHOST_SOURCE_SHA256=d48fe2608cfcb4d31c4e883e6cae460d586e8d718c559bee067c2657f245b70c
# Tue, 08 Dec 2026 20:24:57 GMT
ENV GHOST_THEME_SOURCE_VERSION=1.7.7
# Tue, 08 Dec 2026 20:24:57 GMT
ENV GHOST_THEME_SOURCE=https://github.com/TryGhost/Source/archive/refs/tags/v1.7.7.tar.gz
# Tue, 08 Dec 2026 20:24:57 GMT
ENV GHOST_THEME_SOURCE_SHA256=cac7a6b0406a73bf62333d53a4955eed88f7ec9713abffd62a974435bd815056
# Tue, 08 Dec 2026 20:25:51 GMT
RUN set -eux; 	preBuild="$(find /root /tmp -mindepth 1 | sort)"; 	buildTmp="$(mktemp -d)"; 	mkdir "$buildTmp/home" "$buildTmp/tmp"; 	export HOME="$buildTmp/home" TMPDIR="$buildTmp/tmp" XDG_CACHE_HOME="$buildTmp/cache" XDG_DATA_HOME="$buildTmp/data" npm_config_cache="$buildTmp/npm"; 		npm install --global --prefix "$buildTmp/corepack" corepack@0.37.0; 	export PATH="$buildTmp/corepack/bin:$PATH"; 	corepack enable --install-directory "$buildTmp/corepack/bin"; 		src=/usr/src/ghost; 	mkdir -p "$src"; 	cd "$src"; 	wget -O ghost.tar.gz "$GHOST_SOURCE"; 	echo "$GHOST_SOURCE_SHA256  ghost.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file ghost.tar.gz --strip-components=1; 	rm ghost.tar.gz; 	[ "$(node -p 'require("./ghost/package.json").version')" = "$GHOST_VERSION" ]; 		themeDir='ghost/content/themes/source'; 	mkdir -p "$themeDir"; 	wget -O source.tar.gz "$GHOST_THEME_SOURCE"; 	echo "$GHOST_THEME_SOURCE_SHA256  source.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file source.tar.gz --strip-components=1 --directory "$themeDir"; 	rm source.tar.gz; 	[ "$(node -p 'require(process.argv[1]).version' "./$themeDir/package.json")" = "$GHOST_THEME_SOURCE_VERSION" ]; 		export pnpm_config_enable_global_virtual_store=false CI=true NX_NO_CLOUD=true NX_DAEMON=false NX_TUI=false HUSKY=0; 		pnpm install --frozen-lockfile --no-runtime; 		pnpm --filter-prod 'ghost^...' --recursive run build; 	pnpm --filter ghost run build:tsc; 	pnpm --filter ghost run build:assets; 	GHOST_BUILD_VERSION="$GHOST_VERSION" pnpm nx run @tryghost/admin:build; 	[ -f ghost/core/built/admin/index.html ]; 	[ -d ghost/core/built/embed-renderer ]; 		pnpm --filter ghost --config.inject-workspace-packages=true deploy --prod "$GHOST_INSTALL"; 		cd /; 	rm -rf "$src" "$buildTmp"; 		cd "$GHOST_INSTALL"; 	node scripts/prune.mts "$GHOST_INSTALL" --profile=image; 		ln -s config.production.json config.development.json; 		mv content content.orig; 	mkdir content; 	[ -f content.orig/themes/source/package.json ]; 		chown -R ghost:ghost "$GHOST_INSTALL"; 		unset HOME TMPDIR; 	newTmp="$(find /tmp -mindepth 1 -maxdepth 1 | grep -vxF "$preBuild" || :)"; 	[ -z "$newTmp" ] || rm -rf $newTmp; 	leftovers="$(find /root /tmp -mindepth 1 | grep -vxF "$preBuild" || :)"; 	if [ -n "$leftovers" ]; then echo >&2 "error: the build left files behind:"; echo >&2 "$leftovers"; exit 1; fi; 		node --version; 	gosu ghost node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Tue, 08 Dec 2026 20:25:51 GMT
ENV NODE_ENV=production
# Tue, 08 Dec 2026 20:25:51 GMT
COPY --chown=ghost:ghost config.production.json /home/ghost/ # buildkit
# Tue, 08 Dec 2026 20:25:51 GMT
RUN set -eux; 	chmod 1777 "$GHOST_CONTENT"; 	cd "$GHOST_INSTALL"; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_VERSION" ]; 	node -e 'JSON.parse(require("fs").readFileSync("config.production.json"))'; 	[ "$(readlink -f config.development.json)" = "$GHOST_INSTALL/config.production.json" ] # buildkit
# Tue, 08 Dec 2026 20:25:52 GMT
WORKDIR /home/ghost
# Tue, 08 Dec 2026 20:25:52 GMT
VOLUME [/home/ghost/content]
# Tue, 08 Dec 2026 20:25:52 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 20:25:52 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 20:25:52 GMT
EXPOSE map[2368/tcp:{}]
# Tue, 08 Dec 2026 20:25:52 GMT
CMD ["node" "index.js"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ae9428408b03347bfe6137c1f1cbad3e22a19f17db154b2aefff7d1e29407d47`  
		Last Modified: Tue, 01 Dec 2026 00:19:07 GMT  
		Size: 59.1 MB (59142696 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a40554055df01ee5ac7e87cb43526cdb0d8542d23668a0b32f1ee1a889779a9c`  
		Last Modified: Tue, 01 Dec 2026 00:19:05 GMT  
		Size: 443.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ae7a614b24d43b48a5a8508e16d3a2c1e8a84029e17bc61e840ffd79611c160`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 901.0 KB (901003 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:263645e07b63d9eed1f8eabec6bbd4a900b7dc37c5d736d51391d20380d8883d`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 934.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8b692e9013a66b1ef63e72e4a28b88602a1ca7c57a5fbf23b31b38cc8be1c2d5`  
		Last Modified: Tue, 08 Dec 2026 20:26:10 GMT  
		Size: 56.8 MB (56767270 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8844f4b10750f9b1d1003f61b221e0a766aef26446bb57c195ef087932056cc6`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 377.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:db1af3eb145e631a84e9c5aef630c44f65ad39690a8497898f1462e7faf76e87`  
		Last Modified: Tue, 08 Dec 2026 20:26:10 GMT  
		Size: 144.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:10fbf0eb0e06c31d1c702bd3d2f40731e34532109520fcd9e25f2b4d4ce13325`  
		Last Modified: Tue, 08 Dec 2026 20:26:10 GMT  
		Size: 1.8 KB (1826 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:next-alpine3.24` - unknown; unknown

```console
$ docker pull ghost@sha256:c35d70c81f34c89349b3900c9438af8a4d20b158c4eb81110ea73211fc8316d9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.6 MB (1637573 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8c2fc4b7ebe7fcabe312a0a5313babcd401084bc7bbac1aa7c080c3070dbd847`

```dockerfile
```

-	Layers:
	-	`sha256:d3e6236d617532ea0b178f36f9c0acb545e5bd57167611942c9adb9414c8ffa3`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 1.6 MB (1597419 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c3c24069efc78f96fc0f0c4b2f0c17cb27e2dccb41df0b4294bb5524a84978d9`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 40.2 KB (40154 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:next-alpine3.24` - linux; arm64 variant v8

```console
$ docker pull ghost@sha256:940234305e2b241d3b2e4f8c45525a480661818d5c39fb25ad15a47ea8aec26c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **126.1 MB (126087140 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e35cee72700a5ade1f3c54eedf757cc0cec4472d1be559c3e46db69bb312d6b3`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","index.js"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Tue, 01 Dec 2026 01:08:09 GMT
ENV NODE_VERSION=26.14.0
# Tue, 01 Dec 2026 01:08:09 GMT
RUN addgroup -g 1000 node     && adduser -u 1000 -G node -s /bin/sh -D node     && apk add --no-cache         libatomic         libstdc++     && apk add --no-cache --virtual .build-deps         gnupg         curl     && ARCH= OPENSSL_ARCH='linux*' && alpineArch="$(apk --print-arch)"       && case "${alpineArch##*-}" in         x86_64) ARCH='x64' OPENSSL_ARCH=linux-x86_64;;         aarch64) OPENSSL_ARCH=linux-aarch64;;         *) echo "unsupported architecture"; exit 1 ;;       esac     && export GNUPGHOME="$(mktemp -d)"     && set -ex     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do         { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||         { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done   && if [ "$ARCH" = "x64" ]; then     curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH-musl.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && ln -s /usr/local/bin/node /usr/local/bin/nodejs;   else     echo "Building from source"     && apk add --no-cache --virtual .build-deps-full         binutils-gold         g++         gcc         libgcc         linux-headers         make         python3         py-setuptools         rust         cargo     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xf "node-v$NODE_VERSION.tar.xz"     && cd "node-v$NODE_VERSION"     && ./configure     && make -j$(getconf _NPROCESSORS_ONLN) V=     && make install     && apk del .build-deps-full     && cd ..     && rm -Rf "node-v$NODE_VERSION"     && rm "node-v$NODE_VERSION.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt;   fi   && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;   && apk del .build-deps   && node --version   && npm --version   && rm -rf /tmp/* # buildkit
# Tue, 01 Dec 2026 01:08:09 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 01 Dec 2026 01:08:09 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 01 Dec 2026 01:08:09 GMT
CMD ["node"]
# Tue, 08 Dec 2026 20:26:25 GMT
ENV GOSU_VERSION=1.19
# Tue, 08 Dec 2026 20:26:25 GMT
RUN set -eux; 	apk add --no-cache --virtual .gosu-deps ca-certificates dpkg gnupg; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 20:26:25 GMT
RUN set -eux; 	deluser node; 	rm -rf /home/node; 	addgroup -g 1000 ghost; 	adduser -u 1000 -G ghost -h /home/ghost -s /bin/sh -H -D ghost # buildkit
# Tue, 08 Dec 2026 20:26:25 GMT
ENV GHOST_INSTALL=/home/ghost
# Tue, 08 Dec 2026 20:26:25 GMT
ENV GHOST_CONTENT=/home/ghost/content
# Tue, 08 Dec 2026 20:26:25 GMT
ENV GHOST_VERSION=6.82.0
# Tue, 08 Dec 2026 20:26:25 GMT
ENV GHOST_SOURCE=https://github.com/TryGhost/Ghost/archive/refs/tags/v6.82.0.tar.gz
# Tue, 08 Dec 2026 20:26:25 GMT
ENV GHOST_SOURCE_SHA256=d48fe2608cfcb4d31c4e883e6cae460d586e8d718c559bee067c2657f245b70c
# Tue, 08 Dec 2026 20:26:25 GMT
ENV GHOST_THEME_SOURCE_VERSION=1.7.7
# Tue, 08 Dec 2026 20:26:25 GMT
ENV GHOST_THEME_SOURCE=https://github.com/TryGhost/Source/archive/refs/tags/v1.7.7.tar.gz
# Tue, 08 Dec 2026 20:26:25 GMT
ENV GHOST_THEME_SOURCE_SHA256=cac7a6b0406a73bf62333d53a4955eed88f7ec9713abffd62a974435bd815056
# Tue, 08 Dec 2026 20:27:28 GMT
RUN set -eux; 	preBuild="$(find /root /tmp -mindepth 1 | sort)"; 	buildTmp="$(mktemp -d)"; 	mkdir "$buildTmp/home" "$buildTmp/tmp"; 	export HOME="$buildTmp/home" TMPDIR="$buildTmp/tmp" XDG_CACHE_HOME="$buildTmp/cache" XDG_DATA_HOME="$buildTmp/data" npm_config_cache="$buildTmp/npm"; 		npm install --global --prefix "$buildTmp/corepack" corepack@0.37.0; 	export PATH="$buildTmp/corepack/bin:$PATH"; 	corepack enable --install-directory "$buildTmp/corepack/bin"; 		src=/usr/src/ghost; 	mkdir -p "$src"; 	cd "$src"; 	wget -O ghost.tar.gz "$GHOST_SOURCE"; 	echo "$GHOST_SOURCE_SHA256  ghost.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file ghost.tar.gz --strip-components=1; 	rm ghost.tar.gz; 	[ "$(node -p 'require("./ghost/package.json").version')" = "$GHOST_VERSION" ]; 		themeDir='ghost/content/themes/source'; 	mkdir -p "$themeDir"; 	wget -O source.tar.gz "$GHOST_THEME_SOURCE"; 	echo "$GHOST_THEME_SOURCE_SHA256  source.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file source.tar.gz --strip-components=1 --directory "$themeDir"; 	rm source.tar.gz; 	[ "$(node -p 'require(process.argv[1]).version' "./$themeDir/package.json")" = "$GHOST_THEME_SOURCE_VERSION" ]; 		export pnpm_config_enable_global_virtual_store=false CI=true NX_NO_CLOUD=true NX_DAEMON=false NX_TUI=false HUSKY=0; 		pnpm install --frozen-lockfile --no-runtime; 		pnpm --filter-prod 'ghost^...' --recursive run build; 	pnpm --filter ghost run build:tsc; 	pnpm --filter ghost run build:assets; 	GHOST_BUILD_VERSION="$GHOST_VERSION" pnpm nx run @tryghost/admin:build; 	[ -f ghost/core/built/admin/index.html ]; 	[ -d ghost/core/built/embed-renderer ]; 		pnpm --filter ghost --config.inject-workspace-packages=true deploy --prod "$GHOST_INSTALL"; 		cd /; 	rm -rf "$src" "$buildTmp"; 		cd "$GHOST_INSTALL"; 	node scripts/prune.mts "$GHOST_INSTALL" --profile=image; 		ln -s config.production.json config.development.json; 		mv content content.orig; 	mkdir content; 	[ -f content.orig/themes/source/package.json ]; 		chown -R ghost:ghost "$GHOST_INSTALL"; 		unset HOME TMPDIR; 	newTmp="$(find /tmp -mindepth 1 -maxdepth 1 | grep -vxF "$preBuild" || :)"; 	[ -z "$newTmp" ] || rm -rf $newTmp; 	leftovers="$(find /root /tmp -mindepth 1 | grep -vxF "$preBuild" || :)"; 	if [ -n "$leftovers" ]; then echo >&2 "error: the build left files behind:"; echo >&2 "$leftovers"; exit 1; fi; 		node --version; 	gosu ghost node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Tue, 08 Dec 2026 20:27:28 GMT
ENV NODE_ENV=production
# Tue, 08 Dec 2026 20:27:28 GMT
COPY --chown=ghost:ghost config.production.json /home/ghost/ # buildkit
# Tue, 08 Dec 2026 20:27:28 GMT
RUN set -eux; 	chmod 1777 "$GHOST_CONTENT"; 	cd "$GHOST_INSTALL"; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_VERSION" ]; 	node -e 'JSON.parse(require("fs").readFileSync("config.production.json"))'; 	[ "$(readlink -f config.development.json)" = "$GHOST_INSTALL/config.production.json" ] # buildkit
# Tue, 08 Dec 2026 20:27:28 GMT
WORKDIR /home/ghost
# Tue, 08 Dec 2026 20:27:28 GMT
VOLUME [/home/ghost/content]
# Tue, 08 Dec 2026 20:27:28 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 20:27:28 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 20:27:28 GMT
EXPOSE map[2368/tcp:{}]
# Tue, 08 Dec 2026 20:27:28 GMT
CMD ["node" "index.js"]
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:82f41a0d30d4fb2c37d376918dc7f5f1479968e0c4cbb1d83d24fdf37c5c0ec5`  
		Last Modified: Tue, 01 Dec 2026 01:08:27 GMT  
		Size: 63.8 MB (63796373 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed01061633b9e28173e24148976c7e694294b97a3b52888e280fa273ed9706b9`  
		Last Modified: Tue, 01 Dec 2026 01:08:25 GMT  
		Size: 444.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9a8eeadee66af4728ddba5c49b8dd08ed31e404111d4cfc926cc766dc1755d0`  
		Last Modified: Tue, 08 Dec 2026 20:27:49 GMT  
		Size: 853.8 KB (853756 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b0c8cc2fe4ef7325eb659edc1ffb369faaf9694b8d4a14ddca2b69af6afa21c9`  
		Last Modified: Tue, 08 Dec 2026 20:27:49 GMT  
		Size: 935.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3b6f36ddb3a20f4120157e05b3625e521b6973ec9c02761cf3d9925248463222`  
		Last Modified: Tue, 08 Dec 2026 20:27:51 GMT  
		Size: 57.2 MB (57242650 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3431d4e921931a05de60e8def8e2bacbbca12c5ea0ef8cf7355c76331ffef640`  
		Last Modified: Tue, 08 Dec 2026 20:27:49 GMT  
		Size: 378.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd34ed1cce3550b729576bac50565a39eee6d8f41e4e23865a336e6d734d6c36`  
		Last Modified: Tue, 08 Dec 2026 20:27:50 GMT  
		Size: 147.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2510c840bcfe4de7d4298996b57bb64bb0812bd85d34168455bd2950b05ef484`  
		Last Modified: Tue, 08 Dec 2026 20:27:51 GMT  
		Size: 1.8 KB (1830 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:next-alpine3.24` - unknown; unknown

```console
$ docker pull ghost@sha256:3b7754b37fbd9ddae844a5ea40f1d55f4a218fb6d644aa608ae944c8a18d2ea6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.6 MB (1637254 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b7e45d802138df8b439bfcd257b1cb20068365e8857685dea867726dc11895fa`

```dockerfile
```

-	Layers:
	-	`sha256:3c08ace28bee208635e2fbf8bf04d8e25c2ae822014ad89a3a4caadc7903ef35`  
		Last Modified: Tue, 08 Dec 2026 20:27:50 GMT  
		Size: 1.6 MB (1596903 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9fe56ad304011aca2eb50715fb7810ba5e06149ae250f412cf776829dccdec39`  
		Last Modified: Tue, 08 Dec 2026 20:27:49 GMT  
		Size: 40.4 KB (40351 bytes)  
		MIME: application/vnd.in-toto+json

## `ghost:next-trixie`

```console
$ docker pull ghost@sha256:335d35172f34f222261b5bef2d01aea7751554d119039c50abfd263e916b639c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ghost:next-trixie` - linux; amd64

```console
$ docker pull ghost@sha256:700e0038070b43c9f00c3102c2ded3586b63efce7857110211cf59436cf6abc7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **148.7 MB (148703219 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c8cc445df0af16fdee794c4d59c6c090c1da589357ca9c660ffd7c76e384ae1a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Tue, 01 Dec 2026 00:19:38 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Tue, 01 Dec 2026 00:20:00 GMT
ENV NODE_VERSION=26.14.0
# Tue, 01 Dec 2026 00:20:00 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       s390x) ARCH='s390x' OPENSSL_ARCH='linux*-s390x';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Tue, 01 Dec 2026 00:20:00 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 01 Dec 2026 00:20:00 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 01 Dec 2026 00:20:00 GMT
CMD ["node"]
# Tue, 08 Dec 2026 20:24:47 GMT
ENV GOSU_VERSION=1.19
# Tue, 08 Dec 2026 20:24:47 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-mark manual ca-certificates > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 20:24:47 GMT
RUN set -eux; 	deluser node; 	rm -rf /home/node; 	groupadd --gid 1000 ghost; 	useradd --uid 1000 --gid 1000 --home-dir /home/ghost --no-create-home --shell /bin/bash ghost # buildkit
# Tue, 08 Dec 2026 20:24:47 GMT
ENV GHOST_INSTALL=/home/ghost
# Tue, 08 Dec 2026 20:24:47 GMT
ENV GHOST_CONTENT=/home/ghost/content
# Tue, 08 Dec 2026 20:24:47 GMT
ENV GHOST_VERSION=6.82.0
# Tue, 08 Dec 2026 20:24:47 GMT
ENV GHOST_SOURCE=https://github.com/TryGhost/Ghost/archive/refs/tags/v6.82.0.tar.gz
# Tue, 08 Dec 2026 20:24:47 GMT
ENV GHOST_SOURCE_SHA256=d48fe2608cfcb4d31c4e883e6cae460d586e8d718c559bee067c2657f245b70c
# Tue, 08 Dec 2026 20:24:47 GMT
ENV GHOST_THEME_SOURCE_VERSION=1.7.7
# Tue, 08 Dec 2026 20:24:47 GMT
ENV GHOST_THEME_SOURCE=https://github.com/TryGhost/Source/archive/refs/tags/v1.7.7.tar.gz
# Tue, 08 Dec 2026 20:24:47 GMT
ENV GHOST_THEME_SOURCE_SHA256=cac7a6b0406a73bf62333d53a4955eed88f7ec9713abffd62a974435bd815056
# Tue, 08 Dec 2026 20:25:48 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates wget; 		preBuild="$(find /root /tmp -mindepth 1 | sort)"; 	buildTmp="$(mktemp -d)"; 	mkdir "$buildTmp/home" "$buildTmp/tmp"; 	export HOME="$buildTmp/home" TMPDIR="$buildTmp/tmp" XDG_CACHE_HOME="$buildTmp/cache" XDG_DATA_HOME="$buildTmp/data" npm_config_cache="$buildTmp/npm"; 		npm install --global --prefix "$buildTmp/corepack" corepack@0.37.0; 	export PATH="$buildTmp/corepack/bin:$PATH"; 	corepack enable --install-directory "$buildTmp/corepack/bin"; 		src=/usr/src/ghost; 	mkdir -p "$src"; 	cd "$src"; 	wget -O ghost.tar.gz "$GHOST_SOURCE"; 	echo "$GHOST_SOURCE_SHA256  ghost.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file ghost.tar.gz --strip-components=1; 	rm ghost.tar.gz; 	[ "$(node -p 'require("./ghost/package.json").version')" = "$GHOST_VERSION" ]; 		themeDir='ghost/content/themes/source'; 	mkdir -p "$themeDir"; 	wget -O source.tar.gz "$GHOST_THEME_SOURCE"; 	echo "$GHOST_THEME_SOURCE_SHA256  source.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file source.tar.gz --strip-components=1 --directory "$themeDir"; 	rm source.tar.gz; 	[ "$(node -p 'require(process.argv[1]).version' "./$themeDir/package.json")" = "$GHOST_THEME_SOURCE_VERSION" ]; 		export pnpm_config_enable_global_virtual_store=false CI=true NX_NO_CLOUD=true NX_DAEMON=false NX_TUI=false HUSKY=0; 		pnpm install --frozen-lockfile --no-runtime; 		pnpm --filter-prod 'ghost^...' --recursive run build; 	pnpm --filter ghost run build:tsc; 	pnpm --filter ghost run build:assets; 	GHOST_BUILD_VERSION="$GHOST_VERSION" pnpm nx run @tryghost/admin:build; 	[ -f ghost/core/built/admin/index.html ]; 	[ -d ghost/core/built/embed-renderer ]; 		pnpm --filter ghost --config.inject-workspace-packages=true deploy --prod "$GHOST_INSTALL"; 		cd /; 	rm -rf "$src" "$buildTmp"; 		cd "$GHOST_INSTALL"; 	node scripts/prune.mts "$GHOST_INSTALL" --profile=image; 		ln -s config.production.json config.development.json; 		mv content content.orig; 	mkdir content; 	[ -f content.orig/themes/source/package.json ]; 		chown -R ghost:ghost "$GHOST_INSTALL"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		unset HOME TMPDIR; 	newTmp="$(find /tmp -mindepth 1 -maxdepth 1 | grep -vxF "$preBuild" || :)"; 	[ -z "$newTmp" ] || rm -rf $newTmp; 	leftovers="$(find /root /tmp -mindepth 1 | grep -vxF "$preBuild" || :)"; 	if [ -n "$leftovers" ]; then echo >&2 "error: the build left files behind:"; echo >&2 "$leftovers"; exit 1; fi; 		node --version; 	gosu ghost node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Tue, 08 Dec 2026 20:25:48 GMT
ENV NODE_ENV=production
# Tue, 08 Dec 2026 20:25:48 GMT
COPY --chown=ghost:ghost config.production.json /home/ghost/ # buildkit
# Tue, 08 Dec 2026 20:25:49 GMT
RUN set -eux; 	chmod 1777 "$GHOST_CONTENT"; 	cd "$GHOST_INSTALL"; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_VERSION" ]; 	node -e 'JSON.parse(require("fs").readFileSync("config.production.json"))'; 	[ "$(readlink -f config.development.json)" = "$GHOST_INSTALL/config.production.json" ] # buildkit
# Tue, 08 Dec 2026 20:25:49 GMT
WORKDIR /home/ghost
# Tue, 08 Dec 2026 20:25:49 GMT
VOLUME [/home/ghost/content]
# Tue, 08 Dec 2026 20:25:49 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 20:25:49 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 20:25:49 GMT
EXPOSE map[2368/tcp:{}]
# Tue, 08 Dec 2026 20:25:49 GMT
CMD ["node" "index.js"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2cb86a4eb5284ec72da809ad977e4d13686f0966363c99464bf9139cc327d11b`  
		Last Modified: Tue, 01 Dec 2026 00:20:15 GMT  
		Size: 3.3 KB (3305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79c0f528fa703486624b632f3e0029a5cc32ac4af417a77eda368d42b9284577`  
		Last Modified: Tue, 01 Dec 2026 00:20:17 GMT  
		Size: 56.9 MB (56918157 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a09c8d128be6c84ebc2b6c36ff70b00dea548a447cf039f9b777a805444dd2a1`  
		Last Modified: Tue, 01 Dec 2026 00:20:15 GMT  
		Size: 447.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9a71eb21e97c1c5929c3063f3fd54c24bcbb0d34d349ae42cd904ee8aa216847`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 5.1 MB (5051845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fcd9c641bea7e1381cf5fdeda74d98f0961661bd94a71e1dba8805e19b2b8b1e`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 1.2 KB (1242 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ff539f1d52a16fe54cd7630f81a7e17d4351f201ad1c36f242213ef63d98cc9`  
		Last Modified: Tue, 08 Dec 2026 20:26:11 GMT  
		Size: 56.9 MB (56883654 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a255b44bc1d9242950fda9b4d1e770324614fe75b0480d6beb0d7cfb86ece09`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 379.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:810382727b913c8b1cb1503bc69d17042cdbb830adf0589807d7328507e45cdd`  
		Last Modified: Tue, 08 Dec 2026 20:26:10 GMT  
		Size: 147.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:17aa05fbec53c9baa2e91f80d274d7dd0377f2e0c5b3e08621194080cd5e8ae4`  
		Last Modified: Tue, 08 Dec 2026 20:26:11 GMT  
		Size: 1.8 KB (1829 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:next-trixie` - unknown; unknown

```console
$ docker pull ghost@sha256:c3a2020bc125723dda325c316cde983ca02a7069d4c563535395b1ca8c0646db
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3664128 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7d4e1567ee12aef6718eb894c2bea837cd83e86c72af0428259bd07713f332df`

```dockerfile
```

-	Layers:
	-	`sha256:06099b9ba7131e17f5836ebd7b5733a042f43fa1fbfee5078f9f68c75055fe3d`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 3.6 MB (3620127 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:89dc135f7cf2f94265051279604b8667f7b880f3ce7d73433564d847e693d45e`  
		Last Modified: Tue, 08 Dec 2026 20:26:09 GMT  
		Size: 44.0 KB (44001 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:next-trixie` - linux; arm64 variant v8

```console
$ docker pull ghost@sha256:a32796e774f0cb6d4cc3a65c7fa79241f289f36cbf7dfaf1a40de6d2a72f449b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **149.2 MB (149155015 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8e5eba44cadcf1d51c2f8c06cc670b62950554559d2bf74dd183778997ef016a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Tue, 01 Dec 2026 00:19:19 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Tue, 01 Dec 2026 00:19:43 GMT
ENV NODE_VERSION=26.14.0
# Tue, 01 Dec 2026 00:19:43 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       s390x) ARCH='s390x' OPENSSL_ARCH='linux*-s390x';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       CC68F5A3106FF448322E48ED27F5E38D5B0A215F       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Tue, 01 Dec 2026 00:19:43 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 01 Dec 2026 00:19:43 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 01 Dec 2026 00:19:43 GMT
CMD ["node"]
# Tue, 08 Dec 2026 20:26:36 GMT
ENV GOSU_VERSION=1.19
# Tue, 08 Dec 2026 20:26:36 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-mark manual ca-certificates > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 20:26:37 GMT
RUN set -eux; 	deluser node; 	rm -rf /home/node; 	groupadd --gid 1000 ghost; 	useradd --uid 1000 --gid 1000 --home-dir /home/ghost --no-create-home --shell /bin/bash ghost # buildkit
# Tue, 08 Dec 2026 20:26:37 GMT
ENV GHOST_INSTALL=/home/ghost
# Tue, 08 Dec 2026 20:26:37 GMT
ENV GHOST_CONTENT=/home/ghost/content
# Tue, 08 Dec 2026 20:26:37 GMT
ENV GHOST_VERSION=6.82.0
# Tue, 08 Dec 2026 20:26:37 GMT
ENV GHOST_SOURCE=https://github.com/TryGhost/Ghost/archive/refs/tags/v6.82.0.tar.gz
# Tue, 08 Dec 2026 20:26:37 GMT
ENV GHOST_SOURCE_SHA256=d48fe2608cfcb4d31c4e883e6cae460d586e8d718c559bee067c2657f245b70c
# Tue, 08 Dec 2026 20:26:37 GMT
ENV GHOST_THEME_SOURCE_VERSION=1.7.7
# Tue, 08 Dec 2026 20:26:37 GMT
ENV GHOST_THEME_SOURCE=https://github.com/TryGhost/Source/archive/refs/tags/v1.7.7.tar.gz
# Tue, 08 Dec 2026 20:26:37 GMT
ENV GHOST_THEME_SOURCE_SHA256=cac7a6b0406a73bf62333d53a4955eed88f7ec9713abffd62a974435bd815056
# Tue, 08 Dec 2026 20:27:40 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates wget; 		preBuild="$(find /root /tmp -mindepth 1 | sort)"; 	buildTmp="$(mktemp -d)"; 	mkdir "$buildTmp/home" "$buildTmp/tmp"; 	export HOME="$buildTmp/home" TMPDIR="$buildTmp/tmp" XDG_CACHE_HOME="$buildTmp/cache" XDG_DATA_HOME="$buildTmp/data" npm_config_cache="$buildTmp/npm"; 		npm install --global --prefix "$buildTmp/corepack" corepack@0.37.0; 	export PATH="$buildTmp/corepack/bin:$PATH"; 	corepack enable --install-directory "$buildTmp/corepack/bin"; 		src=/usr/src/ghost; 	mkdir -p "$src"; 	cd "$src"; 	wget -O ghost.tar.gz "$GHOST_SOURCE"; 	echo "$GHOST_SOURCE_SHA256  ghost.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file ghost.tar.gz --strip-components=1; 	rm ghost.tar.gz; 	[ "$(node -p 'require("./ghost/package.json").version')" = "$GHOST_VERSION" ]; 		themeDir='ghost/content/themes/source'; 	mkdir -p "$themeDir"; 	wget -O source.tar.gz "$GHOST_THEME_SOURCE"; 	echo "$GHOST_THEME_SOURCE_SHA256  source.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file source.tar.gz --strip-components=1 --directory "$themeDir"; 	rm source.tar.gz; 	[ "$(node -p 'require(process.argv[1]).version' "./$themeDir/package.json")" = "$GHOST_THEME_SOURCE_VERSION" ]; 		export pnpm_config_enable_global_virtual_store=false CI=true NX_NO_CLOUD=true NX_DAEMON=false NX_TUI=false HUSKY=0; 		pnpm install --frozen-lockfile --no-runtime; 		pnpm --filter-prod 'ghost^...' --recursive run build; 	pnpm --filter ghost run build:tsc; 	pnpm --filter ghost run build:assets; 	GHOST_BUILD_VERSION="$GHOST_VERSION" pnpm nx run @tryghost/admin:build; 	[ -f ghost/core/built/admin/index.html ]; 	[ -d ghost/core/built/embed-renderer ]; 		pnpm --filter ghost --config.inject-workspace-packages=true deploy --prod "$GHOST_INSTALL"; 		cd /; 	rm -rf "$src" "$buildTmp"; 		cd "$GHOST_INSTALL"; 	node scripts/prune.mts "$GHOST_INSTALL" --profile=image; 		ln -s config.production.json config.development.json; 		mv content content.orig; 	mkdir content; 	[ -f content.orig/themes/source/package.json ]; 		chown -R ghost:ghost "$GHOST_INSTALL"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		unset HOME TMPDIR; 	newTmp="$(find /tmp -mindepth 1 -maxdepth 1 | grep -vxF "$preBuild" || :)"; 	[ -z "$newTmp" ] || rm -rf $newTmp; 	leftovers="$(find /root /tmp -mindepth 1 | grep -vxF "$preBuild" || :)"; 	if [ -n "$leftovers" ]; then echo >&2 "error: the build left files behind:"; echo >&2 "$leftovers"; exit 1; fi; 		node --version; 	gosu ghost node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Tue, 08 Dec 2026 20:27:40 GMT
ENV NODE_ENV=production
# Tue, 08 Dec 2026 20:27:40 GMT
COPY --chown=ghost:ghost config.production.json /home/ghost/ # buildkit
# Tue, 08 Dec 2026 20:27:40 GMT
RUN set -eux; 	chmod 1777 "$GHOST_CONTENT"; 	cd "$GHOST_INSTALL"; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_VERSION" ]; 	node -e 'JSON.parse(require("fs").readFileSync("config.production.json"))'; 	[ "$(readlink -f config.development.json)" = "$GHOST_INSTALL/config.production.json" ] # buildkit
# Tue, 08 Dec 2026 20:27:40 GMT
WORKDIR /home/ghost
# Tue, 08 Dec 2026 20:27:40 GMT
VOLUME [/home/ghost/content]
# Tue, 08 Dec 2026 20:27:40 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 20:27:40 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 20:27:40 GMT
EXPOSE map[2368/tcp:{}]
# Tue, 08 Dec 2026 20:27:40 GMT
CMD ["node" "index.js"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:05f189f030f5abacf831d8639b56e84bbdcf20fb84bae5ed0445659f03c7f90e`  
		Last Modified: Tue, 01 Dec 2026 00:20:00 GMT  
		Size: 3.3 KB (3308 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79acb826898ffaeb4849920518c87d9b727c4483db40d3751741fb815d8e6d36`  
		Last Modified: Tue, 01 Dec 2026 00:20:02 GMT  
		Size: 56.5 MB (56451698 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4ab6a07618aa405e652bfd11b9ac70f2977fdec60132c4e1124f1a774399ae33`  
		Last Modified: Tue, 01 Dec 2026 00:20:00 GMT  
		Size: 448.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3ab5e033191ec3b025ae6e87d38c40891c9f484414540225f773a3b42dc6626f`  
		Last Modified: Tue, 08 Dec 2026 20:28:03 GMT  
		Size: 5.3 MB (5347213 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:854cde0e57db4944fbfd3757d49548d132ef015c2cc24eff48bcbdedd9c3f0a8`  
		Last Modified: Tue, 08 Dec 2026 20:28:03 GMT  
		Size: 1.3 KB (1253 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8ac8123a5891a9fe6ca3c962efeeaa5a5ca9a2aa3c6bfcfa991423a6959689d`  
		Last Modified: Tue, 08 Dec 2026 20:28:05 GMT  
		Size: 57.2 MB (57150675 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:412ab927d9387c62919528573ad836aa590a4fc0b99b8577b5ac9dde77d3a176`  
		Last Modified: Tue, 08 Dec 2026 20:28:03 GMT  
		Size: 378.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9c236ceae8b1b3b45fb599a7b80397e1797bdf4908db65c063abe5ed29579ee`  
		Last Modified: Tue, 08 Dec 2026 20:28:04 GMT  
		Size: 146.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1b12a141a6615880ffcfbd246822450b1e6e58cfde93cf29962b3a25f0d59cb1`  
		Last Modified: Tue, 08 Dec 2026 20:28:04 GMT  
		Size: 1.8 KB (1830 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:next-trixie` - unknown; unknown

```console
$ docker pull ghost@sha256:8644705ffdf51223b19e8db540864fc6a101b0f1c0dee24dccba15ff0d7a7257
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3664652 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c0117c07432c05ae0216f7a903215a66b2604e179a2f3998037f330654de6efb`

```dockerfile
```

-	Layers:
	-	`sha256:b4913fcf81a54b27d181cd30df7f473da939a53ee2b83f3051303a2d406ea10d`  
		Last Modified: Tue, 08 Dec 2026 20:28:03 GMT  
		Size: 3.6 MB (3620456 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9b9ff70b230e67fbc850d0f59e28ac415af6c71a78ad5dd675113aa7ef60adec`  
		Last Modified: Tue, 08 Dec 2026 20:28:03 GMT  
		Size: 44.2 KB (44196 bytes)  
		MIME: application/vnd.in-toto+json
