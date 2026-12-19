## `ghost:6-next-trixie`

```console
$ docker pull ghost@sha256:acbdb3f9b8390ddd5631e0c3b7c8b7f248d57c70045d9ee1681a72ca18595bca
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ghost:6-next-trixie` - linux; amd64

```console
$ docker pull ghost@sha256:176fb5498b856331f2d791cdda0a6104faa3552b7903ee14eae41d1e22f4a7f2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **151.6 MB (151574481 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:114fadb40eaa08b06d0994736ae21c55b1a757a20d017806f9ef051b12ae075f`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Thu, 17 Dec 2026 18:20:19 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Thu, 17 Dec 2026 18:21:23 GMT
ENV NODE_VERSION=26.15.1
# Thu, 17 Dec 2026 18:21:23 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       s390x) ARCH='s390x' OPENSSL_ARCH='linux*-s390x';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Thu, 17 Dec 2026 18:21:23 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 17 Dec 2026 18:21:23 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 17 Dec 2026 18:21:23 GMT
CMD ["node"]
# Fri, 18 Dec 2026 23:26:28 GMT
ENV GOSU_VERSION=1.19
# Fri, 18 Dec 2026 23:26:28 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-mark manual ca-certificates > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Fri, 18 Dec 2026 23:26:28 GMT
RUN set -eux; 	deluser node; 	rm -rf /home/node; 	groupadd --gid 1000 ghost; 	useradd --uid 1000 --gid 1000 --home-dir /home/ghost --no-create-home --shell /bin/bash ghost # buildkit
# Fri, 18 Dec 2026 23:26:28 GMT
ENV GHOST_INSTALL=/home/ghost
# Fri, 18 Dec 2026 23:26:28 GMT
ENV GHOST_CONTENT=/home/ghost/content
# Fri, 18 Dec 2026 23:26:28 GMT
ENV GHOST_VERSION=6.85.0
# Fri, 18 Dec 2026 23:26:28 GMT
ENV GHOST_SOURCE=https://github.com/TryGhost/Ghost/archive/refs/tags/v6.85.0.tar.gz
# Fri, 18 Dec 2026 23:26:28 GMT
ENV GHOST_SOURCE_SHA256=766e28ffc061c713c84601bc2d476760c1f8e278967c7fdd74d1397b1d0a50b8
# Fri, 18 Dec 2026 23:26:28 GMT
ENV GHOST_THEME_SOURCE_VERSION=1.7.7
# Fri, 18 Dec 2026 23:26:28 GMT
ENV GHOST_THEME_SOURCE=https://github.com/TryGhost/Source/archive/refs/tags/v1.7.7.tar.gz
# Fri, 18 Dec 2026 23:26:28 GMT
ENV GHOST_THEME_SOURCE_SHA256=cac7a6b0406a73bf62333d53a4955eed88f7ec9713abffd62a974435bd815056
# Fri, 18 Dec 2026 23:27:29 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates wget; 		preBuild="$(find /root /tmp -mindepth 1 | sort)"; 	buildTmp="$(mktemp -d)"; 	mkdir "$buildTmp/home" "$buildTmp/tmp"; 	export HOME="$buildTmp/home" TMPDIR="$buildTmp/tmp" XDG_CACHE_HOME="$buildTmp/cache" XDG_DATA_HOME="$buildTmp/data" npm_config_cache="$buildTmp/npm"; 		npm install --global --prefix "$buildTmp/corepack" corepack@0.37.0; 	export PATH="$buildTmp/corepack/bin:$PATH"; 	corepack enable --install-directory "$buildTmp/corepack/bin"; 		src=/usr/src/ghost; 	mkdir -p "$src"; 	cd "$src"; 	wget -O ghost.tar.gz "$GHOST_SOURCE"; 	echo "$GHOST_SOURCE_SHA256  ghost.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file ghost.tar.gz --strip-components=1; 	rm ghost.tar.gz; 	[ "$(node -p 'require("./ghost/package.json").version')" = "$GHOST_VERSION" ]; 		themeDir='ghost/content/themes/source'; 	mkdir -p "$themeDir"; 	wget -O source.tar.gz "$GHOST_THEME_SOURCE"; 	echo "$GHOST_THEME_SOURCE_SHA256  source.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file source.tar.gz --strip-components=1 --directory "$themeDir"; 	rm source.tar.gz; 	[ "$(node -p 'require(process.argv[1]).version' "./$themeDir/package.json")" = "$GHOST_THEME_SOURCE_VERSION" ]; 		export pnpm_config_enable_global_virtual_store=false CI=true NX_NO_CLOUD=true NX_DAEMON=false NX_TUI=false HUSKY=0; 		pnpm install --frozen-lockfile --no-runtime; 		pnpm --filter-prod 'ghost^...' --recursive run build; 	pnpm --filter ghost run build:tsc; 	pnpm --filter ghost run build:assets; 	GHOST_BUILD_VERSION="$GHOST_VERSION" pnpm nx run @tryghost/admin:build; 	[ -f ghost/core/built/admin/index.html ]; 	[ -d ghost/core/built/embed-renderer ]; 		pnpm --filter ghost --config.inject-workspace-packages=true deploy --prod "$GHOST_INSTALL"; 		cd /; 	rm -rf "$src" "$buildTmp"; 		cd "$GHOST_INSTALL"; 	node scripts/prune.mts "$GHOST_INSTALL" --profile=image; 		ln -s config.production.json config.development.json; 		mv content content.orig; 	mkdir content; 	[ -f content.orig/themes/source/package.json ]; 		chown -R ghost:ghost "$GHOST_INSTALL"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		unset HOME TMPDIR; 	newTmp="$(find /tmp -mindepth 1 -maxdepth 1 | grep -vxF "$preBuild" || :)"; 	[ -z "$newTmp" ] || rm -rf $newTmp; 	leftovers="$(find /root /tmp -mindepth 1 | grep -vxF "$preBuild" || :)"; 	if [ -n "$leftovers" ]; then echo >&2 "error: the build left files behind:"; echo >&2 "$leftovers"; exit 1; fi; 		node --version; 	gosu ghost node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Fri, 18 Dec 2026 23:27:29 GMT
ENV NODE_ENV=production
# Fri, 18 Dec 2026 23:27:29 GMT
COPY --chown=ghost:ghost config.production.json /home/ghost/ # buildkit
# Fri, 18 Dec 2026 23:27:29 GMT
RUN set -eux; 	chmod 1777 "$GHOST_CONTENT"; 	cd "$GHOST_INSTALL"; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_VERSION" ]; 	node -e 'JSON.parse(require("fs").readFileSync("config.production.json"))'; 	[ "$(readlink -f config.development.json)" = "$GHOST_INSTALL/config.production.json" ] # buildkit
# Fri, 18 Dec 2026 23:27:29 GMT
WORKDIR /home/ghost
# Fri, 18 Dec 2026 23:27:29 GMT
VOLUME [/home/ghost/content]
# Fri, 18 Dec 2026 23:27:29 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 18 Dec 2026 23:27:29 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 18 Dec 2026 23:27:29 GMT
EXPOSE map[2368/tcp:{}]
# Fri, 18 Dec 2026 23:27:29 GMT
CMD ["node" "index.js"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8c0c5a6d0fa8c2b07b9fcc9855ec1aafd88b2b5dc673e23dd1b56308e037f32`  
		Last Modified: Thu, 17 Dec 2026 18:20:55 GMT  
		Size: 3.3 KB (3312 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc475c29db560ff4b31db1e05999018a610d59c746936c7e83c3b853e4159675`  
		Last Modified: Thu, 17 Dec 2026 18:21:39 GMT  
		Size: 60.2 MB (60222898 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d13c958e5d2c1871b842d6c7bc623a8d628322e91b65389db5b2cfc771d8112a`  
		Last Modified: Thu, 17 Dec 2026 18:21:37 GMT  
		Size: 445.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c5161e2515e07f4c95bbf0fe84dd09eb4a613d0d04310571f76b9bcef8636a8a`  
		Last Modified: Fri, 18 Dec 2026 23:27:54 GMT  
		Size: 2.1 MB (2075368 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0608c64c8d05ac7dc25d98aab288da7548f4ee02aea002e0bb4d5a90c192c298`  
		Last Modified: Fri, 18 Dec 2026 23:27:54 GMT  
		Size: 1.2 KB (1242 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ace08309deded3e1028f2f477cde152bb0b77f38a0b70c3c05a489cb50408c06`  
		Last Modified: Fri, 18 Dec 2026 23:27:56 GMT  
		Size: 59.4 MB (59426650 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:75bf998189ca05e29fa2b130ed1cd5b508e6847d7ac635a46206e67677d243c8`  
		Last Modified: Fri, 18 Dec 2026 23:27:54 GMT  
		Size: 376.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:135f4f135c2ea5615c0aeaa2c0b5e4bac2ea0988dd08b0d78e9f86f966ad6b04`  
		Last Modified: Fri, 18 Dec 2026 23:27:55 GMT  
		Size: 147.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b185ddb9b1bbb5713d516ba8bba4ec5990658ddd58d6730dfa40d39571b2e961`  
		Last Modified: Fri, 18 Dec 2026 23:27:55 GMT  
		Size: 1.8 KB (1829 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6-next-trixie` - unknown; unknown

```console
$ docker pull ghost@sha256:7eaf7db0b476a173c90b8f57d7ba1600f024e127b11b95338e3840e539c237cf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3745530 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:84495a18b82df414896319758ee6658256518b3ff68547ea20bd0eaa3414843b`

```dockerfile
```

-	Layers:
	-	`sha256:98b47c1c2600096b534125867aeb9fde904ce7c4e48fb1130821c86315a0a49d`  
		Last Modified: Fri, 18 Dec 2026 23:27:54 GMT  
		Size: 3.7 MB (3701529 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0b0f318eadfc93783cf836f328076b0e8d9a3c6ae07e4d7281412832350ebb6a`  
		Last Modified: Fri, 18 Dec 2026 23:27:54 GMT  
		Size: 44.0 KB (44001 bytes)  
		MIME: application/vnd.in-toto+json

### `ghost:6-next-trixie` - linux; arm64 variant v8

```console
$ docker pull ghost@sha256:b1923985dad430c315a802f47c06029c20429fef88f40bf93037d950c158eace
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **152.0 MB (151987558 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6ebda60567d8af41ce332b4c5206e8752f5b831813568f6071437129f1ea1eef`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["node","index.js"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Thu, 17 Dec 2026 18:20:53 GMT
RUN groupadd --gid 1000 node   && useradd --uid 1000 --gid node --shell /bin/bash --create-home node # buildkit
# Thu, 17 Dec 2026 18:21:16 GMT
ENV NODE_VERSION=26.15.1
# Thu, 17 Dec 2026 18:21:16 GMT
RUN ARCH= OPENSSL_ARCH= && dpkgArch="$(dpkg --print-architecture)"     && case "${dpkgArch##*-}" in       amd64) ARCH='x64' OPENSSL_ARCH='linux-x86_64';;       ppc64el) ARCH='ppc64le' OPENSSL_ARCH='linux-ppc64le';;       s390x) ARCH='s390x' OPENSSL_ARCH='linux*-s390x';;       arm64) ARCH='arm64' OPENSSL_ARCH='linux-aarch64';;       *) echo "unsupported architecture"; exit 1 ;;     esac     && set -ex     && apt-get update && apt-get install -y ca-certificates curl wget gnupg dirmngr xz-utils libatomic1 --no-install-recommends     && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && for key in       5BE8A3F6C8A5C01D106C0AD820B1A390B168D356       DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7       890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4       C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C       108F52B48DB57BB0CC439B2997B01419BD92F80A       655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD       A363A499291CBBC940DD62E41F10027AF002F8B0     ; do       { gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ||       { gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key" && gpg --batch --fingerprint "$key"; } ;     done     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-$ARCH.tar.xz"     && curl -fsSLO --compressed "https://nodejs.org/dist/v$NODE_VERSION/SHASUMS256.txt.asc"     && gpg --batch --decrypt --output SHASUMS256.txt SHASUMS256.txt.asc     && gpgconf --kill all     && rm -rf "$GNUPGHOME"     && grep " node-v$NODE_VERSION-linux-$ARCH.tar.xz\$" SHASUMS256.txt | sha256sum -c -     && tar -xJf "node-v$NODE_VERSION-linux-$ARCH.tar.xz" -C /usr/local --strip-components=1 --no-same-owner     && rm "node-v$NODE_VERSION-linux-$ARCH.tar.xz" SHASUMS256.txt.asc SHASUMS256.txt     && find /usr/local/include/node/openssl/archs -mindepth 1 -maxdepth 1 ! -name "$OPENSSL_ARCH" -exec rm -rf {} \;     && apt-mark auto '.*' > /dev/null     && find /usr/local -type f -executable -exec ldd '{}' ';'       | awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); print so }'       | sort -u       | xargs -r dpkg-query --search       | cut -d: -f1       | sort -u       | xargs -r apt-mark manual     && apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false     && ln -s /usr/local/bin/node /usr/local/bin/nodejs     && node --version     && npm --version     && rm -rf /tmp/* # buildkit
# Thu, 17 Dec 2026 18:21:16 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 17 Dec 2026 18:21:16 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 17 Dec 2026 18:21:16 GMT
CMD ["node"]
# Fri, 18 Dec 2026 23:26:17 GMT
ENV GOSU_VERSION=1.19
# Fri, 18 Dec 2026 23:26:17 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates gnupg wget; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-mark manual ca-certificates > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Fri, 18 Dec 2026 23:26:17 GMT
RUN set -eux; 	deluser node; 	rm -rf /home/node; 	groupadd --gid 1000 ghost; 	useradd --uid 1000 --gid 1000 --home-dir /home/ghost --no-create-home --shell /bin/bash ghost # buildkit
# Fri, 18 Dec 2026 23:26:17 GMT
ENV GHOST_INSTALL=/home/ghost
# Fri, 18 Dec 2026 23:26:17 GMT
ENV GHOST_CONTENT=/home/ghost/content
# Fri, 18 Dec 2026 23:26:17 GMT
ENV GHOST_VERSION=6.85.0
# Fri, 18 Dec 2026 23:26:17 GMT
ENV GHOST_SOURCE=https://github.com/TryGhost/Ghost/archive/refs/tags/v6.85.0.tar.gz
# Fri, 18 Dec 2026 23:26:17 GMT
ENV GHOST_SOURCE_SHA256=766e28ffc061c713c84601bc2d476760c1f8e278967c7fdd74d1397b1d0a50b8
# Fri, 18 Dec 2026 23:26:17 GMT
ENV GHOST_THEME_SOURCE_VERSION=1.7.7
# Fri, 18 Dec 2026 23:26:17 GMT
ENV GHOST_THEME_SOURCE=https://github.com/TryGhost/Source/archive/refs/tags/v1.7.7.tar.gz
# Fri, 18 Dec 2026 23:26:17 GMT
ENV GHOST_THEME_SOURCE_SHA256=cac7a6b0406a73bf62333d53a4955eed88f7ec9713abffd62a974435bd815056
# Fri, 18 Dec 2026 23:27:18 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates wget; 		preBuild="$(find /root /tmp -mindepth 1 | sort)"; 	buildTmp="$(mktemp -d)"; 	mkdir "$buildTmp/home" "$buildTmp/tmp"; 	export HOME="$buildTmp/home" TMPDIR="$buildTmp/tmp" XDG_CACHE_HOME="$buildTmp/cache" XDG_DATA_HOME="$buildTmp/data" npm_config_cache="$buildTmp/npm"; 		npm install --global --prefix "$buildTmp/corepack" corepack@0.37.0; 	export PATH="$buildTmp/corepack/bin:$PATH"; 	corepack enable --install-directory "$buildTmp/corepack/bin"; 		src=/usr/src/ghost; 	mkdir -p "$src"; 	cd "$src"; 	wget -O ghost.tar.gz "$GHOST_SOURCE"; 	echo "$GHOST_SOURCE_SHA256  ghost.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file ghost.tar.gz --strip-components=1; 	rm ghost.tar.gz; 	[ "$(node -p 'require("./ghost/package.json").version')" = "$GHOST_VERSION" ]; 		themeDir='ghost/content/themes/source'; 	mkdir -p "$themeDir"; 	wget -O source.tar.gz "$GHOST_THEME_SOURCE"; 	echo "$GHOST_THEME_SOURCE_SHA256  source.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file source.tar.gz --strip-components=1 --directory "$themeDir"; 	rm source.tar.gz; 	[ "$(node -p 'require(process.argv[1]).version' "./$themeDir/package.json")" = "$GHOST_THEME_SOURCE_VERSION" ]; 		export pnpm_config_enable_global_virtual_store=false CI=true NX_NO_CLOUD=true NX_DAEMON=false NX_TUI=false HUSKY=0; 		pnpm install --frozen-lockfile --no-runtime; 		pnpm --filter-prod 'ghost^...' --recursive run build; 	pnpm --filter ghost run build:tsc; 	pnpm --filter ghost run build:assets; 	GHOST_BUILD_VERSION="$GHOST_VERSION" pnpm nx run @tryghost/admin:build; 	[ -f ghost/core/built/admin/index.html ]; 	[ -d ghost/core/built/embed-renderer ]; 		pnpm --filter ghost --config.inject-workspace-packages=true deploy --prod "$GHOST_INSTALL"; 		cd /; 	rm -rf "$src" "$buildTmp"; 		cd "$GHOST_INSTALL"; 	node scripts/prune.mts "$GHOST_INSTALL" --profile=image; 		ln -s config.production.json config.development.json; 		mv content content.orig; 	mkdir content; 	[ -f content.orig/themes/source/package.json ]; 		chown -R ghost:ghost "$GHOST_INSTALL"; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		unset HOME TMPDIR; 	newTmp="$(find /tmp -mindepth 1 -maxdepth 1 | grep -vxF "$preBuild" || :)"; 	[ -z "$newTmp" ] || rm -rf $newTmp; 	leftovers="$(find /root /tmp -mindepth 1 | grep -vxF "$preBuild" || :)"; 	if [ -n "$leftovers" ]; then echo >&2 "error: the build left files behind:"; echo >&2 "$leftovers"; exit 1; fi; 		node --version; 	gosu ghost node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Fri, 18 Dec 2026 23:27:18 GMT
ENV NODE_ENV=production
# Fri, 18 Dec 2026 23:27:18 GMT
COPY --chown=ghost:ghost config.production.json /home/ghost/ # buildkit
# Fri, 18 Dec 2026 23:27:19 GMT
RUN set -eux; 	chmod 1777 "$GHOST_CONTENT"; 	cd "$GHOST_INSTALL"; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_VERSION" ]; 	node -e 'JSON.parse(require("fs").readFileSync("config.production.json"))'; 	[ "$(readlink -f config.development.json)" = "$GHOST_INSTALL/config.production.json" ] # buildkit
# Fri, 18 Dec 2026 23:27:19 GMT
WORKDIR /home/ghost
# Fri, 18 Dec 2026 23:27:19 GMT
VOLUME [/home/ghost/content]
# Fri, 18 Dec 2026 23:27:19 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 18 Dec 2026 23:27:19 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 18 Dec 2026 23:27:19 GMT
EXPOSE map[2368/tcp:{}]
# Fri, 18 Dec 2026 23:27:19 GMT
CMD ["node" "index.js"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:418148ddfc073df59105236bf32a5fc847b189ea46fe985480782e6f087565e3`  
		Last Modified: Thu, 17 Dec 2026 18:21:33 GMT  
		Size: 3.3 KB (3312 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c2f32d4e149064d3b012c0dce0a7b5ace279c49e90268b923fa805a5fd00b057`  
		Last Modified: Thu, 17 Dec 2026 18:21:35 GMT  
		Size: 60.1 MB (60082507 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e8b049c2654464c3e6bb901871c9b3d9a1083dbc0031d89e54e272367c1b0350`  
		Last Modified: Thu, 17 Dec 2026 18:21:33 GMT  
		Size: 445.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e05adc1c7bb1f7b7c1326d59911579b0e484957d41d7a1c67a6e5d21f5433325`  
		Last Modified: Fri, 18 Dec 2026 23:27:47 GMT  
		Size: 2.0 MB (2010605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:17cbd55216388efbfc7313e57f132bdb3f002289223f89418a6c2bd933ce5d79`  
		Last Modified: Fri, 18 Dec 2026 23:27:47 GMT  
		Size: 1.2 KB (1243 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fd1efb83bf20e27b2c3fa2067f71a6ffa2eeb3b48a096b2274e9d0a3bc905739`  
		Last Modified: Fri, 18 Dec 2026 23:27:49 GMT  
		Size: 59.7 MB (59689031 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8edfd4b6d6677b2fac8cdd31c6219222a01e89cd1a8474a1ed0de517aa057f47`  
		Last Modified: Fri, 18 Dec 2026 23:27:47 GMT  
		Size: 377.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd5730334babe51296a5ff4cfb1010ccc9fb56ebb171ffee73e69e06eb76539a`  
		Last Modified: Fri, 18 Dec 2026 23:27:48 GMT  
		Size: 147.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8156fc1759c0333c7a4908b46420a5bacaeab780a2788322f2aff4ed8288176e`  
		Last Modified: Fri, 18 Dec 2026 23:27:48 GMT  
		Size: 1.8 KB (1825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6-next-trixie` - unknown; unknown

```console
$ docker pull ghost@sha256:73cdd952897a8825ea137212c8a5dbab812a37e092d2b344787950c2707881ae
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3746084 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fba8f9ee24a471703b004588e44434c496340c9c7429b642dcf10c267fa92123`

```dockerfile
```

-	Layers:
	-	`sha256:9bfd7daf890321f5511d5e48b4bbe8d0535cd68f4410fc1ce803408c82093a47`  
		Last Modified: Fri, 18 Dec 2026 23:27:47 GMT  
		Size: 3.7 MB (3701886 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3c8bead59f035095e5fbbd380b2fe28f3987d569a6a9cc1b83f5e464c3f5db28`  
		Last Modified: Fri, 18 Dec 2026 23:27:47 GMT  
		Size: 44.2 KB (44198 bytes)  
		MIME: application/vnd.in-toto+json
