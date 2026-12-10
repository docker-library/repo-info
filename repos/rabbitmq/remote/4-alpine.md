## `rabbitmq:4-alpine`

```console
$ docker pull rabbitmq@sha256:c92b338bd0ca80a8a8af2544fbeeeea09cf250bfc7c572b1d4e50b71c5b2c285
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
$ docker pull rabbitmq@sha256:c91e18144fd99c35d9e44d3aff253458b9da746ac7c2fcb1523e3698cd89eb36
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **90.4 MB (90438599 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9809cd417ebfd34c325e02b26a0fc6da164fb1ee16bb77275091dff249a735d1`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["rabbitmq-server"]`

```dockerfile
# Fri, 04 Dec 2026 01:25:37 GMT
ADD alpine-minirootfs-3.25.0-x86_64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:25:37 GMT
CMD ["/bin/sh"]
# Wed, 09 Dec 2026 21:30:38 GMT
ENV ERLANG_INSTALL_PATH_PREFIX=/opt/erlang
# Wed, 09 Dec 2026 21:30:38 GMT
ENV OPENSSL_INSTALL_PATH_PREFIX=/opt/openssl
# Wed, 09 Dec 2026 21:30:38 GMT
COPY /opt/erlang /opt/erlang # buildkit
# Wed, 09 Dec 2026 21:30:38 GMT
COPY /opt/openssl /opt/openssl # buildkit
# Wed, 09 Dec 2026 21:30:38 GMT
ENV PATH=/opt/erlang/bin:/opt/openssl/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 09 Dec 2026 21:30:38 GMT
ENV RABBITMQ_DATA_DIR=/var/lib/rabbitmq
# Wed, 09 Dec 2026 21:30:39 GMT
RUN set -eux; 	ln -vsf /etc/ssl/certs /etc/ssl/private "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl"; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive $ERLANG_INSTALL_PATH_PREFIX $OPENSSL_INSTALL_PATH_PREFIX 			| tr ',' '\n' 			| sort -u 			| grep -v '^$\|lib\(crypto\|ssl\)' 			| awk 'system("test -e /usr/local/lib/" $1) == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-cache --virtual .otp-run-deps $runDeps; 		sed -i.ORIG -e "/\.include.*fips/ s!.*!.include $OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/fipsmodule.cnf!" 		-e '/# fips =/s/.*/fips = fips_sect/' "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/openssl.cnf"; 	sed -i.ORIG -e '/^activate/s/^/#/' "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/fipsmodule.cnf"; 	[ "$(command -v openssl)" = "$OPENSSL_INSTALL_PATH_PREFIX/bin/openssl" ]; 	openssl version; 	openssl version -d; 		erl -noshell -eval 'ok = crypto:start(), ok = io:format("~p~n~n~p~n~n", [crypto:supports(), ssl:versions()]), init:stop().'; 		addgroup -g 101 -S rabbitmq; 	adduser -u 100 -S -h "$RABBITMQ_DATA_DIR" -G rabbitmq rabbitmq; 	mkdir -p "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	chown -fR rabbitmq:rabbitmq "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	chmod 1777 "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	ln -sf "$RABBITMQ_DATA_DIR/.erlang.cookie" /root/.erlang.cookie; 		apk add --no-cache 		'su-exec>=0.2' 		bash 		procps 		tzdata # buildkit
# Wed, 09 Dec 2026 21:30:39 GMT
ENV RABBITMQ_VERSION=4.4.1
# Wed, 09 Dec 2026 21:30:39 GMT
ENV RABBITMQ_PGP_KEY_ID=0x0A9AF2115F4687BD29803A206B73A36E6026DFCA
# Wed, 09 Dec 2026 21:30:39 GMT
ENV RABBITMQ_HOME=/opt/rabbitmq
# Wed, 09 Dec 2026 21:30:39 GMT
ENV PATH=/opt/rabbitmq/sbin:/opt/erlang/bin:/opt/openssl/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 09 Dec 2026 21:30:46 GMT
RUN set -eux; 	mkdir -p /usr/local/src; 		apk add --no-cache --virtual .build-deps 		gnupg 		xz 	; 		RABBITMQ_SOURCE_URL="https://github.com/rabbitmq/rabbitmq-server/releases/download/v$RABBITMQ_VERSION/rabbitmq-server-generic-unix-latest-toolchain-$RABBITMQ_VERSION.tar.xz"; 	RABBITMQ_PATH="/usr/local/src/rabbitmq-$RABBITMQ_VERSION"; 		wget --output-document "$RABBITMQ_PATH.tar.xz.asc" "$RABBITMQ_SOURCE_URL.asc"; 	wget --output-document "$RABBITMQ_PATH.tar.xz" "$RABBITMQ_SOURCE_URL"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$RABBITMQ_PGP_KEY_ID"; 	gpg --batch --verify "$RABBITMQ_PATH.tar.xz.asc" "$RABBITMQ_PATH.tar.xz"; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		mkdir -p "$RABBITMQ_HOME"; 	tar --extract --file "$RABBITMQ_PATH.tar.xz" --directory "$RABBITMQ_HOME" --strip-components 1; 	rm -rf "$RABBITMQ_PATH"*; 	grep -qE '^SYS_PREFIX=\$\{RABBITMQ_HOME\}$' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	sed -i 's/^SYS_PREFIX=.*$/SYS_PREFIX=/' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	grep -qE '^SYS_PREFIX=$' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	chown -R rabbitmq:rabbitmq "$RABBITMQ_HOME"; 		apk del --no-network .build-deps; 		[ ! -e "$RABBITMQ_DATA_DIR/.erlang.cookie" ]; 	su-exec rabbitmq rabbitmqctl help; 	su-exec rabbitmq rabbitmqctl list_ciphers; 	su-exec rabbitmq rabbitmq-plugins list; 	rm "$RABBITMQ_DATA_DIR/.erlang.cookie" # buildkit
# Wed, 09 Dec 2026 21:30:46 GMT
RUN su-exec rabbitmq rabbitmq-plugins enable --offline rabbitmq_prometheus # buildkit
# Wed, 09 Dec 2026 21:30:47 GMT
RUN ln -sf /opt/rabbitmq/plugins /plugins # buildkit
# Wed, 09 Dec 2026 21:30:47 GMT
ENV HOME=/var/lib/rabbitmq
# Wed, 09 Dec 2026 21:30:47 GMT
VOLUME [/var/lib/rabbitmq]
# Wed, 09 Dec 2026 21:30:47 GMT
ENV LANG=C.UTF-8 LANGUAGE=C.UTF-8 LC_ALL=C.UTF-8
# Wed, 09 Dec 2026 21:30:47 GMT
ENV RUNNING_UNDER_SYSTEMD=true
# Wed, 09 Dec 2026 21:30:47 GMT
COPY --chown=rabbitmq:rabbitmq 10-defaults.conf 20-management_agent.disable_metrics_collector.conf /etc/rabbitmq/conf.d/ # buildkit
# Wed, 09 Dec 2026 21:30:47 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 21:30:47 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 21:30:47 GMT
EXPOSE map[15691/tcp:{} 15692/tcp:{} 25672/tcp:{} 4369/tcp:{} 5671/tcp:{} 5672/tcp:{}]
# Wed, 09 Dec 2026 21:30:47 GMT
CMD ["rabbitmq-server"]
```

-	Layers:
	-	`sha256:916b0eb93fdee80c2fba4dbe91e5d1bec47c7d8424a3a15ad7f7526b3032a30b`  
		Last Modified: Fri, 04 Dec 2026 01:25:41 GMT  
		Size: 3.9 MB (3870084 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:af4b6a8f07f2a88d8631e337ca6e1b84483bac75c29867080eefa1c92b75cbb6`  
		Last Modified: Wed, 09 Dec 2026 21:31:03 GMT  
		Size: 47.8 MB (47835854 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:59fbe7de9febd860a0da57fc3b46d7192a6a9d1b8f59b1c4fef487fbc16969ee`  
		Last Modified: Wed, 09 Dec 2026 21:31:02 GMT  
		Size: 9.2 MB (9240071 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ffbdd4cb95120879404342d5a6bc898e7e131d5331210df278d4ba8da1fddec5`  
		Last Modified: Wed, 09 Dec 2026 21:31:02 GMT  
		Size: 2.5 MB (2481253 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a2573dbe5c1018d4aa6e5b7026f38f2ce526862a1764874ceaf3af5d693c4f72`  
		Last Modified: Wed, 09 Dec 2026 21:31:03 GMT  
		Size: 27.0 MB (27009587 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a33446f8d2454f81d7afe0710f5707e9ece2a2e0a8cdc4e7f97aa535e8bc863`  
		Last Modified: Wed, 09 Dec 2026 21:31:03 GMT  
		Size: 191.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fb0cc622f00eac62436a4706ef451edb12d05ee2ffc58f52a05b25d3d9162cd9`  
		Last Modified: Wed, 09 Dec 2026 21:31:03 GMT  
		Size: 109.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:42116c7b0e689e5d30dbb706d4e25bdb4fd363e5624daccb76538606ffd011ff`  
		Last Modified: Wed, 09 Dec 2026 21:31:04 GMT  
		Size: 620.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d68739e888b2ad707112eccd9aeede441075788e7e6bab67325d0cd59b1405cf`  
		Last Modified: Wed, 09 Dec 2026 21:31:04 GMT  
		Size: 830.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rabbitmq:4-alpine` - unknown; unknown

```console
$ docker pull rabbitmq@sha256:cdda3c8400df1ec7ff3d0a991a9002bb6ae2cb86ed4c789d97cc7e4e7b14dfe7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.0 MB (7034818 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:979145f19f9163b10a049859dff7cfaa6e65987ea0c0c0f09d350fe28358155a`

```dockerfile
```

-	Layers:
	-	`sha256:2e36142fa9cd8d1f9b0a607941f3bec136b61b0d0063b58eec0666ec2c1e40c2`  
		Last Modified: Wed, 09 Dec 2026 21:31:02 GMT  
		Size: 676.4 KB (676416 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b963e3574032c9f5ce17a9a6c654d8580cd192d733e00a2a2e661c737c809614`  
		Last Modified: Wed, 09 Dec 2026 21:31:02 GMT  
		Size: 3.2 MB (3225232 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9a70cb72bea0af798d20921ec4b2575936d138a1beaa5b07de8f873a94f07c78`  
		Last Modified: Wed, 09 Dec 2026 21:31:02 GMT  
		Size: 3.1 MB (3072881 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:73a0ed0ba8fdcc5570e2728f6a8a0eb01a0bb05df2984418faef560e089aa951`  
		Last Modified: Wed, 09 Dec 2026 21:31:02 GMT  
		Size: 60.3 KB (60289 bytes)  
		MIME: application/vnd.in-toto+json

### `rabbitmq:4-alpine` - linux; arm variant v6

```console
$ docker pull rabbitmq@sha256:c137caef8d094340fad16389c77c1787a807c6e7ebf1ff326ffcbac8d1ec7be8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **78.4 MB (78443419 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:207309f47ee8bcb24fa12f53d31de8c6c0e9506e80612ec05f7d8096930072cd`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["rabbitmq-server"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:38 GMT
ADD alpine-minirootfs-3.25.0-armhf.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:38 GMT
CMD ["/bin/sh"]
# Wed, 09 Dec 2026 21:37:05 GMT
ENV ERLANG_INSTALL_PATH_PREFIX=/opt/erlang
# Wed, 09 Dec 2026 21:37:05 GMT
ENV OPENSSL_INSTALL_PATH_PREFIX=/opt/openssl
# Wed, 09 Dec 2026 21:37:05 GMT
COPY /opt/erlang /opt/erlang # buildkit
# Wed, 09 Dec 2026 21:37:05 GMT
COPY /opt/openssl /opt/openssl # buildkit
# Wed, 09 Dec 2026 21:37:05 GMT
ENV PATH=/opt/erlang/bin:/opt/openssl/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 09 Dec 2026 21:37:05 GMT
ENV RABBITMQ_DATA_DIR=/var/lib/rabbitmq
# Wed, 09 Dec 2026 21:37:08 GMT
RUN set -eux; 	ln -vsf /etc/ssl/certs /etc/ssl/private "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl"; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive $ERLANG_INSTALL_PATH_PREFIX $OPENSSL_INSTALL_PATH_PREFIX 			| tr ',' '\n' 			| sort -u 			| grep -v '^$\|lib\(crypto\|ssl\)' 			| awk 'system("test -e /usr/local/lib/" $1) == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-cache --virtual .otp-run-deps $runDeps; 		sed -i.ORIG -e "/\.include.*fips/ s!.*!.include $OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/fipsmodule.cnf!" 		-e '/# fips =/s/.*/fips = fips_sect/' "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/openssl.cnf"; 	sed -i.ORIG -e '/^activate/s/^/#/' "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/fipsmodule.cnf"; 	[ "$(command -v openssl)" = "$OPENSSL_INSTALL_PATH_PREFIX/bin/openssl" ]; 	openssl version; 	openssl version -d; 		erl -noshell -eval 'ok = crypto:start(), ok = io:format("~p~n~n~p~n~n", [crypto:supports(), ssl:versions()]), init:stop().'; 		addgroup -g 101 -S rabbitmq; 	adduser -u 100 -S -h "$RABBITMQ_DATA_DIR" -G rabbitmq rabbitmq; 	mkdir -p "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	chown -fR rabbitmq:rabbitmq "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	chmod 1777 "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	ln -sf "$RABBITMQ_DATA_DIR/.erlang.cookie" /root/.erlang.cookie; 		apk add --no-cache 		'su-exec>=0.2' 		bash 		procps 		tzdata # buildkit
# Wed, 09 Dec 2026 21:37:08 GMT
ENV RABBITMQ_VERSION=4.4.1
# Wed, 09 Dec 2026 21:37:08 GMT
ENV RABBITMQ_PGP_KEY_ID=0x0A9AF2115F4687BD29803A206B73A36E6026DFCA
# Wed, 09 Dec 2026 21:37:08 GMT
ENV RABBITMQ_HOME=/opt/rabbitmq
# Wed, 09 Dec 2026 21:37:08 GMT
ENV PATH=/opt/rabbitmq/sbin:/opt/erlang/bin:/opt/openssl/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 09 Dec 2026 21:37:17 GMT
RUN set -eux; 	mkdir -p /usr/local/src; 		apk add --no-cache --virtual .build-deps 		gnupg 		xz 	; 		RABBITMQ_SOURCE_URL="https://github.com/rabbitmq/rabbitmq-server/releases/download/v$RABBITMQ_VERSION/rabbitmq-server-generic-unix-latest-toolchain-$RABBITMQ_VERSION.tar.xz"; 	RABBITMQ_PATH="/usr/local/src/rabbitmq-$RABBITMQ_VERSION"; 		wget --output-document "$RABBITMQ_PATH.tar.xz.asc" "$RABBITMQ_SOURCE_URL.asc"; 	wget --output-document "$RABBITMQ_PATH.tar.xz" "$RABBITMQ_SOURCE_URL"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$RABBITMQ_PGP_KEY_ID"; 	gpg --batch --verify "$RABBITMQ_PATH.tar.xz.asc" "$RABBITMQ_PATH.tar.xz"; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		mkdir -p "$RABBITMQ_HOME"; 	tar --extract --file "$RABBITMQ_PATH.tar.xz" --directory "$RABBITMQ_HOME" --strip-components 1; 	rm -rf "$RABBITMQ_PATH"*; 	grep -qE '^SYS_PREFIX=\$\{RABBITMQ_HOME\}$' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	sed -i 's/^SYS_PREFIX=.*$/SYS_PREFIX=/' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	grep -qE '^SYS_PREFIX=$' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	chown -R rabbitmq:rabbitmq "$RABBITMQ_HOME"; 		apk del --no-network .build-deps; 		[ ! -e "$RABBITMQ_DATA_DIR/.erlang.cookie" ]; 	su-exec rabbitmq rabbitmqctl help; 	su-exec rabbitmq rabbitmqctl list_ciphers; 	su-exec rabbitmq rabbitmq-plugins list; 	rm "$RABBITMQ_DATA_DIR/.erlang.cookie" # buildkit
# Wed, 09 Dec 2026 21:37:19 GMT
RUN su-exec rabbitmq rabbitmq-plugins enable --offline rabbitmq_prometheus # buildkit
# Wed, 09 Dec 2026 21:37:19 GMT
RUN ln -sf /opt/rabbitmq/plugins /plugins # buildkit
# Wed, 09 Dec 2026 21:37:19 GMT
ENV HOME=/var/lib/rabbitmq
# Wed, 09 Dec 2026 21:37:19 GMT
VOLUME [/var/lib/rabbitmq]
# Wed, 09 Dec 2026 21:37:19 GMT
ENV LANG=C.UTF-8 LANGUAGE=C.UTF-8 LC_ALL=C.UTF-8
# Wed, 09 Dec 2026 21:37:19 GMT
ENV RUNNING_UNDER_SYSTEMD=true
# Wed, 09 Dec 2026 21:37:19 GMT
COPY --chown=rabbitmq:rabbitmq 10-defaults.conf 20-management_agent.disable_metrics_collector.conf /etc/rabbitmq/conf.d/ # buildkit
# Wed, 09 Dec 2026 21:37:19 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 21:37:19 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 21:37:19 GMT
EXPOSE map[15691/tcp:{} 15692/tcp:{} 25672/tcp:{} 4369/tcp:{} 5671/tcp:{} 5672/tcp:{}]
# Wed, 09 Dec 2026 21:37:19 GMT
CMD ["rabbitmq-server"]
```

-	Layers:
	-	`sha256:7826fd8f57d624bd9b2c5e0fc03978dd2a7b652f7faa676b6e31f9c9e5e50bc8`  
		Last Modified: Fri, 04 Dec 2026 01:22:42 GMT  
		Size: 3.6 MB (3578204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:63930bfa31ec84789108c3fdee664276d38d0dff2cc189972e8585e6a342f7bc`  
		Last Modified: Wed, 09 Dec 2026 21:37:27 GMT  
		Size: 38.5 MB (38519689 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:81c431f82cc274792d043bdfff07ad3273bc51087bff35ef7cf67bb4485613f8`  
		Last Modified: Wed, 09 Dec 2026 21:37:25 GMT  
		Size: 7.9 MB (7894814 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b6615e5baea3d971f8e73e0d6a9ef4b47c67348a78f94b31c51ea4defb0577c`  
		Last Modified: Wed, 09 Dec 2026 21:37:25 GMT  
		Size: 1.4 MB (1439352 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:60c5384e5e6904483be28348340e8ac21b5fb06d97a41503180d4cb1dafde032`  
		Last Modified: Wed, 09 Dec 2026 21:37:26 GMT  
		Size: 27.0 MB (27009609 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d92671614e776bea2abb33c019c52d8b89b2c9cf1a308b8c8d05bf75d1154a38`  
		Last Modified: Wed, 09 Dec 2026 21:37:26 GMT  
		Size: 193.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7d379d94b09c6abd0329b2e9562b134fdea00896abcf7dd0c4d44bf9689432fb`  
		Last Modified: Wed, 09 Dec 2026 21:37:27 GMT  
		Size: 109.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5635ca62ad8ea08a43285b02661f8d62cd85914ce045a4ca4f32680f0fa25a57`  
		Last Modified: Wed, 09 Dec 2026 21:37:27 GMT  
		Size: 619.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e04b69e2883b64b73d620bfe87c4dd964df86813cc52d62cb6ecb1db033d553`  
		Last Modified: Wed, 09 Dec 2026 21:37:28 GMT  
		Size: 830.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rabbitmq:4-alpine` - unknown; unknown

```console
$ docker pull rabbitmq@sha256:de8d980719aad9745bdd571885cda17ea04283ad31a8ffacb204e66800375785
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **60.3 KB (60270 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3f20351e4114ba3dc69ece2a4e5bbfb39604230ca44dc42754bc2f3e2bbcdf7d`

```dockerfile
```

-	Layers:
	-	`sha256:7f331d37786b66479a0c13349427e96f58174917d4363c461def551344038f5f`  
		Last Modified: Wed, 09 Dec 2026 21:37:25 GMT  
		Size: 60.3 KB (60270 bytes)  
		MIME: application/vnd.in-toto+json

### `rabbitmq:4-alpine` - linux; arm variant v7

```console
$ docker pull rabbitmq@sha256:db92b72b1322b5a4836ee4533df91da8f9986c58eb37cf37ee8a72c10c46a47f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **77.5 MB (77487190 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:811c2ab9cb37d53a4ba2c0d7b0ea5b5ba8a578b02d1c21bc0bb8aada30fc17fa`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["rabbitmq-server"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:24 GMT
ADD alpine-minirootfs-3.25.0-armv7.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:24 GMT
CMD ["/bin/sh"]
# Wed, 09 Dec 2026 21:41:23 GMT
ENV ERLANG_INSTALL_PATH_PREFIX=/opt/erlang
# Wed, 09 Dec 2026 21:41:23 GMT
ENV OPENSSL_INSTALL_PATH_PREFIX=/opt/openssl
# Wed, 09 Dec 2026 21:41:23 GMT
COPY /opt/erlang /opt/erlang # buildkit
# Wed, 09 Dec 2026 21:41:23 GMT
COPY /opt/openssl /opt/openssl # buildkit
# Wed, 09 Dec 2026 21:41:23 GMT
ENV PATH=/opt/erlang/bin:/opt/openssl/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 09 Dec 2026 21:41:23 GMT
ENV RABBITMQ_DATA_DIR=/var/lib/rabbitmq
# Wed, 09 Dec 2026 21:41:25 GMT
RUN set -eux; 	ln -vsf /etc/ssl/certs /etc/ssl/private "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl"; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive $ERLANG_INSTALL_PATH_PREFIX $OPENSSL_INSTALL_PATH_PREFIX 			| tr ',' '\n' 			| sort -u 			| grep -v '^$\|lib\(crypto\|ssl\)' 			| awk 'system("test -e /usr/local/lib/" $1) == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-cache --virtual .otp-run-deps $runDeps; 		sed -i.ORIG -e "/\.include.*fips/ s!.*!.include $OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/fipsmodule.cnf!" 		-e '/# fips =/s/.*/fips = fips_sect/' "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/openssl.cnf"; 	sed -i.ORIG -e '/^activate/s/^/#/' "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/fipsmodule.cnf"; 	[ "$(command -v openssl)" = "$OPENSSL_INSTALL_PATH_PREFIX/bin/openssl" ]; 	openssl version; 	openssl version -d; 		erl -noshell -eval 'ok = crypto:start(), ok = io:format("~p~n~n~p~n~n", [crypto:supports(), ssl:versions()]), init:stop().'; 		addgroup -g 101 -S rabbitmq; 	adduser -u 100 -S -h "$RABBITMQ_DATA_DIR" -G rabbitmq rabbitmq; 	mkdir -p "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	chown -fR rabbitmq:rabbitmq "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	chmod 1777 "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	ln -sf "$RABBITMQ_DATA_DIR/.erlang.cookie" /root/.erlang.cookie; 		apk add --no-cache 		'su-exec>=0.2' 		bash 		procps 		tzdata # buildkit
# Wed, 09 Dec 2026 21:41:25 GMT
ENV RABBITMQ_VERSION=4.4.1
# Wed, 09 Dec 2026 21:41:25 GMT
ENV RABBITMQ_PGP_KEY_ID=0x0A9AF2115F4687BD29803A206B73A36E6026DFCA
# Wed, 09 Dec 2026 21:41:25 GMT
ENV RABBITMQ_HOME=/opt/rabbitmq
# Wed, 09 Dec 2026 21:41:25 GMT
ENV PATH=/opt/rabbitmq/sbin:/opt/erlang/bin:/opt/openssl/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 09 Dec 2026 21:41:32 GMT
RUN set -eux; 	mkdir -p /usr/local/src; 		apk add --no-cache --virtual .build-deps 		gnupg 		xz 	; 		RABBITMQ_SOURCE_URL="https://github.com/rabbitmq/rabbitmq-server/releases/download/v$RABBITMQ_VERSION/rabbitmq-server-generic-unix-latest-toolchain-$RABBITMQ_VERSION.tar.xz"; 	RABBITMQ_PATH="/usr/local/src/rabbitmq-$RABBITMQ_VERSION"; 		wget --output-document "$RABBITMQ_PATH.tar.xz.asc" "$RABBITMQ_SOURCE_URL.asc"; 	wget --output-document "$RABBITMQ_PATH.tar.xz" "$RABBITMQ_SOURCE_URL"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$RABBITMQ_PGP_KEY_ID"; 	gpg --batch --verify "$RABBITMQ_PATH.tar.xz.asc" "$RABBITMQ_PATH.tar.xz"; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		mkdir -p "$RABBITMQ_HOME"; 	tar --extract --file "$RABBITMQ_PATH.tar.xz" --directory "$RABBITMQ_HOME" --strip-components 1; 	rm -rf "$RABBITMQ_PATH"*; 	grep -qE '^SYS_PREFIX=\$\{RABBITMQ_HOME\}$' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	sed -i 's/^SYS_PREFIX=.*$/SYS_PREFIX=/' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	grep -qE '^SYS_PREFIX=$' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	chown -R rabbitmq:rabbitmq "$RABBITMQ_HOME"; 		apk del --no-network .build-deps; 		[ ! -e "$RABBITMQ_DATA_DIR/.erlang.cookie" ]; 	su-exec rabbitmq rabbitmqctl help; 	su-exec rabbitmq rabbitmqctl list_ciphers; 	su-exec rabbitmq rabbitmq-plugins list; 	rm "$RABBITMQ_DATA_DIR/.erlang.cookie" # buildkit
# Wed, 09 Dec 2026 21:41:32 GMT
RUN su-exec rabbitmq rabbitmq-plugins enable --offline rabbitmq_prometheus # buildkit
# Wed, 09 Dec 2026 21:41:33 GMT
RUN ln -sf /opt/rabbitmq/plugins /plugins # buildkit
# Wed, 09 Dec 2026 21:41:33 GMT
ENV HOME=/var/lib/rabbitmq
# Wed, 09 Dec 2026 21:41:33 GMT
VOLUME [/var/lib/rabbitmq]
# Wed, 09 Dec 2026 21:41:33 GMT
ENV LANG=C.UTF-8 LANGUAGE=C.UTF-8 LC_ALL=C.UTF-8
# Wed, 09 Dec 2026 21:41:33 GMT
ENV RUNNING_UNDER_SYSTEMD=true
# Wed, 09 Dec 2026 21:41:33 GMT
COPY --chown=rabbitmq:rabbitmq 10-defaults.conf 20-management_agent.disable_metrics_collector.conf /etc/rabbitmq/conf.d/ # buildkit
# Wed, 09 Dec 2026 21:41:33 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 21:41:33 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 21:41:33 GMT
EXPOSE map[15691/tcp:{} 15692/tcp:{} 25672/tcp:{} 4369/tcp:{} 5671/tcp:{} 5672/tcp:{}]
# Wed, 09 Dec 2026 21:41:33 GMT
CMD ["rabbitmq-server"]
```

-	Layers:
	-	`sha256:b03a6a637b37a567a0d97c6b3fed751c70b3c6dc182c96db1d99698bafa93463`  
		Last Modified: Fri, 04 Dec 2026 01:22:30 GMT  
		Size: 3.3 MB (3285517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:092513447f9b335564ab5844f8502a956a96b9e809cd0a0793c80dac0308a30d`  
		Last Modified: Wed, 09 Dec 2026 21:41:49 GMT  
		Size: 38.4 MB (38386516 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dbfc5f85ef6c10f6a1002471eaf317c5a67a388dfbf247e974530ff67b0a89c2`  
		Last Modified: Wed, 09 Dec 2026 21:41:48 GMT  
		Size: 7.5 MB (7474743 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:031c3d559708deba8fde3f6f06921d7187727ca51fa5d487b1e2731846d9b2c7`  
		Last Modified: Wed, 09 Dec 2026 21:41:48 GMT  
		Size: 1.3 MB (1329239 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9af061b21ac4e79515b9de812c430116e42ac58a81ae1161ad6f8156c2d74d73`  
		Last Modified: Wed, 09 Dec 2026 21:41:49 GMT  
		Size: 27.0 MB (27009427 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e6b1d887d467c447617dae62caab31d0c752f2e7fba76a9b1c24b95b3725146`  
		Last Modified: Wed, 09 Dec 2026 21:41:49 GMT  
		Size: 191.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:08d167e417aab2797ae8d7efbec07fb98de53800d8c8c2f85ec78ad3238e0813`  
		Last Modified: Wed, 09 Dec 2026 21:41:49 GMT  
		Size: 109.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0974b9de185f986d5c9bf2c0081b3a3a3b8213a059bc6a4280ed66775c771a63`  
		Last Modified: Wed, 09 Dec 2026 21:41:50 GMT  
		Size: 620.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd0ba43a27603277f17b0ab8477afd1172b1e169a2b0d246ffd836282e305382`  
		Last Modified: Wed, 09 Dec 2026 21:41:50 GMT  
		Size: 828.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rabbitmq:4-alpine` - unknown; unknown

```console
$ docker pull rabbitmq@sha256:a4ca428b530169906c2ffa4644686a1dee3cc0b0e473e968da6225c1e2cdbe2d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.8 MB (6764581 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:94be31e6a042a4f3af8b00f780ff220ac481a2fba27c734ff781bc590965a2bc`

```dockerfile
```

-	Layers:
	-	`sha256:ea00d121c8acd704129626a730921934acd4f7cd6ea965a71b84da4ebe2c88ef`  
		Last Modified: Wed, 09 Dec 2026 21:41:47 GMT  
		Size: 674.5 KB (674547 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:39c0c4f356b7abbc25b0f7f3823b0dc3fc0e623f324d8611fb8c3353d7f5a356`  
		Last Modified: Wed, 09 Dec 2026 21:41:48 GMT  
		Size: 3.1 MB (3091611 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f179d064da4e201daf8dd3c95c493f5750298594d081d2a52fa4f019e9deede0`  
		Last Modified: Wed, 09 Dec 2026 21:41:48 GMT  
		Size: 2.9 MB (2937937 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1c7893cb9e1eb89b7678ecddf12952c625ee5d9f367ae8158d42c70b0d48b141`  
		Last Modified: Wed, 09 Dec 2026 21:41:48 GMT  
		Size: 60.5 KB (60486 bytes)  
		MIME: application/vnd.in-toto+json

### `rabbitmq:4-alpine` - linux; arm64 variant v8

```console
$ docker pull rabbitmq@sha256:9e8d71cb38e79473806efb6eeedd40238d5c42f77950e95bce005dc9f9fd3e98
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **89.8 MB (89845950 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fb097cc5c3344a696e50dc47aa94a7c930406c22d3243e1b0aa66d0b4817796e`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["rabbitmq-server"]`

```dockerfile
# Fri, 04 Dec 2026 01:26:11 GMT
ADD alpine-minirootfs-3.25.0-aarch64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:26:11 GMT
CMD ["/bin/sh"]
# Wed, 09 Dec 2026 21:33:19 GMT
ENV ERLANG_INSTALL_PATH_PREFIX=/opt/erlang
# Wed, 09 Dec 2026 21:33:19 GMT
ENV OPENSSL_INSTALL_PATH_PREFIX=/opt/openssl
# Wed, 09 Dec 2026 21:33:19 GMT
COPY /opt/erlang /opt/erlang # buildkit
# Wed, 09 Dec 2026 21:33:19 GMT
COPY /opt/openssl /opt/openssl # buildkit
# Wed, 09 Dec 2026 21:33:19 GMT
ENV PATH=/opt/erlang/bin:/opt/openssl/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 09 Dec 2026 21:33:19 GMT
ENV RABBITMQ_DATA_DIR=/var/lib/rabbitmq
# Wed, 09 Dec 2026 21:33:21 GMT
RUN set -eux; 	ln -vsf /etc/ssl/certs /etc/ssl/private "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl"; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive $ERLANG_INSTALL_PATH_PREFIX $OPENSSL_INSTALL_PATH_PREFIX 			| tr ',' '\n' 			| sort -u 			| grep -v '^$\|lib\(crypto\|ssl\)' 			| awk 'system("test -e /usr/local/lib/" $1) == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-cache --virtual .otp-run-deps $runDeps; 		sed -i.ORIG -e "/\.include.*fips/ s!.*!.include $OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/fipsmodule.cnf!" 		-e '/# fips =/s/.*/fips = fips_sect/' "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/openssl.cnf"; 	sed -i.ORIG -e '/^activate/s/^/#/' "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/fipsmodule.cnf"; 	[ "$(command -v openssl)" = "$OPENSSL_INSTALL_PATH_PREFIX/bin/openssl" ]; 	openssl version; 	openssl version -d; 		erl -noshell -eval 'ok = crypto:start(), ok = io:format("~p~n~n~p~n~n", [crypto:supports(), ssl:versions()]), init:stop().'; 		addgroup -g 101 -S rabbitmq; 	adduser -u 100 -S -h "$RABBITMQ_DATA_DIR" -G rabbitmq rabbitmq; 	mkdir -p "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	chown -fR rabbitmq:rabbitmq "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	chmod 1777 "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	ln -sf "$RABBITMQ_DATA_DIR/.erlang.cookie" /root/.erlang.cookie; 		apk add --no-cache 		'su-exec>=0.2' 		bash 		procps 		tzdata # buildkit
# Wed, 09 Dec 2026 21:33:21 GMT
ENV RABBITMQ_VERSION=4.4.1
# Wed, 09 Dec 2026 21:33:21 GMT
ENV RABBITMQ_PGP_KEY_ID=0x0A9AF2115F4687BD29803A206B73A36E6026DFCA
# Wed, 09 Dec 2026 21:33:21 GMT
ENV RABBITMQ_HOME=/opt/rabbitmq
# Wed, 09 Dec 2026 21:33:21 GMT
ENV PATH=/opt/rabbitmq/sbin:/opt/erlang/bin:/opt/openssl/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 09 Dec 2026 21:33:27 GMT
RUN set -eux; 	mkdir -p /usr/local/src; 		apk add --no-cache --virtual .build-deps 		gnupg 		xz 	; 		RABBITMQ_SOURCE_URL="https://github.com/rabbitmq/rabbitmq-server/releases/download/v$RABBITMQ_VERSION/rabbitmq-server-generic-unix-latest-toolchain-$RABBITMQ_VERSION.tar.xz"; 	RABBITMQ_PATH="/usr/local/src/rabbitmq-$RABBITMQ_VERSION"; 		wget --output-document "$RABBITMQ_PATH.tar.xz.asc" "$RABBITMQ_SOURCE_URL.asc"; 	wget --output-document "$RABBITMQ_PATH.tar.xz" "$RABBITMQ_SOURCE_URL"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$RABBITMQ_PGP_KEY_ID"; 	gpg --batch --verify "$RABBITMQ_PATH.tar.xz.asc" "$RABBITMQ_PATH.tar.xz"; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		mkdir -p "$RABBITMQ_HOME"; 	tar --extract --file "$RABBITMQ_PATH.tar.xz" --directory "$RABBITMQ_HOME" --strip-components 1; 	rm -rf "$RABBITMQ_PATH"*; 	grep -qE '^SYS_PREFIX=\$\{RABBITMQ_HOME\}$' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	sed -i 's/^SYS_PREFIX=.*$/SYS_PREFIX=/' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	grep -qE '^SYS_PREFIX=$' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	chown -R rabbitmq:rabbitmq "$RABBITMQ_HOME"; 		apk del --no-network .build-deps; 		[ ! -e "$RABBITMQ_DATA_DIR/.erlang.cookie" ]; 	su-exec rabbitmq rabbitmqctl help; 	su-exec rabbitmq rabbitmqctl list_ciphers; 	su-exec rabbitmq rabbitmq-plugins list; 	rm "$RABBITMQ_DATA_DIR/.erlang.cookie" # buildkit
# Wed, 09 Dec 2026 21:33:28 GMT
RUN su-exec rabbitmq rabbitmq-plugins enable --offline rabbitmq_prometheus # buildkit
# Wed, 09 Dec 2026 21:33:28 GMT
RUN ln -sf /opt/rabbitmq/plugins /plugins # buildkit
# Wed, 09 Dec 2026 21:33:28 GMT
ENV HOME=/var/lib/rabbitmq
# Wed, 09 Dec 2026 21:33:28 GMT
VOLUME [/var/lib/rabbitmq]
# Wed, 09 Dec 2026 21:33:28 GMT
ENV LANG=C.UTF-8 LANGUAGE=C.UTF-8 LC_ALL=C.UTF-8
# Wed, 09 Dec 2026 21:33:28 GMT
ENV RUNNING_UNDER_SYSTEMD=true
# Wed, 09 Dec 2026 21:33:28 GMT
COPY --chown=rabbitmq:rabbitmq 10-defaults.conf 20-management_agent.disable_metrics_collector.conf /etc/rabbitmq/conf.d/ # buildkit
# Wed, 09 Dec 2026 21:33:28 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 21:33:28 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 21:33:28 GMT
EXPOSE map[15691/tcp:{} 15692/tcp:{} 25672/tcp:{} 4369/tcp:{} 5671/tcp:{} 5672/tcp:{}]
# Wed, 09 Dec 2026 21:33:28 GMT
CMD ["rabbitmq-server"]
```

-	Layers:
	-	`sha256:9da433b04da59ef99c04cb4adb18de4b272fa6f5116efa4eb779876d95e50f39`  
		Last Modified: Fri, 04 Dec 2026 01:26:16 GMT  
		Size: 4.2 MB (4205320 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:63f12d6f784a2cbc851ca6bbf6ea7cd9db92882018dc20106699c555b35b6c50`  
		Last Modified: Wed, 09 Dec 2026 21:33:47 GMT  
		Size: 46.1 MB (46066738 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:709be780bbd2133a2bb8c3d28cf311dd3dc92a2ab459d8c8156eebf225f2ba09`  
		Last Modified: Wed, 09 Dec 2026 21:33:45 GMT  
		Size: 10.0 MB (10034953 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c68fdb2f7daf6c24364b1bedf38bd4e41f5a7aa5ce37f2922af8adec9b64ee90`  
		Last Modified: Wed, 09 Dec 2026 21:33:45 GMT  
		Size: 2.5 MB (2527611 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:878097788aa0aca0df515d0dbe303fe527ddfcb8c8c8c7a0a16588a98742cc1f`  
		Last Modified: Wed, 09 Dec 2026 21:33:46 GMT  
		Size: 27.0 MB (27009582 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99bf220c395aa3204dbfdb89f1de4419253e40c8a791e4cf67cf6e1011fa0fbb`  
		Last Modified: Wed, 09 Dec 2026 21:33:46 GMT  
		Size: 193.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d834edc4f5d77fdaf9ef57ce9d64137c195c99c76e0148f7e1a713cf6e734570`  
		Last Modified: Wed, 09 Dec 2026 21:33:46 GMT  
		Size: 109.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:972cf3a87ad354e5120405c0deb948466cc3ba04f2c021d0b15956791759bd31`  
		Last Modified: Wed, 09 Dec 2026 21:33:47 GMT  
		Size: 615.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d1a413fd5128da3bf70fac8f16b60e7884cbd3cbc6d245e388fd4da37928db47`  
		Last Modified: Wed, 09 Dec 2026 21:33:47 GMT  
		Size: 829.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rabbitmq:4-alpine` - unknown; unknown

```console
$ docker pull rabbitmq@sha256:ae9373ae12a5115a33fbde1820c840d08a63a1770d3917dbb19dd356dc83c251
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.1 MB (7107580 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:30d5fe0dd145e2cc89420f0af113c1511a2e56391f44666f7f478f917782e17b`

```dockerfile
```

-	Layers:
	-	`sha256:228e98f5928992298c67f8cfc051158c2e8991029dd6aac97b08c2c1213175b4`  
		Last Modified: Wed, 09 Dec 2026 21:33:45 GMT  
		Size: 676.6 KB (676557 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1b84cf4dd813c594b9080a8183deee7564d90431134a63eb02a514bdd97c9094`  
		Last Modified: Wed, 09 Dec 2026 21:33:45 GMT  
		Size: 3.3 MB (3262079 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e91349f66f910e340e02b2bc5e4f6621bd4e0877d51d3d1606697d37cf0b9662`  
		Last Modified: Wed, 09 Dec 2026 21:33:45 GMT  
		Size: 3.1 MB (3108411 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a6ac0ce9b62fbfe4fa57330767cfa153a1826179004b4eb099729c789c663e49`  
		Last Modified: Wed, 09 Dec 2026 21:33:45 GMT  
		Size: 60.5 KB (60533 bytes)  
		MIME: application/vnd.in-toto+json

### `rabbitmq:4-alpine` - linux; 386

```console
$ docker pull rabbitmq@sha256:c9f29ed20049e2e21e765aa91e50fdf0026551caf07d45e96e554c6c81b4ad19
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **80.0 MB (79997981 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:588c7fd01e0eda775c576886760c04dc65f59efc5115c166e6be432221e8127c`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["rabbitmq-server"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:23 GMT
ADD alpine-minirootfs-3.25.0-x86.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:23 GMT
CMD ["/bin/sh"]
# Wed, 09 Dec 2026 21:39:09 GMT
ENV ERLANG_INSTALL_PATH_PREFIX=/opt/erlang
# Wed, 09 Dec 2026 21:39:09 GMT
ENV OPENSSL_INSTALL_PATH_PREFIX=/opt/openssl
# Wed, 09 Dec 2026 21:39:09 GMT
COPY /opt/erlang /opt/erlang # buildkit
# Wed, 09 Dec 2026 21:39:09 GMT
COPY /opt/openssl /opt/openssl # buildkit
# Wed, 09 Dec 2026 21:39:09 GMT
ENV PATH=/opt/erlang/bin:/opt/openssl/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 09 Dec 2026 21:39:09 GMT
ENV RABBITMQ_DATA_DIR=/var/lib/rabbitmq
# Wed, 09 Dec 2026 21:39:11 GMT
RUN set -eux; 	ln -vsf /etc/ssl/certs /etc/ssl/private "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl"; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive $ERLANG_INSTALL_PATH_PREFIX $OPENSSL_INSTALL_PATH_PREFIX 			| tr ',' '\n' 			| sort -u 			| grep -v '^$\|lib\(crypto\|ssl\)' 			| awk 'system("test -e /usr/local/lib/" $1) == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-cache --virtual .otp-run-deps $runDeps; 		sed -i.ORIG -e "/\.include.*fips/ s!.*!.include $OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/fipsmodule.cnf!" 		-e '/# fips =/s/.*/fips = fips_sect/' "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/openssl.cnf"; 	sed -i.ORIG -e '/^activate/s/^/#/' "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/fipsmodule.cnf"; 	[ "$(command -v openssl)" = "$OPENSSL_INSTALL_PATH_PREFIX/bin/openssl" ]; 	openssl version; 	openssl version -d; 		erl -noshell -eval 'ok = crypto:start(), ok = io:format("~p~n~n~p~n~n", [crypto:supports(), ssl:versions()]), init:stop().'; 		addgroup -g 101 -S rabbitmq; 	adduser -u 100 -S -h "$RABBITMQ_DATA_DIR" -G rabbitmq rabbitmq; 	mkdir -p "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	chown -fR rabbitmq:rabbitmq "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	chmod 1777 "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	ln -sf "$RABBITMQ_DATA_DIR/.erlang.cookie" /root/.erlang.cookie; 		apk add --no-cache 		'su-exec>=0.2' 		bash 		procps 		tzdata # buildkit
# Wed, 09 Dec 2026 21:39:11 GMT
ENV RABBITMQ_VERSION=4.4.1
# Wed, 09 Dec 2026 21:39:11 GMT
ENV RABBITMQ_PGP_KEY_ID=0x0A9AF2115F4687BD29803A206B73A36E6026DFCA
# Wed, 09 Dec 2026 21:39:11 GMT
ENV RABBITMQ_HOME=/opt/rabbitmq
# Wed, 09 Dec 2026 21:39:11 GMT
ENV PATH=/opt/rabbitmq/sbin:/opt/erlang/bin:/opt/openssl/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 09 Dec 2026 21:39:18 GMT
RUN set -eux; 	mkdir -p /usr/local/src; 		apk add --no-cache --virtual .build-deps 		gnupg 		xz 	; 		RABBITMQ_SOURCE_URL="https://github.com/rabbitmq/rabbitmq-server/releases/download/v$RABBITMQ_VERSION/rabbitmq-server-generic-unix-latest-toolchain-$RABBITMQ_VERSION.tar.xz"; 	RABBITMQ_PATH="/usr/local/src/rabbitmq-$RABBITMQ_VERSION"; 		wget --output-document "$RABBITMQ_PATH.tar.xz.asc" "$RABBITMQ_SOURCE_URL.asc"; 	wget --output-document "$RABBITMQ_PATH.tar.xz" "$RABBITMQ_SOURCE_URL"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$RABBITMQ_PGP_KEY_ID"; 	gpg --batch --verify "$RABBITMQ_PATH.tar.xz.asc" "$RABBITMQ_PATH.tar.xz"; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		mkdir -p "$RABBITMQ_HOME"; 	tar --extract --file "$RABBITMQ_PATH.tar.xz" --directory "$RABBITMQ_HOME" --strip-components 1; 	rm -rf "$RABBITMQ_PATH"*; 	grep -qE '^SYS_PREFIX=\$\{RABBITMQ_HOME\}$' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	sed -i 's/^SYS_PREFIX=.*$/SYS_PREFIX=/' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	grep -qE '^SYS_PREFIX=$' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	chown -R rabbitmq:rabbitmq "$RABBITMQ_HOME"; 		apk del --no-network .build-deps; 		[ ! -e "$RABBITMQ_DATA_DIR/.erlang.cookie" ]; 	su-exec rabbitmq rabbitmqctl help; 	su-exec rabbitmq rabbitmqctl list_ciphers; 	su-exec rabbitmq rabbitmq-plugins list; 	rm "$RABBITMQ_DATA_DIR/.erlang.cookie" # buildkit
# Wed, 09 Dec 2026 21:39:19 GMT
RUN su-exec rabbitmq rabbitmq-plugins enable --offline rabbitmq_prometheus # buildkit
# Wed, 09 Dec 2026 21:39:19 GMT
RUN ln -sf /opt/rabbitmq/plugins /plugins # buildkit
# Wed, 09 Dec 2026 21:39:19 GMT
ENV HOME=/var/lib/rabbitmq
# Wed, 09 Dec 2026 21:39:19 GMT
VOLUME [/var/lib/rabbitmq]
# Wed, 09 Dec 2026 21:39:19 GMT
ENV LANG=C.UTF-8 LANGUAGE=C.UTF-8 LC_ALL=C.UTF-8
# Wed, 09 Dec 2026 21:39:19 GMT
ENV RUNNING_UNDER_SYSTEMD=true
# Wed, 09 Dec 2026 21:39:19 GMT
COPY --chown=rabbitmq:rabbitmq 10-defaults.conf 20-management_agent.disable_metrics_collector.conf /etc/rabbitmq/conf.d/ # buildkit
# Wed, 09 Dec 2026 21:39:19 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 21:39:19 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 21:39:19 GMT
EXPOSE map[15691/tcp:{} 15692/tcp:{} 25672/tcp:{} 4369/tcp:{} 5671/tcp:{} 5672/tcp:{}]
# Wed, 09 Dec 2026 21:39:19 GMT
CMD ["rabbitmq-server"]
```

-	Layers:
	-	`sha256:087fcfd3da7821e5b3b14d6b59db37bd9ab9b54f578dedce1b58bdcd98c5b158`  
		Last Modified: Fri, 04 Dec 2026 01:22:28 GMT  
		Size: 3.7 MB (3693956 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:491cfe764b351b1f480a066fcfdcb03a54d90f1a24b69df60e59846cda46c506`  
		Last Modified: Wed, 09 Dec 2026 21:39:35 GMT  
		Size: 38.6 MB (38628210 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37f925708954ddb72d1a8e68a8ce27d6481cc87e8bc22ea1e9ef9b1c7be942c3`  
		Last Modified: Wed, 09 Dec 2026 21:39:34 GMT  
		Size: 9.2 MB (9236722 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:faeadc4ecd0dd7179ad533f40c56dbf6ab5931a189ef85fb7a93267225f0b60f`  
		Last Modified: Wed, 09 Dec 2026 21:39:33 GMT  
		Size: 1.4 MB (1428201 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ba670c664a338d4e9e480bead8ec2ddb54635ab1cde788d074dbf021adb0962`  
		Last Modified: Wed, 09 Dec 2026 21:39:34 GMT  
		Size: 27.0 MB (27009140 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7fa7494733643cc6b022072b3b4a41447bb4f2abf263d79ca0fff397addef21d`  
		Last Modified: Wed, 09 Dec 2026 21:39:34 GMT  
		Size: 193.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:747a0998518e9be193b86f0edd93847b796f21b03b174e0b1e0b6631a5c2065c`  
		Last Modified: Wed, 09 Dec 2026 21:39:35 GMT  
		Size: 109.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aae19ad2bce00f08c2d73046387a7cd4ac40e46f4304293893fed4acad094b0c`  
		Last Modified: Wed, 09 Dec 2026 21:39:35 GMT  
		Size: 619.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0fddb84848d36ab2f4bbb97f5fd28b1cc2a3b0adbcd4c7dc3df225f370a40b81`  
		Last Modified: Wed, 09 Dec 2026 21:39:36 GMT  
		Size: 831.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rabbitmq:4-alpine` - unknown; unknown

```console
$ docker pull rabbitmq@sha256:58ecf20946be4e85bccb614b6a611719c09dd1387785461f16454528c4c2a319
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.0 MB (6986273 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:58c9651f3ba2b22c23f824443ba49a3331cb4be94759828a690bc94693575886`

```dockerfile
```

-	Layers:
	-	`sha256:1d5d70ca13cb563ab96861c6245f84483ff5a263382953151ef21e10079de550`  
		Last Modified: Wed, 09 Dec 2026 21:39:33 GMT  
		Size: 671.4 KB (671411 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1daa2cc0ca839a39a56fee162ae9fd59dee915846d4574e0d756b8188dab4682`  
		Last Modified: Wed, 09 Dec 2026 21:39:33 GMT  
		Size: 3.2 MB (3203485 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3b48606e950644472eaa7202c439841a855f0f860bd161758291047461c40f9b`  
		Last Modified: Wed, 09 Dec 2026 21:39:33 GMT  
		Size: 3.1 MB (3051138 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:373153a320eee191a6ae8bbf98961b9a2a7d3204ef50d099993f2a1be7d1c162`  
		Last Modified: Wed, 09 Dec 2026 21:39:33 GMT  
		Size: 60.2 KB (60239 bytes)  
		MIME: application/vnd.in-toto+json

### `rabbitmq:4-alpine` - linux; ppc64le

```console
$ docker pull rabbitmq@sha256:aeca15252ed553df8f994e0aa6e1bc0d8a9c30ce91ea15c8f6fe392f584ff7f3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **81.6 MB (81575685 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cc8fa7f8587b28fe4adc5037f1372ff0dd7138a915140f1d657e961071a340c5`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["rabbitmq-server"]`

```dockerfile
# Fri, 04 Dec 2026 01:46:28 GMT
ADD alpine-minirootfs-3.25.0-ppc64le.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:46:28 GMT
CMD ["/bin/sh"]
# Wed, 09 Dec 2026 22:01:08 GMT
ENV ERLANG_INSTALL_PATH_PREFIX=/opt/erlang
# Wed, 09 Dec 2026 22:01:08 GMT
ENV OPENSSL_INSTALL_PATH_PREFIX=/opt/openssl
# Wed, 09 Dec 2026 22:01:08 GMT
COPY /opt/erlang /opt/erlang # buildkit
# Wed, 09 Dec 2026 22:01:09 GMT
COPY /opt/openssl /opt/openssl # buildkit
# Wed, 09 Dec 2026 22:01:09 GMT
ENV PATH=/opt/erlang/bin:/opt/openssl/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 09 Dec 2026 22:01:09 GMT
ENV RABBITMQ_DATA_DIR=/var/lib/rabbitmq
# Wed, 09 Dec 2026 22:01:12 GMT
RUN set -eux; 	ln -vsf /etc/ssl/certs /etc/ssl/private "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl"; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive $ERLANG_INSTALL_PATH_PREFIX $OPENSSL_INSTALL_PATH_PREFIX 			| tr ',' '\n' 			| sort -u 			| grep -v '^$\|lib\(crypto\|ssl\)' 			| awk 'system("test -e /usr/local/lib/" $1) == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-cache --virtual .otp-run-deps $runDeps; 		sed -i.ORIG -e "/\.include.*fips/ s!.*!.include $OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/fipsmodule.cnf!" 		-e '/# fips =/s/.*/fips = fips_sect/' "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/openssl.cnf"; 	sed -i.ORIG -e '/^activate/s/^/#/' "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/fipsmodule.cnf"; 	[ "$(command -v openssl)" = "$OPENSSL_INSTALL_PATH_PREFIX/bin/openssl" ]; 	openssl version; 	openssl version -d; 		erl -noshell -eval 'ok = crypto:start(), ok = io:format("~p~n~n~p~n~n", [crypto:supports(), ssl:versions()]), init:stop().'; 		addgroup -g 101 -S rabbitmq; 	adduser -u 100 -S -h "$RABBITMQ_DATA_DIR" -G rabbitmq rabbitmq; 	mkdir -p "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	chown -fR rabbitmq:rabbitmq "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	chmod 1777 "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	ln -sf "$RABBITMQ_DATA_DIR/.erlang.cookie" /root/.erlang.cookie; 		apk add --no-cache 		'su-exec>=0.2' 		bash 		procps 		tzdata # buildkit
# Wed, 09 Dec 2026 22:01:12 GMT
ENV RABBITMQ_VERSION=4.4.1
# Wed, 09 Dec 2026 22:01:12 GMT
ENV RABBITMQ_PGP_KEY_ID=0x0A9AF2115F4687BD29803A206B73A36E6026DFCA
# Wed, 09 Dec 2026 22:01:12 GMT
ENV RABBITMQ_HOME=/opt/rabbitmq
# Wed, 09 Dec 2026 22:01:12 GMT
ENV PATH=/opt/rabbitmq/sbin:/opt/erlang/bin:/opt/openssl/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 09 Dec 2026 22:01:23 GMT
RUN set -eux; 	mkdir -p /usr/local/src; 		apk add --no-cache --virtual .build-deps 		gnupg 		xz 	; 		RABBITMQ_SOURCE_URL="https://github.com/rabbitmq/rabbitmq-server/releases/download/v$RABBITMQ_VERSION/rabbitmq-server-generic-unix-latest-toolchain-$RABBITMQ_VERSION.tar.xz"; 	RABBITMQ_PATH="/usr/local/src/rabbitmq-$RABBITMQ_VERSION"; 		wget --output-document "$RABBITMQ_PATH.tar.xz.asc" "$RABBITMQ_SOURCE_URL.asc"; 	wget --output-document "$RABBITMQ_PATH.tar.xz" "$RABBITMQ_SOURCE_URL"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$RABBITMQ_PGP_KEY_ID"; 	gpg --batch --verify "$RABBITMQ_PATH.tar.xz.asc" "$RABBITMQ_PATH.tar.xz"; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		mkdir -p "$RABBITMQ_HOME"; 	tar --extract --file "$RABBITMQ_PATH.tar.xz" --directory "$RABBITMQ_HOME" --strip-components 1; 	rm -rf "$RABBITMQ_PATH"*; 	grep -qE '^SYS_PREFIX=\$\{RABBITMQ_HOME\}$' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	sed -i 's/^SYS_PREFIX=.*$/SYS_PREFIX=/' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	grep -qE '^SYS_PREFIX=$' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	chown -R rabbitmq:rabbitmq "$RABBITMQ_HOME"; 		apk del --no-network .build-deps; 		[ ! -e "$RABBITMQ_DATA_DIR/.erlang.cookie" ]; 	su-exec rabbitmq rabbitmqctl help; 	su-exec rabbitmq rabbitmqctl list_ciphers; 	su-exec rabbitmq rabbitmq-plugins list; 	rm "$RABBITMQ_DATA_DIR/.erlang.cookie" # buildkit
# Wed, 09 Dec 2026 22:01:26 GMT
RUN su-exec rabbitmq rabbitmq-plugins enable --offline rabbitmq_prometheus # buildkit
# Wed, 09 Dec 2026 22:01:27 GMT
RUN ln -sf /opt/rabbitmq/plugins /plugins # buildkit
# Wed, 09 Dec 2026 22:01:27 GMT
ENV HOME=/var/lib/rabbitmq
# Wed, 09 Dec 2026 22:01:27 GMT
VOLUME [/var/lib/rabbitmq]
# Wed, 09 Dec 2026 22:01:27 GMT
ENV LANG=C.UTF-8 LANGUAGE=C.UTF-8 LC_ALL=C.UTF-8
# Wed, 09 Dec 2026 22:01:27 GMT
ENV RUNNING_UNDER_SYSTEMD=true
# Wed, 09 Dec 2026 22:01:28 GMT
COPY --chown=rabbitmq:rabbitmq 10-defaults.conf 20-management_agent.disable_metrics_collector.conf /etc/rabbitmq/conf.d/ # buildkit
# Wed, 09 Dec 2026 22:01:28 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 22:01:28 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 22:01:28 GMT
EXPOSE map[15691/tcp:{} 15692/tcp:{} 25672/tcp:{} 4369/tcp:{} 5671/tcp:{} 5672/tcp:{}]
# Wed, 09 Dec 2026 22:01:28 GMT
CMD ["rabbitmq-server"]
```

-	Layers:
	-	`sha256:27566861a3922d00c54c643ab0ecde690b5e51cfc5481300eed1d56fdbc4a6d9`  
		Last Modified: Fri, 04 Dec 2026 01:46:40 GMT  
		Size: 3.8 MB (3837217 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:57e65a3d15bb8cf0587b7f1a1b38f664c71591b8ae95ea20afe6b7b064621cb3`  
		Last Modified: Wed, 09 Dec 2026 22:02:07 GMT  
		Size: 39.2 MB (39163713 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b84f481eeee0f136b846150ee783525d5860b05411264fe5f24a0bbbe9e7a5b`  
		Last Modified: Wed, 09 Dec 2026 22:02:06 GMT  
		Size: 10.0 MB (10005357 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:995c342113899a495ff65990e7214b9a12474ae65a59ee51ea5a9de64137f838`  
		Last Modified: Wed, 09 Dec 2026 22:02:06 GMT  
		Size: 1.6 MB (1558466 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d74a3006cf43b1da81a23415e50173b0687d95a449cc9d41ee4899ad3b8b1d7e`  
		Last Modified: Wed, 09 Dec 2026 22:02:07 GMT  
		Size: 27.0 MB (27009176 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:12a6160859bbce450ed53f11372efbaf439f24d827fdb3e200f183ca32c2877f`  
		Last Modified: Wed, 09 Dec 2026 22:02:07 GMT  
		Size: 192.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a12662347c578e5cdd55ff33c46cbbcec3191469091ee0c96fc1c3ff6b4c25c4`  
		Last Modified: Wed, 09 Dec 2026 22:02:08 GMT  
		Size: 109.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:229164277a36491251b2d5f45f1f5d4ae5d3ad270d363ffc499d6abd53c9fa63`  
		Last Modified: Wed, 09 Dec 2026 22:02:08 GMT  
		Size: 624.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5cdbe49069dd70178b977d4f0cf6a374b6543e34d6764f2d2060027044591ea7`  
		Last Modified: Wed, 09 Dec 2026 22:02:08 GMT  
		Size: 831.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rabbitmq:4-alpine` - unknown; unknown

```console
$ docker pull rabbitmq@sha256:6b3acfd69a5f44071393ec52462f1798d12e207ae37af82221d69d257a33be78
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.0 MB (7010304 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:98172ce68a74f689d35a753d5f261b85cfae1bbd23ec78a8b38bf6e3dad0254d`

```dockerfile
```

-	Layers:
	-	`sha256:7b152e437675d32a87721c8a07be9f9c5fd7492f25c5657eb50f62df01610cb6`  
		Last Modified: Wed, 09 Dec 2026 22:02:06 GMT  
		Size: 671.6 KB (671554 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b755bb52f322462274d536f8238026ba99bbdf2f7e154c46c28f271a78fede7f`  
		Last Modified: Wed, 09 Dec 2026 22:02:06 GMT  
		Size: 3.2 MB (3216036 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7f7dec4ee3b3feaec1020673341870dac3e210a6d7723b685c316577883579d9`  
		Last Modified: Wed, 09 Dec 2026 22:02:06 GMT  
		Size: 3.1 MB (3062356 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:87599f0e5d440660b5c1372e19280599e388f54d68ab32b3f53692fc329d6d29`  
		Last Modified: Wed, 09 Dec 2026 22:02:05 GMT  
		Size: 60.4 KB (60358 bytes)  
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
$ docker pull rabbitmq@sha256:aab0ffb57358fc316cef53614386f9c77dc3d4b0984292e10ff309c2307eab12
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **79.8 MB (79772663 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8fe5feb43705d55651f35c2d173f517e86ccb17ea772075ca70db18fe32ccdde`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["rabbitmq-server"]`

```dockerfile
# Fri, 04 Dec 2026 02:02:01 GMT
ADD alpine-minirootfs-3.25.0-s390x.tar.gz / # buildkit
# Fri, 04 Dec 2026 02:02:01 GMT
CMD ["/bin/sh"]
# Wed, 09 Dec 2026 21:41:15 GMT
ENV ERLANG_INSTALL_PATH_PREFIX=/opt/erlang
# Wed, 09 Dec 2026 21:41:15 GMT
ENV OPENSSL_INSTALL_PATH_PREFIX=/opt/openssl
# Wed, 09 Dec 2026 21:41:15 GMT
COPY /opt/erlang /opt/erlang # buildkit
# Wed, 09 Dec 2026 21:41:16 GMT
COPY /opt/openssl /opt/openssl # buildkit
# Wed, 09 Dec 2026 21:41:16 GMT
ENV PATH=/opt/erlang/bin:/opt/openssl/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 09 Dec 2026 21:41:16 GMT
ENV RABBITMQ_DATA_DIR=/var/lib/rabbitmq
# Wed, 09 Dec 2026 21:41:20 GMT
RUN set -eux; 	ln -vsf /etc/ssl/certs /etc/ssl/private "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl"; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive $ERLANG_INSTALL_PATH_PREFIX $OPENSSL_INSTALL_PATH_PREFIX 			| tr ',' '\n' 			| sort -u 			| grep -v '^$\|lib\(crypto\|ssl\)' 			| awk 'system("test -e /usr/local/lib/" $1) == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-cache --virtual .otp-run-deps $runDeps; 		sed -i.ORIG -e "/\.include.*fips/ s!.*!.include $OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/fipsmodule.cnf!" 		-e '/# fips =/s/.*/fips = fips_sect/' "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/openssl.cnf"; 	sed -i.ORIG -e '/^activate/s/^/#/' "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/fipsmodule.cnf"; 	[ "$(command -v openssl)" = "$OPENSSL_INSTALL_PATH_PREFIX/bin/openssl" ]; 	openssl version; 	openssl version -d; 		erl -noshell -eval 'ok = crypto:start(), ok = io:format("~p~n~n~p~n~n", [crypto:supports(), ssl:versions()]), init:stop().'; 		addgroup -g 101 -S rabbitmq; 	adduser -u 100 -S -h "$RABBITMQ_DATA_DIR" -G rabbitmq rabbitmq; 	mkdir -p "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	chown -fR rabbitmq:rabbitmq "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	chmod 1777 "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	ln -sf "$RABBITMQ_DATA_DIR/.erlang.cookie" /root/.erlang.cookie; 		apk add --no-cache 		'su-exec>=0.2' 		bash 		procps 		tzdata # buildkit
# Wed, 09 Dec 2026 21:41:20 GMT
ENV RABBITMQ_VERSION=4.4.1
# Wed, 09 Dec 2026 21:41:20 GMT
ENV RABBITMQ_PGP_KEY_ID=0x0A9AF2115F4687BD29803A206B73A36E6026DFCA
# Wed, 09 Dec 2026 21:41:20 GMT
ENV RABBITMQ_HOME=/opt/rabbitmq
# Wed, 09 Dec 2026 21:41:20 GMT
ENV PATH=/opt/rabbitmq/sbin:/opt/erlang/bin:/opt/openssl/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 09 Dec 2026 21:41:31 GMT
RUN set -eux; 	mkdir -p /usr/local/src; 		apk add --no-cache --virtual .build-deps 		gnupg 		xz 	; 		RABBITMQ_SOURCE_URL="https://github.com/rabbitmq/rabbitmq-server/releases/download/v$RABBITMQ_VERSION/rabbitmq-server-generic-unix-latest-toolchain-$RABBITMQ_VERSION.tar.xz"; 	RABBITMQ_PATH="/usr/local/src/rabbitmq-$RABBITMQ_VERSION"; 		wget --output-document "$RABBITMQ_PATH.tar.xz.asc" "$RABBITMQ_SOURCE_URL.asc"; 	wget --output-document "$RABBITMQ_PATH.tar.xz" "$RABBITMQ_SOURCE_URL"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$RABBITMQ_PGP_KEY_ID"; 	gpg --batch --verify "$RABBITMQ_PATH.tar.xz.asc" "$RABBITMQ_PATH.tar.xz"; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		mkdir -p "$RABBITMQ_HOME"; 	tar --extract --file "$RABBITMQ_PATH.tar.xz" --directory "$RABBITMQ_HOME" --strip-components 1; 	rm -rf "$RABBITMQ_PATH"*; 	grep -qE '^SYS_PREFIX=\$\{RABBITMQ_HOME\}$' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	sed -i 's/^SYS_PREFIX=.*$/SYS_PREFIX=/' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	grep -qE '^SYS_PREFIX=$' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	chown -R rabbitmq:rabbitmq "$RABBITMQ_HOME"; 		apk del --no-network .build-deps; 		[ ! -e "$RABBITMQ_DATA_DIR/.erlang.cookie" ]; 	su-exec rabbitmq rabbitmqctl help; 	su-exec rabbitmq rabbitmqctl list_ciphers; 	su-exec rabbitmq rabbitmq-plugins list; 	rm "$RABBITMQ_DATA_DIR/.erlang.cookie" # buildkit
# Wed, 09 Dec 2026 21:41:32 GMT
RUN su-exec rabbitmq rabbitmq-plugins enable --offline rabbitmq_prometheus # buildkit
# Wed, 09 Dec 2026 21:41:32 GMT
RUN ln -sf /opt/rabbitmq/plugins /plugins # buildkit
# Wed, 09 Dec 2026 21:41:32 GMT
ENV HOME=/var/lib/rabbitmq
# Wed, 09 Dec 2026 21:41:32 GMT
VOLUME [/var/lib/rabbitmq]
# Wed, 09 Dec 2026 21:41:32 GMT
ENV LANG=C.UTF-8 LANGUAGE=C.UTF-8 LC_ALL=C.UTF-8
# Wed, 09 Dec 2026 21:41:32 GMT
ENV RUNNING_UNDER_SYSTEMD=true
# Wed, 09 Dec 2026 21:41:33 GMT
COPY --chown=rabbitmq:rabbitmq 10-defaults.conf 20-management_agent.disable_metrics_collector.conf /etc/rabbitmq/conf.d/ # buildkit
# Wed, 09 Dec 2026 21:41:33 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 21:41:33 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 09 Dec 2026 21:41:33 GMT
EXPOSE map[15691/tcp:{} 15692/tcp:{} 25672/tcp:{} 4369/tcp:{} 5671/tcp:{} 5672/tcp:{}]
# Wed, 09 Dec 2026 21:41:33 GMT
CMD ["rabbitmq-server"]
```

-	Layers:
	-	`sha256:678dd8ae712dc370f8fc08deb563042dd55cacf36703086c9c76cd928e23b4f2`  
		Last Modified: Fri, 04 Dec 2026 02:02:55 GMT  
		Size: 3.7 MB (3729409 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cc10a8fe611b95dbdc9375625ea6bbb362dbf3fcdffc532835ba52169d970659`  
		Last Modified: Wed, 09 Dec 2026 21:42:07 GMT  
		Size: 39.1 MB (39121834 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5612c927b4868d4e81897c1c159f33bb05333f5ff4d5dcd2ffe82c347749658f`  
		Last Modified: Wed, 09 Dec 2026 21:42:06 GMT  
		Size: 8.4 MB (8379028 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a88783ce2c6be009d326278e65b3d2ec5000887cd52a7c5bc4362320db7dc0d`  
		Last Modified: Wed, 09 Dec 2026 21:42:06 GMT  
		Size: 1.5 MB (1531482 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bfd81435578a1186183eacfce61348496b26266d860fbca803408a951a7fff5f`  
		Last Modified: Wed, 09 Dec 2026 21:42:07 GMT  
		Size: 27.0 MB (27009164 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e3acbc21a14018f30cc95aad5daaf06f7c0e9d57fa19c1ff665873eb7dd0de23`  
		Last Modified: Wed, 09 Dec 2026 21:42:07 GMT  
		Size: 193.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:08d167e417aab2797ae8d7efbec07fb98de53800d8c8c2f85ec78ad3238e0813`  
		Last Modified: Wed, 09 Dec 2026 21:41:49 GMT  
		Size: 109.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8c0c4ce03cbb403a1af345c5bcbe23076acbf6d608b4fb26a2d106a81385bb83`  
		Last Modified: Wed, 09 Dec 2026 21:42:08 GMT  
		Size: 615.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:96477530e7109c9eb3ba51e1906cf6a7c428e31d93757b9991ae75a63bbfa554`  
		Last Modified: Wed, 09 Dec 2026 21:42:08 GMT  
		Size: 829.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rabbitmq:4-alpine` - unknown; unknown

```console
$ docker pull rabbitmq@sha256:1fb16e8cf64c6c5c64db108cc3598052ba9542e0da5084a964978daef9bba32d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.8 MB (6783558 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2ae06c82c4a4792bfeb9e96b587ed60034a07c4977a7a2923376a09648c88fb6`

```dockerfile
```

-	Layers:
	-	`sha256:6c5d7391bd353ea213f4b8dac3bbbb046ccd613bc9ef51055e39b59bee9b7af7`  
		Last Modified: Wed, 09 Dec 2026 21:42:06 GMT  
		Size: 671.5 KB (671520 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6ce76039d58c50cd2692bf8ebaba4d462d5ae3ab5dd8871d185818fd124d7ac3`  
		Last Modified: Wed, 09 Dec 2026 21:42:06 GMT  
		Size: 3.1 MB (3102700 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:31b31fff533fb0efdb62fd9a8b422e82e5ad30980ce0e28991a08c27756017af`  
		Last Modified: Wed, 09 Dec 2026 21:42:06 GMT  
		Size: 2.9 MB (2949050 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:49f5e87c6c10fee77eb8be8259ec4fae4acc543078d33e131af213945efafd17`  
		Last Modified: Wed, 09 Dec 2026 21:42:06 GMT  
		Size: 60.3 KB (60288 bytes)  
		MIME: application/vnd.in-toto+json
