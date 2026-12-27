## `ruby:4-alpine3.24`

```console
$ docker pull ruby@sha256:5d6c9fe9fd6b50cd17ce5f5db132287a9c3b520da6aa4786db5d36596fbae312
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

### `ruby:4-alpine3.24` - linux; amd64

```console
$ docker pull ruby@sha256:1be3f1bc616e62634632f41aa86f718b479cb4d80b192d24a79b8554b83b7150
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **60.9 MB (60892626 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:989a0a5a02682a352aee782ff4e72d6f41ba117276a117cf44b7c82fa9303138`
-	Default Command: `["irb"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Sun, 27 Dec 2026 05:43:18 GMT
RUN set -eux; 	mkdir -p /usr/local/etc; 	echo 'gem: --no-document' >> /usr/local/etc/gemrc # buildkit
# Sun, 27 Dec 2026 05:46:35 GMT
ENV LANG=C.UTF-8
# Sun, 27 Dec 2026 05:46:35 GMT
ENV RUBY_VERSION=4.1.0
# Sun, 27 Dec 2026 05:46:35 GMT
ENV RUBY_DOWNLOAD_URL=https://cache.ruby-lang.org/pub/ruby/4.1/ruby-4.1.0.tar.xz
# Sun, 27 Dec 2026 05:46:35 GMT
ENV RUBY_DOWNLOAD_SHA256=8376efd7f7bc01d7ab3af91da06f84eac2116092a06f1d01123eef4c0aba0236
# Sun, 27 Dec 2026 05:46:35 GMT
RUN set -eux; 		apk add --no-cache --virtual .ruby-builddeps 		autoconf 		bzip2 		bzip2-dev 		ca-certificates 		coreutils 		dpkg-dev dpkg 		g++ 		gcc 		gdbm-dev 		glib-dev 		gmp-dev 		libc-dev 		libffi-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		ncurses-dev 		openssl 		openssl-dev 		patch 		procps 		yaml-dev 		zlib-dev 		ruby 		tar 		xz 		yaml-dev 		zlib-dev 	; 		rustArch=; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') rustArch='x86_64-unknown-linux-musl'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/x86_64-unknown-linux-musl/rustup-init'; rustupSha256='e6599a1c7be58a2d8eaca66a80e0dc006d87bbcf780a58b7343d6e14c1605cb2' ;; 		'aarch64') rustArch='aarch64-unknown-linux-musl'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/aarch64-unknown-linux-musl/rustup-init'; rustupSha256='a97c8f56d7462908695348dd8c71ea6740c138ce303715793a690503a94fc9a9' ;; 	esac; 		if [ -n "$rustArch" ]; then 		mkdir -p /tmp/rust; 				wget -O /tmp/rust/rustup-init "$rustupUrl"; 		echo "$rustupSha256 */tmp/rust/rustup-init" | sha256sum --check --strict; 		chmod +x /tmp/rust/rustup-init; 				export RUSTUP_HOME='/tmp/rust/rustup' CARGO_HOME='/tmp/rust/cargo'; 		export PATH="$CARGO_HOME/bin:$PATH"; 		/tmp/rust/rustup-init -y --no-modify-path --profile minimal --default-toolchain '1.91.1' --default-host "$rustArch"; 				rustc --version; 		cargo --version; 	fi; 		wget -O ruby.tar.xz "$RUBY_DOWNLOAD_URL"; 	echo "$RUBY_DOWNLOAD_SHA256 *ruby.tar.xz" | sha256sum --check --strict; 		mkdir -p /usr/src/ruby; 	tar -xJf ruby.tar.xz -C /usr/src/ruby --strip-components=1; 	rm ruby.tar.xz; 		cd /usr/src/ruby; 		sed -ri -e 's/__u(32|64) /uint\1_t /' file.c; 		autoconf; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	export LDFLAGS='-Wl,-z,relro -Wl,-z,now'; 	./configure 		--build="$gnuArch" 		--disable-install-doc 		--enable-shared 		${rustArch:+--enable-yjit} 		${rustArch:+--enable-zjit} 	; 	make -j "$(nproc)"; 	make install; 		rm -rf /tmp/rust; 	runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .ruby-rundeps $runDeps; 	apk del --no-network .ruby-builddeps; 		cd /; 	rm -r /usr/src/ruby; 	if 		apk --no-network list --installed 			| grep -v '^[.]ruby-' 			| grep -i ruby 	; then 		exit 1; 	fi; 	[ "$(command -v ruby)" = '/usr/local/bin/ruby' ]; 	ruby --version; 	gem --version; 	bundle --version # buildkit
# Sun, 27 Dec 2026 05:46:35 GMT
ENV GEM_HOME=/usr/local/bundle
# Sun, 27 Dec 2026 05:46:35 GMT
ENV BUNDLE_SILENCE_ROOT_WARNING=1 BUNDLE_APP_CONFIG=/usr/local/bundle
# Sun, 27 Dec 2026 05:46:35 GMT
ENV PATH=/usr/local/bundle/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sun, 27 Dec 2026 05:46:35 GMT
RUN set -eux; 	mkdir "$GEM_HOME"; 	chmod 1777 "$GEM_HOME" # buildkit
# Sun, 27 Dec 2026 05:46:35 GMT
CMD ["irb"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:49588ea548877d9eae37191740cf75f986f42dcea9a7d6cdf7ed105bc9e225c8`  
		Last Modified: Sun, 27 Dec 2026 05:46:49 GMT  
		Size: 191.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:945627c4ce0934af78c421b434dfa231bb9c01d6c04eb32854f7f81d6424474e`  
		Last Modified: Sun, 27 Dec 2026 05:46:51 GMT  
		Size: 57.0 MB (57038624 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:279ad98c33afcd25fb5055cc9206a859221d7e057c310c94fa0ba3af76504493`  
		Last Modified: Sun, 27 Dec 2026 05:46:49 GMT  
		Size: 138.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ruby:4-alpine3.24` - unknown; unknown

```console
$ docker pull ruby@sha256:c0e5a12b9e6329cef4b5a9cc9fda2bebed655182c49d5ee88989fe2083a9e93b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **230.2 KB (230188 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d91cc8cbfcc9d4cbee191acc994ff7519d105429bead8bca2d565553f3d96540`

```dockerfile
```

-	Layers:
	-	`sha256:824a6ea84150a1c2baa8970a0eb93e19d74125f52e0a6e7408f90f0d37956390`  
		Last Modified: Sun, 27 Dec 2026 05:46:50 GMT  
		Size: 208.1 KB (208096 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:45231c5d78b6b10bd044f04ac0f4f93d3b0a9cd49d7eb28828d4c412ca8fb744`  
		Last Modified: Sun, 27 Dec 2026 05:46:49 GMT  
		Size: 22.1 KB (22092 bytes)  
		MIME: application/vnd.in-toto+json

### `ruby:4-alpine3.24` - linux; arm variant v6

```console
$ docker pull ruby@sha256:12300f8ac695ade88004d0968f7d2147ad9611ad6ecee7832187e1fdb7973a4b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **50.0 MB (49980818 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eab457608a79b1ac73f5e4c4f94404318ade7f54dae964dad1131a676505fff7`
-	Default Command: `["irb"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:33 GMT
ADD alpine-minirootfs-3.24.4-armhf.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:33 GMT
CMD ["/bin/sh"]
# Sun, 27 Dec 2026 05:41:19 GMT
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
	-	`sha256:bbbd9a2247710d6d877faf0dc146019901aef9271f5acb2dfc6fd59a9f3d0916`  
		Last Modified: Thu, 05 Nov 2026 18:00:37 GMT  
		Size: 3.6 MB (3558401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d2ad9c36dfa2de2aeb5b5415f1dd420208c9159107efeef45c9b73811bcf75ef`  
		Last Modified: Sun, 27 Dec 2026 05:44:57 GMT  
		Size: 192.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bcb7b4f90ded15107c6bfca67b0f38f396ec73b4442064422e020aa599ffd541`  
		Last Modified: Sun, 27 Dec 2026 05:44:58 GMT  
		Size: 46.4 MB (46422085 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9192b1f99700949e68d1f8ebc0b0c519f28d39efa99b900e2b9f9afe9ff18f35`  
		Last Modified: Sun, 27 Dec 2026 05:44:57 GMT  
		Size: 140.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ruby:4-alpine3.24` - unknown; unknown

```console
$ docker pull ruby@sha256:18e3ae27fd33c61f0e52af816efdb771b96d1b08f0baa1a0ce36cf3dd3e1cffb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **22.0 KB (21982 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2d3bb27f0a3b42d7d2ce583e6a88344910c03f48f089d92821900a39abdb4e0f`

```dockerfile
```

-	Layers:
	-	`sha256:af3bd1016fff113961aaf018895d6126860f7ed90b8dc38acb6c0ae3ebfa2b23`  
		Last Modified: Sun, 27 Dec 2026 05:44:57 GMT  
		Size: 22.0 KB (21982 bytes)  
		MIME: application/vnd.in-toto+json

### `ruby:4-alpine3.24` - linux; arm variant v7

```console
$ docker pull ruby@sha256:c04836fc18d8dc384cfbc1f8fb7fb895732fd10b88654ccab9f0f3e888339150
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **49.4 MB (49383920 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b4b73e7b089874d1903601345ade35dde6504027d3809dfaf57f24700dd81e97`
-	Default Command: `["irb"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:33 GMT
ADD alpine-minirootfs-3.24.4-armv7.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:33 GMT
CMD ["/bin/sh"]
# Sun, 27 Dec 2026 05:42:45 GMT
RUN set -eux; 	mkdir -p /usr/local/etc; 	echo 'gem: --no-document' >> /usr/local/etc/gemrc # buildkit
# Sun, 27 Dec 2026 05:46:03 GMT
ENV LANG=C.UTF-8
# Sun, 27 Dec 2026 05:46:03 GMT
ENV RUBY_VERSION=4.1.0
# Sun, 27 Dec 2026 05:46:03 GMT
ENV RUBY_DOWNLOAD_URL=https://cache.ruby-lang.org/pub/ruby/4.1/ruby-4.1.0.tar.xz
# Sun, 27 Dec 2026 05:46:03 GMT
ENV RUBY_DOWNLOAD_SHA256=8376efd7f7bc01d7ab3af91da06f84eac2116092a06f1d01123eef4c0aba0236
# Sun, 27 Dec 2026 05:46:03 GMT
RUN set -eux; 		apk add --no-cache --virtual .ruby-builddeps 		autoconf 		bzip2 		bzip2-dev 		ca-certificates 		coreutils 		dpkg-dev dpkg 		g++ 		gcc 		gdbm-dev 		glib-dev 		gmp-dev 		libc-dev 		libffi-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		ncurses-dev 		openssl 		openssl-dev 		patch 		procps 		yaml-dev 		zlib-dev 		ruby 		tar 		xz 		yaml-dev 		zlib-dev 	; 		rustArch=; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') rustArch='x86_64-unknown-linux-musl'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/x86_64-unknown-linux-musl/rustup-init'; rustupSha256='e6599a1c7be58a2d8eaca66a80e0dc006d87bbcf780a58b7343d6e14c1605cb2' ;; 		'aarch64') rustArch='aarch64-unknown-linux-musl'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/aarch64-unknown-linux-musl/rustup-init'; rustupSha256='a97c8f56d7462908695348dd8c71ea6740c138ce303715793a690503a94fc9a9' ;; 	esac; 		if [ -n "$rustArch" ]; then 		mkdir -p /tmp/rust; 				wget -O /tmp/rust/rustup-init "$rustupUrl"; 		echo "$rustupSha256 */tmp/rust/rustup-init" | sha256sum --check --strict; 		chmod +x /tmp/rust/rustup-init; 				export RUSTUP_HOME='/tmp/rust/rustup' CARGO_HOME='/tmp/rust/cargo'; 		export PATH="$CARGO_HOME/bin:$PATH"; 		/tmp/rust/rustup-init -y --no-modify-path --profile minimal --default-toolchain '1.91.1' --default-host "$rustArch"; 				rustc --version; 		cargo --version; 	fi; 		wget -O ruby.tar.xz "$RUBY_DOWNLOAD_URL"; 	echo "$RUBY_DOWNLOAD_SHA256 *ruby.tar.xz" | sha256sum --check --strict; 		mkdir -p /usr/src/ruby; 	tar -xJf ruby.tar.xz -C /usr/src/ruby --strip-components=1; 	rm ruby.tar.xz; 		cd /usr/src/ruby; 		sed -ri -e 's/__u(32|64) /uint\1_t /' file.c; 		autoconf; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	export LDFLAGS='-Wl,-z,relro -Wl,-z,now'; 	./configure 		--build="$gnuArch" 		--disable-install-doc 		--enable-shared 		${rustArch:+--enable-yjit} 		${rustArch:+--enable-zjit} 	; 	make -j "$(nproc)"; 	make install; 		rm -rf /tmp/rust; 	runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .ruby-rundeps $runDeps; 	apk del --no-network .ruby-builddeps; 		cd /; 	rm -r /usr/src/ruby; 	if 		apk --no-network list --installed 			| grep -v '^[.]ruby-' 			| grep -i ruby 	; then 		exit 1; 	fi; 	[ "$(command -v ruby)" = '/usr/local/bin/ruby' ]; 	ruby --version; 	gem --version; 	bundle --version # buildkit
# Sun, 27 Dec 2026 05:46:03 GMT
ENV GEM_HOME=/usr/local/bundle
# Sun, 27 Dec 2026 05:46:03 GMT
ENV BUNDLE_SILENCE_ROOT_WARNING=1 BUNDLE_APP_CONFIG=/usr/local/bundle
# Sun, 27 Dec 2026 05:46:03 GMT
ENV PATH=/usr/local/bundle/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sun, 27 Dec 2026 05:46:03 GMT
RUN set -eux; 	mkdir "$GEM_HOME"; 	chmod 1777 "$GEM_HOME" # buildkit
# Sun, 27 Dec 2026 05:46:03 GMT
CMD ["irb"]
```

-	Layers:
	-	`sha256:65a28aac190acedef9641ef1fe0a534d87761f771c07944b54d40fcab2536913`  
		Last Modified: Thu, 05 Nov 2026 18:00:41 GMT  
		Size: 3.3 MB (3267733 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7bcd5ef0b28e8307465262d6d5f6b83ac4ca27d56418a802e5ec785ae59e751d`  
		Last Modified: Sun, 27 Dec 2026 05:46:18 GMT  
		Size: 191.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6d79e7a875f0f32bc251c4c806e02369a2f6b3eddd2a90ae6ca2f2b300a47cf2`  
		Last Modified: Sun, 27 Dec 2026 05:46:19 GMT  
		Size: 46.1 MB (46115858 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:69c3f73e8d56fe810f22e1e99a3c436d7e6f7e169b6339b2344f2317118bc4cf`  
		Last Modified: Sun, 27 Dec 2026 05:46:18 GMT  
		Size: 138.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ruby:4-alpine3.24` - unknown; unknown

```console
$ docker pull ruby@sha256:367d3d397066052c3653cfa984528b9c63d5a1f58f3c7fee36fbd028e5c346bb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **229.7 KB (229655 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b6d190b0cd8393a66c05e04062adfd6a35df2b0734f8547698fa33b209b9d7dd`

```dockerfile
```

-	Layers:
	-	`sha256:d0fcc8f49669ae149ed69d5ae5dec9ae0772c56057d1d146e078344b46365e47`  
		Last Modified: Sun, 27 Dec 2026 05:46:18 GMT  
		Size: 207.5 KB (207457 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c123c98caa3819aca65cc28f83a718655a561d2ddd149870fb7cacb0cb7af742`  
		Last Modified: Sun, 27 Dec 2026 05:46:18 GMT  
		Size: 22.2 KB (22198 bytes)  
		MIME: application/vnd.in-toto+json

### `ruby:4-alpine3.24` - linux; arm64 variant v8

```console
$ docker pull ruby@sha256:819fde59a6ddc2a6314a8b66d1b5a4f4dd75f68a23fa5b038afa868e7988206f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **61.1 MB (61075786 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:163d07da2b88e12dfe282ff5534918863ae1e79df8683d6529d8fb97bec41b6b`
-	Default Command: `["irb"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Sun, 27 Dec 2026 05:41:14 GMT
RUN set -eux; 	mkdir -p /usr/local/etc; 	echo 'gem: --no-document' >> /usr/local/etc/gemrc # buildkit
# Sun, 27 Dec 2026 05:45:07 GMT
ENV LANG=C.UTF-8
# Sun, 27 Dec 2026 05:45:07 GMT
ENV RUBY_VERSION=4.1.0
# Sun, 27 Dec 2026 05:45:07 GMT
ENV RUBY_DOWNLOAD_URL=https://cache.ruby-lang.org/pub/ruby/4.1/ruby-4.1.0.tar.xz
# Sun, 27 Dec 2026 05:45:07 GMT
ENV RUBY_DOWNLOAD_SHA256=8376efd7f7bc01d7ab3af91da06f84eac2116092a06f1d01123eef4c0aba0236
# Sun, 27 Dec 2026 05:45:07 GMT
RUN set -eux; 		apk add --no-cache --virtual .ruby-builddeps 		autoconf 		bzip2 		bzip2-dev 		ca-certificates 		coreutils 		dpkg-dev dpkg 		g++ 		gcc 		gdbm-dev 		glib-dev 		gmp-dev 		libc-dev 		libffi-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		ncurses-dev 		openssl 		openssl-dev 		patch 		procps 		yaml-dev 		zlib-dev 		ruby 		tar 		xz 		yaml-dev 		zlib-dev 	; 		rustArch=; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') rustArch='x86_64-unknown-linux-musl'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/x86_64-unknown-linux-musl/rustup-init'; rustupSha256='e6599a1c7be58a2d8eaca66a80e0dc006d87bbcf780a58b7343d6e14c1605cb2' ;; 		'aarch64') rustArch='aarch64-unknown-linux-musl'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/aarch64-unknown-linux-musl/rustup-init'; rustupSha256='a97c8f56d7462908695348dd8c71ea6740c138ce303715793a690503a94fc9a9' ;; 	esac; 		if [ -n "$rustArch" ]; then 		mkdir -p /tmp/rust; 				wget -O /tmp/rust/rustup-init "$rustupUrl"; 		echo "$rustupSha256 */tmp/rust/rustup-init" | sha256sum --check --strict; 		chmod +x /tmp/rust/rustup-init; 				export RUSTUP_HOME='/tmp/rust/rustup' CARGO_HOME='/tmp/rust/cargo'; 		export PATH="$CARGO_HOME/bin:$PATH"; 		/tmp/rust/rustup-init -y --no-modify-path --profile minimal --default-toolchain '1.91.1' --default-host "$rustArch"; 				rustc --version; 		cargo --version; 	fi; 		wget -O ruby.tar.xz "$RUBY_DOWNLOAD_URL"; 	echo "$RUBY_DOWNLOAD_SHA256 *ruby.tar.xz" | sha256sum --check --strict; 		mkdir -p /usr/src/ruby; 	tar -xJf ruby.tar.xz -C /usr/src/ruby --strip-components=1; 	rm ruby.tar.xz; 		cd /usr/src/ruby; 		sed -ri -e 's/__u(32|64) /uint\1_t /' file.c; 		autoconf; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	export LDFLAGS='-Wl,-z,relro -Wl,-z,now'; 	./configure 		--build="$gnuArch" 		--disable-install-doc 		--enable-shared 		${rustArch:+--enable-yjit} 		${rustArch:+--enable-zjit} 	; 	make -j "$(nproc)"; 	make install; 		rm -rf /tmp/rust; 	runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .ruby-rundeps $runDeps; 	apk del --no-network .ruby-builddeps; 		cd /; 	rm -r /usr/src/ruby; 	if 		apk --no-network list --installed 			| grep -v '^[.]ruby-' 			| grep -i ruby 	; then 		exit 1; 	fi; 	[ "$(command -v ruby)" = '/usr/local/bin/ruby' ]; 	ruby --version; 	gem --version; 	bundle --version # buildkit
# Sun, 27 Dec 2026 05:45:07 GMT
ENV GEM_HOME=/usr/local/bundle
# Sun, 27 Dec 2026 05:45:07 GMT
ENV BUNDLE_SILENCE_ROOT_WARNING=1 BUNDLE_APP_CONFIG=/usr/local/bundle
# Sun, 27 Dec 2026 05:45:07 GMT
ENV PATH=/usr/local/bundle/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sun, 27 Dec 2026 05:45:07 GMT
RUN set -eux; 	mkdir "$GEM_HOME"; 	chmod 1777 "$GEM_HOME" # buildkit
# Sun, 27 Dec 2026 05:45:07 GMT
CMD ["irb"]
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b3a8095a37c422d4724f6cfa3f6ff77a8816509dc9e0756496a6b764e0d0fc02`  
		Last Modified: Sun, 27 Dec 2026 05:45:24 GMT  
		Size: 191.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:889de8ab99c4d2425a9056211eba1eb07bedcd9d087bf5fe68bfc09de32f37b6`  
		Last Modified: Sun, 27 Dec 2026 05:45:25 GMT  
		Size: 56.9 MB (56884860 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef876f93c7cc9f85a7d268eaf110d89376510acce9e879a2606f2137d01c8332`  
		Last Modified: Sun, 27 Dec 2026 05:45:23 GMT  
		Size: 140.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ruby:4-alpine3.24` - unknown; unknown

```console
$ docker pull ruby@sha256:00205e5aeb7faa3eaef4c2d8cc692e73e5f024599f2dbfd9894309c23631e1ce
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **229.8 KB (229753 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ea75314ff538c568fe233a4728c9ed38018013649ee52f8b25d9ed87331dea35`

```dockerfile
```

-	Layers:
	-	`sha256:fde5ad3fdf4e34aaace1a74121c943f9405a62d861e4b5910b210abf0a5f9bb5`  
		Last Modified: Sun, 27 Dec 2026 05:45:24 GMT  
		Size: 207.5 KB (207527 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1d96130911ab020ba800a8a09125415945800e28cebdfd946256576062705af9`  
		Last Modified: Sun, 27 Dec 2026 05:45:23 GMT  
		Size: 22.2 KB (22226 bytes)  
		MIME: application/vnd.in-toto+json

### `ruby:4-alpine3.24` - linux; 386

```console
$ docker pull ruby@sha256:b50a2b2c59f1bb52431bba1e5deb74ab7257901de1163888e13756882b3b508e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **50.1 MB (50059639 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:539676873e5f14cd2ae6404bf7468d0171a1442f4a75feca5993acc6f6c846a5`
-	Default Command: `["irb"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:36 GMT
ADD alpine-minirootfs-3.24.4-x86.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:36 GMT
CMD ["/bin/sh"]
# Sun, 27 Dec 2026 05:43:19 GMT
RUN set -eux; 	mkdir -p /usr/local/etc; 	echo 'gem: --no-document' >> /usr/local/etc/gemrc # buildkit
# Sun, 27 Dec 2026 05:46:05 GMT
ENV LANG=C.UTF-8
# Sun, 27 Dec 2026 05:46:05 GMT
ENV RUBY_VERSION=4.1.0
# Sun, 27 Dec 2026 05:46:05 GMT
ENV RUBY_DOWNLOAD_URL=https://cache.ruby-lang.org/pub/ruby/4.1/ruby-4.1.0.tar.xz
# Sun, 27 Dec 2026 05:46:05 GMT
ENV RUBY_DOWNLOAD_SHA256=8376efd7f7bc01d7ab3af91da06f84eac2116092a06f1d01123eef4c0aba0236
# Sun, 27 Dec 2026 05:46:05 GMT
RUN set -eux; 		apk add --no-cache --virtual .ruby-builddeps 		autoconf 		bzip2 		bzip2-dev 		ca-certificates 		coreutils 		dpkg-dev dpkg 		g++ 		gcc 		gdbm-dev 		glib-dev 		gmp-dev 		libc-dev 		libffi-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		ncurses-dev 		openssl 		openssl-dev 		patch 		procps 		yaml-dev 		zlib-dev 		ruby 		tar 		xz 		yaml-dev 		zlib-dev 	; 		rustArch=; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') rustArch='x86_64-unknown-linux-musl'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/x86_64-unknown-linux-musl/rustup-init'; rustupSha256='e6599a1c7be58a2d8eaca66a80e0dc006d87bbcf780a58b7343d6e14c1605cb2' ;; 		'aarch64') rustArch='aarch64-unknown-linux-musl'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/aarch64-unknown-linux-musl/rustup-init'; rustupSha256='a97c8f56d7462908695348dd8c71ea6740c138ce303715793a690503a94fc9a9' ;; 	esac; 		if [ -n "$rustArch" ]; then 		mkdir -p /tmp/rust; 				wget -O /tmp/rust/rustup-init "$rustupUrl"; 		echo "$rustupSha256 */tmp/rust/rustup-init" | sha256sum --check --strict; 		chmod +x /tmp/rust/rustup-init; 				export RUSTUP_HOME='/tmp/rust/rustup' CARGO_HOME='/tmp/rust/cargo'; 		export PATH="$CARGO_HOME/bin:$PATH"; 		/tmp/rust/rustup-init -y --no-modify-path --profile minimal --default-toolchain '1.91.1' --default-host "$rustArch"; 				rustc --version; 		cargo --version; 	fi; 		wget -O ruby.tar.xz "$RUBY_DOWNLOAD_URL"; 	echo "$RUBY_DOWNLOAD_SHA256 *ruby.tar.xz" | sha256sum --check --strict; 		mkdir -p /usr/src/ruby; 	tar -xJf ruby.tar.xz -C /usr/src/ruby --strip-components=1; 	rm ruby.tar.xz; 		cd /usr/src/ruby; 		sed -ri -e 's/__u(32|64) /uint\1_t /' file.c; 		autoconf; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	export LDFLAGS='-Wl,-z,relro -Wl,-z,now'; 	./configure 		--build="$gnuArch" 		--disable-install-doc 		--enable-shared 		${rustArch:+--enable-yjit} 		${rustArch:+--enable-zjit} 	; 	make -j "$(nproc)"; 	make install; 		rm -rf /tmp/rust; 	runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .ruby-rundeps $runDeps; 	apk del --no-network .ruby-builddeps; 		cd /; 	rm -r /usr/src/ruby; 	if 		apk --no-network list --installed 			| grep -v '^[.]ruby-' 			| grep -i ruby 	; then 		exit 1; 	fi; 	[ "$(command -v ruby)" = '/usr/local/bin/ruby' ]; 	ruby --version; 	gem --version; 	bundle --version # buildkit
# Sun, 27 Dec 2026 05:46:05 GMT
ENV GEM_HOME=/usr/local/bundle
# Sun, 27 Dec 2026 05:46:05 GMT
ENV BUNDLE_SILENCE_ROOT_WARNING=1 BUNDLE_APP_CONFIG=/usr/local/bundle
# Sun, 27 Dec 2026 05:46:05 GMT
ENV PATH=/usr/local/bundle/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sun, 27 Dec 2026 05:46:05 GMT
RUN set -eux; 	mkdir "$GEM_HOME"; 	chmod 1777 "$GEM_HOME" # buildkit
# Sun, 27 Dec 2026 05:46:05 GMT
CMD ["irb"]
```

-	Layers:
	-	`sha256:06411751d8457a2918efa7465118355ef368f933fb66e52d872db258f1e92e7e`  
		Last Modified: Thu, 05 Nov 2026 18:00:44 GMT  
		Size: 3.7 MB (3680361 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cf50f57253c1c39bfbac3722c17eab33874fd9200be227fcee30de8f1abfd48f`  
		Last Modified: Sun, 27 Dec 2026 05:46:19 GMT  
		Size: 191.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3dd6f928dcfbb54025ef52b506680bc9e1f0870ec9bdec1e27f3870d7c9c874d`  
		Last Modified: Sun, 27 Dec 2026 05:46:20 GMT  
		Size: 46.4 MB (46378950 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bc90355149c9ca810cb5cc879c6730188147ea25499920626efe76c6e89a3849`  
		Last Modified: Sun, 27 Dec 2026 05:46:19 GMT  
		Size: 137.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ruby:4-alpine3.24` - unknown; unknown

```console
$ docker pull ruby@sha256:8548657e1b6e8fa41557eb0fddb1223c5e2161484eeb303b150d1f3fb8101b66
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **226.8 KB (226825 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b939a6eb3a2122707654b20b9a9960374cad95e65df655bf773c409286b91a48`

```dockerfile
```

-	Layers:
	-	`sha256:73a90362a73b8b9de6a5c90c9f747298d96056a5d1de476048a1cb19e3c0bb00`  
		Last Modified: Sun, 27 Dec 2026 05:46:19 GMT  
		Size: 204.8 KB (204770 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6e74cd5fd5103868c2bb9d0619b51d6f24fbb3973c1bfaa195b2ee8f7d11220d`  
		Last Modified: Sun, 27 Dec 2026 05:46:19 GMT  
		Size: 22.1 KB (22055 bytes)  
		MIME: application/vnd.in-toto+json

### `ruby:4-alpine3.24` - linux; ppc64le

```console
$ docker pull ruby@sha256:703fe0ff61e8fe2f90d0eb56114115b2a86d5c8cce8e2b4bfe7536f7f42ad3f6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **52.5 MB (52507098 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2f0200cf6c3f6f3de6f4112eb55f106b93b677c5ea8517188fef60710ef719e5`
-	Default Command: `["irb"]`

```dockerfile
# Thu, 05 Nov 2026 20:43:48 GMT
ADD alpine-minirootfs-3.24.4-ppc64le.tar.gz / # buildkit
# Thu, 05 Nov 2026 20:43:48 GMT
CMD ["/bin/sh"]
# Sun, 27 Dec 2026 05:51:22 GMT
RUN set -eux; 	mkdir -p /usr/local/etc; 	echo 'gem: --no-document' >> /usr/local/etc/gemrc # buildkit
# Sun, 27 Dec 2026 05:56:29 GMT
ENV LANG=C.UTF-8
# Sun, 27 Dec 2026 05:56:29 GMT
ENV RUBY_VERSION=4.1.0
# Sun, 27 Dec 2026 05:56:29 GMT
ENV RUBY_DOWNLOAD_URL=https://cache.ruby-lang.org/pub/ruby/4.1/ruby-4.1.0.tar.xz
# Sun, 27 Dec 2026 05:56:29 GMT
ENV RUBY_DOWNLOAD_SHA256=8376efd7f7bc01d7ab3af91da06f84eac2116092a06f1d01123eef4c0aba0236
# Sun, 27 Dec 2026 05:56:29 GMT
RUN set -eux; 		apk add --no-cache --virtual .ruby-builddeps 		autoconf 		bzip2 		bzip2-dev 		ca-certificates 		coreutils 		dpkg-dev dpkg 		g++ 		gcc 		gdbm-dev 		glib-dev 		gmp-dev 		libc-dev 		libffi-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		ncurses-dev 		openssl 		openssl-dev 		patch 		procps 		yaml-dev 		zlib-dev 		ruby 		tar 		xz 		yaml-dev 		zlib-dev 	; 		rustArch=; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') rustArch='x86_64-unknown-linux-musl'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/x86_64-unknown-linux-musl/rustup-init'; rustupSha256='e6599a1c7be58a2d8eaca66a80e0dc006d87bbcf780a58b7343d6e14c1605cb2' ;; 		'aarch64') rustArch='aarch64-unknown-linux-musl'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/aarch64-unknown-linux-musl/rustup-init'; rustupSha256='a97c8f56d7462908695348dd8c71ea6740c138ce303715793a690503a94fc9a9' ;; 	esac; 		if [ -n "$rustArch" ]; then 		mkdir -p /tmp/rust; 				wget -O /tmp/rust/rustup-init "$rustupUrl"; 		echo "$rustupSha256 */tmp/rust/rustup-init" | sha256sum --check --strict; 		chmod +x /tmp/rust/rustup-init; 				export RUSTUP_HOME='/tmp/rust/rustup' CARGO_HOME='/tmp/rust/cargo'; 		export PATH="$CARGO_HOME/bin:$PATH"; 		/tmp/rust/rustup-init -y --no-modify-path --profile minimal --default-toolchain '1.91.1' --default-host "$rustArch"; 				rustc --version; 		cargo --version; 	fi; 		wget -O ruby.tar.xz "$RUBY_DOWNLOAD_URL"; 	echo "$RUBY_DOWNLOAD_SHA256 *ruby.tar.xz" | sha256sum --check --strict; 		mkdir -p /usr/src/ruby; 	tar -xJf ruby.tar.xz -C /usr/src/ruby --strip-components=1; 	rm ruby.tar.xz; 		cd /usr/src/ruby; 		sed -ri -e 's/__u(32|64) /uint\1_t /' file.c; 		autoconf; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	export LDFLAGS='-Wl,-z,relro -Wl,-z,now'; 	./configure 		--build="$gnuArch" 		--disable-install-doc 		--enable-shared 		${rustArch:+--enable-yjit} 		${rustArch:+--enable-zjit} 	; 	make -j "$(nproc)"; 	make install; 		rm -rf /tmp/rust; 	runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .ruby-rundeps $runDeps; 	apk del --no-network .ruby-builddeps; 		cd /; 	rm -r /usr/src/ruby; 	if 		apk --no-network list --installed 			| grep -v '^[.]ruby-' 			| grep -i ruby 	; then 		exit 1; 	fi; 	[ "$(command -v ruby)" = '/usr/local/bin/ruby' ]; 	ruby --version; 	gem --version; 	bundle --version # buildkit
# Sun, 27 Dec 2026 05:56:29 GMT
ENV GEM_HOME=/usr/local/bundle
# Sun, 27 Dec 2026 05:56:29 GMT
ENV BUNDLE_SILENCE_ROOT_WARNING=1 BUNDLE_APP_CONFIG=/usr/local/bundle
# Sun, 27 Dec 2026 05:56:29 GMT
ENV PATH=/usr/local/bundle/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sun, 27 Dec 2026 05:56:29 GMT
RUN set -eux; 	mkdir "$GEM_HOME"; 	chmod 1777 "$GEM_HOME" # buildkit
# Sun, 27 Dec 2026 05:56:29 GMT
CMD ["irb"]
```

-	Layers:
	-	`sha256:63173c91ecfa1a1b450c7163702444fba0c00b8e569a0f194cae56e03a995608`  
		Last Modified: Thu, 05 Nov 2026 20:43:59 GMT  
		Size: 3.8 MB (3821920 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f13bb05b77dd1e0594d357f36706ab486e921bb701e6ff955accf78d1033b7fc`  
		Last Modified: Sun, 27 Dec 2026 05:57:00 GMT  
		Size: 191.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:703fd4ad3b414ba455c6f3b30117bf4b814ff51c7bc00278f2c9626103283a6e`  
		Last Modified: Sun, 27 Dec 2026 05:57:01 GMT  
		Size: 48.7 MB (48684849 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:40cfd6be5ac22c3d4f372dcce536a40567ea74514bb115b205875293e3a8fdc3`  
		Last Modified: Sun, 27 Dec 2026 05:57:00 GMT  
		Size: 138.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ruby:4-alpine3.24` - unknown; unknown

```console
$ docker pull ruby@sha256:81bb4ca2946136b57485dace67827291c02350e191a9fca903a0db2ce8519ccd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **226.4 KB (226414 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ae71e2b62643aa0765a93b5cf918cbd9f4a7c52718ae3fceebc4347c8b49731f`

```dockerfile
```

-	Layers:
	-	`sha256:b5e10095ccfa5e8eb7c37ac2ca15cd4caa9a8d7184f96e2ec22807c05b10f638`  
		Last Modified: Sun, 27 Dec 2026 05:57:00 GMT  
		Size: 204.3 KB (204274 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:914f3b23c428df2bbcb01dbb219e8a868982286eed7694025f2376acae91b349`  
		Last Modified: Sun, 27 Dec 2026 05:57:00 GMT  
		Size: 22.1 KB (22140 bytes)  
		MIME: application/vnd.in-toto+json

### `ruby:4-alpine3.24` - linux; riscv64

```console
$ docker pull ruby@sha256:9bdff0f7d45faec0c51c018526826b30c72de4bd8e21a5a475db04223f53ae09
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **50.4 MB (50365542 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:65319dc757a1da6eb3477624f3b8a70c300ee8f30c9c69dbe3b40609f486407f`
-	Default Command: `["irb"]`

```dockerfile
# Sun, 08 Nov 2026 12:33:46 GMT
ADD alpine-minirootfs-3.24.4-riscv64.tar.gz / # buildkit
# Sun, 08 Nov 2026 12:33:46 GMT
CMD ["/bin/sh"]
# Thu, 12 Nov 2026 14:26:56 GMT
RUN set -eux; 	mkdir -p /usr/local/etc; 	echo 'gem: --no-document' >> /usr/local/etc/gemrc # buildkit
# Sun, 22 Nov 2026 08:17:32 GMT
ENV LANG=C.UTF-8
# Sun, 22 Nov 2026 08:17:32 GMT
ENV RUBY_VERSION=4.0.10
# Sun, 22 Nov 2026 08:17:32 GMT
ENV RUBY_DOWNLOAD_URL=https://cache.ruby-lang.org/pub/ruby/4.0/ruby-4.0.10.tar.xz
# Sun, 22 Nov 2026 08:17:32 GMT
ENV RUBY_DOWNLOAD_SHA256=1537f7a6003c436546ecab6b48b6e7725a9af2328f45a8af7f42f41c5df90ab8
# Sun, 22 Nov 2026 08:17:32 GMT
RUN set -eux; 		apk add --no-cache --virtual .ruby-builddeps 		autoconf 		bzip2 		bzip2-dev 		ca-certificates 		coreutils 		dpkg-dev dpkg 		g++ 		gcc 		gdbm-dev 		glib-dev 		gmp-dev 		libc-dev 		libffi-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		ncurses-dev 		openssl 		openssl-dev 		patch 		procps 		yaml-dev 		zlib-dev 		ruby 		tar 		xz 		yaml-dev 		zlib-dev 	; 		rustArch=; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') rustArch='x86_64-unknown-linux-musl'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/x86_64-unknown-linux-musl/rustup-init'; rustupSha256='e6599a1c7be58a2d8eaca66a80e0dc006d87bbcf780a58b7343d6e14c1605cb2' ;; 		'aarch64') rustArch='aarch64-unknown-linux-musl'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/aarch64-unknown-linux-musl/rustup-init'; rustupSha256='a97c8f56d7462908695348dd8c71ea6740c138ce303715793a690503a94fc9a9' ;; 	esac; 		if [ -n "$rustArch" ]; then 		mkdir -p /tmp/rust; 				wget -O /tmp/rust/rustup-init "$rustupUrl"; 		echo "$rustupSha256 */tmp/rust/rustup-init" | sha256sum --check --strict; 		chmod +x /tmp/rust/rustup-init; 				export RUSTUP_HOME='/tmp/rust/rustup' CARGO_HOME='/tmp/rust/cargo'; 		export PATH="$CARGO_HOME/bin:$PATH"; 		/tmp/rust/rustup-init -y --no-modify-path --profile minimal --default-toolchain '1.91.1' --default-host "$rustArch"; 				rustc --version; 		cargo --version; 	fi; 		wget -O ruby.tar.xz "$RUBY_DOWNLOAD_URL"; 	echo "$RUBY_DOWNLOAD_SHA256 *ruby.tar.xz" | sha256sum --check --strict; 		mkdir -p /usr/src/ruby; 	tar -xJf ruby.tar.xz -C /usr/src/ruby --strip-components=1; 	rm ruby.tar.xz; 		cd /usr/src/ruby; 		wget -O 'thread-stack-fix.patch' 'https://bugs.ruby-lang.org/attachments/download/7081/0001-thread_pthread.c-make-get_main_stack-portable-on-lin.patch'; 	echo '3ab628a51d92fdf0d2b5835e93564857aea73e0c1de00313864a94a6255cb645 *thread-stack-fix.patch' | sha256sum --check --strict; 	patch -p1 -i thread-stack-fix.patch; 	rm thread-stack-fix.patch; 		autoconf; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	export LDFLAGS='-Wl,-z,relro -Wl,-z,now'; 	./configure 		--build="$gnuArch" 		--disable-install-doc 		--enable-shared 		${rustArch:+--enable-yjit} 		${rustArch:+--enable-zjit} 	; 	make -j "$(nproc)"; 	make install; 		rm -rf /tmp/rust; 	runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .ruby-rundeps $runDeps; 	apk del --no-network .ruby-builddeps; 		cd /; 	rm -r /usr/src/ruby; 	if 		apk --no-network list --installed 			| grep -v '^[.]ruby-' 			| grep -i ruby 	; then 		exit 1; 	fi; 	[ "$(command -v ruby)" = '/usr/local/bin/ruby' ]; 	ruby --version; 	gem --version; 	bundle --version # buildkit
# Sun, 22 Nov 2026 08:17:32 GMT
ENV GEM_HOME=/usr/local/bundle
# Sun, 22 Nov 2026 08:17:32 GMT
ENV BUNDLE_SILENCE_ROOT_WARNING=1 BUNDLE_APP_CONFIG=/usr/local/bundle
# Sun, 22 Nov 2026 08:17:32 GMT
ENV PATH=/usr/local/bundle/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sun, 22 Nov 2026 08:17:33 GMT
RUN set -eux; 	mkdir "$GEM_HOME"; 	chmod 1777 "$GEM_HOME" # buildkit
# Sun, 22 Nov 2026 08:17:33 GMT
CMD ["irb"]
```

-	Layers:
	-	`sha256:248497acdc975d47d1d576f068cfa311688b2fc870a859b6631b3538b043c70e`  
		Last Modified: Sun, 08 Nov 2026 12:34:20 GMT  
		Size: 3.6 MB (3580610 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:57f74e7e0ef2cf7143cf9f9225646346a5065803c1a254f439ea43c4a8b52cce`  
		Last Modified: Thu, 12 Nov 2026 15:48:23 GMT  
		Size: 190.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd8b0ad1b89d62f6ef15cebd7e75d23511b0c8f8334dc5c894cfeaf5a5bccefe`  
		Last Modified: Sun, 22 Nov 2026 08:19:08 GMT  
		Size: 46.8 MB (46784603 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d362192d40ade905b6e98df4072b2d21e96ac685d6c8069b2b7c363952271ee`  
		Last Modified: Sun, 22 Nov 2026 08:19:00 GMT  
		Size: 139.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ruby:4-alpine3.24` - unknown; unknown

```console
$ docker pull ruby@sha256:9c595e21f47f1472bb3a280635a2e033dd7393377dedd83a1c9fa978d6ce0864
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **223.7 KB (223726 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b26bba429d6f7c33a9ff1029e38b794485dac68b009228e3fccc8e204b593217`

```dockerfile
```

-	Layers:
	-	`sha256:881fbf7060376735a47a8150dace034b0d99d5c6fd42d7521103bb14d283fe92`  
		Last Modified: Sun, 22 Nov 2026 08:19:00 GMT  
		Size: 199.2 KB (199186 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:276c3490e02a65835003bd2dd5827cfa786f97b91c6f1290d1c46979561ef759`  
		Last Modified: Sun, 22 Nov 2026 08:19:00 GMT  
		Size: 24.5 KB (24540 bytes)  
		MIME: application/vnd.in-toto+json

### `ruby:4-alpine3.24` - linux; s390x

```console
$ docker pull ruby@sha256:936942e59d0bf7789eb67892466f51c0039b2fee6e9dd58b493c8ce73b5cf479
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **51.8 MB (51828235 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3b298ebb1d0318eaf5729d6904878abd9ee2ffc6365e9c63fc7d8bb6447bf43e`
-	Default Command: `["irb"]`

```dockerfile
# Thu, 05 Nov 2026 17:59:34 GMT
ADD alpine-minirootfs-3.24.4-s390x.tar.gz / # buildkit
# Thu, 05 Nov 2026 17:59:34 GMT
CMD ["/bin/sh"]
# Sun, 27 Dec 2026 05:38:39 GMT
RUN set -eux; 	mkdir -p /usr/local/etc; 	echo 'gem: --no-document' >> /usr/local/etc/gemrc # buildkit
# Sun, 27 Dec 2026 05:42:22 GMT
ENV LANG=C.UTF-8
# Sun, 27 Dec 2026 05:42:22 GMT
ENV RUBY_VERSION=4.1.0
# Sun, 27 Dec 2026 05:42:22 GMT
ENV RUBY_DOWNLOAD_URL=https://cache.ruby-lang.org/pub/ruby/4.1/ruby-4.1.0.tar.xz
# Sun, 27 Dec 2026 05:42:22 GMT
ENV RUBY_DOWNLOAD_SHA256=8376efd7f7bc01d7ab3af91da06f84eac2116092a06f1d01123eef4c0aba0236
# Sun, 27 Dec 2026 05:42:22 GMT
RUN set -eux; 		apk add --no-cache --virtual .ruby-builddeps 		autoconf 		bzip2 		bzip2-dev 		ca-certificates 		coreutils 		dpkg-dev dpkg 		g++ 		gcc 		gdbm-dev 		glib-dev 		gmp-dev 		libc-dev 		libffi-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		ncurses-dev 		openssl 		openssl-dev 		patch 		procps 		yaml-dev 		zlib-dev 		ruby 		tar 		xz 		yaml-dev 		zlib-dev 	; 		rustArch=; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') rustArch='x86_64-unknown-linux-musl'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/x86_64-unknown-linux-musl/rustup-init'; rustupSha256='e6599a1c7be58a2d8eaca66a80e0dc006d87bbcf780a58b7343d6e14c1605cb2' ;; 		'aarch64') rustArch='aarch64-unknown-linux-musl'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/aarch64-unknown-linux-musl/rustup-init'; rustupSha256='a97c8f56d7462908695348dd8c71ea6740c138ce303715793a690503a94fc9a9' ;; 	esac; 		if [ -n "$rustArch" ]; then 		mkdir -p /tmp/rust; 				wget -O /tmp/rust/rustup-init "$rustupUrl"; 		echo "$rustupSha256 */tmp/rust/rustup-init" | sha256sum --check --strict; 		chmod +x /tmp/rust/rustup-init; 				export RUSTUP_HOME='/tmp/rust/rustup' CARGO_HOME='/tmp/rust/cargo'; 		export PATH="$CARGO_HOME/bin:$PATH"; 		/tmp/rust/rustup-init -y --no-modify-path --profile minimal --default-toolchain '1.91.1' --default-host "$rustArch"; 				rustc --version; 		cargo --version; 	fi; 		wget -O ruby.tar.xz "$RUBY_DOWNLOAD_URL"; 	echo "$RUBY_DOWNLOAD_SHA256 *ruby.tar.xz" | sha256sum --check --strict; 		mkdir -p /usr/src/ruby; 	tar -xJf ruby.tar.xz -C /usr/src/ruby --strip-components=1; 	rm ruby.tar.xz; 		cd /usr/src/ruby; 		sed -ri -e 's/__u(32|64) /uint\1_t /' file.c; 		autoconf; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	export LDFLAGS='-Wl,-z,relro -Wl,-z,now'; 	./configure 		--build="$gnuArch" 		--disable-install-doc 		--enable-shared 		${rustArch:+--enable-yjit} 		${rustArch:+--enable-zjit} 	; 	make -j "$(nproc)"; 	make install; 		rm -rf /tmp/rust; 	runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .ruby-rundeps $runDeps; 	apk del --no-network .ruby-builddeps; 		cd /; 	rm -r /usr/src/ruby; 	if 		apk --no-network list --installed 			| grep -v '^[.]ruby-' 			| grep -i ruby 	; then 		exit 1; 	fi; 	[ "$(command -v ruby)" = '/usr/local/bin/ruby' ]; 	ruby --version; 	gem --version; 	bundle --version # buildkit
# Sun, 27 Dec 2026 05:42:22 GMT
ENV GEM_HOME=/usr/local/bundle
# Sun, 27 Dec 2026 05:42:22 GMT
ENV BUNDLE_SILENCE_ROOT_WARNING=1 BUNDLE_APP_CONFIG=/usr/local/bundle
# Sun, 27 Dec 2026 05:42:22 GMT
ENV PATH=/usr/local/bundle/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sun, 27 Dec 2026 05:42:22 GMT
RUN set -eux; 	mkdir "$GEM_HOME"; 	chmod 1777 "$GEM_HOME" # buildkit
# Sun, 27 Dec 2026 05:42:22 GMT
CMD ["irb"]
```

-	Layers:
	-	`sha256:f6c87f14eed8192c7e7f03f26f84cfe5203d90e32c61d885929f4567d4731497`  
		Last Modified: Thu, 05 Nov 2026 17:59:43 GMT  
		Size: 3.7 MB (3720670 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:629575d71815c477ed87c0a68422d3be6e734d23ffaaf947c1c75ee1ef58464f`  
		Last Modified: Sun, 27 Dec 2026 05:42:43 GMT  
		Size: 190.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8d7cf047a737935ed4ee4cbb665dd7bb43f2bc38002f0e418540df807421cf0f`  
		Last Modified: Sun, 27 Dec 2026 05:42:44 GMT  
		Size: 48.1 MB (48107235 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fdf2ba9bef0444b55f0617cdc89115aa411582f2875868e1094aa2fb96bc2fb2`  
		Last Modified: Sun, 27 Dec 2026 05:42:43 GMT  
		Size: 140.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ruby:4-alpine3.24` - unknown; unknown

```console
$ docker pull ruby@sha256:f9493229dc84e7e3ea147e14d7b53095e7d96af8e25cc2738bae76b6b0141a97
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **226.3 KB (226283 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:68a1f38e2371f1e52e3f3ceee018c30526c5883d203d8992dd78ab826176820c`

```dockerfile
```

-	Layers:
	-	`sha256:10e7016b907a1489dfac5c02726ea617133ce375e1aa917a9a3e4728c117f612`  
		Last Modified: Sun, 27 Dec 2026 05:42:43 GMT  
		Size: 204.2 KB (204192 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8277662c0e22dfcb669cefff6526e2e4299aa9f757750228f0ebe7436b778819`  
		Last Modified: Sun, 27 Dec 2026 05:42:43 GMT  
		Size: 22.1 KB (22091 bytes)  
		MIME: application/vnd.in-toto+json
