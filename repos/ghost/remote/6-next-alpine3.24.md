## `ghost:6-next-alpine3.24`

```console
$ docker pull ghost@sha256:fe06ce27d9c928cc24c06f5adb578a87c7059b63137a47796dcd3dc66123971b
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `ghost:6-next-alpine3.24` - linux; amd64

```console
$ docker pull ghost@sha256:26d223d20ba25a1f154f7b78dc6815ec20d81208c9190a2ea664325ff096ea8f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **120.7 MB (120722063 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1f0a9b3454b60c993681530c771b895c7d768080f44f3a1504dd3f068f461195`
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
# Wed, 09 Dec 2026 17:49:25 GMT
ENV GOSU_VERSION=1.19
# Wed, 09 Dec 2026 17:49:25 GMT
RUN set -eux; 	apk add --no-cache --virtual .gosu-deps ca-certificates dpkg gnupg; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 09 Dec 2026 17:49:25 GMT
RUN set -eux; 	deluser node; 	rm -rf /home/node; 	addgroup -g 1000 ghost; 	adduser -u 1000 -G ghost -h /home/ghost -s /bin/sh -H -D ghost # buildkit
# Wed, 09 Dec 2026 17:49:25 GMT
ENV GHOST_INSTALL=/home/ghost
# Wed, 09 Dec 2026 17:49:25 GMT
ENV GHOST_CONTENT=/home/ghost/content
# Wed, 09 Dec 2026 17:49:25 GMT
ENV GHOST_VERSION=6.82.0
# Wed, 09 Dec 2026 17:49:25 GMT
ENV GHOST_SOURCE=https://github.com/TryGhost/Ghost/archive/refs/tags/v6.82.0.tar.gz
# Wed, 09 Dec 2026 17:49:25 GMT
ENV GHOST_SOURCE_SHA256=d48fe2608cfcb4d31c4e883e6cae460d586e8d718c559bee067c2657f245b70c
# Wed, 09 Dec 2026 17:49:25 GMT
ENV GHOST_THEME_SOURCE_VERSION=1.7.7
# Wed, 09 Dec 2026 17:49:25 GMT
ENV GHOST_THEME_SOURCE=https://github.com/TryGhost/Source/archive/refs/tags/v1.7.7.tar.gz
# Wed, 09 Dec 2026 17:49:25 GMT
ENV GHOST_THEME_SOURCE_SHA256=cac7a6b0406a73bf62333d53a4955eed88f7ec9713abffd62a974435bd815056
# Wed, 09 Dec 2026 17:50:23 GMT
RUN set -eux; 	preBuild="$(find /root /tmp -mindepth 1 | sort)"; 	buildTmp="$(mktemp -d)"; 	mkdir "$buildTmp/home" "$buildTmp/tmp"; 	export HOME="$buildTmp/home" TMPDIR="$buildTmp/tmp" XDG_CACHE_HOME="$buildTmp/cache" XDG_DATA_HOME="$buildTmp/data" npm_config_cache="$buildTmp/npm"; 		npm install --global --prefix "$buildTmp/corepack" corepack@0.37.0; 	export PATH="$buildTmp/corepack/bin:$PATH"; 	corepack enable --install-directory "$buildTmp/corepack/bin"; 		src=/usr/src/ghost; 	mkdir -p "$src"; 	cd "$src"; 	wget -O ghost.tar.gz "$GHOST_SOURCE"; 	echo "$GHOST_SOURCE_SHA256  ghost.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file ghost.tar.gz --strip-components=1; 	rm ghost.tar.gz; 	[ "$(node -p 'require("./ghost/package.json").version')" = "$GHOST_VERSION" ]; 		themeDir='ghost/content/themes/source'; 	mkdir -p "$themeDir"; 	wget -O source.tar.gz "$GHOST_THEME_SOURCE"; 	echo "$GHOST_THEME_SOURCE_SHA256  source.tar.gz" | sha256sum -c -; 	tar --extract --gzip --file source.tar.gz --strip-components=1 --directory "$themeDir"; 	rm source.tar.gz; 	[ "$(node -p 'require(process.argv[1]).version' "./$themeDir/package.json")" = "$GHOST_THEME_SOURCE_VERSION" ]; 		export pnpm_config_enable_global_virtual_store=false CI=true NX_NO_CLOUD=true NX_DAEMON=false NX_TUI=false HUSKY=0; 		pnpm install --frozen-lockfile --no-runtime; 		pnpm --filter-prod 'ghost^...' --recursive run build; 	pnpm --filter ghost run build:tsc; 	pnpm --filter ghost run build:assets; 	GHOST_BUILD_VERSION="$GHOST_VERSION" pnpm nx run @tryghost/admin:build; 	[ -f ghost/core/built/admin/index.html ]; 	[ -d ghost/core/built/embed-renderer ]; 		pnpm --filter ghost --config.inject-workspace-packages=true deploy --prod "$GHOST_INSTALL"; 		cd /; 	rm -rf "$src" "$buildTmp"; 		cd "$GHOST_INSTALL"; 	node scripts/prune.mts "$GHOST_INSTALL" --profile=image; 		ln -s config.production.json config.development.json; 		mv content content.orig; 	mkdir content; 	[ -f content.orig/themes/source/package.json ]; 		chown -R ghost:ghost "$GHOST_INSTALL"; 		unset HOME TMPDIR; 	newTmp="$(find /tmp -mindepth 1 -maxdepth 1 | grep -vxF "$preBuild" || :)"; 	[ -z "$newTmp" ] || rm -rf $newTmp; 	leftovers="$(find /root /tmp -mindepth 1 | grep -vxF "$preBuild" || :)"; 	if [ -n "$leftovers" ]; then echo >&2 "error: the build left files behind:"; echo >&2 "$leftovers"; exit 1; fi; 		node --version; 	gosu ghost node -e 'require("better-sqlite3"); if (!require("@tryghost/image-transform").canTransformFiles()) throw new Error("sharp not installed");' # buildkit
# Wed, 09 Dec 2026 17:50:23 GMT
ENV NODE_ENV=production
# Wed, 09 Dec 2026 17:50:23 GMT
COPY --chown=ghost:ghost config.production.json /home/ghost/ # buildkit
# Wed, 09 Dec 2026 17:50:23 GMT
RUN set -eux; 	chmod 1777 "$GHOST_CONTENT"; 	cd "$GHOST_INSTALL"; 	[ "$(node -p 'require("./package.json").version')" = "$GHOST_VERSION" ]; 	node -e 'JSON.parse(require("fs").readFileSync("config.production.json"))'; 	[ "$(readlink -f config.development.json)" = "$GHOST_INSTALL/config.production.json" ] # buildkit
# Wed, 09 Dec 2026 17:50:23 GMT
WORKDIR /home/ghost
# Wed, 09 Dec 2026 17:50:23 GMT
VOLUME [/home/ghost/content]
# Wed, 09 Dec 2026 17:50:23 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 17:50:23 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 17:50:23 GMT
EXPOSE map[2368/tcp:{}]
# Wed, 09 Dec 2026 17:50:23 GMT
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
	-	`sha256:fe33745165694e0b2d28356396dcb720c89d8bcd9cd03d5d1724efe739ce7d1e`  
		Last Modified: Wed, 09 Dec 2026 17:50:42 GMT  
		Size: 901.0 KB (900982 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ea0e15831b8e931c9e01538c5812ef50f7f1c0a0032ca276260ee9cbfbf50cd2`  
		Last Modified: Wed, 09 Dec 2026 17:50:42 GMT  
		Size: 933.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5c31899e4e613793b028d5c351461cbb963b7f080f6c7fb33dcfe6c0201fa0a`  
		Last Modified: Wed, 09 Dec 2026 17:50:44 GMT  
		Size: 56.8 MB (56771725 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:beab46f391bba81f60d8dededfb43cd4470728a85539f365b005e6bc927090e5`  
		Last Modified: Wed, 09 Dec 2026 17:50:42 GMT  
		Size: 378.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:770132b1878bf01d9121a5c07d4caa7b572bd56821490dd3113f6f2745da3147`  
		Last Modified: Wed, 09 Dec 2026 17:50:43 GMT  
		Size: 146.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55eac3d7fb745badf1177a2a43dbcb15f35949ee19a1f633d7a6dd2b08d70d48`  
		Last Modified: Wed, 09 Dec 2026 17:50:44 GMT  
		Size: 1.8 KB (1829 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ghost:6-next-alpine3.24` - unknown; unknown

```console
$ docker pull ghost@sha256:657ec7120cac1049d56d62df40a776d1b286d69069e40f1d773350c0fc985926
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.6 MB (1637573 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:300f6d9702dbb7442551c006c4a5b3a7b1f03e9f1c9469888245e7fb5b71e2bf`

```dockerfile
```

-	Layers:
	-	`sha256:18ef0fd5f54e3353a213ea4c368d33fdbddc6df8020281162888b04f5b2ae318`  
		Last Modified: Wed, 09 Dec 2026 17:50:42 GMT  
		Size: 1.6 MB (1597419 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bd91d066ddfeb379e7e2c2ea0d478b9d14f641a3e6754f32b60b13fcb736f293`  
		Last Modified: Wed, 09 Dec 2026 17:50:42 GMT  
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
