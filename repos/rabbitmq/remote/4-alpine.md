## `rabbitmq:4-alpine`

```console
$ docker pull rabbitmq@sha256:c71e1fed771e837b535e8dc6f54f09b6048190b71e85003d02afc07e6542f0df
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
$ docker pull rabbitmq@sha256:8d62b547dafcbae167c87cac2016e03eff132c6a8a4da891adb76120489dbd07
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **90.4 MB (90382856 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8ca3db783fe10b6d09f4b4b97a73d7e75adaf1919f72691972f1179419a46474`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["rabbitmq-server"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Tue, 01 Dec 2026 23:14:04 GMT
ENV ERLANG_INSTALL_PATH_PREFIX=/opt/erlang
# Tue, 01 Dec 2026 23:14:04 GMT
ENV OPENSSL_INSTALL_PATH_PREFIX=/opt/openssl
# Tue, 01 Dec 2026 23:14:04 GMT
COPY /opt/erlang /opt/erlang # buildkit
# Tue, 01 Dec 2026 23:14:04 GMT
COPY /opt/openssl /opt/openssl # buildkit
# Tue, 01 Dec 2026 23:14:04 GMT
ENV PATH=/opt/erlang/bin:/opt/openssl/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 23:14:04 GMT
ENV RABBITMQ_DATA_DIR=/var/lib/rabbitmq
# Tue, 01 Dec 2026 23:14:05 GMT
RUN set -eux; 	ln -vsf /etc/ssl/certs /etc/ssl/private "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl"; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive $ERLANG_INSTALL_PATH_PREFIX $OPENSSL_INSTALL_PATH_PREFIX 			| tr ',' '\n' 			| sort -u 			| grep -v '^$\|lib\(crypto\|ssl\)' 			| awk 'system("test -e /usr/local/lib/" $1) == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-cache --virtual .otp-run-deps $runDeps; 		sed -i.ORIG -e "/\.include.*fips/ s!.*!.include $OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/fipsmodule.cnf!" 		-e '/# fips =/s/.*/fips = fips_sect/' "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/openssl.cnf"; 	sed -i.ORIG -e '/^activate/s/^/#/' "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/fipsmodule.cnf"; 	[ "$(command -v openssl)" = "$OPENSSL_INSTALL_PATH_PREFIX/bin/openssl" ]; 	openssl version; 	openssl version -d; 		erl -noshell -eval 'ok = crypto:start(), ok = io:format("~p~n~n~p~n~n", [crypto:supports(), ssl:versions()]), init:stop().'; 		addgroup -g 101 -S rabbitmq; 	adduser -u 100 -S -h "$RABBITMQ_DATA_DIR" -G rabbitmq rabbitmq; 	mkdir -p "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	chown -fR rabbitmq:rabbitmq "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	chmod 1777 "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	ln -sf "$RABBITMQ_DATA_DIR/.erlang.cookie" /root/.erlang.cookie; 		apk add --no-cache 		'su-exec>=0.2' 		bash 		procps 		tzdata # buildkit
# Tue, 01 Dec 2026 23:14:05 GMT
ENV RABBITMQ_VERSION=4.4.1
# Tue, 01 Dec 2026 23:14:05 GMT
ENV RABBITMQ_PGP_KEY_ID=0x0A9AF2115F4687BD29803A206B73A36E6026DFCA
# Tue, 01 Dec 2026 23:14:05 GMT
ENV RABBITMQ_HOME=/opt/rabbitmq
# Tue, 01 Dec 2026 23:14:05 GMT
ENV PATH=/opt/rabbitmq/sbin:/opt/erlang/bin:/opt/openssl/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 23:14:12 GMT
RUN set -eux; 	mkdir -p /usr/local/src; 		apk add --no-cache --virtual .build-deps 		gnupg 		xz 	; 		RABBITMQ_SOURCE_URL="https://github.com/rabbitmq/rabbitmq-server/releases/download/v$RABBITMQ_VERSION/rabbitmq-server-generic-unix-latest-toolchain-$RABBITMQ_VERSION.tar.xz"; 	RABBITMQ_PATH="/usr/local/src/rabbitmq-$RABBITMQ_VERSION"; 		wget --output-document "$RABBITMQ_PATH.tar.xz.asc" "$RABBITMQ_SOURCE_URL.asc"; 	wget --output-document "$RABBITMQ_PATH.tar.xz" "$RABBITMQ_SOURCE_URL"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$RABBITMQ_PGP_KEY_ID"; 	gpg --batch --verify "$RABBITMQ_PATH.tar.xz.asc" "$RABBITMQ_PATH.tar.xz"; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		mkdir -p "$RABBITMQ_HOME"; 	tar --extract --file "$RABBITMQ_PATH.tar.xz" --directory "$RABBITMQ_HOME" --strip-components 1; 	rm -rf "$RABBITMQ_PATH"*; 	grep -qE '^SYS_PREFIX=\$\{RABBITMQ_HOME\}$' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	sed -i 's/^SYS_PREFIX=.*$/SYS_PREFIX=/' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	grep -qE '^SYS_PREFIX=$' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	chown -R rabbitmq:rabbitmq "$RABBITMQ_HOME"; 		apk del --no-network .build-deps; 		[ ! -e "$RABBITMQ_DATA_DIR/.erlang.cookie" ]; 	su-exec rabbitmq rabbitmqctl help; 	su-exec rabbitmq rabbitmqctl list_ciphers; 	su-exec rabbitmq rabbitmq-plugins list; 	rm "$RABBITMQ_DATA_DIR/.erlang.cookie" # buildkit
# Tue, 01 Dec 2026 23:14:12 GMT
RUN su-exec rabbitmq rabbitmq-plugins enable --offline rabbitmq_prometheus # buildkit
# Tue, 01 Dec 2026 23:14:13 GMT
RUN ln -sf /opt/rabbitmq/plugins /plugins # buildkit
# Tue, 01 Dec 2026 23:14:13 GMT
ENV HOME=/var/lib/rabbitmq
# Tue, 01 Dec 2026 23:14:13 GMT
VOLUME [/var/lib/rabbitmq]
# Tue, 01 Dec 2026 23:14:13 GMT
ENV LANG=C.UTF-8 LANGUAGE=C.UTF-8 LC_ALL=C.UTF-8
# Tue, 01 Dec 2026 23:14:13 GMT
ENV RUNNING_UNDER_SYSTEMD=true
# Tue, 01 Dec 2026 23:14:13 GMT
COPY --chown=rabbitmq:rabbitmq 10-defaults.conf 20-management_agent.disable_metrics_collector.conf /etc/rabbitmq/conf.d/ # buildkit
# Tue, 01 Dec 2026 23:14:13 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 01 Dec 2026 23:14:13 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 01 Dec 2026 23:14:13 GMT
EXPOSE map[15691/tcp:{} 15692/tcp:{} 25672/tcp:{} 4369/tcp:{} 5671/tcp:{} 5672/tcp:{}]
# Tue, 01 Dec 2026 23:14:13 GMT
CMD ["rabbitmq-server"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:202eccb9e3651e38dd8fedafd32e57cf33aa58468e9d934579aa10b821ef4930`  
		Last Modified: Tue, 01 Dec 2026 23:14:30 GMT  
		Size: 47.8 MB (47798686 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fd51452d026c171064c5708e188250aee091bc022bca3572b79fc2ba0befd364`  
		Last Modified: Tue, 01 Dec 2026 23:14:28 GMT  
		Size: 9.2 MB (9239864 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d2e9932b4b944fa53032fd51b00fc109126fef8d25071c6495a34926b412d55c`  
		Last Modified: Tue, 01 Dec 2026 23:14:28 GMT  
		Size: 2.5 MB (2479358 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c493f0506c66f56a5816e3de7010c74d2480bc0e261e6a62041b3745cc49646c`  
		Last Modified: Tue, 01 Dec 2026 23:14:29 GMT  
		Size: 27.0 MB (27009524 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7b7f591af37f9b62aa0147876428b67ebb7f8aa4747d0a83953ffaae150c3b10`  
		Last Modified: Tue, 01 Dec 2026 23:14:29 GMT  
		Size: 191.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3117b81c6b5ffd90c82c779ee555b2a2e5d64b3f4bdbb3d1fc35f90bb64b8827`  
		Last Modified: Tue, 01 Dec 2026 23:14:29 GMT  
		Size: 109.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8cf2b162496a36f2e60c158123ee36e4448bf760981168925719ce1330427128`  
		Last Modified: Tue, 01 Dec 2026 23:14:30 GMT  
		Size: 620.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:055cc8cad3766bfd87cdfe1e304ae5d8d9b368e66f92e8ab1748878b50530204`  
		Last Modified: Tue, 01 Dec 2026 23:14:30 GMT  
		Size: 831.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rabbitmq:4-alpine` - unknown; unknown

```console
$ docker pull rabbitmq@sha256:31c0e4208c7fc99ffb814a3ea32905e6f6cf7b15c81a2e591ee3932fb6b57699
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.0 MB (7020007 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b264ee088192d511324112ab08677f2d6305fc82687186c9056f52cf5758d461`

```dockerfile
```

-	Layers:
	-	`sha256:e7768b8181633c5d79d189d3498769519ee4a6d411179d0d2d5cd3363ee97b5e`  
		Last Modified: Tue, 01 Dec 2026 23:14:28 GMT  
		Size: 675.7 KB (675656 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:49face570c5adcb03c1efaba0da5575e46b79e5b1877d2bc401275266f030e89`  
		Last Modified: Tue, 01 Dec 2026 23:14:28 GMT  
		Size: 3.2 MB (3218349 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fe4d93930784bc15214abdc7b5c8d3235da75011c6a9246309f1b213260875d4`  
		Last Modified: Tue, 01 Dec 2026 23:14:28 GMT  
		Size: 3.1 MB (3065699 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d2181ead1b2f40c079ff5e4077e5072974f0dc5ccd2ba888aa2d24d59a0564be`  
		Last Modified: Tue, 01 Dec 2026 23:14:28 GMT  
		Size: 60.3 KB (60303 bytes)  
		MIME: application/vnd.in-toto+json

### `rabbitmq:4-alpine` - linux; arm variant v6

```console
$ docker pull rabbitmq@sha256:4fcf2385c05561332903baaaf8222f5bc9fb72eed695580b198929b97448a52b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **78.4 MB (78393258 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9ee74a71cf49bf26effa59b417979fa7a27cfb4114654fc0d275a9a1fa26497d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["rabbitmq-server"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:33 GMT
ADD alpine-minirootfs-3.24.4-armhf.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:33 GMT
CMD ["/bin/sh"]
# Tue, 01 Dec 2026 23:20:12 GMT
ENV ERLANG_INSTALL_PATH_PREFIX=/opt/erlang
# Tue, 01 Dec 2026 23:20:12 GMT
ENV OPENSSL_INSTALL_PATH_PREFIX=/opt/openssl
# Tue, 01 Dec 2026 23:20:12 GMT
COPY /opt/erlang /opt/erlang # buildkit
# Tue, 01 Dec 2026 23:20:12 GMT
COPY /opt/openssl /opt/openssl # buildkit
# Tue, 01 Dec 2026 23:20:12 GMT
ENV PATH=/opt/erlang/bin:/opt/openssl/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 23:20:12 GMT
ENV RABBITMQ_DATA_DIR=/var/lib/rabbitmq
# Tue, 01 Dec 2026 23:20:14 GMT
RUN set -eux; 	ln -vsf /etc/ssl/certs /etc/ssl/private "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl"; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive $ERLANG_INSTALL_PATH_PREFIX $OPENSSL_INSTALL_PATH_PREFIX 			| tr ',' '\n' 			| sort -u 			| grep -v '^$\|lib\(crypto\|ssl\)' 			| awk 'system("test -e /usr/local/lib/" $1) == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-cache --virtual .otp-run-deps $runDeps; 		sed -i.ORIG -e "/\.include.*fips/ s!.*!.include $OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/fipsmodule.cnf!" 		-e '/# fips =/s/.*/fips = fips_sect/' "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/openssl.cnf"; 	sed -i.ORIG -e '/^activate/s/^/#/' "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/fipsmodule.cnf"; 	[ "$(command -v openssl)" = "$OPENSSL_INSTALL_PATH_PREFIX/bin/openssl" ]; 	openssl version; 	openssl version -d; 		erl -noshell -eval 'ok = crypto:start(), ok = io:format("~p~n~n~p~n~n", [crypto:supports(), ssl:versions()]), init:stop().'; 		addgroup -g 101 -S rabbitmq; 	adduser -u 100 -S -h "$RABBITMQ_DATA_DIR" -G rabbitmq rabbitmq; 	mkdir -p "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	chown -fR rabbitmq:rabbitmq "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	chmod 1777 "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	ln -sf "$RABBITMQ_DATA_DIR/.erlang.cookie" /root/.erlang.cookie; 		apk add --no-cache 		'su-exec>=0.2' 		bash 		procps 		tzdata # buildkit
# Tue, 01 Dec 2026 23:20:14 GMT
ENV RABBITMQ_VERSION=4.4.1
# Tue, 01 Dec 2026 23:20:14 GMT
ENV RABBITMQ_PGP_KEY_ID=0x0A9AF2115F4687BD29803A206B73A36E6026DFCA
# Tue, 01 Dec 2026 23:20:14 GMT
ENV RABBITMQ_HOME=/opt/rabbitmq
# Tue, 01 Dec 2026 23:20:14 GMT
ENV PATH=/opt/rabbitmq/sbin:/opt/erlang/bin:/opt/openssl/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 23:20:24 GMT
RUN set -eux; 	mkdir -p /usr/local/src; 		apk add --no-cache --virtual .build-deps 		gnupg 		xz 	; 		RABBITMQ_SOURCE_URL="https://github.com/rabbitmq/rabbitmq-server/releases/download/v$RABBITMQ_VERSION/rabbitmq-server-generic-unix-latest-toolchain-$RABBITMQ_VERSION.tar.xz"; 	RABBITMQ_PATH="/usr/local/src/rabbitmq-$RABBITMQ_VERSION"; 		wget --output-document "$RABBITMQ_PATH.tar.xz.asc" "$RABBITMQ_SOURCE_URL.asc"; 	wget --output-document "$RABBITMQ_PATH.tar.xz" "$RABBITMQ_SOURCE_URL"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$RABBITMQ_PGP_KEY_ID"; 	gpg --batch --verify "$RABBITMQ_PATH.tar.xz.asc" "$RABBITMQ_PATH.tar.xz"; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		mkdir -p "$RABBITMQ_HOME"; 	tar --extract --file "$RABBITMQ_PATH.tar.xz" --directory "$RABBITMQ_HOME" --strip-components 1; 	rm -rf "$RABBITMQ_PATH"*; 	grep -qE '^SYS_PREFIX=\$\{RABBITMQ_HOME\}$' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	sed -i 's/^SYS_PREFIX=.*$/SYS_PREFIX=/' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	grep -qE '^SYS_PREFIX=$' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	chown -R rabbitmq:rabbitmq "$RABBITMQ_HOME"; 		apk del --no-network .build-deps; 		[ ! -e "$RABBITMQ_DATA_DIR/.erlang.cookie" ]; 	su-exec rabbitmq rabbitmqctl help; 	su-exec rabbitmq rabbitmqctl list_ciphers; 	su-exec rabbitmq rabbitmq-plugins list; 	rm "$RABBITMQ_DATA_DIR/.erlang.cookie" # buildkit
# Tue, 01 Dec 2026 23:20:26 GMT
RUN su-exec rabbitmq rabbitmq-plugins enable --offline rabbitmq_prometheus # buildkit
# Tue, 01 Dec 2026 23:20:26 GMT
RUN ln -sf /opt/rabbitmq/plugins /plugins # buildkit
# Tue, 01 Dec 2026 23:20:26 GMT
ENV HOME=/var/lib/rabbitmq
# Tue, 01 Dec 2026 23:20:26 GMT
VOLUME [/var/lib/rabbitmq]
# Tue, 01 Dec 2026 23:20:26 GMT
ENV LANG=C.UTF-8 LANGUAGE=C.UTF-8 LC_ALL=C.UTF-8
# Tue, 01 Dec 2026 23:20:26 GMT
ENV RUNNING_UNDER_SYSTEMD=true
# Tue, 01 Dec 2026 23:20:26 GMT
COPY --chown=rabbitmq:rabbitmq 10-defaults.conf 20-management_agent.disable_metrics_collector.conf /etc/rabbitmq/conf.d/ # buildkit
# Tue, 01 Dec 2026 23:20:26 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 01 Dec 2026 23:20:26 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 01 Dec 2026 23:20:26 GMT
EXPOSE map[15691/tcp:{} 15692/tcp:{} 25672/tcp:{} 4369/tcp:{} 5671/tcp:{} 5672/tcp:{}]
# Tue, 01 Dec 2026 23:20:26 GMT
CMD ["rabbitmq-server"]
```

-	Layers:
	-	`sha256:bbbd9a2247710d6d877faf0dc146019901aef9271f5acb2dfc6fd59a9f3d0916`  
		Last Modified: Thu, 05 Nov 2026 18:00:37 GMT  
		Size: 3.6 MB (3558401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:089e8850142da1acf770383cb8ff9c6e434a1ca61aab9e7c4a60d056d0c97dcd`  
		Last Modified: Tue, 01 Dec 2026 23:20:33 GMT  
		Size: 38.5 MB (38492082 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:95e1f111ae03a6e867bc673b05b74e3928cc3d395324d21b76defa86f6ec27c9`  
		Last Modified: Tue, 01 Dec 2026 23:20:32 GMT  
		Size: 7.9 MB (7894790 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:441ec2a3f6f5b92a2809c03d3cd3b31b34e9272b811203b689268f4deb3afe26`  
		Last Modified: Tue, 01 Dec 2026 23:20:32 GMT  
		Size: 1.4 MB (1436734 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3ebe96ef2ad63d6ac64d4fed958dbc826649bfa1fa9396134adad13a3b75e65b`  
		Last Modified: Tue, 01 Dec 2026 23:20:33 GMT  
		Size: 27.0 MB (27009500 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d4238274f760e1e745d8581284cd8399b1d6271c38a9c21afb677c4ebd431fa6`  
		Last Modified: Tue, 01 Dec 2026 23:20:33 GMT  
		Size: 193.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c42317ca70f77e408b53778fc6ece4fb654c01dca82e00a03df735e55c6a765f`  
		Last Modified: Tue, 01 Dec 2026 23:20:34 GMT  
		Size: 109.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2fb0fd39fe838b55af245148cb1919d8315af73a3f7d47916f1ef9c7dc14a08a`  
		Last Modified: Tue, 01 Dec 2026 23:20:34 GMT  
		Size: 618.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb30a73d2ac5c8aaa7dc36c305b6faacb9248a484c90bd30db9b7283870a032e`  
		Last Modified: Tue, 01 Dec 2026 23:20:35 GMT  
		Size: 831.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rabbitmq:4-alpine` - unknown; unknown

```console
$ docker pull rabbitmq@sha256:e5942495e8b00e13db2c73071c045d019c839e17498540ff59db81925f3bdd3c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **60.3 KB (60285 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:391a91e929c4f91bbaff67d4a9733cc1388d2b7b13c0b339b8749a9b17485c21`

```dockerfile
```

-	Layers:
	-	`sha256:faec6e34e94a9dadeec22a2fc73cc9e75c2b56b077659bf9032063560b76e551`  
		Last Modified: Tue, 01 Dec 2026 23:20:32 GMT  
		Size: 60.3 KB (60285 bytes)  
		MIME: application/vnd.in-toto+json

### `rabbitmq:4-alpine` - linux; arm variant v7

```console
$ docker pull rabbitmq@sha256:baa2dcdf4c684f80d643cd0a1fff7a692e1faff8f5367d7af6aac952b1cd688b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **77.4 MB (77447359 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:afc72b174d0995499b59b4ee902095afffc16df6f91794e760f4643de5386d32`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["rabbitmq-server"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:33 GMT
ADD alpine-minirootfs-3.24.4-armv7.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:33 GMT
CMD ["/bin/sh"]
# Tue, 01 Dec 2026 23:22:28 GMT
ENV ERLANG_INSTALL_PATH_PREFIX=/opt/erlang
# Tue, 01 Dec 2026 23:22:28 GMT
ENV OPENSSL_INSTALL_PATH_PREFIX=/opt/openssl
# Tue, 01 Dec 2026 23:22:28 GMT
COPY /opt/erlang /opt/erlang # buildkit
# Tue, 01 Dec 2026 23:22:28 GMT
COPY /opt/openssl /opt/openssl # buildkit
# Tue, 01 Dec 2026 23:22:28 GMT
ENV PATH=/opt/erlang/bin:/opt/openssl/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 23:22:28 GMT
ENV RABBITMQ_DATA_DIR=/var/lib/rabbitmq
# Tue, 01 Dec 2026 23:22:29 GMT
RUN set -eux; 	ln -vsf /etc/ssl/certs /etc/ssl/private "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl"; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive $ERLANG_INSTALL_PATH_PREFIX $OPENSSL_INSTALL_PATH_PREFIX 			| tr ',' '\n' 			| sort -u 			| grep -v '^$\|lib\(crypto\|ssl\)' 			| awk 'system("test -e /usr/local/lib/" $1) == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-cache --virtual .otp-run-deps $runDeps; 		sed -i.ORIG -e "/\.include.*fips/ s!.*!.include $OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/fipsmodule.cnf!" 		-e '/# fips =/s/.*/fips = fips_sect/' "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/openssl.cnf"; 	sed -i.ORIG -e '/^activate/s/^/#/' "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/fipsmodule.cnf"; 	[ "$(command -v openssl)" = "$OPENSSL_INSTALL_PATH_PREFIX/bin/openssl" ]; 	openssl version; 	openssl version -d; 		erl -noshell -eval 'ok = crypto:start(), ok = io:format("~p~n~n~p~n~n", [crypto:supports(), ssl:versions()]), init:stop().'; 		addgroup -g 101 -S rabbitmq; 	adduser -u 100 -S -h "$RABBITMQ_DATA_DIR" -G rabbitmq rabbitmq; 	mkdir -p "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	chown -fR rabbitmq:rabbitmq "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	chmod 1777 "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	ln -sf "$RABBITMQ_DATA_DIR/.erlang.cookie" /root/.erlang.cookie; 		apk add --no-cache 		'su-exec>=0.2' 		bash 		procps 		tzdata # buildkit
# Tue, 01 Dec 2026 23:22:29 GMT
ENV RABBITMQ_VERSION=4.4.1
# Tue, 01 Dec 2026 23:22:29 GMT
ENV RABBITMQ_PGP_KEY_ID=0x0A9AF2115F4687BD29803A206B73A36E6026DFCA
# Tue, 01 Dec 2026 23:22:29 GMT
ENV RABBITMQ_HOME=/opt/rabbitmq
# Tue, 01 Dec 2026 23:22:29 GMT
ENV PATH=/opt/rabbitmq/sbin:/opt/erlang/bin:/opt/openssl/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 23:22:35 GMT
RUN set -eux; 	mkdir -p /usr/local/src; 		apk add --no-cache --virtual .build-deps 		gnupg 		xz 	; 		RABBITMQ_SOURCE_URL="https://github.com/rabbitmq/rabbitmq-server/releases/download/v$RABBITMQ_VERSION/rabbitmq-server-generic-unix-latest-toolchain-$RABBITMQ_VERSION.tar.xz"; 	RABBITMQ_PATH="/usr/local/src/rabbitmq-$RABBITMQ_VERSION"; 		wget --output-document "$RABBITMQ_PATH.tar.xz.asc" "$RABBITMQ_SOURCE_URL.asc"; 	wget --output-document "$RABBITMQ_PATH.tar.xz" "$RABBITMQ_SOURCE_URL"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$RABBITMQ_PGP_KEY_ID"; 	gpg --batch --verify "$RABBITMQ_PATH.tar.xz.asc" "$RABBITMQ_PATH.tar.xz"; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		mkdir -p "$RABBITMQ_HOME"; 	tar --extract --file "$RABBITMQ_PATH.tar.xz" --directory "$RABBITMQ_HOME" --strip-components 1; 	rm -rf "$RABBITMQ_PATH"*; 	grep -qE '^SYS_PREFIX=\$\{RABBITMQ_HOME\}$' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	sed -i 's/^SYS_PREFIX=.*$/SYS_PREFIX=/' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	grep -qE '^SYS_PREFIX=$' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	chown -R rabbitmq:rabbitmq "$RABBITMQ_HOME"; 		apk del --no-network .build-deps; 		[ ! -e "$RABBITMQ_DATA_DIR/.erlang.cookie" ]; 	su-exec rabbitmq rabbitmqctl help; 	su-exec rabbitmq rabbitmqctl list_ciphers; 	su-exec rabbitmq rabbitmq-plugins list; 	rm "$RABBITMQ_DATA_DIR/.erlang.cookie" # buildkit
# Tue, 01 Dec 2026 23:22:36 GMT
RUN su-exec rabbitmq rabbitmq-plugins enable --offline rabbitmq_prometheus # buildkit
# Tue, 01 Dec 2026 23:22:36 GMT
RUN ln -sf /opt/rabbitmq/plugins /plugins # buildkit
# Tue, 01 Dec 2026 23:22:36 GMT
ENV HOME=/var/lib/rabbitmq
# Tue, 01 Dec 2026 23:22:36 GMT
VOLUME [/var/lib/rabbitmq]
# Tue, 01 Dec 2026 23:22:36 GMT
ENV LANG=C.UTF-8 LANGUAGE=C.UTF-8 LC_ALL=C.UTF-8
# Tue, 01 Dec 2026 23:22:36 GMT
ENV RUNNING_UNDER_SYSTEMD=true
# Tue, 01 Dec 2026 23:22:36 GMT
COPY --chown=rabbitmq:rabbitmq 10-defaults.conf 20-management_agent.disable_metrics_collector.conf /etc/rabbitmq/conf.d/ # buildkit
# Tue, 01 Dec 2026 23:22:36 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 01 Dec 2026 23:22:36 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 01 Dec 2026 23:22:36 GMT
EXPOSE map[15691/tcp:{} 15692/tcp:{} 25672/tcp:{} 4369/tcp:{} 5671/tcp:{} 5672/tcp:{}]
# Tue, 01 Dec 2026 23:22:36 GMT
CMD ["rabbitmq-server"]
```

-	Layers:
	-	`sha256:65a28aac190acedef9641ef1fe0a534d87761f771c07944b54d40fcab2536913`  
		Last Modified: Thu, 05 Nov 2026 18:00:41 GMT  
		Size: 3.3 MB (3267733 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9a6b718572ddbe973a18ca5533a64fded5fb043106e26a2f9ede0adc3b00b072`  
		Last Modified: Tue, 01 Dec 2026 23:22:53 GMT  
		Size: 38.4 MB (38366714 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7b0bdacec3099d4510abce844d8e2a1e580ce169ac1fd19863485489c7a19062`  
		Last Modified: Tue, 01 Dec 2026 23:22:52 GMT  
		Size: 7.5 MB (7474742 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64ae385390520ab49ffa611be893c1695459cdf56c595ee20c01d29c669fd666`  
		Last Modified: Tue, 01 Dec 2026 23:22:52 GMT  
		Size: 1.3 MB (1327012 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6dab2120a82175a7d42a1a26c825ea74103d33d0b86b994a028600c53607f7b`  
		Last Modified: Tue, 01 Dec 2026 23:22:53 GMT  
		Size: 27.0 MB (27009408 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e5d275d09ce8fbcc19c4b9fd3302165672cd8a04a0b45bc659f05e0c54e2b85`  
		Last Modified: Tue, 01 Dec 2026 23:22:53 GMT  
		Size: 193.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:94a5b7c51636e89b7fc541cd1e3ae0c9ded4be4d42491c3bfb93e3e6cbbfae7f`  
		Last Modified: Tue, 01 Dec 2026 23:22:53 GMT  
		Size: 109.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8138c982fb4958b8c64a47803e83dc6c924257fd6f0a92eb90099baf88da5d9b`  
		Last Modified: Tue, 01 Dec 2026 23:22:54 GMT  
		Size: 618.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab88ba2715670bb93549ee57d5e4a595cc17ef54e118096ea2594c665d4d1a40`  
		Last Modified: Tue, 01 Dec 2026 23:22:54 GMT  
		Size: 830.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rabbitmq:4-alpine` - unknown; unknown

```console
$ docker pull rabbitmq@sha256:402a28d58248ffbab6d95767be8cc31531a9d82d4ef6d0965367cdd6d517bef3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.7 MB (6749772 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3d9669548e3acd88eacebd3e6a4d917f1fa40f727a261d645f5eed952fed38d6`

```dockerfile
```

-	Layers:
	-	`sha256:2906e3adc68262337cf3a7e1d05d213b4638d8bf903a9b9c428dc3baeb6b35ac`  
		Last Modified: Tue, 01 Dec 2026 23:22:52 GMT  
		Size: 673.8 KB (673787 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d4c8001a2da3b227cbb891b6507406a455b76a359a05c98aae4cee37a4fc446f`  
		Last Modified: Tue, 01 Dec 2026 23:22:52 GMT  
		Size: 3.1 MB (3084730 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6321e657b6a26f48461d86211320671120269b0df2ac05cf2d487bf4ac77defe`  
		Last Modified: Tue, 01 Dec 2026 23:22:52 GMT  
		Size: 2.9 MB (2930755 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:95a238c7d3015e686f2b99f8d1a650534d4ceec9e79650d2805050b09ba977e6`  
		Last Modified: Tue, 01 Dec 2026 23:22:52 GMT  
		Size: 60.5 KB (60500 bytes)  
		MIME: application/vnd.in-toto+json

### `rabbitmq:4-alpine` - linux; arm64 variant v8

```console
$ docker pull rabbitmq@sha256:8b473ad38992a234bebc6e6ac07661741fb464d19c3f36d40df0833751794a20
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **89.8 MB (89802711 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6283ab851b3bdb5b15e06d06d64fa17c2d32e69d3697e965435de1509f2d5538`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["rabbitmq-server"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Tue, 01 Dec 2026 23:14:33 GMT
ENV ERLANG_INSTALL_PATH_PREFIX=/opt/erlang
# Tue, 01 Dec 2026 23:14:33 GMT
ENV OPENSSL_INSTALL_PATH_PREFIX=/opt/openssl
# Tue, 01 Dec 2026 23:14:33 GMT
COPY /opt/erlang /opt/erlang # buildkit
# Tue, 01 Dec 2026 23:14:33 GMT
COPY /opt/openssl /opt/openssl # buildkit
# Tue, 01 Dec 2026 23:14:33 GMT
ENV PATH=/opt/erlang/bin:/opt/openssl/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 23:14:33 GMT
ENV RABBITMQ_DATA_DIR=/var/lib/rabbitmq
# Tue, 01 Dec 2026 23:14:35 GMT
RUN set -eux; 	ln -vsf /etc/ssl/certs /etc/ssl/private "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl"; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive $ERLANG_INSTALL_PATH_PREFIX $OPENSSL_INSTALL_PATH_PREFIX 			| tr ',' '\n' 			| sort -u 			| grep -v '^$\|lib\(crypto\|ssl\)' 			| awk 'system("test -e /usr/local/lib/" $1) == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-cache --virtual .otp-run-deps $runDeps; 		sed -i.ORIG -e "/\.include.*fips/ s!.*!.include $OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/fipsmodule.cnf!" 		-e '/# fips =/s/.*/fips = fips_sect/' "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/openssl.cnf"; 	sed -i.ORIG -e '/^activate/s/^/#/' "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/fipsmodule.cnf"; 	[ "$(command -v openssl)" = "$OPENSSL_INSTALL_PATH_PREFIX/bin/openssl" ]; 	openssl version; 	openssl version -d; 		erl -noshell -eval 'ok = crypto:start(), ok = io:format("~p~n~n~p~n~n", [crypto:supports(), ssl:versions()]), init:stop().'; 		addgroup -g 101 -S rabbitmq; 	adduser -u 100 -S -h "$RABBITMQ_DATA_DIR" -G rabbitmq rabbitmq; 	mkdir -p "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	chown -fR rabbitmq:rabbitmq "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	chmod 1777 "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	ln -sf "$RABBITMQ_DATA_DIR/.erlang.cookie" /root/.erlang.cookie; 		apk add --no-cache 		'su-exec>=0.2' 		bash 		procps 		tzdata # buildkit
# Tue, 01 Dec 2026 23:14:35 GMT
ENV RABBITMQ_VERSION=4.4.1
# Tue, 01 Dec 2026 23:14:35 GMT
ENV RABBITMQ_PGP_KEY_ID=0x0A9AF2115F4687BD29803A206B73A36E6026DFCA
# Tue, 01 Dec 2026 23:14:35 GMT
ENV RABBITMQ_HOME=/opt/rabbitmq
# Tue, 01 Dec 2026 23:14:35 GMT
ENV PATH=/opt/rabbitmq/sbin:/opt/erlang/bin:/opt/openssl/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 23:14:40 GMT
RUN set -eux; 	mkdir -p /usr/local/src; 		apk add --no-cache --virtual .build-deps 		gnupg 		xz 	; 		RABBITMQ_SOURCE_URL="https://github.com/rabbitmq/rabbitmq-server/releases/download/v$RABBITMQ_VERSION/rabbitmq-server-generic-unix-latest-toolchain-$RABBITMQ_VERSION.tar.xz"; 	RABBITMQ_PATH="/usr/local/src/rabbitmq-$RABBITMQ_VERSION"; 		wget --output-document "$RABBITMQ_PATH.tar.xz.asc" "$RABBITMQ_SOURCE_URL.asc"; 	wget --output-document "$RABBITMQ_PATH.tar.xz" "$RABBITMQ_SOURCE_URL"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$RABBITMQ_PGP_KEY_ID"; 	gpg --batch --verify "$RABBITMQ_PATH.tar.xz.asc" "$RABBITMQ_PATH.tar.xz"; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		mkdir -p "$RABBITMQ_HOME"; 	tar --extract --file "$RABBITMQ_PATH.tar.xz" --directory "$RABBITMQ_HOME" --strip-components 1; 	rm -rf "$RABBITMQ_PATH"*; 	grep -qE '^SYS_PREFIX=\$\{RABBITMQ_HOME\}$' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	sed -i 's/^SYS_PREFIX=.*$/SYS_PREFIX=/' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	grep -qE '^SYS_PREFIX=$' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	chown -R rabbitmq:rabbitmq "$RABBITMQ_HOME"; 		apk del --no-network .build-deps; 		[ ! -e "$RABBITMQ_DATA_DIR/.erlang.cookie" ]; 	su-exec rabbitmq rabbitmqctl help; 	su-exec rabbitmq rabbitmqctl list_ciphers; 	su-exec rabbitmq rabbitmq-plugins list; 	rm "$RABBITMQ_DATA_DIR/.erlang.cookie" # buildkit
# Tue, 01 Dec 2026 23:14:41 GMT
RUN su-exec rabbitmq rabbitmq-plugins enable --offline rabbitmq_prometheus # buildkit
# Tue, 01 Dec 2026 23:14:41 GMT
RUN ln -sf /opt/rabbitmq/plugins /plugins # buildkit
# Tue, 01 Dec 2026 23:14:41 GMT
ENV HOME=/var/lib/rabbitmq
# Tue, 01 Dec 2026 23:14:41 GMT
VOLUME [/var/lib/rabbitmq]
# Tue, 01 Dec 2026 23:14:41 GMT
ENV LANG=C.UTF-8 LANGUAGE=C.UTF-8 LC_ALL=C.UTF-8
# Tue, 01 Dec 2026 23:14:41 GMT
ENV RUNNING_UNDER_SYSTEMD=true
# Tue, 01 Dec 2026 23:14:41 GMT
COPY --chown=rabbitmq:rabbitmq 10-defaults.conf 20-management_agent.disable_metrics_collector.conf /etc/rabbitmq/conf.d/ # buildkit
# Tue, 01 Dec 2026 23:14:41 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 01 Dec 2026 23:14:41 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 01 Dec 2026 23:14:41 GMT
EXPOSE map[15691/tcp:{} 15692/tcp:{} 25672/tcp:{} 4369/tcp:{} 5671/tcp:{} 5672/tcp:{}]
# Tue, 01 Dec 2026 23:14:41 GMT
CMD ["rabbitmq-server"]
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6580187975f539a1e973c944d9a0f766798c60bcea14fbc4552a047c4e16aa5a`  
		Last Modified: Tue, 01 Dec 2026 23:15:00 GMT  
		Size: 46.0 MB (46041604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:395b5c8d8135bb847d6400c326529b6e202ab5afd425c46921b1bf87601af4a7`  
		Last Modified: Tue, 01 Dec 2026 23:14:59 GMT  
		Size: 10.0 MB (10034855 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:302d83cf8476c3eb3272d50e789e633d6351b03e052d338f1fff34e782471136`  
		Last Modified: Tue, 01 Dec 2026 23:14:58 GMT  
		Size: 2.5 MB (2524355 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:728965b09ca40acbf88fc1c5d2cfe3a915f6956c45e8092192d62e47548f13b9`  
		Last Modified: Tue, 01 Dec 2026 23:14:59 GMT  
		Size: 27.0 MB (27009553 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b88835277d5801505c89229c4f20436a98ca6e2505efe317f94aa80549733172`  
		Last Modified: Tue, 01 Dec 2026 23:14:59 GMT  
		Size: 192.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e12cdcaa0eee2774cfeb23d0feeb093343693f007ce65ca428c78d590029ae66`  
		Last Modified: Tue, 01 Dec 2026 23:15:00 GMT  
		Size: 109.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:150de3c84d92e525d197273efd4fa13f89e74f4af1a84bc99e32848dbb0bb2d0`  
		Last Modified: Tue, 01 Dec 2026 23:15:00 GMT  
		Size: 618.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:865dc4c16f88cdcbdcec98567b503a08af4be895fd97204327259fd69adf9f1c`  
		Last Modified: Tue, 01 Dec 2026 23:15:01 GMT  
		Size: 830.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rabbitmq:4-alpine` - unknown; unknown

```console
$ docker pull rabbitmq@sha256:ec21eef5ec9cb70789d65b414dd6b25789e0be2047ccc915ee0e9f7872fb8726
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.1 MB (7092773 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a25b2afbde2187eae1a9c87f553e37b87069c6aeeeba9695f59e15e6e93ef615`

```dockerfile
```

-	Layers:
	-	`sha256:39403f0023a9a3362a46089bf9196fe9673bf4ec3a8961d3bfa460751e2b0094`  
		Last Modified: Tue, 01 Dec 2026 23:14:58 GMT  
		Size: 675.8 KB (675797 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c05b721a3ecc51cbecb0023577af7509fec722c4ae5863c65d3315e4c0214326`  
		Last Modified: Tue, 01 Dec 2026 23:14:58 GMT  
		Size: 3.3 MB (3255198 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:da773110c1825f8c897f09e50e58eafa99348bb6baa537f8cdb0c470cf22cbd3`  
		Last Modified: Tue, 01 Dec 2026 23:14:58 GMT  
		Size: 3.1 MB (3101229 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ae3014ae6d9b3c244972c5823c5af4fb437be40c35b968bb5ca0f63d1b625333`  
		Last Modified: Tue, 01 Dec 2026 23:14:58 GMT  
		Size: 60.5 KB (60549 bytes)  
		MIME: application/vnd.in-toto+json

### `rabbitmq:4-alpine` - linux; 386

```console
$ docker pull rabbitmq@sha256:5286d5b497a2bd74c92144eb1b5f5bf89afeb74189a2e119f9031b369ddfd4ce
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **79.9 MB (79948639 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:00bc4a5f098b9df7da9fa161dd4057c528f2f3057ee4c571983217bbbff17352`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["rabbitmq-server"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:36 GMT
ADD alpine-minirootfs-3.24.4-x86.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:36 GMT
CMD ["/bin/sh"]
# Tue, 01 Dec 2026 23:14:24 GMT
ENV ERLANG_INSTALL_PATH_PREFIX=/opt/erlang
# Tue, 01 Dec 2026 23:14:24 GMT
ENV OPENSSL_INSTALL_PATH_PREFIX=/opt/openssl
# Tue, 01 Dec 2026 23:14:24 GMT
COPY /opt/erlang /opt/erlang # buildkit
# Tue, 01 Dec 2026 23:14:24 GMT
COPY /opt/openssl /opt/openssl # buildkit
# Tue, 01 Dec 2026 23:14:24 GMT
ENV PATH=/opt/erlang/bin:/opt/openssl/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 23:14:24 GMT
ENV RABBITMQ_DATA_DIR=/var/lib/rabbitmq
# Tue, 01 Dec 2026 23:14:26 GMT
RUN set -eux; 	ln -vsf /etc/ssl/certs /etc/ssl/private "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl"; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive $ERLANG_INSTALL_PATH_PREFIX $OPENSSL_INSTALL_PATH_PREFIX 			| tr ',' '\n' 			| sort -u 			| grep -v '^$\|lib\(crypto\|ssl\)' 			| awk 'system("test -e /usr/local/lib/" $1) == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-cache --virtual .otp-run-deps $runDeps; 		sed -i.ORIG -e "/\.include.*fips/ s!.*!.include $OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/fipsmodule.cnf!" 		-e '/# fips =/s/.*/fips = fips_sect/' "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/openssl.cnf"; 	sed -i.ORIG -e '/^activate/s/^/#/' "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/fipsmodule.cnf"; 	[ "$(command -v openssl)" = "$OPENSSL_INSTALL_PATH_PREFIX/bin/openssl" ]; 	openssl version; 	openssl version -d; 		erl -noshell -eval 'ok = crypto:start(), ok = io:format("~p~n~n~p~n~n", [crypto:supports(), ssl:versions()]), init:stop().'; 		addgroup -g 101 -S rabbitmq; 	adduser -u 100 -S -h "$RABBITMQ_DATA_DIR" -G rabbitmq rabbitmq; 	mkdir -p "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	chown -fR rabbitmq:rabbitmq "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	chmod 1777 "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	ln -sf "$RABBITMQ_DATA_DIR/.erlang.cookie" /root/.erlang.cookie; 		apk add --no-cache 		'su-exec>=0.2' 		bash 		procps 		tzdata # buildkit
# Tue, 01 Dec 2026 23:14:26 GMT
ENV RABBITMQ_VERSION=4.4.1
# Tue, 01 Dec 2026 23:14:26 GMT
ENV RABBITMQ_PGP_KEY_ID=0x0A9AF2115F4687BD29803A206B73A36E6026DFCA
# Tue, 01 Dec 2026 23:14:26 GMT
ENV RABBITMQ_HOME=/opt/rabbitmq
# Tue, 01 Dec 2026 23:14:26 GMT
ENV PATH=/opt/rabbitmq/sbin:/opt/erlang/bin:/opt/openssl/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 23:14:30 GMT
RUN set -eux; 	mkdir -p /usr/local/src; 		apk add --no-cache --virtual .build-deps 		gnupg 		xz 	; 		RABBITMQ_SOURCE_URL="https://github.com/rabbitmq/rabbitmq-server/releases/download/v$RABBITMQ_VERSION/rabbitmq-server-generic-unix-latest-toolchain-$RABBITMQ_VERSION.tar.xz"; 	RABBITMQ_PATH="/usr/local/src/rabbitmq-$RABBITMQ_VERSION"; 		wget --output-document "$RABBITMQ_PATH.tar.xz.asc" "$RABBITMQ_SOURCE_URL.asc"; 	wget --output-document "$RABBITMQ_PATH.tar.xz" "$RABBITMQ_SOURCE_URL"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$RABBITMQ_PGP_KEY_ID"; 	gpg --batch --verify "$RABBITMQ_PATH.tar.xz.asc" "$RABBITMQ_PATH.tar.xz"; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		mkdir -p "$RABBITMQ_HOME"; 	tar --extract --file "$RABBITMQ_PATH.tar.xz" --directory "$RABBITMQ_HOME" --strip-components 1; 	rm -rf "$RABBITMQ_PATH"*; 	grep -qE '^SYS_PREFIX=\$\{RABBITMQ_HOME\}$' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	sed -i 's/^SYS_PREFIX=.*$/SYS_PREFIX=/' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	grep -qE '^SYS_PREFIX=$' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	chown -R rabbitmq:rabbitmq "$RABBITMQ_HOME"; 		apk del --no-network .build-deps; 		[ ! -e "$RABBITMQ_DATA_DIR/.erlang.cookie" ]; 	su-exec rabbitmq rabbitmqctl help; 	su-exec rabbitmq rabbitmqctl list_ciphers; 	su-exec rabbitmq rabbitmq-plugins list; 	rm "$RABBITMQ_DATA_DIR/.erlang.cookie" # buildkit
# Tue, 01 Dec 2026 23:14:31 GMT
RUN su-exec rabbitmq rabbitmq-plugins enable --offline rabbitmq_prometheus # buildkit
# Tue, 01 Dec 2026 23:14:31 GMT
RUN ln -sf /opt/rabbitmq/plugins /plugins # buildkit
# Tue, 01 Dec 2026 23:14:31 GMT
ENV HOME=/var/lib/rabbitmq
# Tue, 01 Dec 2026 23:14:31 GMT
VOLUME [/var/lib/rabbitmq]
# Tue, 01 Dec 2026 23:14:31 GMT
ENV LANG=C.UTF-8 LANGUAGE=C.UTF-8 LC_ALL=C.UTF-8
# Tue, 01 Dec 2026 23:14:31 GMT
ENV RUNNING_UNDER_SYSTEMD=true
# Tue, 01 Dec 2026 23:14:31 GMT
COPY --chown=rabbitmq:rabbitmq 10-defaults.conf 20-management_agent.disable_metrics_collector.conf /etc/rabbitmq/conf.d/ # buildkit
# Tue, 01 Dec 2026 23:14:31 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 01 Dec 2026 23:14:31 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 01 Dec 2026 23:14:31 GMT
EXPOSE map[15691/tcp:{} 15692/tcp:{} 25672/tcp:{} 4369/tcp:{} 5671/tcp:{} 5672/tcp:{}]
# Tue, 01 Dec 2026 23:14:31 GMT
CMD ["rabbitmq-server"]
```

-	Layers:
	-	`sha256:06411751d8457a2918efa7465118355ef368f933fb66e52d872db258f1e92e7e`  
		Last Modified: Thu, 05 Nov 2026 18:00:44 GMT  
		Size: 3.7 MB (3680361 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1df539bd8a6c37c9bdda838e85154593dcf6a50fe38290d4017b7a5dfe6fa8e3`  
		Last Modified: Tue, 01 Dec 2026 23:14:46 GMT  
		Size: 38.6 MB (38594989 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:45a0fca29864c9c3045f1f33bb07ae2f663675c79b25153693a883191374787f`  
		Last Modified: Tue, 01 Dec 2026 23:14:44 GMT  
		Size: 9.2 MB (9236726 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd5b6ba6ef8d5def3a35cab9db1cc0d61a7ff6ddce98e5365585c43115f37dd3`  
		Last Modified: Tue, 01 Dec 2026 23:14:44 GMT  
		Size: 1.4 MB (1425639 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:21b82a60c350124cab863afafef7ae3cc9a5e56e89c3e86200b6a58a1b8b4426`  
		Last Modified: Tue, 01 Dec 2026 23:14:45 GMT  
		Size: 27.0 MB (27009176 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:332678f6683d13810dd2a4c77bef7432cd6c0ba7ad7bae892640feda14b1e06a`  
		Last Modified: Tue, 01 Dec 2026 23:14:45 GMT  
		Size: 193.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a9463be04fb8bb09bbf7312b3a0d1c6c625a648b439d0b253eacbcf9034e3d4`  
		Last Modified: Tue, 01 Dec 2026 23:14:46 GMT  
		Size: 109.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:82397b510ad8e8610681219054deb055cc0192e50a03337e67c1f49b06307bb6`  
		Last Modified: Tue, 01 Dec 2026 23:14:46 GMT  
		Size: 618.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:948d5fda9e5fc9eb188ef2f07b7a93b51d1dc444afbac15fd9b9bddc9fcebe3b`  
		Last Modified: Tue, 01 Dec 2026 23:14:47 GMT  
		Size: 828.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rabbitmq:4-alpine` - unknown; unknown

```console
$ docker pull rabbitmq@sha256:a89d63538fdf90c5fb126a4215ca5ec09c9d19e1a300e1c4aaa061dd36337584
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.0 MB (6971462 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bf888cd718218e5cae8140d9b692a3c6494b13799f91a4d1aea27a6442f660ea`

```dockerfile
```

-	Layers:
	-	`sha256:bc35b0f7b612e785c075a38026b7cab076869877b98abda49b7003906f721a09`  
		Last Modified: Tue, 01 Dec 2026 23:14:44 GMT  
		Size: 670.7 KB (670651 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ab7f55b1b23a73e38a4b331d6a9a176485986337d044666f0924af527bb23ea8`  
		Last Modified: Tue, 01 Dec 2026 23:14:44 GMT  
		Size: 3.2 MB (3196602 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ad9c43668275a6be4269ada9ef70365712df821e6c5c06807560a4e0375a0bf6`  
		Last Modified: Tue, 01 Dec 2026 23:14:44 GMT  
		Size: 3.0 MB (3043956 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6d0e6a3ab3f0ffb646a85cb4cf9a5d638634b67151b4a7ae07d6f5b557cc958d`  
		Last Modified: Tue, 01 Dec 2026 23:14:44 GMT  
		Size: 60.3 KB (60253 bytes)  
		MIME: application/vnd.in-toto+json

### `rabbitmq:4-alpine` - linux; ppc64le

```console
$ docker pull rabbitmq@sha256:981b69434288a265cb5e4b26de87c16f52911b023aef228b00a2fdb1b6c6cb8e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **81.5 MB (81541631 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d8a1171a8c2a4339246593b19d0ef135b5389dd9a9572ed8fc74b8c5d7c9fc16`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["rabbitmq-server"]`

```dockerfile
# Thu, 05 Nov 2026 20:43:48 GMT
ADD alpine-minirootfs-3.24.4-ppc64le.tar.gz / # buildkit
# Thu, 05 Nov 2026 20:43:48 GMT
CMD ["/bin/sh"]
# Wed, 02 Dec 2026 00:00:19 GMT
ENV ERLANG_INSTALL_PATH_PREFIX=/opt/erlang
# Wed, 02 Dec 2026 00:00:19 GMT
ENV OPENSSL_INSTALL_PATH_PREFIX=/opt/openssl
# Wed, 02 Dec 2026 00:00:19 GMT
COPY /opt/erlang /opt/erlang # buildkit
# Wed, 02 Dec 2026 00:00:19 GMT
COPY /opt/openssl /opt/openssl # buildkit
# Wed, 02 Dec 2026 00:00:19 GMT
ENV PATH=/opt/erlang/bin:/opt/openssl/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 00:00:19 GMT
ENV RABBITMQ_DATA_DIR=/var/lib/rabbitmq
# Wed, 02 Dec 2026 00:00:24 GMT
RUN set -eux; 	ln -vsf /etc/ssl/certs /etc/ssl/private "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl"; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive $ERLANG_INSTALL_PATH_PREFIX $OPENSSL_INSTALL_PATH_PREFIX 			| tr ',' '\n' 			| sort -u 			| grep -v '^$\|lib\(crypto\|ssl\)' 			| awk 'system("test -e /usr/local/lib/" $1) == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-cache --virtual .otp-run-deps $runDeps; 		sed -i.ORIG -e "/\.include.*fips/ s!.*!.include $OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/fipsmodule.cnf!" 		-e '/# fips =/s/.*/fips = fips_sect/' "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/openssl.cnf"; 	sed -i.ORIG -e '/^activate/s/^/#/' "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/fipsmodule.cnf"; 	[ "$(command -v openssl)" = "$OPENSSL_INSTALL_PATH_PREFIX/bin/openssl" ]; 	openssl version; 	openssl version -d; 		erl -noshell -eval 'ok = crypto:start(), ok = io:format("~p~n~n~p~n~n", [crypto:supports(), ssl:versions()]), init:stop().'; 		addgroup -g 101 -S rabbitmq; 	adduser -u 100 -S -h "$RABBITMQ_DATA_DIR" -G rabbitmq rabbitmq; 	mkdir -p "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	chown -fR rabbitmq:rabbitmq "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	chmod 1777 "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	ln -sf "$RABBITMQ_DATA_DIR/.erlang.cookie" /root/.erlang.cookie; 		apk add --no-cache 		'su-exec>=0.2' 		bash 		procps 		tzdata # buildkit
# Wed, 02 Dec 2026 00:00:24 GMT
ENV RABBITMQ_VERSION=4.4.1
# Wed, 02 Dec 2026 00:00:24 GMT
ENV RABBITMQ_PGP_KEY_ID=0x0A9AF2115F4687BD29803A206B73A36E6026DFCA
# Wed, 02 Dec 2026 00:00:24 GMT
ENV RABBITMQ_HOME=/opt/rabbitmq
# Wed, 02 Dec 2026 00:00:24 GMT
ENV PATH=/opt/rabbitmq/sbin:/opt/erlang/bin:/opt/openssl/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 00:00:35 GMT
RUN set -eux; 	mkdir -p /usr/local/src; 		apk add --no-cache --virtual .build-deps 		gnupg 		xz 	; 		RABBITMQ_SOURCE_URL="https://github.com/rabbitmq/rabbitmq-server/releases/download/v$RABBITMQ_VERSION/rabbitmq-server-generic-unix-latest-toolchain-$RABBITMQ_VERSION.tar.xz"; 	RABBITMQ_PATH="/usr/local/src/rabbitmq-$RABBITMQ_VERSION"; 		wget --output-document "$RABBITMQ_PATH.tar.xz.asc" "$RABBITMQ_SOURCE_URL.asc"; 	wget --output-document "$RABBITMQ_PATH.tar.xz" "$RABBITMQ_SOURCE_URL"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$RABBITMQ_PGP_KEY_ID"; 	gpg --batch --verify "$RABBITMQ_PATH.tar.xz.asc" "$RABBITMQ_PATH.tar.xz"; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		mkdir -p "$RABBITMQ_HOME"; 	tar --extract --file "$RABBITMQ_PATH.tar.xz" --directory "$RABBITMQ_HOME" --strip-components 1; 	rm -rf "$RABBITMQ_PATH"*; 	grep -qE '^SYS_PREFIX=\$\{RABBITMQ_HOME\}$' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	sed -i 's/^SYS_PREFIX=.*$/SYS_PREFIX=/' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	grep -qE '^SYS_PREFIX=$' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	chown -R rabbitmq:rabbitmq "$RABBITMQ_HOME"; 		apk del --no-network .build-deps; 		[ ! -e "$RABBITMQ_DATA_DIR/.erlang.cookie" ]; 	su-exec rabbitmq rabbitmqctl help; 	su-exec rabbitmq rabbitmqctl list_ciphers; 	su-exec rabbitmq rabbitmq-plugins list; 	rm "$RABBITMQ_DATA_DIR/.erlang.cookie" # buildkit
# Wed, 02 Dec 2026 00:00:37 GMT
RUN su-exec rabbitmq rabbitmq-plugins enable --offline rabbitmq_prometheus # buildkit
# Wed, 02 Dec 2026 00:00:38 GMT
RUN ln -sf /opt/rabbitmq/plugins /plugins # buildkit
# Wed, 02 Dec 2026 00:00:38 GMT
ENV HOME=/var/lib/rabbitmq
# Wed, 02 Dec 2026 00:00:38 GMT
VOLUME [/var/lib/rabbitmq]
# Wed, 02 Dec 2026 00:00:38 GMT
ENV LANG=C.UTF-8 LANGUAGE=C.UTF-8 LC_ALL=C.UTF-8
# Wed, 02 Dec 2026 00:00:38 GMT
ENV RUNNING_UNDER_SYSTEMD=true
# Wed, 02 Dec 2026 00:00:39 GMT
COPY --chown=rabbitmq:rabbitmq 10-defaults.conf 20-management_agent.disable_metrics_collector.conf /etc/rabbitmq/conf.d/ # buildkit
# Wed, 02 Dec 2026 00:00:39 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 00:00:39 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 00:00:39 GMT
EXPOSE map[15691/tcp:{} 15692/tcp:{} 25672/tcp:{} 4369/tcp:{} 5671/tcp:{} 5672/tcp:{}]
# Wed, 02 Dec 2026 00:00:39 GMT
CMD ["rabbitmq-server"]
```

-	Layers:
	-	`sha256:63173c91ecfa1a1b450c7163702444fba0c00b8e569a0f194cae56e03a995608`  
		Last Modified: Thu, 05 Nov 2026 20:43:59 GMT  
		Size: 3.8 MB (3821920 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fa5bf595a46b8277ae854a3d74a07791f0259a929349a6a855a8673d55bc003e`  
		Last Modified: Wed, 02 Dec 2026 00:01:17 GMT  
		Size: 39.1 MB (39148112 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3f6eda4f35cad2eb70a94bda6a36ee23d3521b0a5776ad81f039a2bc7459cb43`  
		Last Modified: Wed, 02 Dec 2026 00:01:16 GMT  
		Size: 10.0 MB (10005373 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ccc18f7809988d1d5b8f7e9dbfa53acb29602dc1af8e8c1a1f6fb75eeee995be`  
		Last Modified: Wed, 02 Dec 2026 00:01:15 GMT  
		Size: 1.6 MB (1555309 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e5fe103ea6fbe5fff664207a671694277825fd340095fcb5035019886331ae82`  
		Last Modified: Wed, 02 Dec 2026 00:01:17 GMT  
		Size: 27.0 MB (27009160 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:35a13f5e5d2df74d28737bb2ea4961fb1c96953ee56423e37709aec2899e4c4d`  
		Last Modified: Wed, 02 Dec 2026 00:01:17 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62173bf632ddd1322e0b29b4fc8fd84d003bc6577a87948bdee6d69713584d7a`  
		Last Modified: Wed, 02 Dec 2026 00:01:17 GMT  
		Size: 109.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9033cdf83270e7ba13f1eb2d9f773b8b3e3e804c158f13de18acea9306da23d7`  
		Last Modified: Wed, 02 Dec 2026 00:01:18 GMT  
		Size: 623.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9db509dfb9c750143f5428ba8cbababad2a8e1ca78687391b2b665ae1d78b6ea`  
		Last Modified: Wed, 02 Dec 2026 00:01:18 GMT  
		Size: 830.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rabbitmq:4-alpine` - unknown; unknown

```console
$ docker pull rabbitmq@sha256:639a3e83e3885a02e2c432c5d368061e706efcbe74d46f6369d12345815e149a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.0 MB (6995495 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:89259099fa464214afe35a89dbc8c76dc3a5c1944ba8eec2b1421998156f8dfc`

```dockerfile
```

-	Layers:
	-	`sha256:be18ec811947dca5cc539fde9c1deee855e71242c35eac690566c9853de35e46`  
		Last Modified: Wed, 02 Dec 2026 00:01:15 GMT  
		Size: 670.8 KB (670794 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ee74169bc5aa5c09d44a64e7488349b2dff704e1eb9734b4ff7bec175ec36f1f`  
		Last Modified: Wed, 02 Dec 2026 00:01:15 GMT  
		Size: 3.2 MB (3209155 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:eb68d5a8d1890a5748107fdd9ca351ee7f0836bdb7388ef4b0bea8ccf12c0bfd`  
		Last Modified: Wed, 02 Dec 2026 00:01:15 GMT  
		Size: 3.1 MB (3055174 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:68defb474e984c9dbfc5093cf696b53e6937c279341721224b06f9da0a67c04a`  
		Last Modified: Wed, 02 Dec 2026 00:01:15 GMT  
		Size: 60.4 KB (60372 bytes)  
		MIME: application/vnd.in-toto+json

### `rabbitmq:4-alpine` - linux; riscv64

```console
$ docker pull rabbitmq@sha256:557c4db8a0481324f01e3b41137a1b50df9f330e7fa3c147997ab4e87ed6bcc8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **85.9 MB (85906452 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e75fac15f9449ff63f73fa0f6f9982666aacf1be6491940aef2581073c416229`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["rabbitmq-server"]`

```dockerfile
# Sun, 08 Nov 2026 12:33:46 GMT
ADD alpine-minirootfs-3.24.4-riscv64.tar.gz / # buildkit
# Sun, 08 Nov 2026 12:33:46 GMT
CMD ["/bin/sh"]
# Thu, 03 Dec 2026 18:15:49 GMT
ENV ERLANG_INSTALL_PATH_PREFIX=/opt/erlang
# Thu, 03 Dec 2026 18:15:49 GMT
ENV OPENSSL_INSTALL_PATH_PREFIX=/opt/openssl
# Thu, 03 Dec 2026 18:15:49 GMT
COPY /opt/erlang /opt/erlang # buildkit
# Thu, 03 Dec 2026 18:15:49 GMT
COPY /opt/openssl /opt/openssl # buildkit
# Thu, 03 Dec 2026 18:15:49 GMT
ENV PATH=/opt/erlang/bin:/opt/openssl/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 03 Dec 2026 18:15:49 GMT
ENV RABBITMQ_DATA_DIR=/var/lib/rabbitmq
# Thu, 03 Dec 2026 18:16:00 GMT
RUN set -eux; 	ln -vsf /etc/ssl/certs /etc/ssl/private "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl"; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive $ERLANG_INSTALL_PATH_PREFIX $OPENSSL_INSTALL_PATH_PREFIX 			| tr ',' '\n' 			| sort -u 			| grep -v '^$\|lib\(crypto\|ssl\)' 			| awk 'system("test -e /usr/local/lib/" $1) == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-cache --virtual .otp-run-deps $runDeps; 		sed -i.ORIG -e "/\.include.*fips/ s!.*!.include $OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/fipsmodule.cnf!" 		-e '/# fips =/s/.*/fips = fips_sect/' "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/openssl.cnf"; 	sed -i.ORIG -e '/^activate/s/^/#/' "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/fipsmodule.cnf"; 	[ "$(command -v openssl)" = "$OPENSSL_INSTALL_PATH_PREFIX/bin/openssl" ]; 	openssl version; 	openssl version -d; 		erl -noshell -eval 'ok = crypto:start(), ok = io:format("~p~n~n~p~n~n", [crypto:supports(), ssl:versions()]), init:stop().'; 		addgroup -g 101 -S rabbitmq; 	adduser -u 100 -S -h "$RABBITMQ_DATA_DIR" -G rabbitmq rabbitmq; 	mkdir -p "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	chown -fR rabbitmq:rabbitmq "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	chmod 1777 "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	ln -sf "$RABBITMQ_DATA_DIR/.erlang.cookie" /root/.erlang.cookie; 		apk add --no-cache 		'su-exec>=0.2' 		bash 		procps 		tzdata # buildkit
# Thu, 03 Dec 2026 18:16:00 GMT
ENV RABBITMQ_VERSION=4.4.1
# Thu, 03 Dec 2026 18:16:00 GMT
ENV RABBITMQ_PGP_KEY_ID=0x0A9AF2115F4687BD29803A206B73A36E6026DFCA
# Thu, 03 Dec 2026 18:16:00 GMT
ENV RABBITMQ_HOME=/opt/rabbitmq
# Thu, 03 Dec 2026 18:16:00 GMT
ENV PATH=/opt/rabbitmq/sbin:/opt/erlang/bin:/opt/openssl/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 03 Dec 2026 18:16:38 GMT
RUN set -eux; 	mkdir -p /usr/local/src; 		apk add --no-cache --virtual .build-deps 		gnupg 		xz 	; 		RABBITMQ_SOURCE_URL="https://github.com/rabbitmq/rabbitmq-server/releases/download/v$RABBITMQ_VERSION/rabbitmq-server-generic-unix-latest-toolchain-$RABBITMQ_VERSION.tar.xz"; 	RABBITMQ_PATH="/usr/local/src/rabbitmq-$RABBITMQ_VERSION"; 		wget --output-document "$RABBITMQ_PATH.tar.xz.asc" "$RABBITMQ_SOURCE_URL.asc"; 	wget --output-document "$RABBITMQ_PATH.tar.xz" "$RABBITMQ_SOURCE_URL"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$RABBITMQ_PGP_KEY_ID"; 	gpg --batch --verify "$RABBITMQ_PATH.tar.xz.asc" "$RABBITMQ_PATH.tar.xz"; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		mkdir -p "$RABBITMQ_HOME"; 	tar --extract --file "$RABBITMQ_PATH.tar.xz" --directory "$RABBITMQ_HOME" --strip-components 1; 	rm -rf "$RABBITMQ_PATH"*; 	grep -qE '^SYS_PREFIX=\$\{RABBITMQ_HOME\}$' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	sed -i 's/^SYS_PREFIX=.*$/SYS_PREFIX=/' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	grep -qE '^SYS_PREFIX=$' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	chown -R rabbitmq:rabbitmq "$RABBITMQ_HOME"; 		apk del --no-network .build-deps; 		[ ! -e "$RABBITMQ_DATA_DIR/.erlang.cookie" ]; 	su-exec rabbitmq rabbitmqctl help; 	su-exec rabbitmq rabbitmqctl list_ciphers; 	su-exec rabbitmq rabbitmq-plugins list; 	rm "$RABBITMQ_DATA_DIR/.erlang.cookie" # buildkit
# Thu, 03 Dec 2026 18:16:47 GMT
RUN su-exec rabbitmq rabbitmq-plugins enable --offline rabbitmq_prometheus # buildkit
# Thu, 03 Dec 2026 18:16:47 GMT
RUN ln -sf /opt/rabbitmq/plugins /plugins # buildkit
# Thu, 03 Dec 2026 18:16:47 GMT
ENV HOME=/var/lib/rabbitmq
# Thu, 03 Dec 2026 18:16:47 GMT
VOLUME [/var/lib/rabbitmq]
# Thu, 03 Dec 2026 18:16:47 GMT
ENV LANG=C.UTF-8 LANGUAGE=C.UTF-8 LC_ALL=C.UTF-8
# Thu, 03 Dec 2026 18:16:47 GMT
ENV RUNNING_UNDER_SYSTEMD=true
# Thu, 03 Dec 2026 18:16:48 GMT
COPY --chown=rabbitmq:rabbitmq 10-defaults.conf 20-management_agent.disable_metrics_collector.conf /etc/rabbitmq/conf.d/ # buildkit
# Thu, 03 Dec 2026 18:16:48 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 03 Dec 2026 18:16:48 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 03 Dec 2026 18:16:48 GMT
EXPOSE map[15691/tcp:{} 15692/tcp:{} 25672/tcp:{} 4369/tcp:{} 5671/tcp:{} 5672/tcp:{}]
# Thu, 03 Dec 2026 18:16:48 GMT
CMD ["rabbitmq-server"]
```

-	Layers:
	-	`sha256:248497acdc975d47d1d576f068cfa311688b2fc870a859b6631b3538b043c70e`  
		Last Modified: Sun, 08 Nov 2026 12:34:20 GMT  
		Size: 3.6 MB (3580610 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6aa3749c2f1549843fed613c1664d578e5a3d0b8746f30fb5c247bf0b1c9c5ec`  
		Last Modified: Thu, 03 Dec 2026 18:21:20 GMT  
		Size: 43.0 MB (43009565 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cc56dd13f0b0bfea6d14923b790fde238635274894f5c79b734c5e14d4c68c91`  
		Last Modified: Thu, 03 Dec 2026 18:21:12 GMT  
		Size: 10.8 MB (10843978 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7a3c602446ca8627b911edc1e833d7d888efaf3c61f212d050f6362aeed63955`  
		Last Modified: Thu, 03 Dec 2026 18:21:07 GMT  
		Size: 1.5 MB (1461268 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:436d2303e35f45fd0ee7113dbde3b457286dc025fcac1522321213a0bd0e23d3`  
		Last Modified: Thu, 03 Dec 2026 18:21:18 GMT  
		Size: 27.0 MB (27009278 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0a6db82b36fbb4704fb4ffe4e72ec423835d544a2db856a703aa869928611f2f`  
		Last Modified: Thu, 03 Dec 2026 18:21:11 GMT  
		Size: 190.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c5c66356aaef08a865f0e8148c5527c3af601a545e3384ba84b913a39a704570`  
		Last Modified: Thu, 03 Dec 2026 18:21:13 GMT  
		Size: 109.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c2ac0436f27b82ceba651457056f31b2de2860ed86fc0d84b317b2dc857865b8`  
		Last Modified: Thu, 03 Dec 2026 18:21:15 GMT  
		Size: 624.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:03acc86ed134a83bc82ce1a8173c827e3551790d40527e63cb97f45aa9f97549`  
		Last Modified: Thu, 03 Dec 2026 18:21:15 GMT  
		Size: 830.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rabbitmq:4-alpine` - unknown; unknown

```console
$ docker pull rabbitmq@sha256:8dba81fd0b298b36eddd00474232765a78669a729a2da0a2faaf505f584d7ab8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.1 MB (7074706 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:39865ae18decb83ad100f2fa80bf0258c9224cd63454990a28a14b4232e5ce5a`

```dockerfile
```

-	Layers:
	-	`sha256:fbeb17f2e5e1149fa2084c8c9af55bc846b4ac2aa2f5db9bd4245176ff957ce0`  
		Last Modified: Thu, 03 Dec 2026 18:21:07 GMT  
		Size: 673.8 KB (673763 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:20becdddb025fcd1ee67150c6e9b0f6b9b13e84f0b30fa266956a362bbe9fb10`  
		Last Modified: Thu, 03 Dec 2026 18:21:09 GMT  
		Size: 3.2 MB (3247270 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bd712379db1e1113ade58bde80aca74f60742ec4f86e20a1dde68960161d9f59`  
		Last Modified: Thu, 03 Dec 2026 18:21:09 GMT  
		Size: 3.1 MB (3093301 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ae6ca66739dd80626d39e3329ebaafc10584909732ec38f366ca9ddcf604116a`  
		Last Modified: Thu, 03 Dec 2026 18:21:06 GMT  
		Size: 60.4 KB (60372 bytes)  
		MIME: application/vnd.in-toto+json

### `rabbitmq:4-alpine` - linux; s390x

```console
$ docker pull rabbitmq@sha256:55b51c491343178dd81048fa92b04827c4183eac2b990ba984982ee110f103d0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **79.7 MB (79746948 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a94d7217750255f0501976dab558887891bfc8e6a9b3c586167687c8c963bd61`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["rabbitmq-server"]`

```dockerfile
# Thu, 05 Nov 2026 17:59:34 GMT
ADD alpine-minirootfs-3.24.4-s390x.tar.gz / # buildkit
# Thu, 05 Nov 2026 17:59:34 GMT
CMD ["/bin/sh"]
# Tue, 01 Dec 2026 23:45:08 GMT
ENV ERLANG_INSTALL_PATH_PREFIX=/opt/erlang
# Tue, 01 Dec 2026 23:45:08 GMT
ENV OPENSSL_INSTALL_PATH_PREFIX=/opt/openssl
# Tue, 01 Dec 2026 23:45:08 GMT
COPY /opt/erlang /opt/erlang # buildkit
# Tue, 01 Dec 2026 23:45:10 GMT
COPY /opt/openssl /opt/openssl # buildkit
# Tue, 01 Dec 2026 23:45:10 GMT
ENV PATH=/opt/erlang/bin:/opt/openssl/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 23:45:10 GMT
ENV RABBITMQ_DATA_DIR=/var/lib/rabbitmq
# Tue, 01 Dec 2026 23:45:16 GMT
RUN set -eux; 	ln -vsf /etc/ssl/certs /etc/ssl/private "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl"; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive $ERLANG_INSTALL_PATH_PREFIX $OPENSSL_INSTALL_PATH_PREFIX 			| tr ',' '\n' 			| sort -u 			| grep -v '^$\|lib\(crypto\|ssl\)' 			| awk 'system("test -e /usr/local/lib/" $1) == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-cache --virtual .otp-run-deps $runDeps; 		sed -i.ORIG -e "/\.include.*fips/ s!.*!.include $OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/fipsmodule.cnf!" 		-e '/# fips =/s/.*/fips = fips_sect/' "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/openssl.cnf"; 	sed -i.ORIG -e '/^activate/s/^/#/' "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/fipsmodule.cnf"; 	[ "$(command -v openssl)" = "$OPENSSL_INSTALL_PATH_PREFIX/bin/openssl" ]; 	openssl version; 	openssl version -d; 		erl -noshell -eval 'ok = crypto:start(), ok = io:format("~p~n~n~p~n~n", [crypto:supports(), ssl:versions()]), init:stop().'; 		addgroup -g 101 -S rabbitmq; 	adduser -u 100 -S -h "$RABBITMQ_DATA_DIR" -G rabbitmq rabbitmq; 	mkdir -p "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	chown -fR rabbitmq:rabbitmq "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	chmod 1777 "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	ln -sf "$RABBITMQ_DATA_DIR/.erlang.cookie" /root/.erlang.cookie; 		apk add --no-cache 		'su-exec>=0.2' 		bash 		procps 		tzdata # buildkit
# Tue, 01 Dec 2026 23:45:16 GMT
ENV RABBITMQ_VERSION=4.4.1
# Tue, 01 Dec 2026 23:45:16 GMT
ENV RABBITMQ_PGP_KEY_ID=0x0A9AF2115F4687BD29803A206B73A36E6026DFCA
# Tue, 01 Dec 2026 23:45:16 GMT
ENV RABBITMQ_HOME=/opt/rabbitmq
# Tue, 01 Dec 2026 23:45:16 GMT
ENV PATH=/opt/rabbitmq/sbin:/opt/erlang/bin:/opt/openssl/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 23:45:30 GMT
RUN set -eux; 	mkdir -p /usr/local/src; 		apk add --no-cache --virtual .build-deps 		gnupg 		xz 	; 		RABBITMQ_SOURCE_URL="https://github.com/rabbitmq/rabbitmq-server/releases/download/v$RABBITMQ_VERSION/rabbitmq-server-generic-unix-latest-toolchain-$RABBITMQ_VERSION.tar.xz"; 	RABBITMQ_PATH="/usr/local/src/rabbitmq-$RABBITMQ_VERSION"; 		wget --output-document "$RABBITMQ_PATH.tar.xz.asc" "$RABBITMQ_SOURCE_URL.asc"; 	wget --output-document "$RABBITMQ_PATH.tar.xz" "$RABBITMQ_SOURCE_URL"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$RABBITMQ_PGP_KEY_ID"; 	gpg --batch --verify "$RABBITMQ_PATH.tar.xz.asc" "$RABBITMQ_PATH.tar.xz"; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		mkdir -p "$RABBITMQ_HOME"; 	tar --extract --file "$RABBITMQ_PATH.tar.xz" --directory "$RABBITMQ_HOME" --strip-components 1; 	rm -rf "$RABBITMQ_PATH"*; 	grep -qE '^SYS_PREFIX=\$\{RABBITMQ_HOME\}$' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	sed -i 's/^SYS_PREFIX=.*$/SYS_PREFIX=/' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	grep -qE '^SYS_PREFIX=$' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	chown -R rabbitmq:rabbitmq "$RABBITMQ_HOME"; 		apk del --no-network .build-deps; 		[ ! -e "$RABBITMQ_DATA_DIR/.erlang.cookie" ]; 	su-exec rabbitmq rabbitmqctl help; 	su-exec rabbitmq rabbitmqctl list_ciphers; 	su-exec rabbitmq rabbitmq-plugins list; 	rm "$RABBITMQ_DATA_DIR/.erlang.cookie" # buildkit
# Tue, 01 Dec 2026 23:45:34 GMT
RUN su-exec rabbitmq rabbitmq-plugins enable --offline rabbitmq_prometheus # buildkit
# Tue, 01 Dec 2026 23:45:35 GMT
RUN ln -sf /opt/rabbitmq/plugins /plugins # buildkit
# Tue, 01 Dec 2026 23:45:35 GMT
ENV HOME=/var/lib/rabbitmq
# Tue, 01 Dec 2026 23:45:35 GMT
VOLUME [/var/lib/rabbitmq]
# Tue, 01 Dec 2026 23:45:35 GMT
ENV LANG=C.UTF-8 LANGUAGE=C.UTF-8 LC_ALL=C.UTF-8
# Tue, 01 Dec 2026 23:45:35 GMT
ENV RUNNING_UNDER_SYSTEMD=true
# Tue, 01 Dec 2026 23:45:37 GMT
COPY --chown=rabbitmq:rabbitmq 10-defaults.conf 20-management_agent.disable_metrics_collector.conf /etc/rabbitmq/conf.d/ # buildkit
# Tue, 01 Dec 2026 23:45:39 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 01 Dec 2026 23:45:39 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 01 Dec 2026 23:45:39 GMT
EXPOSE map[15691/tcp:{} 15692/tcp:{} 25672/tcp:{} 4369/tcp:{} 5671/tcp:{} 5672/tcp:{}]
# Tue, 01 Dec 2026 23:45:39 GMT
CMD ["rabbitmq-server"]
```

-	Layers:
	-	`sha256:f6c87f14eed8192c7e7f03f26f84cfe5203d90e32c61d885929f4567d4731497`  
		Last Modified: Thu, 05 Nov 2026 17:59:43 GMT  
		Size: 3.7 MB (3720670 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8958c5d2c6aaa4e19a0d39a00d428308a6c640190e939cbf4944773bb941e237`  
		Last Modified: Tue, 01 Dec 2026 23:46:35 GMT  
		Size: 39.1 MB (39108646 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8b5b5fd643df9586052bd867a7beb3db16804238c19d80442b236d9a7a177ef`  
		Last Modified: Tue, 01 Dec 2026 23:46:34 GMT  
		Size: 8.4 MB (8379093 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9bfe71278cad6fc97cf7ebee9464f836f71280a1f6d524134c640a15ba315f5a`  
		Last Modified: Tue, 01 Dec 2026 23:46:33 GMT  
		Size: 1.5 MB (1527644 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:28629b081dfd34833e59f9ea0a3002098a6feffa9d1796c0714aa619ac331510`  
		Last Modified: Tue, 01 Dec 2026 23:46:34 GMT  
		Size: 27.0 MB (27009137 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:def6d9b5a235c32492fb43507cb5b752c2382259c51dd8696efd420cd600aa96`  
		Last Modified: Tue, 01 Dec 2026 23:46:34 GMT  
		Size: 193.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5908bd25983d545900bcdcfa7b7b21d7e5e2604d62e5ffcf4f521ab239e3e141`  
		Last Modified: Tue, 01 Dec 2026 23:46:35 GMT  
		Size: 109.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d46957afd3a2534833e0ce4f145292b78b839c015b45ba771189b76a1933ac48`  
		Last Modified: Tue, 01 Dec 2026 23:46:35 GMT  
		Size: 625.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b0abd43b0819d70c6b112b44a058d1cc2506096e24e1abe66d6844a208ac98ca`  
		Last Modified: Tue, 01 Dec 2026 23:46:36 GMT  
		Size: 831.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rabbitmq:4-alpine` - unknown; unknown

```console
$ docker pull rabbitmq@sha256:7c4d459a17f59249180a5a334bfe860e192c92ac6da2007458eafba77f485a7c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.8 MB (6768750 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6a253e38327641f8f33de2ca6b325d6cbffa021a97441ade4bc80716b9d4ca76`

```dockerfile
```

-	Layers:
	-	`sha256:ba14ac99d1e8564d572a58bc2d959ba0ce69bee8c4ed81c40295230f9298a509`  
		Last Modified: Tue, 01 Dec 2026 23:46:33 GMT  
		Size: 670.8 KB (670760 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ea531e483fc16ec84212161bb9c4478ae64851b94642f0dd1216146618537862`  
		Last Modified: Tue, 01 Dec 2026 23:46:33 GMT  
		Size: 3.1 MB (3095819 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:956e3075793da4f597c80023c673476768f7afe82352a58ad9ee559483804bec`  
		Last Modified: Tue, 01 Dec 2026 23:46:33 GMT  
		Size: 2.9 MB (2941868 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1f2930380a7faf38595a9634d2ccfa51d92e428fd851d5cb5a0a47addcd9062a`  
		Last Modified: Tue, 01 Dec 2026 23:46:33 GMT  
		Size: 60.3 KB (60303 bytes)  
		MIME: application/vnd.in-toto+json
