## `ruby:4-alpine3.25`

```console
$ docker pull ruby@sha256:a90f6c6cbff7d2ee09b60f701c5443583079e524cdbe2efc1fe3d58f2b9756b1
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

### `ruby:4-alpine3.25` - linux; amd64

```console
$ docker pull ruby@sha256:19231b7a46733703234528faf3bb63d2baf74f7e8a65fc129f6cc1c7769401fe
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **58.4 MB (58371621 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d1ca0694fc8f9fd18a0bc5c069dc616942fb1d2ac7c74d94a23b47a6150f83b5`
-	Default Command: `["irb"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:48 GMT
ADD alpine-minirootfs-3.25.1-x86_64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:48 GMT
CMD ["/bin/sh"]
# Sun, 27 Dec 2026 05:40:58 GMT
RUN set -eux; 	mkdir -p /usr/local/etc; 	echo 'gem: --no-document' >> /usr/local/etc/gemrc # buildkit
# Sun, 27 Dec 2026 05:44:50 GMT
ENV LANG=C.UTF-8
# Sun, 27 Dec 2026 05:44:50 GMT
ENV RUBY_VERSION=4.1.0
# Sun, 27 Dec 2026 05:44:50 GMT
ENV RUBY_DOWNLOAD_URL=https://cache.ruby-lang.org/pub/ruby/4.1/ruby-4.1.0.tar.xz
# Sun, 27 Dec 2026 05:44:50 GMT
ENV RUBY_DOWNLOAD_SHA256=8376efd7f7bc01d7ab3af91da06f84eac2116092a06f1d01123eef4c0aba0236
# Sun, 27 Dec 2026 05:44:50 GMT
RUN set -eux; 		apk add --no-cache --virtual .ruby-builddeps 		autoconf 		bzip2 		bzip2-dev 		ca-certificates 		coreutils 		dpkg-dev dpkg 		g++ 		gcc 		gdbm-dev 		glib-dev 		gmp-dev 		libc-dev 		libffi-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		ncurses-dev 		openssl 		openssl-dev 		patch 		procps 		yaml-dev 		zlib-dev 		ruby 		tar 		xz 		yaml-dev 		zlib-dev 	; 		rustArch=; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') rustArch='x86_64-unknown-linux-musl'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/x86_64-unknown-linux-musl/rustup-init'; rustupSha256='e6599a1c7be58a2d8eaca66a80e0dc006d87bbcf780a58b7343d6e14c1605cb2' ;; 		'aarch64') rustArch='aarch64-unknown-linux-musl'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/aarch64-unknown-linux-musl/rustup-init'; rustupSha256='a97c8f56d7462908695348dd8c71ea6740c138ce303715793a690503a94fc9a9' ;; 	esac; 		if [ -n "$rustArch" ]; then 		mkdir -p /tmp/rust; 				wget -O /tmp/rust/rustup-init "$rustupUrl"; 		echo "$rustupSha256 */tmp/rust/rustup-init" | sha256sum --check --strict; 		chmod +x /tmp/rust/rustup-init; 				export RUSTUP_HOME='/tmp/rust/rustup' CARGO_HOME='/tmp/rust/cargo'; 		export PATH="$CARGO_HOME/bin:$PATH"; 		/tmp/rust/rustup-init -y --no-modify-path --profile minimal --default-toolchain '1.91.1' --default-host "$rustArch"; 				rustc --version; 		cargo --version; 	fi; 		wget -O ruby.tar.xz "$RUBY_DOWNLOAD_URL"; 	echo "$RUBY_DOWNLOAD_SHA256 *ruby.tar.xz" | sha256sum --check --strict; 		mkdir -p /usr/src/ruby; 	tar -xJf ruby.tar.xz -C /usr/src/ruby --strip-components=1; 	rm ruby.tar.xz; 		cd /usr/src/ruby; 		sed -ri -e 's/__u(32|64) /uint\1_t /' file.c; 		autoconf; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	export LDFLAGS='-Wl,-z,relro -Wl,-z,now'; 	./configure 		--build="$gnuArch" 		--disable-install-doc 		--enable-shared 		${rustArch:+--enable-yjit} 		${rustArch:+--enable-zjit} 	; 	make -j "$(nproc)"; 	make install; 		rm -rf /tmp/rust; 	runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .ruby-rundeps $runDeps; 	apk del --no-network .ruby-builddeps; 		cd /; 	rm -r /usr/src/ruby; 	if 		apk --no-network list --installed 			| grep -v '^[.]ruby-' 			| grep -i ruby 	; then 		exit 1; 	fi; 	[ "$(command -v ruby)" = '/usr/local/bin/ruby' ]; 	ruby --version; 	gem --version; 	bundle --version # buildkit
# Sun, 27 Dec 2026 05:44:50 GMT
ENV GEM_HOME=/usr/local/bundle
# Sun, 27 Dec 2026 05:44:50 GMT
ENV BUNDLE_SILENCE_ROOT_WARNING=1 BUNDLE_APP_CONFIG=/usr/local/bundle
# Sun, 27 Dec 2026 05:44:50 GMT
ENV PATH=/usr/local/bundle/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sun, 27 Dec 2026 05:44:50 GMT
RUN set -eux; 	mkdir "$GEM_HOME"; 	chmod 1777 "$GEM_HOME" # buildkit
# Sun, 27 Dec 2026 05:44:50 GMT
CMD ["irb"]
```

-	Layers:
	-	`sha256:da0a1c98e295b19bf90c5840431e659b00b7b814a34fb0f154b38040131cf2a1`  
		Last Modified: Wed, 16 Dec 2026 01:13:55 GMT  
		Size: 3.9 MB (3873817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:83f267ecaa6eda9ac92214bc49052ec74323282168df976d8e0d889b44bef274`  
		Last Modified: Sun, 27 Dec 2026 05:45:06 GMT  
		Size: 188.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:932fb1e9aeb2690b8a0613831901a6adc041a7692e33abb181d3fe17d3c1edb0`  
		Last Modified: Sun, 27 Dec 2026 05:45:08 GMT  
		Size: 54.5 MB (54497479 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d4947a4d41e80694ae4455d03e2bfa540cb32ed1cb7467a37b146d6842f882d`  
		Last Modified: Sun, 27 Dec 2026 05:45:06 GMT  
		Size: 137.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ruby:4-alpine3.25` - unknown; unknown

```console
$ docker pull ruby@sha256:55f742d5d798dbc6ec05d141f0e5474f02d7b1527677f6f320731733b157733f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **232.6 KB (232589 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d358f9fa4ccb9883ff0107d4f4f88729cd8b24fb1be609bd754c5173dc32bafd`

```dockerfile
```

-	Layers:
	-	`sha256:3471f6935c5ba9591d14208fe4071f10d2895fd96994489f8507497e8faac059`  
		Last Modified: Sun, 27 Dec 2026 05:45:06 GMT  
		Size: 209.3 KB (209297 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:54f67a66538f595aec1474776900abb4fab1c176fab12d356b616581812e2d2d`  
		Last Modified: Sun, 27 Dec 2026 05:45:06 GMT  
		Size: 23.3 KB (23292 bytes)  
		MIME: application/vnd.in-toto+json

### `ruby:4-alpine3.25` - linux; arm variant v6

```console
$ docker pull ruby@sha256:516a6a3d2d93590954a1e9d50cb9a55abac16aaddadfbfc26eeeb26cce956b28
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **47.8 MB (47836289 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:16de10ece3c64773307ed44f543235453b6ed665d216b3c245fdd33535440a9b`
-	Default Command: `["irb"]`

```dockerfile
# Wed, 16 Dec 2026 01:15:08 GMT
ADD alpine-minirootfs-3.25.1-armhf.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:15:08 GMT
CMD ["/bin/sh"]
# Sun, 27 Dec 2026 05:39:38 GMT
RUN set -eux; 	mkdir -p /usr/local/etc; 	echo 'gem: --no-document' >> /usr/local/etc/gemrc # buildkit
# Sun, 27 Dec 2026 05:43:00 GMT
ENV LANG=C.UTF-8
# Sun, 27 Dec 2026 05:43:00 GMT
ENV RUBY_VERSION=4.1.0
# Sun, 27 Dec 2026 05:43:00 GMT
ENV RUBY_DOWNLOAD_URL=https://cache.ruby-lang.org/pub/ruby/4.1/ruby-4.1.0.tar.xz
# Sun, 27 Dec 2026 05:43:00 GMT
ENV RUBY_DOWNLOAD_SHA256=8376efd7f7bc01d7ab3af91da06f84eac2116092a06f1d01123eef4c0aba0236
# Sun, 27 Dec 2026 05:43:00 GMT
RUN set -eux; 		apk add --no-cache --virtual .ruby-builddeps 		autoconf 		bzip2 		bzip2-dev 		ca-certificates 		coreutils 		dpkg-dev dpkg 		g++ 		gcc 		gdbm-dev 		glib-dev 		gmp-dev 		libc-dev 		libffi-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		ncurses-dev 		openssl 		openssl-dev 		patch 		procps 		yaml-dev 		zlib-dev 		ruby 		tar 		xz 		yaml-dev 		zlib-dev 	; 		rustArch=; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') rustArch='x86_64-unknown-linux-musl'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/x86_64-unknown-linux-musl/rustup-init'; rustupSha256='e6599a1c7be58a2d8eaca66a80e0dc006d87bbcf780a58b7343d6e14c1605cb2' ;; 		'aarch64') rustArch='aarch64-unknown-linux-musl'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/aarch64-unknown-linux-musl/rustup-init'; rustupSha256='a97c8f56d7462908695348dd8c71ea6740c138ce303715793a690503a94fc9a9' ;; 	esac; 		if [ -n "$rustArch" ]; then 		mkdir -p /tmp/rust; 				wget -O /tmp/rust/rustup-init "$rustupUrl"; 		echo "$rustupSha256 */tmp/rust/rustup-init" | sha256sum --check --strict; 		chmod +x /tmp/rust/rustup-init; 				export RUSTUP_HOME='/tmp/rust/rustup' CARGO_HOME='/tmp/rust/cargo'; 		export PATH="$CARGO_HOME/bin:$PATH"; 		/tmp/rust/rustup-init -y --no-modify-path --profile minimal --default-toolchain '1.91.1' --default-host "$rustArch"; 				rustc --version; 		cargo --version; 	fi; 		wget -O ruby.tar.xz "$RUBY_DOWNLOAD_URL"; 	echo "$RUBY_DOWNLOAD_SHA256 *ruby.tar.xz" | sha256sum --check --strict; 		mkdir -p /usr/src/ruby; 	tar -xJf ruby.tar.xz -C /usr/src/ruby --strip-components=1; 	rm ruby.tar.xz; 		cd /usr/src/ruby; 		sed -ri -e 's/__u(32|64) /uint\1_t /' file.c; 		autoconf; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	export LDFLAGS='-Wl,-z,relro -Wl,-z,now'; 	./configure 		--build="$gnuArch" 		--disable-install-doc 		--enable-shared 		${rustArch:+--enable-yjit} 		${rustArch:+--enable-zjit} 	; 	make -j "$(nproc)"; 	make install; 		rm -rf /tmp/rust; 	runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .ruby-rundeps $runDeps; 	apk del --no-network .ruby-builddeps; 		cd /; 	rm -r /usr/src/ruby; 	if 		apk --no-network list --installed 			| grep -v '^[.]ruby-' 			| grep -i ruby 	; then 		exit 1; 	fi; 	[ "$(command -v ruby)" = '/usr/local/bin/ruby' ]; 	ruby --version; 	gem --version; 	bundle --version # buildkit
# Sun, 27 Dec 2026 05:43:00 GMT
ENV GEM_HOME=/usr/local/bundle
# Sun, 27 Dec 2026 05:43:00 GMT
ENV BUNDLE_SILENCE_ROOT_WARNING=1 BUNDLE_APP_CONFIG=/usr/local/bundle
# Sun, 27 Dec 2026 05:43:00 GMT
ENV PATH=/usr/local/bundle/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sun, 27 Dec 2026 05:43:00 GMT
RUN set -eux; 	mkdir "$GEM_HOME"; 	chmod 1777 "$GEM_HOME" # buildkit
# Sun, 27 Dec 2026 05:43:00 GMT
CMD ["irb"]
```

-	Layers:
	-	`sha256:c01322409eab2e036e8646c236c2b9a2f9ab5dd6882d3c5a42b5ba01899ce7f0`  
		Last Modified: Wed, 16 Dec 2026 01:15:12 GMT  
		Size: 3.6 MB (3579435 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ea707cffe2657aa92a956bf10d3d20a658ae7d1488ca3161d1bf1f330870e53`  
		Last Modified: Sun, 27 Dec 2026 05:43:07 GMT  
		Size: 188.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e7e711720000935aebc46cb63810e757ae119d07048a32120bf61e113f39931`  
		Last Modified: Sun, 27 Dec 2026 05:43:08 GMT  
		Size: 44.3 MB (44256527 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e5f9e9ead241f8448e14161776d81cd77a27e2725801e5178481f983d879f3e`  
		Last Modified: Sun, 27 Dec 2026 05:43:07 GMT  
		Size: 139.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ruby:4-alpine3.25` - unknown; unknown

```console
$ docker pull ruby@sha256:2ac326d9dc1cbd5f45817bef95ff705ebed0861be19abfd74e0e043f47031927
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **23.2 KB (23215 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5dd3cdd2236c491f54c55a22fa8ddad681836de8cf784fbcd82b070f20c21bd4`

```dockerfile
```

-	Layers:
	-	`sha256:c379b2da834bb0927f7678cb291ecf1f295440f5d18134c95202fdd8ec2d70e2`  
		Last Modified: Sun, 27 Dec 2026 05:43:07 GMT  
		Size: 23.2 KB (23215 bytes)  
		MIME: application/vnd.in-toto+json

### `ruby:4-alpine3.25` - linux; arm variant v7

```console
$ docker pull ruby@sha256:2c3ba087aa780d6fe558fbdbfe79734ce66cf1d752e445ef0fd3acfbcc7c2408
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **47.4 MB (47402051 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:940a42dd6655a0bba148758c49c6e7df7c479668853a533499032232a40f5dfa`
-	Default Command: `["irb"]`

```dockerfile
# Wed, 16 Dec 2026 01:25:59 GMT
ADD alpine-minirootfs-3.25.1-armv7.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:25:59 GMT
CMD ["/bin/sh"]
# Sun, 27 Dec 2026 05:42:37 GMT
RUN set -eux; 	mkdir -p /usr/local/etc; 	echo 'gem: --no-document' >> /usr/local/etc/gemrc # buildkit
# Sun, 27 Dec 2026 05:45:54 GMT
ENV LANG=C.UTF-8
# Sun, 27 Dec 2026 05:45:54 GMT
ENV RUBY_VERSION=4.1.0
# Sun, 27 Dec 2026 05:45:54 GMT
ENV RUBY_DOWNLOAD_URL=https://cache.ruby-lang.org/pub/ruby/4.1/ruby-4.1.0.tar.xz
# Sun, 27 Dec 2026 05:45:54 GMT
ENV RUBY_DOWNLOAD_SHA256=8376efd7f7bc01d7ab3af91da06f84eac2116092a06f1d01123eef4c0aba0236
# Sun, 27 Dec 2026 05:45:54 GMT
RUN set -eux; 		apk add --no-cache --virtual .ruby-builddeps 		autoconf 		bzip2 		bzip2-dev 		ca-certificates 		coreutils 		dpkg-dev dpkg 		g++ 		gcc 		gdbm-dev 		glib-dev 		gmp-dev 		libc-dev 		libffi-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		ncurses-dev 		openssl 		openssl-dev 		patch 		procps 		yaml-dev 		zlib-dev 		ruby 		tar 		xz 		yaml-dev 		zlib-dev 	; 		rustArch=; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') rustArch='x86_64-unknown-linux-musl'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/x86_64-unknown-linux-musl/rustup-init'; rustupSha256='e6599a1c7be58a2d8eaca66a80e0dc006d87bbcf780a58b7343d6e14c1605cb2' ;; 		'aarch64') rustArch='aarch64-unknown-linux-musl'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/aarch64-unknown-linux-musl/rustup-init'; rustupSha256='a97c8f56d7462908695348dd8c71ea6740c138ce303715793a690503a94fc9a9' ;; 	esac; 		if [ -n "$rustArch" ]; then 		mkdir -p /tmp/rust; 				wget -O /tmp/rust/rustup-init "$rustupUrl"; 		echo "$rustupSha256 */tmp/rust/rustup-init" | sha256sum --check --strict; 		chmod +x /tmp/rust/rustup-init; 				export RUSTUP_HOME='/tmp/rust/rustup' CARGO_HOME='/tmp/rust/cargo'; 		export PATH="$CARGO_HOME/bin:$PATH"; 		/tmp/rust/rustup-init -y --no-modify-path --profile minimal --default-toolchain '1.91.1' --default-host "$rustArch"; 				rustc --version; 		cargo --version; 	fi; 		wget -O ruby.tar.xz "$RUBY_DOWNLOAD_URL"; 	echo "$RUBY_DOWNLOAD_SHA256 *ruby.tar.xz" | sha256sum --check --strict; 		mkdir -p /usr/src/ruby; 	tar -xJf ruby.tar.xz -C /usr/src/ruby --strip-components=1; 	rm ruby.tar.xz; 		cd /usr/src/ruby; 		sed -ri -e 's/__u(32|64) /uint\1_t /' file.c; 		autoconf; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	export LDFLAGS='-Wl,-z,relro -Wl,-z,now'; 	./configure 		--build="$gnuArch" 		--disable-install-doc 		--enable-shared 		${rustArch:+--enable-yjit} 		${rustArch:+--enable-zjit} 	; 	make -j "$(nproc)"; 	make install; 		rm -rf /tmp/rust; 	runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .ruby-rundeps $runDeps; 	apk del --no-network .ruby-builddeps; 		cd /; 	rm -r /usr/src/ruby; 	if 		apk --no-network list --installed 			| grep -v '^[.]ruby-' 			| grep -i ruby 	; then 		exit 1; 	fi; 	[ "$(command -v ruby)" = '/usr/local/bin/ruby' ]; 	ruby --version; 	gem --version; 	bundle --version # buildkit
# Sun, 27 Dec 2026 05:45:54 GMT
ENV GEM_HOME=/usr/local/bundle
# Sun, 27 Dec 2026 05:45:54 GMT
ENV BUNDLE_SILENCE_ROOT_WARNING=1 BUNDLE_APP_CONFIG=/usr/local/bundle
# Sun, 27 Dec 2026 05:45:54 GMT
ENV PATH=/usr/local/bundle/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sun, 27 Dec 2026 05:45:54 GMT
RUN set -eux; 	mkdir "$GEM_HOME"; 	chmod 1777 "$GEM_HOME" # buildkit
# Sun, 27 Dec 2026 05:45:54 GMT
CMD ["irb"]
```

-	Layers:
	-	`sha256:1e82f38c7010c64cedf5e9035ebf9cb0d2a8636a840a1a5b8eb1d4ccbab3bbb4`  
		Last Modified: Wed, 16 Dec 2026 01:26:04 GMT  
		Size: 3.3 MB (3286528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6539c0435778425c33b57244ce2aed50b517e17044f5f12b1ccf3b0088c42a6d`  
		Last Modified: Sun, 27 Dec 2026 05:46:09 GMT  
		Size: 188.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:321c42bab672c4866f73b9f3f4668f8b1d5a03bc4ad56ff554202701f24d4c1a`  
		Last Modified: Sun, 27 Dec 2026 05:46:11 GMT  
		Size: 44.1 MB (44115196 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c083613cf4a8aff6cc576af8af879296fe62ce82fe141ee0944cd1f07e1e3f64`  
		Last Modified: Sun, 27 Dec 2026 05:46:09 GMT  
		Size: 139.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ruby:4-alpine3.25` - unknown; unknown

```console
$ docker pull ruby@sha256:929b98199b69ea80a013299b8f519c68c08e80c94ec3c046f1ec20c47d7ac696
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **232.1 KB (232120 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c8fc5dd0082591c69f229ef8a418596ebf69bb2636b872e04da915d9974f3be8`

```dockerfile
```

-	Layers:
	-	`sha256:49ed21e74c42ffcae701e28ac5c3427bdca5583134f92e6f4ac0a3d221609282`  
		Last Modified: Sun, 27 Dec 2026 05:46:09 GMT  
		Size: 208.7 KB (208690 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:944dcdf99f28d601ea06562d4543eeaab1f38ead3687cf5017369b926182793a`  
		Last Modified: Sun, 27 Dec 2026 05:46:09 GMT  
		Size: 23.4 KB (23430 bytes)  
		MIME: application/vnd.in-toto+json

### `ruby:4-alpine3.25` - linux; arm64 variant v8

```console
$ docker pull ruby@sha256:c1867718a536852fcab7d4ba9a6902b8a021d110ec80bfd78564cccf51f92bb2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **58.3 MB (58259073 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:770fa6d5a170f3eebec242c543350a61c07bfd3636e0b58cfbcf96d55a49512c`
-	Default Command: `["irb"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Sun, 27 Dec 2026 05:41:04 GMT
RUN set -eux; 	mkdir -p /usr/local/etc; 	echo 'gem: --no-document' >> /usr/local/etc/gemrc # buildkit
# Sun, 27 Dec 2026 05:44:54 GMT
ENV LANG=C.UTF-8
# Sun, 27 Dec 2026 05:44:54 GMT
ENV RUBY_VERSION=4.1.0
# Sun, 27 Dec 2026 05:44:54 GMT
ENV RUBY_DOWNLOAD_URL=https://cache.ruby-lang.org/pub/ruby/4.1/ruby-4.1.0.tar.xz
# Sun, 27 Dec 2026 05:44:54 GMT
ENV RUBY_DOWNLOAD_SHA256=8376efd7f7bc01d7ab3af91da06f84eac2116092a06f1d01123eef4c0aba0236
# Sun, 27 Dec 2026 05:44:54 GMT
RUN set -eux; 		apk add --no-cache --virtual .ruby-builddeps 		autoconf 		bzip2 		bzip2-dev 		ca-certificates 		coreutils 		dpkg-dev dpkg 		g++ 		gcc 		gdbm-dev 		glib-dev 		gmp-dev 		libc-dev 		libffi-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		ncurses-dev 		openssl 		openssl-dev 		patch 		procps 		yaml-dev 		zlib-dev 		ruby 		tar 		xz 		yaml-dev 		zlib-dev 	; 		rustArch=; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') rustArch='x86_64-unknown-linux-musl'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/x86_64-unknown-linux-musl/rustup-init'; rustupSha256='e6599a1c7be58a2d8eaca66a80e0dc006d87bbcf780a58b7343d6e14c1605cb2' ;; 		'aarch64') rustArch='aarch64-unknown-linux-musl'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/aarch64-unknown-linux-musl/rustup-init'; rustupSha256='a97c8f56d7462908695348dd8c71ea6740c138ce303715793a690503a94fc9a9' ;; 	esac; 		if [ -n "$rustArch" ]; then 		mkdir -p /tmp/rust; 				wget -O /tmp/rust/rustup-init "$rustupUrl"; 		echo "$rustupSha256 */tmp/rust/rustup-init" | sha256sum --check --strict; 		chmod +x /tmp/rust/rustup-init; 				export RUSTUP_HOME='/tmp/rust/rustup' CARGO_HOME='/tmp/rust/cargo'; 		export PATH="$CARGO_HOME/bin:$PATH"; 		/tmp/rust/rustup-init -y --no-modify-path --profile minimal --default-toolchain '1.91.1' --default-host "$rustArch"; 				rustc --version; 		cargo --version; 	fi; 		wget -O ruby.tar.xz "$RUBY_DOWNLOAD_URL"; 	echo "$RUBY_DOWNLOAD_SHA256 *ruby.tar.xz" | sha256sum --check --strict; 		mkdir -p /usr/src/ruby; 	tar -xJf ruby.tar.xz -C /usr/src/ruby --strip-components=1; 	rm ruby.tar.xz; 		cd /usr/src/ruby; 		sed -ri -e 's/__u(32|64) /uint\1_t /' file.c; 		autoconf; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	export LDFLAGS='-Wl,-z,relro -Wl,-z,now'; 	./configure 		--build="$gnuArch" 		--disable-install-doc 		--enable-shared 		${rustArch:+--enable-yjit} 		${rustArch:+--enable-zjit} 	; 	make -j "$(nproc)"; 	make install; 		rm -rf /tmp/rust; 	runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .ruby-rundeps $runDeps; 	apk del --no-network .ruby-builddeps; 		cd /; 	rm -r /usr/src/ruby; 	if 		apk --no-network list --installed 			| grep -v '^[.]ruby-' 			| grep -i ruby 	; then 		exit 1; 	fi; 	[ "$(command -v ruby)" = '/usr/local/bin/ruby' ]; 	ruby --version; 	gem --version; 	bundle --version # buildkit
# Sun, 27 Dec 2026 05:44:54 GMT
ENV GEM_HOME=/usr/local/bundle
# Sun, 27 Dec 2026 05:44:54 GMT
ENV BUNDLE_SILENCE_ROOT_WARNING=1 BUNDLE_APP_CONFIG=/usr/local/bundle
# Sun, 27 Dec 2026 05:44:54 GMT
ENV PATH=/usr/local/bundle/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sun, 27 Dec 2026 05:44:55 GMT
RUN set -eux; 	mkdir "$GEM_HOME"; 	chmod 1777 "$GEM_HOME" # buildkit
# Sun, 27 Dec 2026 05:44:55 GMT
CMD ["irb"]
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:91339b01872527e790cac0417a36a0bbe2c86bd7714c8f39e79507f43eeb0281`  
		Last Modified: Sun, 27 Dec 2026 05:45:11 GMT  
		Size: 188.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c006944842811d1a2d1b80be5c7ffb16b43135fa7661319cc287b3cf3a1ecbdb`  
		Last Modified: Sun, 27 Dec 2026 05:45:13 GMT  
		Size: 54.0 MB (54049535 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d87d3528fbbd6e701acd6638bdf843b70efe175ef6b6b5a285de72055a4475fc`  
		Last Modified: Sun, 27 Dec 2026 05:45:11 GMT  
		Size: 138.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ruby:4-alpine3.25` - unknown; unknown

```console
$ docker pull ruby@sha256:6d58784dc865c3554955a030b82e773893f443930feba551ca8baf4cbb44ff3f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **232.2 KB (232250 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:060f48a74e81bf3f0463dd8e7845baae08619eb0cd5881168b010b305946d156`

```dockerfile
```

-	Layers:
	-	`sha256:7929b59b95f9b8f0af7e932196071cc07853ff5e1ce2b7bb0745c22aaae8c88f`  
		Last Modified: Sun, 27 Dec 2026 05:45:11 GMT  
		Size: 208.8 KB (208776 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2f93859bd4feabd787b10116ddfe3d7ec625b3201d8f9d9922d4752d22ab37bf`  
		Last Modified: Sun, 27 Dec 2026 05:45:11 GMT  
		Size: 23.5 KB (23474 bytes)  
		MIME: application/vnd.in-toto+json

### `ruby:4-alpine3.25` - linux; 386

```console
$ docker pull ruby@sha256:a529d84fede9810df15dff9b2aa53c780d9926483bfc0ffc73b87ac7a6bd3e80
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **47.7 MB (47740015 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2d944b4f3cc61f9f77b8fcfaaf9e12bc4c67d6438647081ac0a650ed4185edcc`
-	Default Command: `["irb"]`

```dockerfile
# Wed, 16 Dec 2026 01:12:37 GMT
ADD alpine-minirootfs-3.25.1-x86.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:12:37 GMT
CMD ["/bin/sh"]
# Sun, 27 Dec 2026 05:40:59 GMT
RUN set -eux; 	mkdir -p /usr/local/etc; 	echo 'gem: --no-document' >> /usr/local/etc/gemrc # buildkit
# Sun, 27 Dec 2026 05:43:49 GMT
ENV LANG=C.UTF-8
# Sun, 27 Dec 2026 05:43:49 GMT
ENV RUBY_VERSION=4.1.0
# Sun, 27 Dec 2026 05:43:49 GMT
ENV RUBY_DOWNLOAD_URL=https://cache.ruby-lang.org/pub/ruby/4.1/ruby-4.1.0.tar.xz
# Sun, 27 Dec 2026 05:43:49 GMT
ENV RUBY_DOWNLOAD_SHA256=8376efd7f7bc01d7ab3af91da06f84eac2116092a06f1d01123eef4c0aba0236
# Sun, 27 Dec 2026 05:43:49 GMT
RUN set -eux; 		apk add --no-cache --virtual .ruby-builddeps 		autoconf 		bzip2 		bzip2-dev 		ca-certificates 		coreutils 		dpkg-dev dpkg 		g++ 		gcc 		gdbm-dev 		glib-dev 		gmp-dev 		libc-dev 		libffi-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		ncurses-dev 		openssl 		openssl-dev 		patch 		procps 		yaml-dev 		zlib-dev 		ruby 		tar 		xz 		yaml-dev 		zlib-dev 	; 		rustArch=; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') rustArch='x86_64-unknown-linux-musl'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/x86_64-unknown-linux-musl/rustup-init'; rustupSha256='e6599a1c7be58a2d8eaca66a80e0dc006d87bbcf780a58b7343d6e14c1605cb2' ;; 		'aarch64') rustArch='aarch64-unknown-linux-musl'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/aarch64-unknown-linux-musl/rustup-init'; rustupSha256='a97c8f56d7462908695348dd8c71ea6740c138ce303715793a690503a94fc9a9' ;; 	esac; 		if [ -n "$rustArch" ]; then 		mkdir -p /tmp/rust; 				wget -O /tmp/rust/rustup-init "$rustupUrl"; 		echo "$rustupSha256 */tmp/rust/rustup-init" | sha256sum --check --strict; 		chmod +x /tmp/rust/rustup-init; 				export RUSTUP_HOME='/tmp/rust/rustup' CARGO_HOME='/tmp/rust/cargo'; 		export PATH="$CARGO_HOME/bin:$PATH"; 		/tmp/rust/rustup-init -y --no-modify-path --profile minimal --default-toolchain '1.91.1' --default-host "$rustArch"; 				rustc --version; 		cargo --version; 	fi; 		wget -O ruby.tar.xz "$RUBY_DOWNLOAD_URL"; 	echo "$RUBY_DOWNLOAD_SHA256 *ruby.tar.xz" | sha256sum --check --strict; 		mkdir -p /usr/src/ruby; 	tar -xJf ruby.tar.xz -C /usr/src/ruby --strip-components=1; 	rm ruby.tar.xz; 		cd /usr/src/ruby; 		sed -ri -e 's/__u(32|64) /uint\1_t /' file.c; 		autoconf; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	export LDFLAGS='-Wl,-z,relro -Wl,-z,now'; 	./configure 		--build="$gnuArch" 		--disable-install-doc 		--enable-shared 		${rustArch:+--enable-yjit} 		${rustArch:+--enable-zjit} 	; 	make -j "$(nproc)"; 	make install; 		rm -rf /tmp/rust; 	runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .ruby-rundeps $runDeps; 	apk del --no-network .ruby-builddeps; 		cd /; 	rm -r /usr/src/ruby; 	if 		apk --no-network list --installed 			| grep -v '^[.]ruby-' 			| grep -i ruby 	; then 		exit 1; 	fi; 	[ "$(command -v ruby)" = '/usr/local/bin/ruby' ]; 	ruby --version; 	gem --version; 	bundle --version # buildkit
# Sun, 27 Dec 2026 05:43:49 GMT
ENV GEM_HOME=/usr/local/bundle
# Sun, 27 Dec 2026 05:43:49 GMT
ENV BUNDLE_SILENCE_ROOT_WARNING=1 BUNDLE_APP_CONFIG=/usr/local/bundle
# Sun, 27 Dec 2026 05:43:49 GMT
ENV PATH=/usr/local/bundle/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sun, 27 Dec 2026 05:43:49 GMT
RUN set -eux; 	mkdir "$GEM_HOME"; 	chmod 1777 "$GEM_HOME" # buildkit
# Sun, 27 Dec 2026 05:43:49 GMT
CMD ["irb"]
```

-	Layers:
	-	`sha256:8d55b18cae02c445238bb1368423f924a6b74b9e8568a68f85e1f460fa651d67`  
		Last Modified: Wed, 16 Dec 2026 01:12:42 GMT  
		Size: 3.7 MB (3696229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b7261cbf21647a2ebf280f43783160c380c3e690b7b9aa39e0f03f6f33ab2d2`  
		Last Modified: Sun, 27 Dec 2026 05:44:03 GMT  
		Size: 190.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d2e0d7d06361fd722f29ce4d8a974a68443eee5520a80e61b8ff42c57b63d17c`  
		Last Modified: Sun, 27 Dec 2026 05:44:04 GMT  
		Size: 44.0 MB (44043457 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ea7bbf1b0f065c430920d6b5de98036ef9346df602f625f26d9fcf5f32c95202`  
		Last Modified: Sun, 27 Dec 2026 05:44:03 GMT  
		Size: 139.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ruby:4-alpine3.25` - unknown; unknown

```console
$ docker pull ruby@sha256:fa2d02fc2f4c9e64aec5774dd886bac007d2271a856235ff9fc344f0db69ed31
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **229.2 KB (229187 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7f822938b1c6b00d0e7dcb2db2e0abd80110fff341ab83b8a295de878c1ff75d`

```dockerfile
```

-	Layers:
	-	`sha256:c790866e0f3352f7d822ddb25707fb23d87eebd00ef8b26b80c337eb65017ddf`  
		Last Modified: Sun, 27 Dec 2026 05:44:03 GMT  
		Size: 206.0 KB (205951 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a2fb17159a5a744a2739420b8d3aa7f526e4a4679e608d372579498df7ecbd7a`  
		Last Modified: Sun, 27 Dec 2026 05:44:03 GMT  
		Size: 23.2 KB (23236 bytes)  
		MIME: application/vnd.in-toto+json

### `ruby:4-alpine3.25` - linux; ppc64le

```console
$ docker pull ruby@sha256:60ad9f890f02dd17d9dd1f37a5e916437d27da0472b300399199489e4798ca5e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **50.1 MB (50113338 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:84d045d9dc48da06c88c49ea01c0ff9a55e8186e65302e161548d1749660c7e7`
-	Default Command: `["irb"]`

```dockerfile
# Wed, 16 Dec 2026 01:26:28 GMT
ADD alpine-minirootfs-3.25.1-ppc64le.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:26:28 GMT
CMD ["/bin/sh"]
# Sun, 27 Dec 2026 05:50:43 GMT
RUN set -eux; 	mkdir -p /usr/local/etc; 	echo 'gem: --no-document' >> /usr/local/etc/gemrc # buildkit
# Sun, 27 Dec 2026 05:55:34 GMT
ENV LANG=C.UTF-8
# Sun, 27 Dec 2026 05:55:34 GMT
ENV RUBY_VERSION=4.1.0
# Sun, 27 Dec 2026 05:55:34 GMT
ENV RUBY_DOWNLOAD_URL=https://cache.ruby-lang.org/pub/ruby/4.1/ruby-4.1.0.tar.xz
# Sun, 27 Dec 2026 05:55:34 GMT
ENV RUBY_DOWNLOAD_SHA256=8376efd7f7bc01d7ab3af91da06f84eac2116092a06f1d01123eef4c0aba0236
# Sun, 27 Dec 2026 05:55:34 GMT
RUN set -eux; 		apk add --no-cache --virtual .ruby-builddeps 		autoconf 		bzip2 		bzip2-dev 		ca-certificates 		coreutils 		dpkg-dev dpkg 		g++ 		gcc 		gdbm-dev 		glib-dev 		gmp-dev 		libc-dev 		libffi-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		ncurses-dev 		openssl 		openssl-dev 		patch 		procps 		yaml-dev 		zlib-dev 		ruby 		tar 		xz 		yaml-dev 		zlib-dev 	; 		rustArch=; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') rustArch='x86_64-unknown-linux-musl'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/x86_64-unknown-linux-musl/rustup-init'; rustupSha256='e6599a1c7be58a2d8eaca66a80e0dc006d87bbcf780a58b7343d6e14c1605cb2' ;; 		'aarch64') rustArch='aarch64-unknown-linux-musl'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/aarch64-unknown-linux-musl/rustup-init'; rustupSha256='a97c8f56d7462908695348dd8c71ea6740c138ce303715793a690503a94fc9a9' ;; 	esac; 		if [ -n "$rustArch" ]; then 		mkdir -p /tmp/rust; 				wget -O /tmp/rust/rustup-init "$rustupUrl"; 		echo "$rustupSha256 */tmp/rust/rustup-init" | sha256sum --check --strict; 		chmod +x /tmp/rust/rustup-init; 				export RUSTUP_HOME='/tmp/rust/rustup' CARGO_HOME='/tmp/rust/cargo'; 		export PATH="$CARGO_HOME/bin:$PATH"; 		/tmp/rust/rustup-init -y --no-modify-path --profile minimal --default-toolchain '1.91.1' --default-host "$rustArch"; 				rustc --version; 		cargo --version; 	fi; 		wget -O ruby.tar.xz "$RUBY_DOWNLOAD_URL"; 	echo "$RUBY_DOWNLOAD_SHA256 *ruby.tar.xz" | sha256sum --check --strict; 		mkdir -p /usr/src/ruby; 	tar -xJf ruby.tar.xz -C /usr/src/ruby --strip-components=1; 	rm ruby.tar.xz; 		cd /usr/src/ruby; 		sed -ri -e 's/__u(32|64) /uint\1_t /' file.c; 		autoconf; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	export LDFLAGS='-Wl,-z,relro -Wl,-z,now'; 	./configure 		--build="$gnuArch" 		--disable-install-doc 		--enable-shared 		${rustArch:+--enable-yjit} 		${rustArch:+--enable-zjit} 	; 	make -j "$(nproc)"; 	make install; 		rm -rf /tmp/rust; 	runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .ruby-rundeps $runDeps; 	apk del --no-network .ruby-builddeps; 		cd /; 	rm -r /usr/src/ruby; 	if 		apk --no-network list --installed 			| grep -v '^[.]ruby-' 			| grep -i ruby 	; then 		exit 1; 	fi; 	[ "$(command -v ruby)" = '/usr/local/bin/ruby' ]; 	ruby --version; 	gem --version; 	bundle --version # buildkit
# Sun, 27 Dec 2026 05:55:34 GMT
ENV GEM_HOME=/usr/local/bundle
# Sun, 27 Dec 2026 05:55:34 GMT
ENV BUNDLE_SILENCE_ROOT_WARNING=1 BUNDLE_APP_CONFIG=/usr/local/bundle
# Sun, 27 Dec 2026 05:55:34 GMT
ENV PATH=/usr/local/bundle/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sun, 27 Dec 2026 05:55:35 GMT
RUN set -eux; 	mkdir "$GEM_HOME"; 	chmod 1777 "$GEM_HOME" # buildkit
# Sun, 27 Dec 2026 05:55:35 GMT
CMD ["irb"]
```

-	Layers:
	-	`sha256:7d45215827e4f54f84a7b15819e1a0c24cf6f91b8a64460e75da22a804d96ed4`  
		Last Modified: Wed, 16 Dec 2026 01:26:47 GMT  
		Size: 3.8 MB (3838581 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61e2604d005498f2bc69329ebf7db47c4f41f440c6d1a7ab20c6ba9612eb71e2`  
		Last Modified: Sun, 27 Dec 2026 05:56:05 GMT  
		Size: 190.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:250e38ccfd96b3bbc810bc8e30ac2082bdbe746ab8a9812dfd650c1687a9999c`  
		Last Modified: Sun, 27 Dec 2026 05:56:06 GMT  
		Size: 46.3 MB (46274428 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6dcc7c04b9a10144563dbadbad3a1e14344127cc569bd566863c036f6c7008cd`  
		Last Modified: Sun, 27 Dec 2026 05:56:05 GMT  
		Size: 139.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ruby:4-alpine3.25` - unknown; unknown

```console
$ docker pull ruby@sha256:d94a614ea751a85785e69aced78e4ec8c0b686f44e0036dd924147cc7e5da4e6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **228.9 KB (228863 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:acffb2380cee53606ec2d0324df489f90192a867bc8775ef86c201591b83b77b`

```dockerfile
```

-	Layers:
	-	`sha256:20925e3de335c536b04a4fa56c8f08bc7d1a6d2aacf022e6a25e738e531e2da8`  
		Last Modified: Sun, 27 Dec 2026 05:56:05 GMT  
		Size: 205.5 KB (205499 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:96016cd728a336bb17cf397aa0f7ec9e20f9f0f50aa6ab6fdbaa1e249ce8ba24`  
		Last Modified: Sun, 27 Dec 2026 05:56:05 GMT  
		Size: 23.4 KB (23364 bytes)  
		MIME: application/vnd.in-toto+json

### `ruby:4-alpine3.25` - linux; riscv64

```console
$ docker pull ruby@sha256:c8dc85fa359150ea55615ce851f120f477685d8907f7380ac1e8758a463e1d07
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **48.2 MB (48194779 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a9f0a58a71e3889d20f4a0750b91d4c63cdc660b522b207867bda46cfe30c5d7`
-	Default Command: `["irb"]`

```dockerfile
# Wed, 16 Dec 2026 01:38:20 GMT
ADD alpine-minirootfs-3.25.1-riscv64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:38:20 GMT
CMD ["/bin/sh"]
# Fri, 18 Dec 2026 06:28:25 GMT
RUN set -eux; 	mkdir -p /usr/local/etc; 	echo 'gem: --no-document' >> /usr/local/etc/gemrc # buildkit
# Fri, 18 Dec 2026 10:26:03 GMT
ENV LANG=C.UTF-8
# Fri, 18 Dec 2026 10:26:03 GMT
ENV RUBY_VERSION=4.0.10
# Fri, 18 Dec 2026 10:26:03 GMT
ENV RUBY_DOWNLOAD_URL=https://cache.ruby-lang.org/pub/ruby/4.0/ruby-4.0.10.tar.xz
# Fri, 18 Dec 2026 10:26:03 GMT
ENV RUBY_DOWNLOAD_SHA256=1537f7a6003c436546ecab6b48b6e7725a9af2328f45a8af7f42f41c5df90ab8
# Fri, 18 Dec 2026 10:26:03 GMT
RUN set -eux; 		apk add --no-cache --virtual .ruby-builddeps 		autoconf 		bzip2 		bzip2-dev 		ca-certificates 		coreutils 		dpkg-dev dpkg 		g++ 		gcc 		gdbm-dev 		glib-dev 		gmp-dev 		libc-dev 		libffi-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		ncurses-dev 		openssl 		openssl-dev 		patch 		procps 		yaml-dev 		zlib-dev 		ruby 		tar 		xz 		yaml-dev 		zlib-dev 	; 		rustArch=; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') rustArch='x86_64-unknown-linux-musl'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/x86_64-unknown-linux-musl/rustup-init'; rustupSha256='e6599a1c7be58a2d8eaca66a80e0dc006d87bbcf780a58b7343d6e14c1605cb2' ;; 		'aarch64') rustArch='aarch64-unknown-linux-musl'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/aarch64-unknown-linux-musl/rustup-init'; rustupSha256='a97c8f56d7462908695348dd8c71ea6740c138ce303715793a690503a94fc9a9' ;; 	esac; 		if [ -n "$rustArch" ]; then 		mkdir -p /tmp/rust; 				wget -O /tmp/rust/rustup-init "$rustupUrl"; 		echo "$rustupSha256 */tmp/rust/rustup-init" | sha256sum --check --strict; 		chmod +x /tmp/rust/rustup-init; 				export RUSTUP_HOME='/tmp/rust/rustup' CARGO_HOME='/tmp/rust/cargo'; 		export PATH="$CARGO_HOME/bin:$PATH"; 		/tmp/rust/rustup-init -y --no-modify-path --profile minimal --default-toolchain '1.91.1' --default-host "$rustArch"; 				rustc --version; 		cargo --version; 	fi; 		wget -O ruby.tar.xz "$RUBY_DOWNLOAD_URL"; 	echo "$RUBY_DOWNLOAD_SHA256 *ruby.tar.xz" | sha256sum --check --strict; 		mkdir -p /usr/src/ruby; 	tar -xJf ruby.tar.xz -C /usr/src/ruby --strip-components=1; 	rm ruby.tar.xz; 		cd /usr/src/ruby; 		wget -O 'thread-stack-fix.patch' 'https://bugs.ruby-lang.org/attachments/download/7081/0001-thread_pthread.c-make-get_main_stack-portable-on-lin.patch'; 	echo '3ab628a51d92fdf0d2b5835e93564857aea73e0c1de00313864a94a6255cb645 *thread-stack-fix.patch' | sha256sum --check --strict; 	patch -p1 -i thread-stack-fix.patch; 	rm thread-stack-fix.patch; 		autoconf; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	export LDFLAGS='-Wl,-z,relro -Wl,-z,now'; 	./configure 		--build="$gnuArch" 		--disable-install-doc 		--enable-shared 		${rustArch:+--enable-yjit} 		${rustArch:+--enable-zjit} 	; 	make -j "$(nproc)"; 	make install; 		rm -rf /tmp/rust; 	runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .ruby-rundeps $runDeps; 	apk del --no-network .ruby-builddeps; 		cd /; 	rm -r /usr/src/ruby; 	if 		apk --no-network list --installed 			| grep -v '^[.]ruby-' 			| grep -i ruby 	; then 		exit 1; 	fi; 	[ "$(command -v ruby)" = '/usr/local/bin/ruby' ]; 	ruby --version; 	gem --version; 	bundle --version # buildkit
# Fri, 18 Dec 2026 10:26:03 GMT
ENV GEM_HOME=/usr/local/bundle
# Fri, 18 Dec 2026 10:26:03 GMT
ENV BUNDLE_SILENCE_ROOT_WARNING=1 BUNDLE_APP_CONFIG=/usr/local/bundle
# Fri, 18 Dec 2026 10:26:03 GMT
ENV PATH=/usr/local/bundle/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 18 Dec 2026 10:26:04 GMT
RUN set -eux; 	mkdir "$GEM_HOME"; 	chmod 1777 "$GEM_HOME" # buildkit
# Fri, 18 Dec 2026 10:26:04 GMT
CMD ["irb"]
```

-	Layers:
	-	`sha256:b3ef933f454808f8384f7f8545aaaa8c27a19fbf1669cb69fcc6d314c5eb0d64`  
		Last Modified: Wed, 16 Dec 2026 01:38:50 GMT  
		Size: 3.6 MB (3599252 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:56141a0c6d00600d1206477a78126ad8991623110a540847b093671b3bd03146`  
		Last Modified: Fri, 18 Dec 2026 07:53:52 GMT  
		Size: 189.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3f7c382bc941bc36fc660d64c929bba931b1485b3137eb0f51b82dc82540d612`  
		Last Modified: Fri, 18 Dec 2026 10:29:07 GMT  
		Size: 44.6 MB (44595199 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:867e17916539af6264ed63fee2cd792c11c3f857ecdfecbbb91c2203a5f226d5`  
		Last Modified: Fri, 18 Dec 2026 10:29:00 GMT  
		Size: 139.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ruby:4-alpine3.25` - unknown; unknown

```console
$ docker pull ruby@sha256:d370633ddf267944af1f32d194d97de43903542be2b5fef0488c37fb9ff8219c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **232.7 KB (232696 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6084845d78a3b7aa7276cb75fa1e1be2348279d0518da7edaa335db90e1537c2`

```dockerfile
```

-	Layers:
	-	`sha256:c7b31452893dcf53ed6e6d9ffd44eec2eba152674ab54b152117ab3c0c3f2c82`  
		Last Modified: Fri, 18 Dec 2026 10:29:00 GMT  
		Size: 208.2 KB (208156 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fab86f2f13c5f4e0deda94ce1d51679a604067279cc1a5f6449602e8597c5c00`  
		Last Modified: Fri, 18 Dec 2026 10:29:00 GMT  
		Size: 24.5 KB (24540 bytes)  
		MIME: application/vnd.in-toto+json

### `ruby:4-alpine3.25` - linux; s390x

```console
$ docker pull ruby@sha256:0585db0557ad469a6c8f7c7e44a4244539d9a290e173e3814edc3b6f138267c4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **49.5 MB (49532324 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a9fa62b93dfcea723b57149d19447bc9ba8a28a9b088e7ec75a4e895319dfe5f`
-	Default Command: `["irb"]`

```dockerfile
# Wed, 16 Dec 2026 02:15:35 GMT
ADD alpine-minirootfs-3.25.1-s390x.tar.gz / # buildkit
# Wed, 16 Dec 2026 02:15:35 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 05:05:17 GMT
RUN set -eux; 	mkdir -p /usr/local/etc; 	echo 'gem: --no-document' >> /usr/local/etc/gemrc # buildkit
# Sun, 27 Dec 2026 05:42:10 GMT
ENV LANG=C.UTF-8
# Sun, 27 Dec 2026 05:42:10 GMT
ENV RUBY_VERSION=4.1.0
# Sun, 27 Dec 2026 05:42:10 GMT
ENV RUBY_DOWNLOAD_URL=https://cache.ruby-lang.org/pub/ruby/4.1/ruby-4.1.0.tar.xz
# Sun, 27 Dec 2026 05:42:10 GMT
ENV RUBY_DOWNLOAD_SHA256=8376efd7f7bc01d7ab3af91da06f84eac2116092a06f1d01123eef4c0aba0236
# Sun, 27 Dec 2026 05:42:10 GMT
RUN set -eux; 		apk add --no-cache --virtual .ruby-builddeps 		autoconf 		bzip2 		bzip2-dev 		ca-certificates 		coreutils 		dpkg-dev dpkg 		g++ 		gcc 		gdbm-dev 		glib-dev 		gmp-dev 		libc-dev 		libffi-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		ncurses-dev 		openssl 		openssl-dev 		patch 		procps 		yaml-dev 		zlib-dev 		ruby 		tar 		xz 		yaml-dev 		zlib-dev 	; 		rustArch=; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') rustArch='x86_64-unknown-linux-musl'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/x86_64-unknown-linux-musl/rustup-init'; rustupSha256='e6599a1c7be58a2d8eaca66a80e0dc006d87bbcf780a58b7343d6e14c1605cb2' ;; 		'aarch64') rustArch='aarch64-unknown-linux-musl'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/aarch64-unknown-linux-musl/rustup-init'; rustupSha256='a97c8f56d7462908695348dd8c71ea6740c138ce303715793a690503a94fc9a9' ;; 	esac; 		if [ -n "$rustArch" ]; then 		mkdir -p /tmp/rust; 				wget -O /tmp/rust/rustup-init "$rustupUrl"; 		echo "$rustupSha256 */tmp/rust/rustup-init" | sha256sum --check --strict; 		chmod +x /tmp/rust/rustup-init; 				export RUSTUP_HOME='/tmp/rust/rustup' CARGO_HOME='/tmp/rust/cargo'; 		export PATH="$CARGO_HOME/bin:$PATH"; 		/tmp/rust/rustup-init -y --no-modify-path --profile minimal --default-toolchain '1.91.1' --default-host "$rustArch"; 				rustc --version; 		cargo --version; 	fi; 		wget -O ruby.tar.xz "$RUBY_DOWNLOAD_URL"; 	echo "$RUBY_DOWNLOAD_SHA256 *ruby.tar.xz" | sha256sum --check --strict; 		mkdir -p /usr/src/ruby; 	tar -xJf ruby.tar.xz -C /usr/src/ruby --strip-components=1; 	rm ruby.tar.xz; 		cd /usr/src/ruby; 		sed -ri -e 's/__u(32|64) /uint\1_t /' file.c; 		autoconf; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	export LDFLAGS='-Wl,-z,relro -Wl,-z,now'; 	./configure 		--build="$gnuArch" 		--disable-install-doc 		--enable-shared 		${rustArch:+--enable-yjit} 		${rustArch:+--enable-zjit} 	; 	make -j "$(nproc)"; 	make install; 		rm -rf /tmp/rust; 	runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .ruby-rundeps $runDeps; 	apk del --no-network .ruby-builddeps; 		cd /; 	rm -r /usr/src/ruby; 	if 		apk --no-network list --installed 			| grep -v '^[.]ruby-' 			| grep -i ruby 	; then 		exit 1; 	fi; 	[ "$(command -v ruby)" = '/usr/local/bin/ruby' ]; 	ruby --version; 	gem --version; 	bundle --version # buildkit
# Sun, 27 Dec 2026 05:42:10 GMT
ENV GEM_HOME=/usr/local/bundle
# Sun, 27 Dec 2026 05:42:10 GMT
ENV BUNDLE_SILENCE_ROOT_WARNING=1 BUNDLE_APP_CONFIG=/usr/local/bundle
# Sun, 27 Dec 2026 05:42:10 GMT
ENV PATH=/usr/local/bundle/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sun, 27 Dec 2026 05:42:10 GMT
RUN set -eux; 	mkdir "$GEM_HOME"; 	chmod 1777 "$GEM_HOME" # buildkit
# Sun, 27 Dec 2026 05:42:10 GMT
CMD ["irb"]
```

-	Layers:
	-	`sha256:15783d4c87e5d41f0ea054b413517fb28d6f042d5ac99a8bc085e8977891c600`  
		Last Modified: Wed, 16 Dec 2026 02:15:54 GMT  
		Size: 3.7 MB (3733046 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8648ff10882ce0a0e873c16503174cb8ef81599a4475de1f984d0cd23b5d6657`  
		Last Modified: Wed, 16 Dec 2026 05:08:37 GMT  
		Size: 189.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d550f814bff9d68039222838ced93000dcc65cd42fca1354a519e28c6f82f2ca`  
		Last Modified: Sun, 27 Dec 2026 05:42:33 GMT  
		Size: 45.8 MB (45798952 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6f2857f2dd200e73ba1362336631aaa4d06cd7bbab8eae0e7d32d65309814ca`  
		Last Modified: Sun, 27 Dec 2026 05:42:32 GMT  
		Size: 137.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ruby:4-alpine3.25` - unknown; unknown

```console
$ docker pull ruby@sha256:b06a929611cf70ec58a1c467abad9cb7d0bd558f52de6774c9ee3436461fc77c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **228.7 KB (228685 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:433aaa2a774105527e1e480bd7b891bea5de3bfbc14a2726893509219dee8ec5`

```dockerfile
```

-	Layers:
	-	`sha256:11459d4914d1562bc2d60840493636efdce816e98ea402d5e585275281fd8871`  
		Last Modified: Sun, 27 Dec 2026 05:42:32 GMT  
		Size: 205.4 KB (205393 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:683e78941d8bfe681b9952a5003a3715aff10be3a0f74ae8b8bdb0a101836809`  
		Last Modified: Sun, 27 Dec 2026 05:42:32 GMT  
		Size: 23.3 KB (23292 bytes)  
		MIME: application/vnd.in-toto+json
