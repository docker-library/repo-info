## `rabbitmq:4-alpine`

```console
$ docker pull rabbitmq@sha256:7238c0fb55d0f18f338b675113e8d09222a2bf9749cd3bccc74e88a8fae99151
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
$ docker pull rabbitmq@sha256:cc812525e662c68f142fe53766206191c78a0c19de646d126b18a37dd9cb9d6a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **90.6 MB (90564101 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:79347bdc384feb431c16b29fef91b38628ae83637cb1fa50dc91d217cc0b01bb`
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

### `rabbitmq:4-alpine` - unknown; unknown

```console
$ docker pull rabbitmq@sha256:917ddf0d897d5aaf295da8de771be30b39fc7d79569d77fe5d25fd7ffc9be5a7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.2 MB (7176330 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8e841b6372623478830322161a6cc6f44e39c44864a490aa0e3c20984c92bd21`

```dockerfile
```

-	Layers:
	-	`sha256:0269f3583f96154bb627480b1c364f41655126d51c725ac0548da4423b7077b7`  
		Last Modified: Wed, 16 Dec 2026 02:57:44 GMT  
		Size: 693.0 KB (692981 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:19f4f472b3f309ac4a0ae33e66ed27ff2a7324505093b1d001363ae038efbf5c`  
		Last Modified: Wed, 16 Dec 2026 02:57:44 GMT  
		Size: 3.3 MB (3304415 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:65766395eb15b891423b04584dcbd736a34eccb070d625f8554f49274270b10e`  
		Last Modified: Wed, 16 Dec 2026 02:57:44 GMT  
		Size: 3.1 MB (3118645 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:96579bf5db6e7090596770cd8a8d1e0038a1b1a68234f2803a2e27f432224482`  
		Last Modified: Wed, 16 Dec 2026 02:57:44 GMT  
		Size: 60.3 KB (60289 bytes)  
		MIME: application/vnd.in-toto+json

### `rabbitmq:4-alpine` - linux; arm variant v6

```console
$ docker pull rabbitmq@sha256:7a844e589b097513fd928cb7fea8d716d74722a5f1dbd998bec28fd8f9dbd27f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **78.6 MB (78566347 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3addbec0cacfe3366359c6833f0169f10b90d265389980ecae854e2b90e20ead`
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

### `rabbitmq:4-alpine` - unknown; unknown

```console
$ docker pull rabbitmq@sha256:7da6bda75296fae1d00dcccfc69424c0ad722b26a8b342aa840e758b60448e4c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **60.3 KB (60271 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fdd58336e25880468348cf67c3b6708480123affc89bff4df00f7338abd94b47`

```dockerfile
```

-	Layers:
	-	`sha256:42b0eb2ad68f5a5f3ad68faf62e354769c12738273d2c2170c17023f47c9d46f`  
		Last Modified: Wed, 16 Dec 2026 02:46:09 GMT  
		Size: 60.3 KB (60271 bytes)  
		MIME: application/vnd.in-toto+json

### `rabbitmq:4-alpine` - linux; arm variant v7

```console
$ docker pull rabbitmq@sha256:816f72aef89d61ff88c447634934007aea3983c6b64db015ea61dd6e66ec126f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **77.6 MB (77609400 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dd64a00892d172536fdbf26705c82650e49ce7ac876c75fc8c2a2dd79a7a3227`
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

### `rabbitmq:4-alpine` - unknown; unknown

```console
$ docker pull rabbitmq@sha256:d6e335ced02330cba844975a42b7ca8d97aa109060408bcc25deb1033b381d08
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.9 MB (6905360 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:96c81768b3cce320455c8af72f4d8168f9f9aa1ac240d6dc7cf46af9e4d19c99`

```dockerfile
```

-	Layers:
	-	`sha256:3de1e768f96c3c26b144c0403a470ba775c878499a8adbc0a95a03c638706b7f`  
		Last Modified: Wed, 16 Dec 2026 02:57:02 GMT  
		Size: 690.2 KB (690177 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7a04a9dfad47c759b6ee967d7d240327d0f42f1701770a1cbe63ae257caa21b9`  
		Last Modified: Wed, 16 Dec 2026 02:57:03 GMT  
		Size: 3.2 MB (3170895 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:18b391d8c9ab93ac6628dff0c524248dd84571a08f42df3da88c403f0600be20`  
		Last Modified: Wed, 16 Dec 2026 02:57:03 GMT  
		Size: 3.0 MB (2983802 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1c2ab8cf355780e237d058446f64d500e52ec98d92789bf06e831b0b6e910b73`  
		Last Modified: Wed, 16 Dec 2026 02:57:02 GMT  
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
$ docker pull rabbitmq@sha256:288a05b09fc72a721a0d4ffd3e0f8745d4b464af3889cdd23235d0c9e377bb57
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **81.7 MB (81697634 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eaca6a2056df2bed58251fa24c51e15d67e12ce4a14edf2a830ccf03a82ae341`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["rabbitmq-server"]`

```dockerfile
# Wed, 16 Dec 2026 01:26:28 GMT
ADD alpine-minirootfs-3.25.1-ppc64le.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:26:28 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 06:12:25 GMT
ENV ERLANG_INSTALL_PATH_PREFIX=/opt/erlang
# Wed, 16 Dec 2026 06:12:25 GMT
ENV OPENSSL_INSTALL_PATH_PREFIX=/opt/openssl
# Wed, 16 Dec 2026 06:12:25 GMT
COPY /opt/erlang /opt/erlang # buildkit
# Wed, 16 Dec 2026 06:12:26 GMT
COPY /opt/openssl /opt/openssl # buildkit
# Wed, 16 Dec 2026 06:12:26 GMT
ENV PATH=/opt/erlang/bin:/opt/openssl/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 06:12:26 GMT
ENV RABBITMQ_DATA_DIR=/var/lib/rabbitmq
# Wed, 16 Dec 2026 06:12:29 GMT
RUN set -eux; 	ln -vsf /etc/ssl/certs /etc/ssl/private "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl"; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive $ERLANG_INSTALL_PATH_PREFIX $OPENSSL_INSTALL_PATH_PREFIX 			| tr ',' '\n' 			| sort -u 			| grep -v '^$\|lib\(crypto\|ssl\)' 			| awk 'system("test -e /usr/local/lib/" $1) == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-cache --virtual .otp-run-deps $runDeps; 		sed -i.ORIG -e "/\.include.*fips/ s!.*!.include $OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/fipsmodule.cnf!" 		-e '/# fips =/s/.*/fips = fips_sect/' "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/openssl.cnf"; 	sed -i.ORIG -e '/^activate/s/^/#/' "$OPENSSL_INSTALL_PATH_PREFIX/etc/ssl/fipsmodule.cnf"; 	[ "$(command -v openssl)" = "$OPENSSL_INSTALL_PATH_PREFIX/bin/openssl" ]; 	openssl version; 	openssl version -d; 		erl -noshell -eval 'ok = crypto:start(), ok = io:format("~p~n~n~p~n~n", [crypto:supports(), ssl:versions()]), init:stop().'; 		addgroup -g 101 -S rabbitmq; 	adduser -u 100 -S -h "$RABBITMQ_DATA_DIR" -G rabbitmq rabbitmq; 	mkdir -p "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	chown -fR rabbitmq:rabbitmq "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	chmod 1777 "$RABBITMQ_DATA_DIR" /etc/rabbitmq /etc/rabbitmq/conf.d /tmp/rabbitmq-ssl /var/log/rabbitmq; 	ln -sf "$RABBITMQ_DATA_DIR/.erlang.cookie" /root/.erlang.cookie; 		apk add --no-cache 		'su-exec>=0.2' 		bash 		procps 		tzdata # buildkit
# Wed, 16 Dec 2026 06:12:29 GMT
ENV RABBITMQ_VERSION=4.4.2
# Wed, 16 Dec 2026 06:12:29 GMT
ENV RABBITMQ_PGP_KEY_ID=0x0A9AF2115F4687BD29803A206B73A36E6026DFCA
# Wed, 16 Dec 2026 06:12:29 GMT
ENV RABBITMQ_HOME=/opt/rabbitmq
# Wed, 16 Dec 2026 06:12:29 GMT
ENV PATH=/opt/rabbitmq/sbin:/opt/erlang/bin:/opt/openssl/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 06:12:40 GMT
RUN set -eux; 	mkdir -p /usr/local/src; 		apk add --no-cache --virtual .build-deps 		gnupg 		xz 	; 		RABBITMQ_SOURCE_URL="https://github.com/rabbitmq/rabbitmq-server/releases/download/v$RABBITMQ_VERSION/rabbitmq-server-generic-unix-latest-toolchain-$RABBITMQ_VERSION.tar.xz"; 	RABBITMQ_PATH="/usr/local/src/rabbitmq-$RABBITMQ_VERSION"; 		wget --output-document "$RABBITMQ_PATH.tar.xz.asc" "$RABBITMQ_SOURCE_URL.asc"; 	wget --output-document "$RABBITMQ_PATH.tar.xz" "$RABBITMQ_SOURCE_URL"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$RABBITMQ_PGP_KEY_ID"; 	gpg --batch --verify "$RABBITMQ_PATH.tar.xz.asc" "$RABBITMQ_PATH.tar.xz"; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		mkdir -p "$RABBITMQ_HOME"; 	tar --extract --file "$RABBITMQ_PATH.tar.xz" --directory "$RABBITMQ_HOME" --strip-components 1; 	rm -rf "$RABBITMQ_PATH"*; 	grep -qE '^SYS_PREFIX=\$\{RABBITMQ_HOME\}$' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	sed -i 's/^SYS_PREFIX=.*$/SYS_PREFIX=/' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	grep -qE '^SYS_PREFIX=$' "$RABBITMQ_HOME/sbin/rabbitmq-defaults"; 	chown -R rabbitmq:rabbitmq "$RABBITMQ_HOME"; 		apk del --no-network .build-deps; 		[ ! -e "$RABBITMQ_DATA_DIR/.erlang.cookie" ]; 	su-exec rabbitmq rabbitmqctl help; 	su-exec rabbitmq rabbitmqctl list_ciphers; 	su-exec rabbitmq rabbitmq-plugins list; 	rm "$RABBITMQ_DATA_DIR/.erlang.cookie" # buildkit
# Wed, 16 Dec 2026 06:12:41 GMT
RUN su-exec rabbitmq rabbitmq-plugins enable --offline rabbitmq_prometheus # buildkit
# Wed, 16 Dec 2026 06:12:42 GMT
RUN ln -sf /opt/rabbitmq/plugins /plugins # buildkit
# Wed, 16 Dec 2026 06:12:42 GMT
ENV HOME=/var/lib/rabbitmq
# Wed, 16 Dec 2026 06:12:42 GMT
VOLUME [/var/lib/rabbitmq]
# Wed, 16 Dec 2026 06:12:42 GMT
ENV LANG=C.UTF-8 LANGUAGE=C.UTF-8 LC_ALL=C.UTF-8
# Wed, 16 Dec 2026 06:12:42 GMT
ENV RUNNING_UNDER_SYSTEMD=true
# Wed, 16 Dec 2026 06:12:42 GMT
COPY --chown=rabbitmq:rabbitmq 10-defaults.conf 20-management_agent.disable_metrics_collector.conf /etc/rabbitmq/conf.d/ # buildkit
# Wed, 16 Dec 2026 06:12:42 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 06:12:42 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 06:12:42 GMT
EXPOSE map[15691/tcp:{} 15692/tcp:{} 25672/tcp:{} 4369/tcp:{} 5671/tcp:{} 5672/tcp:{}]
# Wed, 16 Dec 2026 06:12:42 GMT
CMD ["rabbitmq-server"]
```

-	Layers:
	-	`sha256:7d45215827e4f54f84a7b15819e1a0c24cf6f91b8a64460e75da22a804d96ed4`  
		Last Modified: Wed, 16 Dec 2026 01:26:47 GMT  
		Size: 3.8 MB (3838581 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e422a4cfd4648a3f786165186b66bec4d6f509ef08b07e8574940c96911be9f3`  
		Last Modified: Wed, 16 Dec 2026 06:15:26 GMT  
		Size: 39.2 MB (39163768 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f45979f71c71aa283770c60ca6a8d7417f4627264c37564b9bedc8f58c3d09dd`  
		Last Modified: Wed, 16 Dec 2026 06:15:25 GMT  
		Size: 10.0 MB (10005350 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4a888eddbfe1d495d0cc56683d888194a4580492311eefffe2fe40c0140c702`  
		Last Modified: Wed, 16 Dec 2026 06:15:24 GMT  
		Size: 1.6 MB (1558457 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e63460676b235a5ff650c33868cb5431b9a6b2a5aef5c8158e125b7c7301aebe`  
		Last Modified: Wed, 16 Dec 2026 06:15:26 GMT  
		Size: 27.1 MB (27129730 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8129aa90be5f73069ca8ed6686132860eed264b9ffdb6e7d5793b1cd2b7d7771`  
		Last Modified: Wed, 16 Dec 2026 06:15:26 GMT  
		Size: 192.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e2c81e69d45f645b5ce7625b6a449021ff2cd72b3263b3c5bdfccc5b7bfad3d9`  
		Last Modified: Wed, 16 Dec 2026 06:15:26 GMT  
		Size: 108.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:831952026498047d21dc37eae084f2921d3ed845baf2e78826786fb28bc45518`  
		Last Modified: Wed, 16 Dec 2026 06:15:27 GMT  
		Size: 622.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9a30e47a3b763b2982cf892262a26a80175a1d0430be4a528b364727fb4fb226`  
		Last Modified: Wed, 16 Dec 2026 06:15:27 GMT  
		Size: 826.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rabbitmq:4-alpine` - unknown; unknown

```console
$ docker pull rabbitmq@sha256:4b603982f9e1b95b6a10b2ccb72071db049c55a6c78e8da11c7945a503377335
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.2 MB (7151143 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:08ab49c4f0192cbff15dea2f64cde26e3a279abda39ae7e1a49aeb5072e25848`

```dockerfile
```

-	Layers:
	-	`sha256:9e844af7d8b685dd4e87653a750b452a8a620de85f32d6be154049b0c228cea4`  
		Last Modified: Wed, 16 Dec 2026 06:15:24 GMT  
		Size: 687.0 KB (687012 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d33e63cb99347203674cd6a49749dcf71ac53b5165c8f1ea20d1048b33e9fd79`  
		Last Modified: Wed, 16 Dec 2026 06:15:24 GMT  
		Size: 3.3 MB (3295436 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c45b7d3282c79ba74453794b29bb69930fcf918e6e733579fa7f312c544a4810`  
		Last Modified: Wed, 16 Dec 2026 06:15:24 GMT  
		Size: 3.1 MB (3108337 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5952abfc3864a31679d2b06c6549b3544e11048167c0da4e35b8cdef07920e63`  
		Last Modified: Wed, 16 Dec 2026 06:15:24 GMT  
		Size: 60.4 KB (60358 bytes)  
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
