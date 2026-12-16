## `rabbitmq:4-management-alpine`

```console
$ docker pull rabbitmq@sha256:53c360f1f7622315f4c38615bc3b6f52a4cbfe331f248049083e5a80a73be38a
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
$ docker pull rabbitmq@sha256:a76915b5d58877c562ebac0e5527818dc19b9339ed0c69059211c214e6def85e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **95.0 MB (94988591 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a6a813190316d3b4663de1e30e8bac1b331b93f1a97219dc0e62aa9c63052113`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["rabbitmq-server"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:48 GMT
ADD alpine-minirootfs-3.25.1-x86_64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:48 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:56:22 GMT
ENV ERLANG_INSTALL_PATH_PREFIX=/opt/erlang
# Wed, 16 Dec 2026 02:56:22 GMT
ENV OPENSSL_INSTALL_PATH_PREFIX=/opt/openssl
# Wed, 16 Dec 2026 02:56:22 GMT
COPY /opt/erlang /opt/erlang # buildkit
# Wed, 16 Dec 2026 02:56:22 GMT
COPY /opt/openssl /opt/openssl # buildkit
# Wed, 16 Dec 2026 02:56:22 GMT
ENV PATH=/opt/erlang/bin:/opt/openssl/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 02:56:22 GMT
ENV RABBITMQ_DATA_DIR=/var/lib/rabbitmq
# Wed, 16 Dec 2026 02:56:23 GMT
RUN set -eux; 	ln -vsf /etc/ssl/certs /etc/ssl/private "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl"; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive $ERLANG_INSTALL_PATH_PREFIX $OPENSSL_INSTALL_PATH_PREFIX 			| tr ',' '\n' 			| sort -u 			| grep -v '^$\|lib\(crypto\|ssl\)' 			| awk 'system("test -e /usr/local/lib/" $1) == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-cache --virtual .otp-run-deps $runDeps; 		sed -i.ORIG -e "/\.include.*fips/ s!.*!.include $OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/fipsmodule.cnf!" 		-e '/# fips =/s/.*/fips = fips_sect/' "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/openssl.cnf"; 	sed -i.ORIG -e '/^activate/s/^/#/' "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/fipsmodule.cnf"; 	[ "$(command -v openssl)" = "$OPENSSL_INSTALL_PATH_PREFIX/bin/openssl" ]; 	openssl version; 	openssl version -d; 		erl -noshell -eval 'ok = crypto:start(), ok = io:format("~p~n~n~p~n~n", [crypto:supports(), ssl:versions()]), init:stop().'; 		addgroup -g 101 -S rabbitmq; 	adduser -u 100 -S -h "$RABBITMQ_DATA_DIR" -G rabbitmq rabbitmq; 	mkdir -p "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	chown -fR rabbitmq:rabbitmq "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	chmod 1777 "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	ln -sf "$RABBITMQ_DATA_DIR/.erlang.cookie" /root/.erlang.cookie; 		apk add --no-cache 		'su-exec>=0.2' 		bash 		procps 		tzdata # buildkit
# Wed, 16 Dec 2026 02:56:23 GMT
ENV RABBITMQ_VERSION=4.4.2
# Wed, 16 Dec 2026 02:56:23 GMT
ENV RABBITMQ_PGP_KEY_ID=0x0A9AF2115F4687BD29803A206B73A36E6026DFCA
# Wed, 16 Dec 2026 02:56:23 GMT
ENV RABBITMQ_HOME=/opt/rabbitmq
# Wed, 16 Dec 2026 02:56:23 GMT
ENV PATH=/opt/rabbitmq/sbin:/opt/erlang/bin:/opt/openssl/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 02:56:30 GMT
RUN set -eux; 	mkdir -p /usr/local/src; 		apk add --no-cache --virtual .build-deps 		gnupg 		xz 	; 		RABBITMQ_SOURCE_URL="https://github.com/rabbitmq/rabbitmq-server/releases/download/v$RABBITMQ_VERSION/rabbitmq-server-generic-unix-latest-toolchain-$RABBITMQ_VERSION.tar.xz"; 	RABBITMQ_PATH="/usr/local/src/rabbitmq-$RABBITMQ_VERSION"; 		wget --output-document "$RABBITMQ_PATH.tar.xz.asc" "$RABBITMQ_SOURCE_URL.asc"; 	wget --output-document "$RABBITMQ_PATH.tar.xz" "$RABBITMQ_SOURCE_URL"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$RABBITMQ_PGP_KEY_ID"; 	gpg --batch --verify "$RABBITMQ_PATH.tar.xz.asc" "$RABBITMQ_PATH.tar.xz"; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		mkdir -p "$RABBITMQ_HOME"; 	tar --extract --file "$RABBITMQ_PATH.tar.xz" --directory "$RABBITMQ_HOME" --strip-components 1; 	rm -rf "$RABBITMQ_PATH"*; 	grep -qE '^SYS_PREFIX=\$\{RABBITMQ_HOME\}$' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	sed -i 's/^SYS_PREFIX=.*$/SYS_PREFIX=/' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	grep -qE '^SYS_PREFIX=$' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	chown -R rabbitmq:rabbitmq "$RABBITMQ_HOME"; 		apk del --no-network .build-deps; 		[ ! -e "$RABBITMQ_DATA_DIR/.erlang.cookie" ]; 	su-exec rabbitmq rabbitmqctl help; 	su-exec rabbitmq rabbitmqctl list_ciphers; 	su-exec rabbitmq rabbitmq-plugins list; 	rm "$RABBITMQ_DATA_DIR/.erlang.cookie" # buildkit
# Wed, 16 Dec 2026 02:56:30 GMT
RUN su-exec rabbitmq rabbitmq-plugins enable --offline rabbitmq_prometheus # buildkit
# Wed, 16 Dec 2026 02:56:30 GMT
RUN ln -sf /opt/rabbitmq/plugins /plugins # buildkit
# Wed, 16 Dec 2026 02:56:30 GMT
ENV HOME=/var/lib/rabbitmq
# Wed, 16 Dec 2026 02:56:30 GMT
VOLUME [/var/lib/rabbitmq]
# Wed, 16 Dec 2026 02:56:30 GMT
ENV LANG=C.UTF-8 LANGUAGE=C.UTF-8 LC_ALL=C.UTF-8
# Wed, 16 Dec 2026 02:56:30 GMT
ENV RUNNING_UNDER_SYSTEMD=true
# Wed, 16 Dec 2026 02:56:30 GMT
COPY --chown=rabbitmq:rabbitmq 10-defaults.conf 20-management_agent.disable_metrics_collector.conf /etc/rabbitmq/conf.d/ # buildkit
# Wed, 16 Dec 2026 02:56:31 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 02:56:31 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:56:31 GMT
EXPOSE map[15691/tcp:{} 15692/tcp:{} 25672/tcp:{} 4369/tcp:{} 5671/tcp:{} 5672/tcp:{}]
# Wed, 16 Dec 2026 02:56:31 GMT
CMD ["rabbitmq-server"]
# Wed, 16 Dec 2026 03:44:40 GMT
RUN set -eux; 	rabbitmq-plugins enable --offline rabbitmq_management; 	rm -f /etc/rabbitmq/conf.d/20-management_agent.disable_metrics_collector.conf # buildkit
# Wed, 16 Dec 2026 03:44:40 GMT
RUN set -eux; 	arch="$(apk --print-arch)"; 		case "$arch" in 		'x86_64') url='https://github.com/rabbitmq/rabbitmqadmin-ng/releases/download/v2.35.0/rabbitmqadmin-2.35.0-x86_64-unknown-linux-musl'; digest='8e87764f19e80339abd16f5617bcd9712ad7560b75e123d5e8b8d7922c11ab6e' ;; 		'aarch64') url='https://github.com/rabbitmq/rabbitmqadmin-ng/releases/download/v2.35.0/rabbitmqadmin-2.35.0-aarch64-unknown-linux-musl'; digest='bde1b0b5e45b5bd9758b2597b3a1c1031b492d0ca0654000222725f400291cbd' ;; 		*) echo "[INFO] rabbitmqadmin is not available on $arch (yet?)"; exit 0 ;; 	esac; 		wget -O /usr/local/bin/rabbitmqadmin "$url"; 	echo "$digest */usr/local/bin/rabbitmqadmin" | sha256sum -c -; 		chmod +x /usr/local/bin/rabbitmqadmin; 	rabbitmqadmin --help # buildkit
# Wed, 16 Dec 2026 03:44:40 GMT
EXPOSE map[15671/tcp:{} 15672/tcp:{}]
```

-	Layers:
	-	`sha256:da0a1c98e295b19bf90c5840431e659b00b7b814a34fb0f154b38040131cf2a1`  
		Last Modified: Wed, 16 Dec 2026 01:13:55 GMT  
		Size: 3.9 MB (3873817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7aee0e4beb513515f68424744f104126bdc045b6e0d68be952082968d78facd6`  
		Last Modified: Wed, 16 Dec 2026 02:57:46 GMT  
		Size: 47.8 MB (47835851 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:94b8a7face9c1c823e76d63eab44dcd6d712de27a03c975e57739cbff6a288cc`  
		Last Modified: Wed, 16 Dec 2026 02:57:44 GMT  
		Size: 9.2 MB (9240066 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ec2cda943666dba5ed7c9c9394c8522d754ab221579baa7c1299e0f02e763065`  
		Last Modified: Wed, 16 Dec 2026 02:57:44 GMT  
		Size: 2.5 MB (2481266 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:08f887092ce7d70fe4a3a2c615d30ccbeaf08fef509dd031e6826fb4dd6a4390`  
		Last Modified: Wed, 16 Dec 2026 02:57:45 GMT  
		Size: 27.1 MB (27131355 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a795ea66012b0956fd46489b4bfcfaff43fdbddb6c635017449679f732bded6e`  
		Last Modified: Wed, 16 Dec 2026 02:57:45 GMT  
		Size: 191.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:deaa645ea773d3363a9e87d7b592f0f41e8c2bde0c7944b6550323131a4bc98d`  
		Last Modified: Wed, 16 Dec 2026 02:57:46 GMT  
		Size: 109.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de9b1e6802b20cfdd4b52d93d99258aa761607cc37638b3f5581c36ba76562c4`  
		Last Modified: Wed, 16 Dec 2026 02:57:46 GMT  
		Size: 616.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bb47667436abb3a96990a7095a81faf0c6fbef37d291bb1510a69d2f9e8a93ea`  
		Last Modified: Wed, 16 Dec 2026 02:57:47 GMT  
		Size: 830.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cc1018806c8b781dc4cc99c95b7dcbfc8ae4b437c39b08aba4dc1b54a9e14196`  
		Last Modified: Wed, 16 Dec 2026 03:44:50 GMT  
		Size: 272.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1c6448d67246c1e71bfab6e9481fc3aec4e286453bdada8ac17b7f3374aa2b34`  
		Last Modified: Wed, 16 Dec 2026 03:44:50 GMT  
		Size: 4.4 MB (4424218 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rabbitmq:4-management-alpine` - unknown; unknown

```console
$ docker pull rabbitmq@sha256:a4b5d1afd02f78019c6369c88e643c6cbc43b028be41afc50346b8aca17d0d3e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **708.3 KB (708307 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cd8a480eec79038f06de82ab380f1d824f59b6326d2c4dce9fc364cf1713fb6d`

```dockerfile
```

-	Layers:
	-	`sha256:1586446b5439ad748d8e4e858cb78aaec54ff51ee6863305da1c69e5491dd457`  
		Last Modified: Wed, 16 Dec 2026 03:44:50 GMT  
		Size: 693.1 KB (693069 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d46ae42c4b19bd1b1a778a14b78310cdfa5658e8f9dd8ef1a76ff78d51a64fe8`  
		Last Modified: Wed, 16 Dec 2026 03:44:50 GMT  
		Size: 15.2 KB (15238 bytes)  
		MIME: application/vnd.in-toto+json

### `rabbitmq:4-management-alpine` - linux; arm variant v6

```console
$ docker pull rabbitmq@sha256:c480086fb354c5e1dc769b879ff22a4e67a1162352bedca694608dc307896c98
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **78.6 MB (78566654 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2734464e765629f6e9f95cf9392cb11f31831a5a98050eacf82835e24bd88bd5`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["rabbitmq-server"]`

```dockerfile
# Wed, 16 Dec 2026 01:15:08 GMT
ADD alpine-minirootfs-3.25.1-armhf.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:15:08 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:45:48 GMT
ENV ERLANG_INSTALL_PATH_PREFIX=/opt/erlang
# Wed, 16 Dec 2026 02:45:48 GMT
ENV OPENSSL_INSTALL_PATH_PREFIX=/opt/openssl
# Wed, 16 Dec 2026 02:45:48 GMT
COPY /opt/erlang /opt/erlang # buildkit
# Wed, 16 Dec 2026 02:45:48 GMT
COPY /opt/openssl /opt/openssl # buildkit
# Wed, 16 Dec 2026 02:45:48 GMT
ENV PATH=/opt/erlang/bin:/opt/openssl/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 02:45:48 GMT
ENV RABBITMQ_DATA_DIR=/var/lib/rabbitmq
# Wed, 16 Dec 2026 02:45:50 GMT
RUN set -eux; 	ln -vsf /etc/ssl/certs /etc/ssl/private "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl"; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive $ERLANG_INSTALL_PATH_PREFIX $OPENSSL_INSTALL_PATH_PREFIX 			| tr ',' '\n' 			| sort -u 			| grep -v '^$\|lib\(crypto\|ssl\)' 			| awk 'system("test -e /usr/local/lib/" $1) == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-cache --virtual .otp-run-deps $runDeps; 		sed -i.ORIG -e "/\.include.*fips/ s!.*!.include $OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/fipsmodule.cnf!" 		-e '/# fips =/s/.*/fips = fips_sect/' "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/openssl.cnf"; 	sed -i.ORIG -e '/^activate/s/^/#/' "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/fipsmodule.cnf"; 	[ "$(command -v openssl)" = "$OPENSSL_INSTALL_PATH_PREFIX/bin/openssl" ]; 	openssl version; 	openssl version -d; 		erl -noshell -eval 'ok = crypto:start(), ok = io:format("~p~n~n~p~n~n", [crypto:supports(), ssl:versions()]), init:stop().'; 		addgroup -g 101 -S rabbitmq; 	adduser -u 100 -S -h "$RABBITMQ_DATA_DIR" -G rabbitmq rabbitmq; 	mkdir -p "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	chown -fR rabbitmq:rabbitmq "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	chmod 1777 "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	ln -sf "$RABBITMQ_DATA_DIR/.erlang.cookie" /root/.erlang.cookie; 		apk add --no-cache 		'su-exec>=0.2' 		bash 		procps 		tzdata # buildkit
# Wed, 16 Dec 2026 02:45:50 GMT
ENV RABBITMQ_VERSION=4.4.2
# Wed, 16 Dec 2026 02:45:50 GMT
ENV RABBITMQ_PGP_KEY_ID=0x0A9AF2115F4687BD29803A206B73A36E6026DFCA
# Wed, 16 Dec 2026 02:45:50 GMT
ENV RABBITMQ_HOME=/opt/rabbitmq
# Wed, 16 Dec 2026 02:45:50 GMT
ENV PATH=/opt/rabbitmq/sbin:/opt/erlang/bin:/opt/openssl/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 02:46:01 GMT
RUN set -eux; 	mkdir -p /usr/local/src; 		apk add --no-cache --virtual .build-deps 		gnupg 		xz 	; 		RABBITMQ_SOURCE_URL="https://github.com/rabbitmq/rabbitmq-server/releases/download/v$RABBITMQ_VERSION/rabbitmq-server-generic-unix-latest-toolchain-$RABBITMQ_VERSION.tar.xz"; 	RABBITMQ_PATH="/usr/local/src/rabbitmq-$RABBITMQ_VERSION"; 		wget --output-document "$RABBITMQ_PATH.tar.xz.asc" "$RABBITMQ_SOURCE_URL.asc"; 	wget --output-document "$RABBITMQ_PATH.tar.xz" "$RABBITMQ_SOURCE_URL"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$RABBITMQ_PGP_KEY_ID"; 	gpg --batch --verify "$RABBITMQ_PATH.tar.xz.asc" "$RABBITMQ_PATH.tar.xz"; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		mkdir -p "$RABBITMQ_HOME"; 	tar --extract --file "$RABBITMQ_PATH.tar.xz" --directory "$RABBITMQ_HOME" --strip-components 1; 	rm -rf "$RABBITMQ_PATH"*; 	grep -qE '^SYS_PREFIX=\$\{RABBITMQ_HOME\}$' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	sed -i 's/^SYS_PREFIX=.*$/SYS_PREFIX=/' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	grep -qE '^SYS_PREFIX=$' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	chown -R rabbitmq:rabbitmq "$RABBITMQ_HOME"; 		apk del --no-network .build-deps; 		[ ! -e "$RABBITMQ_DATA_DIR/.erlang.cookie" ]; 	su-exec rabbitmq rabbitmqctl help; 	su-exec rabbitmq rabbitmqctl list_ciphers; 	su-exec rabbitmq rabbitmq-plugins list; 	rm "$RABBITMQ_DATA_DIR/.erlang.cookie" # buildkit
# Wed, 16 Dec 2026 02:46:03 GMT
RUN su-exec rabbitmq rabbitmq-plugins enable --offline rabbitmq_prometheus # buildkit
# Wed, 16 Dec 2026 02:46:03 GMT
RUN ln -sf /opt/rabbitmq/plugins /plugins # buildkit
# Wed, 16 Dec 2026 02:46:03 GMT
ENV HOME=/var/lib/rabbitmq
# Wed, 16 Dec 2026 02:46:03 GMT
VOLUME [/var/lib/rabbitmq]
# Wed, 16 Dec 2026 02:46:03 GMT
ENV LANG=C.UTF-8 LANGUAGE=C.UTF-8 LC_ALL=C.UTF-8
# Wed, 16 Dec 2026 02:46:03 GMT
ENV RUNNING_UNDER_SYSTEMD=true
# Wed, 16 Dec 2026 02:46:03 GMT
COPY --chown=rabbitmq:rabbitmq 10-defaults.conf 20-management_agent.disable_metrics_collector.conf /etc/rabbitmq/conf.d/ # buildkit
# Wed, 16 Dec 2026 02:46:03 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 02:46:03 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:46:03 GMT
EXPOSE map[15691/tcp:{} 15692/tcp:{} 25672/tcp:{} 4369/tcp:{} 5671/tcp:{} 5672/tcp:{}]
# Wed, 16 Dec 2026 02:46:03 GMT
CMD ["rabbitmq-server"]
# Wed, 16 Dec 2026 03:24:28 GMT
RUN set -eux; 	rabbitmq-plugins enable --offline rabbitmq_management; 	rm -f /etc/rabbitmq/conf.d/20-management_agent.disable_metrics_collector.conf # buildkit
# Wed, 16 Dec 2026 03:24:28 GMT
RUN set -eux; 	arch="$(apk --print-arch)"; 		case "$arch" in 		'x86_64') url='https://github.com/rabbitmq/rabbitmqadmin-ng/releases/download/v2.35.0/rabbitmqadmin-2.35.0-x86_64-unknown-linux-musl'; digest='8e87764f19e80339abd16f5617bcd9712ad7560b75e123d5e8b8d7922c11ab6e' ;; 		'aarch64') url='https://github.com/rabbitmq/rabbitmqadmin-ng/releases/download/v2.35.0/rabbitmqadmin-2.35.0-aarch64-unknown-linux-musl'; digest='bde1b0b5e45b5bd9758b2597b3a1c1031b492d0ca0654000222725f400291cbd' ;; 		*) echo "[INFO] rabbitmqadmin is not available on $arch (yet?)"; exit 0 ;; 	esac; 		wget -O /usr/local/bin/rabbitmqadmin "$url"; 	echo "$digest */usr/local/bin/rabbitmqadmin" | sha256sum -c -; 		chmod +x /usr/local/bin/rabbitmqadmin; 	rabbitmqadmin --help # buildkit
# Wed, 16 Dec 2026 03:24:28 GMT
EXPOSE map[15671/tcp:{} 15672/tcp:{}]
```

-	Layers:
	-	`sha256:c01322409eab2e036e8646c236c2b9a2f9ab5dd6882d3c5a42b5ba01899ce7f0`  
		Last Modified: Wed, 16 Dec 2026 01:15:12 GMT  
		Size: 3.6 MB (3579435 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dec51ad9844bb077b8c76a1b9f049bb198265a1885a453475d7f2190cadb6cb0`  
		Last Modified: Wed, 16 Dec 2026 02:46:11 GMT  
		Size: 38.5 MB (38519879 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8ddde979275370e5881ec076af1d498765b705c818352a1c25bd36f5f8b4880`  
		Last Modified: Wed, 16 Dec 2026 02:46:10 GMT  
		Size: 7.9 MB (7894793 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b37d397f6f97027c74ef1b3ba49f19042f9d4e990d11eb39f43905d56e2a3571`  
		Last Modified: Wed, 16 Dec 2026 02:46:10 GMT  
		Size: 1.4 MB (1439360 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1329f61a766e0b8a798147784efb71c9bb5e98656a0c7671debfdfc30a7a6533`  
		Last Modified: Wed, 16 Dec 2026 02:46:11 GMT  
		Size: 27.1 MB (27131136 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dec91cb5a0908c112969ce2f030e255e0c32cfcb6ea1d99e51546327f36d91c8`  
		Last Modified: Wed, 16 Dec 2026 02:46:11 GMT  
		Size: 192.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d16b91c987d4de858b668ec539cb1f2edd535c6b348bd3d9139bcb1f55e7aaee`  
		Last Modified: Wed, 16 Dec 2026 02:46:11 GMT  
		Size: 109.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8747c33b2f9bd6fe33c5b985c11d1125e8de8d380db4a2cd099a1f02b04b8d3b`  
		Last Modified: Wed, 16 Dec 2026 02:46:12 GMT  
		Size: 614.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f1c713c0b84405f67e4edbbb40bf2ad2aec8e656e91e811fe4a2b7b9fc14af96`  
		Last Modified: Wed, 16 Dec 2026 02:46:12 GMT  
		Size: 829.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3f14e60d743eaa45fceea5293f5ee7f73b9544387923bb617284ec27b658bf8b`  
		Last Modified: Wed, 16 Dec 2026 03:24:32 GMT  
		Size: 275.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rabbitmq:4-management-alpine` - unknown; unknown

```console
$ docker pull rabbitmq@sha256:d56171e7fccd986be111fe8d2d4f7a0acf6d09e497bf7155198c5b95d15097ef
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.1 KB (15111 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bc243f1e4d659c13005307c9b0e9090472ee2ff9c435de7c1bff61e4916d3c52`

```dockerfile
```

-	Layers:
	-	`sha256:7893c1b6b22e38c835f7e026f4c16a0c6be7f50be331450acb128f226ad1c2c5`  
		Last Modified: Wed, 16 Dec 2026 03:24:32 GMT  
		Size: 15.1 KB (15111 bytes)  
		MIME: application/vnd.in-toto+json

### `rabbitmq:4-management-alpine` - linux; arm variant v7

```console
$ docker pull rabbitmq@sha256:4ce27889a6279f44d14d1c772b6fb10e619e137ea342b985c23ef52afd0c1a7b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **77.6 MB (77609707 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:50e4535cd69f3531a6d6b1bff3872ae4e9f693a049679f2b87688b7385d810d6`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["rabbitmq-server"]`

```dockerfile
# Wed, 16 Dec 2026 01:25:59 GMT
ADD alpine-minirootfs-3.25.1-armv7.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:25:59 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:55:32 GMT
ENV ERLANG_INSTALL_PATH_PREFIX=/opt/erlang
# Wed, 16 Dec 2026 02:55:32 GMT
ENV OPENSSL_INSTALL_PATH_PREFIX=/opt/openssl
# Wed, 16 Dec 2026 02:55:32 GMT
COPY /opt/erlang /opt/erlang # buildkit
# Wed, 16 Dec 2026 02:55:32 GMT
COPY /opt/openssl /opt/openssl # buildkit
# Wed, 16 Dec 2026 02:55:32 GMT
ENV PATH=/opt/erlang/bin:/opt/openssl/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 02:55:32 GMT
ENV RABBITMQ_DATA_DIR=/var/lib/rabbitmq
# Wed, 16 Dec 2026 02:55:34 GMT
RUN set -eux; 	ln -vsf /etc/ssl/certs /etc/ssl/private "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl"; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive $ERLANG_INSTALL_PATH_PREFIX $OPENSSL_INSTALL_PATH_PREFIX 			| tr ',' '\n' 			| sort -u 			| grep -v '^$\|lib\(crypto\|ssl\)' 			| awk 'system("test -e /usr/local/lib/" $1) == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-cache --virtual .otp-run-deps $runDeps; 		sed -i.ORIG -e "/\.include.*fips/ s!.*!.include $OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/fipsmodule.cnf!" 		-e '/# fips =/s/.*/fips = fips_sect/' "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/openssl.cnf"; 	sed -i.ORIG -e '/^activate/s/^/#/' "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/fipsmodule.cnf"; 	[ "$(command -v openssl)" = "$OPENSSL_INSTALL_PATH_PREFIX/bin/openssl" ]; 	openssl version; 	openssl version -d; 		erl -noshell -eval 'ok = crypto:start(), ok = io:format("~p~n~n~p~n~n", [crypto:supports(), ssl:versions()]), init:stop().'; 		addgroup -g 101 -S rabbitmq; 	adduser -u 100 -S -h "$RABBITMQ_DATA_DIR" -G rabbitmq rabbitmq; 	mkdir -p "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	chown -fR rabbitmq:rabbitmq "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	chmod 1777 "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	ln -sf "$RABBITMQ_DATA_DIR/.erlang.cookie" /root/.erlang.cookie; 		apk add --no-cache 		'su-exec>=0.2' 		bash 		procps 		tzdata # buildkit
# Wed, 16 Dec 2026 02:55:34 GMT
ENV RABBITMQ_VERSION=4.4.2
# Wed, 16 Dec 2026 02:55:34 GMT
ENV RABBITMQ_PGP_KEY_ID=0x0A9AF2115F4687BD29803A206B73A36E6026DFCA
# Wed, 16 Dec 2026 02:55:34 GMT
ENV RABBITMQ_HOME=/opt/rabbitmq
# Wed, 16 Dec 2026 02:55:34 GMT
ENV PATH=/opt/rabbitmq/sbin:/opt/erlang/bin:/opt/openssl/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 02:55:41 GMT
RUN set -eux; 	mkdir -p /usr/local/src; 		apk add --no-cache --virtual .build-deps 		gnupg 		xz 	; 		RABBITMQ_SOURCE_URL="https://github.com/rabbitmq/rabbitmq-server/releases/download/v$RABBITMQ_VERSION/rabbitmq-server-generic-unix-latest-toolchain-$RABBITMQ_VERSION.tar.xz"; 	RABBITMQ_PATH="/usr/local/src/rabbitmq-$RABBITMQ_VERSION"; 		wget --output-document "$RABBITMQ_PATH.tar.xz.asc" "$RABBITMQ_SOURCE_URL.asc"; 	wget --output-document "$RABBITMQ_PATH.tar.xz" "$RABBITMQ_SOURCE_URL"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$RABBITMQ_PGP_KEY_ID"; 	gpg --batch --verify "$RABBITMQ_PATH.tar.xz.asc" "$RABBITMQ_PATH.tar.xz"; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		mkdir -p "$RABBITMQ_HOME"; 	tar --extract --file "$RABBITMQ_PATH.tar.xz" --directory "$RABBITMQ_HOME" --strip-components 1; 	rm -rf "$RABBITMQ_PATH"*; 	grep -qE '^SYS_PREFIX=\$\{RABBITMQ_HOME\}$' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	sed -i 's/^SYS_PREFIX=.*$/SYS_PREFIX=/' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	grep -qE '^SYS_PREFIX=$' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	chown -R rabbitmq:rabbitmq "$RABBITMQ_HOME"; 		apk del --no-network .build-deps; 		[ ! -e "$RABBITMQ_DATA_DIR/.erlang.cookie" ]; 	su-exec rabbitmq rabbitmqctl help; 	su-exec rabbitmq rabbitmqctl list_ciphers; 	su-exec rabbitmq rabbitmq-plugins list; 	rm "$RABBITMQ_DATA_DIR/.erlang.cookie" # buildkit
# Wed, 16 Dec 2026 02:55:42 GMT
RUN su-exec rabbitmq rabbitmq-plugins enable --offline rabbitmq_prometheus # buildkit
# Wed, 16 Dec 2026 02:55:42 GMT
RUN ln -sf /opt/rabbitmq/plugins /plugins # buildkit
# Wed, 16 Dec 2026 02:55:42 GMT
ENV HOME=/var/lib/rabbitmq
# Wed, 16 Dec 2026 02:55:42 GMT
VOLUME [/var/lib/rabbitmq]
# Wed, 16 Dec 2026 02:55:42 GMT
ENV LANG=C.UTF-8 LANGUAGE=C.UTF-8 LC_ALL=C.UTF-8
# Wed, 16 Dec 2026 02:55:42 GMT
ENV RUNNING_UNDER_SYSTEMD=true
# Wed, 16 Dec 2026 02:55:42 GMT
COPY --chown=rabbitmq:rabbitmq 10-defaults.conf 20-management_agent.disable_metrics_collector.conf /etc/rabbitmq/conf.d/ # buildkit
# Wed, 16 Dec 2026 02:55:42 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 02:55:42 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:55:42 GMT
EXPOSE map[15691/tcp:{} 15692/tcp:{} 25672/tcp:{} 4369/tcp:{} 5671/tcp:{} 5672/tcp:{}]
# Wed, 16 Dec 2026 02:55:42 GMT
CMD ["rabbitmq-server"]
# Wed, 16 Dec 2026 03:34:38 GMT
RUN set -eux; 	rabbitmq-plugins enable --offline rabbitmq_management; 	rm -f /etc/rabbitmq/conf.d/20-management_agent.disable_metrics_collector.conf # buildkit
# Wed, 16 Dec 2026 03:34:38 GMT
RUN set -eux; 	arch="$(apk --print-arch)"; 		case "$arch" in 		'x86_64') url='https://github.com/rabbitmq/rabbitmqadmin-ng/releases/download/v2.35.0/rabbitmqadmin-2.35.0-x86_64-unknown-linux-musl'; digest='8e87764f19e80339abd16f5617bcd9712ad7560b75e123d5e8b8d7922c11ab6e' ;; 		'aarch64') url='https://github.com/rabbitmq/rabbitmqadmin-ng/releases/download/v2.35.0/rabbitmqadmin-2.35.0-aarch64-unknown-linux-musl'; digest='bde1b0b5e45b5bd9758b2597b3a1c1031b492d0ca0654000222725f400291cbd' ;; 		*) echo "[INFO] rabbitmqadmin is not available on $arch (yet?)"; exit 0 ;; 	esac; 		wget -O /usr/local/bin/rabbitmqadmin "$url"; 	echo "$digest */usr/local/bin/rabbitmqadmin" | sha256sum -c -; 		chmod +x /usr/local/bin/rabbitmqadmin; 	rabbitmqadmin --help # buildkit
# Wed, 16 Dec 2026 03:34:38 GMT
EXPOSE map[15671/tcp:{} 15672/tcp:{}]
```

-	Layers:
	-	`sha256:1e82f38c7010c64cedf5e9035ebf9cb0d2a8636a840a1a5b8eb1d4ccbab3bbb4`  
		Last Modified: Wed, 16 Dec 2026 01:26:04 GMT  
		Size: 3.3 MB (3286528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:edb529b92e44653981bbeb1a18207a7b40a93374a1875d9011377b3ca89d9582`  
		Last Modified: Wed, 16 Dec 2026 02:57:04 GMT  
		Size: 38.4 MB (38386434 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:80c754ffff1044b4620e233f5d791396f5149a49910aa02bada82737ae7322a3`  
		Last Modified: Wed, 16 Dec 2026 02:57:03 GMT  
		Size: 7.5 MB (7474758 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e96358b59b8960972a7b1e7d322908078ad87e0f8bcacaeafa8c57225d0aca2c`  
		Last Modified: Wed, 16 Dec 2026 02:57:02 GMT  
		Size: 1.3 MB (1329251 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:71abcd1b80e1f12d7fd47119932960c30c09e0ac0b4d6771c0e2194f1d2d1f93`  
		Last Modified: Wed, 16 Dec 2026 02:57:04 GMT  
		Size: 27.1 MB (27130683 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a888caddf2bd179c74813d9988e8bb94cc2787940b88804b1849deb54968bca2`  
		Last Modified: Wed, 16 Dec 2026 02:57:04 GMT  
		Size: 194.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f340b0fd7fb392399b20cba9c2c3a91880f73031ae9e61c3b5adc676227567a`  
		Last Modified: Wed, 16 Dec 2026 02:57:04 GMT  
		Size: 109.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:da11cb2429246c75e343fa1b3637c6fd9cb5115735bfec1aac9b6aa7f6c2cf25`  
		Last Modified: Wed, 16 Dec 2026 02:57:05 GMT  
		Size: 615.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a80d29c5bcd98ed1cd4c30719832717343195c3d2e0549ee0e3750a69d8bcbd1`  
		Last Modified: Wed, 16 Dec 2026 02:57:05 GMT  
		Size: 828.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:01bea974e73cfb5bd91a532b16ec67942ea26df1fe4ca1de926726d533b0973e`  
		Last Modified: Wed, 16 Dec 2026 03:34:45 GMT  
		Size: 275.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rabbitmq:4-management-alpine` - unknown; unknown

```console
$ docker pull rabbitmq@sha256:05753d8c9e3336e80e4bb1e1c356986cccd3052777f0b7d07d10db120989f9fe
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **705.6 KB (705592 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:21a422b4919d5ad4a38a0d1d496209d7242ee061facc37a2544d7b267f08d19b`

```dockerfile
```

-	Layers:
	-	`sha256:30bed4bdec7c764ac5dbf56219278945522ef5c69e08db8f2b14b359d0997811`  
		Last Modified: Wed, 16 Dec 2026 03:34:45 GMT  
		Size: 690.3 KB (690265 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:80b494f2d9dd3b09b22069793659a8b7876ab71907ecaf061783c5ce42c47eb8`  
		Last Modified: Wed, 16 Dec 2026 03:34:45 GMT  
		Size: 15.3 KB (15327 bytes)  
		MIME: application/vnd.in-toto+json

### `rabbitmq:4-management-alpine` - linux; arm64 variant v8

```console
$ docker pull rabbitmq@sha256:4f437ff1a7eeb40996cff2f5be8f17685d21ae94a07c9d54a8399b925cf69484
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **94.1 MB (94112433 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3c0029939a5adde4f56c7cd0cb76150e75b42ef59f752d25adb146022dc134c8`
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
# Wed, 16 Dec 2026 04:15:13 GMT
RUN set -eux; 	rabbitmq-plugins enable --offline rabbitmq_management; 	rm -f /etc/rabbitmq/conf.d/20-management_agent.disable_metrics_collector.conf # buildkit
# Wed, 16 Dec 2026 04:15:14 GMT
RUN set -eux; 	arch="$(apk --print-arch)"; 		case "$arch" in 		'x86_64') url='https://github.com/rabbitmq/rabbitmqadmin-ng/releases/download/v2.35.0/rabbitmqadmin-2.35.0-x86_64-unknown-linux-musl'; digest='8e87764f19e80339abd16f5617bcd9712ad7560b75e123d5e8b8d7922c11ab6e' ;; 		'aarch64') url='https://github.com/rabbitmq/rabbitmqadmin-ng/releases/download/v2.35.0/rabbitmqadmin-2.35.0-aarch64-unknown-linux-musl'; digest='bde1b0b5e45b5bd9758b2597b3a1c1031b492d0ca0654000222725f400291cbd' ;; 		*) echo "[INFO] rabbitmqadmin is not available on $arch (yet?)"; exit 0 ;; 	esac; 		wget -O /usr/local/bin/rabbitmqadmin "$url"; 	echo "$digest */usr/local/bin/rabbitmqadmin" | sha256sum -c -; 		chmod +x /usr/local/bin/rabbitmqadmin; 	rabbitmqadmin --help # buildkit
# Wed, 16 Dec 2026 04:15:14 GMT
EXPOSE map[15671/tcp:{} 15672/tcp:{}]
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
	-	`sha256:8537e9f378136a5ab50e9c204dee10fa6a14a61cf1532d20450e244b0a0d4f32`  
		Last Modified: Wed, 16 Dec 2026 04:15:21 GMT  
		Size: 274.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7aa755f473c2848418755592978d80e9502872ea0c55d6ff907d3a8587bb9011`  
		Last Modified: Wed, 16 Dec 2026 04:15:21 GMT  
		Size: 4.1 MB (4140587 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rabbitmq:4-management-alpine` - unknown; unknown

```console
$ docker pull rabbitmq@sha256:8b9df90cdaa5c5fd2c2f2aa51086ea812b7f359e930956bad59e2701ef3f7c0c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **708.6 KB (708606 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f5a09295912f5aceb19f71a9a2035896b406f5ab4a2427384430c9a16a4f1bca`

```dockerfile
```

-	Layers:
	-	`sha256:fa2e9556454e07f76cb0831779cd5f7f72dbcd8246b07c0317d916123463ba2e`  
		Last Modified: Wed, 16 Dec 2026 04:15:20 GMT  
		Size: 693.2 KB (693245 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5fdb485cecdf977a9891721933af6c2837f1e1c5ddf362b2400f61fd646eb943`  
		Last Modified: Wed, 16 Dec 2026 04:15:20 GMT  
		Size: 15.4 KB (15361 bytes)  
		MIME: application/vnd.in-toto+json

### `rabbitmq:4-management-alpine` - linux; 386

```console
$ docker pull rabbitmq@sha256:164fcba8a4f90ec99938642bb770c169f733aaf8b360648ab63d2025d1aab3f9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **80.1 MB (80120650 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e31a05f7cf65e798bb54840716efc4e8643b99bb9e88a72710f8f9aef952ad91`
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
# Wed, 16 Dec 2026 02:16:18 GMT
RUN set -eux; 	rabbitmq-plugins enable --offline rabbitmq_management; 	rm -f /etc/rabbitmq/conf.d/20-management_agent.disable_metrics_collector.conf # buildkit
# Wed, 16 Dec 2026 02:16:18 GMT
RUN set -eux; 	arch="$(apk --print-arch)"; 		case "$arch" in 		'x86_64') url='https://github.com/rabbitmq/rabbitmqadmin-ng/releases/download/v2.35.0/rabbitmqadmin-2.35.0-x86_64-unknown-linux-musl'; digest='8e87764f19e80339abd16f5617bcd9712ad7560b75e123d5e8b8d7922c11ab6e' ;; 		'aarch64') url='https://github.com/rabbitmq/rabbitmqadmin-ng/releases/download/v2.35.0/rabbitmqadmin-2.35.0-aarch64-unknown-linux-musl'; digest='bde1b0b5e45b5bd9758b2597b3a1c1031b492d0ca0654000222725f400291cbd' ;; 		*) echo "[INFO] rabbitmqadmin is not available on $arch (yet?)"; exit 0 ;; 	esac; 		wget -O /usr/local/bin/rabbitmqadmin "$url"; 	echo "$digest */usr/local/bin/rabbitmqadmin" | sha256sum -c -; 		chmod +x /usr/local/bin/rabbitmqadmin; 	rabbitmqadmin --help # buildkit
# Wed, 16 Dec 2026 02:16:18 GMT
EXPOSE map[15671/tcp:{} 15672/tcp:{}]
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
	-	`sha256:096eaa91345f1fe6f23a357adf3c3824e095a16659069303455601ab9cebe7d3`  
		Last Modified: Wed, 16 Dec 2026 02:16:25 GMT  
		Size: 272.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rabbitmq:4-management-alpine` - unknown; unknown

```console
$ docker pull rabbitmq@sha256:3a082945618f317219a89bbf2b4e2c3c8cee8627756b36c45c81e465a23cfcb8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **702.0 KB (702025 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:172a622121101408fc1fd089266308a268c56d725eec94afb329dc49e27390c8`

```dockerfile
```

-	Layers:
	-	`sha256:e7db14c7673c8d89313905d5efbd2fca8410b74738e8c8797bb86b23b0c5ed4e`  
		Last Modified: Wed, 16 Dec 2026 02:16:25 GMT  
		Size: 686.8 KB (686825 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4ca0b8fec0dc628e11c86490c4cdcda158ed4ad47436be7cbae3fbca289ec61d`  
		Last Modified: Wed, 16 Dec 2026 02:16:25 GMT  
		Size: 15.2 KB (15200 bytes)  
		MIME: application/vnd.in-toto+json

### `rabbitmq:4-management-alpine` - linux; ppc64le

```console
$ docker pull rabbitmq@sha256:b456dc880960e390f66f1e0a4c4e2e7c396c7a9488d4d6c8b0e174939be66359
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **81.7 MB (81694763 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4133944a35df8e0e09ba03f21128c2c01f6623de6d2bf315bf45dfae144ad23a`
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
# Mon, 14 Dec 2026 23:13:20 GMT
RUN set -eux; 	rabbitmq-plugins enable --offline rabbitmq_management; 	rm -f /etc/rabbitmq/conf.d/20-management_agent.disable_metrics_collector.conf # buildkit
# Mon, 14 Dec 2026 23:13:21 GMT
RUN set -eux; 	arch="$(apk --print-arch)"; 		case "$arch" in 		'x86_64') url='https://github.com/rabbitmq/rabbitmqadmin-ng/releases/download/v2.35.0/rabbitmqadmin-2.35.0-x86_64-unknown-linux-musl'; digest='8e87764f19e80339abd16f5617bcd9712ad7560b75e123d5e8b8d7922c11ab6e' ;; 		'aarch64') url='https://github.com/rabbitmq/rabbitmqadmin-ng/releases/download/v2.35.0/rabbitmqadmin-2.35.0-aarch64-unknown-linux-musl'; digest='bde1b0b5e45b5bd9758b2597b3a1c1031b492d0ca0654000222725f400291cbd' ;; 		*) echo "[INFO] rabbitmqadmin is not available on $arch (yet?)"; exit 0 ;; 	esac; 		wget -O /usr/local/bin/rabbitmqadmin "$url"; 	echo "$digest */usr/local/bin/rabbitmqadmin" | sha256sum -c -; 		chmod +x /usr/local/bin/rabbitmqadmin; 	rabbitmqadmin --help # buildkit
# Mon, 14 Dec 2026 23:13:21 GMT
EXPOSE map[15671/tcp:{} 15672/tcp:{}]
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
	-	`sha256:cacbe94faf49ae6c0c092a0602b0f098c9561a7e6560d6fa2dc0900db91b201b`  
		Last Modified: Mon, 14 Dec 2026 23:13:33 GMT  
		Size: 274.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rabbitmq:4-management-alpine` - unknown; unknown

```console
$ docker pull rabbitmq@sha256:ca00daa15545159c83c63cf9452c7377619f42dd099c1eb50a13c75d24b99e70
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **686.9 KB (686925 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:46dc234ac6971afec14c8a7249264579cffa84ff1409af8dbfe8d5192629819d`

```dockerfile
```

-	Layers:
	-	`sha256:c90b9939dbcccb97c610b565f858a0d855cadce393e979521c212c4a1073f65a`  
		Last Modified: Mon, 14 Dec 2026 23:13:33 GMT  
		Size: 671.6 KB (671642 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6d4988625f4adcd8b607b1237f22440e154e4f044941273aec8e8ebc137c3761`  
		Last Modified: Mon, 14 Dec 2026 23:13:33 GMT  
		Size: 15.3 KB (15283 bytes)  
		MIME: application/vnd.in-toto+json

### `rabbitmq:4-management-alpine` - linux; riscv64

```console
$ docker pull rabbitmq@sha256:39719ef699c64c17ef044db0601129c83c42f77175929fe530903f61793df2af
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **86.1 MB (86079231 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6962b6c0bd9a59e4a33f040c341507213e3121e83afaf12fd187a0d0aeb0273e`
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
# Tue, 15 Dec 2026 14:21:25 GMT
RUN set -eux; 	rabbitmq-plugins enable --offline rabbitmq_management; 	rm -f /etc/rabbitmq/conf.d/20-management_agent.disable_metrics_collector.conf # buildkit
# Tue, 15 Dec 2026 14:21:25 GMT
RUN set -eux; 	arch="$(apk --print-arch)"; 		case "$arch" in 		'x86_64') url='https://github.com/rabbitmq/rabbitmqadmin-ng/releases/download/v2.35.0/rabbitmqadmin-2.35.0-x86_64-unknown-linux-musl'; digest='8e87764f19e80339abd16f5617bcd9712ad7560b75e123d5e8b8d7922c11ab6e' ;; 		'aarch64') url='https://github.com/rabbitmq/rabbitmqadmin-ng/releases/download/v2.35.0/rabbitmqadmin-2.35.0-aarch64-unknown-linux-musl'; digest='bde1b0b5e45b5bd9758b2597b3a1c1031b492d0ca0654000222725f400291cbd' ;; 		*) echo "[INFO] rabbitmqadmin is not available on $arch (yet?)"; exit 0 ;; 	esac; 		wget -O /usr/local/bin/rabbitmqadmin "$url"; 	echo "$digest */usr/local/bin/rabbitmqadmin" | sha256sum -c -; 		chmod +x /usr/local/bin/rabbitmqadmin; 	rabbitmqadmin --help # buildkit
# Tue, 15 Dec 2026 14:21:25 GMT
EXPOSE map[15671/tcp:{} 15672/tcp:{}]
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
	-	`sha256:b2012442350cf9d9fc89aa83987f2486611c009dc661899a975352fd88970540`  
		Last Modified: Tue, 15 Dec 2026 14:22:23 GMT  
		Size: 275.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rabbitmq:4-management-alpine` - unknown; unknown

```console
$ docker pull rabbitmq@sha256:820cb28f5035b7549d8e72cc10cf03972090e772ed91c11656a438e7c1421117
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **689.9 KB (689894 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8dae8036b69e916e0a893d23d7e10dadc22800e237ed13d55e210c1660c7c87c`

```dockerfile
```

-	Layers:
	-	`sha256:af57b403609163ca631d97900d0a3b0108b2b58e11f50c41a8e75947d3bbe12a`  
		Last Modified: Tue, 15 Dec 2026 14:22:23 GMT  
		Size: 674.6 KB (674611 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:42692c471a3ae388256f96d4b158f80107775756227d5e8c4b2ae2df3bd39282`  
		Last Modified: Tue, 15 Dec 2026 14:22:23 GMT  
		Size: 15.3 KB (15283 bytes)  
		MIME: application/vnd.in-toto+json

### `rabbitmq:4-management-alpine` - linux; s390x

```console
$ docker pull rabbitmq@sha256:22f5606c1a6617a25e1a014d8ba9569a599378ecc5fbe78f7ca79121f063608b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **79.9 MB (79896905 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0f47e15439eb84bd0765d58e72b18130323692e7845945deb25fd569b0726c69`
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
# Wed, 16 Dec 2026 05:53:58 GMT
RUN set -eux; 	rabbitmq-plugins enable --offline rabbitmq_management; 	rm -f /etc/rabbitmq/conf.d/20-management_agent.disable_metrics_collector.conf # buildkit
# Wed, 16 Dec 2026 05:53:58 GMT
RUN set -eux; 	arch="$(apk --print-arch)"; 		case "$arch" in 		'x86_64') url='https://github.com/rabbitmq/rabbitmqadmin-ng/releases/download/v2.35.0/rabbitmqadmin-2.35.0-x86_64-unknown-linux-musl'; digest='8e87764f19e80339abd16f5617bcd9712ad7560b75e123d5e8b8d7922c11ab6e' ;; 		'aarch64') url='https://github.com/rabbitmq/rabbitmqadmin-ng/releases/download/v2.35.0/rabbitmqadmin-2.35.0-aarch64-unknown-linux-musl'; digest='bde1b0b5e45b5bd9758b2597b3a1c1031b492d0ca0654000222725f400291cbd' ;; 		*) echo "[INFO] rabbitmqadmin is not available on $arch (yet?)"; exit 0 ;; 	esac; 		wget -O /usr/local/bin/rabbitmqadmin "$url"; 	echo "$digest */usr/local/bin/rabbitmqadmin" | sha256sum -c -; 		chmod +x /usr/local/bin/rabbitmqadmin; 	rabbitmqadmin --help # buildkit
# Wed, 16 Dec 2026 05:53:58 GMT
EXPOSE map[15671/tcp:{} 15672/tcp:{}]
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
	-	`sha256:e5345b6c04bea6ffd86dbbe929f18086a799eec9acba990c2f576474e65fd942`  
		Last Modified: Wed, 16 Dec 2026 05:54:09 GMT  
		Size: 274.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rabbitmq:4-management-alpine` - unknown; unknown

```console
$ docker pull rabbitmq@sha256:94a12c5aece35e090875ab5ddc802e65b4140c8b8d0c60e966a33fc431f6eda5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **702.2 KB (702234 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4bbd9a2afab5a7a866643179e4678f9fc6c1288542ec5ad2f63cf4eb0f4f84b6`

```dockerfile
```

-	Layers:
	-	`sha256:832e9e1b4c2d7f5a8b16277a0847b57795383d7937ba146e88d4a08826b23f3b`  
		Last Modified: Wed, 16 Dec 2026 05:54:09 GMT  
		Size: 687.0 KB (687000 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bc2e5f6a4ca6530746ed8493985d0b05f3754f987112ce4161e738e5f9031bdb`  
		Last Modified: Wed, 16 Dec 2026 05:54:09 GMT  
		Size: 15.2 KB (15234 bytes)  
		MIME: application/vnd.in-toto+json
