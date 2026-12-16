## `rabbitmq:4-alpine`

```console
$ docker pull rabbitmq@sha256:9f37c0ee43c9eeb0c7c2aa1199328e279fdba9b247a2ced22d4bf2c054050341
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 16
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v6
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

### `rabbitmq:4-alpine` - linux; amd64

```console
$ docker pull rabbitmq@sha256:54273bd205a8d050bda6f6ad690aa8984fccc43293d3cd3641923fdbeb6edecc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **90.6 MB (90560088 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:847b00a7c9587d033a28faeb4351590e07273241551bde62adb963fd2bb88bd3`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["rabbitmq-server"]`

```dockerfile
# Fri, 04 Dec 2026 01:25:37 GMT
ADD alpine-minirootfs-3.25.0-x86_64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:25:37 GMT
CMD ["/bin/sh"]
# Mon, 14 Dec 2026 21:48:29 GMT
ENV ERLANG_INSTALL_PATH_PREFIX=/opt/erlang
# Mon, 14 Dec 2026 21:48:29 GMT
ENV OPENSSL_INSTALL_PATH_PREFIX=/opt/openssl
# Mon, 14 Dec 2026 21:48:29 GMT
COPY /opt/erlang /opt/erlang # buildkit
# Mon, 14 Dec 2026 21:48:29 GMT
COPY /opt/openssl /opt/openssl # buildkit
# Mon, 14 Dec 2026 21:48:29 GMT
ENV PATH=/opt/erlang/bin:/opt/openssl/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 14 Dec 2026 21:48:29 GMT
ENV RABBITMQ_DATA_DIR=/var/lib/rabbitmq
# Mon, 14 Dec 2026 21:48:30 GMT
RUN set -eux; 	ln -vsf /etc/ssl/certs /etc/ssl/private "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl"; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive $ERLANG_INSTALL_PATH_PREFIX $OPENSSL_INSTALL_PATH_PREFIX 			| tr ',' '\n' 			| sort -u 			| grep -v '^$\|lib\(crypto\|ssl\)' 			| awk 'system("test -e /usr/local/lib/" $1) == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-cache --virtual .otp-run-deps $runDeps; 		sed -i.ORIG -e "/\.include.*fips/ s!.*!.include $OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/fipsmodule.cnf!" 		-e '/# fips =/s/.*/fips = fips_sect/' "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/openssl.cnf"; 	sed -i.ORIG -e '/^activate/s/^/#/' "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/fipsmodule.cnf"; 	[ "$(command -v openssl)" = "$OPENSSL_INSTALL_PATH_PREFIX/bin/openssl" ]; 	openssl version; 	openssl version -d; 		erl -noshell -eval 'ok = crypto:start(), ok = io:format("~p~n~n~p~n~n", [crypto:supports(), ssl:versions()]), init:stop().'; 		addgroup -g 101 -S rabbitmq; 	adduser -u 100 -S -h "$RABBITMQ_DATA_DIR" -G rabbitmq rabbitmq; 	mkdir -p "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	chown -fR rabbitmq:rabbitmq "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	chmod 1777 "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	ln -sf "$RABBITMQ_DATA_DIR/.erlang.cookie" /root/.erlang.cookie; 		apk add --no-cache 		'su-exec>=0.2' 		bash 		procps 		tzdata # buildkit
# Mon, 14 Dec 2026 21:48:30 GMT
ENV RABBITMQ_VERSION=4.4.2
# Mon, 14 Dec 2026 21:48:30 GMT
ENV RABBITMQ_PGP_KEY_ID=0x0A9AF2115F4687BD29803A206B73A36E6026DFCA
# Mon, 14 Dec 2026 21:48:30 GMT
ENV RABBITMQ_HOME=/opt/rabbitmq
# Mon, 14 Dec 2026 21:48:30 GMT
ENV PATH=/opt/rabbitmq/sbin:/opt/erlang/bin:/opt/openssl/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 14 Dec 2026 21:48:36 GMT
RUN set -eux; 	mkdir -p /usr/local/src; 		apk add --no-cache --virtual .build-deps 		gnupg 		xz 	; 		RABBITMQ_SOURCE_URL="https://github.com/rabbitmq/rabbitmq-server/releases/download/v$RABBITMQ_VERSION/rabbitmq-server-generic-unix-latest-toolchain-$RABBITMQ_VERSION.tar.xz"; 	RABBITMQ_PATH="/usr/local/src/rabbitmq-$RABBITMQ_VERSION"; 		wget --output-document "$RABBITMQ_PATH.tar.xz.asc" "$RABBITMQ_SOURCE_URL.asc"; 	wget --output-document "$RABBITMQ_PATH.tar.xz" "$RABBITMQ_SOURCE_URL"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$RABBITMQ_PGP_KEY_ID"; 	gpg --batch --verify "$RABBITMQ_PATH.tar.xz.asc" "$RABBITMQ_PATH.tar.xz"; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		mkdir -p "$RABBITMQ_HOME"; 	tar --extract --file "$RABBITMQ_PATH.tar.xz" --directory "$RABBITMQ_HOME" --strip-components 1; 	rm -rf "$RABBITMQ_PATH"*; 	grep -qE '^SYS_PREFIX=\$\{RABBITMQ_HOME\}$' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	sed -i 's/^SYS_PREFIX=.*$/SYS_PREFIX=/' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	grep -qE '^SYS_PREFIX=$' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	chown -R rabbitmq:rabbitmq "$RABBITMQ_HOME"; 		apk del --no-network .build-deps; 		[ ! -e "$RABBITMQ_DATA_DIR/.erlang.cookie" ]; 	su-exec rabbitmq rabbitmqctl help; 	su-exec rabbitmq rabbitmqctl list_ciphers; 	su-exec rabbitmq rabbitmq-plugins list; 	rm "$RABBITMQ_DATA_DIR/.erlang.cookie" # buildkit
# Mon, 14 Dec 2026 21:48:37 GMT
RUN su-exec rabbitmq rabbitmq-plugins enable --offline rabbitmq_prometheus # buildkit
# Mon, 14 Dec 2026 21:48:37 GMT
RUN ln -sf /opt/rabbitmq/plugins /plugins # buildkit
# Mon, 14 Dec 2026 21:48:37 GMT
ENV HOME=/var/lib/rabbitmq
# Mon, 14 Dec 2026 21:48:37 GMT
VOLUME [/var/lib/rabbitmq]
# Mon, 14 Dec 2026 21:48:37 GMT
ENV LANG=C.UTF-8 LANGUAGE=C.UTF-8 LC_ALL=C.UTF-8
# Mon, 14 Dec 2026 21:48:37 GMT
ENV RUNNING_UNDER_SYSTEMD=true
# Mon, 14 Dec 2026 21:48:37 GMT
COPY --chown=rabbitmq:rabbitmq 10-defaults.conf 20-management_agent.disable_metrics_collector.conf /etc/rabbitmq/conf.d/ # buildkit
# Mon, 14 Dec 2026 21:48:37 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:48:37 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 21:48:37 GMT
EXPOSE map[15691/tcp:{} 15692/tcp:{} 25672/tcp:{} 4369/tcp:{} 5671/tcp:{} 5672/tcp:{}]
# Mon, 14 Dec 2026 21:48:37 GMT
CMD ["rabbitmq-server"]
```

-	Layers:
	-	`sha256:916b0eb93fdee80c2fba4dbe91e5d1bec47c7d8424a3a15ad7f7526b3032a30b`  
		Last Modified: Fri, 04 Dec 2026 01:25:41 GMT  
		Size: 3.9 MB (3870084 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f66a381f90549718109de319e44f5d33030857ca7c1c4ef85c851eca6f48af07`  
		Last Modified: Mon, 14 Dec 2026 21:48:55 GMT  
		Size: 47.8 MB (47835747 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:00ad8db38fa891afb9595bf93b3357d8e52020d1379e45965916d8d8a863b1dc`  
		Last Modified: Mon, 14 Dec 2026 21:48:53 GMT  
		Size: 9.2 MB (9240044 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:254737aa0bbd046973b2428ceccf6066b090d2de4267d791d3a2331bca799bd8`  
		Last Modified: Mon, 14 Dec 2026 21:48:53 GMT  
		Size: 2.5 MB (2481268 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2926d7042ddc8c99fae7337e219a7e662a92702823c8689e9f5db83911070bb7`  
		Last Modified: Mon, 14 Dec 2026 21:48:54 GMT  
		Size: 27.1 MB (27131201 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e5c3742bc29e145ff5394096c7b8a7b81c6b8473406e5800590b8b48dd1b377e`  
		Last Modified: Mon, 14 Dec 2026 21:48:54 GMT  
		Size: 191.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:738429f017e73f747cba34187218ca9cb3d41287ebc24991a872794e7f87bec0`  
		Last Modified: Mon, 14 Dec 2026 21:48:55 GMT  
		Size: 109.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2b0f9c244c2ac2d33f3d4188422cc8ad7343740f4fb415b8da91cd91d019e0b`  
		Last Modified: Mon, 14 Dec 2026 21:48:55 GMT  
		Size: 617.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b995c6d463515f6f3a2450be5c152b466f87e431b7cbc6309cf8aa872b077aa2`  
		Last Modified: Mon, 14 Dec 2026 21:48:56 GMT  
		Size: 827.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rabbitmq:4-alpine` - unknown; unknown

```console
$ docker pull rabbitmq@sha256:2c83931ed8affeca9b8aeb319fc55ae9296ee75a780c13ebc5aa9a692975fcf8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.0 MB (7034818 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:52a3ef9950ea665e765ff01e9f343e2e6f3b7ab5e4783743e0591d24b390216c`

```dockerfile
```

-	Layers:
	-	`sha256:d54eb13d728e9f2c1a9c679c0a2a2867962edf596b001e88f9daffd7674c2c56`  
		Last Modified: Mon, 14 Dec 2026 21:48:53 GMT  
		Size: 676.4 KB (676416 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3085b5f5173a0b4dc2fe83fe75c9e6f5c4ba805c2853f57f4d86e9abab684975`  
		Last Modified: Mon, 14 Dec 2026 21:48:53 GMT  
		Size: 3.2 MB (3225232 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fbcab9a4c42e16fc49c090887c6aaeb3512f119ceceb0de66f05186168f48de4`  
		Last Modified: Mon, 14 Dec 2026 21:48:53 GMT  
		Size: 3.1 MB (3072881 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:60ab150df3bc0ea052be528f3feb851bfca5513c70e01ccafbd8c768b1d91f6c`  
		Last Modified: Mon, 14 Dec 2026 21:48:53 GMT  
		Size: 60.3 KB (60289 bytes)  
		MIME: application/vnd.in-toto+json

### `rabbitmq:4-alpine` - linux; arm variant v6

```console
$ docker pull rabbitmq@sha256:1e70a4495e2a17a84c5a65c65eb059ccf3443ec21a92bc776b2bcd6e13a86703
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **78.6 MB (78565293 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e3d8590ff643e84df0233f73805dec1ac3bfe493691ce9f0c52b4b7a91ad82cb`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["rabbitmq-server"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:38 GMT
ADD alpine-minirootfs-3.25.0-armhf.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:38 GMT
CMD ["/bin/sh"]
# Mon, 14 Dec 2026 21:44:26 GMT
ENV ERLANG_INSTALL_PATH_PREFIX=/opt/erlang
# Mon, 14 Dec 2026 21:44:26 GMT
ENV OPENSSL_INSTALL_PATH_PREFIX=/opt/openssl
# Mon, 14 Dec 2026 21:44:26 GMT
COPY /opt/erlang /opt/erlang # buildkit
# Mon, 14 Dec 2026 21:44:26 GMT
COPY /opt/openssl /opt/openssl # buildkit
# Mon, 14 Dec 2026 21:44:26 GMT
ENV PATH=/opt/erlang/bin:/opt/openssl/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 14 Dec 2026 21:44:26 GMT
ENV RABBITMQ_DATA_DIR=/var/lib/rabbitmq
# Mon, 14 Dec 2026 21:44:29 GMT
RUN set -eux; 	ln -vsf /etc/ssl/certs /etc/ssl/private "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl"; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive $ERLANG_INSTALL_PATH_PREFIX $OPENSSL_INSTALL_PATH_PREFIX 			| tr ',' '\n' 			| sort -u 			| grep -v '^$\|lib\(crypto\|ssl\)' 			| awk 'system("test -e /usr/local/lib/" $1) == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-cache --virtual .otp-run-deps $runDeps; 		sed -i.ORIG -e "/\.include.*fips/ s!.*!.include $OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/fipsmodule.cnf!" 		-e '/# fips =/s/.*/fips = fips_sect/' "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/openssl.cnf"; 	sed -i.ORIG -e '/^activate/s/^/#/' "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/fipsmodule.cnf"; 	[ "$(command -v openssl)" = "$OPENSSL_INSTALL_PATH_PREFIX/bin/openssl" ]; 	openssl version; 	openssl version -d; 		erl -noshell -eval 'ok = crypto:start(), ok = io:format("~p~n~n~p~n~n", [crypto:supports(), ssl:versions()]), init:stop().'; 		addgroup -g 101 -S rabbitmq; 	adduser -u 100 -S -h "$RABBITMQ_DATA_DIR" -G rabbitmq rabbitmq; 	mkdir -p "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	chown -fR rabbitmq:rabbitmq "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	chmod 1777 "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	ln -sf "$RABBITMQ_DATA_DIR/.erlang.cookie" /root/.erlang.cookie; 		apk add --no-cache 		'su-exec>=0.2' 		bash 		procps 		tzdata # buildkit
# Mon, 14 Dec 2026 21:44:29 GMT
ENV RABBITMQ_VERSION=4.4.2
# Mon, 14 Dec 2026 21:44:29 GMT
ENV RABBITMQ_PGP_KEY_ID=0x0A9AF2115F4687BD29803A206B73A36E6026DFCA
# Mon, 14 Dec 2026 21:44:29 GMT
ENV RABBITMQ_HOME=/opt/rabbitmq
# Mon, 14 Dec 2026 21:44:29 GMT
ENV PATH=/opt/rabbitmq/sbin:/opt/erlang/bin:/opt/openssl/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 14 Dec 2026 21:44:38 GMT
RUN set -eux; 	mkdir -p /usr/local/src; 		apk add --no-cache --virtual .build-deps 		gnupg 		xz 	; 		RABBITMQ_SOURCE_URL="https://github.com/rabbitmq/rabbitmq-server/releases/download/v$RABBITMQ_VERSION/rabbitmq-server-generic-unix-latest-toolchain-$RABBITMQ_VERSION.tar.xz"; 	RABBITMQ_PATH="/usr/local/src/rabbitmq-$RABBITMQ_VERSION"; 		wget --output-document "$RABBITMQ_PATH.tar.xz.asc" "$RABBITMQ_SOURCE_URL.asc"; 	wget --output-document "$RABBITMQ_PATH.tar.xz" "$RABBITMQ_SOURCE_URL"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$RABBITMQ_PGP_KEY_ID"; 	gpg --batch --verify "$RABBITMQ_PATH.tar.xz.asc" "$RABBITMQ_PATH.tar.xz"; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		mkdir -p "$RABBITMQ_HOME"; 	tar --extract --file "$RABBITMQ_PATH.tar.xz" --directory "$RABBITMQ_HOME" --strip-components 1; 	rm -rf "$RABBITMQ_PATH"*; 	grep -qE '^SYS_PREFIX=\$\{RABBITMQ_HOME\}$' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	sed -i 's/^SYS_PREFIX=.*$/SYS_PREFIX=/' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	grep -qE '^SYS_PREFIX=$' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	chown -R rabbitmq:rabbitmq "$RABBITMQ_HOME"; 		apk del --no-network .build-deps; 		[ ! -e "$RABBITMQ_DATA_DIR/.erlang.cookie" ]; 	su-exec rabbitmq rabbitmqctl help; 	su-exec rabbitmq rabbitmqctl list_ciphers; 	su-exec rabbitmq rabbitmq-plugins list; 	rm "$RABBITMQ_DATA_DIR/.erlang.cookie" # buildkit
# Mon, 14 Dec 2026 21:44:40 GMT
RUN su-exec rabbitmq rabbitmq-plugins enable --offline rabbitmq_prometheus # buildkit
# Mon, 14 Dec 2026 21:44:40 GMT
RUN ln -sf /opt/rabbitmq/plugins /plugins # buildkit
# Mon, 14 Dec 2026 21:44:40 GMT
ENV HOME=/var/lib/rabbitmq
# Mon, 14 Dec 2026 21:44:40 GMT
VOLUME [/var/lib/rabbitmq]
# Mon, 14 Dec 2026 21:44:40 GMT
ENV LANG=C.UTF-8 LANGUAGE=C.UTF-8 LC_ALL=C.UTF-8
# Mon, 14 Dec 2026 21:44:40 GMT
ENV RUNNING_UNDER_SYSTEMD=true
# Mon, 14 Dec 2026 21:44:40 GMT
COPY --chown=rabbitmq:rabbitmq 10-defaults.conf 20-management_agent.disable_metrics_collector.conf /etc/rabbitmq/conf.d/ # buildkit
# Mon, 14 Dec 2026 21:44:40 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:44:40 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 21:44:40 GMT
EXPOSE map[15691/tcp:{} 15692/tcp:{} 25672/tcp:{} 4369/tcp:{} 5671/tcp:{} 5672/tcp:{}]
# Mon, 14 Dec 2026 21:44:40 GMT
CMD ["rabbitmq-server"]
```

-	Layers:
	-	`sha256:7826fd8f57d624bd9b2c5e0fc03978dd2a7b652f7faa676b6e31f9c9e5e50bc8`  
		Last Modified: Fri, 04 Dec 2026 01:22:42 GMT  
		Size: 3.6 MB (3578204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5c7efe5e0485471d54468ee79c9d21a8035b10e58c260d0fb35444e6363cf11b`  
		Last Modified: Mon, 14 Dec 2026 21:44:48 GMT  
		Size: 38.5 MB (38519931 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e400e19e45bdd37411b066d843db3c8cc4a034474a34131213b0dffa79e61cf`  
		Last Modified: Mon, 14 Dec 2026 21:44:47 GMT  
		Size: 7.9 MB (7894803 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e414c94cbe4f335eca749e1a05e02edc583921dc64dc97e87a630d5843bf9bda`  
		Last Modified: Mon, 14 Dec 2026 21:44:47 GMT  
		Size: 1.4 MB (1439349 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ce3d431e454369a17637e4be28d3b582e0f29736154ba38953f1ffbc5ba47c6`  
		Last Modified: Mon, 14 Dec 2026 21:44:48 GMT  
		Size: 27.1 MB (27131262 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:90d38763050d3f5464c5ff1d1d288b5b64510c0e494774d84ba7b25ab63c1327`  
		Last Modified: Mon, 14 Dec 2026 21:44:48 GMT  
		Size: 191.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:949444d3bc3373b39ce6ac4cf6ebdfa7f3afdf25e0b91f033436b13876798036`  
		Last Modified: Mon, 14 Dec 2026 21:44:48 GMT  
		Size: 109.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f5ebb9d2900872bd6cc46754dde60c4bde1c628c55e82c3549e7e2dfe70d2e0e`  
		Last Modified: Mon, 14 Dec 2026 21:44:49 GMT  
		Size: 614.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:476699ff5f49f6c3b99afa352b6bd68eade1da02cf8490aab59cfda56c53fa1f`  
		Last Modified: Mon, 14 Dec 2026 21:44:49 GMT  
		Size: 830.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rabbitmq:4-alpine` - unknown; unknown

```console
$ docker pull rabbitmq@sha256:c0de681af35fddc54ef0fccf46f3d1535d56220ae2cfcffe30ebd13cc6ebdf8d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **60.3 KB (60271 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:48d518a0e3873abfa745241332054dcd294cc2785bfa209c158190f48bf8fa93`

```dockerfile
```

-	Layers:
	-	`sha256:bff0d3789388d3e764b0bfccf8b6d1e1faff5d3ad409165c8a0f0b2d64b1ced6`  
		Last Modified: Mon, 14 Dec 2026 21:44:47 GMT  
		Size: 60.3 KB (60271 bytes)  
		MIME: application/vnd.in-toto+json

### `rabbitmq:4-alpine` - linux; arm variant v7

```console
$ docker pull rabbitmq@sha256:749301182a7264d59da992e3bdbaba5d891c6da9f7d37e4c7925232bbe0b786c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **77.6 MB (77608278 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bf80d8c9dc285e5f4ca6a5f2ffb176ee1988ecb3c52fc00850caf9b27af8b88c`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["rabbitmq-server"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:24 GMT
ADD alpine-minirootfs-3.25.0-armv7.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:24 GMT
CMD ["/bin/sh"]
# Mon, 14 Dec 2026 21:46:58 GMT
ENV ERLANG_INSTALL_PATH_PREFIX=/opt/erlang
# Mon, 14 Dec 2026 21:46:58 GMT
ENV OPENSSL_INSTALL_PATH_PREFIX=/opt/openssl
# Mon, 14 Dec 2026 21:46:58 GMT
COPY /opt/erlang /opt/erlang # buildkit
# Mon, 14 Dec 2026 21:46:58 GMT
COPY /opt/openssl /opt/openssl # buildkit
# Mon, 14 Dec 2026 21:46:58 GMT
ENV PATH=/opt/erlang/bin:/opt/openssl/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 14 Dec 2026 21:46:58 GMT
ENV RABBITMQ_DATA_DIR=/var/lib/rabbitmq
# Mon, 14 Dec 2026 21:47:00 GMT
RUN set -eux; 	ln -vsf /etc/ssl/certs /etc/ssl/private "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl"; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive $ERLANG_INSTALL_PATH_PREFIX $OPENSSL_INSTALL_PATH_PREFIX 			| tr ',' '\n' 			| sort -u 			| grep -v '^$\|lib\(crypto\|ssl\)' 			| awk 'system("test -e /usr/local/lib/" $1) == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-cache --virtual .otp-run-deps $runDeps; 		sed -i.ORIG -e "/\.include.*fips/ s!.*!.include $OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/fipsmodule.cnf!" 		-e '/# fips =/s/.*/fips = fips_sect/' "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/openssl.cnf"; 	sed -i.ORIG -e '/^activate/s/^/#/' "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/fipsmodule.cnf"; 	[ "$(command -v openssl)" = "$OPENSSL_INSTALL_PATH_PREFIX/bin/openssl" ]; 	openssl version; 	openssl version -d; 		erl -noshell -eval 'ok = crypto:start(), ok = io:format("~p~n~n~p~n~n", [crypto:supports(), ssl:versions()]), init:stop().'; 		addgroup -g 101 -S rabbitmq; 	adduser -u 100 -S -h "$RABBITMQ_DATA_DIR" -G rabbitmq rabbitmq; 	mkdir -p "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	chown -fR rabbitmq:rabbitmq "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	chmod 1777 "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	ln -sf "$RABBITMQ_DATA_DIR/.erlang.cookie" /root/.erlang.cookie; 		apk add --no-cache 		'su-exec>=0.2' 		bash 		procps 		tzdata # buildkit
# Mon, 14 Dec 2026 21:47:00 GMT
ENV RABBITMQ_VERSION=4.4.2
# Mon, 14 Dec 2026 21:47:00 GMT
ENV RABBITMQ_PGP_KEY_ID=0x0A9AF2115F4687BD29803A206B73A36E6026DFCA
# Mon, 14 Dec 2026 21:47:00 GMT
ENV RABBITMQ_HOME=/opt/rabbitmq
# Mon, 14 Dec 2026 21:47:00 GMT
ENV PATH=/opt/rabbitmq/sbin:/opt/erlang/bin:/opt/openssl/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 14 Dec 2026 21:47:06 GMT
RUN set -eux; 	mkdir -p /usr/local/src; 		apk add --no-cache --virtual .build-deps 		gnupg 		xz 	; 		RABBITMQ_SOURCE_URL="https://github.com/rabbitmq/rabbitmq-server/releases/download/v$RABBITMQ_VERSION/rabbitmq-server-generic-unix-latest-toolchain-$RABBITMQ_VERSION.tar.xz"; 	RABBITMQ_PATH="/usr/local/src/rabbitmq-$RABBITMQ_VERSION"; 		wget --output-document "$RABBITMQ_PATH.tar.xz.asc" "$RABBITMQ_SOURCE_URL.asc"; 	wget --output-document "$RABBITMQ_PATH.tar.xz" "$RABBITMQ_SOURCE_URL"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$RABBITMQ_PGP_KEY_ID"; 	gpg --batch --verify "$RABBITMQ_PATH.tar.xz.asc" "$RABBITMQ_PATH.tar.xz"; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		mkdir -p "$RABBITMQ_HOME"; 	tar --extract --file "$RABBITMQ_PATH.tar.xz" --directory "$RABBITMQ_HOME" --strip-components 1; 	rm -rf "$RABBITMQ_PATH"*; 	grep -qE '^SYS_PREFIX=\$\{RABBITMQ_HOME\}$' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	sed -i 's/^SYS_PREFIX=.*$/SYS_PREFIX=/' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	grep -qE '^SYS_PREFIX=$' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	chown -R rabbitmq:rabbitmq "$RABBITMQ_HOME"; 		apk del --no-network .build-deps; 		[ ! -e "$RABBITMQ_DATA_DIR/.erlang.cookie" ]; 	su-exec rabbitmq rabbitmqctl help; 	su-exec rabbitmq rabbitmqctl list_ciphers; 	su-exec rabbitmq rabbitmq-plugins list; 	rm "$RABBITMQ_DATA_DIR/.erlang.cookie" # buildkit
# Mon, 14 Dec 2026 21:47:07 GMT
RUN su-exec rabbitmq rabbitmq-plugins enable --offline rabbitmq_prometheus # buildkit
# Mon, 14 Dec 2026 21:47:07 GMT
RUN ln -sf /opt/rabbitmq/plugins /plugins # buildkit
# Mon, 14 Dec 2026 21:47:07 GMT
ENV HOME=/var/lib/rabbitmq
# Mon, 14 Dec 2026 21:47:07 GMT
VOLUME [/var/lib/rabbitmq]
# Mon, 14 Dec 2026 21:47:07 GMT
ENV LANG=C.UTF-8 LANGUAGE=C.UTF-8 LC_ALL=C.UTF-8
# Mon, 14 Dec 2026 21:47:07 GMT
ENV RUNNING_UNDER_SYSTEMD=true
# Mon, 14 Dec 2026 21:47:07 GMT
COPY --chown=rabbitmq:rabbitmq 10-defaults.conf 20-management_agent.disable_metrics_collector.conf /etc/rabbitmq/conf.d/ # buildkit
# Mon, 14 Dec 2026 21:47:07 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:47:07 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 21:47:07 GMT
EXPOSE map[15691/tcp:{} 15692/tcp:{} 25672/tcp:{} 4369/tcp:{} 5671/tcp:{} 5672/tcp:{}]
# Mon, 14 Dec 2026 21:47:07 GMT
CMD ["rabbitmq-server"]
```

-	Layers:
	-	`sha256:b03a6a637b37a567a0d97c6b3fed751c70b3c6dc182c96db1d99698bafa93463`  
		Last Modified: Fri, 04 Dec 2026 01:22:30 GMT  
		Size: 3.3 MB (3285517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:284fbe5b09de631e67fd9d52e9890aad9437e09361007c4ddc000036e1455819`  
		Last Modified: Mon, 14 Dec 2026 21:47:24 GMT  
		Size: 38.4 MB (38386414 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7d1d7426c5c2f52fd4bd3c4c3c18e64f00f7749a4d4dba6477aeaeb3f7a19c46`  
		Last Modified: Mon, 14 Dec 2026 21:47:23 GMT  
		Size: 7.5 MB (7474770 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d37e8c9d635859ef9e2fadda9853989ab5e675e09cdab34ef35fc315a9c44fc4`  
		Last Modified: Mon, 14 Dec 2026 21:47:22 GMT  
		Size: 1.3 MB (1329245 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:587129fee728a8ef506f2ad4b53da70ad2e4f421ac9c6b427b286060c2253aa7`  
		Last Modified: Mon, 14 Dec 2026 21:47:23 GMT  
		Size: 27.1 MB (27130586 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:065246c806861a9537379038783e7b8b064e4b3dde9325fd15009b2f4d0978de`  
		Last Modified: Mon, 14 Dec 2026 21:47:23 GMT  
		Size: 192.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bfe86f3ebf5257c1abd10514db563190ade62fbc9124fc8970b024067f0c8821`  
		Last Modified: Mon, 14 Dec 2026 21:47:24 GMT  
		Size: 109.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc482951f08cc9232a0b000c6a769fc2ed85137f1737fb231fa3956321eefb74`  
		Last Modified: Mon, 14 Dec 2026 21:47:24 GMT  
		Size: 616.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:74af0a3d5d7b8d1d975c69a4efd3f6451377605e56a315cc3be5251e47c89fc2`  
		Last Modified: Mon, 14 Dec 2026 21:47:25 GMT  
		Size: 829.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rabbitmq:4-alpine` - unknown; unknown

```console
$ docker pull rabbitmq@sha256:1f875b1dc67970b70b51b26c47ea1d6b100ffc8f664805049d2d75377bfd53c3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.8 MB (6764581 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:be8e128269a0c2cc9ce7c723f27d75b724f3c4dbf6d30b4df2b0bbbfeb0ab8de`

```dockerfile
```

-	Layers:
	-	`sha256:71d6e51369e8891b5d271c82a98cc9c956d8683cd2dc47a86e7cfad4e3f9385a`  
		Last Modified: Mon, 14 Dec 2026 21:47:22 GMT  
		Size: 674.5 KB (674547 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e20c5842673ba5efd04a3e0f2cdd5970a5367257fcba7ab50d71233760e7cb5b`  
		Last Modified: Mon, 14 Dec 2026 21:47:22 GMT  
		Size: 3.1 MB (3091611 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a318f0b8cb16a58cab4a8197c16fa036cfd410ee78aca4b5aaee9909f49b43d6`  
		Last Modified: Mon, 14 Dec 2026 21:47:22 GMT  
		Size: 2.9 MB (2937937 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7392d89de5fdd0a8500f912581774b96816a11e88697145e97daefdfc6b4b9d2`  
		Last Modified: Mon, 14 Dec 2026 21:47:22 GMT  
		Size: 60.5 KB (60486 bytes)  
		MIME: application/vnd.in-toto+json

### `rabbitmq:4-alpine` - linux; arm64 variant v8

```console
$ docker pull rabbitmq@sha256:b8158aa77f15e9fc0cd7e6c380edc2ed3694f275d85214cdf2563f8bed3f7525
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **90.0 MB (89971572 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:682091a7df431c72d41a2c339ca7c11c83718b3bf46dfea799e473e1e4276f5f`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["rabbitmq-server"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 03:01:53 GMT
ENV ERLANG_INSTALL_PATH_PREFIX=/opt/erlang
# Wed, 16 Dec 2026 03:01:53 GMT
ENV OPENSSL_INSTALL_PATH_PREFIX=/opt/openssl
# Wed, 16 Dec 2026 03:01:53 GMT
COPY /opt/erlang /opt/erlang # buildkit
# Wed, 16 Dec 2026 03:01:54 GMT
COPY /opt/openssl /opt/openssl # buildkit
# Wed, 16 Dec 2026 03:01:54 GMT
ENV PATH=/opt/erlang/bin:/opt/openssl/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 03:01:54 GMT
ENV RABBITMQ_DATA_DIR=/var/lib/rabbitmq
# Wed, 16 Dec 2026 03:01:55 GMT
RUN set -eux; 	ln -vsf /etc/ssl/certs /etc/ssl/private "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl"; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive $ERLANG_INSTALL_PATH_PREFIX $OPENSSL_INSTALL_PATH_PREFIX 			| tr ',' '\n' 			| sort -u 			| grep -v '^$\|lib\(crypto\|ssl\)' 			| awk 'system("test -e /usr/local/lib/" $1) == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-cache --virtual .otp-run-deps $runDeps; 		sed -i.ORIG -e "/\.include.*fips/ s!.*!.include $OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/fipsmodule.cnf!" 		-e '/# fips =/s/.*/fips = fips_sect/' "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/openssl.cnf"; 	sed -i.ORIG -e '/^activate/s/^/#/' "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/fipsmodule.cnf"; 	[ "$(command -v openssl)" = "$OPENSSL_INSTALL_PATH_PREFIX/bin/openssl" ]; 	openssl version; 	openssl version -d; 		erl -noshell -eval 'ok = crypto:start(), ok = io:format("~p~n~n~p~n~n", [crypto:supports(), ssl:versions()]), init:stop().'; 		addgroup -g 101 -S rabbitmq; 	adduser -u 100 -S -h "$RABBITMQ_DATA_DIR" -G rabbitmq rabbitmq; 	mkdir -p "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	chown -fR rabbitmq:rabbitmq "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	chmod 1777 "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	ln -sf "$RABBITMQ_DATA_DIR/.erlang.cookie" /root/.erlang.cookie; 		apk add --no-cache 		'su-exec>=0.2' 		bash 		procps 		tzdata # buildkit
# Wed, 16 Dec 2026 03:01:55 GMT
ENV RABBITMQ_VERSION=4.4.2
# Wed, 16 Dec 2026 03:01:55 GMT
ENV RABBITMQ_PGP_KEY_ID=0x0A9AF2115F4687BD29803A206B73A36E6026DFCA
# Wed, 16 Dec 2026 03:01:55 GMT
ENV RABBITMQ_HOME=/opt/rabbitmq
# Wed, 16 Dec 2026 03:01:55 GMT
ENV PATH=/opt/rabbitmq/sbin:/opt/erlang/bin:/opt/openssl/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 03:02:02 GMT
RUN set -eux; 	mkdir -p /usr/local/src; 		apk add --no-cache --virtual .build-deps 		gnupg 		xz 	; 		RABBITMQ_SOURCE_URL="https://github.com/rabbitmq/rabbitmq-server/releases/download/v$RABBITMQ_VERSION/rabbitmq-server-generic-unix-latest-toolchain-$RABBITMQ_VERSION.tar.xz"; 	RABBITMQ_PATH="/usr/local/src/rabbitmq-$RABBITMQ_VERSION"; 		wget --output-document "$RABBITMQ_PATH.tar.xz.asc" "$RABBITMQ_SOURCE_URL.asc"; 	wget --output-document "$RABBITMQ_PATH.tar.xz" "$RABBITMQ_SOURCE_URL"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$RABBITMQ_PGP_KEY_ID"; 	gpg --batch --verify "$RABBITMQ_PATH.tar.xz.asc" "$RABBITMQ_PATH.tar.xz"; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		mkdir -p "$RABBITMQ_HOME"; 	tar --extract --file "$RABBITMQ_PATH.tar.xz" --directory "$RABBITMQ_HOME" --strip-components 1; 	rm -rf "$RABBITMQ_PATH"*; 	grep -qE '^SYS_PREFIX=\$\{RABBITMQ_HOME\}$' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	sed -i 's/^SYS_PREFIX=.*$/SYS_PREFIX=/' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	grep -qE '^SYS_PREFIX=$' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	chown -R rabbitmq:rabbitmq "$RABBITMQ_HOME"; 		apk del --no-network .build-deps; 		[ ! -e "$RABBITMQ_DATA_DIR/.erlang.cookie" ]; 	su-exec rabbitmq rabbitmqctl help; 	su-exec rabbitmq rabbitmqctl list_ciphers; 	su-exec rabbitmq rabbitmq-plugins list; 	rm "$RABBITMQ_DATA_DIR/.erlang.cookie" # buildkit
# Wed, 16 Dec 2026 03:02:03 GMT
RUN su-exec rabbitmq rabbitmq-plugins enable --offline rabbitmq_prometheus # buildkit
# Wed, 16 Dec 2026 03:02:03 GMT
RUN ln -sf /opt/rabbitmq/plugins /plugins # buildkit
# Wed, 16 Dec 2026 03:02:03 GMT
ENV HOME=/var/lib/rabbitmq
# Wed, 16 Dec 2026 03:02:03 GMT
VOLUME [/var/lib/rabbitmq]
# Wed, 16 Dec 2026 03:02:03 GMT
ENV LANG=C.UTF-8 LANGUAGE=C.UTF-8 LC_ALL=C.UTF-8
# Wed, 16 Dec 2026 03:02:03 GMT
ENV RUNNING_UNDER_SYSTEMD=true
# Wed, 16 Dec 2026 03:02:03 GMT
COPY --chown=rabbitmq:rabbitmq 10-defaults.conf 20-management_agent.disable_metrics_collector.conf /etc/rabbitmq/conf.d/ # buildkit
# Wed, 16 Dec 2026 03:02:03 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 03:02:03 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 03:02:03 GMT
EXPOSE map[15691/tcp:{} 15692/tcp:{} 25672/tcp:{} 4369/tcp:{} 5671/tcp:{} 5672/tcp:{}]
# Wed, 16 Dec 2026 03:02:03 GMT
CMD ["rabbitmq-server"]
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:afd41c2443ce6333ad70ad063d1d551b6e8a01957a51890d2563ddcd9ae61c0d`  
		Last Modified: Wed, 16 Dec 2026 03:03:27 GMT  
		Size: 46.1 MB (46066743 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d73326ed691b036b2731733cb9a155f39879527bf5118631c1d4e40a5c9641ac`  
		Last Modified: Wed, 16 Dec 2026 03:03:26 GMT  
		Size: 10.0 MB (10034957 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a1bf8795d49a7f4af9f8999a79156d23d0d9a62c07455ab7b6dc9395e8e48786`  
		Last Modified: Wed, 16 Dec 2026 03:03:26 GMT  
		Size: 2.5 MB (2527601 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a6a4fec9cf558d62567cb8cf62ec3d82a112a5a34b22c1b14157819ae56b65e2`  
		Last Modified: Wed, 16 Dec 2026 03:03:27 GMT  
		Size: 27.1 MB (27131311 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ab15877d2f49aee39fb568b29ad064114957604bc990738687665a2809c08c9`  
		Last Modified: Wed, 16 Dec 2026 03:03:27 GMT  
		Size: 193.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6650d50d63d0d850a0d2d0c8cbdffd6c32e5ca704a7c71ea1ec802d5231bfb7`  
		Last Modified: Wed, 16 Dec 2026 03:03:27 GMT  
		Size: 109.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4985e601689a5bb4f16d76a7b9a801b549d356a89bc375d7a8a23f115d9b389d`  
		Last Modified: Wed, 16 Dec 2026 03:03:28 GMT  
		Size: 617.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:88d08c867a7d197b452d173574e9780003a44f71350dfb36fc5140915e4eaaae`  
		Last Modified: Wed, 16 Dec 2026 03:03:29 GMT  
		Size: 829.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rabbitmq:4-alpine` - unknown; unknown

```console
$ docker pull rabbitmq@sha256:cbfd7c953c0d84a3d388a57f826f5d8f5f82b43b456f762e5b5d8de9515b19f5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.2 MB (7249987 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:92376f03772ceecff306c90f1f685386eaa5232d1c7fd515c464749011b81c0f`

```dockerfile
```

-	Layers:
	-	`sha256:e3d6eefd9549b6ca416496942413e74f30c683791331447bda34e32d3507f305`  
		Last Modified: Wed, 16 Dec 2026 03:03:26 GMT  
		Size: 693.2 KB (693157 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0a74f75ee05d6eadd96aee39ac802d3fd2a8381769f5f92003b146bc76e151c6`  
		Last Modified: Wed, 16 Dec 2026 03:03:26 GMT  
		Size: 3.3 MB (3341691 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6e089320a0427e4c221f95269c3556ff0c796776f9eeddc30f3c9e4e5f258af8`  
		Last Modified: Wed, 16 Dec 2026 03:03:26 GMT  
		Size: 3.2 MB (3154604 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9041f02eec0eae17ac9b9ff68482eb9b13095129cb36fac5ae58765e88ee7ce4`  
		Last Modified: Wed, 16 Dec 2026 03:03:25 GMT  
		Size: 60.5 KB (60535 bytes)  
		MIME: application/vnd.in-toto+json

### `rabbitmq:4-alpine` - linux; 386

```console
$ docker pull rabbitmq@sha256:df85081cb69d413da3054d38092629fb09e356b240e7ce4648d0e52c5b6cf388
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **80.1 MB (80120346 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:36d4e8d9bd1b7553937958d214030394c57382ebb16addc9d0aa4197aac42632`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["rabbitmq-server"]`

```dockerfile
# Wed, 16 Dec 2026 01:12:37 GMT
ADD alpine-minirootfs-3.25.1-x86.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:12:37 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 01:35:28 GMT
ENV ERLANG_INSTALL_PATH_PREFIX=/opt/erlang
# Wed, 16 Dec 2026 01:35:28 GMT
ENV OPENSSL_INSTALL_PATH_PREFIX=/opt/openssl
# Wed, 16 Dec 2026 01:35:28 GMT
COPY /opt/erlang /opt/erlang # buildkit
# Wed, 16 Dec 2026 01:35:28 GMT
COPY /opt/openssl /opt/openssl # buildkit
# Wed, 16 Dec 2026 01:35:28 GMT
ENV PATH=/opt/erlang/bin:/opt/openssl/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 01:35:28 GMT
ENV RABBITMQ_DATA_DIR=/var/lib/rabbitmq
# Wed, 16 Dec 2026 01:35:29 GMT
RUN set -eux; 	ln -vsf /etc/ssl/certs /etc/ssl/private "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl"; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive $ERLANG_INSTALL_PATH_PREFIX $OPENSSL_INSTALL_PATH_PREFIX 			| tr ',' '\n' 			| sort -u 			| grep -v '^$\|lib\(crypto\|ssl\)' 			| awk 'system("test -e /usr/local/lib/" $1) == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-cache --virtual .otp-run-deps $runDeps; 		sed -i.ORIG -e "/\.include.*fips/ s!.*!.include $OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/fipsmodule.cnf!" 		-e '/# fips =/s/.*/fips = fips_sect/' "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/openssl.cnf"; 	sed -i.ORIG -e '/^activate/s/^/#/' "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/fipsmodule.cnf"; 	[ "$(command -v openssl)" = "$OPENSSL_INSTALL_PATH_PREFIX/bin/openssl" ]; 	openssl version; 	openssl version -d; 		erl -noshell -eval 'ok = crypto:start(), ok = io:format("~p~n~n~p~n~n", [crypto:supports(), ssl:versions()]), init:stop().'; 		addgroup -g 101 -S rabbitmq; 	adduser -u 100 -S -h "$RABBITMQ_DATA_DIR" -G rabbitmq rabbitmq; 	mkdir -p "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	chown -fR rabbitmq:rabbitmq "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	chmod 1777 "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	ln -sf "$RABBITMQ_DATA_DIR/.erlang.cookie" /root/.erlang.cookie; 		apk add --no-cache 		'su-exec>=0.2' 		bash 		procps 		tzdata # buildkit
# Wed, 16 Dec 2026 01:35:29 GMT
ENV RABBITMQ_VERSION=4.4.2
# Wed, 16 Dec 2026 01:35:29 GMT
ENV RABBITMQ_PGP_KEY_ID=0x0A9AF2115F4687BD29803A206B73A36E6026DFCA
# Wed, 16 Dec 2026 01:35:29 GMT
ENV RABBITMQ_HOME=/opt/rabbitmq
# Wed, 16 Dec 2026 01:35:29 GMT
ENV PATH=/opt/rabbitmq/sbin:/opt/erlang/bin:/opt/openssl/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 01:35:36 GMT
RUN set -eux; 	mkdir -p /usr/local/src; 		apk add --no-cache --virtual .build-deps 		gnupg 		xz 	; 		RABBITMQ_SOURCE_URL="https://github.com/rabbitmq/rabbitmq-server/releases/download/v$RABBITMQ_VERSION/rabbitmq-server-generic-unix-latest-toolchain-$RABBITMQ_VERSION.tar.xz"; 	RABBITMQ_PATH="/usr/local/src/rabbitmq-$RABBITMQ_VERSION"; 		wget --output-document "$RABBITMQ_PATH.tar.xz.asc" "$RABBITMQ_SOURCE_URL.asc"; 	wget --output-document "$RABBITMQ_PATH.tar.xz" "$RABBITMQ_SOURCE_URL"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$RABBITMQ_PGP_KEY_ID"; 	gpg --batch --verify "$RABBITMQ_PATH.tar.xz.asc" "$RABBITMQ_PATH.tar.xz"; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		mkdir -p "$RABBITMQ_HOME"; 	tar --extract --file "$RABBITMQ_PATH.tar.xz" --directory "$RABBITMQ_HOME" --strip-components 1; 	rm -rf "$RABBITMQ_PATH"*; 	grep -qE '^SYS_PREFIX=\$\{RABBITMQ_HOME\}$' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	sed -i 's/^SYS_PREFIX=.*$/SYS_PREFIX=/' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	grep -qE '^SYS_PREFIX=$' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	chown -R rabbitmq:rabbitmq "$RABBITMQ_HOME"; 		apk del --no-network .build-deps; 		[ ! -e "$RABBITMQ_DATA_DIR/.erlang.cookie" ]; 	su-exec rabbitmq rabbitmqctl help; 	su-exec rabbitmq rabbitmqctl list_ciphers; 	su-exec rabbitmq rabbitmq-plugins list; 	rm "$RABBITMQ_DATA_DIR/.erlang.cookie" # buildkit
# Wed, 16 Dec 2026 01:35:37 GMT
RUN su-exec rabbitmq rabbitmq-plugins enable --offline rabbitmq_prometheus # buildkit
# Wed, 16 Dec 2026 01:35:37 GMT
RUN ln -sf /opt/rabbitmq/plugins /plugins # buildkit
# Wed, 16 Dec 2026 01:35:37 GMT
ENV HOME=/var/lib/rabbitmq
# Wed, 16 Dec 2026 01:35:37 GMT
VOLUME [/var/lib/rabbitmq]
# Wed, 16 Dec 2026 01:35:37 GMT
ENV LANG=C.UTF-8 LANGUAGE=C.UTF-8 LC_ALL=C.UTF-8
# Wed, 16 Dec 2026 01:35:37 GMT
ENV RUNNING_UNDER_SYSTEMD=true
# Wed, 16 Dec 2026 01:35:37 GMT
COPY --chown=rabbitmq:rabbitmq 10-defaults.conf 20-management_agent.disable_metrics_collector.conf /etc/rabbitmq/conf.d/ # buildkit
# Wed, 16 Dec 2026 01:35:37 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 01:35:37 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 01:35:37 GMT
EXPOSE map[15691/tcp:{} 15692/tcp:{} 25672/tcp:{} 4369/tcp:{} 5671/tcp:{} 5672/tcp:{}]
# Wed, 16 Dec 2026 01:35:37 GMT
CMD ["rabbitmq-server"]
```

-	Layers:
	-	`sha256:8d55b18cae02c445238bb1368423f924a6b74b9e8568a68f85e1f460fa651d67`  
		Last Modified: Wed, 16 Dec 2026 01:12:42 GMT  
		Size: 3.7 MB (3696229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b2c165a467a7272a90bf124e4907853bc130decf1793324882923afb8c17bec4`  
		Last Modified: Wed, 16 Dec 2026 01:36:44 GMT  
		Size: 38.6 MB (38627987 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f014326319b7caa82b76ddfcf96a4737fb5a8c8f0593faf888e4a8e469eafff0`  
		Last Modified: Wed, 16 Dec 2026 01:36:43 GMT  
		Size: 9.2 MB (9236731 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:830f41a1989b8b609be1f99d2c6e49cb8d75feb43064c52b9584661a4d4a7202`  
		Last Modified: Wed, 16 Dec 2026 01:36:42 GMT  
		Size: 1.4 MB (1428189 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d8ac4cf47d47ebd5030f2a9b5c0089688b1d940735150b61b8b1fb86141a5339`  
		Last Modified: Wed, 16 Dec 2026 01:36:44 GMT  
		Size: 27.1 MB (27129463 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f44ee54499335385eaae5b8390ef1a7d1595c1471e05bddf92f6fe85a6dde04e`  
		Last Modified: Wed, 16 Dec 2026 01:36:44 GMT  
		Size: 193.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:153e9a094982a1d2378ff3399be5ad46214e2e1fe6dc3b39058a991ff04e942a`  
		Last Modified: Wed, 16 Dec 2026 01:36:44 GMT  
		Size: 109.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:622b2e5f8a6e07c24a167922c174772d0434ad649548613f9aec9d06daec6fb8`  
		Last Modified: Wed, 16 Dec 2026 01:36:45 GMT  
		Size: 616.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6a8637472256f6aa3df4b614284716674e2a14aed4f775bc0d9bcb03b8ceed90`  
		Last Modified: Wed, 16 Dec 2026 01:36:45 GMT  
		Size: 829.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rabbitmq:4-alpine` - unknown; unknown

```console
$ docker pull rabbitmq@sha256:06497d750190ba9cee44809f5ddcba8a39f6de7a22a01f4d5e4d435ea00dbc8a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.1 MB (7125880 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d80ef16ccee5ab11e5e44e2c217abc2a0c942d4c3a943386284e836708c79000`

```dockerfile
```

-	Layers:
	-	`sha256:90446ed791f940747c304d4e5a2ddf420684880aee357387af3d6042d39142e0`  
		Last Modified: Wed, 16 Dec 2026 01:36:42 GMT  
		Size: 686.7 KB (686737 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:62e114839e49d482772358dc7f6063c6c23641880e1a3ddbf590eecaaef65911`  
		Last Modified: Wed, 16 Dec 2026 01:36:43 GMT  
		Size: 3.3 MB (3282335 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c4b6506c1db20cb6653d771e51965d042550029f75cee79157eb0dda9cf9add4`  
		Last Modified: Wed, 16 Dec 2026 01:36:43 GMT  
		Size: 3.1 MB (3096569 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:985cdcc785a6e7ff626c1af9593123328f816f92bc0b7e2da5e56abd28ead82c`  
		Last Modified: Wed, 16 Dec 2026 01:36:42 GMT  
		Size: 60.2 KB (60239 bytes)  
		MIME: application/vnd.in-toto+json

### `rabbitmq:4-alpine` - linux; ppc64le

```console
$ docker pull rabbitmq@sha256:5d83293bc615680af56f8192303843d32c8e55da557082160e5b0d81647916fd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **81.7 MB (81694457 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7cf4ee5259df76a0789153a6d40af8f45364e0ebdb1e7d59a14e24ba87fe070c`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["rabbitmq-server"]`

```dockerfile
# Fri, 04 Dec 2026 01:46:28 GMT
ADD alpine-minirootfs-3.25.0-ppc64le.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:46:28 GMT
CMD ["/bin/sh"]
# Mon, 14 Dec 2026 22:05:41 GMT
ENV ERLANG_INSTALL_PATH_PREFIX=/opt/erlang
# Mon, 14 Dec 2026 22:05:41 GMT
ENV OPENSSL_INSTALL_PATH_PREFIX=/opt/openssl
# Mon, 14 Dec 2026 22:05:41 GMT
COPY /opt/erlang /opt/erlang # buildkit
# Mon, 14 Dec 2026 22:05:41 GMT
COPY /opt/openssl /opt/openssl # buildkit
# Mon, 14 Dec 2026 22:05:41 GMT
ENV PATH=/opt/erlang/bin:/opt/openssl/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 14 Dec 2026 22:05:41 GMT
ENV RABBITMQ_DATA_DIR=/var/lib/rabbitmq
# Mon, 14 Dec 2026 22:05:45 GMT
RUN set -eux; 	ln -vsf /etc/ssl/certs /etc/ssl/private "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl"; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive $ERLANG_INSTALL_PATH_PREFIX $OPENSSL_INSTALL_PATH_PREFIX 			| tr ',' '\n' 			| sort -u 			| grep -v '^$\|lib\(crypto\|ssl\)' 			| awk 'system("test -e /usr/local/lib/" $1) == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-cache --virtual .otp-run-deps $runDeps; 		sed -i.ORIG -e "/\.include.*fips/ s!.*!.include $OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/fipsmodule.cnf!" 		-e '/# fips =/s/.*/fips = fips_sect/' "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/openssl.cnf"; 	sed -i.ORIG -e '/^activate/s/^/#/' "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/fipsmodule.cnf"; 	[ "$(command -v openssl)" = "$OPENSSL_INSTALL_PATH_PREFIX/bin/openssl" ]; 	openssl version; 	openssl version -d; 		erl -noshell -eval 'ok = crypto:start(), ok = io:format("~p~n~n~p~n~n", [crypto:supports(), ssl:versions()]), init:stop().'; 		addgroup -g 101 -S rabbitmq; 	adduser -u 100 -S -h "$RABBITMQ_DATA_DIR" -G rabbitmq rabbitmq; 	mkdir -p "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	chown -fR rabbitmq:rabbitmq "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	chmod 1777 "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	ln -sf "$RABBITMQ_DATA_DIR/.erlang.cookie" /root/.erlang.cookie; 		apk add --no-cache 		'su-exec>=0.2' 		bash 		procps 		tzdata # buildkit
# Mon, 14 Dec 2026 22:05:45 GMT
ENV RABBITMQ_VERSION=4.4.2
# Mon, 14 Dec 2026 22:05:45 GMT
ENV RABBITMQ_PGP_KEY_ID=0x0A9AF2115F4687BD29803A206B73A36E6026DFCA
# Mon, 14 Dec 2026 22:05:45 GMT
ENV RABBITMQ_HOME=/opt/rabbitmq
# Mon, 14 Dec 2026 22:05:45 GMT
ENV PATH=/opt/rabbitmq/sbin:/opt/erlang/bin:/opt/openssl/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 14 Dec 2026 22:05:55 GMT
RUN set -eux; 	mkdir -p /usr/local/src; 		apk add --no-cache --virtual .build-deps 		gnupg 		xz 	; 		RABBITMQ_SOURCE_URL="https://github.com/rabbitmq/rabbitmq-server/releases/download/v$RABBITMQ_VERSION/rabbitmq-server-generic-unix-latest-toolchain-$RABBITMQ_VERSION.tar.xz"; 	RABBITMQ_PATH="/usr/local/src/rabbitmq-$RABBITMQ_VERSION"; 		wget --output-document "$RABBITMQ_PATH.tar.xz.asc" "$RABBITMQ_SOURCE_URL.asc"; 	wget --output-document "$RABBITMQ_PATH.tar.xz" "$RABBITMQ_SOURCE_URL"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$RABBITMQ_PGP_KEY_ID"; 	gpg --batch --verify "$RABBITMQ_PATH.tar.xz.asc" "$RABBITMQ_PATH.tar.xz"; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		mkdir -p "$RABBITMQ_HOME"; 	tar --extract --file "$RABBITMQ_PATH.tar.xz" --directory "$RABBITMQ_HOME" --strip-components 1; 	rm -rf "$RABBITMQ_PATH"*; 	grep -qE '^SYS_PREFIX=\$\{RABBITMQ_HOME\}$' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	sed -i 's/^SYS_PREFIX=.*$/SYS_PREFIX=/' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	grep -qE '^SYS_PREFIX=$' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	chown -R rabbitmq:rabbitmq "$RABBITMQ_HOME"; 		apk del --no-network .build-deps; 		[ ! -e "$RABBITMQ_DATA_DIR/.erlang.cookie" ]; 	su-exec rabbitmq rabbitmqctl help; 	su-exec rabbitmq rabbitmqctl list_ciphers; 	su-exec rabbitmq rabbitmq-plugins list; 	rm "$RABBITMQ_DATA_DIR/.erlang.cookie" # buildkit
# Mon, 14 Dec 2026 22:05:57 GMT
RUN su-exec rabbitmq rabbitmq-plugins enable --offline rabbitmq_prometheus # buildkit
# Mon, 14 Dec 2026 22:05:57 GMT
RUN ln -sf /opt/rabbitmq/plugins /plugins # buildkit
# Mon, 14 Dec 2026 22:05:57 GMT
ENV HOME=/var/lib/rabbitmq
# Mon, 14 Dec 2026 22:05:57 GMT
VOLUME [/var/lib/rabbitmq]
# Mon, 14 Dec 2026 22:05:57 GMT
ENV LANG=C.UTF-8 LANGUAGE=C.UTF-8 LC_ALL=C.UTF-8
# Mon, 14 Dec 2026 22:05:57 GMT
ENV RUNNING_UNDER_SYSTEMD=true
# Mon, 14 Dec 2026 22:05:57 GMT
COPY --chown=rabbitmq:rabbitmq 10-defaults.conf 20-management_agent.disable_metrics_collector.conf /etc/rabbitmq/conf.d/ # buildkit
# Mon, 14 Dec 2026 22:05:58 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 22:05:58 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 22:05:58 GMT
EXPOSE map[15691/tcp:{} 15692/tcp:{} 25672/tcp:{} 4369/tcp:{} 5671/tcp:{} 5672/tcp:{}]
# Mon, 14 Dec 2026 22:05:58 GMT
CMD ["rabbitmq-server"]
```

-	Layers:
	-	`sha256:27566861a3922d00c54c643ab0ecde690b5e51cfc5481300eed1d56fdbc4a6d9`  
		Last Modified: Fri, 04 Dec 2026 01:46:40 GMT  
		Size: 3.8 MB (3837217 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6844e98ea5d9fb1b6906fe857d390d11fb98b538a067f1b4ccc83fbe3d9ed5f2`  
		Last Modified: Mon, 14 Dec 2026 22:06:32 GMT  
		Size: 39.2 MB (39162289 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:03f2d7fe6b300bb8dff749f715a2bca3a04789461fa04fe0f6e63f96327d1cdb`  
		Last Modified: Mon, 14 Dec 2026 22:06:31 GMT  
		Size: 10.0 MB (10005365 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b4f217cf3a8a7f88e63f76c05ad5595f93d2ec214deb6523554516ee9cdd5a7d`  
		Last Modified: Mon, 14 Dec 2026 22:06:31 GMT  
		Size: 1.6 MB (1558462 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3008708bb162a70e83fa21d52a0df0dd7f76c4e4f2007898118173c02b57bd8c`  
		Last Modified: Mon, 14 Dec 2026 22:06:32 GMT  
		Size: 27.1 MB (27129377 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de2671e18d9e2c9238c2dbef62f9e72e0dee774b77509bbd4bd045553eb5ac36`  
		Last Modified: Mon, 14 Dec 2026 22:06:32 GMT  
		Size: 191.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8a1e3e3a052f300d94a49e93379cfb6a7ea30ca9278d2bb7ac9db95b3fe89de`  
		Last Modified: Mon, 14 Dec 2026 22:06:32 GMT  
		Size: 109.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:10b0c039865489cb60e2cdae9e668a28a687ebee79056af383605f4e6ee9d8d3`  
		Last Modified: Mon, 14 Dec 2026 22:06:33 GMT  
		Size: 618.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0184cd5dab6fa25eb3338f8abfeac788b3bb2c15e135b2e9e99769d5c965cca2`  
		Last Modified: Mon, 14 Dec 2026 22:06:33 GMT  
		Size: 829.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rabbitmq:4-alpine` - unknown; unknown

```console
$ docker pull rabbitmq@sha256:90c4af02a15c6dae95a76b70a297f3fc103d1f2a1560135ca2d0f5c3f46d41bb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.0 MB (7010303 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9d6ff60d0d2b88e1f33da9605c6ad49e8bb37f0126f8f040e336067caa9ae0f5`

```dockerfile
```

-	Layers:
	-	`sha256:01ba79e8db2bc760196e81e2d333cbadf69b4d5e3bcd9880ecd4d06b3723de05`  
		Last Modified: Mon, 14 Dec 2026 22:06:30 GMT  
		Size: 671.6 KB (671554 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2673d887afb83397d174de3e4cfcb4facade2362234cff291cd5a51cc1c46405`  
		Last Modified: Mon, 14 Dec 2026 22:06:31 GMT  
		Size: 3.2 MB (3216036 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c20014b50d87c6a306aa4575d7cc7351713d28d2b9326ed9e6ea88fbd5758b5d`  
		Last Modified: Mon, 14 Dec 2026 22:06:31 GMT  
		Size: 3.1 MB (3062356 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d84edc5e6792f79e171f29fd5feed048f279acea284eb25b4c575247a5a09624`  
		Last Modified: Mon, 14 Dec 2026 22:06:30 GMT  
		Size: 60.4 KB (60357 bytes)  
		MIME: application/vnd.in-toto+json

### `rabbitmq:4-alpine` - linux; riscv64

```console
$ docker pull rabbitmq@sha256:93f4bd7b5bee9925d6895ce0b1bb33cd6a336fe724e70296a668bff22982bd24
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **86.1 MB (86078924 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a86b387a6833b7ff11d650a630eec5467d28e74bdf51653371798f2c0308a70f`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["rabbitmq-server"]`

```dockerfile
# Fri, 04 Dec 2026 03:17:46 GMT
ADD alpine-minirootfs-3.25.0-riscv64.tar.gz / # buildkit
# Fri, 04 Dec 2026 03:17:46 GMT
CMD ["/bin/sh"]
# Sun, 13 Dec 2026 08:12:47 GMT
ENV ERLANG_INSTALL_PATH_PREFIX=/opt/erlang
# Sun, 13 Dec 2026 08:12:47 GMT
ENV OPENSSL_INSTALL_PATH_PREFIX=/opt/openssl
# Sun, 13 Dec 2026 08:12:47 GMT
COPY /opt/erlang /opt/erlang # buildkit
# Sun, 13 Dec 2026 08:12:48 GMT
COPY /opt/openssl /opt/openssl # buildkit
# Sun, 13 Dec 2026 08:12:48 GMT
ENV PATH=/opt/erlang/bin:/opt/openssl/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sun, 13 Dec 2026 08:12:48 GMT
ENV RABBITMQ_DATA_DIR=/var/lib/rabbitmq
# Sun, 13 Dec 2026 08:12:57 GMT
RUN set -eux; 	ln -vsf /etc/ssl/certs /etc/ssl/private "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl"; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive $ERLANG_INSTALL_PATH_PREFIX $OPENSSL_INSTALL_PATH_PREFIX 			| tr ',' '\n' 			| sort -u 			| grep -v '^$\|lib\(crypto\|ssl\)' 			| awk 'system("test -e /usr/local/lib/" $1) == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-cache --virtual .otp-run-deps $runDeps; 		sed -i.ORIG -e "/\.include.*fips/ s!.*!.include $OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/fipsmodule.cnf!" 		-e '/# fips =/s/.*/fips = fips_sect/' "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/openssl.cnf"; 	sed -i.ORIG -e '/^activate/s/^/#/' "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/fipsmodule.cnf"; 	[ "$(command -v openssl)" = "$OPENSSL_INSTALL_PATH_PREFIX/bin/openssl" ]; 	openssl version; 	openssl version -d; 		erl -noshell -eval 'ok = crypto:start(), ok = io:format("~p~n~n~p~n~n", [crypto:supports(), ssl:versions()]), init:stop().'; 		addgroup -g 101 -S rabbitmq; 	adduser -u 100 -S -h "$RABBITMQ_DATA_DIR" -G rabbitmq rabbitmq; 	mkdir -p "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	chown -fR rabbitmq:rabbitmq "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	chmod 1777 "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	ln -sf "$RABBITMQ_DATA_DIR/.erlang.cookie" /root/.erlang.cookie; 		apk add --no-cache 		'su-exec>=0.2' 		bash 		procps 		tzdata # buildkit
# Sun, 13 Dec 2026 08:12:57 GMT
ENV RABBITMQ_VERSION=4.4.2
# Sun, 13 Dec 2026 08:12:57 GMT
ENV RABBITMQ_PGP_KEY_ID=0x0A9AF2115F4687BD29803A206B73A36E6026DFCA
# Sun, 13 Dec 2026 08:12:57 GMT
ENV RABBITMQ_HOME=/opt/rabbitmq
# Sun, 13 Dec 2026 08:12:57 GMT
ENV PATH=/opt/rabbitmq/sbin:/opt/erlang/bin:/opt/openssl/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 15 Dec 2026 06:49:06 GMT
RUN set -eux; 	mkdir -p /usr/local/src; 		apk add --no-cache --virtual .build-deps 		gnupg 		xz 	; 		RABBITMQ_SOURCE_URL="https://github.com/rabbitmq/rabbitmq-server/releases/download/v$RABBITMQ_VERSION/rabbitmq-server-generic-unix-latest-toolchain-$RABBITMQ_VERSION.tar.xz"; 	RABBITMQ_PATH="/usr/local/src/rabbitmq-$RABBITMQ_VERSION"; 		wget --output-document "$RABBITMQ_PATH.tar.xz.asc" "$RABBITMQ_SOURCE_URL.asc"; 	wget --output-document "$RABBITMQ_PATH.tar.xz" "$RABBITMQ_SOURCE_URL"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$RABBITMQ_PGP_KEY_ID"; 	gpg --batch --verify "$RABBITMQ_PATH.tar.xz.asc" "$RABBITMQ_PATH.tar.xz"; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		mkdir -p "$RABBITMQ_HOME"; 	tar --extract --file "$RABBITMQ_PATH.tar.xz" --directory "$RABBITMQ_HOME" --strip-components 1; 	rm -rf "$RABBITMQ_PATH"*; 	grep -qE '^SYS_PREFIX=\$\{RABBITMQ_HOME\}$' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	sed -i 's/^SYS_PREFIX=.*$/SYS_PREFIX=/' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	grep -qE '^SYS_PREFIX=$' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	chown -R rabbitmq:rabbitmq "$RABBITMQ_HOME"; 		apk del --no-network .build-deps; 		[ ! -e "$RABBITMQ_DATA_DIR/.erlang.cookie" ]; 	su-exec rabbitmq rabbitmqctl help; 	su-exec rabbitmq rabbitmqctl list_ciphers; 	su-exec rabbitmq rabbitmq-plugins list; 	rm "$RABBITMQ_DATA_DIR/.erlang.cookie" # buildkit
# Tue, 15 Dec 2026 06:49:15 GMT
RUN su-exec rabbitmq rabbitmq-plugins enable --offline rabbitmq_prometheus # buildkit
# Tue, 15 Dec 2026 06:49:16 GMT
RUN ln -sf /opt/rabbitmq/plugins /plugins # buildkit
# Tue, 15 Dec 2026 06:49:16 GMT
ENV HOME=/var/lib/rabbitmq
# Tue, 15 Dec 2026 06:49:16 GMT
VOLUME [/var/lib/rabbitmq]
# Tue, 15 Dec 2026 06:49:16 GMT
ENV LANG=C.UTF-8 LANGUAGE=C.UTF-8 LC_ALL=C.UTF-8
# Tue, 15 Dec 2026 06:49:16 GMT
ENV RUNNING_UNDER_SYSTEMD=true
# Tue, 15 Dec 2026 06:49:16 GMT
COPY --chown=rabbitmq:rabbitmq 10-defaults.conf 20-management_agent.disable_metrics_collector.conf /etc/rabbitmq/conf.d/ # buildkit
# Tue, 15 Dec 2026 06:49:16 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 15 Dec 2026 06:49:16 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 06:49:16 GMT
EXPOSE map[15691/tcp:{} 15692/tcp:{} 25672/tcp:{} 4369/tcp:{} 5671/tcp:{} 5672/tcp:{}]
# Tue, 15 Dec 2026 06:49:16 GMT
CMD ["rabbitmq-server"]
```

-	Layers:
	-	`sha256:0d1701ffbb80f163afe2631dd823ed5785e7db0144464aaf85b3838326ae8d5b`  
		Last Modified: Fri, 04 Dec 2026 03:18:21 GMT  
		Size: 3.6 MB (3595988 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d7c8fa54af6275a4d337d8457e7b70d302348a6bef6ac36264371d5022f59293`  
		Last Modified: Sun, 13 Dec 2026 08:18:17 GMT  
		Size: 43.0 MB (43042126 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:56bc8013575fb2af18eaf25f9db2cfbb16507050ebe6e533df91b14207d6c54b`  
		Last Modified: Sun, 13 Dec 2026 08:18:09 GMT  
		Size: 10.8 MB (10844004 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb7ac38d6b56b687a359faf820b9252f3baa8b9c41778a7f3d23aed7901b1972`  
		Last Modified: Sun, 13 Dec 2026 08:18:04 GMT  
		Size: 1.5 MB (1464312 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2bc98cc5e8e5ab86a283de3e7a202e8fe3399281976b5a8e4d7a7b7855117101`  
		Last Modified: Tue, 15 Dec 2026 08:16:06 GMT  
		Size: 27.1 MB (27130741 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20aedd8cdc8e75138e19103b5250b3aedc31e54fc40b09120e9f079646227353`  
		Last Modified: Tue, 15 Dec 2026 08:16:01 GMT  
		Size: 193.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:faaafe6f8f8299011fb32849312bf934478890b3da52f59e0646702e5423f7a5`  
		Last Modified: Tue, 15 Dec 2026 08:16:01 GMT  
		Size: 109.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e8388ada007fe765bdc9c216d354af7b4cb1b64a41e41295350752e7221b17ff`  
		Last Modified: Tue, 15 Dec 2026 08:16:01 GMT  
		Size: 621.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7793366bd997fb76b52318ed3247c8b4bd02d0c50cc96e8594603e7bee3a990b`  
		Last Modified: Tue, 15 Dec 2026 08:16:03 GMT  
		Size: 830.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rabbitmq:4-alpine` - unknown; unknown

```console
$ docker pull rabbitmq@sha256:4597df6f04a5daf4ad6cdcddc77285a58538d8c962705091753ca909c1814acb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.1 MB (7089515 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f425b1fde699b482a8d8c4efef5635a036740ed0ae1f216aa02a5797b83175e9`

```dockerfile
```

-	Layers:
	-	`sha256:913f377369389c575c28c650c4ea5e65794e29bd1e7c627cb01305ce358b46fb`  
		Last Modified: Tue, 15 Dec 2026 08:16:01 GMT  
		Size: 674.5 KB (674523 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:458a7b22dae140fe9102cbd48e2348199c8c8ca4d9904d8be019c59b310d8b8a`  
		Last Modified: Tue, 15 Dec 2026 08:16:02 GMT  
		Size: 3.3 MB (3254151 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0adecaea3a54831799c92f90ab1a35aa1048a00e8f1562391c3d7b21ddc84120`  
		Last Modified: Tue, 15 Dec 2026 08:16:02 GMT  
		Size: 3.1 MB (3100483 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e1f9297ea19e893017ae0d7f6f5837082904d9f9846c75c269ea53b1c5685c51`  
		Last Modified: Tue, 15 Dec 2026 08:16:01 GMT  
		Size: 60.4 KB (60358 bytes)  
		MIME: application/vnd.in-toto+json

### `rabbitmq:4-alpine` - linux; s390x

```console
$ docker pull rabbitmq@sha256:5a50fceeb9ae61791cb045a88aeb6ebeb67f70ae6a0715694200c26e9dd82f02
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **79.9 MB (79896599 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d96b0a4c4f8300978a7548ae4f01127e2f3eaed7c9a383edbda46e6f98735084`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["rabbitmq-server"]`

```dockerfile
# Wed, 16 Dec 2026 02:15:35 GMT
ADD alpine-minirootfs-3.25.1-s390x.tar.gz / # buildkit
# Wed, 16 Dec 2026 02:15:35 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 04:55:03 GMT
ENV ERLANG_INSTALL_PATH_PREFIX=/opt/erlang
# Wed, 16 Dec 2026 04:55:03 GMT
ENV OPENSSL_INSTALL_PATH_PREFIX=/opt/openssl
# Wed, 16 Dec 2026 04:55:03 GMT
COPY /opt/erlang /opt/erlang # buildkit
# Wed, 16 Dec 2026 04:55:03 GMT
COPY /opt/openssl /opt/openssl # buildkit
# Wed, 16 Dec 2026 04:55:03 GMT
ENV PATH=/opt/erlang/bin:/opt/openssl/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 04:55:03 GMT
ENV RABBITMQ_DATA_DIR=/var/lib/rabbitmq
# Wed, 16 Dec 2026 04:55:05 GMT
RUN set -eux; 	ln -vsf /etc/ssl/certs /etc/ssl/private "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl"; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive $ERLANG_INSTALL_PATH_PREFIX $OPENSSL_INSTALL_PATH_PREFIX 			| tr ',' '\n' 			| sort -u 			| grep -v '^$\|lib\(crypto\|ssl\)' 			| awk 'system("test -e /usr/local/lib/" $1) == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-cache --virtual .otp-run-deps $runDeps; 		sed -i.ORIG -e "/\.include.*fips/ s!.*!.include $OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/fipsmodule.cnf!" 		-e '/# fips =/s/.*/fips = fips_sect/' "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/openssl.cnf"; 	sed -i.ORIG -e '/^activate/s/^/#/' "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/fipsmodule.cnf"; 	[ "$(command -v openssl)" = "$OPENSSL_INSTALL_PATH_PREFIX/bin/openssl" ]; 	openssl version; 	openssl version -d; 		erl -noshell -eval 'ok = crypto:start(), ok = io:format("~p~n~n~p~n~n", [crypto:supports(), ssl:versions()]), init:stop().'; 		addgroup -g 101 -S rabbitmq; 	adduser -u 100 -S -h "$RABBITMQ_DATA_DIR" -G rabbitmq rabbitmq; 	mkdir -p "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	chown -fR rabbitmq:rabbitmq "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	chmod 1777 "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	ln -sf "$RABBITMQ_DATA_DIR/.erlang.cookie" /root/.erlang.cookie; 		apk add --no-cache 		'su-exec>=0.2' 		bash 		procps 		tzdata # buildkit
# Wed, 16 Dec 2026 04:55:05 GMT
ENV RABBITMQ_VERSION=4.4.2
# Wed, 16 Dec 2026 04:55:05 GMT
ENV RABBITMQ_PGP_KEY_ID=0x0A9AF2115F4687BD29803A206B73A36E6026DFCA
# Wed, 16 Dec 2026 04:55:05 GMT
ENV RABBITMQ_HOME=/opt/rabbitmq
# Wed, 16 Dec 2026 04:55:05 GMT
ENV PATH=/opt/rabbitmq/sbin:/opt/erlang/bin:/opt/openssl/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 04:55:12 GMT
RUN set -eux; 	mkdir -p /usr/local/src; 		apk add --no-cache --virtual .build-deps 		gnupg 		xz 	; 		RABBITMQ_SOURCE_URL="https://github.com/rabbitmq/rabbitmq-server/releases/download/v$RABBITMQ_VERSION/rabbitmq-server-generic-unix-latest-toolchain-$RABBITMQ_VERSION.tar.xz"; 	RABBITMQ_PATH="/usr/local/src/rabbitmq-$RABBITMQ_VERSION"; 		wget --output-document "$RABBITMQ_PATH.tar.xz.asc" "$RABBITMQ_SOURCE_URL.asc"; 	wget --output-document "$RABBITMQ_PATH.tar.xz" "$RABBITMQ_SOURCE_URL"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$RABBITMQ_PGP_KEY_ID"; 	gpg --batch --verify "$RABBITMQ_PATH.tar.xz.asc" "$RABBITMQ_PATH.tar.xz"; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		mkdir -p "$RABBITMQ_HOME"; 	tar --extract --file "$RABBITMQ_PATH.tar.xz" --directory "$RABBITMQ_HOME" --strip-components 1; 	rm -rf "$RABBITMQ_PATH"*; 	grep -qE '^SYS_PREFIX=\$\{RABBITMQ_HOME\}$' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	sed -i 's/^SYS_PREFIX=.*$/SYS_PREFIX=/' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	grep -qE '^SYS_PREFIX=$' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	chown -R rabbitmq:rabbitmq "$RABBITMQ_HOME"; 		apk del --no-network .build-deps; 		[ ! -e "$RABBITMQ_DATA_DIR/.erlang.cookie" ]; 	su-exec rabbitmq rabbitmqctl help; 	su-exec rabbitmq rabbitmqctl list_ciphers; 	su-exec rabbitmq rabbitmq-plugins list; 	rm "$RABBITMQ_DATA_DIR/.erlang.cookie" # buildkit
# Wed, 16 Dec 2026 04:55:13 GMT
RUN su-exec rabbitmq rabbitmq-plugins enable --offline rabbitmq_prometheus # buildkit
# Wed, 16 Dec 2026 04:55:13 GMT
RUN ln -sf /opt/rabbitmq/plugins /plugins # buildkit
# Wed, 16 Dec 2026 04:55:13 GMT
ENV HOME=/var/lib/rabbitmq
# Wed, 16 Dec 2026 04:55:13 GMT
VOLUME [/var/lib/rabbitmq]
# Wed, 16 Dec 2026 04:55:13 GMT
ENV LANG=C.UTF-8 LANGUAGE=C.UTF-8 LC_ALL=C.UTF-8
# Wed, 16 Dec 2026 04:55:13 GMT
ENV RUNNING_UNDER_SYSTEMD=true
# Wed, 16 Dec 2026 04:55:13 GMT
COPY --chown=rabbitmq:rabbitmq 10-defaults.conf 20-management_agent.disable_metrics_collector.conf /etc/rabbitmq/conf.d/ # buildkit
# Wed, 16 Dec 2026 04:55:13 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 04:55:13 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 04:55:13 GMT
EXPOSE map[15691/tcp:{} 15692/tcp:{} 25672/tcp:{} 4369/tcp:{} 5671/tcp:{} 5672/tcp:{}]
# Wed, 16 Dec 2026 04:55:13 GMT
CMD ["rabbitmq-server"]
```

-	Layers:
	-	`sha256:15783d4c87e5d41f0ea054b413517fb28d6f042d5ac99a8bc085e8977891c600`  
		Last Modified: Wed, 16 Dec 2026 02:15:54 GMT  
		Size: 3.7 MB (3733046 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0a9430c3bae2f4d8d9bee922edf4145e42dfd401686a01a4517cc9911f266ae4`  
		Last Modified: Wed, 16 Dec 2026 04:56:55 GMT  
		Size: 39.1 MB (39121785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a7d309e92334a650f1abdeb9770c0388fe9483e2ab73dc6fb2bb58c9c445b37`  
		Last Modified: Wed, 16 Dec 2026 04:56:55 GMT  
		Size: 8.4 MB (8378980 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2793ceb20fab5e575852b340211102221785debdf378c9b5245bf4ce10095282`  
		Last Modified: Wed, 16 Dec 2026 04:56:54 GMT  
		Size: 1.5 MB (1531489 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ce21eccfe470f726a2431da5f632efb9c0a88f82414e9d43bd69cd5b2b2c25b7`  
		Last Modified: Wed, 16 Dec 2026 04:56:55 GMT  
		Size: 27.1 MB (27129555 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11ce17affcd2a3a27c7cfd70124ef5135a8efec98ea6c2ef606c75452598e94b`  
		Last Modified: Wed, 16 Dec 2026 04:56:55 GMT  
		Size: 191.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8512856d48ae7fb7bf1d4bb55eafba8d46e0a5182523b7e1de6c534b76c35d0b`  
		Last Modified: Wed, 16 Dec 2026 04:56:56 GMT  
		Size: 109.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7da04694a54b0aa6484013c3ee7b521de6a91a012db6c190b162121f9878702c`  
		Last Modified: Wed, 16 Dec 2026 04:56:56 GMT  
		Size: 616.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9a84555be5a5f6e88d42b200387881db38abde7b1d77018cf1326a934adabda4`  
		Last Modified: Wed, 16 Dec 2026 04:56:56 GMT  
		Size: 828.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rabbitmq:4-alpine` - unknown; unknown

```console
$ docker pull rabbitmq@sha256:5e311e6e0a116e8ac0ae11d340587c130b745772e4c00fa3e5f996be486c45ec
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.9 MB (6924224 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:209b31c25f1f2e99f586b6c7b71b86cc1a85b0913eca858e0181bc9cdf0e2bdb`

```dockerfile
```

-	Layers:
	-	`sha256:32a35e1f8f3822d1e5646aa170f830e498b861dfaaf0285514264dd48fc5e25a`  
		Last Modified: Wed, 16 Dec 2026 04:56:54 GMT  
		Size: 686.9 KB (686912 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6a8c144002f4101b5fce9f647965c2f022f45817eb6135628615313fd7613bba`  
		Last Modified: Wed, 16 Dec 2026 04:56:54 GMT  
		Size: 3.2 MB (3182046 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d02511595b556a1e18201531a1c70644132e31fee87b9e89448adc31cd41b666`  
		Last Modified: Wed, 16 Dec 2026 04:56:54 GMT  
		Size: 3.0 MB (2994977 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:14663ced3c1ef986c5ec896729e99fe7d7542f87144b24d05fcd8de4cdfead97`  
		Last Modified: Wed, 16 Dec 2026 04:56:54 GMT  
		Size: 60.3 KB (60289 bytes)  
		MIME: application/vnd.in-toto+json
