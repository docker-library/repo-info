## `rabbitmq:4-management-alpine`

```console
$ docker pull rabbitmq@sha256:83234e1db7e689cc6cdc0bc1f2d05ca73262f172d5755964d02231332a996794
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

### `rabbitmq:4-management-alpine` - linux; amd64

```console
$ docker pull rabbitmq@sha256:7e11e046e03cf24e5af9bdda9632bcc3858bf88d42b0b2e966d92e5aa3ef574a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **95.0 MB (94987759 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e12db702726f21c3f90cebd1b293551d772580df03b70a71e06210830f1a5066`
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
# Mon, 28 Dec 2026 20:08:44 GMT
RUN set -eux; 	rabbitmq-plugins enable --offline rabbitmq_management; 	rm -f /etc/rabbitmq/conf.d/20-management_agent.disable_metrics_collector.conf # buildkit
# Mon, 28 Dec 2026 20:08:44 GMT
RUN set -eux; 	arch="$(apk --print-arch)"; 		case "$arch" in 		'x86_64') url='https://github.com/rabbitmq/rabbitmqadmin-ng/releases/download/v2.35.0/rabbitmqadmin-2.35.0-x86_64-unknown-linux-musl'; digest='8e87764f19e80339abd16f5617bcd9712ad7560b75e123d5e8b8d7922c11ab6e' ;; 		'aarch64') url='https://github.com/rabbitmq/rabbitmqadmin-ng/releases/download/v2.35.0/rabbitmqadmin-2.35.0-aarch64-unknown-linux-musl'; digest='bde1b0b5e45b5bd9758b2597b3a1c1031b492d0ca0654000222725f400291cbd' ;; 		*) echo "[INFO] rabbitmqadmin is not available on $arch (yet?)"; exit 0 ;; 	esac; 		wget -O /usr/local/bin/rabbitmqadmin "$url"; 	echo "$digest */usr/local/bin/rabbitmqadmin" | sha256sum -c -; 		chmod +x /usr/local/bin/rabbitmqadmin; 	rabbitmqadmin --help # buildkit
# Mon, 28 Dec 2026 20:08:44 GMT
EXPOSE map[15671/tcp:{} 15672/tcp:{}]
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
	-	`sha256:ddbc48dde39b84afb433b3149e385c0a1a912ecd2cdf312d5e3f0c5aebea1e6e`  
		Last Modified: Mon, 28 Dec 2026 20:08:52 GMT  
		Size: 272.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:df3e7aa47d95bf25c655729ad9e3d361cdb56fd5e69038140698d63f8df02d83`  
		Last Modified: Mon, 28 Dec 2026 20:08:52 GMT  
		Size: 4.4 MB (4424215 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rabbitmq:4-management-alpine` - unknown; unknown

```console
$ docker pull rabbitmq@sha256:a950bd5c3980eb2a9fcb6e0d7d2113503f18ac20678750d1b23ede1d626ae190
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **708.3 KB (708321 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7b3d8b929cb3639592ec1b02a9c328c57d55ddacab541bad27fd6cf3210936b9`

```dockerfile
```

-	Layers:
	-	`sha256:32b850021772f83a6ec5611c5053d5ea63ab9232218521fbd84857a45b609f18`  
		Last Modified: Mon, 28 Dec 2026 20:08:52 GMT  
		Size: 693.1 KB (693082 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a78ebe6ae35ec68c9d36bf9e3e325b9daf3538ce1bf584c651150609185eed76`  
		Last Modified: Mon, 28 Dec 2026 20:08:51 GMT  
		Size: 15.2 KB (15239 bytes)  
		MIME: application/vnd.in-toto+json

### `rabbitmq:4-management-alpine` - linux; arm variant v6

```console
$ docker pull rabbitmq@sha256:8cd7b684ed4f20082ce050f28e35ec00ea083d29236c9f5601dfd083f4b8599e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **78.6 MB (78568383 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1c3dd625c798799822741ee58f52b613a670cc7d6288bbf4c636bda0cbc6fc0c`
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
# Mon, 28 Dec 2026 20:08:14 GMT
RUN set -eux; 	rabbitmq-plugins enable --offline rabbitmq_management; 	rm -f /etc/rabbitmq/conf.d/20-management_agent.disable_metrics_collector.conf # buildkit
# Mon, 28 Dec 2026 20:08:15 GMT
RUN set -eux; 	arch="$(apk --print-arch)"; 		case "$arch" in 		'x86_64') url='https://github.com/rabbitmq/rabbitmqadmin-ng/releases/download/v2.35.0/rabbitmqadmin-2.35.0-x86_64-unknown-linux-musl'; digest='8e87764f19e80339abd16f5617bcd9712ad7560b75e123d5e8b8d7922c11ab6e' ;; 		'aarch64') url='https://github.com/rabbitmq/rabbitmqadmin-ng/releases/download/v2.35.0/rabbitmqadmin-2.35.0-aarch64-unknown-linux-musl'; digest='bde1b0b5e45b5bd9758b2597b3a1c1031b492d0ca0654000222725f400291cbd' ;; 		*) echo "[INFO] rabbitmqadmin is not available on $arch (yet?)"; exit 0 ;; 	esac; 		wget -O /usr/local/bin/rabbitmqadmin "$url"; 	echo "$digest */usr/local/bin/rabbitmqadmin" | sha256sum -c -; 		chmod +x /usr/local/bin/rabbitmqadmin; 	rabbitmqadmin --help # buildkit
# Mon, 28 Dec 2026 20:08:15 GMT
EXPOSE map[15671/tcp:{} 15672/tcp:{}]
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
	-	`sha256:4e1bbbf089371f4be35778ba851814e13bf623077e55a79002ed3d430c8a6996`  
		Last Modified: Mon, 28 Dec 2026 20:08:19 GMT  
		Size: 274.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rabbitmq:4-management-alpine` - unknown; unknown

```console
$ docker pull rabbitmq@sha256:2c423b298dde208a83ee80911eab43a4f79cca33014f2d7f84d96c19a30e8f53
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.1 KB (15111 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4ddf5e53a43e7399279b96e61ef2b1fca8613d9e405be5c018d6107b8dce6c35`

```dockerfile
```

-	Layers:
	-	`sha256:c24356fa0e1081b05957630f6f5aa7343f112cd8748182577bd3777ddbb697d7`  
		Last Modified: Mon, 28 Dec 2026 20:08:18 GMT  
		Size: 15.1 KB (15111 bytes)  
		MIME: application/vnd.in-toto+json

### `rabbitmq:4-management-alpine` - linux; arm variant v7

```console
$ docker pull rabbitmq@sha256:e9cbff8f0ffe4e82f87ae258df4bdf0bee21db6355c2e0dab4575e54369effd4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **77.6 MB (77610082 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:17e44a043f576338069409d339a66301b5454761c633e6f6069f70fe5b5d6a5b`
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
# Mon, 28 Dec 2026 20:08:44 GMT
RUN set -eux; 	rabbitmq-plugins enable --offline rabbitmq_management; 	rm -f /etc/rabbitmq/conf.d/20-management_agent.disable_metrics_collector.conf # buildkit
# Mon, 28 Dec 2026 20:08:44 GMT
RUN set -eux; 	arch="$(apk --print-arch)"; 		case "$arch" in 		'x86_64') url='https://github.com/rabbitmq/rabbitmqadmin-ng/releases/download/v2.35.0/rabbitmqadmin-2.35.0-x86_64-unknown-linux-musl'; digest='8e87764f19e80339abd16f5617bcd9712ad7560b75e123d5e8b8d7922c11ab6e' ;; 		'aarch64') url='https://github.com/rabbitmq/rabbitmqadmin-ng/releases/download/v2.35.0/rabbitmqadmin-2.35.0-aarch64-unknown-linux-musl'; digest='bde1b0b5e45b5bd9758b2597b3a1c1031b492d0ca0654000222725f400291cbd' ;; 		*) echo "[INFO] rabbitmqadmin is not available on $arch (yet?)"; exit 0 ;; 	esac; 		wget -O /usr/local/bin/rabbitmqadmin "$url"; 	echo "$digest */usr/local/bin/rabbitmqadmin" | sha256sum -c -; 		chmod +x /usr/local/bin/rabbitmqadmin; 	rabbitmqadmin --help # buildkit
# Mon, 28 Dec 2026 20:08:44 GMT
EXPOSE map[15671/tcp:{} 15672/tcp:{}]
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
	-	`sha256:787d86eba087a79d91f0bb5740585f61894361d1c5192e42a2b5e87d6d616f57`  
		Last Modified: Mon, 28 Dec 2026 20:08:51 GMT  
		Size: 272.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rabbitmq:4-management-alpine` - unknown; unknown

```console
$ docker pull rabbitmq@sha256:33b373cc41f3035a590825b514c2887f2fe3ca30b38dafc4cb02f71f99645c0a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **705.6 KB (705604 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8c2c0a17464cdd72e8dedca01ff7a18ddf1543da4cb2980366b920a0ea8d6772`

```dockerfile
```

-	Layers:
	-	`sha256:31e60a9a237f20ce884257787424249d6b2ddeab7d7ab94cd781ed1aa71c099a`  
		Last Modified: Mon, 28 Dec 2026 20:08:51 GMT  
		Size: 690.3 KB (690278 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8d91a81ec46daed20b4dba89e4a1831be9973314313f7f765d5987718e532dc5`  
		Last Modified: Mon, 28 Dec 2026 20:08:51 GMT  
		Size: 15.3 KB (15326 bytes)  
		MIME: application/vnd.in-toto+json

### `rabbitmq:4-management-alpine` - linux; arm64 variant v8

```console
$ docker pull rabbitmq@sha256:5d170f4dccbd8c0a607d331d8b5c5dd052a07410c06262ff669d2c9363953e13
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **94.1 MB (94116987 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d5943f1ac3894f1e717690f855bd50022b3a1cd89d7272f22f72fc0b2b70938e`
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
# Mon, 28 Dec 2026 20:08:56 GMT
RUN set -eux; 	rabbitmq-plugins enable --offline rabbitmq_management; 	rm -f /etc/rabbitmq/conf.d/20-management_agent.disable_metrics_collector.conf # buildkit
# Mon, 28 Dec 2026 20:08:56 GMT
RUN set -eux; 	arch="$(apk --print-arch)"; 		case "$arch" in 		'x86_64') url='https://github.com/rabbitmq/rabbitmqadmin-ng/releases/download/v2.35.0/rabbitmqadmin-2.35.0-x86_64-unknown-linux-musl'; digest='8e87764f19e80339abd16f5617bcd9712ad7560b75e123d5e8b8d7922c11ab6e' ;; 		'aarch64') url='https://github.com/rabbitmq/rabbitmqadmin-ng/releases/download/v2.35.0/rabbitmqadmin-2.35.0-aarch64-unknown-linux-musl'; digest='bde1b0b5e45b5bd9758b2597b3a1c1031b492d0ca0654000222725f400291cbd' ;; 		*) echo "[INFO] rabbitmqadmin is not available on $arch (yet?)"; exit 0 ;; 	esac; 		wget -O /usr/local/bin/rabbitmqadmin "$url"; 	echo "$digest */usr/local/bin/rabbitmqadmin" | sha256sum -c -; 		chmod +x /usr/local/bin/rabbitmqadmin; 	rabbitmqadmin --help # buildkit
# Mon, 28 Dec 2026 20:08:56 GMT
EXPOSE map[15671/tcp:{} 15672/tcp:{}]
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
	-	`sha256:923e4f03c5540f2dc550f8ffecb702bac2dc24f0101d0c9e7b77de3cd6c0d8c4`  
		Last Modified: Mon, 28 Dec 2026 20:09:03 GMT  
		Size: 272.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:370fe97381a8aae2b3061ec45046756a0dd4627bfa0a34796c06aa13cc97346a`  
		Last Modified: Mon, 28 Dec 2026 20:09:03 GMT  
		Size: 4.1 MB (4140588 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rabbitmq:4-management-alpine` - unknown; unknown

```console
$ docker pull rabbitmq@sha256:fec05b16db9c4c8fee68384e80428e06b7bfca023815af3c0ef67b9410456020
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **708.6 KB (708619 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1b5424311a1948e5ed295e7bdb7e845cb5abdcde346ab13a46f376a93a4c5d42`

```dockerfile
```

-	Layers:
	-	`sha256:0f2b0bda4d73ba76e83571b0fc6f67749acf058139de5be9f89a0f99eec1cd5e`  
		Last Modified: Mon, 28 Dec 2026 20:09:03 GMT  
		Size: 693.3 KB (693258 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8fd159389333f6e4238cdfca7b89ff3de225e25f90116016c7759a8f77aab972`  
		Last Modified: Mon, 28 Dec 2026 20:09:03 GMT  
		Size: 15.4 KB (15361 bytes)  
		MIME: application/vnd.in-toto+json

### `rabbitmq:4-management-alpine` - linux; 386

```console
$ docker pull rabbitmq@sha256:be57fadbe9e78b25905de3a0cc02d67fc3183498dd3a73cecb516f5504d5c473
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **80.1 MB (80122427 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:006e2c80b0e56dc8e48e035ccb6091fde126608645a08cc7a86c0c785a75ea33`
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
# Mon, 28 Dec 2026 20:08:18 GMT
RUN set -eux; 	rabbitmq-plugins enable --offline rabbitmq_management; 	rm -f /etc/rabbitmq/conf.d/20-management_agent.disable_metrics_collector.conf # buildkit
# Mon, 28 Dec 2026 20:08:18 GMT
RUN set -eux; 	arch="$(apk --print-arch)"; 		case "$arch" in 		'x86_64') url='https://github.com/rabbitmq/rabbitmqadmin-ng/releases/download/v2.35.0/rabbitmqadmin-2.35.0-x86_64-unknown-linux-musl'; digest='8e87764f19e80339abd16f5617bcd9712ad7560b75e123d5e8b8d7922c11ab6e' ;; 		'aarch64') url='https://github.com/rabbitmq/rabbitmqadmin-ng/releases/download/v2.35.0/rabbitmqadmin-2.35.0-aarch64-unknown-linux-musl'; digest='bde1b0b5e45b5bd9758b2597b3a1c1031b492d0ca0654000222725f400291cbd' ;; 		*) echo "[INFO] rabbitmqadmin is not available on $arch (yet?)"; exit 0 ;; 	esac; 		wget -O /usr/local/bin/rabbitmqadmin "$url"; 	echo "$digest */usr/local/bin/rabbitmqadmin" | sha256sum -c -; 		chmod +x /usr/local/bin/rabbitmqadmin; 	rabbitmqadmin --help # buildkit
# Mon, 28 Dec 2026 20:08:18 GMT
EXPOSE map[15671/tcp:{} 15672/tcp:{}]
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
	-	`sha256:bcf8d7a94c2700b1700f5d26f44ffa1438469feccfd1348c461972c4d4e6effe`  
		Last Modified: Mon, 28 Dec 2026 20:08:25 GMT  
		Size: 275.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rabbitmq:4-management-alpine` - unknown; unknown

```console
$ docker pull rabbitmq@sha256:829fc6ea3a64256f7c385cde715d1a08de54ce202e3f4d52afcaebe5aa943c8d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **702.0 KB (702038 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:57efb496a94e39b1553b364898bfeb7adde9f7b7ab54bee2368df0a78a181317`

```dockerfile
```

-	Layers:
	-	`sha256:ffdb0567bd02659d42ea9637385fc9b175bace4c30f19eccb710ba3852162fd4`  
		Last Modified: Mon, 28 Dec 2026 20:08:25 GMT  
		Size: 686.8 KB (686838 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7e7ec5e6e09b9504955d8e04e5c533288a295d89dc5f675b9f4d265494f7188f`  
		Last Modified: Mon, 28 Dec 2026 20:08:24 GMT  
		Size: 15.2 KB (15200 bytes)  
		MIME: application/vnd.in-toto+json

### `rabbitmq:4-management-alpine` - linux; ppc64le

```console
$ docker pull rabbitmq@sha256:f69cbb70a839848b213d95e3f097950d718613a449d892c3b34e5141b38a7b78
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **81.7 MB (81700317 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ddbc0e48ebfc8474d5e0d5ded987d8114f35f7cff1e63ac22f9f1dcd59007c63`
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
# Mon, 28 Dec 2026 20:07:13 GMT
RUN set -eux; 	rabbitmq-plugins enable --offline rabbitmq_management; 	rm -f /etc/rabbitmq/conf.d/20-management_agent.disable_metrics_collector.conf # buildkit
# Mon, 28 Dec 2026 20:07:13 GMT
RUN set -eux; 	arch="$(apk --print-arch)"; 		case "$arch" in 		'x86_64') url='https://github.com/rabbitmq/rabbitmqadmin-ng/releases/download/v2.35.0/rabbitmqadmin-2.35.0-x86_64-unknown-linux-musl'; digest='8e87764f19e80339abd16f5617bcd9712ad7560b75e123d5e8b8d7922c11ab6e' ;; 		'aarch64') url='https://github.com/rabbitmq/rabbitmqadmin-ng/releases/download/v2.35.0/rabbitmqadmin-2.35.0-aarch64-unknown-linux-musl'; digest='bde1b0b5e45b5bd9758b2597b3a1c1031b492d0ca0654000222725f400291cbd' ;; 		*) echo "[INFO] rabbitmqadmin is not available on $arch (yet?)"; exit 0 ;; 	esac; 		wget -O /usr/local/bin/rabbitmqadmin "$url"; 	echo "$digest */usr/local/bin/rabbitmqadmin" | sha256sum -c -; 		chmod +x /usr/local/bin/rabbitmqadmin; 	rabbitmqadmin --help # buildkit
# Mon, 28 Dec 2026 20:07:13 GMT
EXPOSE map[15671/tcp:{} 15672/tcp:{}]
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
	-	`sha256:6f227e7113b7ef888cf390839bf7d0945a900c00f5a520bf6a4f6a00d3af9c64`  
		Last Modified: Mon, 28 Dec 2026 20:07:25 GMT  
		Size: 274.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rabbitmq:4-management-alpine` - unknown; unknown

```console
$ docker pull rabbitmq@sha256:9de9233ce31f95a2915e141b1af02e794ca8d8c500acacf113a9a98845020c60
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **702.4 KB (702396 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4ffc04ea8c0490d220a4184667070756aabb10acd5becd0da44b124f9a6cf1f6`

```dockerfile
```

-	Layers:
	-	`sha256:7bfe2a1666b5030599da41e164c12bd3ddc21c11194c1988ebe84a26e3293e88`  
		Last Modified: Mon, 28 Dec 2026 20:07:25 GMT  
		Size: 687.1 KB (687113 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9d6bcd4b83481685ecf6c0ed983d581019c53fbf799505b403c85a88847df6ac`  
		Last Modified: Mon, 28 Dec 2026 20:07:25 GMT  
		Size: 15.3 KB (15283 bytes)  
		MIME: application/vnd.in-toto+json

### `rabbitmq:4-management-alpine` - linux; riscv64

```console
$ docker pull rabbitmq@sha256:7143877ac841b421f694c7b069fe1fb387eefb263e026a665c08f4ff0be3d9f8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **86.1 MB (86089429 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1f7f9ebcae03643b42c5fb87c44602274a8fc165e0198d3885057c3d79992978`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["rabbitmq-server"]`

```dockerfile
# Wed, 16 Dec 2026 01:38:20 GMT
ADD alpine-minirootfs-3.25.1-riscv64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:38:20 GMT
CMD ["/bin/sh"]
# Tue, 29 Dec 2026 04:46:36 GMT
ENV ERLANG_INSTALL_PATH_PREFIX=/opt/erlang
# Tue, 29 Dec 2026 04:46:36 GMT
ENV OPENSSL_INSTALL_PATH_PREFIX=/opt/openssl
# Tue, 29 Dec 2026 04:46:36 GMT
COPY /opt/erlang /opt/erlang # buildkit
# Tue, 29 Dec 2026 04:46:37 GMT
COPY /opt/openssl /opt/openssl # buildkit
# Tue, 29 Dec 2026 04:46:37 GMT
ENV PATH=/opt/erlang/bin:/opt/openssl/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 29 Dec 2026 04:46:37 GMT
ENV RABBITMQ_DATA_DIR=/var/lib/rabbitmq
# Tue, 29 Dec 2026 04:46:46 GMT
RUN set -eux; 	ln -vsf /etc/ssl/certs /etc/ssl/private "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl"; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive $ERLANG_INSTALL_PATH_PREFIX $OPENSSL_INSTALL_PATH_PREFIX 			| tr ',' '\n' 			| sort -u 			| grep -v '^$\|lib\(crypto\|ssl\)' 			| awk 'system("test -e /usr/local/lib/" $1) == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-cache --virtual .otp-run-deps $runDeps; 		sed -i.ORIG -e "/\.include.*fips/ s!.*!.include $OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/fipsmodule.cnf!" 		-e '/# fips =/s/.*/fips = fips_sect/' "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/openssl.cnf"; 	sed -i.ORIG -e '/^activate/s/^/#/' "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/fipsmodule.cnf"; 	[ "$(command -v openssl)" = "$OPENSSL_INSTALL_PATH_PREFIX/bin/openssl" ]; 	openssl version; 	openssl version -d; 		erl -noshell -eval 'ok = crypto:start(), ok = io:format("~p~n~n~p~n~n", [crypto:supports(), ssl:versions()]), init:stop().'; 		addgroup -g 101 -S rabbitmq; 	adduser -u 100 -S -h "$RABBITMQ_DATA_DIR" -G rabbitmq rabbitmq; 	mkdir -p "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	chown -fR rabbitmq:rabbitmq "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	chmod 1777 "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	ln -sf "$RABBITMQ_DATA_DIR/.erlang.cookie" /root/.erlang.cookie; 		apk add --no-cache 		'su-exec>=0.2' 		bash 		procps 		tzdata # buildkit
# Tue, 29 Dec 2026 04:46:46 GMT
ENV RABBITMQ_VERSION=4.4.2
# Tue, 29 Dec 2026 04:46:46 GMT
ENV RABBITMQ_PGP_KEY_ID=0x0A9AF2115F4687BD29803A206B73A36E6026DFCA
# Tue, 29 Dec 2026 04:46:46 GMT
ENV RABBITMQ_HOME=/opt/rabbitmq
# Tue, 29 Dec 2026 04:46:46 GMT
ENV PATH=/opt/rabbitmq/sbin:/opt/erlang/bin:/opt/openssl/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 29 Dec 2026 04:47:27 GMT
RUN set -eux; 	mkdir -p /usr/local/src; 		apk add --no-cache --virtual .build-deps 		gnupg 		xz 	; 		RABBITMQ_SOURCE_URL="https://github.com/rabbitmq/rabbitmq-server/releases/download/v$RABBITMQ_VERSION/rabbitmq-server-generic-unix-latest-toolchain-$RABBITMQ_VERSION.tar.xz"; 	RABBITMQ_PATH="/usr/local/src/rabbitmq-$RABBITMQ_VERSION"; 		wget --output-document "$RABBITMQ_PATH.tar.xz.asc" "$RABBITMQ_SOURCE_URL.asc"; 	wget --output-document "$RABBITMQ_PATH.tar.xz" "$RABBITMQ_SOURCE_URL"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$RABBITMQ_PGP_KEY_ID"; 	gpg --batch --verify "$RABBITMQ_PATH.tar.xz.asc" "$RABBITMQ_PATH.tar.xz"; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		mkdir -p "$RABBITMQ_HOME"; 	tar --extract --file "$RABBITMQ_PATH.tar.xz" --directory "$RABBITMQ_HOME" --strip-components 1; 	rm -rf "$RABBITMQ_PATH"*; 	grep -qE '^SYS_PREFIX=\$\{RABBITMQ_HOME\}$' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	sed -i 's/^SYS_PREFIX=.*$/SYS_PREFIX=/' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	grep -qE '^SYS_PREFIX=$' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	chown -R rabbitmq:rabbitmq "$RABBITMQ_HOME"; 		apk del --no-network .build-deps; 		[ ! -e "$RABBITMQ_DATA_DIR/.erlang.cookie" ]; 	su-exec rabbitmq rabbitmqctl help; 	su-exec rabbitmq rabbitmqctl list_ciphers; 	su-exec rabbitmq rabbitmq-plugins list; 	rm "$RABBITMQ_DATA_DIR/.erlang.cookie" # buildkit
# Tue, 29 Dec 2026 04:47:36 GMT
RUN su-exec rabbitmq rabbitmq-plugins enable --offline rabbitmq_prometheus # buildkit
# Tue, 29 Dec 2026 04:47:36 GMT
RUN ln -sf /opt/rabbitmq/plugins /plugins # buildkit
# Tue, 29 Dec 2026 04:47:36 GMT
ENV HOME=/var/lib/rabbitmq
# Tue, 29 Dec 2026 04:47:36 GMT
VOLUME [/var/lib/rabbitmq]
# Tue, 29 Dec 2026 04:47:36 GMT
ENV LANG=C.UTF-8 LANGUAGE=C.UTF-8 LC_ALL=C.UTF-8
# Tue, 29 Dec 2026 04:47:36 GMT
ENV RUNNING_UNDER_SYSTEMD=true
# Tue, 29 Dec 2026 04:47:36 GMT
COPY --chown=rabbitmq:rabbitmq 10-defaults.conf 20-management_agent.disable_metrics_collector.conf /etc/rabbitmq/conf.d/ # buildkit
# Tue, 29 Dec 2026 04:47:36 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 29 Dec 2026 04:47:36 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 29 Dec 2026 04:47:36 GMT
EXPOSE map[15691/tcp:{} 15692/tcp:{} 25672/tcp:{} 4369/tcp:{} 5671/tcp:{} 5672/tcp:{}]
# Tue, 29 Dec 2026 04:47:36 GMT
CMD ["rabbitmq-server"]
# Tue, 29 Dec 2026 06:52:48 GMT
RUN set -eux; 	rabbitmq-plugins enable --offline rabbitmq_management; 	rm -f /etc/rabbitmq/conf.d/20-management_agent.disable_metrics_collector.conf # buildkit
# Tue, 29 Dec 2026 06:52:48 GMT
RUN set -eux; 	arch="$(apk --print-arch)"; 		case "$arch" in 		'x86_64') url='https://github.com/rabbitmq/rabbitmqadmin-ng/releases/download/v2.35.0/rabbitmqadmin-2.35.0-x86_64-unknown-linux-musl'; digest='8e87764f19e80339abd16f5617bcd9712ad7560b75e123d5e8b8d7922c11ab6e' ;; 		'aarch64') url='https://github.com/rabbitmq/rabbitmqadmin-ng/releases/download/v2.35.0/rabbitmqadmin-2.35.0-aarch64-unknown-linux-musl'; digest='bde1b0b5e45b5bd9758b2597b3a1c1031b492d0ca0654000222725f400291cbd' ;; 		*) echo "[INFO] rabbitmqadmin is not available on $arch (yet?)"; exit 0 ;; 	esac; 		wget -O /usr/local/bin/rabbitmqadmin "$url"; 	echo "$digest */usr/local/bin/rabbitmqadmin" | sha256sum -c -; 		chmod +x /usr/local/bin/rabbitmqadmin; 	rabbitmqadmin --help # buildkit
# Tue, 29 Dec 2026 06:52:48 GMT
EXPOSE map[15671/tcp:{} 15672/tcp:{}]
```

-	Layers:
	-	`sha256:b3ef933f454808f8384f7f8545aaaa8c27a19fbf1669cb69fcc6d314c5eb0d64`  
		Last Modified: Wed, 16 Dec 2026 01:38:50 GMT  
		Size: 3.6 MB (3599252 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d4639acf462c43470a4d4ef59b38e733cf38de65d8ea10ded284f1b341fd3b3c`  
		Last Modified: Tue, 29 Dec 2026 05:09:17 GMT  
		Size: 43.0 MB (43048673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b2985ef83bb3a5a5bff63be7ca12b5aa3a6fe55044ebbc591b95f0c4043e2289`  
		Last Modified: Tue, 29 Dec 2026 05:09:09 GMT  
		Size: 10.8 MB (10843974 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0ad53d66efeadf3ab4cdfacafa21e3f8ae0ec899f887399e43808019004856be`  
		Last Modified: Tue, 29 Dec 2026 05:09:05 GMT  
		Size: 1.5 MB (1464310 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d797f6fe6e09f1e104d98bd7088f62865ce7b754d59c7643010366d1e990eb06`  
		Last Modified: Tue, 29 Dec 2026 05:09:15 GMT  
		Size: 27.1 MB (27131157 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:08dc54cd02f783301705372e997696b7366241a56b861ccba3a3a40718929dca`  
		Last Modified: Tue, 29 Dec 2026 05:09:08 GMT  
		Size: 192.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a839c45aa7512fcd4ff14aa9472bc8f5e5a64d887b2669da5c0b5c65d2937d36`  
		Last Modified: Tue, 29 Dec 2026 05:09:10 GMT  
		Size: 109.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f218a6d6892ef838a1eda1297645a8df30293fef82eba6aa864fc181abe9919a`  
		Last Modified: Tue, 29 Dec 2026 05:09:11 GMT  
		Size: 625.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7491647a060cd66ba237001643517cde2e80d3fab61315926e977aedc0fa53f7`  
		Last Modified: Tue, 29 Dec 2026 05:09:12 GMT  
		Size: 830.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e6dd610ed6fc96c1d7f9a4a9cd00d8032045628caf28bfcb570cca1f7e8dfc4`  
		Last Modified: Tue, 29 Dec 2026 06:54:02 GMT  
		Size: 275.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rabbitmq:4-management-alpine` - unknown; unknown

```console
$ docker pull rabbitmq@sha256:e39ca5b5e50d1f8a06b45bba3707eacf121e49b497833158f241a8190b8a1456
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **705.6 KB (705605 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7ee712598ee9cf61d688659ed41e2bee190aa7ee4256f946e6841badb71ca0bd`

```dockerfile
```

-	Layers:
	-	`sha256:7654b7931113a28455a5f8bf3221729bd8b98c982e2b1ffec225a434371caf68`  
		Last Modified: Tue, 29 Dec 2026 06:54:02 GMT  
		Size: 690.3 KB (690322 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6f229605860f6a00caccc7320ac19fc6360b989d56c36bb915db582e2c5d0686`  
		Last Modified: Tue, 29 Dec 2026 06:54:02 GMT  
		Size: 15.3 KB (15283 bytes)  
		MIME: application/vnd.in-toto+json

### `rabbitmq:4-management-alpine` - linux; s390x

```console
$ docker pull rabbitmq@sha256:3f9d0546d411cde2813091b1228378c2475da712460b5047098374a88715c3b7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **79.9 MB (79898968 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:27a9972dfc95a51d79cfde285d423b300b7770711dcdd8cf9554b95af70e2d33`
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
# Mon, 28 Dec 2026 20:07:21 GMT
RUN set -eux; 	rabbitmq-plugins enable --offline rabbitmq_management; 	rm -f /etc/rabbitmq/conf.d/20-management_agent.disable_metrics_collector.conf # buildkit
# Mon, 28 Dec 2026 20:07:21 GMT
RUN set -eux; 	arch="$(apk --print-arch)"; 		case "$arch" in 		'x86_64') url='https://github.com/rabbitmq/rabbitmqadmin-ng/releases/download/v2.35.0/rabbitmqadmin-2.35.0-x86_64-unknown-linux-musl'; digest='8e87764f19e80339abd16f5617bcd9712ad7560b75e123d5e8b8d7922c11ab6e' ;; 		'aarch64') url='https://github.com/rabbitmq/rabbitmqadmin-ng/releases/download/v2.35.0/rabbitmqadmin-2.35.0-aarch64-unknown-linux-musl'; digest='bde1b0b5e45b5bd9758b2597b3a1c1031b492d0ca0654000222725f400291cbd' ;; 		*) echo "[INFO] rabbitmqadmin is not available on $arch (yet?)"; exit 0 ;; 	esac; 		wget -O /usr/local/bin/rabbitmqadmin "$url"; 	echo "$digest */usr/local/bin/rabbitmqadmin" | sha256sum -c -; 		chmod +x /usr/local/bin/rabbitmqadmin; 	rabbitmqadmin --help # buildkit
# Mon, 28 Dec 2026 20:07:21 GMT
EXPOSE map[15671/tcp:{} 15672/tcp:{}]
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
	-	`sha256:5346e4033ee7267c107582fe9de43d523f2be0c9d546cf11af3b26fcc85cde5e`  
		Last Modified: Mon, 28 Dec 2026 20:07:31 GMT  
		Size: 274.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rabbitmq:4-management-alpine` - unknown; unknown

```console
$ docker pull rabbitmq@sha256:4404633d5e3f258f7de82ac5b3ec00e86225c7e7ee2314a53bd1d52ff62be131
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **702.2 KB (702247 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c28855d5b12c28f1d2d67b17839ab83cba1eff47d600b6d9d5417e8df3c4e64c`

```dockerfile
```

-	Layers:
	-	`sha256:588473bf283f0595b5473c88cf7fe62782a6c8c873b85c0c3ae6f2e0be293498`  
		Last Modified: Mon, 28 Dec 2026 20:07:31 GMT  
		Size: 687.0 KB (687013 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a180414fa54adb10c2994327cac008173b02c39208fae4bf9e5166a199bdf0e0`  
		Last Modified: Mon, 28 Dec 2026 20:07:31 GMT  
		Size: 15.2 KB (15234 bytes)  
		MIME: application/vnd.in-toto+json
