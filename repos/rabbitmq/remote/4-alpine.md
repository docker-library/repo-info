## `rabbitmq:4-alpine`

```console
$ docker pull rabbitmq@sha256:6b36488af8179e0b1abf9141d6997abfb01001e10942beca17944a019f3e398c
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
$ docker pull rabbitmq@sha256:3908c6b6ddb93e2ed86074b882c8f96d418efea45dc1a784982c6520724ccf1f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **90.6 MB (90563272 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2c431e626c88308d0a4f006c8d750807884bfbede72016793b5bdfb6da7249f0`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["rabbitmq-server"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:48 GMT
ADD alpine-minirootfs-3.25.1-x86_64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:48 GMT
CMD ["/bin/sh"]
# Mon, 28 Dec 2026 19:53:00 GMT
ENV ERLANG_INSTALL_PATH_PREFIX=/opt/erlang
# Mon, 28 Dec 2026 19:53:00 GMT
ENV OPENSSL_INSTALL_PATH_PREFIX=/opt/openssl
# Mon, 28 Dec 2026 19:53:00 GMT
COPY /opt/erlang /opt/erlang # buildkit
# Mon, 28 Dec 2026 19:53:00 GMT
COPY /opt/openssl /opt/openssl # buildkit
# Mon, 28 Dec 2026 19:53:00 GMT
ENV PATH=/opt/erlang/bin:/opt/openssl/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 19:53:00 GMT
ENV RABBITMQ_DATA_DIR=/var/lib/rabbitmq
# Mon, 28 Dec 2026 19:53:01 GMT
RUN set -eux; 	ln -vsf /etc/ssl/certs /etc/ssl/private "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl"; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive $ERLANG_INSTALL_PATH_PREFIX $OPENSSL_INSTALL_PATH_PREFIX 			| tr ',' '\n' 			| sort -u 			| grep -v '^$\|lib\(crypto\|ssl\)' 			| awk 'system("test -e /usr/local/lib/" $1) == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-cache --virtual .otp-run-deps $runDeps; 		sed -i.ORIG -e "/\.include.*fips/ s!.*!.include $OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/fipsmodule.cnf!" 		-e '/# fips =/s/.*/fips = fips_sect/' "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/openssl.cnf"; 	sed -i.ORIG -e '/^activate/s/^/#/' "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/fipsmodule.cnf"; 	[ "$(command -v openssl)" = "$OPENSSL_INSTALL_PATH_PREFIX/bin/openssl" ]; 	openssl version; 	openssl version -d; 		erl -noshell -eval 'ok = crypto:start(), ok = io:format("~p~n~n~p~n~n", [crypto:supports(), ssl:versions()]), init:stop().'; 		addgroup -g 101 -S rabbitmq; 	adduser -u 100 -S -h "$RABBITMQ_DATA_DIR" -G rabbitmq rabbitmq; 	mkdir -p "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	chown -fR rabbitmq:rabbitmq "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	chmod 1777 "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	ln -sf "$RABBITMQ_DATA_DIR/.erlang.cookie" /root/.erlang.cookie; 		apk add --no-cache 		'su-exec>=0.2' 		bash 		procps 		tzdata # buildkit
# Mon, 28 Dec 2026 19:53:01 GMT
ENV RABBITMQ_VERSION=4.4.2
# Mon, 28 Dec 2026 19:53:01 GMT
ENV RABBITMQ_PGP_KEY_ID=0x0A9AF2115F4687BD29803A206B73A36E6026DFCA
# Mon, 28 Dec 2026 19:53:01 GMT
ENV RABBITMQ_HOME=/opt/rabbitmq
# Mon, 28 Dec 2026 19:53:01 GMT
ENV PATH=/opt/rabbitmq/sbin:/opt/erlang/bin:/opt/openssl/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 19:53:08 GMT
RUN set -eux; 	mkdir -p /usr/local/src; 		apk add --no-cache --virtual .build-deps 		gnupg 		xz 	; 		RABBITMQ_SOURCE_URL="https://github.com/rabbitmq/rabbitmq-server/releases/download/v$RABBITMQ_VERSION/rabbitmq-server-generic-unix-latest-toolchain-$RABBITMQ_VERSION.tar.xz"; 	RABBITMQ_PATH="/usr/local/src/rabbitmq-$RABBITMQ_VERSION"; 		wget --output-document "$RABBITMQ_PATH.tar.xz.asc" "$RABBITMQ_SOURCE_URL.asc"; 	wget --output-document "$RABBITMQ_PATH.tar.xz" "$RABBITMQ_SOURCE_URL"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$RABBITMQ_PGP_KEY_ID"; 	gpg --batch --verify "$RABBITMQ_PATH.tar.xz.asc" "$RABBITMQ_PATH.tar.xz"; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		mkdir -p "$RABBITMQ_HOME"; 	tar --extract --file "$RABBITMQ_PATH.tar.xz" --directory "$RABBITMQ_HOME" --strip-components 1; 	rm -rf "$RABBITMQ_PATH"*; 	grep -qE '^SYS_PREFIX=\$\{RABBITMQ_HOME\}$' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	sed -i 's/^SYS_PREFIX=.*$/SYS_PREFIX=/' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	grep -qE '^SYS_PREFIX=$' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	chown -R rabbitmq:rabbitmq "$RABBITMQ_HOME"; 		apk del --no-network .build-deps; 		[ ! -e "$RABBITMQ_DATA_DIR/.erlang.cookie" ]; 	su-exec rabbitmq rabbitmqctl help; 	su-exec rabbitmq rabbitmqctl list_ciphers; 	su-exec rabbitmq rabbitmq-plugins list; 	rm "$RABBITMQ_DATA_DIR/.erlang.cookie" # buildkit
# Mon, 28 Dec 2026 19:53:08 GMT
RUN su-exec rabbitmq rabbitmq-plugins enable --offline rabbitmq_prometheus # buildkit
# Mon, 28 Dec 2026 19:53:08 GMT
RUN ln -sf /opt/rabbitmq/plugins /plugins # buildkit
# Mon, 28 Dec 2026 19:53:08 GMT
ENV HOME=/var/lib/rabbitmq
# Mon, 28 Dec 2026 19:53:08 GMT
VOLUME [/var/lib/rabbitmq]
# Mon, 28 Dec 2026 19:53:08 GMT
ENV LANG=C.UTF-8 LANGUAGE=C.UTF-8 LC_ALL=C.UTF-8
# Mon, 28 Dec 2026 19:53:08 GMT
ENV RUNNING_UNDER_SYSTEMD=true
# Mon, 28 Dec 2026 19:53:08 GMT
COPY --chown=rabbitmq:rabbitmq 10-defaults.conf 20-management_agent.disable_metrics_collector.conf /etc/rabbitmq/conf.d/ # buildkit
# Mon, 28 Dec 2026 19:53:09 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 28 Dec 2026 19:53:09 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 28 Dec 2026 19:53:09 GMT
EXPOSE map[15691/tcp:{} 15692/tcp:{} 25672/tcp:{} 4369/tcp:{} 5671/tcp:{} 5672/tcp:{}]
# Mon, 28 Dec 2026 19:53:09 GMT
CMD ["rabbitmq-server"]
```

-	Layers:
	-	`sha256:da0a1c98e295b19bf90c5840431e659b00b7b814a34fb0f154b38040131cf2a1`  
		Last Modified: Wed, 16 Dec 2026 01:13:55 GMT  
		Size: 3.9 MB (3873817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:35f63ade65d97c65cd190ff7b2a4a15a89c1bd3dbb973ca94afad74cd5ea383f`  
		Last Modified: Mon, 28 Dec 2026 19:54:20 GMT  
		Size: 47.8 MB (47834766 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de426e1b9a7ed806a00b2cde454613f1584253c025c8e88cc4776b7819fe7a06`  
		Last Modified: Mon, 28 Dec 2026 19:54:19 GMT  
		Size: 9.2 MB (9240065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eb1bc6c20acab0b884adb39b346b9183ba5d63452dbb318cab3bf17e97a7258e`  
		Last Modified: Mon, 28 Dec 2026 19:54:19 GMT  
		Size: 2.5 MB (2481267 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c45a95e0c1f103204f3a26fd20ec8a73d6df23041a1d2344416fe28b0d04adf`  
		Last Modified: Mon, 28 Dec 2026 19:54:20 GMT  
		Size: 27.1 MB (27131609 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d4888a6c9648489d3381af8e271c01ea08e86f3144312542d6412709b8657830`  
		Last Modified: Mon, 28 Dec 2026 19:54:20 GMT  
		Size: 190.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7a6f39ddba3a1058ace34d92a7fdbd86e26dab0fc3004736e3bb93302dfba10e`  
		Last Modified: Mon, 28 Dec 2026 19:54:20 GMT  
		Size: 109.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ebe484176e35d759f5ca4a0dc0d6a13815e77686e6d1e709475161cf386e194e`  
		Last Modified: Mon, 28 Dec 2026 19:54:21 GMT  
		Size: 619.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cf136dd32e23a15735ca4fa46f82afcaec39c37771a89738cdd7b6130d51e3ba`  
		Last Modified: Mon, 28 Dec 2026 19:54:21 GMT  
		Size: 830.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rabbitmq:4-alpine` - unknown; unknown

```console
$ docker pull rabbitmq@sha256:1e0ee59e60ff12c6eb5d9f936304b5657a6bfdfe1f94e4df96ed3c26ad0eb348
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.2 MB (7176648 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:549c87a69e42f4adf9f6be39badb0a11a2b9156ca8c98a49df1a290c8129f319`

```dockerfile
```

-	Layers:
	-	`sha256:b4ec481db9650afcc3bf208ea7d2b75e35d90b79810aa97f461a43a2b5495e86`  
		Last Modified: Mon, 28 Dec 2026 19:54:19 GMT  
		Size: 693.0 KB (692994 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2619b1aa214c63295fca213e1d48c8b3d7b70ff39e5c7f8eb80546d68c448494`  
		Last Modified: Mon, 28 Dec 2026 19:54:19 GMT  
		Size: 3.3 MB (3304706 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:dc5cc7c1a86d257373aea39c7a0b1d22f5b39271bc7cf9ce1cf2c61951ecd162`  
		Last Modified: Mon, 28 Dec 2026 19:54:19 GMT  
		Size: 3.1 MB (3118645 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ed3b0aad6ca0cb554cc4a998f2126469ab76951afe0a2002fcf9bc04c186505e`  
		Last Modified: Mon, 28 Dec 2026 19:54:18 GMT  
		Size: 60.3 KB (60303 bytes)  
		MIME: application/vnd.in-toto+json

### `rabbitmq:4-alpine` - linux; arm variant v6

```console
$ docker pull rabbitmq@sha256:bc7c45be3f19e1180594e87f896b7440af0e883afb79dec06470e419676cde9c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **78.6 MB (78568077 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4d90feaff37221deb0acbd1e23ebbe92af3405b5706387a759fd782f2a4d528a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["rabbitmq-server"]`

```dockerfile
# Wed, 16 Dec 2026 01:15:08 GMT
ADD alpine-minirootfs-3.25.1-armhf.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:15:08 GMT
CMD ["/bin/sh"]
# Mon, 28 Dec 2026 19:56:13 GMT
ENV ERLANG_INSTALL_PATH_PREFIX=/opt/erlang
# Mon, 28 Dec 2026 19:56:13 GMT
ENV OPENSSL_INSTALL_PATH_PREFIX=/opt/openssl
# Mon, 28 Dec 2026 19:56:13 GMT
COPY /opt/erlang /opt/erlang # buildkit
# Mon, 28 Dec 2026 19:56:13 GMT
COPY /opt/openssl /opt/openssl # buildkit
# Mon, 28 Dec 2026 19:56:13 GMT
ENV PATH=/opt/erlang/bin:/opt/openssl/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 19:56:13 GMT
ENV RABBITMQ_DATA_DIR=/var/lib/rabbitmq
# Mon, 28 Dec 2026 19:56:15 GMT
RUN set -eux; 	ln -vsf /etc/ssl/certs /etc/ssl/private "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl"; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive $ERLANG_INSTALL_PATH_PREFIX $OPENSSL_INSTALL_PATH_PREFIX 			| tr ',' '\n' 			| sort -u 			| grep -v '^$\|lib\(crypto\|ssl\)' 			| awk 'system("test -e /usr/local/lib/" $1) == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-cache --virtual .otp-run-deps $runDeps; 		sed -i.ORIG -e "/\.include.*fips/ s!.*!.include $OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/fipsmodule.cnf!" 		-e '/# fips =/s/.*/fips = fips_sect/' "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/openssl.cnf"; 	sed -i.ORIG -e '/^activate/s/^/#/' "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/fipsmodule.cnf"; 	[ "$(command -v openssl)" = "$OPENSSL_INSTALL_PATH_PREFIX/bin/openssl" ]; 	openssl version; 	openssl version -d; 		erl -noshell -eval 'ok = crypto:start(), ok = io:format("~p~n~n~p~n~n", [crypto:supports(), ssl:versions()]), init:stop().'; 		addgroup -g 101 -S rabbitmq; 	adduser -u 100 -S -h "$RABBITMQ_DATA_DIR" -G rabbitmq rabbitmq; 	mkdir -p "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	chown -fR rabbitmq:rabbitmq "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	chmod 1777 "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	ln -sf "$RABBITMQ_DATA_DIR/.erlang.cookie" /root/.erlang.cookie; 		apk add --no-cache 		'su-exec>=0.2' 		bash 		procps 		tzdata # buildkit
# Mon, 28 Dec 2026 19:56:15 GMT
ENV RABBITMQ_VERSION=4.4.2
# Mon, 28 Dec 2026 19:56:15 GMT
ENV RABBITMQ_PGP_KEY_ID=0x0A9AF2115F4687BD29803A206B73A36E6026DFCA
# Mon, 28 Dec 2026 19:56:15 GMT
ENV RABBITMQ_HOME=/opt/rabbitmq
# Mon, 28 Dec 2026 19:56:15 GMT
ENV PATH=/opt/rabbitmq/sbin:/opt/erlang/bin:/opt/openssl/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 19:56:25 GMT
RUN set -eux; 	mkdir -p /usr/local/src; 		apk add --no-cache --virtual .build-deps 		gnupg 		xz 	; 		RABBITMQ_SOURCE_URL="https://github.com/rabbitmq/rabbitmq-server/releases/download/v$RABBITMQ_VERSION/rabbitmq-server-generic-unix-latest-toolchain-$RABBITMQ_VERSION.tar.xz"; 	RABBITMQ_PATH="/usr/local/src/rabbitmq-$RABBITMQ_VERSION"; 		wget --output-document "$RABBITMQ_PATH.tar.xz.asc" "$RABBITMQ_SOURCE_URL.asc"; 	wget --output-document "$RABBITMQ_PATH.tar.xz" "$RABBITMQ_SOURCE_URL"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$RABBITMQ_PGP_KEY_ID"; 	gpg --batch --verify "$RABBITMQ_PATH.tar.xz.asc" "$RABBITMQ_PATH.tar.xz"; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		mkdir -p "$RABBITMQ_HOME"; 	tar --extract --file "$RABBITMQ_PATH.tar.xz" --directory "$RABBITMQ_HOME" --strip-components 1; 	rm -rf "$RABBITMQ_PATH"*; 	grep -qE '^SYS_PREFIX=\$\{RABBITMQ_HOME\}$' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	sed -i 's/^SYS_PREFIX=.*$/SYS_PREFIX=/' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	grep -qE '^SYS_PREFIX=$' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	chown -R rabbitmq:rabbitmq "$RABBITMQ_HOME"; 		apk del --no-network .build-deps; 		[ ! -e "$RABBITMQ_DATA_DIR/.erlang.cookie" ]; 	su-exec rabbitmq rabbitmqctl help; 	su-exec rabbitmq rabbitmqctl list_ciphers; 	su-exec rabbitmq rabbitmq-plugins list; 	rm "$RABBITMQ_DATA_DIR/.erlang.cookie" # buildkit
# Mon, 28 Dec 2026 19:56:26 GMT
RUN su-exec rabbitmq rabbitmq-plugins enable --offline rabbitmq_prometheus # buildkit
# Mon, 28 Dec 2026 19:56:26 GMT
RUN ln -sf /opt/rabbitmq/plugins /plugins # buildkit
# Mon, 28 Dec 2026 19:56:26 GMT
ENV HOME=/var/lib/rabbitmq
# Mon, 28 Dec 2026 19:56:26 GMT
VOLUME [/var/lib/rabbitmq]
# Mon, 28 Dec 2026 19:56:26 GMT
ENV LANG=C.UTF-8 LANGUAGE=C.UTF-8 LC_ALL=C.UTF-8
# Mon, 28 Dec 2026 19:56:26 GMT
ENV RUNNING_UNDER_SYSTEMD=true
# Mon, 28 Dec 2026 19:56:26 GMT
COPY --chown=rabbitmq:rabbitmq 10-defaults.conf 20-management_agent.disable_metrics_collector.conf /etc/rabbitmq/conf.d/ # buildkit
# Mon, 28 Dec 2026 19:56:26 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 28 Dec 2026 19:56:26 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 28 Dec 2026 19:56:26 GMT
EXPOSE map[15691/tcp:{} 15692/tcp:{} 25672/tcp:{} 4369/tcp:{} 5671/tcp:{} 5672/tcp:{}]
# Mon, 28 Dec 2026 19:56:26 GMT
CMD ["rabbitmq-server"]
```

-	Layers:
	-	`sha256:c01322409eab2e036e8646c236c2b9a2f9ab5dd6882d3c5a42b5ba01899ce7f0`  
		Last Modified: Wed, 16 Dec 2026 01:15:12 GMT  
		Size: 3.6 MB (3579435 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:52fbb11636462410a6a116ddb306a84862f3adf1966c5a7511cee5a7da1f53a6`  
		Last Modified: Mon, 28 Dec 2026 19:56:34 GMT  
		Size: 38.5 MB (38521422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dcd32984263c09a5ce144b5d818c0cd37bcbea65a12f6c4d9071a2578b5ab3d2`  
		Last Modified: Mon, 28 Dec 2026 19:56:33 GMT  
		Size: 7.9 MB (7894822 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2ca6adbc21a7fdfa3797e29bce671b352d16a16d676c60f1dde29bb717865607`  
		Last Modified: Mon, 28 Dec 2026 19:56:33 GMT  
		Size: 1.4 MB (1439367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b779dbaf9f471faa2704749e63f5f854ab23d35ef20079ecc0ea4684d3743a6d`  
		Last Modified: Mon, 28 Dec 2026 19:56:34 GMT  
		Size: 27.1 MB (27131282 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e0511c2669ba564a94967b64e0c8beada29350daaf8306405de4661e08b7cb28`  
		Last Modified: Mon, 28 Dec 2026 19:56:34 GMT  
		Size: 193.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a0590c15b463fb9752c2154d76889a21fa0b61701f0b2988b12eed6c36abdc6d`  
		Last Modified: Mon, 28 Dec 2026 19:56:34 GMT  
		Size: 109.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b06a6944973cdee248969cb7aa0b39ae427072a2bfe5aff0c16b6bae2089fc9c`  
		Last Modified: Mon, 28 Dec 2026 19:56:35 GMT  
		Size: 618.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:57877139e365ad1c0f396750a421e0e296437079470e604a8243260077e58ee9`  
		Last Modified: Mon, 28 Dec 2026 19:56:35 GMT  
		Size: 829.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rabbitmq:4-alpine` - unknown; unknown

```console
$ docker pull rabbitmq@sha256:6c32cdb6c33f13a7de3319451948c3566d8a9252a173e4a127219729a06f4670
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **60.3 KB (60285 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:378b08b8c8820009448d6645673c69d5b0100de2bc4c1327977faa9043974988`

```dockerfile
```

-	Layers:
	-	`sha256:ee2e7ee9375b4a434f03ff52048e63b20610479a9e2fcdad4eb7576cde605579`  
		Last Modified: Mon, 28 Dec 2026 19:56:33 GMT  
		Size: 60.3 KB (60285 bytes)  
		MIME: application/vnd.in-toto+json

### `rabbitmq:4-alpine` - linux; arm variant v7

```console
$ docker pull rabbitmq@sha256:ee5584e1ca66dc9244eda438b63bee014f1ca5d17bd2edce193cd738e83df892
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **77.6 MB (77609778 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c85390012301c26878ecb411ee14a6c4e7853fd461ee0bd84386c579dd26d48a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["rabbitmq-server"]`

```dockerfile
# Wed, 16 Dec 2026 01:25:59 GMT
ADD alpine-minirootfs-3.25.1-armv7.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:25:59 GMT
CMD ["/bin/sh"]
# Mon, 28 Dec 2026 19:53:01 GMT
ENV ERLANG_INSTALL_PATH_PREFIX=/opt/erlang
# Mon, 28 Dec 2026 19:53:01 GMT
ENV OPENSSL_INSTALL_PATH_PREFIX=/opt/openssl
# Mon, 28 Dec 2026 19:53:01 GMT
COPY /opt/erlang /opt/erlang # buildkit
# Mon, 28 Dec 2026 19:53:01 GMT
COPY /opt/openssl /opt/openssl # buildkit
# Mon, 28 Dec 2026 19:53:01 GMT
ENV PATH=/opt/erlang/bin:/opt/openssl/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 19:53:01 GMT
ENV RABBITMQ_DATA_DIR=/var/lib/rabbitmq
# Mon, 28 Dec 2026 19:53:03 GMT
RUN set -eux; 	ln -vsf /etc/ssl/certs /etc/ssl/private "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl"; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive $ERLANG_INSTALL_PATH_PREFIX $OPENSSL_INSTALL_PATH_PREFIX 			| tr ',' '\n' 			| sort -u 			| grep -v '^$\|lib\(crypto\|ssl\)' 			| awk 'system("test -e /usr/local/lib/" $1) == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-cache --virtual .otp-run-deps $runDeps; 		sed -i.ORIG -e "/\.include.*fips/ s!.*!.include $OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/fipsmodule.cnf!" 		-e '/# fips =/s/.*/fips = fips_sect/' "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/openssl.cnf"; 	sed -i.ORIG -e '/^activate/s/^/#/' "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/fipsmodule.cnf"; 	[ "$(command -v openssl)" = "$OPENSSL_INSTALL_PATH_PREFIX/bin/openssl" ]; 	openssl version; 	openssl version -d; 		erl -noshell -eval 'ok = crypto:start(), ok = io:format("~p~n~n~p~n~n", [crypto:supports(), ssl:versions()]), init:stop().'; 		addgroup -g 101 -S rabbitmq; 	adduser -u 100 -S -h "$RABBITMQ_DATA_DIR" -G rabbitmq rabbitmq; 	mkdir -p "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	chown -fR rabbitmq:rabbitmq "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	chmod 1777 "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	ln -sf "$RABBITMQ_DATA_DIR/.erlang.cookie" /root/.erlang.cookie; 		apk add --no-cache 		'su-exec>=0.2' 		bash 		procps 		tzdata # buildkit
# Mon, 28 Dec 2026 19:53:03 GMT
ENV RABBITMQ_VERSION=4.4.2
# Mon, 28 Dec 2026 19:53:03 GMT
ENV RABBITMQ_PGP_KEY_ID=0x0A9AF2115F4687BD29803A206B73A36E6026DFCA
# Mon, 28 Dec 2026 19:53:03 GMT
ENV RABBITMQ_HOME=/opt/rabbitmq
# Mon, 28 Dec 2026 19:53:03 GMT
ENV PATH=/opt/rabbitmq/sbin:/opt/erlang/bin:/opt/openssl/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 19:53:10 GMT
RUN set -eux; 	mkdir -p /usr/local/src; 		apk add --no-cache --virtual .build-deps 		gnupg 		xz 	; 		RABBITMQ_SOURCE_URL="https://github.com/rabbitmq/rabbitmq-server/releases/download/v$RABBITMQ_VERSION/rabbitmq-server-generic-unix-latest-toolchain-$RABBITMQ_VERSION.tar.xz"; 	RABBITMQ_PATH="/usr/local/src/rabbitmq-$RABBITMQ_VERSION"; 		wget --output-document "$RABBITMQ_PATH.tar.xz.asc" "$RABBITMQ_SOURCE_URL.asc"; 	wget --output-document "$RABBITMQ_PATH.tar.xz" "$RABBITMQ_SOURCE_URL"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$RABBITMQ_PGP_KEY_ID"; 	gpg --batch --verify "$RABBITMQ_PATH.tar.xz.asc" "$RABBITMQ_PATH.tar.xz"; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		mkdir -p "$RABBITMQ_HOME"; 	tar --extract --file "$RABBITMQ_PATH.tar.xz" --directory "$RABBITMQ_HOME" --strip-components 1; 	rm -rf "$RABBITMQ_PATH"*; 	grep -qE '^SYS_PREFIX=\$\{RABBITMQ_HOME\}$' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	sed -i 's/^SYS_PREFIX=.*$/SYS_PREFIX=/' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	grep -qE '^SYS_PREFIX=$' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	chown -R rabbitmq:rabbitmq "$RABBITMQ_HOME"; 		apk del --no-network .build-deps; 		[ ! -e "$RABBITMQ_DATA_DIR/.erlang.cookie" ]; 	su-exec rabbitmq rabbitmqctl help; 	su-exec rabbitmq rabbitmqctl list_ciphers; 	su-exec rabbitmq rabbitmq-plugins list; 	rm "$RABBITMQ_DATA_DIR/.erlang.cookie" # buildkit
# Mon, 28 Dec 2026 19:53:11 GMT
RUN su-exec rabbitmq rabbitmq-plugins enable --offline rabbitmq_prometheus # buildkit
# Mon, 28 Dec 2026 19:53:11 GMT
RUN ln -sf /opt/rabbitmq/plugins /plugins # buildkit
# Mon, 28 Dec 2026 19:53:11 GMT
ENV HOME=/var/lib/rabbitmq
# Mon, 28 Dec 2026 19:53:11 GMT
VOLUME [/var/lib/rabbitmq]
# Mon, 28 Dec 2026 19:53:11 GMT
ENV LANG=C.UTF-8 LANGUAGE=C.UTF-8 LC_ALL=C.UTF-8
# Mon, 28 Dec 2026 19:53:11 GMT
ENV RUNNING_UNDER_SYSTEMD=true
# Mon, 28 Dec 2026 19:53:11 GMT
COPY --chown=rabbitmq:rabbitmq 10-defaults.conf 20-management_agent.disable_metrics_collector.conf /etc/rabbitmq/conf.d/ # buildkit
# Mon, 28 Dec 2026 19:53:11 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 28 Dec 2026 19:53:11 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 28 Dec 2026 19:53:11 GMT
EXPOSE map[15691/tcp:{} 15692/tcp:{} 25672/tcp:{} 4369/tcp:{} 5671/tcp:{} 5672/tcp:{}]
# Mon, 28 Dec 2026 19:53:11 GMT
CMD ["rabbitmq-server"]
```

-	Layers:
	-	`sha256:1e82f38c7010c64cedf5e9035ebf9cb0d2a8636a840a1a5b8eb1d4ccbab3bbb4`  
		Last Modified: Wed, 16 Dec 2026 01:26:04 GMT  
		Size: 3.3 MB (3286528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fbe997901f7a4d5fcc0a5fc95f897dd16cb596fd985f473a9898dc1de3a67247`  
		Last Modified: Mon, 28 Dec 2026 19:54:32 GMT  
		Size: 38.4 MB (38386718 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9c8b1a183a984f781711bd821cd47b1075a98e373e6b714540f5b88d24426be8`  
		Last Modified: Mon, 28 Dec 2026 19:54:31 GMT  
		Size: 7.5 MB (7474790 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ea62ce46210a564b3c302fecbf073df6b44acee074cdcfde4aefd90f03c73b7`  
		Last Modified: Mon, 28 Dec 2026 19:54:31 GMT  
		Size: 1.3 MB (1329255 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4a94cdb27ff266e4d35c4faf4bf4c635648d79132ab56fb149a2e43614705be7`  
		Last Modified: Mon, 28 Dec 2026 19:54:32 GMT  
		Size: 27.1 MB (27130737 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b19a356f1c7521f185c0d457a5910dfcb3d3ff07b289b762e5a8096f6cabb4b2`  
		Last Modified: Mon, 28 Dec 2026 19:54:32 GMT  
		Size: 193.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d52d93d597bb149761bc478447c90573bd926a71d7da93c6e8d593f6d48aa807`  
		Last Modified: Mon, 28 Dec 2026 19:54:32 GMT  
		Size: 109.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d5b2718efead333367d971f6b9d657dce98fac9d9e9c07014accf7bcd5e717d`  
		Last Modified: Mon, 28 Dec 2026 19:54:33 GMT  
		Size: 618.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:af723eb8f0d1f6e39c0d147dd8e874cedd95317e623e600dd31a1f52a1d7aabe`  
		Last Modified: Mon, 28 Dec 2026 19:54:33 GMT  
		Size: 830.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rabbitmq:4-alpine` - unknown; unknown

```console
$ docker pull rabbitmq@sha256:d8d4acb0c467b6dd336c638d7d5f87ca26f67e4d5908499e824fb004de6a0c1d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.9 MB (6905680 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c5aa19f09d68f7d4fac470d973c73869c502550b07cb222bccc88cbf1209daf7`

```dockerfile
```

-	Layers:
	-	`sha256:b8aeba23edd3dd6911642a49cdd080bc0f49d1a8ef9c564ca8c8963e6aa1663d`  
		Last Modified: Mon, 28 Dec 2026 19:54:31 GMT  
		Size: 690.2 KB (690190 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:740977efe89d43d369a8548f1fb292bf0d056cc931035c4ecabf4b8f84d0735c`  
		Last Modified: Mon, 28 Dec 2026 19:54:31 GMT  
		Size: 3.2 MB (3171188 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4d24d8adc24d66a8b2e70275edc900482d330494da26a87df709b517d13aa5e3`  
		Last Modified: Mon, 28 Dec 2026 19:54:31 GMT  
		Size: 3.0 MB (2983802 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b4fd97a83cd5814b58ae7c065da0bdacf58ffe428c5601605a4b87559479354c`  
		Last Modified: Mon, 28 Dec 2026 19:54:31 GMT  
		Size: 60.5 KB (60500 bytes)  
		MIME: application/vnd.in-toto+json

### `rabbitmq:4-alpine` - linux; arm64 variant v8

```console
$ docker pull rabbitmq@sha256:92a076bcb88053d52f7256c1123686f964cad9ca0229c308193f4f55464fcd5e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **90.0 MB (89976127 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0195ce996ef5f781aa0ae173667978df7673a6cf8414f11a22cd404359a3f570`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["rabbitmq-server"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Mon, 28 Dec 2026 19:53:56 GMT
ENV ERLANG_INSTALL_PATH_PREFIX=/opt/erlang
# Mon, 28 Dec 2026 19:53:56 GMT
ENV OPENSSL_INSTALL_PATH_PREFIX=/opt/openssl
# Mon, 28 Dec 2026 19:53:56 GMT
COPY /opt/erlang /opt/erlang # buildkit
# Mon, 28 Dec 2026 19:53:56 GMT
COPY /opt/openssl /opt/openssl # buildkit
# Mon, 28 Dec 2026 19:53:56 GMT
ENV PATH=/opt/erlang/bin:/opt/openssl/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 19:53:56 GMT
ENV RABBITMQ_DATA_DIR=/var/lib/rabbitmq
# Mon, 28 Dec 2026 19:53:58 GMT
RUN set -eux; 	ln -vsf /etc/ssl/certs /etc/ssl/private "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl"; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive $ERLANG_INSTALL_PATH_PREFIX $OPENSSL_INSTALL_PATH_PREFIX 			| tr ',' '\n' 			| sort -u 			| grep -v '^$\|lib\(crypto\|ssl\)' 			| awk 'system("test -e /usr/local/lib/" $1) == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-cache --virtual .otp-run-deps $runDeps; 		sed -i.ORIG -e "/\.include.*fips/ s!.*!.include $OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/fipsmodule.cnf!" 		-e '/# fips =/s/.*/fips = fips_sect/' "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/openssl.cnf"; 	sed -i.ORIG -e '/^activate/s/^/#/' "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/fipsmodule.cnf"; 	[ "$(command -v openssl)" = "$OPENSSL_INSTALL_PATH_PREFIX/bin/openssl" ]; 	openssl version; 	openssl version -d; 		erl -noshell -eval 'ok = crypto:start(), ok = io:format("~p~n~n~p~n~n", [crypto:supports(), ssl:versions()]), init:stop().'; 		addgroup -g 101 -S rabbitmq; 	adduser -u 100 -S -h "$RABBITMQ_DATA_DIR" -G rabbitmq rabbitmq; 	mkdir -p "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	chown -fR rabbitmq:rabbitmq "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	chmod 1777 "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	ln -sf "$RABBITMQ_DATA_DIR/.erlang.cookie" /root/.erlang.cookie; 		apk add --no-cache 		'su-exec>=0.2' 		bash 		procps 		tzdata # buildkit
# Mon, 28 Dec 2026 19:53:58 GMT
ENV RABBITMQ_VERSION=4.4.2
# Mon, 28 Dec 2026 19:53:58 GMT
ENV RABBITMQ_PGP_KEY_ID=0x0A9AF2115F4687BD29803A206B73A36E6026DFCA
# Mon, 28 Dec 2026 19:53:58 GMT
ENV RABBITMQ_HOME=/opt/rabbitmq
# Mon, 28 Dec 2026 19:53:58 GMT
ENV PATH=/opt/rabbitmq/sbin:/opt/erlang/bin:/opt/openssl/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 19:54:04 GMT
RUN set -eux; 	mkdir -p /usr/local/src; 		apk add --no-cache --virtual .build-deps 		gnupg 		xz 	; 		RABBITMQ_SOURCE_URL="https://github.com/rabbitmq/rabbitmq-server/releases/download/v$RABBITMQ_VERSION/rabbitmq-server-generic-unix-latest-toolchain-$RABBITMQ_VERSION.tar.xz"; 	RABBITMQ_PATH="/usr/local/src/rabbitmq-$RABBITMQ_VERSION"; 		wget --output-document "$RABBITMQ_PATH.tar.xz.asc" "$RABBITMQ_SOURCE_URL.asc"; 	wget --output-document "$RABBITMQ_PATH.tar.xz" "$RABBITMQ_SOURCE_URL"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$RABBITMQ_PGP_KEY_ID"; 	gpg --batch --verify "$RABBITMQ_PATH.tar.xz.asc" "$RABBITMQ_PATH.tar.xz"; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		mkdir -p "$RABBITMQ_HOME"; 	tar --extract --file "$RABBITMQ_PATH.tar.xz" --directory "$RABBITMQ_HOME" --strip-components 1; 	rm -rf "$RABBITMQ_PATH"*; 	grep -qE '^SYS_PREFIX=\$\{RABBITMQ_HOME\}$' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	sed -i 's/^SYS_PREFIX=.*$/SYS_PREFIX=/' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	grep -qE '^SYS_PREFIX=$' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	chown -R rabbitmq:rabbitmq "$RABBITMQ_HOME"; 		apk del --no-network .build-deps; 		[ ! -e "$RABBITMQ_DATA_DIR/.erlang.cookie" ]; 	su-exec rabbitmq rabbitmqctl help; 	su-exec rabbitmq rabbitmqctl list_ciphers; 	su-exec rabbitmq rabbitmq-plugins list; 	rm "$RABBITMQ_DATA_DIR/.erlang.cookie" # buildkit
# Mon, 28 Dec 2026 19:54:05 GMT
RUN su-exec rabbitmq rabbitmq-plugins enable --offline rabbitmq_prometheus # buildkit
# Mon, 28 Dec 2026 19:54:05 GMT
RUN ln -sf /opt/rabbitmq/plugins /plugins # buildkit
# Mon, 28 Dec 2026 19:54:05 GMT
ENV HOME=/var/lib/rabbitmq
# Mon, 28 Dec 2026 19:54:05 GMT
VOLUME [/var/lib/rabbitmq]
# Mon, 28 Dec 2026 19:54:05 GMT
ENV LANG=C.UTF-8 LANGUAGE=C.UTF-8 LC_ALL=C.UTF-8
# Mon, 28 Dec 2026 19:54:05 GMT
ENV RUNNING_UNDER_SYSTEMD=true
# Mon, 28 Dec 2026 19:54:05 GMT
COPY --chown=rabbitmq:rabbitmq 10-defaults.conf 20-management_agent.disable_metrics_collector.conf /etc/rabbitmq/conf.d/ # buildkit
# Mon, 28 Dec 2026 19:54:05 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 28 Dec 2026 19:54:05 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 28 Dec 2026 19:54:05 GMT
EXPOSE map[15691/tcp:{} 15692/tcp:{} 25672/tcp:{} 4369/tcp:{} 5671/tcp:{} 5672/tcp:{}]
# Mon, 28 Dec 2026 19:54:05 GMT
CMD ["rabbitmq-server"]
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e63594bd61275dbce84845a9441b56c23821fab52b6d676a15916babbb8c03dd`  
		Last Modified: Mon, 28 Dec 2026 19:55:27 GMT  
		Size: 46.1 MB (46070963 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5af7e9cde3f265021015dda26a591e6f3fba66407a00de472e1ea88bb3ac78c9`  
		Last Modified: Mon, 28 Dec 2026 19:55:26 GMT  
		Size: 10.0 MB (10034960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:41a3bed862c13ffe113ff08d871030771af66abad09e94c38a85cb1a0ac5a487`  
		Last Modified: Mon, 28 Dec 2026 19:55:26 GMT  
		Size: 2.5 MB (2527617 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f008c18b1f4dcfa38107f89348c5f74c26fc15ba26b81b1357c47e18820c6859`  
		Last Modified: Mon, 28 Dec 2026 19:55:27 GMT  
		Size: 27.1 MB (27131627 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c82a557aed20d039b415a5c5655aaf9e1953f472b055ed330df10854e61a5c6`  
		Last Modified: Mon, 28 Dec 2026 19:55:27 GMT  
		Size: 191.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9317e9bb2d9d74fd916552c79df503e13c598a88a2c36cadf33e4baedf8e6253`  
		Last Modified: Mon, 28 Dec 2026 19:55:27 GMT  
		Size: 109.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:952f42e55827785aecf9e7cb4762ed0ba30a56ae805111c82f806694f1d496fd`  
		Last Modified: Mon, 28 Dec 2026 19:55:28 GMT  
		Size: 619.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37d80a5ecef480576be19e05c1798dbf1df2cedbba8db9ceba9e2ef5037bd2eb`  
		Last Modified: Mon, 28 Dec 2026 19:55:28 GMT  
		Size: 829.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rabbitmq:4-alpine` - unknown; unknown

```console
$ docker pull rabbitmq@sha256:dac2a316c137cb0caf90fde8da98aa27cd7cf8c79c4d89d22c49af79218e2472
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.3 MB (7250307 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:88f6976a469a298eb293be4554b5a497a483a961b4d5159f1c68309a4270786f`

```dockerfile
```

-	Layers:
	-	`sha256:cc0ce876ce35c530f93f799fd816919e46194fae87e9a3c44e6d2c15dfe805df`  
		Last Modified: Mon, 28 Dec 2026 19:55:26 GMT  
		Size: 693.2 KB (693170 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7912e4e3e42b1fdc7f659a09de2e8ea255ad8845ef87a036a3e69c856c60110e`  
		Last Modified: Mon, 28 Dec 2026 19:55:26 GMT  
		Size: 3.3 MB (3341984 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b9636fa9b624d8f60d0e82f1e3bccb78f81b86ff7dac353581af1b8959add86e`  
		Last Modified: Mon, 28 Dec 2026 19:55:26 GMT  
		Size: 3.2 MB (3154604 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5f66d2ce99a84254e8495ea40a336a3d45fc03ae6fdaab358596def8a600db79`  
		Last Modified: Mon, 28 Dec 2026 19:55:25 GMT  
		Size: 60.5 KB (60549 bytes)  
		MIME: application/vnd.in-toto+json

### `rabbitmq:4-alpine` - linux; 386

```console
$ docker pull rabbitmq@sha256:c7518291428d8ba049ca9c40d6a006cb67efee919811a6514afad7b148a8879e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **80.1 MB (80122120 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d48986c4fe13ea36d9f3851f3b3103716f36f5d88767e3f8bdd9dfcb2f7b2634`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["rabbitmq-server"]`

```dockerfile
# Wed, 16 Dec 2026 01:12:37 GMT
ADD alpine-minirootfs-3.25.1-x86.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:12:37 GMT
CMD ["/bin/sh"]
# Mon, 28 Dec 2026 19:53:46 GMT
ENV ERLANG_INSTALL_PATH_PREFIX=/opt/erlang
# Mon, 28 Dec 2026 19:53:46 GMT
ENV OPENSSL_INSTALL_PATH_PREFIX=/opt/openssl
# Mon, 28 Dec 2026 19:53:46 GMT
COPY /opt/erlang /opt/erlang # buildkit
# Mon, 28 Dec 2026 19:53:47 GMT
COPY /opt/openssl /opt/openssl # buildkit
# Mon, 28 Dec 2026 19:53:47 GMT
ENV PATH=/opt/erlang/bin:/opt/openssl/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 19:53:47 GMT
ENV RABBITMQ_DATA_DIR=/var/lib/rabbitmq
# Mon, 28 Dec 2026 19:53:48 GMT
RUN set -eux; 	ln -vsf /etc/ssl/certs /etc/ssl/private "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl"; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive $ERLANG_INSTALL_PATH_PREFIX $OPENSSL_INSTALL_PATH_PREFIX 			| tr ',' '\n' 			| sort -u 			| grep -v '^$\|lib\(crypto\|ssl\)' 			| awk 'system("test -e /usr/local/lib/" $1) == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-cache --virtual .otp-run-deps $runDeps; 		sed -i.ORIG -e "/\.include.*fips/ s!.*!.include $OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/fipsmodule.cnf!" 		-e '/# fips =/s/.*/fips = fips_sect/' "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/openssl.cnf"; 	sed -i.ORIG -e '/^activate/s/^/#/' "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/fipsmodule.cnf"; 	[ "$(command -v openssl)" = "$OPENSSL_INSTALL_PATH_PREFIX/bin/openssl" ]; 	openssl version; 	openssl version -d; 		erl -noshell -eval 'ok = crypto:start(), ok = io:format("~p~n~n~p~n~n", [crypto:supports(), ssl:versions()]), init:stop().'; 		addgroup -g 101 -S rabbitmq; 	adduser -u 100 -S -h "$RABBITMQ_DATA_DIR" -G rabbitmq rabbitmq; 	mkdir -p "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	chown -fR rabbitmq:rabbitmq "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	chmod 1777 "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	ln -sf "$RABBITMQ_DATA_DIR/.erlang.cookie" /root/.erlang.cookie; 		apk add --no-cache 		'su-exec>=0.2' 		bash 		procps 		tzdata # buildkit
# Mon, 28 Dec 2026 19:53:48 GMT
ENV RABBITMQ_VERSION=4.4.2
# Mon, 28 Dec 2026 19:53:48 GMT
ENV RABBITMQ_PGP_KEY_ID=0x0A9AF2115F4687BD29803A206B73A36E6026DFCA
# Mon, 28 Dec 2026 19:53:48 GMT
ENV RABBITMQ_HOME=/opt/rabbitmq
# Mon, 28 Dec 2026 19:53:48 GMT
ENV PATH=/opt/rabbitmq/sbin:/opt/erlang/bin:/opt/openssl/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 19:53:55 GMT
RUN set -eux; 	mkdir -p /usr/local/src; 		apk add --no-cache --virtual .build-deps 		gnupg 		xz 	; 		RABBITMQ_SOURCE_URL="https://github.com/rabbitmq/rabbitmq-server/releases/download/v$RABBITMQ_VERSION/rabbitmq-server-generic-unix-latest-toolchain-$RABBITMQ_VERSION.tar.xz"; 	RABBITMQ_PATH="/usr/local/src/rabbitmq-$RABBITMQ_VERSION"; 		wget --output-document "$RABBITMQ_PATH.tar.xz.asc" "$RABBITMQ_SOURCE_URL.asc"; 	wget --output-document "$RABBITMQ_PATH.tar.xz" "$RABBITMQ_SOURCE_URL"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$RABBITMQ_PGP_KEY_ID"; 	gpg --batch --verify "$RABBITMQ_PATH.tar.xz.asc" "$RABBITMQ_PATH.tar.xz"; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		mkdir -p "$RABBITMQ_HOME"; 	tar --extract --file "$RABBITMQ_PATH.tar.xz" --directory "$RABBITMQ_HOME" --strip-components 1; 	rm -rf "$RABBITMQ_PATH"*; 	grep -qE '^SYS_PREFIX=\$\{RABBITMQ_HOME\}$' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	sed -i 's/^SYS_PREFIX=.*$/SYS_PREFIX=/' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	grep -qE '^SYS_PREFIX=$' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	chown -R rabbitmq:rabbitmq "$RABBITMQ_HOME"; 		apk del --no-network .build-deps; 		[ ! -e "$RABBITMQ_DATA_DIR/.erlang.cookie" ]; 	su-exec rabbitmq rabbitmqctl help; 	su-exec rabbitmq rabbitmqctl list_ciphers; 	su-exec rabbitmq rabbitmq-plugins list; 	rm "$RABBITMQ_DATA_DIR/.erlang.cookie" # buildkit
# Mon, 28 Dec 2026 19:53:55 GMT
RUN su-exec rabbitmq rabbitmq-plugins enable --offline rabbitmq_prometheus # buildkit
# Mon, 28 Dec 2026 19:53:55 GMT
RUN ln -sf /opt/rabbitmq/plugins /plugins # buildkit
# Mon, 28 Dec 2026 19:53:55 GMT
ENV HOME=/var/lib/rabbitmq
# Mon, 28 Dec 2026 19:53:55 GMT
VOLUME [/var/lib/rabbitmq]
# Mon, 28 Dec 2026 19:53:55 GMT
ENV LANG=C.UTF-8 LANGUAGE=C.UTF-8 LC_ALL=C.UTF-8
# Mon, 28 Dec 2026 19:53:55 GMT
ENV RUNNING_UNDER_SYSTEMD=true
# Mon, 28 Dec 2026 19:53:55 GMT
COPY --chown=rabbitmq:rabbitmq 10-defaults.conf 20-management_agent.disable_metrics_collector.conf /etc/rabbitmq/conf.d/ # buildkit
# Mon, 28 Dec 2026 19:53:55 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 28 Dec 2026 19:53:55 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 28 Dec 2026 19:53:55 GMT
EXPOSE map[15691/tcp:{} 15692/tcp:{} 25672/tcp:{} 4369/tcp:{} 5671/tcp:{} 5672/tcp:{}]
# Mon, 28 Dec 2026 19:53:55 GMT
CMD ["rabbitmq-server"]
```

-	Layers:
	-	`sha256:8d55b18cae02c445238bb1368423f924a6b74b9e8568a68f85e1f460fa651d67`  
		Last Modified: Wed, 16 Dec 2026 01:12:42 GMT  
		Size: 3.7 MB (3696229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0cfe079c6541acffafa8204c174af87ddef5f1cf38ded7d73cd633a320f354ff`  
		Last Modified: Mon, 28 Dec 2026 19:55:00 GMT  
		Size: 38.6 MB (38629282 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e5edd8c8f73b4a69dc6b6024f90feacca1fedaac0128fc0f94197f0a0eed0e8e`  
		Last Modified: Mon, 28 Dec 2026 19:54:59 GMT  
		Size: 9.2 MB (9236740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0da3066f4e6b8d4343e0732f4c8cbd721371ad5bf72e1d03555917ac405c7c48`  
		Last Modified: Mon, 28 Dec 2026 19:54:59 GMT  
		Size: 1.4 MB (1428196 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fce7ccb91e12112ebfc3f14bf0dde0d270aae4c73e1709ed8054b3ce107417e7`  
		Last Modified: Mon, 28 Dec 2026 19:55:00 GMT  
		Size: 27.1 MB (27129925 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4479c888257b3e42184e8e269a55e918cbba8194cd958b634daff0e1c18eedf4`  
		Last Modified: Mon, 28 Dec 2026 19:55:00 GMT  
		Size: 192.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:86e017519e14f13bc2c3ea2ec8cfdd17efc58cd8a6e68e43683c472371e8fa09`  
		Last Modified: Mon, 28 Dec 2026 19:55:01 GMT  
		Size: 109.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:54327f7aa528ce4d27c8dc36852ec18c3a85274a9e2f7152105911f39cf81542`  
		Last Modified: Mon, 28 Dec 2026 19:55:01 GMT  
		Size: 618.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6de5e07d895141f424252e84096c0ba8283cc104bc6e6c420b2f069f28fa9747`  
		Last Modified: Mon, 28 Dec 2026 19:55:01 GMT  
		Size: 829.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rabbitmq:4-alpine` - unknown; unknown

```console
$ docker pull rabbitmq@sha256:09ffd104ccdaf1970f0e91b56795088e52c2c51186b60ebb2175eafab586dfbc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.1 MB (7126198 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:533b77f757d75fd265a61c7498458ef468b8839ade4468eebfb56561a70f814d`

```dockerfile
```

-	Layers:
	-	`sha256:5cf03c63bb705b3dbcc4f76825070603ae7b53a9ad20d59df268353889a484e6`  
		Last Modified: Mon, 28 Dec 2026 19:54:59 GMT  
		Size: 686.8 KB (686750 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:414eb6905e02de70ebe001bfda4268d139b0b7ea5616e653ca8cb68f6bfb13c8`  
		Last Modified: Mon, 28 Dec 2026 19:54:59 GMT  
		Size: 3.3 MB (3282626 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9749c8c8a68a011b7aed79a7db8fc1ba5a0187f3ca1590c9be5d815b600d8b76`  
		Last Modified: Mon, 28 Dec 2026 19:54:59 GMT  
		Size: 3.1 MB (3096569 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:098e5823b88735e3c5ad37f763a88e14f2ecc65313fcefa902e1be2a9270c386`  
		Last Modified: Mon, 28 Dec 2026 19:54:59 GMT  
		Size: 60.3 KB (60253 bytes)  
		MIME: application/vnd.in-toto+json

### `rabbitmq:4-alpine` - linux; ppc64le

```console
$ docker pull rabbitmq@sha256:02068bf1f114e6a66070425eb5d794d71429c9f423b84ea23c581e7179e701d3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **81.7 MB (81700011 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f4622d6bb353b2acf1ba70221eb84e0d99fb682dd8bfc7a2e2ba83af600ebd3e`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["rabbitmq-server"]`

```dockerfile
# Wed, 16 Dec 2026 01:26:28 GMT
ADD alpine-minirootfs-3.25.1-ppc64le.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:26:28 GMT
CMD ["/bin/sh"]
# Mon, 28 Dec 2026 19:57:28 GMT
ENV ERLANG_INSTALL_PATH_PREFIX=/opt/erlang
# Mon, 28 Dec 2026 19:57:28 GMT
ENV OPENSSL_INSTALL_PATH_PREFIX=/opt/openssl
# Mon, 28 Dec 2026 19:57:28 GMT
COPY /opt/erlang /opt/erlang # buildkit
# Mon, 28 Dec 2026 19:57:29 GMT
COPY /opt/openssl /opt/openssl # buildkit
# Mon, 28 Dec 2026 19:57:29 GMT
ENV PATH=/opt/erlang/bin:/opt/openssl/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 19:57:29 GMT
ENV RABBITMQ_DATA_DIR=/var/lib/rabbitmq
# Mon, 28 Dec 2026 19:57:32 GMT
RUN set -eux; 	ln -vsf /etc/ssl/certs /etc/ssl/private "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl"; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive $ERLANG_INSTALL_PATH_PREFIX $OPENSSL_INSTALL_PATH_PREFIX 			| tr ',' '\n' 			| sort -u 			| grep -v '^$\|lib\(crypto\|ssl\)' 			| awk 'system("test -e /usr/local/lib/" $1) == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-cache --virtual .otp-run-deps $runDeps; 		sed -i.ORIG -e "/\.include.*fips/ s!.*!.include $OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/fipsmodule.cnf!" 		-e '/# fips =/s/.*/fips = fips_sect/' "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/openssl.cnf"; 	sed -i.ORIG -e '/^activate/s/^/#/' "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/fipsmodule.cnf"; 	[ "$(command -v openssl)" = "$OPENSSL_INSTALL_PATH_PREFIX/bin/openssl" ]; 	openssl version; 	openssl version -d; 		erl -noshell -eval 'ok = crypto:start(), ok = io:format("~p~n~n~p~n~n", [crypto:supports(), ssl:versions()]), init:stop().'; 		addgroup -g 101 -S rabbitmq; 	adduser -u 100 -S -h "$RABBITMQ_DATA_DIR" -G rabbitmq rabbitmq; 	mkdir -p "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	chown -fR rabbitmq:rabbitmq "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	chmod 1777 "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	ln -sf "$RABBITMQ_DATA_DIR/.erlang.cookie" /root/.erlang.cookie; 		apk add --no-cache 		'su-exec>=0.2' 		bash 		procps 		tzdata # buildkit
# Mon, 28 Dec 2026 19:57:32 GMT
ENV RABBITMQ_VERSION=4.4.2
# Mon, 28 Dec 2026 19:57:32 GMT
ENV RABBITMQ_PGP_KEY_ID=0x0A9AF2115F4687BD29803A206B73A36E6026DFCA
# Mon, 28 Dec 2026 19:57:32 GMT
ENV RABBITMQ_HOME=/opt/rabbitmq
# Mon, 28 Dec 2026 19:57:32 GMT
ENV PATH=/opt/rabbitmq/sbin:/opt/erlang/bin:/opt/openssl/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 19:57:44 GMT
RUN set -eux; 	mkdir -p /usr/local/src; 		apk add --no-cache --virtual .build-deps 		gnupg 		xz 	; 		RABBITMQ_SOURCE_URL="https://github.com/rabbitmq/rabbitmq-server/releases/download/v$RABBITMQ_VERSION/rabbitmq-server-generic-unix-latest-toolchain-$RABBITMQ_VERSION.tar.xz"; 	RABBITMQ_PATH="/usr/local/src/rabbitmq-$RABBITMQ_VERSION"; 		wget --output-document "$RABBITMQ_PATH.tar.xz.asc" "$RABBITMQ_SOURCE_URL.asc"; 	wget --output-document "$RABBITMQ_PATH.tar.xz" "$RABBITMQ_SOURCE_URL"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$RABBITMQ_PGP_KEY_ID"; 	gpg --batch --verify "$RABBITMQ_PATH.tar.xz.asc" "$RABBITMQ_PATH.tar.xz"; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		mkdir -p "$RABBITMQ_HOME"; 	tar --extract --file "$RABBITMQ_PATH.tar.xz" --directory "$RABBITMQ_HOME" --strip-components 1; 	rm -rf "$RABBITMQ_PATH"*; 	grep -qE '^SYS_PREFIX=\$\{RABBITMQ_HOME\}$' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	sed -i 's/^SYS_PREFIX=.*$/SYS_PREFIX=/' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	grep -qE '^SYS_PREFIX=$' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	chown -R rabbitmq:rabbitmq "$RABBITMQ_HOME"; 		apk del --no-network .build-deps; 		[ ! -e "$RABBITMQ_DATA_DIR/.erlang.cookie" ]; 	su-exec rabbitmq rabbitmqctl help; 	su-exec rabbitmq rabbitmqctl list_ciphers; 	su-exec rabbitmq rabbitmq-plugins list; 	rm "$RABBITMQ_DATA_DIR/.erlang.cookie" # buildkit
# Mon, 28 Dec 2026 19:57:47 GMT
RUN su-exec rabbitmq rabbitmq-plugins enable --offline rabbitmq_prometheus # buildkit
# Mon, 28 Dec 2026 19:57:47 GMT
RUN ln -sf /opt/rabbitmq/plugins /plugins # buildkit
# Mon, 28 Dec 2026 19:57:47 GMT
ENV HOME=/var/lib/rabbitmq
# Mon, 28 Dec 2026 19:57:47 GMT
VOLUME [/var/lib/rabbitmq]
# Mon, 28 Dec 2026 19:57:47 GMT
ENV LANG=C.UTF-8 LANGUAGE=C.UTF-8 LC_ALL=C.UTF-8
# Mon, 28 Dec 2026 19:57:47 GMT
ENV RUNNING_UNDER_SYSTEMD=true
# Mon, 28 Dec 2026 19:57:48 GMT
COPY --chown=rabbitmq:rabbitmq 10-defaults.conf 20-management_agent.disable_metrics_collector.conf /etc/rabbitmq/conf.d/ # buildkit
# Mon, 28 Dec 2026 19:57:49 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 28 Dec 2026 19:57:49 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 28 Dec 2026 19:57:49 GMT
EXPOSE map[15691/tcp:{} 15692/tcp:{} 25672/tcp:{} 4369/tcp:{} 5671/tcp:{} 5672/tcp:{}]
# Mon, 28 Dec 2026 19:57:49 GMT
CMD ["rabbitmq-server"]
```

-	Layers:
	-	`sha256:7d45215827e4f54f84a7b15819e1a0c24cf6f91b8a64460e75da22a804d96ed4`  
		Last Modified: Wed, 16 Dec 2026 01:26:47 GMT  
		Size: 3.8 MB (3838581 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c9563d8cf9db4372dc83e07e3d0cd1f2c5328c5b71797b488787f5b9ad7f816b`  
		Last Modified: Mon, 28 Dec 2026 20:00:26 GMT  
		Size: 39.2 MB (39165824 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:388910505f0d3e72a301253c53891d4f89f36dfbf425d443223529a9adf1af48`  
		Last Modified: Mon, 28 Dec 2026 20:00:25 GMT  
		Size: 10.0 MB (10005358 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:df88b1c91d7c43c070278e1e95d0843b7c02cce2b56f813463db674e9e14e6c2`  
		Last Modified: Mon, 28 Dec 2026 20:00:24 GMT  
		Size: 1.6 MB (1558477 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:89813b3107cfdaac6dbed30917752d28a6f37e0d2b831b4ad1c01006d724993a`  
		Last Modified: Mon, 28 Dec 2026 20:00:26 GMT  
		Size: 27.1 MB (27130017 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b7c31d2fe39c6e0711325701daaa0a91e4368e11e0e7563c07a16f70fbce37e`  
		Last Modified: Mon, 28 Dec 2026 20:00:26 GMT  
		Size: 193.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d7061ae5718c7dba10b332b92b2e3dd64881cd7e5318a5f48baf376b4c6bfe34`  
		Last Modified: Mon, 28 Dec 2026 20:00:26 GMT  
		Size: 109.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1e046e07dd38e3d076a5c460d8dad66783b99316ca2ca618ca8233914c9a8f73`  
		Last Modified: Mon, 28 Dec 2026 20:00:27 GMT  
		Size: 623.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7a1e517c121391cc546c1a64097e6d2da93c1cbf36ae56a24639f413278744c3`  
		Last Modified: Mon, 28 Dec 2026 20:00:27 GMT  
		Size: 829.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rabbitmq:4-alpine` - unknown; unknown

```console
$ docker pull rabbitmq@sha256:4c88e9ffb6d2ef90880123c91ef1c34aeb1a475eb6ad39a2d9e756a4dbdfe107
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.2 MB (7151460 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c173a2c3aa0dbc959e2359c1950aa7c492a26a9eb1e777bea03007d2e7803477`

```dockerfile
```

-	Layers:
	-	`sha256:cd0a11396af8cfb24a84ae0c3222955e40b038b67fd132d624cfcd99e27653f1`  
		Last Modified: Mon, 28 Dec 2026 20:00:24 GMT  
		Size: 687.0 KB (687025 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:83db02ebed92cb0019934019898ddaf314bed927a389b7af75c575e1bad4ac5f`  
		Last Modified: Mon, 28 Dec 2026 20:00:24 GMT  
		Size: 3.3 MB (3295729 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:addb9b1f1ec7af2647145dc12a1ae34b3f18a0e2e6acb8b753bec6ce4cd8c5af`  
		Last Modified: Mon, 28 Dec 2026 20:00:24 GMT  
		Size: 3.1 MB (3108337 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c650f2c3d899d9f980e520033663807a426d64064f856900dff412987ba03cf9`  
		Last Modified: Mon, 28 Dec 2026 20:00:24 GMT  
		Size: 60.4 KB (60369 bytes)  
		MIME: application/vnd.in-toto+json

### `rabbitmq:4-alpine` - linux; riscv64

```console
$ docker pull rabbitmq@sha256:5050ea783f70bbc4fd6bb8a62bcce9708cae2d2c9cff679a5c2dab5609178a47
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **86.1 MB (86082733 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3028dac08a949e49af37ddb78957ab03d7ec7c5b6bfcfb79b11676c7d7ce11a9`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["rabbitmq-server"]`

```dockerfile
# Wed, 16 Dec 2026 01:38:20 GMT
ADD alpine-minirootfs-3.25.1-riscv64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:38:20 GMT
CMD ["/bin/sh"]
# Fri, 18 Dec 2026 04:18:27 GMT
ENV ERLANG_INSTALL_PATH_PREFIX=/opt/erlang
# Fri, 18 Dec 2026 04:18:27 GMT
ENV OPENSSL_INSTALL_PATH_PREFIX=/opt/openssl
# Fri, 18 Dec 2026 04:18:27 GMT
COPY /opt/erlang /opt/erlang # buildkit
# Fri, 18 Dec 2026 04:18:28 GMT
COPY /opt/openssl /opt/openssl # buildkit
# Fri, 18 Dec 2026 04:18:28 GMT
ENV PATH=/opt/erlang/bin:/opt/openssl/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 18 Dec 2026 04:18:28 GMT
ENV RABBITMQ_DATA_DIR=/var/lib/rabbitmq
# Fri, 18 Dec 2026 04:18:37 GMT
RUN set -eux; 	ln -vsf /etc/ssl/certs /etc/ssl/private "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl"; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive $ERLANG_INSTALL_PATH_PREFIX $OPENSSL_INSTALL_PATH_PREFIX 			| tr ',' '\n' 			| sort -u 			| grep -v '^$\|lib\(crypto\|ssl\)' 			| awk 'system("test -e /usr/local/lib/" $1) == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-cache --virtual .otp-run-deps $runDeps; 		sed -i.ORIG -e "/\.include.*fips/ s!.*!.include $OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/fipsmodule.cnf!" 		-e '/# fips =/s/.*/fips = fips_sect/' "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/openssl.cnf"; 	sed -i.ORIG -e '/^activate/s/^/#/' "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/fipsmodule.cnf"; 	[ "$(command -v openssl)" = "$OPENSSL_INSTALL_PATH_PREFIX/bin/openssl" ]; 	openssl version; 	openssl version -d; 		erl -noshell -eval 'ok = crypto:start(), ok = io:format("~p~n~n~p~n~n", [crypto:supports(), ssl:versions()]), init:stop().'; 		addgroup -g 101 -S rabbitmq; 	adduser -u 100 -S -h "$RABBITMQ_DATA_DIR" -G rabbitmq rabbitmq; 	mkdir -p "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	chown -fR rabbitmq:rabbitmq "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	chmod 1777 "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	ln -sf "$RABBITMQ_DATA_DIR/.erlang.cookie" /root/.erlang.cookie; 		apk add --no-cache 		'su-exec>=0.2' 		bash 		procps 		tzdata # buildkit
# Fri, 18 Dec 2026 04:18:37 GMT
ENV RABBITMQ_VERSION=4.4.2
# Fri, 18 Dec 2026 04:18:37 GMT
ENV RABBITMQ_PGP_KEY_ID=0x0A9AF2115F4687BD29803A206B73A36E6026DFCA
# Fri, 18 Dec 2026 04:18:37 GMT
ENV RABBITMQ_HOME=/opt/rabbitmq
# Fri, 18 Dec 2026 04:18:37 GMT
ENV PATH=/opt/rabbitmq/sbin:/opt/erlang/bin:/opt/openssl/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 18 Dec 2026 04:19:21 GMT
RUN set -eux; 	mkdir -p /usr/local/src; 		apk add --no-cache --virtual .build-deps 		gnupg 		xz 	; 		RABBITMQ_SOURCE_URL="https://github.com/rabbitmq/rabbitmq-server/releases/download/v$RABBITMQ_VERSION/rabbitmq-server-generic-unix-latest-toolchain-$RABBITMQ_VERSION.tar.xz"; 	RABBITMQ_PATH="/usr/local/src/rabbitmq-$RABBITMQ_VERSION"; 		wget --output-document "$RABBITMQ_PATH.tar.xz.asc" "$RABBITMQ_SOURCE_URL.asc"; 	wget --output-document "$RABBITMQ_PATH.tar.xz" "$RABBITMQ_SOURCE_URL"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$RABBITMQ_PGP_KEY_ID"; 	gpg --batch --verify "$RABBITMQ_PATH.tar.xz.asc" "$RABBITMQ_PATH.tar.xz"; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		mkdir -p "$RABBITMQ_HOME"; 	tar --extract --file "$RABBITMQ_PATH.tar.xz" --directory "$RABBITMQ_HOME" --strip-components 1; 	rm -rf "$RABBITMQ_PATH"*; 	grep -qE '^SYS_PREFIX=\$\{RABBITMQ_HOME\}$' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	sed -i 's/^SYS_PREFIX=.*$/SYS_PREFIX=/' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	grep -qE '^SYS_PREFIX=$' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	chown -R rabbitmq:rabbitmq "$RABBITMQ_HOME"; 		apk del --no-network .build-deps; 		[ ! -e "$RABBITMQ_DATA_DIR/.erlang.cookie" ]; 	su-exec rabbitmq rabbitmqctl help; 	su-exec rabbitmq rabbitmqctl list_ciphers; 	su-exec rabbitmq rabbitmq-plugins list; 	rm "$RABBITMQ_DATA_DIR/.erlang.cookie" # buildkit
# Fri, 18 Dec 2026 04:19:30 GMT
RUN su-exec rabbitmq rabbitmq-plugins enable --offline rabbitmq_prometheus # buildkit
# Fri, 18 Dec 2026 04:19:31 GMT
RUN ln -sf /opt/rabbitmq/plugins /plugins # buildkit
# Fri, 18 Dec 2026 04:19:31 GMT
ENV HOME=/var/lib/rabbitmq
# Fri, 18 Dec 2026 04:19:31 GMT
VOLUME [/var/lib/rabbitmq]
# Fri, 18 Dec 2026 04:19:31 GMT
ENV LANG=C.UTF-8 LANGUAGE=C.UTF-8 LC_ALL=C.UTF-8
# Fri, 18 Dec 2026 04:19:31 GMT
ENV RUNNING_UNDER_SYSTEMD=true
# Fri, 18 Dec 2026 04:19:31 GMT
COPY --chown=rabbitmq:rabbitmq 10-defaults.conf 20-management_agent.disable_metrics_collector.conf /etc/rabbitmq/conf.d/ # buildkit
# Fri, 18 Dec 2026 04:19:31 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 18 Dec 2026 04:19:31 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 18 Dec 2026 04:19:31 GMT
EXPOSE map[15691/tcp:{} 15692/tcp:{} 25672/tcp:{} 4369/tcp:{} 5671/tcp:{} 5672/tcp:{}]
# Fri, 18 Dec 2026 04:19:31 GMT
CMD ["rabbitmq-server"]
```

-	Layers:
	-	`sha256:b3ef933f454808f8384f7f8545aaaa8c27a19fbf1669cb69fcc6d314c5eb0d64`  
		Last Modified: Wed, 16 Dec 2026 01:38:50 GMT  
		Size: 3.6 MB (3599252 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c64e48624155c3d3da5e6da53d0717975448de72df0824eac69e1194a5225dd6`  
		Last Modified: Fri, 18 Dec 2026 04:42:09 GMT  
		Size: 43.0 MB (43042324 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:10125e4198ecd1cb085003ab176ea06d8cd6aa3ea4503639541ed6846a9cbbc5`  
		Last Modified: Fri, 18 Dec 2026 04:42:00 GMT  
		Size: 10.8 MB (10843976 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98b6fc6aa7cca39f67918721238fe60df30003e0bfad76294cd67be3bfba4d9f`  
		Last Modified: Fri, 18 Dec 2026 04:41:56 GMT  
		Size: 1.5 MB (1464299 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:97b2c7416205d3d92c052b7dc11bd019be4fe3a92dfb8a247cf11ccab8808b36`  
		Last Modified: Fri, 18 Dec 2026 04:42:06 GMT  
		Size: 27.1 MB (27131126 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3fc8a2b31eacba08adbc4b8fdb95560daa676e0019e0ad6ddc14480b9f9fac9`  
		Last Modified: Fri, 18 Dec 2026 04:41:59 GMT  
		Size: 192.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b645ad2c5fbe2305d23c95cc271bd771bd852abfa7b7ea329f2495a7f901765`  
		Last Modified: Fri, 18 Dec 2026 04:42:01 GMT  
		Size: 109.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:020e8f070836b00532b3210b27491e0198291465adfbcd4953d0b1cc7cf35f03`  
		Last Modified: Fri, 18 Dec 2026 04:42:02 GMT  
		Size: 622.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb49b8c7171c0cd6511472d579a3b57db2d8f2f8403d899cfc13e54f4602c0f6`  
		Last Modified: Fri, 18 Dec 2026 04:42:03 GMT  
		Size: 833.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rabbitmq:4-alpine` - unknown; unknown

```console
$ docker pull rabbitmq@sha256:2aaaea670761b26fb98d426ac5fa556ac7cb23146933f9a2fbbd9d8ea75bad14
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.2 MB (7231442 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b31efafdf336145c5117b88162a83e1944c151d78cc0f02a9adf88c0178131b9`

```dockerfile
```

-	Layers:
	-	`sha256:16369246e352944442a548d3295f24b4784b94e8c301c4c334e1bfb0670e6652`  
		Last Modified: Fri, 18 Dec 2026 04:41:55 GMT  
		Size: 690.2 KB (690221 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0c5019aea2b772ca38c543611c211843e95f981100f8b5c38d59b4be6706b783`  
		Last Modified: Fri, 18 Dec 2026 04:41:57 GMT  
		Size: 3.3 MB (3333975 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4ca59e99e8c2c00473a96cd7d37ca2e1fe2b5b92b6dac50dae50236eda7b18c8`  
		Last Modified: Fri, 18 Dec 2026 04:41:57 GMT  
		Size: 3.1 MB (3146888 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a0f928c6df53743ccbfe0571535e37a5efeea0a5445a40ad8b8ef1b9784e058d`  
		Last Modified: Fri, 18 Dec 2026 04:41:54 GMT  
		Size: 60.4 KB (60358 bytes)  
		MIME: application/vnd.in-toto+json

### `rabbitmq:4-alpine` - linux; s390x

```console
$ docker pull rabbitmq@sha256:d434d444d6c3afb0ec49c0acfa8d5c71c10aea3680b1346c929f0e5747ff2307
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **79.9 MB (79898662 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:294134cd5d1527db6af045bc7661aca2c7013927e4b80034e047837e47c0697e`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["rabbitmq-server"]`

```dockerfile
# Wed, 16 Dec 2026 02:15:35 GMT
ADD alpine-minirootfs-3.25.1-s390x.tar.gz / # buildkit
# Wed, 16 Dec 2026 02:15:35 GMT
CMD ["/bin/sh"]
# Mon, 28 Dec 2026 19:53:01 GMT
ENV ERLANG_INSTALL_PATH_PREFIX=/opt/erlang
# Mon, 28 Dec 2026 19:53:01 GMT
ENV OPENSSL_INSTALL_PATH_PREFIX=/opt/openssl
# Mon, 28 Dec 2026 19:53:01 GMT
COPY /opt/erlang /opt/erlang # buildkit
# Mon, 28 Dec 2026 19:53:01 GMT
COPY /opt/openssl /opt/openssl # buildkit
# Mon, 28 Dec 2026 19:53:01 GMT
ENV PATH=/opt/erlang/bin:/opt/openssl/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 19:53:01 GMT
ENV RABBITMQ_DATA_DIR=/var/lib/rabbitmq
# Mon, 28 Dec 2026 19:53:03 GMT
RUN set -eux; 	ln -vsf /etc/ssl/certs /etc/ssl/private "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl"; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive $ERLANG_INSTALL_PATH_PREFIX $OPENSSL_INSTALL_PATH_PREFIX 			| tr ',' '\n' 			| sort -u 			| grep -v '^$\|lib\(crypto\|ssl\)' 			| awk 'system("test -e /usr/local/lib/" $1) == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-cache --virtual .otp-run-deps $runDeps; 		sed -i.ORIG -e "/\.include.*fips/ s!.*!.include $OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/fipsmodule.cnf!" 		-e '/# fips =/s/.*/fips = fips_sect/' "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/openssl.cnf"; 	sed -i.ORIG -e '/^activate/s/^/#/' "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/fipsmodule.cnf"; 	[ "$(command -v openssl)" = "$OPENSSL_INSTALL_PATH_PREFIX/bin/openssl" ]; 	openssl version; 	openssl version -d; 		erl -noshell -eval 'ok = crypto:start(), ok = io:format("~p~n~n~p~n~n", [crypto:supports(), ssl:versions()]), init:stop().'; 		addgroup -g 101 -S rabbitmq; 	adduser -u 100 -S -h "$RABBITMQ_DATA_DIR" -G rabbitmq rabbitmq; 	mkdir -p "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	chown -fR rabbitmq:rabbitmq "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	chmod 1777 "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	ln -sf "$RABBITMQ_DATA_DIR/.erlang.cookie" /root/.erlang.cookie; 		apk add --no-cache 		'su-exec>=0.2' 		bash 		procps 		tzdata # buildkit
# Mon, 28 Dec 2026 19:53:03 GMT
ENV RABBITMQ_VERSION=4.4.2
# Mon, 28 Dec 2026 19:53:03 GMT
ENV RABBITMQ_PGP_KEY_ID=0x0A9AF2115F4687BD29803A206B73A36E6026DFCA
# Mon, 28 Dec 2026 19:53:03 GMT
ENV RABBITMQ_HOME=/opt/rabbitmq
# Mon, 28 Dec 2026 19:53:03 GMT
ENV PATH=/opt/rabbitmq/sbin:/opt/erlang/bin:/opt/openssl/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 19:53:10 GMT
RUN set -eux; 	mkdir -p /usr/local/src; 		apk add --no-cache --virtual .build-deps 		gnupg 		xz 	; 		RABBITMQ_SOURCE_URL="https://github.com/rabbitmq/rabbitmq-server/releases/download/v$RABBITMQ_VERSION/rabbitmq-server-generic-unix-latest-toolchain-$RABBITMQ_VERSION.tar.xz"; 	RABBITMQ_PATH="/usr/local/src/rabbitmq-$RABBITMQ_VERSION"; 		wget --output-document "$RABBITMQ_PATH.tar.xz.asc" "$RABBITMQ_SOURCE_URL.asc"; 	wget --output-document "$RABBITMQ_PATH.tar.xz" "$RABBITMQ_SOURCE_URL"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$RABBITMQ_PGP_KEY_ID"; 	gpg --batch --verify "$RABBITMQ_PATH.tar.xz.asc" "$RABBITMQ_PATH.tar.xz"; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		mkdir -p "$RABBITMQ_HOME"; 	tar --extract --file "$RABBITMQ_PATH.tar.xz" --directory "$RABBITMQ_HOME" --strip-components 1; 	rm -rf "$RABBITMQ_PATH"*; 	grep -qE '^SYS_PREFIX=\$\{RABBITMQ_HOME\}$' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	sed -i 's/^SYS_PREFIX=.*$/SYS_PREFIX=/' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	grep -qE '^SYS_PREFIX=$' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	chown -R rabbitmq:rabbitmq "$RABBITMQ_HOME"; 		apk del --no-network .build-deps; 		[ ! -e "$RABBITMQ_DATA_DIR/.erlang.cookie" ]; 	su-exec rabbitmq rabbitmqctl help; 	su-exec rabbitmq rabbitmqctl list_ciphers; 	su-exec rabbitmq rabbitmq-plugins list; 	rm "$RABBITMQ_DATA_DIR/.erlang.cookie" # buildkit
# Mon, 28 Dec 2026 19:53:10 GMT
RUN su-exec rabbitmq rabbitmq-plugins enable --offline rabbitmq_prometheus # buildkit
# Mon, 28 Dec 2026 19:53:11 GMT
RUN ln -sf /opt/rabbitmq/plugins /plugins # buildkit
# Mon, 28 Dec 2026 19:53:11 GMT
ENV HOME=/var/lib/rabbitmq
# Mon, 28 Dec 2026 19:53:11 GMT
VOLUME [/var/lib/rabbitmq]
# Mon, 28 Dec 2026 19:53:11 GMT
ENV LANG=C.UTF-8 LANGUAGE=C.UTF-8 LC_ALL=C.UTF-8
# Mon, 28 Dec 2026 19:53:11 GMT
ENV RUNNING_UNDER_SYSTEMD=true
# Mon, 28 Dec 2026 19:53:11 GMT
COPY --chown=rabbitmq:rabbitmq 10-defaults.conf 20-management_agent.disable_metrics_collector.conf /etc/rabbitmq/conf.d/ # buildkit
# Mon, 28 Dec 2026 19:53:11 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 28 Dec 2026 19:53:11 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 28 Dec 2026 19:53:11 GMT
EXPOSE map[15691/tcp:{} 15692/tcp:{} 25672/tcp:{} 4369/tcp:{} 5671/tcp:{} 5672/tcp:{}]
# Mon, 28 Dec 2026 19:53:11 GMT
CMD ["rabbitmq-server"]
```

-	Layers:
	-	`sha256:15783d4c87e5d41f0ea054b413517fb28d6f042d5ac99a8bc085e8977891c600`  
		Last Modified: Wed, 16 Dec 2026 02:15:54 GMT  
		Size: 3.7 MB (3733046 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:59aea44079c6b4b654d11d675bfa288e9c13cbe0b242692dd3c8ff28579f4383`  
		Last Modified: Mon, 28 Dec 2026 19:54:57 GMT  
		Size: 39.1 MB (39123530 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7364e54a7752eb4db5331fe6ac517835daf64ea693b2f32496191d41f17c6f9b`  
		Last Modified: Mon, 28 Dec 2026 19:54:56 GMT  
		Size: 8.4 MB (8378991 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd46003fc67b55b48d9c5cabc9be6ea58c2ee8a7a46d48c22e0d1c95e5830d58`  
		Last Modified: Mon, 28 Dec 2026 19:54:55 GMT  
		Size: 1.5 MB (1531510 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:802f7087040f04b1fc7d386af62f0ebbb8623fefde73a6e4f58fe9fcd53dba97`  
		Last Modified: Mon, 28 Dec 2026 19:54:56 GMT  
		Size: 27.1 MB (27129834 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:41450ecb2cccc4b8b1639cdc95fd5df687cd51d81181a913921e39297c608f5e`  
		Last Modified: Mon, 28 Dec 2026 19:54:56 GMT  
		Size: 191.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d52d93d597bb149761bc478447c90573bd926a71d7da93c6e8d593f6d48aa807`  
		Last Modified: Mon, 28 Dec 2026 19:54:32 GMT  
		Size: 109.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:91e4d455be4629aaf52999624419bfdf5e569f4e161c76bdcf827ba33f6bf3cf`  
		Last Modified: Mon, 28 Dec 2026 19:54:57 GMT  
		Size: 621.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0222778a128c41bdf9c27412d2fed4ccc382c32e5294cb241bec552d26bad2fa`  
		Last Modified: Mon, 28 Dec 2026 19:54:58 GMT  
		Size: 830.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rabbitmq:4-alpine` - unknown; unknown

```console
$ docker pull rabbitmq@sha256:e74227098f88478e8231745f9feb9609239100828c597ecb57dcbddc61d06b0b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.9 MB (6924544 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f34ae3b2d9a765fc8e15e5790140183965390767694f7256207b5c4ef127aa98`

```dockerfile
```

-	Layers:
	-	`sha256:74da2c59f4c87ec5eebc247ff80d555ca863b9083c0ae035c937baf00e68b12a`  
		Last Modified: Mon, 28 Dec 2026 19:54:55 GMT  
		Size: 686.9 KB (686925 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cd370169571308f1a3a19c86956de29be5ee26fcf870b27b2c52995536eda033`  
		Last Modified: Mon, 28 Dec 2026 19:54:56 GMT  
		Size: 3.2 MB (3182339 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5a8a9f8d9967b186de323080ff55f00f515819b9bc794d6e14c7a836f4ba8b4d`  
		Last Modified: Mon, 28 Dec 2026 19:54:55 GMT  
		Size: 3.0 MB (2994977 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9ebd5722807f417062b13875daa3e8da7781050aea7d6863b544d19dcb391498`  
		Last Modified: Mon, 28 Dec 2026 19:54:55 GMT  
		Size: 60.3 KB (60303 bytes)  
		MIME: application/vnd.in-toto+json
