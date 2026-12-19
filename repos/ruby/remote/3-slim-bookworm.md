## `ruby:3-slim-bookworm`

```console
$ docker pull ruby@sha256:84aa63c61772b4824a8ad209b5b1c788c612f4dcceeace6ab7bab5e7a7354ed2
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 10
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `ruby:3-slim-bookworm` - linux; amd64

```console
$ docker pull ruby@sha256:1e3e02386a5fddcc6fc1f87299d6267643e9d3d46720a5481b7fe26979f1d94d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **73.2 MB (73150495 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1909540133c1fb2c5f3f6fe3fbac40f447b4e04835b0b6310eba2425c1bdda46`
-	Default Command: `["irb"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:02:33 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:02:33 GMT
RUN set -eux; 	mkdir -p /usr/local/etc; 	echo 'gem: --no-document' >> /usr/local/etc/gemrc # buildkit
# Sat, 19 Dec 2026 03:08:05 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 03:08:05 GMT
ENV RUBY_VERSION=3.4.13
# Sat, 19 Dec 2026 03:08:05 GMT
ENV RUBY_DOWNLOAD_URL=https://cache.ruby-lang.org/pub/ruby/3.4/ruby-3.4.13.tar.xz
# Sat, 19 Dec 2026 03:08:05 GMT
ENV RUBY_DOWNLOAD_SHA256=6474dff9c02ea685fc44877a4807a27366bf109b176dad182108bb8c96d09589
# Sat, 19 Dec 2026 03:08:05 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		dpkg-dev 		libgdbm-dev 		ruby 		autoconf 		bzip2 		g++ 		gcc 		libbz2-dev 		libffi-dev 		libgdbm-compat-dev 		libglib2.0-dev 		libgmp-dev 		libncurses-dev 		libssl-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		wget 		xz-utils 		zlib1g-dev 	; 		rustArch=; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		'amd64') rustArch='x86_64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/x86_64-unknown-linux-gnu/rustup-init'; rustupSha256='20a06e644b0d9bd2fbdbfd52d42540bdde820ea7df86e92e533c073da0cdd43c' ;; 		'arm64') rustArch='aarch64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/aarch64-unknown-linux-gnu/rustup-init'; rustupSha256='e3853c5a252fca15252d07cb23a1bdd9377a8c6f3efa01531109281ae47f841c' ;; 	esac; 		if [ -n "$rustArch" ]; then 		mkdir -p /tmp/rust; 				wget -O /tmp/rust/rustup-init "$rustupUrl"; 		echo "$rustupSha256 */tmp/rust/rustup-init" | sha256sum --check --strict; 		chmod +x /tmp/rust/rustup-init; 				export RUSTUP_HOME='/tmp/rust/rustup' CARGO_HOME='/tmp/rust/cargo'; 		export PATH="$CARGO_HOME/bin:$PATH"; 		/tmp/rust/rustup-init -y --no-modify-path --profile minimal --default-toolchain '1.91.1' --default-host "$rustArch"; 				rustc --version; 		cargo --version; 	fi; 		wget -O ruby.tar.xz "$RUBY_DOWNLOAD_URL"; 	echo "$RUBY_DOWNLOAD_SHA256 *ruby.tar.xz" | sha256sum --check --strict; 		mkdir -p /usr/src/ruby; 	tar -xJf ruby.tar.xz -C /usr/src/ruby --strip-components=1; 	rm ruby.tar.xz; 		cd /usr/src/ruby; 		autoconf; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	export LDFLAGS='-Wl,-z,relro -Wl,-z,now'; 	./configure 		--build="$gnuArch" 		--disable-install-doc 		--enable-shared 		${rustArch:+--enable-yjit} 	; 	make -j "$(nproc)"; 	make install; 		rm -rf /tmp/rust; 	apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		cd /; 	rm -r /usr/src/ruby; 	if dpkg -l | grep -i ruby; then exit 1; fi; 	[ "$(command -v ruby)" = '/usr/local/bin/ruby' ]; 	ruby --version; 	gem --version; 	bundle --version # buildkit
# Sat, 19 Dec 2026 03:08:05 GMT
ENV GEM_HOME=/usr/local/bundle
# Sat, 19 Dec 2026 03:08:05 GMT
ENV BUNDLE_SILENCE_ROOT_WARNING=1 BUNDLE_APP_CONFIG=/usr/local/bundle
# Sat, 19 Dec 2026 03:08:05 GMT
ENV PATH=/usr/local/bundle/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:08:05 GMT
RUN set -eux; 	mkdir "$GEM_HOME"; 	chmod 1777 "$GEM_HOME" # buildkit
# Sat, 19 Dec 2026 03:08:05 GMT
CMD ["irb"]
```

-	Layers:
	-	`sha256:4f533ded413922a274cb1da49863b31e97ccade8007d1238b7644a7534bc3200`  
		Last Modified: Sat, 19 Dec 2026 01:16:14 GMT  
		Size: 28.3 MB (28253783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dfd3e07af13c9b25b6a7d967e5cbef81e5168f0a25b24cb15a3a7c2bd4613412`  
		Last Modified: Sat, 19 Dec 2026 03:05:38 GMT  
		Size: 3.3 MB (3330132 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:88f161d66ab8fe39b2b8c72ace6f30e545f3e6d5a09f843f695dbca97c2312d5`  
		Last Modified: Sat, 19 Dec 2026 03:05:38 GMT  
		Size: 189.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:527604d006b6d76cf89766e5c3570d33bcb32a8861156e898f493ac9832065bc`  
		Last Modified: Sat, 19 Dec 2026 03:08:20 GMT  
		Size: 41.6 MB (41566249 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d5f39e293a36c078f25a9c1b2e0705c75131cb98dbf49bd22ebf563ded60f6e7`  
		Last Modified: Sat, 19 Dec 2026 03:08:19 GMT  
		Size: 142.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ruby:3-slim-bookworm` - unknown; unknown

```console
$ docker pull ruby@sha256:bbc77e7ed6ddc3519788c7c2a63e95c42eee7bab6c871f01f215d835e21e04c6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2639210 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cfc71992e4afa8ddaab529e9a68be5dd5dbfe4dc0c5012234c5911c19e03f883`

```dockerfile
```

-	Layers:
	-	`sha256:13c4561318303ded60920e6494824abfeafae11a3feecf3d94398464022d76f8`  
		Last Modified: Sat, 19 Dec 2026 03:08:19 GMT  
		Size: 2.6 MB (2615733 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:920cf626448d10cf63dd10432f87fee6b20588cb9ecf3dcebdc1dc1f35c122c2`  
		Last Modified: Sat, 19 Dec 2026 03:08:19 GMT  
		Size: 23.5 KB (23477 bytes)  
		MIME: application/vnd.in-toto+json

### `ruby:3-slim-bookworm` - linux; arm variant v7

```console
$ docker pull ruby@sha256:3e1da2f16a85a5c11e2c2c3e19e6db8552270161a8de572513844527a37d9bf7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **63.8 MB (63838015 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:297b043d22b638171f40273b425b53c004ffb8218700280be1b963534224d343`
-	Default Command: `["irb"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:47:19 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:47:19 GMT
RUN set -eux; 	mkdir -p /usr/local/etc; 	echo 'gem: --no-document' >> /usr/local/etc/gemrc # buildkit
# Sat, 19 Dec 2026 03:56:39 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 03:56:39 GMT
ENV RUBY_VERSION=3.4.13
# Sat, 19 Dec 2026 03:56:39 GMT
ENV RUBY_DOWNLOAD_URL=https://cache.ruby-lang.org/pub/ruby/3.4/ruby-3.4.13.tar.xz
# Sat, 19 Dec 2026 03:56:39 GMT
ENV RUBY_DOWNLOAD_SHA256=6474dff9c02ea685fc44877a4807a27366bf109b176dad182108bb8c96d09589
# Sat, 19 Dec 2026 03:56:39 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		dpkg-dev 		libgdbm-dev 		ruby 		autoconf 		bzip2 		g++ 		gcc 		libbz2-dev 		libffi-dev 		libgdbm-compat-dev 		libglib2.0-dev 		libgmp-dev 		libncurses-dev 		libssl-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		wget 		xz-utils 		zlib1g-dev 	; 		rustArch=; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		'amd64') rustArch='x86_64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/x86_64-unknown-linux-gnu/rustup-init'; rustupSha256='20a06e644b0d9bd2fbdbfd52d42540bdde820ea7df86e92e533c073da0cdd43c' ;; 		'arm64') rustArch='aarch64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/aarch64-unknown-linux-gnu/rustup-init'; rustupSha256='e3853c5a252fca15252d07cb23a1bdd9377a8c6f3efa01531109281ae47f841c' ;; 	esac; 		if [ -n "$rustArch" ]; then 		mkdir -p /tmp/rust; 				wget -O /tmp/rust/rustup-init "$rustupUrl"; 		echo "$rustupSha256 */tmp/rust/rustup-init" | sha256sum --check --strict; 		chmod +x /tmp/rust/rustup-init; 				export RUSTUP_HOME='/tmp/rust/rustup' CARGO_HOME='/tmp/rust/cargo'; 		export PATH="$CARGO_HOME/bin:$PATH"; 		/tmp/rust/rustup-init -y --no-modify-path --profile minimal --default-toolchain '1.91.1' --default-host "$rustArch"; 				rustc --version; 		cargo --version; 	fi; 		wget -O ruby.tar.xz "$RUBY_DOWNLOAD_URL"; 	echo "$RUBY_DOWNLOAD_SHA256 *ruby.tar.xz" | sha256sum --check --strict; 		mkdir -p /usr/src/ruby; 	tar -xJf ruby.tar.xz -C /usr/src/ruby --strip-components=1; 	rm ruby.tar.xz; 		cd /usr/src/ruby; 		autoconf; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	export LDFLAGS='-Wl,-z,relro -Wl,-z,now'; 	./configure 		--build="$gnuArch" 		--disable-install-doc 		--enable-shared 		${rustArch:+--enable-yjit} 	; 	make -j "$(nproc)"; 	make install; 		rm -rf /tmp/rust; 	apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		cd /; 	rm -r /usr/src/ruby; 	if dpkg -l | grep -i ruby; then exit 1; fi; 	[ "$(command -v ruby)" = '/usr/local/bin/ruby' ]; 	ruby --version; 	gem --version; 	bundle --version # buildkit
# Sat, 19 Dec 2026 03:56:39 GMT
ENV GEM_HOME=/usr/local/bundle
# Sat, 19 Dec 2026 03:56:39 GMT
ENV BUNDLE_SILENCE_ROOT_WARNING=1 BUNDLE_APP_CONFIG=/usr/local/bundle
# Sat, 19 Dec 2026 03:56:39 GMT
ENV PATH=/usr/local/bundle/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:56:40 GMT
RUN set -eux; 	mkdir "$GEM_HOME"; 	chmod 1777 "$GEM_HOME" # buildkit
# Sat, 19 Dec 2026 03:56:40 GMT
CMD ["irb"]
```

-	Layers:
	-	`sha256:a126e0a0ce2b104ead657bb5f53a33d62e864479a04749d8b19c47b0d5aaceb9`  
		Last Modified: Sat, 19 Dec 2026 01:15:04 GMT  
		Size: 24.0 MB (23965348 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4ea9e83476e1cacff45e1dbc5442d19c471e30a2ba267d5bdd52b18f25344960`  
		Last Modified: Sat, 19 Dec 2026 03:50:54 GMT  
		Size: 2.7 MB (2736628 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fbd7817465eec2254f713d25675d9a4140c7e1e9c51d2efb5c5611d3ea8c2d01`  
		Last Modified: Sat, 19 Dec 2026 03:50:53 GMT  
		Size: 189.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3af84b5590f530d7d4ea8116c1e3e963e5069f0c78d5e431a00b900a8a1fa5be`  
		Last Modified: Sat, 19 Dec 2026 03:56:55 GMT  
		Size: 37.1 MB (37135709 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6f916948d3df9e098fa8676efb976d5ab888bc89b48569522d24f71a251cf0ea`  
		Last Modified: Sat, 19 Dec 2026 03:56:54 GMT  
		Size: 141.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ruby:3-slim-bookworm` - unknown; unknown

```console
$ docker pull ruby@sha256:6f6a0b0de80e2c949eec84a65522b48a9b8a98e3ae1dafcce714116e85ef8301
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2641537 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7e9a5764cba185e2f6fc4de680cacd98b15cb61851e9ab5e0f1d61a1a16b7984`

```dockerfile
```

-	Layers:
	-	`sha256:d7328077c35ce5fda735dd913fcafbe3ebc51b1e8b596a90c58cba92513a6d16`  
		Last Modified: Sat, 19 Dec 2026 03:56:54 GMT  
		Size: 2.6 MB (2617949 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0f9d1a9dcffa229e71a2e9515d6f1a5b7461906d96bb5f0736f86dec716a08f5`  
		Last Modified: Sat, 19 Dec 2026 03:56:54 GMT  
		Size: 23.6 KB (23588 bytes)  
		MIME: application/vnd.in-toto+json

### `ruby:3-slim-bookworm` - linux; arm64 variant v8

```console
$ docker pull ruby@sha256:15132967c2c830b132492f741c1ff8a8352c7a90e56d99ae175fd43cb67180ac
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **72.8 MB (72765882 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:584fbcf8ae34fcd52d0801327c5c45a65cd96b1a4adad1ffb1ae8f625952e4c1`
-	Default Command: `["irb"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:14:28 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:14:28 GMT
RUN set -eux; 	mkdir -p /usr/local/etc; 	echo 'gem: --no-document' >> /usr/local/etc/gemrc # buildkit
# Sat, 19 Dec 2026 03:16:59 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 03:16:59 GMT
ENV RUBY_VERSION=3.4.13
# Sat, 19 Dec 2026 03:16:59 GMT
ENV RUBY_DOWNLOAD_URL=https://cache.ruby-lang.org/pub/ruby/3.4/ruby-3.4.13.tar.xz
# Sat, 19 Dec 2026 03:16:59 GMT
ENV RUBY_DOWNLOAD_SHA256=6474dff9c02ea685fc44877a4807a27366bf109b176dad182108bb8c96d09589
# Sat, 19 Dec 2026 03:16:59 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		dpkg-dev 		libgdbm-dev 		ruby 		autoconf 		bzip2 		g++ 		gcc 		libbz2-dev 		libffi-dev 		libgdbm-compat-dev 		libglib2.0-dev 		libgmp-dev 		libncurses-dev 		libssl-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		wget 		xz-utils 		zlib1g-dev 	; 		rustArch=; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		'amd64') rustArch='x86_64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/x86_64-unknown-linux-gnu/rustup-init'; rustupSha256='20a06e644b0d9bd2fbdbfd52d42540bdde820ea7df86e92e533c073da0cdd43c' ;; 		'arm64') rustArch='aarch64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/aarch64-unknown-linux-gnu/rustup-init'; rustupSha256='e3853c5a252fca15252d07cb23a1bdd9377a8c6f3efa01531109281ae47f841c' ;; 	esac; 		if [ -n "$rustArch" ]; then 		mkdir -p /tmp/rust; 				wget -O /tmp/rust/rustup-init "$rustupUrl"; 		echo "$rustupSha256 */tmp/rust/rustup-init" | sha256sum --check --strict; 		chmod +x /tmp/rust/rustup-init; 				export RUSTUP_HOME='/tmp/rust/rustup' CARGO_HOME='/tmp/rust/cargo'; 		export PATH="$CARGO_HOME/bin:$PATH"; 		/tmp/rust/rustup-init -y --no-modify-path --profile minimal --default-toolchain '1.91.1' --default-host "$rustArch"; 				rustc --version; 		cargo --version; 	fi; 		wget -O ruby.tar.xz "$RUBY_DOWNLOAD_URL"; 	echo "$RUBY_DOWNLOAD_SHA256 *ruby.tar.xz" | sha256sum --check --strict; 		mkdir -p /usr/src/ruby; 	tar -xJf ruby.tar.xz -C /usr/src/ruby --strip-components=1; 	rm ruby.tar.xz; 		cd /usr/src/ruby; 		autoconf; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	export LDFLAGS='-Wl,-z,relro -Wl,-z,now'; 	./configure 		--build="$gnuArch" 		--disable-install-doc 		--enable-shared 		${rustArch:+--enable-yjit} 	; 	make -j "$(nproc)"; 	make install; 		rm -rf /tmp/rust; 	apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		cd /; 	rm -r /usr/src/ruby; 	if dpkg -l | grep -i ruby; then exit 1; fi; 	[ "$(command -v ruby)" = '/usr/local/bin/ruby' ]; 	ruby --version; 	gem --version; 	bundle --version # buildkit
# Sat, 19 Dec 2026 03:16:59 GMT
ENV GEM_HOME=/usr/local/bundle
# Sat, 19 Dec 2026 03:16:59 GMT
ENV BUNDLE_SILENCE_ROOT_WARNING=1 BUNDLE_APP_CONFIG=/usr/local/bundle
# Sat, 19 Dec 2026 03:16:59 GMT
ENV PATH=/usr/local/bundle/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:16:59 GMT
RUN set -eux; 	mkdir "$GEM_HOME"; 	chmod 1777 "$GEM_HOME" # buildkit
# Sat, 19 Dec 2026 03:16:59 GMT
CMD ["irb"]
```

-	Layers:
	-	`sha256:e8aec582d9747d2837a39db4c7b4a443b1e28562159b1ad600f6237f25b83900`  
		Last Modified: Sat, 19 Dec 2026 01:15:56 GMT  
		Size: 28.2 MB (28154115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:781278f116bc96d9f446ea982901244b5ca65839e6f73b106c202ff55a661c85`  
		Last Modified: Sat, 19 Dec 2026 03:17:14 GMT  
		Size: 3.2 MB (3161032 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c7e7ebbcfe83d0332cc4009486cec31a19fb98d406ad66c51cce6a4d2bf2e560`  
		Last Modified: Sat, 19 Dec 2026 03:17:14 GMT  
		Size: 189.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd361317210c5137da80f30d7ac164e2638f7a01730d3a1ef4823a8b249cbbf0`  
		Last Modified: Sat, 19 Dec 2026 03:17:15 GMT  
		Size: 41.5 MB (41450403 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b2fae87579a97d61336796efa9b0155f76b75fe667e44f3adb9d5c704c7afd31`  
		Last Modified: Sat, 19 Dec 2026 03:17:12 GMT  
		Size: 143.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ruby:3-slim-bookworm` - unknown; unknown

```console
$ docker pull ruby@sha256:4864aa23fb0033cbce4b66ff808acd3c52661183d4173bc87101020a7ed6f096
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2639593 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d30bb8b83dabf607cb8c4b0993b552523f0a61b5e112f9a7f709a9875c8eeff4`

```dockerfile
```

-	Layers:
	-	`sha256:fe9bdc30133e2cd82281c81470107d870c947f3259a21ff37c9df5de091dc09e`  
		Last Modified: Sat, 19 Dec 2026 03:17:14 GMT  
		Size: 2.6 MB (2615979 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a2b9e4bfb6f1356344cf18a1597f8fb65087a475a211686a13c05990bbd27a15`  
		Last Modified: Sat, 19 Dec 2026 03:17:14 GMT  
		Size: 23.6 KB (23614 bytes)  
		MIME: application/vnd.in-toto+json

### `ruby:3-slim-bookworm` - linux; 386

```console
$ docker pull ruby@sha256:a7f5d66b9211eabc62ebe33d40e4ffa59b9dc58658b8c7406102bdb326978c56
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **69.7 MB (69670978 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b0ddf505b2505e0bd1200eb39f1aa98197b22b57bdc1a89bfb799f75c5a3b0e3`
-	Default Command: `["irb"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:04:02 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:04:02 GMT
RUN set -eux; 	mkdir -p /usr/local/etc; 	echo 'gem: --no-document' >> /usr/local/etc/gemrc # buildkit
# Sat, 19 Dec 2026 03:09:26 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 03:09:26 GMT
ENV RUBY_VERSION=3.4.13
# Sat, 19 Dec 2026 03:09:26 GMT
ENV RUBY_DOWNLOAD_URL=https://cache.ruby-lang.org/pub/ruby/3.4/ruby-3.4.13.tar.xz
# Sat, 19 Dec 2026 03:09:26 GMT
ENV RUBY_DOWNLOAD_SHA256=6474dff9c02ea685fc44877a4807a27366bf109b176dad182108bb8c96d09589
# Sat, 19 Dec 2026 03:09:26 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		dpkg-dev 		libgdbm-dev 		ruby 		autoconf 		bzip2 		g++ 		gcc 		libbz2-dev 		libffi-dev 		libgdbm-compat-dev 		libglib2.0-dev 		libgmp-dev 		libncurses-dev 		libssl-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		wget 		xz-utils 		zlib1g-dev 	; 		rustArch=; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		'amd64') rustArch='x86_64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/x86_64-unknown-linux-gnu/rustup-init'; rustupSha256='20a06e644b0d9bd2fbdbfd52d42540bdde820ea7df86e92e533c073da0cdd43c' ;; 		'arm64') rustArch='aarch64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/aarch64-unknown-linux-gnu/rustup-init'; rustupSha256='e3853c5a252fca15252d07cb23a1bdd9377a8c6f3efa01531109281ae47f841c' ;; 	esac; 		if [ -n "$rustArch" ]; then 		mkdir -p /tmp/rust; 				wget -O /tmp/rust/rustup-init "$rustupUrl"; 		echo "$rustupSha256 */tmp/rust/rustup-init" | sha256sum --check --strict; 		chmod +x /tmp/rust/rustup-init; 				export RUSTUP_HOME='/tmp/rust/rustup' CARGO_HOME='/tmp/rust/cargo'; 		export PATH="$CARGO_HOME/bin:$PATH"; 		/tmp/rust/rustup-init -y --no-modify-path --profile minimal --default-toolchain '1.91.1' --default-host "$rustArch"; 				rustc --version; 		cargo --version; 	fi; 		wget -O ruby.tar.xz "$RUBY_DOWNLOAD_URL"; 	echo "$RUBY_DOWNLOAD_SHA256 *ruby.tar.xz" | sha256sum --check --strict; 		mkdir -p /usr/src/ruby; 	tar -xJf ruby.tar.xz -C /usr/src/ruby --strip-components=1; 	rm ruby.tar.xz; 		cd /usr/src/ruby; 		autoconf; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	export LDFLAGS='-Wl,-z,relro -Wl,-z,now'; 	./configure 		--build="$gnuArch" 		--disable-install-doc 		--enable-shared 		${rustArch:+--enable-yjit} 	; 	make -j "$(nproc)"; 	make install; 		rm -rf /tmp/rust; 	apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		cd /; 	rm -r /usr/src/ruby; 	if dpkg -l | grep -i ruby; then exit 1; fi; 	[ "$(command -v ruby)" = '/usr/local/bin/ruby' ]; 	ruby --version; 	gem --version; 	bundle --version # buildkit
# Sat, 19 Dec 2026 03:09:26 GMT
ENV GEM_HOME=/usr/local/bundle
# Sat, 19 Dec 2026 03:09:26 GMT
ENV BUNDLE_SILENCE_ROOT_WARNING=1 BUNDLE_APP_CONFIG=/usr/local/bundle
# Sat, 19 Dec 2026 03:09:26 GMT
ENV PATH=/usr/local/bundle/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:09:26 GMT
RUN set -eux; 	mkdir "$GEM_HOME"; 	chmod 1777 "$GEM_HOME" # buildkit
# Sat, 19 Dec 2026 03:09:26 GMT
CMD ["irb"]
```

-	Layers:
	-	`sha256:ce502e81c411fea7dc8dc984a1aa077481403e8bf74efaf5e9f0ce2b6882a5f3`  
		Last Modified: Sat, 19 Dec 2026 01:16:22 GMT  
		Size: 29.2 MB (29242517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3bb42269d44199a72f246c30f1b77d0be4f83a4f4df8b879069006a459987af8`  
		Last Modified: Sat, 19 Dec 2026 03:06:48 GMT  
		Size: 3.3 MB (3328960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c4d112565e06cab1b81ac6e7510f1d7eaa026975615c5840a426edc22a8156c`  
		Last Modified: Sat, 19 Dec 2026 03:06:48 GMT  
		Size: 189.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a1ab472354e95476f39cb47a83c973aaa84bcbbc663d117279f68f078f08f7f5`  
		Last Modified: Sat, 19 Dec 2026 03:09:41 GMT  
		Size: 37.1 MB (37099168 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b0b1b38a4ad753e073c53d4997a964af3554d58817df7acb617f54a315f4558`  
		Last Modified: Sat, 19 Dec 2026 03:09:40 GMT  
		Size: 144.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ruby:3-slim-bookworm` - unknown; unknown

```console
$ docker pull ruby@sha256:65a1982267ce85e83cd9dc5a723a495319287248aa958f6a2cd4b6b9f77868c3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2636271 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e3ad8cbe6125f5198d2142505eb71a5319d58738fc2faf81d6b288a06bec34b2`

```dockerfile
```

-	Layers:
	-	`sha256:f6c07a72404a4920086ad6f894fb334de9aef2230592bbfd7dab336dc35cbce9`  
		Last Modified: Sat, 19 Dec 2026 03:09:40 GMT  
		Size: 2.6 MB (2612829 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0fca5bfffb6c0cc3234790836f112b13a2e8378f6301e9c0aab4b2cd740c4a77`  
		Last Modified: Sat, 19 Dec 2026 03:09:40 GMT  
		Size: 23.4 KB (23442 bytes)  
		MIME: application/vnd.in-toto+json

### `ruby:3-slim-bookworm` - linux; ppc64le

```console
$ docker pull ruby@sha256:2ec7c393d6556a05a8be59864e70d25a1b818ce2ee8de66845d001be6345404e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **74.6 MB (74625836 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:52727f3585dd15cc28813cd18c4cad8a6194ec6e49a32ff27344ee49cdb2817f`
-	Default Command: `["irb"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 11:44:07 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 11:44:07 GMT
RUN set -eux; 	mkdir -p /usr/local/etc; 	echo 'gem: --no-document' >> /usr/local/etc/gemrc # buildkit
# Tue, 24 Nov 2026 12:06:24 GMT
ENV LANG=C.UTF-8
# Tue, 24 Nov 2026 12:06:24 GMT
ENV RUBY_VERSION=3.4.13
# Tue, 24 Nov 2026 12:06:24 GMT
ENV RUBY_DOWNLOAD_URL=https://cache.ruby-lang.org/pub/ruby/3.4/ruby-3.4.13.tar.xz
# Tue, 24 Nov 2026 12:06:24 GMT
ENV RUBY_DOWNLOAD_SHA256=6474dff9c02ea685fc44877a4807a27366bf109b176dad182108bb8c96d09589
# Tue, 24 Nov 2026 12:06:24 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		dpkg-dev 		libgdbm-dev 		ruby 		autoconf 		bzip2 		g++ 		gcc 		libbz2-dev 		libffi-dev 		libgdbm-compat-dev 		libglib2.0-dev 		libgmp-dev 		libncurses-dev 		libssl-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		wget 		xz-utils 		zlib1g-dev 	; 		rustArch=; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		'amd64') rustArch='x86_64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/x86_64-unknown-linux-gnu/rustup-init'; rustupSha256='20a06e644b0d9bd2fbdbfd52d42540bdde820ea7df86e92e533c073da0cdd43c' ;; 		'arm64') rustArch='aarch64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/aarch64-unknown-linux-gnu/rustup-init'; rustupSha256='e3853c5a252fca15252d07cb23a1bdd9377a8c6f3efa01531109281ae47f841c' ;; 	esac; 		if [ -n "$rustArch" ]; then 		mkdir -p /tmp/rust; 				wget -O /tmp/rust/rustup-init "$rustupUrl"; 		echo "$rustupSha256 */tmp/rust/rustup-init" | sha256sum --check --strict; 		chmod +x /tmp/rust/rustup-init; 				export RUSTUP_HOME='/tmp/rust/rustup' CARGO_HOME='/tmp/rust/cargo'; 		export PATH="$CARGO_HOME/bin:$PATH"; 		/tmp/rust/rustup-init -y --no-modify-path --profile minimal --default-toolchain '1.91.1' --default-host "$rustArch"; 				rustc --version; 		cargo --version; 	fi; 		wget -O ruby.tar.xz "$RUBY_DOWNLOAD_URL"; 	echo "$RUBY_DOWNLOAD_SHA256 *ruby.tar.xz" | sha256sum --check --strict; 		mkdir -p /usr/src/ruby; 	tar -xJf ruby.tar.xz -C /usr/src/ruby --strip-components=1; 	rm ruby.tar.xz; 		cd /usr/src/ruby; 		autoconf; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	export LDFLAGS='-Wl,-z,relro -Wl,-z,now'; 	./configure 		--build="$gnuArch" 		--disable-install-doc 		--enable-shared 		${rustArch:+--enable-yjit} 	; 	make -j "$(nproc)"; 	make install; 		rm -rf /tmp/rust; 	apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		cd /; 	rm -r /usr/src/ruby; 	if dpkg -l | grep -i ruby; then exit 1; fi; 	[ "$(command -v ruby)" = '/usr/local/bin/ruby' ]; 	ruby --version; 	gem --version; 	bundle --version # buildkit
# Tue, 24 Nov 2026 12:06:24 GMT
ENV GEM_HOME=/usr/local/bundle
# Tue, 24 Nov 2026 12:06:24 GMT
ENV BUNDLE_SILENCE_ROOT_WARNING=1 BUNDLE_APP_CONFIG=/usr/local/bundle
# Tue, 24 Nov 2026 12:06:24 GMT
ENV PATH=/usr/local/bundle/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 24 Nov 2026 12:06:24 GMT
RUN set -eux; 	mkdir "$GEM_HOME"; 	chmod 1777 "$GEM_HOME" # buildkit
# Tue, 24 Nov 2026 12:06:24 GMT
CMD ["irb"]
```

-	Layers:
	-	`sha256:a6a60ee161e1a240cbcc7442cf284ad6d493b1dd2b14668095ddc44fbce029cc`  
		Last Modified: Tue, 24 Nov 2026 03:39:18 GMT  
		Size: 32.1 MB (32093504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5ca69938efcb7bf522cbfcefcdc88ede1c092903cc68041e64036a9176dda636`  
		Last Modified: Tue, 24 Nov 2026 11:50:15 GMT  
		Size: 3.5 MB (3534771 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c5f4fdcdecbe740437d62577b65ae3eab07e9cc397358063e364b234caf19ad2`  
		Last Modified: Tue, 24 Nov 2026 11:50:14 GMT  
		Size: 189.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f78f438a0feb795cfcf9cafeb23f64fa0b8b4f8241cbaddbcd37b983915fc089`  
		Last Modified: Tue, 24 Nov 2026 12:06:44 GMT  
		Size: 39.0 MB (38997231 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:40f00680609992de5216363141494a191169f44b90c55ba82c58b77229e17a27`  
		Last Modified: Tue, 24 Nov 2026 12:06:42 GMT  
		Size: 141.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `ruby:3-slim-bookworm` - unknown; unknown

```console
$ docker pull ruby@sha256:6018981ef3a7f10358ce3b74db0af4e2f1d784605308101eabf3885b98cb777e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2633277 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:18b98a68970c94ba5e7c5e60518b10f372360a9bad18a442e16a6088e203f972`

```dockerfile
```

-	Layers:
	-	`sha256:b4384d7449cb2f47952861f308fc04b12ae610440fd543b87917a7056e193928`  
		Last Modified: Tue, 24 Nov 2026 12:06:43 GMT  
		Size: 2.6 MB (2609758 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ddcf07c10c8940e475d9b6f3821ccaa640cf5cd6917e72fd49f34c5f0a6578b3`  
		Last Modified: Tue, 24 Nov 2026 12:06:42 GMT  
		Size: 23.5 KB (23519 bytes)  
		MIME: application/vnd.in-toto+json
