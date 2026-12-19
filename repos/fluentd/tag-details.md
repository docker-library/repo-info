<!-- THIS FILE IS GENERATED VIA './update-remote.sh' -->

# Tags of `fluentd`

-	[`fluentd:latest`](#fluentdlatest)
-	[`fluentd:v1.19-1`](#fluentdv119-1)
-	[`fluentd:v1.19-debian-1`](#fluentdv119-debian-1)
-	[`fluentd:v1.19.4-1.0`](#fluentdv1194-10)
-	[`fluentd:v1.19.4-debian-1.0`](#fluentdv1194-debian-10)

## `fluentd:latest`

```console
$ docker pull fluentd@sha256:62c7d143556fb6ba07eb04b2daf7a942ac926c0c1dc4a63d78ab1720b0678ad4
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 14
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v5
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown
	-	linux; s390x
	-	unknown; unknown

### `fluentd:latest` - linux; amd64

```console
$ docker pull fluentd@sha256:eb6716a85934f76abb6f16fccc5b30d3fdc1676a480b4c6c2dcad99aba7bfd16
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **79.6 MB (79607972 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d9964677414225bd6cf8dcbe113318e67ace4dc892952840025a87fe7ab24993`
-	Entrypoint: `["tini","--","\/bin\/entrypoint.sh"]`
-	Default Command: `["fluentd"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:01:45 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:01:45 GMT
RUN set -eux; 	mkdir -p /usr/local/etc; 	echo 'gem: --no-document' >> /usr/local/etc/gemrc # buildkit
# Sat, 19 Dec 2026 03:07:45 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 03:07:45 GMT
ENV RUBY_VERSION=3.4.13
# Sat, 19 Dec 2026 03:07:45 GMT
ENV RUBY_DOWNLOAD_URL=https://cache.ruby-lang.org/pub/ruby/3.4/ruby-3.4.13.tar.xz
# Sat, 19 Dec 2026 03:07:45 GMT
ENV RUBY_DOWNLOAD_SHA256=6474dff9c02ea685fc44877a4807a27366bf109b176dad182108bb8c96d09589
# Sat, 19 Dec 2026 03:07:45 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		dpkg-dev 		libgdbm-dev 		ruby 		autoconf 		bzip2 		g++ 		gcc 		libbz2-dev 		libffi-dev 		libgdbm-compat-dev 		libglib2.0-dev 		libgmp-dev 		libncurses-dev 		libssl-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		wget 		xz-utils 		zlib1g-dev 	; 		rustArch=; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		'amd64') rustArch='x86_64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/x86_64-unknown-linux-gnu/rustup-init'; rustupSha256='20a06e644b0d9bd2fbdbfd52d42540bdde820ea7df86e92e533c073da0cdd43c' ;; 		'arm64') rustArch='aarch64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/aarch64-unknown-linux-gnu/rustup-init'; rustupSha256='e3853c5a252fca15252d07cb23a1bdd9377a8c6f3efa01531109281ae47f841c' ;; 	esac; 		if [ -n "$rustArch" ]; then 		mkdir -p /tmp/rust; 				wget -O /tmp/rust/rustup-init "$rustupUrl"; 		echo "$rustupSha256 */tmp/rust/rustup-init" | sha256sum --check --strict; 		chmod +x /tmp/rust/rustup-init; 				export RUSTUP_HOME='/tmp/rust/rustup' CARGO_HOME='/tmp/rust/cargo'; 		export PATH="$CARGO_HOME/bin:$PATH"; 		/tmp/rust/rustup-init -y --no-modify-path --profile minimal --default-toolchain '1.91.1' --default-host "$rustArch"; 				rustc --version; 		cargo --version; 	fi; 		wget -O ruby.tar.xz "$RUBY_DOWNLOAD_URL"; 	echo "$RUBY_DOWNLOAD_SHA256 *ruby.tar.xz" | sha256sum --check --strict; 		mkdir -p /usr/src/ruby; 	tar -xJf ruby.tar.xz -C /usr/src/ruby --strip-components=1; 	rm ruby.tar.xz; 		cd /usr/src/ruby; 		autoconf; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	export LDFLAGS='-Wl,-z,relro -Wl,-z,now'; 	./configure 		--build="$gnuArch" 		--disable-install-doc 		--enable-shared 		${rustArch:+--enable-yjit} 	; 	make -j "$(nproc)"; 	make install; 		rm -rf /tmp/rust; 	apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		cd /; 	rm -r /usr/src/ruby; 	if dpkg -l | grep -i ruby; then exit 1; fi; 	[ "$(command -v ruby)" = '/usr/local/bin/ruby' ]; 	ruby --version; 	gem --version; 	bundle --version # buildkit
# Sat, 19 Dec 2026 03:07:45 GMT
ENV GEM_HOME=/usr/local/bundle
# Sat, 19 Dec 2026 03:07:45 GMT
ENV BUNDLE_SILENCE_ROOT_WARNING=1 BUNDLE_APP_CONFIG=/usr/local/bundle
# Sat, 19 Dec 2026 03:07:45 GMT
ENV PATH=/usr/local/bundle/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:07:45 GMT
RUN set -eux; 	mkdir "$GEM_HOME"; 	chmod 1777 "$GEM_HOME" # buildkit
# Sat, 19 Dec 2026 03:07:45 GMT
CMD ["irb"]
# Sat, 19 Dec 2026 03:48:33 GMT
LABEL maintainer=Fluentd developers <fluentd@googlegroups.com>
# Sat, 19 Dec 2026 03:48:33 GMT
LABEL Description=Fluentd docker image Vendor=Fluent Organization Version=1.19.4
# Sat, 19 Dec 2026 03:48:33 GMT
RUN apt-get update  && apt-get install -y --no-install-recommends             ca-certificates tini  && buildDeps="       make gcc g++ libc-dev       wget bzip2 gnupg dirmngr     "  && apt-get install -y --no-install-recommends $buildDeps  && echo 'gem: --no-document' >> /etc/gemrc  && export MAKEFLAGS=-j$(nproc)  && gem install oj -v 3.17.3  && gem install json -v 2.19.9  && gem install rexml -v 3.4.4  && gem install async -v 2.24.0  && gem install async-http -v 0.89.0  && gem install fluentd -v 1.19.4  && unset MAKEFLAGS  && export GEM_DIR=$(ruby -e 'puts Gem.dir')  && echo GEM_DIR=$GEM_DIR  && rm -rf $GEM_DIR/cache/*.gem  && find $GEM_DIR -maxdepth 3 -type d -name test -or -name ext -or -name spec -or -name benchmark | xargs -r rm -rfv  && find $GEM_DIR -name "*.so" | xargs -r strip  && dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"  && wget -O /tmp/jemalloc-5.3.0.tar.bz2 https://github.com/jemalloc/jemalloc/releases/download/5.3.0/jemalloc-5.3.0.tar.bz2  && cd /tmp && tar -xjf jemalloc-5.3.0.tar.bz2 --no-same-owner && cd jemalloc-5.3.0/  && (echo "je_cv_madv_free=no" > config.cache) && ./configure -C && make  && mv lib/libjemalloc.so.2 /usr/lib  && apt-get purge -y --auto-remove                   -o APT::AutoRemove::RecommendsImportant=false                   $buildDeps                   '*-dev'  && rm -rf /var/lib/apt/lists/*  && rm -rf /tmp/* /var/tmp/* # buildkit
# Sat, 19 Dec 2026 03:48:34 GMT
RUN groupadd -r fluent && useradd -r -g fluent fluent     && mkdir -p /fluentd/log     && mkdir -p /fluentd/etc /fluentd/plugins     && chown -R fluent /fluentd && chgrp -R fluent /fluentd # buildkit
# Sat, 19 Dec 2026 03:48:34 GMT
COPY fluent.conf /fluentd/etc/ # buildkit
# Sat, 19 Dec 2026 03:48:34 GMT
COPY entrypoint.sh /bin/ # buildkit
# Sat, 19 Dec 2026 03:48:34 GMT
ENV FLUENTD_CONF=fluent.conf
# Sat, 19 Dec 2026 03:48:34 GMT
ENV LD_PRELOAD=/usr/lib/libjemalloc.so.2
# Sat, 19 Dec 2026 03:48:34 GMT
EXPOSE map[24224/tcp:{} 5140/tcp:{}]
# Sat, 19 Dec 2026 03:48:34 GMT
USER fluent
# Sat, 19 Dec 2026 03:48:34 GMT
ENTRYPOINT ["tini" "--" "/bin/entrypoint.sh"]
# Sat, 19 Dec 2026 03:48:34 GMT
CMD ["fluentd"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5d1736fe17724b96bbffad4e2b42a74437218dd829dd59f39e8249311e0b754c`  
		Last Modified: Sat, 19 Dec 2026 03:05:13 GMT  
		Size: 1.2 MB (1237122 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fbd736b03abc21ee3974a3794264e91a6cfd56b19f9912d185704cdaaf58c496`  
		Last Modified: Sat, 19 Dec 2026 03:05:13 GMT  
		Size: 189.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b4b99416c2d0f93523a92b4cabd63c01a1ba8a6c73568d3aa2caaf747cde677`  
		Last Modified: Sat, 19 Dec 2026 03:08:00 GMT  
		Size: 42.2 MB (42233650 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e72793ab26bb2a9df9c0020c26cf4417840c69736180daf81d00710490c0d5c`  
		Last Modified: Sat, 19 Dec 2026 03:07:58 GMT  
		Size: 143.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ab9c3ad09bc3cac8c1f57d5e3a735cfdc84f92e10e2d07f981c1d525d59efb5`  
		Last Modified: Sat, 19 Dec 2026 03:49:22 GMT  
		Size: 6.2 MB (6204996 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e4d21c1d78d370550029d2bfefb81aa95e6b09c283ca1a27b0fcf72a14a65d0`  
		Last Modified: Sat, 19 Dec 2026 03:49:22 GMT  
		Size: 1.2 KB (1179 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:21d906e30905133b67a6c85345396b13d661aa325ecca9222605d432790d65fc`  
		Last Modified: Sat, 19 Dec 2026 03:49:22 GMT  
		Size: 401.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d82e2b0d126c3a5a140671694dbc80193909e5b91ce40db888c025bd818af15`  
		Last Modified: Sat, 19 Dec 2026 03:49:22 GMT  
		Size: 477.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `fluentd:latest` - unknown; unknown

```console
$ docker pull fluentd@sha256:2e59e9d216a40422c9d45aaafdd53ba5f7d0dc0f6ba4ea0a1563ac149bb67729
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2321753 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:aa6e1bd346d92544aee404473541c684b7fd80e51a3e60e752685b5535a04e51`

```dockerfile
```

-	Layers:
	-	`sha256:25353baccecdfee314e5e2296edd3e74eaaec92b10b68492899d23b8302c2622`  
		Last Modified: Sat, 19 Dec 2026 03:49:22 GMT  
		Size: 2.3 MB (2300424 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:aeb26c41a05fc2a4d4b5dd85a7b0d566ce1525a215bad7d012b1ab0c51efe3d5`  
		Last Modified: Sat, 19 Dec 2026 03:49:22 GMT  
		Size: 21.3 KB (21329 bytes)  
		MIME: application/vnd.in-toto+json

### `fluentd:latest` - linux; arm variant v5

```console
$ docker pull fluentd@sha256:c443dc18d9bfbff2a500b99156d8543b4fe1b6bb9a88d7656ef3487a3ded1151
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **73.4 MB (73422493 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a416bd3dcf963a1068c3ce95d5db0d9642f60014b51e11f8f36bf89f5213448d`
-	Entrypoint: `["tini","--","\/bin\/entrypoint.sh"]`
-	Default Command: `["fluentd"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armel' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:00:48 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:00:48 GMT
RUN set -eux; 	mkdir -p /usr/local/etc; 	echo 'gem: --no-document' >> /usr/local/etc/gemrc # buildkit
# Sat, 19 Dec 2026 03:03:59 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 03:03:59 GMT
ENV RUBY_VERSION=3.4.13
# Sat, 19 Dec 2026 03:03:59 GMT
ENV RUBY_DOWNLOAD_URL=https://cache.ruby-lang.org/pub/ruby/3.4/ruby-3.4.13.tar.xz
# Sat, 19 Dec 2026 03:03:59 GMT
ENV RUBY_DOWNLOAD_SHA256=6474dff9c02ea685fc44877a4807a27366bf109b176dad182108bb8c96d09589
# Sat, 19 Dec 2026 03:03:59 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		dpkg-dev 		libgdbm-dev 		ruby 		autoconf 		bzip2 		g++ 		gcc 		libbz2-dev 		libffi-dev 		libgdbm-compat-dev 		libglib2.0-dev 		libgmp-dev 		libncurses-dev 		libssl-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		wget 		xz-utils 		zlib1g-dev 	; 		rustArch=; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		'amd64') rustArch='x86_64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/x86_64-unknown-linux-gnu/rustup-init'; rustupSha256='20a06e644b0d9bd2fbdbfd52d42540bdde820ea7df86e92e533c073da0cdd43c' ;; 		'arm64') rustArch='aarch64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/aarch64-unknown-linux-gnu/rustup-init'; rustupSha256='e3853c5a252fca15252d07cb23a1bdd9377a8c6f3efa01531109281ae47f841c' ;; 	esac; 		if [ -n "$rustArch" ]; then 		mkdir -p /tmp/rust; 				wget -O /tmp/rust/rustup-init "$rustupUrl"; 		echo "$rustupSha256 */tmp/rust/rustup-init" | sha256sum --check --strict; 		chmod +x /tmp/rust/rustup-init; 				export RUSTUP_HOME='/tmp/rust/rustup' CARGO_HOME='/tmp/rust/cargo'; 		export PATH="$CARGO_HOME/bin:$PATH"; 		/tmp/rust/rustup-init -y --no-modify-path --profile minimal --default-toolchain '1.91.1' --default-host "$rustArch"; 				rustc --version; 		cargo --version; 	fi; 		wget -O ruby.tar.xz "$RUBY_DOWNLOAD_URL"; 	echo "$RUBY_DOWNLOAD_SHA256 *ruby.tar.xz" | sha256sum --check --strict; 		mkdir -p /usr/src/ruby; 	tar -xJf ruby.tar.xz -C /usr/src/ruby --strip-components=1; 	rm ruby.tar.xz; 		cd /usr/src/ruby; 		autoconf; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	export LDFLAGS='-Wl,-z,relro -Wl,-z,now'; 	./configure 		--build="$gnuArch" 		--disable-install-doc 		--enable-shared 		${rustArch:+--enable-yjit} 	; 	make -j "$(nproc)"; 	make install; 		rm -rf /tmp/rust; 	apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		cd /; 	rm -r /usr/src/ruby; 	if dpkg -l | grep -i ruby; then exit 1; fi; 	[ "$(command -v ruby)" = '/usr/local/bin/ruby' ]; 	ruby --version; 	gem --version; 	bundle --version # buildkit
# Sat, 19 Dec 2026 03:03:59 GMT
ENV GEM_HOME=/usr/local/bundle
# Sat, 19 Dec 2026 03:03:59 GMT
ENV BUNDLE_SILENCE_ROOT_WARNING=1 BUNDLE_APP_CONFIG=/usr/local/bundle
# Sat, 19 Dec 2026 03:03:59 GMT
ENV PATH=/usr/local/bundle/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:03:59 GMT
RUN set -eux; 	mkdir "$GEM_HOME"; 	chmod 1777 "$GEM_HOME" # buildkit
# Sat, 19 Dec 2026 03:03:59 GMT
CMD ["irb"]
# Sat, 19 Dec 2026 04:25:30 GMT
LABEL maintainer=Fluentd developers <fluentd@googlegroups.com>
# Sat, 19 Dec 2026 04:25:30 GMT
LABEL Description=Fluentd docker image Vendor=Fluent Organization Version=1.19.4
# Sat, 19 Dec 2026 04:25:30 GMT
RUN apt-get update  && apt-get install -y --no-install-recommends             ca-certificates tini  && buildDeps="       make gcc g++ libc-dev       wget bzip2 gnupg dirmngr     "  && apt-get install -y --no-install-recommends $buildDeps  && echo 'gem: --no-document' >> /etc/gemrc  && export MAKEFLAGS=-j$(nproc)  && gem install oj -v 3.17.3  && gem install json -v 2.19.9  && gem install rexml -v 3.4.4  && gem install async -v 2.24.0  && gem install async-http -v 0.89.0  && gem install fluentd -v 1.19.4  && unset MAKEFLAGS  && export GEM_DIR=$(ruby -e 'puts Gem.dir')  && echo GEM_DIR=$GEM_DIR  && rm -rf $GEM_DIR/cache/*.gem  && find $GEM_DIR -maxdepth 3 -type d -name test -or -name ext -or -name spec -or -name benchmark | xargs -r rm -rfv  && find $GEM_DIR -name "*.so" | xargs -r strip  && dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"  && wget -O /tmp/jemalloc-5.3.0.tar.bz2 https://github.com/jemalloc/jemalloc/releases/download/5.3.0/jemalloc-5.3.0.tar.bz2  && cd /tmp && tar -xjf jemalloc-5.3.0.tar.bz2 --no-same-owner && cd jemalloc-5.3.0/  && (echo "je_cv_madv_free=no" > config.cache) && ./configure -C && make  && mv lib/libjemalloc.so.2 /usr/lib  && apt-get purge -y --auto-remove                   -o APT::AutoRemove::RecommendsImportant=false                   $buildDeps                   '*-dev'  && rm -rf /var/lib/apt/lists/*  && rm -rf /tmp/* /var/tmp/* # buildkit
# Sat, 19 Dec 2026 04:25:31 GMT
RUN groupadd -r fluent && useradd -r -g fluent fluent     && mkdir -p /fluentd/log     && mkdir -p /fluentd/etc /fluentd/plugins     && chown -R fluent /fluentd && chgrp -R fluent /fluentd # buildkit
# Sat, 19 Dec 2026 04:25:31 GMT
COPY fluent.conf /fluentd/etc/ # buildkit
# Sat, 19 Dec 2026 04:25:31 GMT
COPY entrypoint.sh /bin/ # buildkit
# Sat, 19 Dec 2026 04:25:31 GMT
ENV FLUENTD_CONF=fluent.conf
# Sat, 19 Dec 2026 04:25:31 GMT
ENV LD_PRELOAD=/usr/lib/libjemalloc.so.2
# Sat, 19 Dec 2026 04:25:31 GMT
EXPOSE map[24224/tcp:{} 5140/tcp:{}]
# Sat, 19 Dec 2026 04:25:31 GMT
USER fluent
# Sat, 19 Dec 2026 04:25:31 GMT
ENTRYPOINT ["tini" "--" "/bin/entrypoint.sh"]
# Sat, 19 Dec 2026 04:25:31 GMT
CMD ["fluentd"]
```

-	Layers:
	-	`sha256:3d0dabce55fb6fcd7ffd88ac78361d9c054eb1f9df99ca2b138f247463822874`  
		Last Modified: Sat, 19 Dec 2026 01:14:59 GMT  
		Size: 28.1 MB (28096397 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7fd69832e917a4028c8b789bd4817fda7d1b9db958cea4f6816623908cb0964a`  
		Last Modified: Sat, 19 Dec 2026 03:04:14 GMT  
		Size: 1.2 MB (1221416 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c0a1e3339b299ad58261797ee72fc4bfdc37475651a004edd60885a06fe28086`  
		Last Modified: Sat, 19 Dec 2026 03:04:14 GMT  
		Size: 189.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8154ed1c77fe8fc9a5ce52d7d533b0644cb7d0264fdafd52251969c8374ea3a1`  
		Last Modified: Sat, 19 Dec 2026 03:04:15 GMT  
		Size: 38.0 MB (38010928 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:720f5c116841dbedb35ed12b1c18f7dd478a16588538bd6dada504b607dfd722`  
		Last Modified: Sat, 19 Dec 2026 03:04:14 GMT  
		Size: 141.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2eb7e2750429650c9cefb9d57158c37d91c7d1534e96058d72d1bbfd48289496`  
		Last Modified: Sat, 19 Dec 2026 04:26:31 GMT  
		Size: 6.1 MB (6091360 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c4cef9fe8958e966f47a3d8b3b4fa4e40b511648cd08d6beee2fb1e91d5493d8`  
		Last Modified: Sat, 19 Dec 2026 04:26:31 GMT  
		Size: 1.2 KB (1181 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:271c4b8fdb266db2d28e71b031c9f04c2c7bd187b5d7564b06650412da2fbda4`  
		Last Modified: Sat, 19 Dec 2026 04:26:31 GMT  
		Size: 403.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d5ff1c5f75630d1bdfdc68545099601eb0e87b9a64ad2f6f3cb400cabcabd33f`  
		Last Modified: Sat, 19 Dec 2026 04:26:31 GMT  
		Size: 478.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `fluentd:latest` - unknown; unknown

```console
$ docker pull fluentd@sha256:f31024192d9165b17c751eca8350e61b9951ebbd0e41aae42f05d774d4b446be
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2326286 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b9c1411b35152f8df17ae85115b043009cabd8cc625fa319819d6f333e03c514`

```dockerfile
```

-	Layers:
	-	`sha256:30fd04e9d6fccbc582da5e06cd24a9f4eb519c0fb49059b2672b990e41f7af59`  
		Last Modified: Sat, 19 Dec 2026 04:26:31 GMT  
		Size: 2.3 MB (2304856 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:88a39ce59fd97414e36aadcb114cd02ebd5a7c72650b4abbc2a43b75e5f4dca1`  
		Last Modified: Sat, 19 Dec 2026 04:26:31 GMT  
		Size: 21.4 KB (21430 bytes)  
		MIME: application/vnd.in-toto+json

### `fluentd:latest` - linux; arm variant v7

```console
$ docker pull fluentd@sha256:43f33f480d4b2c5c171fa2e74aca05643a175de13b2d89c60c0c4f981f55a5a3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **71.3 MB (71281870 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ec35a9c25cc5a8135fd54f35724cd095173e2d65bb24a664086e3777d3dccbb2`
-	Entrypoint: `["tini","--","\/bin\/entrypoint.sh"]`
-	Default Command: `["fluentd"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:45:06 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:45:06 GMT
RUN set -eux; 	mkdir -p /usr/local/etc; 	echo 'gem: --no-document' >> /usr/local/etc/gemrc # buildkit
# Sat, 19 Dec 2026 03:54:49 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 03:54:49 GMT
ENV RUBY_VERSION=3.4.13
# Sat, 19 Dec 2026 03:54:49 GMT
ENV RUBY_DOWNLOAD_URL=https://cache.ruby-lang.org/pub/ruby/3.4/ruby-3.4.13.tar.xz
# Sat, 19 Dec 2026 03:54:49 GMT
ENV RUBY_DOWNLOAD_SHA256=6474dff9c02ea685fc44877a4807a27366bf109b176dad182108bb8c96d09589
# Sat, 19 Dec 2026 03:54:49 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		dpkg-dev 		libgdbm-dev 		ruby 		autoconf 		bzip2 		g++ 		gcc 		libbz2-dev 		libffi-dev 		libgdbm-compat-dev 		libglib2.0-dev 		libgmp-dev 		libncurses-dev 		libssl-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		wget 		xz-utils 		zlib1g-dev 	; 		rustArch=; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		'amd64') rustArch='x86_64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/x86_64-unknown-linux-gnu/rustup-init'; rustupSha256='20a06e644b0d9bd2fbdbfd52d42540bdde820ea7df86e92e533c073da0cdd43c' ;; 		'arm64') rustArch='aarch64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/aarch64-unknown-linux-gnu/rustup-init'; rustupSha256='e3853c5a252fca15252d07cb23a1bdd9377a8c6f3efa01531109281ae47f841c' ;; 	esac; 		if [ -n "$rustArch" ]; then 		mkdir -p /tmp/rust; 				wget -O /tmp/rust/rustup-init "$rustupUrl"; 		echo "$rustupSha256 */tmp/rust/rustup-init" | sha256sum --check --strict; 		chmod +x /tmp/rust/rustup-init; 				export RUSTUP_HOME='/tmp/rust/rustup' CARGO_HOME='/tmp/rust/cargo'; 		export PATH="$CARGO_HOME/bin:$PATH"; 		/tmp/rust/rustup-init -y --no-modify-path --profile minimal --default-toolchain '1.91.1' --default-host "$rustArch"; 				rustc --version; 		cargo --version; 	fi; 		wget -O ruby.tar.xz "$RUBY_DOWNLOAD_URL"; 	echo "$RUBY_DOWNLOAD_SHA256 *ruby.tar.xz" | sha256sum --check --strict; 		mkdir -p /usr/src/ruby; 	tar -xJf ruby.tar.xz -C /usr/src/ruby --strip-components=1; 	rm ruby.tar.xz; 		cd /usr/src/ruby; 		autoconf; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	export LDFLAGS='-Wl,-z,relro -Wl,-z,now'; 	./configure 		--build="$gnuArch" 		--disable-install-doc 		--enable-shared 		${rustArch:+--enable-yjit} 	; 	make -j "$(nproc)"; 	make install; 		rm -rf /tmp/rust; 	apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		cd /; 	rm -r /usr/src/ruby; 	if dpkg -l | grep -i ruby; then exit 1; fi; 	[ "$(command -v ruby)" = '/usr/local/bin/ruby' ]; 	ruby --version; 	gem --version; 	bundle --version # buildkit
# Sat, 19 Dec 2026 03:54:49 GMT
ENV GEM_HOME=/usr/local/bundle
# Sat, 19 Dec 2026 03:54:49 GMT
ENV BUNDLE_SILENCE_ROOT_WARNING=1 BUNDLE_APP_CONFIG=/usr/local/bundle
# Sat, 19 Dec 2026 03:54:49 GMT
ENV PATH=/usr/local/bundle/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:54:49 GMT
RUN set -eux; 	mkdir "$GEM_HOME"; 	chmod 1777 "$GEM_HOME" # buildkit
# Sat, 19 Dec 2026 03:54:49 GMT
CMD ["irb"]
# Sat, 19 Dec 2026 04:51:25 GMT
LABEL maintainer=Fluentd developers <fluentd@googlegroups.com>
# Sat, 19 Dec 2026 04:51:25 GMT
LABEL Description=Fluentd docker image Vendor=Fluent Organization Version=1.19.4
# Sat, 19 Dec 2026 04:51:25 GMT
RUN apt-get update  && apt-get install -y --no-install-recommends             ca-certificates tini  && buildDeps="       make gcc g++ libc-dev       wget bzip2 gnupg dirmngr     "  && apt-get install -y --no-install-recommends $buildDeps  && echo 'gem: --no-document' >> /etc/gemrc  && export MAKEFLAGS=-j$(nproc)  && gem install oj -v 3.17.3  && gem install json -v 2.19.9  && gem install rexml -v 3.4.4  && gem install async -v 2.24.0  && gem install async-http -v 0.89.0  && gem install fluentd -v 1.19.4  && unset MAKEFLAGS  && export GEM_DIR=$(ruby -e 'puts Gem.dir')  && echo GEM_DIR=$GEM_DIR  && rm -rf $GEM_DIR/cache/*.gem  && find $GEM_DIR -maxdepth 3 -type d -name test -or -name ext -or -name spec -or -name benchmark | xargs -r rm -rfv  && find $GEM_DIR -name "*.so" | xargs -r strip  && dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"  && wget -O /tmp/jemalloc-5.3.0.tar.bz2 https://github.com/jemalloc/jemalloc/releases/download/5.3.0/jemalloc-5.3.0.tar.bz2  && cd /tmp && tar -xjf jemalloc-5.3.0.tar.bz2 --no-same-owner && cd jemalloc-5.3.0/  && (echo "je_cv_madv_free=no" > config.cache) && ./configure -C && make  && mv lib/libjemalloc.so.2 /usr/lib  && apt-get purge -y --auto-remove                   -o APT::AutoRemove::RecommendsImportant=false                   $buildDeps                   '*-dev'  && rm -rf /var/lib/apt/lists/*  && rm -rf /tmp/* /var/tmp/* # buildkit
# Sat, 19 Dec 2026 04:51:26 GMT
RUN groupadd -r fluent && useradd -r -g fluent fluent     && mkdir -p /fluentd/log     && mkdir -p /fluentd/etc /fluentd/plugins     && chown -R fluent /fluentd && chgrp -R fluent /fluentd # buildkit
# Sat, 19 Dec 2026 04:51:26 GMT
COPY fluent.conf /fluentd/etc/ # buildkit
# Sat, 19 Dec 2026 04:51:26 GMT
COPY entrypoint.sh /bin/ # buildkit
# Sat, 19 Dec 2026 04:51:26 GMT
ENV FLUENTD_CONF=fluent.conf
# Sat, 19 Dec 2026 04:51:26 GMT
ENV LD_PRELOAD=/usr/lib/libjemalloc.so.2
# Sat, 19 Dec 2026 04:51:26 GMT
EXPOSE map[24224/tcp:{} 5140/tcp:{}]
# Sat, 19 Dec 2026 04:51:26 GMT
USER fluent
# Sat, 19 Dec 2026 04:51:26 GMT
ENTRYPOINT ["tini" "--" "/bin/entrypoint.sh"]
# Sat, 19 Dec 2026 04:51:26 GMT
CMD ["fluentd"]
```

-	Layers:
	-	`sha256:67ddc0e63a62f9370b2107407107cd4b1bc90be9db4d27a74cd0283f1beac1d2`  
		Last Modified: Sat, 19 Dec 2026 01:15:40 GMT  
		Size: 26.3 MB (26348740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca88abbcf80d2959f6665ff06d0b248bf08e6971c09ebf84a82a5152e819d919`  
		Last Modified: Sat, 19 Dec 2026 03:48:46 GMT  
		Size: 1.2 MB (1195798 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:75df8a8cd75d7ea87370a29218864955f0cf7693c5f0e68757f457ae02ae3b2b`  
		Last Modified: Sat, 19 Dec 2026 03:48:46 GMT  
		Size: 190.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca51994b66f1e224b359040291bae3635336460cedeee28d496f90d141b96acc`  
		Last Modified: Sat, 19 Dec 2026 03:55:05 GMT  
		Size: 37.9 MB (37877467 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48b65faa48e9ed1597fff3dc9bd8a242c8b6827d1a50ee5f7956e75024ad8355`  
		Last Modified: Sat, 19 Dec 2026 03:55:04 GMT  
		Size: 141.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:13216fc6029546fbec90d9f126bfa0a799cae2af571031972dbc353c6b2da31b`  
		Last Modified: Sat, 19 Dec 2026 04:52:15 GMT  
		Size: 5.9 MB (5857471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e52ca65946428413f4b6ab0b1c1575ccc63ddb7a7e7d67e0f8dd2674dcc4b6ce`  
		Last Modified: Sat, 19 Dec 2026 04:52:15 GMT  
		Size: 1.2 KB (1180 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8466c215408590833df8e89504c4b83b2150b1231b6d8436ffd5b63953645260`  
		Last Modified: Sat, 19 Dec 2026 04:52:15 GMT  
		Size: 406.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bbbaf7083377360ae5186e8a74190711cfe2b245180352c58ef2193f05ec8f21`  
		Last Modified: Sat, 19 Dec 2026 04:52:15 GMT  
		Size: 477.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `fluentd:latest` - unknown; unknown

```console
$ docker pull fluentd@sha256:57d4ee97fa478a017098d65fde510269c03136ab1a4aec60a79e4c230623f044
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2323266 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:235be7ffa05779780ca882df24ea3efc79490e2b35bca4d51b057da6e086b8c1`

```dockerfile
```

-	Layers:
	-	`sha256:d39610330260517d28e68978bfaa3cb601029c3fc377a57497b785d3156316cd`  
		Last Modified: Sat, 19 Dec 2026 04:52:14 GMT  
		Size: 2.3 MB (2301836 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ca2fac77351552c104a2ad7acc9affeb816bb49f37e016628759407293465110`  
		Last Modified: Sat, 19 Dec 2026 04:52:14 GMT  
		Size: 21.4 KB (21430 bytes)  
		MIME: application/vnd.in-toto+json

### `fluentd:latest` - linux; arm64 variant v8

```console
$ docker pull fluentd@sha256:aa0a60e65f7c6ca3c3218805daa0bf77b2fbacf79bb398f1d16460260dee5403
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **79.9 MB (79879594 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ca5f85efe8f9e8833849a814a82af53e120ecc22117d65ae5641130d2e6eaa12`
-	Entrypoint: `["tini","--","\/bin\/entrypoint.sh"]`
-	Default Command: `["fluentd"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:13:56 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:13:57 GMT
RUN set -eux; 	mkdir -p /usr/local/etc; 	echo 'gem: --no-document' >> /usr/local/etc/gemrc # buildkit
# Sat, 19 Dec 2026 03:16:32 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 03:16:32 GMT
ENV RUBY_VERSION=3.4.13
# Sat, 19 Dec 2026 03:16:32 GMT
ENV RUBY_DOWNLOAD_URL=https://cache.ruby-lang.org/pub/ruby/3.4/ruby-3.4.13.tar.xz
# Sat, 19 Dec 2026 03:16:32 GMT
ENV RUBY_DOWNLOAD_SHA256=6474dff9c02ea685fc44877a4807a27366bf109b176dad182108bb8c96d09589
# Sat, 19 Dec 2026 03:16:32 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		dpkg-dev 		libgdbm-dev 		ruby 		autoconf 		bzip2 		g++ 		gcc 		libbz2-dev 		libffi-dev 		libgdbm-compat-dev 		libglib2.0-dev 		libgmp-dev 		libncurses-dev 		libssl-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		wget 		xz-utils 		zlib1g-dev 	; 		rustArch=; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		'amd64') rustArch='x86_64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/x86_64-unknown-linux-gnu/rustup-init'; rustupSha256='20a06e644b0d9bd2fbdbfd52d42540bdde820ea7df86e92e533c073da0cdd43c' ;; 		'arm64') rustArch='aarch64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/aarch64-unknown-linux-gnu/rustup-init'; rustupSha256='e3853c5a252fca15252d07cb23a1bdd9377a8c6f3efa01531109281ae47f841c' ;; 	esac; 		if [ -n "$rustArch" ]; then 		mkdir -p /tmp/rust; 				wget -O /tmp/rust/rustup-init "$rustupUrl"; 		echo "$rustupSha256 */tmp/rust/rustup-init" | sha256sum --check --strict; 		chmod +x /tmp/rust/rustup-init; 				export RUSTUP_HOME='/tmp/rust/rustup' CARGO_HOME='/tmp/rust/cargo'; 		export PATH="$CARGO_HOME/bin:$PATH"; 		/tmp/rust/rustup-init -y --no-modify-path --profile minimal --default-toolchain '1.91.1' --default-host "$rustArch"; 				rustc --version; 		cargo --version; 	fi; 		wget -O ruby.tar.xz "$RUBY_DOWNLOAD_URL"; 	echo "$RUBY_DOWNLOAD_SHA256 *ruby.tar.xz" | sha256sum --check --strict; 		mkdir -p /usr/src/ruby; 	tar -xJf ruby.tar.xz -C /usr/src/ruby --strip-components=1; 	rm ruby.tar.xz; 		cd /usr/src/ruby; 		autoconf; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	export LDFLAGS='-Wl,-z,relro -Wl,-z,now'; 	./configure 		--build="$gnuArch" 		--disable-install-doc 		--enable-shared 		${rustArch:+--enable-yjit} 	; 	make -j "$(nproc)"; 	make install; 		rm -rf /tmp/rust; 	apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		cd /; 	rm -r /usr/src/ruby; 	if dpkg -l | grep -i ruby; then exit 1; fi; 	[ "$(command -v ruby)" = '/usr/local/bin/ruby' ]; 	ruby --version; 	gem --version; 	bundle --version # buildkit
# Sat, 19 Dec 2026 03:16:32 GMT
ENV GEM_HOME=/usr/local/bundle
# Sat, 19 Dec 2026 03:16:32 GMT
ENV BUNDLE_SILENCE_ROOT_WARNING=1 BUNDLE_APP_CONFIG=/usr/local/bundle
# Sat, 19 Dec 2026 03:16:32 GMT
ENV PATH=/usr/local/bundle/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:16:32 GMT
RUN set -eux; 	mkdir "$GEM_HOME"; 	chmod 1777 "$GEM_HOME" # buildkit
# Sat, 19 Dec 2026 03:16:32 GMT
CMD ["irb"]
# Sat, 19 Dec 2026 04:24:40 GMT
LABEL maintainer=Fluentd developers <fluentd@googlegroups.com>
# Sat, 19 Dec 2026 04:24:40 GMT
LABEL Description=Fluentd docker image Vendor=Fluent Organization Version=1.19.4
# Sat, 19 Dec 2026 04:24:40 GMT
RUN apt-get update  && apt-get install -y --no-install-recommends             ca-certificates tini  && buildDeps="       make gcc g++ libc-dev       wget bzip2 gnupg dirmngr     "  && apt-get install -y --no-install-recommends $buildDeps  && echo 'gem: --no-document' >> /etc/gemrc  && export MAKEFLAGS=-j$(nproc)  && gem install oj -v 3.17.3  && gem install json -v 2.19.9  && gem install rexml -v 3.4.4  && gem install async -v 2.24.0  && gem install async-http -v 0.89.0  && gem install fluentd -v 1.19.4  && unset MAKEFLAGS  && export GEM_DIR=$(ruby -e 'puts Gem.dir')  && echo GEM_DIR=$GEM_DIR  && rm -rf $GEM_DIR/cache/*.gem  && find $GEM_DIR -maxdepth 3 -type d -name test -or -name ext -or -name spec -or -name benchmark | xargs -r rm -rfv  && find $GEM_DIR -name "*.so" | xargs -r strip  && dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"  && wget -O /tmp/jemalloc-5.3.0.tar.bz2 https://github.com/jemalloc/jemalloc/releases/download/5.3.0/jemalloc-5.3.0.tar.bz2  && cd /tmp && tar -xjf jemalloc-5.3.0.tar.bz2 --no-same-owner && cd jemalloc-5.3.0/  && (echo "je_cv_madv_free=no" > config.cache) && ./configure -C && make  && mv lib/libjemalloc.so.2 /usr/lib  && apt-get purge -y --auto-remove                   -o APT::AutoRemove::RecommendsImportant=false                   $buildDeps                   '*-dev'  && rm -rf /var/lib/apt/lists/*  && rm -rf /tmp/* /var/tmp/* # buildkit
# Sat, 19 Dec 2026 04:24:40 GMT
RUN groupadd -r fluent && useradd -r -g fluent fluent     && mkdir -p /fluentd/log     && mkdir -p /fluentd/etc /fluentd/plugins     && chown -R fluent /fluentd && chgrp -R fluent /fluentd # buildkit
# Sat, 19 Dec 2026 04:24:40 GMT
COPY fluent.conf /fluentd/etc/ # buildkit
# Sat, 19 Dec 2026 04:24:40 GMT
COPY entrypoint.sh /bin/ # buildkit
# Sat, 19 Dec 2026 04:24:40 GMT
ENV FLUENTD_CONF=fluent.conf
# Sat, 19 Dec 2026 04:24:40 GMT
ENV LD_PRELOAD=/usr/lib/libjemalloc.so.2
# Sat, 19 Dec 2026 04:24:40 GMT
EXPOSE map[24224/tcp:{} 5140/tcp:{}]
# Sat, 19 Dec 2026 04:24:40 GMT
USER fluent
# Sat, 19 Dec 2026 04:24:40 GMT
ENTRYPOINT ["tini" "--" "/bin/entrypoint.sh"]
# Sat, 19 Dec 2026 04:24:40 GMT
CMD ["fluentd"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd6161d2d42b1ef503bc15bec6106b635da3a51fcc6025f7f40ef700f1440172`  
		Last Modified: Sat, 19 Dec 2026 03:16:47 GMT  
		Size: 1.2 MB (1219365 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:495ed3a43a57fe685c05956daec4cca578b88b2ef3178317d7af83b19e0be0bb`  
		Last Modified: Sat, 19 Dec 2026 03:16:47 GMT  
		Size: 190.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6cfdf7b922c7b4987d2f3287d0e7d3bb6576200fa958a3953729b0381894ad6c`  
		Last Modified: Sat, 19 Dec 2026 03:16:48 GMT  
		Size: 42.2 MB (42191427 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a07c9e73b92e0b4bc57b19e1d269d909dc67119596009e9b6f11f09fa19735fd`  
		Last Modified: Sat, 19 Dec 2026 03:16:47 GMT  
		Size: 144.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6fbc23fc68c60989b66cde0b483529342dbd59e0bf65df0eeb1dbd82d27a9bcc`  
		Last Modified: Sat, 19 Dec 2026 04:25:28 GMT  
		Size: 6.2 MB (6182121 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f40d00539d4bd35f3ebb30d5bf4061b8996cdebb4834c4426265465ff25123a`  
		Last Modified: Sat, 19 Dec 2026 04:25:28 GMT  
		Size: 1.2 KB (1180 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e349d5320173e8eae31cb3ca1cbb681cbe10faa2e10eeb513da939a9c60561f`  
		Last Modified: Sat, 19 Dec 2026 04:25:28 GMT  
		Size: 402.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f4bac2fb1a0d169692143cc51a94eedb5822463e8083f0bc31a1f9bebf831d5a`  
		Last Modified: Sat, 19 Dec 2026 04:25:28 GMT  
		Size: 474.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `fluentd:latest` - unknown; unknown

```console
$ docker pull fluentd@sha256:d2e92309bb5d7dfc9a5f6b61928372d785b7716f73a416db963528cfbe2b35b4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2322176 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3845d7591bc4f3decee6c49894c6035cf25fcc15c6e7b9cce80cef00f1f1da99`

```dockerfile
```

-	Layers:
	-	`sha256:2e35eb1f539d895c5e2eac42948c0e2270dbe5e4404ee96da794bfc47843cbfd`  
		Last Modified: Sat, 19 Dec 2026 04:25:28 GMT  
		Size: 2.3 MB (2300716 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:64d41ff09ba821fdbcb8b506814817fd4178fe3d20856b6f899a0f076823fb16`  
		Last Modified: Sat, 19 Dec 2026 04:25:28 GMT  
		Size: 21.5 KB (21460 bytes)  
		MIME: application/vnd.in-toto+json

### `fluentd:latest` - linux; 386

```console
$ docker pull fluentd@sha256:2fe8e8cd64ff80aeee322bf1d670394c205ca0da3ffee84845c9e8569793e1b8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **76.6 MB (76636663 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:34f85e950a0a112a5706c340656cd06ba57765c1e12b0cd9c7baa48f79d8df1d`
-	Entrypoint: `["tini","--","\/bin\/entrypoint.sh"]`
-	Default Command: `["fluentd"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:03:22 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:03:22 GMT
RUN set -eux; 	mkdir -p /usr/local/etc; 	echo 'gem: --no-document' >> /usr/local/etc/gemrc # buildkit
# Sat, 19 Dec 2026 03:08:47 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 03:08:47 GMT
ENV RUBY_VERSION=3.4.13
# Sat, 19 Dec 2026 03:08:47 GMT
ENV RUBY_DOWNLOAD_URL=https://cache.ruby-lang.org/pub/ruby/3.4/ruby-3.4.13.tar.xz
# Sat, 19 Dec 2026 03:08:47 GMT
ENV RUBY_DOWNLOAD_SHA256=6474dff9c02ea685fc44877a4807a27366bf109b176dad182108bb8c96d09589
# Sat, 19 Dec 2026 03:08:47 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		dpkg-dev 		libgdbm-dev 		ruby 		autoconf 		bzip2 		g++ 		gcc 		libbz2-dev 		libffi-dev 		libgdbm-compat-dev 		libglib2.0-dev 		libgmp-dev 		libncurses-dev 		libssl-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		wget 		xz-utils 		zlib1g-dev 	; 		rustArch=; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		'amd64') rustArch='x86_64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/x86_64-unknown-linux-gnu/rustup-init'; rustupSha256='20a06e644b0d9bd2fbdbfd52d42540bdde820ea7df86e92e533c073da0cdd43c' ;; 		'arm64') rustArch='aarch64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/aarch64-unknown-linux-gnu/rustup-init'; rustupSha256='e3853c5a252fca15252d07cb23a1bdd9377a8c6f3efa01531109281ae47f841c' ;; 	esac; 		if [ -n "$rustArch" ]; then 		mkdir -p /tmp/rust; 				wget -O /tmp/rust/rustup-init "$rustupUrl"; 		echo "$rustupSha256 */tmp/rust/rustup-init" | sha256sum --check --strict; 		chmod +x /tmp/rust/rustup-init; 				export RUSTUP_HOME='/tmp/rust/rustup' CARGO_HOME='/tmp/rust/cargo'; 		export PATH="$CARGO_HOME/bin:$PATH"; 		/tmp/rust/rustup-init -y --no-modify-path --profile minimal --default-toolchain '1.91.1' --default-host "$rustArch"; 				rustc --version; 		cargo --version; 	fi; 		wget -O ruby.tar.xz "$RUBY_DOWNLOAD_URL"; 	echo "$RUBY_DOWNLOAD_SHA256 *ruby.tar.xz" | sha256sum --check --strict; 		mkdir -p /usr/src/ruby; 	tar -xJf ruby.tar.xz -C /usr/src/ruby --strip-components=1; 	rm ruby.tar.xz; 		cd /usr/src/ruby; 		autoconf; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	export LDFLAGS='-Wl,-z,relro -Wl,-z,now'; 	./configure 		--build="$gnuArch" 		--disable-install-doc 		--enable-shared 		${rustArch:+--enable-yjit} 	; 	make -j "$(nproc)"; 	make install; 		rm -rf /tmp/rust; 	apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		cd /; 	rm -r /usr/src/ruby; 	if dpkg -l | grep -i ruby; then exit 1; fi; 	[ "$(command -v ruby)" = '/usr/local/bin/ruby' ]; 	ruby --version; 	gem --version; 	bundle --version # buildkit
# Sat, 19 Dec 2026 03:08:47 GMT
ENV GEM_HOME=/usr/local/bundle
# Sat, 19 Dec 2026 03:08:47 GMT
ENV BUNDLE_SILENCE_ROOT_WARNING=1 BUNDLE_APP_CONFIG=/usr/local/bundle
# Sat, 19 Dec 2026 03:08:47 GMT
ENV PATH=/usr/local/bundle/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:08:47 GMT
RUN set -eux; 	mkdir "$GEM_HOME"; 	chmod 1777 "$GEM_HOME" # buildkit
# Sat, 19 Dec 2026 03:08:47 GMT
CMD ["irb"]
# Sat, 19 Dec 2026 03:44:48 GMT
LABEL maintainer=Fluentd developers <fluentd@googlegroups.com>
# Sat, 19 Dec 2026 03:44:48 GMT
LABEL Description=Fluentd docker image Vendor=Fluent Organization Version=1.19.4
# Sat, 19 Dec 2026 03:44:48 GMT
RUN apt-get update  && apt-get install -y --no-install-recommends             ca-certificates tini  && buildDeps="       make gcc g++ libc-dev       wget bzip2 gnupg dirmngr     "  && apt-get install -y --no-install-recommends $buildDeps  && echo 'gem: --no-document' >> /etc/gemrc  && export MAKEFLAGS=-j$(nproc)  && gem install oj -v 3.17.3  && gem install json -v 2.19.9  && gem install rexml -v 3.4.4  && gem install async -v 2.24.0  && gem install async-http -v 0.89.0  && gem install fluentd -v 1.19.4  && unset MAKEFLAGS  && export GEM_DIR=$(ruby -e 'puts Gem.dir')  && echo GEM_DIR=$GEM_DIR  && rm -rf $GEM_DIR/cache/*.gem  && find $GEM_DIR -maxdepth 3 -type d -name test -or -name ext -or -name spec -or -name benchmark | xargs -r rm -rfv  && find $GEM_DIR -name "*.so" | xargs -r strip  && dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"  && wget -O /tmp/jemalloc-5.3.0.tar.bz2 https://github.com/jemalloc/jemalloc/releases/download/5.3.0/jemalloc-5.3.0.tar.bz2  && cd /tmp && tar -xjf jemalloc-5.3.0.tar.bz2 --no-same-owner && cd jemalloc-5.3.0/  && (echo "je_cv_madv_free=no" > config.cache) && ./configure -C && make  && mv lib/libjemalloc.so.2 /usr/lib  && apt-get purge -y --auto-remove                   -o APT::AutoRemove::RecommendsImportant=false                   $buildDeps                   '*-dev'  && rm -rf /var/lib/apt/lists/*  && rm -rf /tmp/* /var/tmp/* # buildkit
# Sat, 19 Dec 2026 03:44:48 GMT
RUN groupadd -r fluent && useradd -r -g fluent fluent     && mkdir -p /fluentd/log     && mkdir -p /fluentd/etc /fluentd/plugins     && chown -R fluent /fluentd && chgrp -R fluent /fluentd # buildkit
# Sat, 19 Dec 2026 03:44:48 GMT
COPY fluent.conf /fluentd/etc/ # buildkit
# Sat, 19 Dec 2026 03:44:48 GMT
COPY entrypoint.sh /bin/ # buildkit
# Sat, 19 Dec 2026 03:44:48 GMT
ENV FLUENTD_CONF=fluent.conf
# Sat, 19 Dec 2026 03:44:48 GMT
ENV LD_PRELOAD=/usr/lib/libjemalloc.so.2
# Sat, 19 Dec 2026 03:44:48 GMT
EXPOSE map[24224/tcp:{} 5140/tcp:{}]
# Sat, 19 Dec 2026 03:44:48 GMT
USER fluent
# Sat, 19 Dec 2026 03:44:48 GMT
ENTRYPOINT ["tini" "--" "/bin/entrypoint.sh"]
# Sat, 19 Dec 2026 03:44:48 GMT
CMD ["fluentd"]
```

-	Layers:
	-	`sha256:fa3b425bceec8c30f26c22d8a5db7c56ee56338a3482a586601cac5c53df26c6`  
		Last Modified: Sat, 19 Dec 2026 01:16:48 GMT  
		Size: 31.4 MB (31445065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a6fdf82d6fecbfab8b9ff1a6dcca38d267ef39b011be00dadedd86e5b244a7f3`  
		Last Modified: Sat, 19 Dec 2026 03:06:09 GMT  
		Size: 1.2 MB (1245332 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:542f1fcb787824c0eb1fcca3579f80e5bcc4f81aac9f1660fd7c6c0dd3826740`  
		Last Modified: Sat, 19 Dec 2026 03:06:09 GMT  
		Size: 190.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a968658bfd5e76fd8df337ebf9ee41b0e2eb6cbee348dd1eb94c84015252845`  
		Last Modified: Sat, 19 Dec 2026 03:09:01 GMT  
		Size: 37.8 MB (37766809 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ebb888bb68b12c12720346532068ec1d4cad90979fb199d3b343cabbc0633006`  
		Last Modified: Sat, 19 Dec 2026 03:09:00 GMT  
		Size: 143.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f40ed24c1b34d72cb1e60fafc922b6dc9106f4130acbd862fffa56c9a09a596`  
		Last Modified: Sat, 19 Dec 2026 03:45:53 GMT  
		Size: 6.2 MB (6177066 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f83a1951e29703c2f1165dd859e3981c1e8b3c72511de76d1fc4bc0409050c83`  
		Last Modified: Sat, 19 Dec 2026 03:45:52 GMT  
		Size: 1.2 KB (1179 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1f3e65b27305b907ce82aee15eae836af18fcc1d022da4a2066fe583d009d1fb`  
		Last Modified: Sat, 19 Dec 2026 03:45:52 GMT  
		Size: 403.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ec0e62a7cb7879068dc312b3d079a58d3a7b7c456aedbe2f389dce37b848bfda`  
		Last Modified: Sat, 19 Dec 2026 03:45:52 GMT  
		Size: 476.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `fluentd:latest` - unknown; unknown

```console
$ docker pull fluentd@sha256:303783cc15eab9caabb8b05cee7dbdddf8b786f7710b3a648365f1334b9272e7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2318818 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4f3c8d40980b11ce8482156263b6a733d93d3210eaa2f6183dd7094f11d95f2e`

```dockerfile
```

-	Layers:
	-	`sha256:cde534796d480aebb8ec22e84bb38b1fc59e9b0af543d78715782d4d478b3517`  
		Last Modified: Sat, 19 Dec 2026 03:45:52 GMT  
		Size: 2.3 MB (2297528 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f4925ee06d1586bebb24790f2ddc8a1bf61951568c2d8ebf5def83620a7ca475`  
		Last Modified: Sat, 19 Dec 2026 03:45:52 GMT  
		Size: 21.3 KB (21290 bytes)  
		MIME: application/vnd.in-toto+json

### `fluentd:latest` - linux; ppc64le

```console
$ docker pull fluentd@sha256:ddab96d4b0964b8e07a8a06292c3f9877e396fae1f01461a02088f8837ba3fe5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **81.4 MB (81380792 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:10446fb1646a68c230c2fe59ec53029401ae96968e033435093324066f5fa213`
-	Entrypoint: `["tini","--","\/bin\/entrypoint.sh"]`
-	Default Command: `["fluentd"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 09:17:34 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 09:17:34 GMT
RUN set -eux; 	mkdir -p /usr/local/etc; 	echo 'gem: --no-document' >> /usr/local/etc/gemrc # buildkit
# Sat, 19 Dec 2026 09:40:02 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 09:40:02 GMT
ENV RUBY_VERSION=3.4.13
# Sat, 19 Dec 2026 09:40:02 GMT
ENV RUBY_DOWNLOAD_URL=https://cache.ruby-lang.org/pub/ruby/3.4/ruby-3.4.13.tar.xz
# Sat, 19 Dec 2026 09:40:02 GMT
ENV RUBY_DOWNLOAD_SHA256=6474dff9c02ea685fc44877a4807a27366bf109b176dad182108bb8c96d09589
# Sat, 19 Dec 2026 09:40:02 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		dpkg-dev 		libgdbm-dev 		ruby 		autoconf 		bzip2 		g++ 		gcc 		libbz2-dev 		libffi-dev 		libgdbm-compat-dev 		libglib2.0-dev 		libgmp-dev 		libncurses-dev 		libssl-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		wget 		xz-utils 		zlib1g-dev 	; 		rustArch=; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		'amd64') rustArch='x86_64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/x86_64-unknown-linux-gnu/rustup-init'; rustupSha256='20a06e644b0d9bd2fbdbfd52d42540bdde820ea7df86e92e533c073da0cdd43c' ;; 		'arm64') rustArch='aarch64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/aarch64-unknown-linux-gnu/rustup-init'; rustupSha256='e3853c5a252fca15252d07cb23a1bdd9377a8c6f3efa01531109281ae47f841c' ;; 	esac; 		if [ -n "$rustArch" ]; then 		mkdir -p /tmp/rust; 				wget -O /tmp/rust/rustup-init "$rustupUrl"; 		echo "$rustupSha256 */tmp/rust/rustup-init" | sha256sum --check --strict; 		chmod +x /tmp/rust/rustup-init; 				export RUSTUP_HOME='/tmp/rust/rustup' CARGO_HOME='/tmp/rust/cargo'; 		export PATH="$CARGO_HOME/bin:$PATH"; 		/tmp/rust/rustup-init -y --no-modify-path --profile minimal --default-toolchain '1.91.1' --default-host "$rustArch"; 				rustc --version; 		cargo --version; 	fi; 		wget -O ruby.tar.xz "$RUBY_DOWNLOAD_URL"; 	echo "$RUBY_DOWNLOAD_SHA256 *ruby.tar.xz" | sha256sum --check --strict; 		mkdir -p /usr/src/ruby; 	tar -xJf ruby.tar.xz -C /usr/src/ruby --strip-components=1; 	rm ruby.tar.xz; 		cd /usr/src/ruby; 		autoconf; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	export LDFLAGS='-Wl,-z,relro -Wl,-z,now'; 	./configure 		--build="$gnuArch" 		--disable-install-doc 		--enable-shared 		${rustArch:+--enable-yjit} 	; 	make -j "$(nproc)"; 	make install; 		rm -rf /tmp/rust; 	apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		cd /; 	rm -r /usr/src/ruby; 	if dpkg -l | grep -i ruby; then exit 1; fi; 	[ "$(command -v ruby)" = '/usr/local/bin/ruby' ]; 	ruby --version; 	gem --version; 	bundle --version # buildkit
# Sat, 19 Dec 2026 09:40:02 GMT
ENV GEM_HOME=/usr/local/bundle
# Sat, 19 Dec 2026 09:40:02 GMT
ENV BUNDLE_SILENCE_ROOT_WARNING=1 BUNDLE_APP_CONFIG=/usr/local/bundle
# Sat, 19 Dec 2026 09:40:02 GMT
ENV PATH=/usr/local/bundle/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 09:40:03 GMT
RUN set -eux; 	mkdir "$GEM_HOME"; 	chmod 1777 "$GEM_HOME" # buildkit
# Sat, 19 Dec 2026 09:40:03 GMT
CMD ["irb"]
# Sat, 19 Dec 2026 14:29:25 GMT
LABEL maintainer=Fluentd developers <fluentd@googlegroups.com>
# Sat, 19 Dec 2026 14:29:25 GMT
LABEL Description=Fluentd docker image Vendor=Fluent Organization Version=1.19.4
# Sat, 19 Dec 2026 14:29:25 GMT
RUN apt-get update  && apt-get install -y --no-install-recommends             ca-certificates tini  && buildDeps="       make gcc g++ libc-dev       wget bzip2 gnupg dirmngr     "  && apt-get install -y --no-install-recommends $buildDeps  && echo 'gem: --no-document' >> /etc/gemrc  && export MAKEFLAGS=-j$(nproc)  && gem install oj -v 3.17.3  && gem install json -v 2.19.9  && gem install rexml -v 3.4.4  && gem install async -v 2.24.0  && gem install async-http -v 0.89.0  && gem install fluentd -v 1.19.4  && unset MAKEFLAGS  && export GEM_DIR=$(ruby -e 'puts Gem.dir')  && echo GEM_DIR=$GEM_DIR  && rm -rf $GEM_DIR/cache/*.gem  && find $GEM_DIR -maxdepth 3 -type d -name test -or -name ext -or -name spec -or -name benchmark | xargs -r rm -rfv  && find $GEM_DIR -name "*.so" | xargs -r strip  && dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"  && wget -O /tmp/jemalloc-5.3.0.tar.bz2 https://github.com/jemalloc/jemalloc/releases/download/5.3.0/jemalloc-5.3.0.tar.bz2  && cd /tmp && tar -xjf jemalloc-5.3.0.tar.bz2 --no-same-owner && cd jemalloc-5.3.0/  && (echo "je_cv_madv_free=no" > config.cache) && ./configure -C && make  && mv lib/libjemalloc.so.2 /usr/lib  && apt-get purge -y --auto-remove                   -o APT::AutoRemove::RecommendsImportant=false                   $buildDeps                   '*-dev'  && rm -rf /var/lib/apt/lists/*  && rm -rf /tmp/* /var/tmp/* # buildkit
# Sat, 19 Dec 2026 14:29:26 GMT
RUN groupadd -r fluent && useradd -r -g fluent fluent     && mkdir -p /fluentd/log     && mkdir -p /fluentd/etc /fluentd/plugins     && chown -R fluent /fluentd && chgrp -R fluent /fluentd # buildkit
# Sat, 19 Dec 2026 14:29:26 GMT
COPY fluent.conf /fluentd/etc/ # buildkit
# Sat, 19 Dec 2026 14:29:26 GMT
COPY entrypoint.sh /bin/ # buildkit
# Sat, 19 Dec 2026 14:29:26 GMT
ENV FLUENTD_CONF=fluent.conf
# Sat, 19 Dec 2026 14:29:26 GMT
ENV LD_PRELOAD=/usr/lib/libjemalloc.so.2
# Sat, 19 Dec 2026 14:29:26 GMT
EXPOSE map[24224/tcp:{} 5140/tcp:{}]
# Sat, 19 Dec 2026 14:29:26 GMT
USER fluent
# Sat, 19 Dec 2026 14:29:26 GMT
ENTRYPOINT ["tini" "--" "/bin/entrypoint.sh"]
# Sat, 19 Dec 2026 14:29:26 GMT
CMD ["fluentd"]
```

-	Layers:
	-	`sha256:a00ffc9f1441bd3e97b65fb4fe3c14a6963af981adf5b5b920791a131eb2384a`  
		Last Modified: Sat, 19 Dec 2026 01:18:24 GMT  
		Size: 33.7 MB (33738339 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c360fd6cb1ef1712abe90a360c12f932440bd289b36daca38ce3a0d09ba8a320`  
		Last Modified: Sat, 19 Dec 2026 09:23:22 GMT  
		Size: 1.3 MB (1268082 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7a8cc93959937592eeb97c71daa648caced1a043307fe053dd818b06e7802f65`  
		Last Modified: Sat, 19 Dec 2026 09:23:22 GMT  
		Size: 190.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d6d919e52dc46355fc8997539bf8220ecec84a7ce202ea28a78422427f32c0b`  
		Last Modified: Sat, 19 Dec 2026 09:40:32 GMT  
		Size: 39.6 MB (39648193 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2df9b58165515d9319a6953640f97d696da04b23cc0db36a2046bf3fd20d2c9e`  
		Last Modified: Sat, 19 Dec 2026 09:40:31 GMT  
		Size: 142.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:711e473543fb306a377e89547e4e7e5f657ca1b992cc574079d1c3356edbb32a`  
		Last Modified: Sat, 19 Dec 2026 14:30:57 GMT  
		Size: 6.7 MB (6723786 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9abf660bd95c78e8dcd78cfc7f0e083113f25d8c82f64702dc1f0d0f5675ad50`  
		Last Modified: Sat, 19 Dec 2026 14:30:57 GMT  
		Size: 1.2 KB (1177 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3701622acd4858446305d7f73ee370ad9a11a4b3a264d1cd1005bc4fb0143199`  
		Last Modified: Sat, 19 Dec 2026 14:30:57 GMT  
		Size: 405.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6f6f328397a9586365a7754b907b7b713a6011b90b3fe61de22d72d4deff0796`  
		Last Modified: Sat, 19 Dec 2026 14:30:57 GMT  
		Size: 478.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `fluentd:latest` - unknown; unknown

```console
$ docker pull fluentd@sha256:31624cc5f468826b9b0ac5088744348b77eff7ab9a50fc243556a4101bf5eb73
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2325508 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7a241e32e078c816acc4eb7232a3c6bce396b93fd0de6cf4bbc70b629e065209`

```dockerfile
```

-	Layers:
	-	`sha256:29b480990231b8532e3ba9a8366595ffaa96852732db6f9dde8fced0560a2863`  
		Last Modified: Sat, 19 Dec 2026 14:30:57 GMT  
		Size: 2.3 MB (2304127 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0a91acb725517b35662c4b6c8e4ec0bd635205b11f037aadd9754db4a68bdf21`  
		Last Modified: Sat, 19 Dec 2026 14:30:57 GMT  
		Size: 21.4 KB (21381 bytes)  
		MIME: application/vnd.in-toto+json

### `fluentd:latest` - linux; s390x

```console
$ docker pull fluentd@sha256:fc20a2a1074c44a4445bd5b0da3e7ef88f11118310b1fbb443abb721b107ecdc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **77.1 MB (77138613 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:87edb08ff8e56ac41f7cfac620332e74cd46e8683f8105282a8ce696fd445311`
-	Entrypoint: `["tini","--","\/bin\/entrypoint.sh"]`
-	Default Command: `["fluentd"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:59:11 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:59:11 GMT
RUN set -eux; 	mkdir -p /usr/local/etc; 	echo 'gem: --no-document' >> /usr/local/etc/gemrc # buildkit
# Sat, 19 Dec 2026 04:10:35 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 04:10:35 GMT
ENV RUBY_VERSION=3.4.13
# Sat, 19 Dec 2026 04:10:35 GMT
ENV RUBY_DOWNLOAD_URL=https://cache.ruby-lang.org/pub/ruby/3.4/ruby-3.4.13.tar.xz
# Sat, 19 Dec 2026 04:10:35 GMT
ENV RUBY_DOWNLOAD_SHA256=6474dff9c02ea685fc44877a4807a27366bf109b176dad182108bb8c96d09589
# Sat, 19 Dec 2026 04:10:35 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		dpkg-dev 		libgdbm-dev 		ruby 		autoconf 		bzip2 		g++ 		gcc 		libbz2-dev 		libffi-dev 		libgdbm-compat-dev 		libglib2.0-dev 		libgmp-dev 		libncurses-dev 		libssl-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		wget 		xz-utils 		zlib1g-dev 	; 		rustArch=; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		'amd64') rustArch='x86_64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/x86_64-unknown-linux-gnu/rustup-init'; rustupSha256='20a06e644b0d9bd2fbdbfd52d42540bdde820ea7df86e92e533c073da0cdd43c' ;; 		'arm64') rustArch='aarch64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/aarch64-unknown-linux-gnu/rustup-init'; rustupSha256='e3853c5a252fca15252d07cb23a1bdd9377a8c6f3efa01531109281ae47f841c' ;; 	esac; 		if [ -n "$rustArch" ]; then 		mkdir -p /tmp/rust; 				wget -O /tmp/rust/rustup-init "$rustupUrl"; 		echo "$rustupSha256 */tmp/rust/rustup-init" | sha256sum --check --strict; 		chmod +x /tmp/rust/rustup-init; 				export RUSTUP_HOME='/tmp/rust/rustup' CARGO_HOME='/tmp/rust/cargo'; 		export PATH="$CARGO_HOME/bin:$PATH"; 		/tmp/rust/rustup-init -y --no-modify-path --profile minimal --default-toolchain '1.91.1' --default-host "$rustArch"; 				rustc --version; 		cargo --version; 	fi; 		wget -O ruby.tar.xz "$RUBY_DOWNLOAD_URL"; 	echo "$RUBY_DOWNLOAD_SHA256 *ruby.tar.xz" | sha256sum --check --strict; 		mkdir -p /usr/src/ruby; 	tar -xJf ruby.tar.xz -C /usr/src/ruby --strip-components=1; 	rm ruby.tar.xz; 		cd /usr/src/ruby; 		autoconf; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	export LDFLAGS='-Wl,-z,relro -Wl,-z,now'; 	./configure 		--build="$gnuArch" 		--disable-install-doc 		--enable-shared 		${rustArch:+--enable-yjit} 	; 	make -j "$(nproc)"; 	make install; 		rm -rf /tmp/rust; 	apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		cd /; 	rm -r /usr/src/ruby; 	if dpkg -l | grep -i ruby; then exit 1; fi; 	[ "$(command -v ruby)" = '/usr/local/bin/ruby' ]; 	ruby --version; 	gem --version; 	bundle --version # buildkit
# Sat, 19 Dec 2026 04:10:35 GMT
ENV GEM_HOME=/usr/local/bundle
# Sat, 19 Dec 2026 04:10:35 GMT
ENV BUNDLE_SILENCE_ROOT_WARNING=1 BUNDLE_APP_CONFIG=/usr/local/bundle
# Sat, 19 Dec 2026 04:10:35 GMT
ENV PATH=/usr/local/bundle/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 04:10:35 GMT
RUN set -eux; 	mkdir "$GEM_HOME"; 	chmod 1777 "$GEM_HOME" # buildkit
# Sat, 19 Dec 2026 04:10:35 GMT
CMD ["irb"]
# Sat, 19 Dec 2026 05:17:24 GMT
LABEL maintainer=Fluentd developers <fluentd@googlegroups.com>
# Sat, 19 Dec 2026 05:17:24 GMT
LABEL Description=Fluentd docker image Vendor=Fluent Organization Version=1.19.4
# Sat, 19 Dec 2026 05:17:24 GMT
RUN apt-get update  && apt-get install -y --no-install-recommends             ca-certificates tini  && buildDeps="       make gcc g++ libc-dev       wget bzip2 gnupg dirmngr     "  && apt-get install -y --no-install-recommends $buildDeps  && echo 'gem: --no-document' >> /etc/gemrc  && export MAKEFLAGS=-j$(nproc)  && gem install oj -v 3.17.3  && gem install json -v 2.19.9  && gem install rexml -v 3.4.4  && gem install async -v 2.24.0  && gem install async-http -v 0.89.0  && gem install fluentd -v 1.19.4  && unset MAKEFLAGS  && export GEM_DIR=$(ruby -e 'puts Gem.dir')  && echo GEM_DIR=$GEM_DIR  && rm -rf $GEM_DIR/cache/*.gem  && find $GEM_DIR -maxdepth 3 -type d -name test -or -name ext -or -name spec -or -name benchmark | xargs -r rm -rfv  && find $GEM_DIR -name "*.so" | xargs -r strip  && dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"  && wget -O /tmp/jemalloc-5.3.0.tar.bz2 https://github.com/jemalloc/jemalloc/releases/download/5.3.0/jemalloc-5.3.0.tar.bz2  && cd /tmp && tar -xjf jemalloc-5.3.0.tar.bz2 --no-same-owner && cd jemalloc-5.3.0/  && (echo "je_cv_madv_free=no" > config.cache) && ./configure -C && make  && mv lib/libjemalloc.so.2 /usr/lib  && apt-get purge -y --auto-remove                   -o APT::AutoRemove::RecommendsImportant=false                   $buildDeps                   '*-dev'  && rm -rf /var/lib/apt/lists/*  && rm -rf /tmp/* /var/tmp/* # buildkit
# Sat, 19 Dec 2026 05:17:24 GMT
RUN groupadd -r fluent && useradd -r -g fluent fluent     && mkdir -p /fluentd/log     && mkdir -p /fluentd/etc /fluentd/plugins     && chown -R fluent /fluentd && chgrp -R fluent /fluentd # buildkit
# Sat, 19 Dec 2026 05:17:25 GMT
COPY fluent.conf /fluentd/etc/ # buildkit
# Sat, 19 Dec 2026 05:17:25 GMT
COPY entrypoint.sh /bin/ # buildkit
# Sat, 19 Dec 2026 05:17:25 GMT
ENV FLUENTD_CONF=fluent.conf
# Sat, 19 Dec 2026 05:17:25 GMT
ENV LD_PRELOAD=/usr/lib/libjemalloc.so.2
# Sat, 19 Dec 2026 05:17:25 GMT
EXPOSE map[24224/tcp:{} 5140/tcp:{}]
# Sat, 19 Dec 2026 05:17:25 GMT
USER fluent
# Sat, 19 Dec 2026 05:17:25 GMT
ENTRYPOINT ["tini" "--" "/bin/entrypoint.sh"]
# Sat, 19 Dec 2026 05:17:25 GMT
CMD ["fluentd"]
```

-	Layers:
	-	`sha256:f125d8b13baf3a55a16153639c3289f9c3c054b56d62c9ffad887c39f55b6ce5`  
		Last Modified: Sat, 19 Dec 2026 01:16:26 GMT  
		Size: 30.0 MB (29994235 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20fe27accf04934750e006a3cd4faf936631a1f9b3958aacee6a648a0adf35b7`  
		Last Modified: Sat, 19 Dec 2026 04:03:02 GMT  
		Size: 1.3 MB (1251345 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2abd87554b452adda0c13228a4d03329067a19ca5999820b04b5cb398fef2079`  
		Last Modified: Sat, 19 Dec 2026 04:03:02 GMT  
		Size: 188.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba14998c2edade98a14703a983eb82a2abdcdd4f2ac941fdbfc2ac1c9b1602ad`  
		Last Modified: Sat, 19 Dec 2026 04:10:59 GMT  
		Size: 39.3 MB (39322273 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9d2f219cc7da7c97a23676ae0779609158284379af0ce4bfd1d206ffa2f3755`  
		Last Modified: Sat, 19 Dec 2026 04:10:58 GMT  
		Size: 143.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:95519e2e587d83e5714e224528277acb579cc1a81e0fffbf280c60788649f669`  
		Last Modified: Sat, 19 Dec 2026 05:18:14 GMT  
		Size: 6.6 MB (6568367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:63a2ec46f66931bbaa39947d7c9d3a7c38446d0d3059be0ed835caa0eaf68940`  
		Last Modified: Sat, 19 Dec 2026 05:18:13 GMT  
		Size: 1.2 KB (1181 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e0cff2f54868a76a82ab5f1d2aa52d842f9810c47028a16aedea492bd0de2b7`  
		Last Modified: Sat, 19 Dec 2026 05:18:13 GMT  
		Size: 404.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9a4de27e72d9a070978f01b1e28a958b1e90081f86a06bbda875bc54333f047f`  
		Last Modified: Sat, 19 Dec 2026 05:18:13 GMT  
		Size: 477.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `fluentd:latest` - unknown; unknown

```console
$ docker pull fluentd@sha256:2f70e680e94f976354842c5fef59ba683120f7303696a26e36691de0ef3637f0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2323198 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ea707045c71e84b1fda2665a5b36a688359168f9949583c8435daf080593b1aa`

```dockerfile
```

-	Layers:
	-	`sha256:107dbe673695a85feeb5f5471b8f4b227d0d7d2259cfe718f9faa4e2b742e46c`  
		Last Modified: Sat, 19 Dec 2026 05:18:13 GMT  
		Size: 2.3 MB (2301869 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:21b78bf3b3223fea5f12fd1d9975ca3775f6b05b717c57ce029f02a6b9e5ab1c`  
		Last Modified: Sat, 19 Dec 2026 05:18:13 GMT  
		Size: 21.3 KB (21329 bytes)  
		MIME: application/vnd.in-toto+json

## `fluentd:v1.19-1`

```console
$ docker pull fluentd@sha256:62c7d143556fb6ba07eb04b2daf7a942ac926c0c1dc4a63d78ab1720b0678ad4
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 14
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v5
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown
	-	linux; s390x
	-	unknown; unknown

### `fluentd:v1.19-1` - linux; amd64

```console
$ docker pull fluentd@sha256:eb6716a85934f76abb6f16fccc5b30d3fdc1676a480b4c6c2dcad99aba7bfd16
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **79.6 MB (79607972 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d9964677414225bd6cf8dcbe113318e67ace4dc892952840025a87fe7ab24993`
-	Entrypoint: `["tini","--","\/bin\/entrypoint.sh"]`
-	Default Command: `["fluentd"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:01:45 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:01:45 GMT
RUN set -eux; 	mkdir -p /usr/local/etc; 	echo 'gem: --no-document' >> /usr/local/etc/gemrc # buildkit
# Sat, 19 Dec 2026 03:07:45 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 03:07:45 GMT
ENV RUBY_VERSION=3.4.13
# Sat, 19 Dec 2026 03:07:45 GMT
ENV RUBY_DOWNLOAD_URL=https://cache.ruby-lang.org/pub/ruby/3.4/ruby-3.4.13.tar.xz
# Sat, 19 Dec 2026 03:07:45 GMT
ENV RUBY_DOWNLOAD_SHA256=6474dff9c02ea685fc44877a4807a27366bf109b176dad182108bb8c96d09589
# Sat, 19 Dec 2026 03:07:45 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		dpkg-dev 		libgdbm-dev 		ruby 		autoconf 		bzip2 		g++ 		gcc 		libbz2-dev 		libffi-dev 		libgdbm-compat-dev 		libglib2.0-dev 		libgmp-dev 		libncurses-dev 		libssl-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		wget 		xz-utils 		zlib1g-dev 	; 		rustArch=; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		'amd64') rustArch='x86_64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/x86_64-unknown-linux-gnu/rustup-init'; rustupSha256='20a06e644b0d9bd2fbdbfd52d42540bdde820ea7df86e92e533c073da0cdd43c' ;; 		'arm64') rustArch='aarch64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/aarch64-unknown-linux-gnu/rustup-init'; rustupSha256='e3853c5a252fca15252d07cb23a1bdd9377a8c6f3efa01531109281ae47f841c' ;; 	esac; 		if [ -n "$rustArch" ]; then 		mkdir -p /tmp/rust; 				wget -O /tmp/rust/rustup-init "$rustupUrl"; 		echo "$rustupSha256 */tmp/rust/rustup-init" | sha256sum --check --strict; 		chmod +x /tmp/rust/rustup-init; 				export RUSTUP_HOME='/tmp/rust/rustup' CARGO_HOME='/tmp/rust/cargo'; 		export PATH="$CARGO_HOME/bin:$PATH"; 		/tmp/rust/rustup-init -y --no-modify-path --profile minimal --default-toolchain '1.91.1' --default-host "$rustArch"; 				rustc --version; 		cargo --version; 	fi; 		wget -O ruby.tar.xz "$RUBY_DOWNLOAD_URL"; 	echo "$RUBY_DOWNLOAD_SHA256 *ruby.tar.xz" | sha256sum --check --strict; 		mkdir -p /usr/src/ruby; 	tar -xJf ruby.tar.xz -C /usr/src/ruby --strip-components=1; 	rm ruby.tar.xz; 		cd /usr/src/ruby; 		autoconf; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	export LDFLAGS='-Wl,-z,relro -Wl,-z,now'; 	./configure 		--build="$gnuArch" 		--disable-install-doc 		--enable-shared 		${rustArch:+--enable-yjit} 	; 	make -j "$(nproc)"; 	make install; 		rm -rf /tmp/rust; 	apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		cd /; 	rm -r /usr/src/ruby; 	if dpkg -l | grep -i ruby; then exit 1; fi; 	[ "$(command -v ruby)" = '/usr/local/bin/ruby' ]; 	ruby --version; 	gem --version; 	bundle --version # buildkit
# Sat, 19 Dec 2026 03:07:45 GMT
ENV GEM_HOME=/usr/local/bundle
# Sat, 19 Dec 2026 03:07:45 GMT
ENV BUNDLE_SILENCE_ROOT_WARNING=1 BUNDLE_APP_CONFIG=/usr/local/bundle
# Sat, 19 Dec 2026 03:07:45 GMT
ENV PATH=/usr/local/bundle/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:07:45 GMT
RUN set -eux; 	mkdir "$GEM_HOME"; 	chmod 1777 "$GEM_HOME" # buildkit
# Sat, 19 Dec 2026 03:07:45 GMT
CMD ["irb"]
# Sat, 19 Dec 2026 03:48:33 GMT
LABEL maintainer=Fluentd developers <fluentd@googlegroups.com>
# Sat, 19 Dec 2026 03:48:33 GMT
LABEL Description=Fluentd docker image Vendor=Fluent Organization Version=1.19.4
# Sat, 19 Dec 2026 03:48:33 GMT
RUN apt-get update  && apt-get install -y --no-install-recommends             ca-certificates tini  && buildDeps="       make gcc g++ libc-dev       wget bzip2 gnupg dirmngr     "  && apt-get install -y --no-install-recommends $buildDeps  && echo 'gem: --no-document' >> /etc/gemrc  && export MAKEFLAGS=-j$(nproc)  && gem install oj -v 3.17.3  && gem install json -v 2.19.9  && gem install rexml -v 3.4.4  && gem install async -v 2.24.0  && gem install async-http -v 0.89.0  && gem install fluentd -v 1.19.4  && unset MAKEFLAGS  && export GEM_DIR=$(ruby -e 'puts Gem.dir')  && echo GEM_DIR=$GEM_DIR  && rm -rf $GEM_DIR/cache/*.gem  && find $GEM_DIR -maxdepth 3 -type d -name test -or -name ext -or -name spec -or -name benchmark | xargs -r rm -rfv  && find $GEM_DIR -name "*.so" | xargs -r strip  && dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"  && wget -O /tmp/jemalloc-5.3.0.tar.bz2 https://github.com/jemalloc/jemalloc/releases/download/5.3.0/jemalloc-5.3.0.tar.bz2  && cd /tmp && tar -xjf jemalloc-5.3.0.tar.bz2 --no-same-owner && cd jemalloc-5.3.0/  && (echo "je_cv_madv_free=no" > config.cache) && ./configure -C && make  && mv lib/libjemalloc.so.2 /usr/lib  && apt-get purge -y --auto-remove                   -o APT::AutoRemove::RecommendsImportant=false                   $buildDeps                   '*-dev'  && rm -rf /var/lib/apt/lists/*  && rm -rf /tmp/* /var/tmp/* # buildkit
# Sat, 19 Dec 2026 03:48:34 GMT
RUN groupadd -r fluent && useradd -r -g fluent fluent     && mkdir -p /fluentd/log     && mkdir -p /fluentd/etc /fluentd/plugins     && chown -R fluent /fluentd && chgrp -R fluent /fluentd # buildkit
# Sat, 19 Dec 2026 03:48:34 GMT
COPY fluent.conf /fluentd/etc/ # buildkit
# Sat, 19 Dec 2026 03:48:34 GMT
COPY entrypoint.sh /bin/ # buildkit
# Sat, 19 Dec 2026 03:48:34 GMT
ENV FLUENTD_CONF=fluent.conf
# Sat, 19 Dec 2026 03:48:34 GMT
ENV LD_PRELOAD=/usr/lib/libjemalloc.so.2
# Sat, 19 Dec 2026 03:48:34 GMT
EXPOSE map[24224/tcp:{} 5140/tcp:{}]
# Sat, 19 Dec 2026 03:48:34 GMT
USER fluent
# Sat, 19 Dec 2026 03:48:34 GMT
ENTRYPOINT ["tini" "--" "/bin/entrypoint.sh"]
# Sat, 19 Dec 2026 03:48:34 GMT
CMD ["fluentd"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5d1736fe17724b96bbffad4e2b42a74437218dd829dd59f39e8249311e0b754c`  
		Last Modified: Sat, 19 Dec 2026 03:05:13 GMT  
		Size: 1.2 MB (1237122 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fbd736b03abc21ee3974a3794264e91a6cfd56b19f9912d185704cdaaf58c496`  
		Last Modified: Sat, 19 Dec 2026 03:05:13 GMT  
		Size: 189.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b4b99416c2d0f93523a92b4cabd63c01a1ba8a6c73568d3aa2caaf747cde677`  
		Last Modified: Sat, 19 Dec 2026 03:08:00 GMT  
		Size: 42.2 MB (42233650 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e72793ab26bb2a9df9c0020c26cf4417840c69736180daf81d00710490c0d5c`  
		Last Modified: Sat, 19 Dec 2026 03:07:58 GMT  
		Size: 143.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ab9c3ad09bc3cac8c1f57d5e3a735cfdc84f92e10e2d07f981c1d525d59efb5`  
		Last Modified: Sat, 19 Dec 2026 03:49:22 GMT  
		Size: 6.2 MB (6204996 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e4d21c1d78d370550029d2bfefb81aa95e6b09c283ca1a27b0fcf72a14a65d0`  
		Last Modified: Sat, 19 Dec 2026 03:49:22 GMT  
		Size: 1.2 KB (1179 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:21d906e30905133b67a6c85345396b13d661aa325ecca9222605d432790d65fc`  
		Last Modified: Sat, 19 Dec 2026 03:49:22 GMT  
		Size: 401.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d82e2b0d126c3a5a140671694dbc80193909e5b91ce40db888c025bd818af15`  
		Last Modified: Sat, 19 Dec 2026 03:49:22 GMT  
		Size: 477.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `fluentd:v1.19-1` - unknown; unknown

```console
$ docker pull fluentd@sha256:2e59e9d216a40422c9d45aaafdd53ba5f7d0dc0f6ba4ea0a1563ac149bb67729
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2321753 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:aa6e1bd346d92544aee404473541c684b7fd80e51a3e60e752685b5535a04e51`

```dockerfile
```

-	Layers:
	-	`sha256:25353baccecdfee314e5e2296edd3e74eaaec92b10b68492899d23b8302c2622`  
		Last Modified: Sat, 19 Dec 2026 03:49:22 GMT  
		Size: 2.3 MB (2300424 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:aeb26c41a05fc2a4d4b5dd85a7b0d566ce1525a215bad7d012b1ab0c51efe3d5`  
		Last Modified: Sat, 19 Dec 2026 03:49:22 GMT  
		Size: 21.3 KB (21329 bytes)  
		MIME: application/vnd.in-toto+json

### `fluentd:v1.19-1` - linux; arm variant v5

```console
$ docker pull fluentd@sha256:c443dc18d9bfbff2a500b99156d8543b4fe1b6bb9a88d7656ef3487a3ded1151
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **73.4 MB (73422493 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a416bd3dcf963a1068c3ce95d5db0d9642f60014b51e11f8f36bf89f5213448d`
-	Entrypoint: `["tini","--","\/bin\/entrypoint.sh"]`
-	Default Command: `["fluentd"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armel' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:00:48 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:00:48 GMT
RUN set -eux; 	mkdir -p /usr/local/etc; 	echo 'gem: --no-document' >> /usr/local/etc/gemrc # buildkit
# Sat, 19 Dec 2026 03:03:59 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 03:03:59 GMT
ENV RUBY_VERSION=3.4.13
# Sat, 19 Dec 2026 03:03:59 GMT
ENV RUBY_DOWNLOAD_URL=https://cache.ruby-lang.org/pub/ruby/3.4/ruby-3.4.13.tar.xz
# Sat, 19 Dec 2026 03:03:59 GMT
ENV RUBY_DOWNLOAD_SHA256=6474dff9c02ea685fc44877a4807a27366bf109b176dad182108bb8c96d09589
# Sat, 19 Dec 2026 03:03:59 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		dpkg-dev 		libgdbm-dev 		ruby 		autoconf 		bzip2 		g++ 		gcc 		libbz2-dev 		libffi-dev 		libgdbm-compat-dev 		libglib2.0-dev 		libgmp-dev 		libncurses-dev 		libssl-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		wget 		xz-utils 		zlib1g-dev 	; 		rustArch=; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		'amd64') rustArch='x86_64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/x86_64-unknown-linux-gnu/rustup-init'; rustupSha256='20a06e644b0d9bd2fbdbfd52d42540bdde820ea7df86e92e533c073da0cdd43c' ;; 		'arm64') rustArch='aarch64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/aarch64-unknown-linux-gnu/rustup-init'; rustupSha256='e3853c5a252fca15252d07cb23a1bdd9377a8c6f3efa01531109281ae47f841c' ;; 	esac; 		if [ -n "$rustArch" ]; then 		mkdir -p /tmp/rust; 				wget -O /tmp/rust/rustup-init "$rustupUrl"; 		echo "$rustupSha256 */tmp/rust/rustup-init" | sha256sum --check --strict; 		chmod +x /tmp/rust/rustup-init; 				export RUSTUP_HOME='/tmp/rust/rustup' CARGO_HOME='/tmp/rust/cargo'; 		export PATH="$CARGO_HOME/bin:$PATH"; 		/tmp/rust/rustup-init -y --no-modify-path --profile minimal --default-toolchain '1.91.1' --default-host "$rustArch"; 				rustc --version; 		cargo --version; 	fi; 		wget -O ruby.tar.xz "$RUBY_DOWNLOAD_URL"; 	echo "$RUBY_DOWNLOAD_SHA256 *ruby.tar.xz" | sha256sum --check --strict; 		mkdir -p /usr/src/ruby; 	tar -xJf ruby.tar.xz -C /usr/src/ruby --strip-components=1; 	rm ruby.tar.xz; 		cd /usr/src/ruby; 		autoconf; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	export LDFLAGS='-Wl,-z,relro -Wl,-z,now'; 	./configure 		--build="$gnuArch" 		--disable-install-doc 		--enable-shared 		${rustArch:+--enable-yjit} 	; 	make -j "$(nproc)"; 	make install; 		rm -rf /tmp/rust; 	apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		cd /; 	rm -r /usr/src/ruby; 	if dpkg -l | grep -i ruby; then exit 1; fi; 	[ "$(command -v ruby)" = '/usr/local/bin/ruby' ]; 	ruby --version; 	gem --version; 	bundle --version # buildkit
# Sat, 19 Dec 2026 03:03:59 GMT
ENV GEM_HOME=/usr/local/bundle
# Sat, 19 Dec 2026 03:03:59 GMT
ENV BUNDLE_SILENCE_ROOT_WARNING=1 BUNDLE_APP_CONFIG=/usr/local/bundle
# Sat, 19 Dec 2026 03:03:59 GMT
ENV PATH=/usr/local/bundle/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:03:59 GMT
RUN set -eux; 	mkdir "$GEM_HOME"; 	chmod 1777 "$GEM_HOME" # buildkit
# Sat, 19 Dec 2026 03:03:59 GMT
CMD ["irb"]
# Sat, 19 Dec 2026 04:25:30 GMT
LABEL maintainer=Fluentd developers <fluentd@googlegroups.com>
# Sat, 19 Dec 2026 04:25:30 GMT
LABEL Description=Fluentd docker image Vendor=Fluent Organization Version=1.19.4
# Sat, 19 Dec 2026 04:25:30 GMT
RUN apt-get update  && apt-get install -y --no-install-recommends             ca-certificates tini  && buildDeps="       make gcc g++ libc-dev       wget bzip2 gnupg dirmngr     "  && apt-get install -y --no-install-recommends $buildDeps  && echo 'gem: --no-document' >> /etc/gemrc  && export MAKEFLAGS=-j$(nproc)  && gem install oj -v 3.17.3  && gem install json -v 2.19.9  && gem install rexml -v 3.4.4  && gem install async -v 2.24.0  && gem install async-http -v 0.89.0  && gem install fluentd -v 1.19.4  && unset MAKEFLAGS  && export GEM_DIR=$(ruby -e 'puts Gem.dir')  && echo GEM_DIR=$GEM_DIR  && rm -rf $GEM_DIR/cache/*.gem  && find $GEM_DIR -maxdepth 3 -type d -name test -or -name ext -or -name spec -or -name benchmark | xargs -r rm -rfv  && find $GEM_DIR -name "*.so" | xargs -r strip  && dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"  && wget -O /tmp/jemalloc-5.3.0.tar.bz2 https://github.com/jemalloc/jemalloc/releases/download/5.3.0/jemalloc-5.3.0.tar.bz2  && cd /tmp && tar -xjf jemalloc-5.3.0.tar.bz2 --no-same-owner && cd jemalloc-5.3.0/  && (echo "je_cv_madv_free=no" > config.cache) && ./configure -C && make  && mv lib/libjemalloc.so.2 /usr/lib  && apt-get purge -y --auto-remove                   -o APT::AutoRemove::RecommendsImportant=false                   $buildDeps                   '*-dev'  && rm -rf /var/lib/apt/lists/*  && rm -rf /tmp/* /var/tmp/* # buildkit
# Sat, 19 Dec 2026 04:25:31 GMT
RUN groupadd -r fluent && useradd -r -g fluent fluent     && mkdir -p /fluentd/log     && mkdir -p /fluentd/etc /fluentd/plugins     && chown -R fluent /fluentd && chgrp -R fluent /fluentd # buildkit
# Sat, 19 Dec 2026 04:25:31 GMT
COPY fluent.conf /fluentd/etc/ # buildkit
# Sat, 19 Dec 2026 04:25:31 GMT
COPY entrypoint.sh /bin/ # buildkit
# Sat, 19 Dec 2026 04:25:31 GMT
ENV FLUENTD_CONF=fluent.conf
# Sat, 19 Dec 2026 04:25:31 GMT
ENV LD_PRELOAD=/usr/lib/libjemalloc.so.2
# Sat, 19 Dec 2026 04:25:31 GMT
EXPOSE map[24224/tcp:{} 5140/tcp:{}]
# Sat, 19 Dec 2026 04:25:31 GMT
USER fluent
# Sat, 19 Dec 2026 04:25:31 GMT
ENTRYPOINT ["tini" "--" "/bin/entrypoint.sh"]
# Sat, 19 Dec 2026 04:25:31 GMT
CMD ["fluentd"]
```

-	Layers:
	-	`sha256:3d0dabce55fb6fcd7ffd88ac78361d9c054eb1f9df99ca2b138f247463822874`  
		Last Modified: Sat, 19 Dec 2026 01:14:59 GMT  
		Size: 28.1 MB (28096397 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7fd69832e917a4028c8b789bd4817fda7d1b9db958cea4f6816623908cb0964a`  
		Last Modified: Sat, 19 Dec 2026 03:04:14 GMT  
		Size: 1.2 MB (1221416 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c0a1e3339b299ad58261797ee72fc4bfdc37475651a004edd60885a06fe28086`  
		Last Modified: Sat, 19 Dec 2026 03:04:14 GMT  
		Size: 189.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8154ed1c77fe8fc9a5ce52d7d533b0644cb7d0264fdafd52251969c8374ea3a1`  
		Last Modified: Sat, 19 Dec 2026 03:04:15 GMT  
		Size: 38.0 MB (38010928 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:720f5c116841dbedb35ed12b1c18f7dd478a16588538bd6dada504b607dfd722`  
		Last Modified: Sat, 19 Dec 2026 03:04:14 GMT  
		Size: 141.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2eb7e2750429650c9cefb9d57158c37d91c7d1534e96058d72d1bbfd48289496`  
		Last Modified: Sat, 19 Dec 2026 04:26:31 GMT  
		Size: 6.1 MB (6091360 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c4cef9fe8958e966f47a3d8b3b4fa4e40b511648cd08d6beee2fb1e91d5493d8`  
		Last Modified: Sat, 19 Dec 2026 04:26:31 GMT  
		Size: 1.2 KB (1181 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:271c4b8fdb266db2d28e71b031c9f04c2c7bd187b5d7564b06650412da2fbda4`  
		Last Modified: Sat, 19 Dec 2026 04:26:31 GMT  
		Size: 403.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d5ff1c5f75630d1bdfdc68545099601eb0e87b9a64ad2f6f3cb400cabcabd33f`  
		Last Modified: Sat, 19 Dec 2026 04:26:31 GMT  
		Size: 478.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `fluentd:v1.19-1` - unknown; unknown

```console
$ docker pull fluentd@sha256:f31024192d9165b17c751eca8350e61b9951ebbd0e41aae42f05d774d4b446be
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2326286 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b9c1411b35152f8df17ae85115b043009cabd8cc625fa319819d6f333e03c514`

```dockerfile
```

-	Layers:
	-	`sha256:30fd04e9d6fccbc582da5e06cd24a9f4eb519c0fb49059b2672b990e41f7af59`  
		Last Modified: Sat, 19 Dec 2026 04:26:31 GMT  
		Size: 2.3 MB (2304856 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:88a39ce59fd97414e36aadcb114cd02ebd5a7c72650b4abbc2a43b75e5f4dca1`  
		Last Modified: Sat, 19 Dec 2026 04:26:31 GMT  
		Size: 21.4 KB (21430 bytes)  
		MIME: application/vnd.in-toto+json

### `fluentd:v1.19-1` - linux; arm variant v7

```console
$ docker pull fluentd@sha256:43f33f480d4b2c5c171fa2e74aca05643a175de13b2d89c60c0c4f981f55a5a3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **71.3 MB (71281870 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ec35a9c25cc5a8135fd54f35724cd095173e2d65bb24a664086e3777d3dccbb2`
-	Entrypoint: `["tini","--","\/bin\/entrypoint.sh"]`
-	Default Command: `["fluentd"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:45:06 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:45:06 GMT
RUN set -eux; 	mkdir -p /usr/local/etc; 	echo 'gem: --no-document' >> /usr/local/etc/gemrc # buildkit
# Sat, 19 Dec 2026 03:54:49 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 03:54:49 GMT
ENV RUBY_VERSION=3.4.13
# Sat, 19 Dec 2026 03:54:49 GMT
ENV RUBY_DOWNLOAD_URL=https://cache.ruby-lang.org/pub/ruby/3.4/ruby-3.4.13.tar.xz
# Sat, 19 Dec 2026 03:54:49 GMT
ENV RUBY_DOWNLOAD_SHA256=6474dff9c02ea685fc44877a4807a27366bf109b176dad182108bb8c96d09589
# Sat, 19 Dec 2026 03:54:49 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		dpkg-dev 		libgdbm-dev 		ruby 		autoconf 		bzip2 		g++ 		gcc 		libbz2-dev 		libffi-dev 		libgdbm-compat-dev 		libglib2.0-dev 		libgmp-dev 		libncurses-dev 		libssl-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		wget 		xz-utils 		zlib1g-dev 	; 		rustArch=; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		'amd64') rustArch='x86_64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/x86_64-unknown-linux-gnu/rustup-init'; rustupSha256='20a06e644b0d9bd2fbdbfd52d42540bdde820ea7df86e92e533c073da0cdd43c' ;; 		'arm64') rustArch='aarch64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/aarch64-unknown-linux-gnu/rustup-init'; rustupSha256='e3853c5a252fca15252d07cb23a1bdd9377a8c6f3efa01531109281ae47f841c' ;; 	esac; 		if [ -n "$rustArch" ]; then 		mkdir -p /tmp/rust; 				wget -O /tmp/rust/rustup-init "$rustupUrl"; 		echo "$rustupSha256 */tmp/rust/rustup-init" | sha256sum --check --strict; 		chmod +x /tmp/rust/rustup-init; 				export RUSTUP_HOME='/tmp/rust/rustup' CARGO_HOME='/tmp/rust/cargo'; 		export PATH="$CARGO_HOME/bin:$PATH"; 		/tmp/rust/rustup-init -y --no-modify-path --profile minimal --default-toolchain '1.91.1' --default-host "$rustArch"; 				rustc --version; 		cargo --version; 	fi; 		wget -O ruby.tar.xz "$RUBY_DOWNLOAD_URL"; 	echo "$RUBY_DOWNLOAD_SHA256 *ruby.tar.xz" | sha256sum --check --strict; 		mkdir -p /usr/src/ruby; 	tar -xJf ruby.tar.xz -C /usr/src/ruby --strip-components=1; 	rm ruby.tar.xz; 		cd /usr/src/ruby; 		autoconf; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	export LDFLAGS='-Wl,-z,relro -Wl,-z,now'; 	./configure 		--build="$gnuArch" 		--disable-install-doc 		--enable-shared 		${rustArch:+--enable-yjit} 	; 	make -j "$(nproc)"; 	make install; 		rm -rf /tmp/rust; 	apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		cd /; 	rm -r /usr/src/ruby; 	if dpkg -l | grep -i ruby; then exit 1; fi; 	[ "$(command -v ruby)" = '/usr/local/bin/ruby' ]; 	ruby --version; 	gem --version; 	bundle --version # buildkit
# Sat, 19 Dec 2026 03:54:49 GMT
ENV GEM_HOME=/usr/local/bundle
# Sat, 19 Dec 2026 03:54:49 GMT
ENV BUNDLE_SILENCE_ROOT_WARNING=1 BUNDLE_APP_CONFIG=/usr/local/bundle
# Sat, 19 Dec 2026 03:54:49 GMT
ENV PATH=/usr/local/bundle/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:54:49 GMT
RUN set -eux; 	mkdir "$GEM_HOME"; 	chmod 1777 "$GEM_HOME" # buildkit
# Sat, 19 Dec 2026 03:54:49 GMT
CMD ["irb"]
# Sat, 19 Dec 2026 04:51:25 GMT
LABEL maintainer=Fluentd developers <fluentd@googlegroups.com>
# Sat, 19 Dec 2026 04:51:25 GMT
LABEL Description=Fluentd docker image Vendor=Fluent Organization Version=1.19.4
# Sat, 19 Dec 2026 04:51:25 GMT
RUN apt-get update  && apt-get install -y --no-install-recommends             ca-certificates tini  && buildDeps="       make gcc g++ libc-dev       wget bzip2 gnupg dirmngr     "  && apt-get install -y --no-install-recommends $buildDeps  && echo 'gem: --no-document' >> /etc/gemrc  && export MAKEFLAGS=-j$(nproc)  && gem install oj -v 3.17.3  && gem install json -v 2.19.9  && gem install rexml -v 3.4.4  && gem install async -v 2.24.0  && gem install async-http -v 0.89.0  && gem install fluentd -v 1.19.4  && unset MAKEFLAGS  && export GEM_DIR=$(ruby -e 'puts Gem.dir')  && echo GEM_DIR=$GEM_DIR  && rm -rf $GEM_DIR/cache/*.gem  && find $GEM_DIR -maxdepth 3 -type d -name test -or -name ext -or -name spec -or -name benchmark | xargs -r rm -rfv  && find $GEM_DIR -name "*.so" | xargs -r strip  && dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"  && wget -O /tmp/jemalloc-5.3.0.tar.bz2 https://github.com/jemalloc/jemalloc/releases/download/5.3.0/jemalloc-5.3.0.tar.bz2  && cd /tmp && tar -xjf jemalloc-5.3.0.tar.bz2 --no-same-owner && cd jemalloc-5.3.0/  && (echo "je_cv_madv_free=no" > config.cache) && ./configure -C && make  && mv lib/libjemalloc.so.2 /usr/lib  && apt-get purge -y --auto-remove                   -o APT::AutoRemove::RecommendsImportant=false                   $buildDeps                   '*-dev'  && rm -rf /var/lib/apt/lists/*  && rm -rf /tmp/* /var/tmp/* # buildkit
# Sat, 19 Dec 2026 04:51:26 GMT
RUN groupadd -r fluent && useradd -r -g fluent fluent     && mkdir -p /fluentd/log     && mkdir -p /fluentd/etc /fluentd/plugins     && chown -R fluent /fluentd && chgrp -R fluent /fluentd # buildkit
# Sat, 19 Dec 2026 04:51:26 GMT
COPY fluent.conf /fluentd/etc/ # buildkit
# Sat, 19 Dec 2026 04:51:26 GMT
COPY entrypoint.sh /bin/ # buildkit
# Sat, 19 Dec 2026 04:51:26 GMT
ENV FLUENTD_CONF=fluent.conf
# Sat, 19 Dec 2026 04:51:26 GMT
ENV LD_PRELOAD=/usr/lib/libjemalloc.so.2
# Sat, 19 Dec 2026 04:51:26 GMT
EXPOSE map[24224/tcp:{} 5140/tcp:{}]
# Sat, 19 Dec 2026 04:51:26 GMT
USER fluent
# Sat, 19 Dec 2026 04:51:26 GMT
ENTRYPOINT ["tini" "--" "/bin/entrypoint.sh"]
# Sat, 19 Dec 2026 04:51:26 GMT
CMD ["fluentd"]
```

-	Layers:
	-	`sha256:67ddc0e63a62f9370b2107407107cd4b1bc90be9db4d27a74cd0283f1beac1d2`  
		Last Modified: Sat, 19 Dec 2026 01:15:40 GMT  
		Size: 26.3 MB (26348740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca88abbcf80d2959f6665ff06d0b248bf08e6971c09ebf84a82a5152e819d919`  
		Last Modified: Sat, 19 Dec 2026 03:48:46 GMT  
		Size: 1.2 MB (1195798 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:75df8a8cd75d7ea87370a29218864955f0cf7693c5f0e68757f457ae02ae3b2b`  
		Last Modified: Sat, 19 Dec 2026 03:48:46 GMT  
		Size: 190.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca51994b66f1e224b359040291bae3635336460cedeee28d496f90d141b96acc`  
		Last Modified: Sat, 19 Dec 2026 03:55:05 GMT  
		Size: 37.9 MB (37877467 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48b65faa48e9ed1597fff3dc9bd8a242c8b6827d1a50ee5f7956e75024ad8355`  
		Last Modified: Sat, 19 Dec 2026 03:55:04 GMT  
		Size: 141.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:13216fc6029546fbec90d9f126bfa0a799cae2af571031972dbc353c6b2da31b`  
		Last Modified: Sat, 19 Dec 2026 04:52:15 GMT  
		Size: 5.9 MB (5857471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e52ca65946428413f4b6ab0b1c1575ccc63ddb7a7e7d67e0f8dd2674dcc4b6ce`  
		Last Modified: Sat, 19 Dec 2026 04:52:15 GMT  
		Size: 1.2 KB (1180 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8466c215408590833df8e89504c4b83b2150b1231b6d8436ffd5b63953645260`  
		Last Modified: Sat, 19 Dec 2026 04:52:15 GMT  
		Size: 406.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bbbaf7083377360ae5186e8a74190711cfe2b245180352c58ef2193f05ec8f21`  
		Last Modified: Sat, 19 Dec 2026 04:52:15 GMT  
		Size: 477.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `fluentd:v1.19-1` - unknown; unknown

```console
$ docker pull fluentd@sha256:57d4ee97fa478a017098d65fde510269c03136ab1a4aec60a79e4c230623f044
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2323266 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:235be7ffa05779780ca882df24ea3efc79490e2b35bca4d51b057da6e086b8c1`

```dockerfile
```

-	Layers:
	-	`sha256:d39610330260517d28e68978bfaa3cb601029c3fc377a57497b785d3156316cd`  
		Last Modified: Sat, 19 Dec 2026 04:52:14 GMT  
		Size: 2.3 MB (2301836 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ca2fac77351552c104a2ad7acc9affeb816bb49f37e016628759407293465110`  
		Last Modified: Sat, 19 Dec 2026 04:52:14 GMT  
		Size: 21.4 KB (21430 bytes)  
		MIME: application/vnd.in-toto+json

### `fluentd:v1.19-1` - linux; arm64 variant v8

```console
$ docker pull fluentd@sha256:aa0a60e65f7c6ca3c3218805daa0bf77b2fbacf79bb398f1d16460260dee5403
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **79.9 MB (79879594 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ca5f85efe8f9e8833849a814a82af53e120ecc22117d65ae5641130d2e6eaa12`
-	Entrypoint: `["tini","--","\/bin\/entrypoint.sh"]`
-	Default Command: `["fluentd"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:13:56 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:13:57 GMT
RUN set -eux; 	mkdir -p /usr/local/etc; 	echo 'gem: --no-document' >> /usr/local/etc/gemrc # buildkit
# Sat, 19 Dec 2026 03:16:32 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 03:16:32 GMT
ENV RUBY_VERSION=3.4.13
# Sat, 19 Dec 2026 03:16:32 GMT
ENV RUBY_DOWNLOAD_URL=https://cache.ruby-lang.org/pub/ruby/3.4/ruby-3.4.13.tar.xz
# Sat, 19 Dec 2026 03:16:32 GMT
ENV RUBY_DOWNLOAD_SHA256=6474dff9c02ea685fc44877a4807a27366bf109b176dad182108bb8c96d09589
# Sat, 19 Dec 2026 03:16:32 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		dpkg-dev 		libgdbm-dev 		ruby 		autoconf 		bzip2 		g++ 		gcc 		libbz2-dev 		libffi-dev 		libgdbm-compat-dev 		libglib2.0-dev 		libgmp-dev 		libncurses-dev 		libssl-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		wget 		xz-utils 		zlib1g-dev 	; 		rustArch=; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		'amd64') rustArch='x86_64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/x86_64-unknown-linux-gnu/rustup-init'; rustupSha256='20a06e644b0d9bd2fbdbfd52d42540bdde820ea7df86e92e533c073da0cdd43c' ;; 		'arm64') rustArch='aarch64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/aarch64-unknown-linux-gnu/rustup-init'; rustupSha256='e3853c5a252fca15252d07cb23a1bdd9377a8c6f3efa01531109281ae47f841c' ;; 	esac; 		if [ -n "$rustArch" ]; then 		mkdir -p /tmp/rust; 				wget -O /tmp/rust/rustup-init "$rustupUrl"; 		echo "$rustupSha256 */tmp/rust/rustup-init" | sha256sum --check --strict; 		chmod +x /tmp/rust/rustup-init; 				export RUSTUP_HOME='/tmp/rust/rustup' CARGO_HOME='/tmp/rust/cargo'; 		export PATH="$CARGO_HOME/bin:$PATH"; 		/tmp/rust/rustup-init -y --no-modify-path --profile minimal --default-toolchain '1.91.1' --default-host "$rustArch"; 				rustc --version; 		cargo --version; 	fi; 		wget -O ruby.tar.xz "$RUBY_DOWNLOAD_URL"; 	echo "$RUBY_DOWNLOAD_SHA256 *ruby.tar.xz" | sha256sum --check --strict; 		mkdir -p /usr/src/ruby; 	tar -xJf ruby.tar.xz -C /usr/src/ruby --strip-components=1; 	rm ruby.tar.xz; 		cd /usr/src/ruby; 		autoconf; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	export LDFLAGS='-Wl,-z,relro -Wl,-z,now'; 	./configure 		--build="$gnuArch" 		--disable-install-doc 		--enable-shared 		${rustArch:+--enable-yjit} 	; 	make -j "$(nproc)"; 	make install; 		rm -rf /tmp/rust; 	apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		cd /; 	rm -r /usr/src/ruby; 	if dpkg -l | grep -i ruby; then exit 1; fi; 	[ "$(command -v ruby)" = '/usr/local/bin/ruby' ]; 	ruby --version; 	gem --version; 	bundle --version # buildkit
# Sat, 19 Dec 2026 03:16:32 GMT
ENV GEM_HOME=/usr/local/bundle
# Sat, 19 Dec 2026 03:16:32 GMT
ENV BUNDLE_SILENCE_ROOT_WARNING=1 BUNDLE_APP_CONFIG=/usr/local/bundle
# Sat, 19 Dec 2026 03:16:32 GMT
ENV PATH=/usr/local/bundle/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:16:32 GMT
RUN set -eux; 	mkdir "$GEM_HOME"; 	chmod 1777 "$GEM_HOME" # buildkit
# Sat, 19 Dec 2026 03:16:32 GMT
CMD ["irb"]
# Sat, 19 Dec 2026 04:24:40 GMT
LABEL maintainer=Fluentd developers <fluentd@googlegroups.com>
# Sat, 19 Dec 2026 04:24:40 GMT
LABEL Description=Fluentd docker image Vendor=Fluent Organization Version=1.19.4
# Sat, 19 Dec 2026 04:24:40 GMT
RUN apt-get update  && apt-get install -y --no-install-recommends             ca-certificates tini  && buildDeps="       make gcc g++ libc-dev       wget bzip2 gnupg dirmngr     "  && apt-get install -y --no-install-recommends $buildDeps  && echo 'gem: --no-document' >> /etc/gemrc  && export MAKEFLAGS=-j$(nproc)  && gem install oj -v 3.17.3  && gem install json -v 2.19.9  && gem install rexml -v 3.4.4  && gem install async -v 2.24.0  && gem install async-http -v 0.89.0  && gem install fluentd -v 1.19.4  && unset MAKEFLAGS  && export GEM_DIR=$(ruby -e 'puts Gem.dir')  && echo GEM_DIR=$GEM_DIR  && rm -rf $GEM_DIR/cache/*.gem  && find $GEM_DIR -maxdepth 3 -type d -name test -or -name ext -or -name spec -or -name benchmark | xargs -r rm -rfv  && find $GEM_DIR -name "*.so" | xargs -r strip  && dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"  && wget -O /tmp/jemalloc-5.3.0.tar.bz2 https://github.com/jemalloc/jemalloc/releases/download/5.3.0/jemalloc-5.3.0.tar.bz2  && cd /tmp && tar -xjf jemalloc-5.3.0.tar.bz2 --no-same-owner && cd jemalloc-5.3.0/  && (echo "je_cv_madv_free=no" > config.cache) && ./configure -C && make  && mv lib/libjemalloc.so.2 /usr/lib  && apt-get purge -y --auto-remove                   -o APT::AutoRemove::RecommendsImportant=false                   $buildDeps                   '*-dev'  && rm -rf /var/lib/apt/lists/*  && rm -rf /tmp/* /var/tmp/* # buildkit
# Sat, 19 Dec 2026 04:24:40 GMT
RUN groupadd -r fluent && useradd -r -g fluent fluent     && mkdir -p /fluentd/log     && mkdir -p /fluentd/etc /fluentd/plugins     && chown -R fluent /fluentd && chgrp -R fluent /fluentd # buildkit
# Sat, 19 Dec 2026 04:24:40 GMT
COPY fluent.conf /fluentd/etc/ # buildkit
# Sat, 19 Dec 2026 04:24:40 GMT
COPY entrypoint.sh /bin/ # buildkit
# Sat, 19 Dec 2026 04:24:40 GMT
ENV FLUENTD_CONF=fluent.conf
# Sat, 19 Dec 2026 04:24:40 GMT
ENV LD_PRELOAD=/usr/lib/libjemalloc.so.2
# Sat, 19 Dec 2026 04:24:40 GMT
EXPOSE map[24224/tcp:{} 5140/tcp:{}]
# Sat, 19 Dec 2026 04:24:40 GMT
USER fluent
# Sat, 19 Dec 2026 04:24:40 GMT
ENTRYPOINT ["tini" "--" "/bin/entrypoint.sh"]
# Sat, 19 Dec 2026 04:24:40 GMT
CMD ["fluentd"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd6161d2d42b1ef503bc15bec6106b635da3a51fcc6025f7f40ef700f1440172`  
		Last Modified: Sat, 19 Dec 2026 03:16:47 GMT  
		Size: 1.2 MB (1219365 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:495ed3a43a57fe685c05956daec4cca578b88b2ef3178317d7af83b19e0be0bb`  
		Last Modified: Sat, 19 Dec 2026 03:16:47 GMT  
		Size: 190.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6cfdf7b922c7b4987d2f3287d0e7d3bb6576200fa958a3953729b0381894ad6c`  
		Last Modified: Sat, 19 Dec 2026 03:16:48 GMT  
		Size: 42.2 MB (42191427 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a07c9e73b92e0b4bc57b19e1d269d909dc67119596009e9b6f11f09fa19735fd`  
		Last Modified: Sat, 19 Dec 2026 03:16:47 GMT  
		Size: 144.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6fbc23fc68c60989b66cde0b483529342dbd59e0bf65df0eeb1dbd82d27a9bcc`  
		Last Modified: Sat, 19 Dec 2026 04:25:28 GMT  
		Size: 6.2 MB (6182121 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f40d00539d4bd35f3ebb30d5bf4061b8996cdebb4834c4426265465ff25123a`  
		Last Modified: Sat, 19 Dec 2026 04:25:28 GMT  
		Size: 1.2 KB (1180 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e349d5320173e8eae31cb3ca1cbb681cbe10faa2e10eeb513da939a9c60561f`  
		Last Modified: Sat, 19 Dec 2026 04:25:28 GMT  
		Size: 402.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f4bac2fb1a0d169692143cc51a94eedb5822463e8083f0bc31a1f9bebf831d5a`  
		Last Modified: Sat, 19 Dec 2026 04:25:28 GMT  
		Size: 474.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `fluentd:v1.19-1` - unknown; unknown

```console
$ docker pull fluentd@sha256:d2e92309bb5d7dfc9a5f6b61928372d785b7716f73a416db963528cfbe2b35b4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2322176 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3845d7591bc4f3decee6c49894c6035cf25fcc15c6e7b9cce80cef00f1f1da99`

```dockerfile
```

-	Layers:
	-	`sha256:2e35eb1f539d895c5e2eac42948c0e2270dbe5e4404ee96da794bfc47843cbfd`  
		Last Modified: Sat, 19 Dec 2026 04:25:28 GMT  
		Size: 2.3 MB (2300716 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:64d41ff09ba821fdbcb8b506814817fd4178fe3d20856b6f899a0f076823fb16`  
		Last Modified: Sat, 19 Dec 2026 04:25:28 GMT  
		Size: 21.5 KB (21460 bytes)  
		MIME: application/vnd.in-toto+json

### `fluentd:v1.19-1` - linux; 386

```console
$ docker pull fluentd@sha256:2fe8e8cd64ff80aeee322bf1d670394c205ca0da3ffee84845c9e8569793e1b8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **76.6 MB (76636663 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:34f85e950a0a112a5706c340656cd06ba57765c1e12b0cd9c7baa48f79d8df1d`
-	Entrypoint: `["tini","--","\/bin\/entrypoint.sh"]`
-	Default Command: `["fluentd"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:03:22 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:03:22 GMT
RUN set -eux; 	mkdir -p /usr/local/etc; 	echo 'gem: --no-document' >> /usr/local/etc/gemrc # buildkit
# Sat, 19 Dec 2026 03:08:47 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 03:08:47 GMT
ENV RUBY_VERSION=3.4.13
# Sat, 19 Dec 2026 03:08:47 GMT
ENV RUBY_DOWNLOAD_URL=https://cache.ruby-lang.org/pub/ruby/3.4/ruby-3.4.13.tar.xz
# Sat, 19 Dec 2026 03:08:47 GMT
ENV RUBY_DOWNLOAD_SHA256=6474dff9c02ea685fc44877a4807a27366bf109b176dad182108bb8c96d09589
# Sat, 19 Dec 2026 03:08:47 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		dpkg-dev 		libgdbm-dev 		ruby 		autoconf 		bzip2 		g++ 		gcc 		libbz2-dev 		libffi-dev 		libgdbm-compat-dev 		libglib2.0-dev 		libgmp-dev 		libncurses-dev 		libssl-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		wget 		xz-utils 		zlib1g-dev 	; 		rustArch=; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		'amd64') rustArch='x86_64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/x86_64-unknown-linux-gnu/rustup-init'; rustupSha256='20a06e644b0d9bd2fbdbfd52d42540bdde820ea7df86e92e533c073da0cdd43c' ;; 		'arm64') rustArch='aarch64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/aarch64-unknown-linux-gnu/rustup-init'; rustupSha256='e3853c5a252fca15252d07cb23a1bdd9377a8c6f3efa01531109281ae47f841c' ;; 	esac; 		if [ -n "$rustArch" ]; then 		mkdir -p /tmp/rust; 				wget -O /tmp/rust/rustup-init "$rustupUrl"; 		echo "$rustupSha256 */tmp/rust/rustup-init" | sha256sum --check --strict; 		chmod +x /tmp/rust/rustup-init; 				export RUSTUP_HOME='/tmp/rust/rustup' CARGO_HOME='/tmp/rust/cargo'; 		export PATH="$CARGO_HOME/bin:$PATH"; 		/tmp/rust/rustup-init -y --no-modify-path --profile minimal --default-toolchain '1.91.1' --default-host "$rustArch"; 				rustc --version; 		cargo --version; 	fi; 		wget -O ruby.tar.xz "$RUBY_DOWNLOAD_URL"; 	echo "$RUBY_DOWNLOAD_SHA256 *ruby.tar.xz" | sha256sum --check --strict; 		mkdir -p /usr/src/ruby; 	tar -xJf ruby.tar.xz -C /usr/src/ruby --strip-components=1; 	rm ruby.tar.xz; 		cd /usr/src/ruby; 		autoconf; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	export LDFLAGS='-Wl,-z,relro -Wl,-z,now'; 	./configure 		--build="$gnuArch" 		--disable-install-doc 		--enable-shared 		${rustArch:+--enable-yjit} 	; 	make -j "$(nproc)"; 	make install; 		rm -rf /tmp/rust; 	apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		cd /; 	rm -r /usr/src/ruby; 	if dpkg -l | grep -i ruby; then exit 1; fi; 	[ "$(command -v ruby)" = '/usr/local/bin/ruby' ]; 	ruby --version; 	gem --version; 	bundle --version # buildkit
# Sat, 19 Dec 2026 03:08:47 GMT
ENV GEM_HOME=/usr/local/bundle
# Sat, 19 Dec 2026 03:08:47 GMT
ENV BUNDLE_SILENCE_ROOT_WARNING=1 BUNDLE_APP_CONFIG=/usr/local/bundle
# Sat, 19 Dec 2026 03:08:47 GMT
ENV PATH=/usr/local/bundle/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:08:47 GMT
RUN set -eux; 	mkdir "$GEM_HOME"; 	chmod 1777 "$GEM_HOME" # buildkit
# Sat, 19 Dec 2026 03:08:47 GMT
CMD ["irb"]
# Sat, 19 Dec 2026 03:44:48 GMT
LABEL maintainer=Fluentd developers <fluentd@googlegroups.com>
# Sat, 19 Dec 2026 03:44:48 GMT
LABEL Description=Fluentd docker image Vendor=Fluent Organization Version=1.19.4
# Sat, 19 Dec 2026 03:44:48 GMT
RUN apt-get update  && apt-get install -y --no-install-recommends             ca-certificates tini  && buildDeps="       make gcc g++ libc-dev       wget bzip2 gnupg dirmngr     "  && apt-get install -y --no-install-recommends $buildDeps  && echo 'gem: --no-document' >> /etc/gemrc  && export MAKEFLAGS=-j$(nproc)  && gem install oj -v 3.17.3  && gem install json -v 2.19.9  && gem install rexml -v 3.4.4  && gem install async -v 2.24.0  && gem install async-http -v 0.89.0  && gem install fluentd -v 1.19.4  && unset MAKEFLAGS  && export GEM_DIR=$(ruby -e 'puts Gem.dir')  && echo GEM_DIR=$GEM_DIR  && rm -rf $GEM_DIR/cache/*.gem  && find $GEM_DIR -maxdepth 3 -type d -name test -or -name ext -or -name spec -or -name benchmark | xargs -r rm -rfv  && find $GEM_DIR -name "*.so" | xargs -r strip  && dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"  && wget -O /tmp/jemalloc-5.3.0.tar.bz2 https://github.com/jemalloc/jemalloc/releases/download/5.3.0/jemalloc-5.3.0.tar.bz2  && cd /tmp && tar -xjf jemalloc-5.3.0.tar.bz2 --no-same-owner && cd jemalloc-5.3.0/  && (echo "je_cv_madv_free=no" > config.cache) && ./configure -C && make  && mv lib/libjemalloc.so.2 /usr/lib  && apt-get purge -y --auto-remove                   -o APT::AutoRemove::RecommendsImportant=false                   $buildDeps                   '*-dev'  && rm -rf /var/lib/apt/lists/*  && rm -rf /tmp/* /var/tmp/* # buildkit
# Sat, 19 Dec 2026 03:44:48 GMT
RUN groupadd -r fluent && useradd -r -g fluent fluent     && mkdir -p /fluentd/log     && mkdir -p /fluentd/etc /fluentd/plugins     && chown -R fluent /fluentd && chgrp -R fluent /fluentd # buildkit
# Sat, 19 Dec 2026 03:44:48 GMT
COPY fluent.conf /fluentd/etc/ # buildkit
# Sat, 19 Dec 2026 03:44:48 GMT
COPY entrypoint.sh /bin/ # buildkit
# Sat, 19 Dec 2026 03:44:48 GMT
ENV FLUENTD_CONF=fluent.conf
# Sat, 19 Dec 2026 03:44:48 GMT
ENV LD_PRELOAD=/usr/lib/libjemalloc.so.2
# Sat, 19 Dec 2026 03:44:48 GMT
EXPOSE map[24224/tcp:{} 5140/tcp:{}]
# Sat, 19 Dec 2026 03:44:48 GMT
USER fluent
# Sat, 19 Dec 2026 03:44:48 GMT
ENTRYPOINT ["tini" "--" "/bin/entrypoint.sh"]
# Sat, 19 Dec 2026 03:44:48 GMT
CMD ["fluentd"]
```

-	Layers:
	-	`sha256:fa3b425bceec8c30f26c22d8a5db7c56ee56338a3482a586601cac5c53df26c6`  
		Last Modified: Sat, 19 Dec 2026 01:16:48 GMT  
		Size: 31.4 MB (31445065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a6fdf82d6fecbfab8b9ff1a6dcca38d267ef39b011be00dadedd86e5b244a7f3`  
		Last Modified: Sat, 19 Dec 2026 03:06:09 GMT  
		Size: 1.2 MB (1245332 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:542f1fcb787824c0eb1fcca3579f80e5bcc4f81aac9f1660fd7c6c0dd3826740`  
		Last Modified: Sat, 19 Dec 2026 03:06:09 GMT  
		Size: 190.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a968658bfd5e76fd8df337ebf9ee41b0e2eb6cbee348dd1eb94c84015252845`  
		Last Modified: Sat, 19 Dec 2026 03:09:01 GMT  
		Size: 37.8 MB (37766809 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ebb888bb68b12c12720346532068ec1d4cad90979fb199d3b343cabbc0633006`  
		Last Modified: Sat, 19 Dec 2026 03:09:00 GMT  
		Size: 143.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f40ed24c1b34d72cb1e60fafc922b6dc9106f4130acbd862fffa56c9a09a596`  
		Last Modified: Sat, 19 Dec 2026 03:45:53 GMT  
		Size: 6.2 MB (6177066 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f83a1951e29703c2f1165dd859e3981c1e8b3c72511de76d1fc4bc0409050c83`  
		Last Modified: Sat, 19 Dec 2026 03:45:52 GMT  
		Size: 1.2 KB (1179 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1f3e65b27305b907ce82aee15eae836af18fcc1d022da4a2066fe583d009d1fb`  
		Last Modified: Sat, 19 Dec 2026 03:45:52 GMT  
		Size: 403.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ec0e62a7cb7879068dc312b3d079a58d3a7b7c456aedbe2f389dce37b848bfda`  
		Last Modified: Sat, 19 Dec 2026 03:45:52 GMT  
		Size: 476.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `fluentd:v1.19-1` - unknown; unknown

```console
$ docker pull fluentd@sha256:303783cc15eab9caabb8b05cee7dbdddf8b786f7710b3a648365f1334b9272e7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2318818 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4f3c8d40980b11ce8482156263b6a733d93d3210eaa2f6183dd7094f11d95f2e`

```dockerfile
```

-	Layers:
	-	`sha256:cde534796d480aebb8ec22e84bb38b1fc59e9b0af543d78715782d4d478b3517`  
		Last Modified: Sat, 19 Dec 2026 03:45:52 GMT  
		Size: 2.3 MB (2297528 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f4925ee06d1586bebb24790f2ddc8a1bf61951568c2d8ebf5def83620a7ca475`  
		Last Modified: Sat, 19 Dec 2026 03:45:52 GMT  
		Size: 21.3 KB (21290 bytes)  
		MIME: application/vnd.in-toto+json

### `fluentd:v1.19-1` - linux; ppc64le

```console
$ docker pull fluentd@sha256:ddab96d4b0964b8e07a8a06292c3f9877e396fae1f01461a02088f8837ba3fe5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **81.4 MB (81380792 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:10446fb1646a68c230c2fe59ec53029401ae96968e033435093324066f5fa213`
-	Entrypoint: `["tini","--","\/bin\/entrypoint.sh"]`
-	Default Command: `["fluentd"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 09:17:34 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 09:17:34 GMT
RUN set -eux; 	mkdir -p /usr/local/etc; 	echo 'gem: --no-document' >> /usr/local/etc/gemrc # buildkit
# Sat, 19 Dec 2026 09:40:02 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 09:40:02 GMT
ENV RUBY_VERSION=3.4.13
# Sat, 19 Dec 2026 09:40:02 GMT
ENV RUBY_DOWNLOAD_URL=https://cache.ruby-lang.org/pub/ruby/3.4/ruby-3.4.13.tar.xz
# Sat, 19 Dec 2026 09:40:02 GMT
ENV RUBY_DOWNLOAD_SHA256=6474dff9c02ea685fc44877a4807a27366bf109b176dad182108bb8c96d09589
# Sat, 19 Dec 2026 09:40:02 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		dpkg-dev 		libgdbm-dev 		ruby 		autoconf 		bzip2 		g++ 		gcc 		libbz2-dev 		libffi-dev 		libgdbm-compat-dev 		libglib2.0-dev 		libgmp-dev 		libncurses-dev 		libssl-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		wget 		xz-utils 		zlib1g-dev 	; 		rustArch=; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		'amd64') rustArch='x86_64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/x86_64-unknown-linux-gnu/rustup-init'; rustupSha256='20a06e644b0d9bd2fbdbfd52d42540bdde820ea7df86e92e533c073da0cdd43c' ;; 		'arm64') rustArch='aarch64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/aarch64-unknown-linux-gnu/rustup-init'; rustupSha256='e3853c5a252fca15252d07cb23a1bdd9377a8c6f3efa01531109281ae47f841c' ;; 	esac; 		if [ -n "$rustArch" ]; then 		mkdir -p /tmp/rust; 				wget -O /tmp/rust/rustup-init "$rustupUrl"; 		echo "$rustupSha256 */tmp/rust/rustup-init" | sha256sum --check --strict; 		chmod +x /tmp/rust/rustup-init; 				export RUSTUP_HOME='/tmp/rust/rustup' CARGO_HOME='/tmp/rust/cargo'; 		export PATH="$CARGO_HOME/bin:$PATH"; 		/tmp/rust/rustup-init -y --no-modify-path --profile minimal --default-toolchain '1.91.1' --default-host "$rustArch"; 				rustc --version; 		cargo --version; 	fi; 		wget -O ruby.tar.xz "$RUBY_DOWNLOAD_URL"; 	echo "$RUBY_DOWNLOAD_SHA256 *ruby.tar.xz" | sha256sum --check --strict; 		mkdir -p /usr/src/ruby; 	tar -xJf ruby.tar.xz -C /usr/src/ruby --strip-components=1; 	rm ruby.tar.xz; 		cd /usr/src/ruby; 		autoconf; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	export LDFLAGS='-Wl,-z,relro -Wl,-z,now'; 	./configure 		--build="$gnuArch" 		--disable-install-doc 		--enable-shared 		${rustArch:+--enable-yjit} 	; 	make -j "$(nproc)"; 	make install; 		rm -rf /tmp/rust; 	apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		cd /; 	rm -r /usr/src/ruby; 	if dpkg -l | grep -i ruby; then exit 1; fi; 	[ "$(command -v ruby)" = '/usr/local/bin/ruby' ]; 	ruby --version; 	gem --version; 	bundle --version # buildkit
# Sat, 19 Dec 2026 09:40:02 GMT
ENV GEM_HOME=/usr/local/bundle
# Sat, 19 Dec 2026 09:40:02 GMT
ENV BUNDLE_SILENCE_ROOT_WARNING=1 BUNDLE_APP_CONFIG=/usr/local/bundle
# Sat, 19 Dec 2026 09:40:02 GMT
ENV PATH=/usr/local/bundle/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 09:40:03 GMT
RUN set -eux; 	mkdir "$GEM_HOME"; 	chmod 1777 "$GEM_HOME" # buildkit
# Sat, 19 Dec 2026 09:40:03 GMT
CMD ["irb"]
# Sat, 19 Dec 2026 14:29:25 GMT
LABEL maintainer=Fluentd developers <fluentd@googlegroups.com>
# Sat, 19 Dec 2026 14:29:25 GMT
LABEL Description=Fluentd docker image Vendor=Fluent Organization Version=1.19.4
# Sat, 19 Dec 2026 14:29:25 GMT
RUN apt-get update  && apt-get install -y --no-install-recommends             ca-certificates tini  && buildDeps="       make gcc g++ libc-dev       wget bzip2 gnupg dirmngr     "  && apt-get install -y --no-install-recommends $buildDeps  && echo 'gem: --no-document' >> /etc/gemrc  && export MAKEFLAGS=-j$(nproc)  && gem install oj -v 3.17.3  && gem install json -v 2.19.9  && gem install rexml -v 3.4.4  && gem install async -v 2.24.0  && gem install async-http -v 0.89.0  && gem install fluentd -v 1.19.4  && unset MAKEFLAGS  && export GEM_DIR=$(ruby -e 'puts Gem.dir')  && echo GEM_DIR=$GEM_DIR  && rm -rf $GEM_DIR/cache/*.gem  && find $GEM_DIR -maxdepth 3 -type d -name test -or -name ext -or -name spec -or -name benchmark | xargs -r rm -rfv  && find $GEM_DIR -name "*.so" | xargs -r strip  && dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"  && wget -O /tmp/jemalloc-5.3.0.tar.bz2 https://github.com/jemalloc/jemalloc/releases/download/5.3.0/jemalloc-5.3.0.tar.bz2  && cd /tmp && tar -xjf jemalloc-5.3.0.tar.bz2 --no-same-owner && cd jemalloc-5.3.0/  && (echo "je_cv_madv_free=no" > config.cache) && ./configure -C && make  && mv lib/libjemalloc.so.2 /usr/lib  && apt-get purge -y --auto-remove                   -o APT::AutoRemove::RecommendsImportant=false                   $buildDeps                   '*-dev'  && rm -rf /var/lib/apt/lists/*  && rm -rf /tmp/* /var/tmp/* # buildkit
# Sat, 19 Dec 2026 14:29:26 GMT
RUN groupadd -r fluent && useradd -r -g fluent fluent     && mkdir -p /fluentd/log     && mkdir -p /fluentd/etc /fluentd/plugins     && chown -R fluent /fluentd && chgrp -R fluent /fluentd # buildkit
# Sat, 19 Dec 2026 14:29:26 GMT
COPY fluent.conf /fluentd/etc/ # buildkit
# Sat, 19 Dec 2026 14:29:26 GMT
COPY entrypoint.sh /bin/ # buildkit
# Sat, 19 Dec 2026 14:29:26 GMT
ENV FLUENTD_CONF=fluent.conf
# Sat, 19 Dec 2026 14:29:26 GMT
ENV LD_PRELOAD=/usr/lib/libjemalloc.so.2
# Sat, 19 Dec 2026 14:29:26 GMT
EXPOSE map[24224/tcp:{} 5140/tcp:{}]
# Sat, 19 Dec 2026 14:29:26 GMT
USER fluent
# Sat, 19 Dec 2026 14:29:26 GMT
ENTRYPOINT ["tini" "--" "/bin/entrypoint.sh"]
# Sat, 19 Dec 2026 14:29:26 GMT
CMD ["fluentd"]
```

-	Layers:
	-	`sha256:a00ffc9f1441bd3e97b65fb4fe3c14a6963af981adf5b5b920791a131eb2384a`  
		Last Modified: Sat, 19 Dec 2026 01:18:24 GMT  
		Size: 33.7 MB (33738339 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c360fd6cb1ef1712abe90a360c12f932440bd289b36daca38ce3a0d09ba8a320`  
		Last Modified: Sat, 19 Dec 2026 09:23:22 GMT  
		Size: 1.3 MB (1268082 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7a8cc93959937592eeb97c71daa648caced1a043307fe053dd818b06e7802f65`  
		Last Modified: Sat, 19 Dec 2026 09:23:22 GMT  
		Size: 190.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d6d919e52dc46355fc8997539bf8220ecec84a7ce202ea28a78422427f32c0b`  
		Last Modified: Sat, 19 Dec 2026 09:40:32 GMT  
		Size: 39.6 MB (39648193 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2df9b58165515d9319a6953640f97d696da04b23cc0db36a2046bf3fd20d2c9e`  
		Last Modified: Sat, 19 Dec 2026 09:40:31 GMT  
		Size: 142.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:711e473543fb306a377e89547e4e7e5f657ca1b992cc574079d1c3356edbb32a`  
		Last Modified: Sat, 19 Dec 2026 14:30:57 GMT  
		Size: 6.7 MB (6723786 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9abf660bd95c78e8dcd78cfc7f0e083113f25d8c82f64702dc1f0d0f5675ad50`  
		Last Modified: Sat, 19 Dec 2026 14:30:57 GMT  
		Size: 1.2 KB (1177 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3701622acd4858446305d7f73ee370ad9a11a4b3a264d1cd1005bc4fb0143199`  
		Last Modified: Sat, 19 Dec 2026 14:30:57 GMT  
		Size: 405.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6f6f328397a9586365a7754b907b7b713a6011b90b3fe61de22d72d4deff0796`  
		Last Modified: Sat, 19 Dec 2026 14:30:57 GMT  
		Size: 478.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `fluentd:v1.19-1` - unknown; unknown

```console
$ docker pull fluentd@sha256:31624cc5f468826b9b0ac5088744348b77eff7ab9a50fc243556a4101bf5eb73
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2325508 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7a241e32e078c816acc4eb7232a3c6bce396b93fd0de6cf4bbc70b629e065209`

```dockerfile
```

-	Layers:
	-	`sha256:29b480990231b8532e3ba9a8366595ffaa96852732db6f9dde8fced0560a2863`  
		Last Modified: Sat, 19 Dec 2026 14:30:57 GMT  
		Size: 2.3 MB (2304127 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0a91acb725517b35662c4b6c8e4ec0bd635205b11f037aadd9754db4a68bdf21`  
		Last Modified: Sat, 19 Dec 2026 14:30:57 GMT  
		Size: 21.4 KB (21381 bytes)  
		MIME: application/vnd.in-toto+json

### `fluentd:v1.19-1` - linux; s390x

```console
$ docker pull fluentd@sha256:fc20a2a1074c44a4445bd5b0da3e7ef88f11118310b1fbb443abb721b107ecdc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **77.1 MB (77138613 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:87edb08ff8e56ac41f7cfac620332e74cd46e8683f8105282a8ce696fd445311`
-	Entrypoint: `["tini","--","\/bin\/entrypoint.sh"]`
-	Default Command: `["fluentd"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:59:11 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:59:11 GMT
RUN set -eux; 	mkdir -p /usr/local/etc; 	echo 'gem: --no-document' >> /usr/local/etc/gemrc # buildkit
# Sat, 19 Dec 2026 04:10:35 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 04:10:35 GMT
ENV RUBY_VERSION=3.4.13
# Sat, 19 Dec 2026 04:10:35 GMT
ENV RUBY_DOWNLOAD_URL=https://cache.ruby-lang.org/pub/ruby/3.4/ruby-3.4.13.tar.xz
# Sat, 19 Dec 2026 04:10:35 GMT
ENV RUBY_DOWNLOAD_SHA256=6474dff9c02ea685fc44877a4807a27366bf109b176dad182108bb8c96d09589
# Sat, 19 Dec 2026 04:10:35 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		dpkg-dev 		libgdbm-dev 		ruby 		autoconf 		bzip2 		g++ 		gcc 		libbz2-dev 		libffi-dev 		libgdbm-compat-dev 		libglib2.0-dev 		libgmp-dev 		libncurses-dev 		libssl-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		wget 		xz-utils 		zlib1g-dev 	; 		rustArch=; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		'amd64') rustArch='x86_64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/x86_64-unknown-linux-gnu/rustup-init'; rustupSha256='20a06e644b0d9bd2fbdbfd52d42540bdde820ea7df86e92e533c073da0cdd43c' ;; 		'arm64') rustArch='aarch64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/aarch64-unknown-linux-gnu/rustup-init'; rustupSha256='e3853c5a252fca15252d07cb23a1bdd9377a8c6f3efa01531109281ae47f841c' ;; 	esac; 		if [ -n "$rustArch" ]; then 		mkdir -p /tmp/rust; 				wget -O /tmp/rust/rustup-init "$rustupUrl"; 		echo "$rustupSha256 */tmp/rust/rustup-init" | sha256sum --check --strict; 		chmod +x /tmp/rust/rustup-init; 				export RUSTUP_HOME='/tmp/rust/rustup' CARGO_HOME='/tmp/rust/cargo'; 		export PATH="$CARGO_HOME/bin:$PATH"; 		/tmp/rust/rustup-init -y --no-modify-path --profile minimal --default-toolchain '1.91.1' --default-host "$rustArch"; 				rustc --version; 		cargo --version; 	fi; 		wget -O ruby.tar.xz "$RUBY_DOWNLOAD_URL"; 	echo "$RUBY_DOWNLOAD_SHA256 *ruby.tar.xz" | sha256sum --check --strict; 		mkdir -p /usr/src/ruby; 	tar -xJf ruby.tar.xz -C /usr/src/ruby --strip-components=1; 	rm ruby.tar.xz; 		cd /usr/src/ruby; 		autoconf; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	export LDFLAGS='-Wl,-z,relro -Wl,-z,now'; 	./configure 		--build="$gnuArch" 		--disable-install-doc 		--enable-shared 		${rustArch:+--enable-yjit} 	; 	make -j "$(nproc)"; 	make install; 		rm -rf /tmp/rust; 	apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		cd /; 	rm -r /usr/src/ruby; 	if dpkg -l | grep -i ruby; then exit 1; fi; 	[ "$(command -v ruby)" = '/usr/local/bin/ruby' ]; 	ruby --version; 	gem --version; 	bundle --version # buildkit
# Sat, 19 Dec 2026 04:10:35 GMT
ENV GEM_HOME=/usr/local/bundle
# Sat, 19 Dec 2026 04:10:35 GMT
ENV BUNDLE_SILENCE_ROOT_WARNING=1 BUNDLE_APP_CONFIG=/usr/local/bundle
# Sat, 19 Dec 2026 04:10:35 GMT
ENV PATH=/usr/local/bundle/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 04:10:35 GMT
RUN set -eux; 	mkdir "$GEM_HOME"; 	chmod 1777 "$GEM_HOME" # buildkit
# Sat, 19 Dec 2026 04:10:35 GMT
CMD ["irb"]
# Sat, 19 Dec 2026 05:17:24 GMT
LABEL maintainer=Fluentd developers <fluentd@googlegroups.com>
# Sat, 19 Dec 2026 05:17:24 GMT
LABEL Description=Fluentd docker image Vendor=Fluent Organization Version=1.19.4
# Sat, 19 Dec 2026 05:17:24 GMT
RUN apt-get update  && apt-get install -y --no-install-recommends             ca-certificates tini  && buildDeps="       make gcc g++ libc-dev       wget bzip2 gnupg dirmngr     "  && apt-get install -y --no-install-recommends $buildDeps  && echo 'gem: --no-document' >> /etc/gemrc  && export MAKEFLAGS=-j$(nproc)  && gem install oj -v 3.17.3  && gem install json -v 2.19.9  && gem install rexml -v 3.4.4  && gem install async -v 2.24.0  && gem install async-http -v 0.89.0  && gem install fluentd -v 1.19.4  && unset MAKEFLAGS  && export GEM_DIR=$(ruby -e 'puts Gem.dir')  && echo GEM_DIR=$GEM_DIR  && rm -rf $GEM_DIR/cache/*.gem  && find $GEM_DIR -maxdepth 3 -type d -name test -or -name ext -or -name spec -or -name benchmark | xargs -r rm -rfv  && find $GEM_DIR -name "*.so" | xargs -r strip  && dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"  && wget -O /tmp/jemalloc-5.3.0.tar.bz2 https://github.com/jemalloc/jemalloc/releases/download/5.3.0/jemalloc-5.3.0.tar.bz2  && cd /tmp && tar -xjf jemalloc-5.3.0.tar.bz2 --no-same-owner && cd jemalloc-5.3.0/  && (echo "je_cv_madv_free=no" > config.cache) && ./configure -C && make  && mv lib/libjemalloc.so.2 /usr/lib  && apt-get purge -y --auto-remove                   -o APT::AutoRemove::RecommendsImportant=false                   $buildDeps                   '*-dev'  && rm -rf /var/lib/apt/lists/*  && rm -rf /tmp/* /var/tmp/* # buildkit
# Sat, 19 Dec 2026 05:17:24 GMT
RUN groupadd -r fluent && useradd -r -g fluent fluent     && mkdir -p /fluentd/log     && mkdir -p /fluentd/etc /fluentd/plugins     && chown -R fluent /fluentd && chgrp -R fluent /fluentd # buildkit
# Sat, 19 Dec 2026 05:17:25 GMT
COPY fluent.conf /fluentd/etc/ # buildkit
# Sat, 19 Dec 2026 05:17:25 GMT
COPY entrypoint.sh /bin/ # buildkit
# Sat, 19 Dec 2026 05:17:25 GMT
ENV FLUENTD_CONF=fluent.conf
# Sat, 19 Dec 2026 05:17:25 GMT
ENV LD_PRELOAD=/usr/lib/libjemalloc.so.2
# Sat, 19 Dec 2026 05:17:25 GMT
EXPOSE map[24224/tcp:{} 5140/tcp:{}]
# Sat, 19 Dec 2026 05:17:25 GMT
USER fluent
# Sat, 19 Dec 2026 05:17:25 GMT
ENTRYPOINT ["tini" "--" "/bin/entrypoint.sh"]
# Sat, 19 Dec 2026 05:17:25 GMT
CMD ["fluentd"]
```

-	Layers:
	-	`sha256:f125d8b13baf3a55a16153639c3289f9c3c054b56d62c9ffad887c39f55b6ce5`  
		Last Modified: Sat, 19 Dec 2026 01:16:26 GMT  
		Size: 30.0 MB (29994235 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20fe27accf04934750e006a3cd4faf936631a1f9b3958aacee6a648a0adf35b7`  
		Last Modified: Sat, 19 Dec 2026 04:03:02 GMT  
		Size: 1.3 MB (1251345 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2abd87554b452adda0c13228a4d03329067a19ca5999820b04b5cb398fef2079`  
		Last Modified: Sat, 19 Dec 2026 04:03:02 GMT  
		Size: 188.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba14998c2edade98a14703a983eb82a2abdcdd4f2ac941fdbfc2ac1c9b1602ad`  
		Last Modified: Sat, 19 Dec 2026 04:10:59 GMT  
		Size: 39.3 MB (39322273 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9d2f219cc7da7c97a23676ae0779609158284379af0ce4bfd1d206ffa2f3755`  
		Last Modified: Sat, 19 Dec 2026 04:10:58 GMT  
		Size: 143.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:95519e2e587d83e5714e224528277acb579cc1a81e0fffbf280c60788649f669`  
		Last Modified: Sat, 19 Dec 2026 05:18:14 GMT  
		Size: 6.6 MB (6568367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:63a2ec46f66931bbaa39947d7c9d3a7c38446d0d3059be0ed835caa0eaf68940`  
		Last Modified: Sat, 19 Dec 2026 05:18:13 GMT  
		Size: 1.2 KB (1181 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e0cff2f54868a76a82ab5f1d2aa52d842f9810c47028a16aedea492bd0de2b7`  
		Last Modified: Sat, 19 Dec 2026 05:18:13 GMT  
		Size: 404.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9a4de27e72d9a070978f01b1e28a958b1e90081f86a06bbda875bc54333f047f`  
		Last Modified: Sat, 19 Dec 2026 05:18:13 GMT  
		Size: 477.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `fluentd:v1.19-1` - unknown; unknown

```console
$ docker pull fluentd@sha256:2f70e680e94f976354842c5fef59ba683120f7303696a26e36691de0ef3637f0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2323198 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ea707045c71e84b1fda2665a5b36a688359168f9949583c8435daf080593b1aa`

```dockerfile
```

-	Layers:
	-	`sha256:107dbe673695a85feeb5f5471b8f4b227d0d7d2259cfe718f9faa4e2b742e46c`  
		Last Modified: Sat, 19 Dec 2026 05:18:13 GMT  
		Size: 2.3 MB (2301869 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:21b78bf3b3223fea5f12fd1d9975ca3775f6b05b717c57ce029f02a6b9e5ab1c`  
		Last Modified: Sat, 19 Dec 2026 05:18:13 GMT  
		Size: 21.3 KB (21329 bytes)  
		MIME: application/vnd.in-toto+json

## `fluentd:v1.19-debian-1`

```console
$ docker pull fluentd@sha256:62c7d143556fb6ba07eb04b2daf7a942ac926c0c1dc4a63d78ab1720b0678ad4
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 14
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v5
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown
	-	linux; s390x
	-	unknown; unknown

### `fluentd:v1.19-debian-1` - linux; amd64

```console
$ docker pull fluentd@sha256:eb6716a85934f76abb6f16fccc5b30d3fdc1676a480b4c6c2dcad99aba7bfd16
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **79.6 MB (79607972 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d9964677414225bd6cf8dcbe113318e67ace4dc892952840025a87fe7ab24993`
-	Entrypoint: `["tini","--","\/bin\/entrypoint.sh"]`
-	Default Command: `["fluentd"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:01:45 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:01:45 GMT
RUN set -eux; 	mkdir -p /usr/local/etc; 	echo 'gem: --no-document' >> /usr/local/etc/gemrc # buildkit
# Sat, 19 Dec 2026 03:07:45 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 03:07:45 GMT
ENV RUBY_VERSION=3.4.13
# Sat, 19 Dec 2026 03:07:45 GMT
ENV RUBY_DOWNLOAD_URL=https://cache.ruby-lang.org/pub/ruby/3.4/ruby-3.4.13.tar.xz
# Sat, 19 Dec 2026 03:07:45 GMT
ENV RUBY_DOWNLOAD_SHA256=6474dff9c02ea685fc44877a4807a27366bf109b176dad182108bb8c96d09589
# Sat, 19 Dec 2026 03:07:45 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		dpkg-dev 		libgdbm-dev 		ruby 		autoconf 		bzip2 		g++ 		gcc 		libbz2-dev 		libffi-dev 		libgdbm-compat-dev 		libglib2.0-dev 		libgmp-dev 		libncurses-dev 		libssl-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		wget 		xz-utils 		zlib1g-dev 	; 		rustArch=; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		'amd64') rustArch='x86_64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/x86_64-unknown-linux-gnu/rustup-init'; rustupSha256='20a06e644b0d9bd2fbdbfd52d42540bdde820ea7df86e92e533c073da0cdd43c' ;; 		'arm64') rustArch='aarch64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/aarch64-unknown-linux-gnu/rustup-init'; rustupSha256='e3853c5a252fca15252d07cb23a1bdd9377a8c6f3efa01531109281ae47f841c' ;; 	esac; 		if [ -n "$rustArch" ]; then 		mkdir -p /tmp/rust; 				wget -O /tmp/rust/rustup-init "$rustupUrl"; 		echo "$rustupSha256 */tmp/rust/rustup-init" | sha256sum --check --strict; 		chmod +x /tmp/rust/rustup-init; 				export RUSTUP_HOME='/tmp/rust/rustup' CARGO_HOME='/tmp/rust/cargo'; 		export PATH="$CARGO_HOME/bin:$PATH"; 		/tmp/rust/rustup-init -y --no-modify-path --profile minimal --default-toolchain '1.91.1' --default-host "$rustArch"; 				rustc --version; 		cargo --version; 	fi; 		wget -O ruby.tar.xz "$RUBY_DOWNLOAD_URL"; 	echo "$RUBY_DOWNLOAD_SHA256 *ruby.tar.xz" | sha256sum --check --strict; 		mkdir -p /usr/src/ruby; 	tar -xJf ruby.tar.xz -C /usr/src/ruby --strip-components=1; 	rm ruby.tar.xz; 		cd /usr/src/ruby; 		autoconf; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	export LDFLAGS='-Wl,-z,relro -Wl,-z,now'; 	./configure 		--build="$gnuArch" 		--disable-install-doc 		--enable-shared 		${rustArch:+--enable-yjit} 	; 	make -j "$(nproc)"; 	make install; 		rm -rf /tmp/rust; 	apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		cd /; 	rm -r /usr/src/ruby; 	if dpkg -l | grep -i ruby; then exit 1; fi; 	[ "$(command -v ruby)" = '/usr/local/bin/ruby' ]; 	ruby --version; 	gem --version; 	bundle --version # buildkit
# Sat, 19 Dec 2026 03:07:45 GMT
ENV GEM_HOME=/usr/local/bundle
# Sat, 19 Dec 2026 03:07:45 GMT
ENV BUNDLE_SILENCE_ROOT_WARNING=1 BUNDLE_APP_CONFIG=/usr/local/bundle
# Sat, 19 Dec 2026 03:07:45 GMT
ENV PATH=/usr/local/bundle/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:07:45 GMT
RUN set -eux; 	mkdir "$GEM_HOME"; 	chmod 1777 "$GEM_HOME" # buildkit
# Sat, 19 Dec 2026 03:07:45 GMT
CMD ["irb"]
# Sat, 19 Dec 2026 03:48:33 GMT
LABEL maintainer=Fluentd developers <fluentd@googlegroups.com>
# Sat, 19 Dec 2026 03:48:33 GMT
LABEL Description=Fluentd docker image Vendor=Fluent Organization Version=1.19.4
# Sat, 19 Dec 2026 03:48:33 GMT
RUN apt-get update  && apt-get install -y --no-install-recommends             ca-certificates tini  && buildDeps="       make gcc g++ libc-dev       wget bzip2 gnupg dirmngr     "  && apt-get install -y --no-install-recommends $buildDeps  && echo 'gem: --no-document' >> /etc/gemrc  && export MAKEFLAGS=-j$(nproc)  && gem install oj -v 3.17.3  && gem install json -v 2.19.9  && gem install rexml -v 3.4.4  && gem install async -v 2.24.0  && gem install async-http -v 0.89.0  && gem install fluentd -v 1.19.4  && unset MAKEFLAGS  && export GEM_DIR=$(ruby -e 'puts Gem.dir')  && echo GEM_DIR=$GEM_DIR  && rm -rf $GEM_DIR/cache/*.gem  && find $GEM_DIR -maxdepth 3 -type d -name test -or -name ext -or -name spec -or -name benchmark | xargs -r rm -rfv  && find $GEM_DIR -name "*.so" | xargs -r strip  && dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"  && wget -O /tmp/jemalloc-5.3.0.tar.bz2 https://github.com/jemalloc/jemalloc/releases/download/5.3.0/jemalloc-5.3.0.tar.bz2  && cd /tmp && tar -xjf jemalloc-5.3.0.tar.bz2 --no-same-owner && cd jemalloc-5.3.0/  && (echo "je_cv_madv_free=no" > config.cache) && ./configure -C && make  && mv lib/libjemalloc.so.2 /usr/lib  && apt-get purge -y --auto-remove                   -o APT::AutoRemove::RecommendsImportant=false                   $buildDeps                   '*-dev'  && rm -rf /var/lib/apt/lists/*  && rm -rf /tmp/* /var/tmp/* # buildkit
# Sat, 19 Dec 2026 03:48:34 GMT
RUN groupadd -r fluent && useradd -r -g fluent fluent     && mkdir -p /fluentd/log     && mkdir -p /fluentd/etc /fluentd/plugins     && chown -R fluent /fluentd && chgrp -R fluent /fluentd # buildkit
# Sat, 19 Dec 2026 03:48:34 GMT
COPY fluent.conf /fluentd/etc/ # buildkit
# Sat, 19 Dec 2026 03:48:34 GMT
COPY entrypoint.sh /bin/ # buildkit
# Sat, 19 Dec 2026 03:48:34 GMT
ENV FLUENTD_CONF=fluent.conf
# Sat, 19 Dec 2026 03:48:34 GMT
ENV LD_PRELOAD=/usr/lib/libjemalloc.so.2
# Sat, 19 Dec 2026 03:48:34 GMT
EXPOSE map[24224/tcp:{} 5140/tcp:{}]
# Sat, 19 Dec 2026 03:48:34 GMT
USER fluent
# Sat, 19 Dec 2026 03:48:34 GMT
ENTRYPOINT ["tini" "--" "/bin/entrypoint.sh"]
# Sat, 19 Dec 2026 03:48:34 GMT
CMD ["fluentd"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5d1736fe17724b96bbffad4e2b42a74437218dd829dd59f39e8249311e0b754c`  
		Last Modified: Sat, 19 Dec 2026 03:05:13 GMT  
		Size: 1.2 MB (1237122 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fbd736b03abc21ee3974a3794264e91a6cfd56b19f9912d185704cdaaf58c496`  
		Last Modified: Sat, 19 Dec 2026 03:05:13 GMT  
		Size: 189.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b4b99416c2d0f93523a92b4cabd63c01a1ba8a6c73568d3aa2caaf747cde677`  
		Last Modified: Sat, 19 Dec 2026 03:08:00 GMT  
		Size: 42.2 MB (42233650 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e72793ab26bb2a9df9c0020c26cf4417840c69736180daf81d00710490c0d5c`  
		Last Modified: Sat, 19 Dec 2026 03:07:58 GMT  
		Size: 143.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ab9c3ad09bc3cac8c1f57d5e3a735cfdc84f92e10e2d07f981c1d525d59efb5`  
		Last Modified: Sat, 19 Dec 2026 03:49:22 GMT  
		Size: 6.2 MB (6204996 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e4d21c1d78d370550029d2bfefb81aa95e6b09c283ca1a27b0fcf72a14a65d0`  
		Last Modified: Sat, 19 Dec 2026 03:49:22 GMT  
		Size: 1.2 KB (1179 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:21d906e30905133b67a6c85345396b13d661aa325ecca9222605d432790d65fc`  
		Last Modified: Sat, 19 Dec 2026 03:49:22 GMT  
		Size: 401.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d82e2b0d126c3a5a140671694dbc80193909e5b91ce40db888c025bd818af15`  
		Last Modified: Sat, 19 Dec 2026 03:49:22 GMT  
		Size: 477.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `fluentd:v1.19-debian-1` - unknown; unknown

```console
$ docker pull fluentd@sha256:2e59e9d216a40422c9d45aaafdd53ba5f7d0dc0f6ba4ea0a1563ac149bb67729
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2321753 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:aa6e1bd346d92544aee404473541c684b7fd80e51a3e60e752685b5535a04e51`

```dockerfile
```

-	Layers:
	-	`sha256:25353baccecdfee314e5e2296edd3e74eaaec92b10b68492899d23b8302c2622`  
		Last Modified: Sat, 19 Dec 2026 03:49:22 GMT  
		Size: 2.3 MB (2300424 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:aeb26c41a05fc2a4d4b5dd85a7b0d566ce1525a215bad7d012b1ab0c51efe3d5`  
		Last Modified: Sat, 19 Dec 2026 03:49:22 GMT  
		Size: 21.3 KB (21329 bytes)  
		MIME: application/vnd.in-toto+json

### `fluentd:v1.19-debian-1` - linux; arm variant v5

```console
$ docker pull fluentd@sha256:c443dc18d9bfbff2a500b99156d8543b4fe1b6bb9a88d7656ef3487a3ded1151
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **73.4 MB (73422493 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a416bd3dcf963a1068c3ce95d5db0d9642f60014b51e11f8f36bf89f5213448d`
-	Entrypoint: `["tini","--","\/bin\/entrypoint.sh"]`
-	Default Command: `["fluentd"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armel' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:00:48 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:00:48 GMT
RUN set -eux; 	mkdir -p /usr/local/etc; 	echo 'gem: --no-document' >> /usr/local/etc/gemrc # buildkit
# Sat, 19 Dec 2026 03:03:59 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 03:03:59 GMT
ENV RUBY_VERSION=3.4.13
# Sat, 19 Dec 2026 03:03:59 GMT
ENV RUBY_DOWNLOAD_URL=https://cache.ruby-lang.org/pub/ruby/3.4/ruby-3.4.13.tar.xz
# Sat, 19 Dec 2026 03:03:59 GMT
ENV RUBY_DOWNLOAD_SHA256=6474dff9c02ea685fc44877a4807a27366bf109b176dad182108bb8c96d09589
# Sat, 19 Dec 2026 03:03:59 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		dpkg-dev 		libgdbm-dev 		ruby 		autoconf 		bzip2 		g++ 		gcc 		libbz2-dev 		libffi-dev 		libgdbm-compat-dev 		libglib2.0-dev 		libgmp-dev 		libncurses-dev 		libssl-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		wget 		xz-utils 		zlib1g-dev 	; 		rustArch=; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		'amd64') rustArch='x86_64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/x86_64-unknown-linux-gnu/rustup-init'; rustupSha256='20a06e644b0d9bd2fbdbfd52d42540bdde820ea7df86e92e533c073da0cdd43c' ;; 		'arm64') rustArch='aarch64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/aarch64-unknown-linux-gnu/rustup-init'; rustupSha256='e3853c5a252fca15252d07cb23a1bdd9377a8c6f3efa01531109281ae47f841c' ;; 	esac; 		if [ -n "$rustArch" ]; then 		mkdir -p /tmp/rust; 				wget -O /tmp/rust/rustup-init "$rustupUrl"; 		echo "$rustupSha256 */tmp/rust/rustup-init" | sha256sum --check --strict; 		chmod +x /tmp/rust/rustup-init; 				export RUSTUP_HOME='/tmp/rust/rustup' CARGO_HOME='/tmp/rust/cargo'; 		export PATH="$CARGO_HOME/bin:$PATH"; 		/tmp/rust/rustup-init -y --no-modify-path --profile minimal --default-toolchain '1.91.1' --default-host "$rustArch"; 				rustc --version; 		cargo --version; 	fi; 		wget -O ruby.tar.xz "$RUBY_DOWNLOAD_URL"; 	echo "$RUBY_DOWNLOAD_SHA256 *ruby.tar.xz" | sha256sum --check --strict; 		mkdir -p /usr/src/ruby; 	tar -xJf ruby.tar.xz -C /usr/src/ruby --strip-components=1; 	rm ruby.tar.xz; 		cd /usr/src/ruby; 		autoconf; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	export LDFLAGS='-Wl,-z,relro -Wl,-z,now'; 	./configure 		--build="$gnuArch" 		--disable-install-doc 		--enable-shared 		${rustArch:+--enable-yjit} 	; 	make -j "$(nproc)"; 	make install; 		rm -rf /tmp/rust; 	apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		cd /; 	rm -r /usr/src/ruby; 	if dpkg -l | grep -i ruby; then exit 1; fi; 	[ "$(command -v ruby)" = '/usr/local/bin/ruby' ]; 	ruby --version; 	gem --version; 	bundle --version # buildkit
# Sat, 19 Dec 2026 03:03:59 GMT
ENV GEM_HOME=/usr/local/bundle
# Sat, 19 Dec 2026 03:03:59 GMT
ENV BUNDLE_SILENCE_ROOT_WARNING=1 BUNDLE_APP_CONFIG=/usr/local/bundle
# Sat, 19 Dec 2026 03:03:59 GMT
ENV PATH=/usr/local/bundle/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:03:59 GMT
RUN set -eux; 	mkdir "$GEM_HOME"; 	chmod 1777 "$GEM_HOME" # buildkit
# Sat, 19 Dec 2026 03:03:59 GMT
CMD ["irb"]
# Sat, 19 Dec 2026 04:25:30 GMT
LABEL maintainer=Fluentd developers <fluentd@googlegroups.com>
# Sat, 19 Dec 2026 04:25:30 GMT
LABEL Description=Fluentd docker image Vendor=Fluent Organization Version=1.19.4
# Sat, 19 Dec 2026 04:25:30 GMT
RUN apt-get update  && apt-get install -y --no-install-recommends             ca-certificates tini  && buildDeps="       make gcc g++ libc-dev       wget bzip2 gnupg dirmngr     "  && apt-get install -y --no-install-recommends $buildDeps  && echo 'gem: --no-document' >> /etc/gemrc  && export MAKEFLAGS=-j$(nproc)  && gem install oj -v 3.17.3  && gem install json -v 2.19.9  && gem install rexml -v 3.4.4  && gem install async -v 2.24.0  && gem install async-http -v 0.89.0  && gem install fluentd -v 1.19.4  && unset MAKEFLAGS  && export GEM_DIR=$(ruby -e 'puts Gem.dir')  && echo GEM_DIR=$GEM_DIR  && rm -rf $GEM_DIR/cache/*.gem  && find $GEM_DIR -maxdepth 3 -type d -name test -or -name ext -or -name spec -or -name benchmark | xargs -r rm -rfv  && find $GEM_DIR -name "*.so" | xargs -r strip  && dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"  && wget -O /tmp/jemalloc-5.3.0.tar.bz2 https://github.com/jemalloc/jemalloc/releases/download/5.3.0/jemalloc-5.3.0.tar.bz2  && cd /tmp && tar -xjf jemalloc-5.3.0.tar.bz2 --no-same-owner && cd jemalloc-5.3.0/  && (echo "je_cv_madv_free=no" > config.cache) && ./configure -C && make  && mv lib/libjemalloc.so.2 /usr/lib  && apt-get purge -y --auto-remove                   -o APT::AutoRemove::RecommendsImportant=false                   $buildDeps                   '*-dev'  && rm -rf /var/lib/apt/lists/*  && rm -rf /tmp/* /var/tmp/* # buildkit
# Sat, 19 Dec 2026 04:25:31 GMT
RUN groupadd -r fluent && useradd -r -g fluent fluent     && mkdir -p /fluentd/log     && mkdir -p /fluentd/etc /fluentd/plugins     && chown -R fluent /fluentd && chgrp -R fluent /fluentd # buildkit
# Sat, 19 Dec 2026 04:25:31 GMT
COPY fluent.conf /fluentd/etc/ # buildkit
# Sat, 19 Dec 2026 04:25:31 GMT
COPY entrypoint.sh /bin/ # buildkit
# Sat, 19 Dec 2026 04:25:31 GMT
ENV FLUENTD_CONF=fluent.conf
# Sat, 19 Dec 2026 04:25:31 GMT
ENV LD_PRELOAD=/usr/lib/libjemalloc.so.2
# Sat, 19 Dec 2026 04:25:31 GMT
EXPOSE map[24224/tcp:{} 5140/tcp:{}]
# Sat, 19 Dec 2026 04:25:31 GMT
USER fluent
# Sat, 19 Dec 2026 04:25:31 GMT
ENTRYPOINT ["tini" "--" "/bin/entrypoint.sh"]
# Sat, 19 Dec 2026 04:25:31 GMT
CMD ["fluentd"]
```

-	Layers:
	-	`sha256:3d0dabce55fb6fcd7ffd88ac78361d9c054eb1f9df99ca2b138f247463822874`  
		Last Modified: Sat, 19 Dec 2026 01:14:59 GMT  
		Size: 28.1 MB (28096397 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7fd69832e917a4028c8b789bd4817fda7d1b9db958cea4f6816623908cb0964a`  
		Last Modified: Sat, 19 Dec 2026 03:04:14 GMT  
		Size: 1.2 MB (1221416 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c0a1e3339b299ad58261797ee72fc4bfdc37475651a004edd60885a06fe28086`  
		Last Modified: Sat, 19 Dec 2026 03:04:14 GMT  
		Size: 189.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8154ed1c77fe8fc9a5ce52d7d533b0644cb7d0264fdafd52251969c8374ea3a1`  
		Last Modified: Sat, 19 Dec 2026 03:04:15 GMT  
		Size: 38.0 MB (38010928 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:720f5c116841dbedb35ed12b1c18f7dd478a16588538bd6dada504b607dfd722`  
		Last Modified: Sat, 19 Dec 2026 03:04:14 GMT  
		Size: 141.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2eb7e2750429650c9cefb9d57158c37d91c7d1534e96058d72d1bbfd48289496`  
		Last Modified: Sat, 19 Dec 2026 04:26:31 GMT  
		Size: 6.1 MB (6091360 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c4cef9fe8958e966f47a3d8b3b4fa4e40b511648cd08d6beee2fb1e91d5493d8`  
		Last Modified: Sat, 19 Dec 2026 04:26:31 GMT  
		Size: 1.2 KB (1181 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:271c4b8fdb266db2d28e71b031c9f04c2c7bd187b5d7564b06650412da2fbda4`  
		Last Modified: Sat, 19 Dec 2026 04:26:31 GMT  
		Size: 403.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d5ff1c5f75630d1bdfdc68545099601eb0e87b9a64ad2f6f3cb400cabcabd33f`  
		Last Modified: Sat, 19 Dec 2026 04:26:31 GMT  
		Size: 478.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `fluentd:v1.19-debian-1` - unknown; unknown

```console
$ docker pull fluentd@sha256:f31024192d9165b17c751eca8350e61b9951ebbd0e41aae42f05d774d4b446be
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2326286 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b9c1411b35152f8df17ae85115b043009cabd8cc625fa319819d6f333e03c514`

```dockerfile
```

-	Layers:
	-	`sha256:30fd04e9d6fccbc582da5e06cd24a9f4eb519c0fb49059b2672b990e41f7af59`  
		Last Modified: Sat, 19 Dec 2026 04:26:31 GMT  
		Size: 2.3 MB (2304856 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:88a39ce59fd97414e36aadcb114cd02ebd5a7c72650b4abbc2a43b75e5f4dca1`  
		Last Modified: Sat, 19 Dec 2026 04:26:31 GMT  
		Size: 21.4 KB (21430 bytes)  
		MIME: application/vnd.in-toto+json

### `fluentd:v1.19-debian-1` - linux; arm variant v7

```console
$ docker pull fluentd@sha256:43f33f480d4b2c5c171fa2e74aca05643a175de13b2d89c60c0c4f981f55a5a3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **71.3 MB (71281870 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ec35a9c25cc5a8135fd54f35724cd095173e2d65bb24a664086e3777d3dccbb2`
-	Entrypoint: `["tini","--","\/bin\/entrypoint.sh"]`
-	Default Command: `["fluentd"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:45:06 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:45:06 GMT
RUN set -eux; 	mkdir -p /usr/local/etc; 	echo 'gem: --no-document' >> /usr/local/etc/gemrc # buildkit
# Sat, 19 Dec 2026 03:54:49 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 03:54:49 GMT
ENV RUBY_VERSION=3.4.13
# Sat, 19 Dec 2026 03:54:49 GMT
ENV RUBY_DOWNLOAD_URL=https://cache.ruby-lang.org/pub/ruby/3.4/ruby-3.4.13.tar.xz
# Sat, 19 Dec 2026 03:54:49 GMT
ENV RUBY_DOWNLOAD_SHA256=6474dff9c02ea685fc44877a4807a27366bf109b176dad182108bb8c96d09589
# Sat, 19 Dec 2026 03:54:49 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		dpkg-dev 		libgdbm-dev 		ruby 		autoconf 		bzip2 		g++ 		gcc 		libbz2-dev 		libffi-dev 		libgdbm-compat-dev 		libglib2.0-dev 		libgmp-dev 		libncurses-dev 		libssl-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		wget 		xz-utils 		zlib1g-dev 	; 		rustArch=; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		'amd64') rustArch='x86_64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/x86_64-unknown-linux-gnu/rustup-init'; rustupSha256='20a06e644b0d9bd2fbdbfd52d42540bdde820ea7df86e92e533c073da0cdd43c' ;; 		'arm64') rustArch='aarch64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/aarch64-unknown-linux-gnu/rustup-init'; rustupSha256='e3853c5a252fca15252d07cb23a1bdd9377a8c6f3efa01531109281ae47f841c' ;; 	esac; 		if [ -n "$rustArch" ]; then 		mkdir -p /tmp/rust; 				wget -O /tmp/rust/rustup-init "$rustupUrl"; 		echo "$rustupSha256 */tmp/rust/rustup-init" | sha256sum --check --strict; 		chmod +x /tmp/rust/rustup-init; 				export RUSTUP_HOME='/tmp/rust/rustup' CARGO_HOME='/tmp/rust/cargo'; 		export PATH="$CARGO_HOME/bin:$PATH"; 		/tmp/rust/rustup-init -y --no-modify-path --profile minimal --default-toolchain '1.91.1' --default-host "$rustArch"; 				rustc --version; 		cargo --version; 	fi; 		wget -O ruby.tar.xz "$RUBY_DOWNLOAD_URL"; 	echo "$RUBY_DOWNLOAD_SHA256 *ruby.tar.xz" | sha256sum --check --strict; 		mkdir -p /usr/src/ruby; 	tar -xJf ruby.tar.xz -C /usr/src/ruby --strip-components=1; 	rm ruby.tar.xz; 		cd /usr/src/ruby; 		autoconf; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	export LDFLAGS='-Wl,-z,relro -Wl,-z,now'; 	./configure 		--build="$gnuArch" 		--disable-install-doc 		--enable-shared 		${rustArch:+--enable-yjit} 	; 	make -j "$(nproc)"; 	make install; 		rm -rf /tmp/rust; 	apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		cd /; 	rm -r /usr/src/ruby; 	if dpkg -l | grep -i ruby; then exit 1; fi; 	[ "$(command -v ruby)" = '/usr/local/bin/ruby' ]; 	ruby --version; 	gem --version; 	bundle --version # buildkit
# Sat, 19 Dec 2026 03:54:49 GMT
ENV GEM_HOME=/usr/local/bundle
# Sat, 19 Dec 2026 03:54:49 GMT
ENV BUNDLE_SILENCE_ROOT_WARNING=1 BUNDLE_APP_CONFIG=/usr/local/bundle
# Sat, 19 Dec 2026 03:54:49 GMT
ENV PATH=/usr/local/bundle/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:54:49 GMT
RUN set -eux; 	mkdir "$GEM_HOME"; 	chmod 1777 "$GEM_HOME" # buildkit
# Sat, 19 Dec 2026 03:54:49 GMT
CMD ["irb"]
# Sat, 19 Dec 2026 04:51:25 GMT
LABEL maintainer=Fluentd developers <fluentd@googlegroups.com>
# Sat, 19 Dec 2026 04:51:25 GMT
LABEL Description=Fluentd docker image Vendor=Fluent Organization Version=1.19.4
# Sat, 19 Dec 2026 04:51:25 GMT
RUN apt-get update  && apt-get install -y --no-install-recommends             ca-certificates tini  && buildDeps="       make gcc g++ libc-dev       wget bzip2 gnupg dirmngr     "  && apt-get install -y --no-install-recommends $buildDeps  && echo 'gem: --no-document' >> /etc/gemrc  && export MAKEFLAGS=-j$(nproc)  && gem install oj -v 3.17.3  && gem install json -v 2.19.9  && gem install rexml -v 3.4.4  && gem install async -v 2.24.0  && gem install async-http -v 0.89.0  && gem install fluentd -v 1.19.4  && unset MAKEFLAGS  && export GEM_DIR=$(ruby -e 'puts Gem.dir')  && echo GEM_DIR=$GEM_DIR  && rm -rf $GEM_DIR/cache/*.gem  && find $GEM_DIR -maxdepth 3 -type d -name test -or -name ext -or -name spec -or -name benchmark | xargs -r rm -rfv  && find $GEM_DIR -name "*.so" | xargs -r strip  && dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"  && wget -O /tmp/jemalloc-5.3.0.tar.bz2 https://github.com/jemalloc/jemalloc/releases/download/5.3.0/jemalloc-5.3.0.tar.bz2  && cd /tmp && tar -xjf jemalloc-5.3.0.tar.bz2 --no-same-owner && cd jemalloc-5.3.0/  && (echo "je_cv_madv_free=no" > config.cache) && ./configure -C && make  && mv lib/libjemalloc.so.2 /usr/lib  && apt-get purge -y --auto-remove                   -o APT::AutoRemove::RecommendsImportant=false                   $buildDeps                   '*-dev'  && rm -rf /var/lib/apt/lists/*  && rm -rf /tmp/* /var/tmp/* # buildkit
# Sat, 19 Dec 2026 04:51:26 GMT
RUN groupadd -r fluent && useradd -r -g fluent fluent     && mkdir -p /fluentd/log     && mkdir -p /fluentd/etc /fluentd/plugins     && chown -R fluent /fluentd && chgrp -R fluent /fluentd # buildkit
# Sat, 19 Dec 2026 04:51:26 GMT
COPY fluent.conf /fluentd/etc/ # buildkit
# Sat, 19 Dec 2026 04:51:26 GMT
COPY entrypoint.sh /bin/ # buildkit
# Sat, 19 Dec 2026 04:51:26 GMT
ENV FLUENTD_CONF=fluent.conf
# Sat, 19 Dec 2026 04:51:26 GMT
ENV LD_PRELOAD=/usr/lib/libjemalloc.so.2
# Sat, 19 Dec 2026 04:51:26 GMT
EXPOSE map[24224/tcp:{} 5140/tcp:{}]
# Sat, 19 Dec 2026 04:51:26 GMT
USER fluent
# Sat, 19 Dec 2026 04:51:26 GMT
ENTRYPOINT ["tini" "--" "/bin/entrypoint.sh"]
# Sat, 19 Dec 2026 04:51:26 GMT
CMD ["fluentd"]
```

-	Layers:
	-	`sha256:67ddc0e63a62f9370b2107407107cd4b1bc90be9db4d27a74cd0283f1beac1d2`  
		Last Modified: Sat, 19 Dec 2026 01:15:40 GMT  
		Size: 26.3 MB (26348740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca88abbcf80d2959f6665ff06d0b248bf08e6971c09ebf84a82a5152e819d919`  
		Last Modified: Sat, 19 Dec 2026 03:48:46 GMT  
		Size: 1.2 MB (1195798 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:75df8a8cd75d7ea87370a29218864955f0cf7693c5f0e68757f457ae02ae3b2b`  
		Last Modified: Sat, 19 Dec 2026 03:48:46 GMT  
		Size: 190.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca51994b66f1e224b359040291bae3635336460cedeee28d496f90d141b96acc`  
		Last Modified: Sat, 19 Dec 2026 03:55:05 GMT  
		Size: 37.9 MB (37877467 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48b65faa48e9ed1597fff3dc9bd8a242c8b6827d1a50ee5f7956e75024ad8355`  
		Last Modified: Sat, 19 Dec 2026 03:55:04 GMT  
		Size: 141.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:13216fc6029546fbec90d9f126bfa0a799cae2af571031972dbc353c6b2da31b`  
		Last Modified: Sat, 19 Dec 2026 04:52:15 GMT  
		Size: 5.9 MB (5857471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e52ca65946428413f4b6ab0b1c1575ccc63ddb7a7e7d67e0f8dd2674dcc4b6ce`  
		Last Modified: Sat, 19 Dec 2026 04:52:15 GMT  
		Size: 1.2 KB (1180 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8466c215408590833df8e89504c4b83b2150b1231b6d8436ffd5b63953645260`  
		Last Modified: Sat, 19 Dec 2026 04:52:15 GMT  
		Size: 406.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bbbaf7083377360ae5186e8a74190711cfe2b245180352c58ef2193f05ec8f21`  
		Last Modified: Sat, 19 Dec 2026 04:52:15 GMT  
		Size: 477.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `fluentd:v1.19-debian-1` - unknown; unknown

```console
$ docker pull fluentd@sha256:57d4ee97fa478a017098d65fde510269c03136ab1a4aec60a79e4c230623f044
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2323266 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:235be7ffa05779780ca882df24ea3efc79490e2b35bca4d51b057da6e086b8c1`

```dockerfile
```

-	Layers:
	-	`sha256:d39610330260517d28e68978bfaa3cb601029c3fc377a57497b785d3156316cd`  
		Last Modified: Sat, 19 Dec 2026 04:52:14 GMT  
		Size: 2.3 MB (2301836 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ca2fac77351552c104a2ad7acc9affeb816bb49f37e016628759407293465110`  
		Last Modified: Sat, 19 Dec 2026 04:52:14 GMT  
		Size: 21.4 KB (21430 bytes)  
		MIME: application/vnd.in-toto+json

### `fluentd:v1.19-debian-1` - linux; arm64 variant v8

```console
$ docker pull fluentd@sha256:aa0a60e65f7c6ca3c3218805daa0bf77b2fbacf79bb398f1d16460260dee5403
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **79.9 MB (79879594 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ca5f85efe8f9e8833849a814a82af53e120ecc22117d65ae5641130d2e6eaa12`
-	Entrypoint: `["tini","--","\/bin\/entrypoint.sh"]`
-	Default Command: `["fluentd"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:13:56 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:13:57 GMT
RUN set -eux; 	mkdir -p /usr/local/etc; 	echo 'gem: --no-document' >> /usr/local/etc/gemrc # buildkit
# Sat, 19 Dec 2026 03:16:32 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 03:16:32 GMT
ENV RUBY_VERSION=3.4.13
# Sat, 19 Dec 2026 03:16:32 GMT
ENV RUBY_DOWNLOAD_URL=https://cache.ruby-lang.org/pub/ruby/3.4/ruby-3.4.13.tar.xz
# Sat, 19 Dec 2026 03:16:32 GMT
ENV RUBY_DOWNLOAD_SHA256=6474dff9c02ea685fc44877a4807a27366bf109b176dad182108bb8c96d09589
# Sat, 19 Dec 2026 03:16:32 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		dpkg-dev 		libgdbm-dev 		ruby 		autoconf 		bzip2 		g++ 		gcc 		libbz2-dev 		libffi-dev 		libgdbm-compat-dev 		libglib2.0-dev 		libgmp-dev 		libncurses-dev 		libssl-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		wget 		xz-utils 		zlib1g-dev 	; 		rustArch=; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		'amd64') rustArch='x86_64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/x86_64-unknown-linux-gnu/rustup-init'; rustupSha256='20a06e644b0d9bd2fbdbfd52d42540bdde820ea7df86e92e533c073da0cdd43c' ;; 		'arm64') rustArch='aarch64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/aarch64-unknown-linux-gnu/rustup-init'; rustupSha256='e3853c5a252fca15252d07cb23a1bdd9377a8c6f3efa01531109281ae47f841c' ;; 	esac; 		if [ -n "$rustArch" ]; then 		mkdir -p /tmp/rust; 				wget -O /tmp/rust/rustup-init "$rustupUrl"; 		echo "$rustupSha256 */tmp/rust/rustup-init" | sha256sum --check --strict; 		chmod +x /tmp/rust/rustup-init; 				export RUSTUP_HOME='/tmp/rust/rustup' CARGO_HOME='/tmp/rust/cargo'; 		export PATH="$CARGO_HOME/bin:$PATH"; 		/tmp/rust/rustup-init -y --no-modify-path --profile minimal --default-toolchain '1.91.1' --default-host "$rustArch"; 				rustc --version; 		cargo --version; 	fi; 		wget -O ruby.tar.xz "$RUBY_DOWNLOAD_URL"; 	echo "$RUBY_DOWNLOAD_SHA256 *ruby.tar.xz" | sha256sum --check --strict; 		mkdir -p /usr/src/ruby; 	tar -xJf ruby.tar.xz -C /usr/src/ruby --strip-components=1; 	rm ruby.tar.xz; 		cd /usr/src/ruby; 		autoconf; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	export LDFLAGS='-Wl,-z,relro -Wl,-z,now'; 	./configure 		--build="$gnuArch" 		--disable-install-doc 		--enable-shared 		${rustArch:+--enable-yjit} 	; 	make -j "$(nproc)"; 	make install; 		rm -rf /tmp/rust; 	apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		cd /; 	rm -r /usr/src/ruby; 	if dpkg -l | grep -i ruby; then exit 1; fi; 	[ "$(command -v ruby)" = '/usr/local/bin/ruby' ]; 	ruby --version; 	gem --version; 	bundle --version # buildkit
# Sat, 19 Dec 2026 03:16:32 GMT
ENV GEM_HOME=/usr/local/bundle
# Sat, 19 Dec 2026 03:16:32 GMT
ENV BUNDLE_SILENCE_ROOT_WARNING=1 BUNDLE_APP_CONFIG=/usr/local/bundle
# Sat, 19 Dec 2026 03:16:32 GMT
ENV PATH=/usr/local/bundle/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:16:32 GMT
RUN set -eux; 	mkdir "$GEM_HOME"; 	chmod 1777 "$GEM_HOME" # buildkit
# Sat, 19 Dec 2026 03:16:32 GMT
CMD ["irb"]
# Sat, 19 Dec 2026 04:24:40 GMT
LABEL maintainer=Fluentd developers <fluentd@googlegroups.com>
# Sat, 19 Dec 2026 04:24:40 GMT
LABEL Description=Fluentd docker image Vendor=Fluent Organization Version=1.19.4
# Sat, 19 Dec 2026 04:24:40 GMT
RUN apt-get update  && apt-get install -y --no-install-recommends             ca-certificates tini  && buildDeps="       make gcc g++ libc-dev       wget bzip2 gnupg dirmngr     "  && apt-get install -y --no-install-recommends $buildDeps  && echo 'gem: --no-document' >> /etc/gemrc  && export MAKEFLAGS=-j$(nproc)  && gem install oj -v 3.17.3  && gem install json -v 2.19.9  && gem install rexml -v 3.4.4  && gem install async -v 2.24.0  && gem install async-http -v 0.89.0  && gem install fluentd -v 1.19.4  && unset MAKEFLAGS  && export GEM_DIR=$(ruby -e 'puts Gem.dir')  && echo GEM_DIR=$GEM_DIR  && rm -rf $GEM_DIR/cache/*.gem  && find $GEM_DIR -maxdepth 3 -type d -name test -or -name ext -or -name spec -or -name benchmark | xargs -r rm -rfv  && find $GEM_DIR -name "*.so" | xargs -r strip  && dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"  && wget -O /tmp/jemalloc-5.3.0.tar.bz2 https://github.com/jemalloc/jemalloc/releases/download/5.3.0/jemalloc-5.3.0.tar.bz2  && cd /tmp && tar -xjf jemalloc-5.3.0.tar.bz2 --no-same-owner && cd jemalloc-5.3.0/  && (echo "je_cv_madv_free=no" > config.cache) && ./configure -C && make  && mv lib/libjemalloc.so.2 /usr/lib  && apt-get purge -y --auto-remove                   -o APT::AutoRemove::RecommendsImportant=false                   $buildDeps                   '*-dev'  && rm -rf /var/lib/apt/lists/*  && rm -rf /tmp/* /var/tmp/* # buildkit
# Sat, 19 Dec 2026 04:24:40 GMT
RUN groupadd -r fluent && useradd -r -g fluent fluent     && mkdir -p /fluentd/log     && mkdir -p /fluentd/etc /fluentd/plugins     && chown -R fluent /fluentd && chgrp -R fluent /fluentd # buildkit
# Sat, 19 Dec 2026 04:24:40 GMT
COPY fluent.conf /fluentd/etc/ # buildkit
# Sat, 19 Dec 2026 04:24:40 GMT
COPY entrypoint.sh /bin/ # buildkit
# Sat, 19 Dec 2026 04:24:40 GMT
ENV FLUENTD_CONF=fluent.conf
# Sat, 19 Dec 2026 04:24:40 GMT
ENV LD_PRELOAD=/usr/lib/libjemalloc.so.2
# Sat, 19 Dec 2026 04:24:40 GMT
EXPOSE map[24224/tcp:{} 5140/tcp:{}]
# Sat, 19 Dec 2026 04:24:40 GMT
USER fluent
# Sat, 19 Dec 2026 04:24:40 GMT
ENTRYPOINT ["tini" "--" "/bin/entrypoint.sh"]
# Sat, 19 Dec 2026 04:24:40 GMT
CMD ["fluentd"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd6161d2d42b1ef503bc15bec6106b635da3a51fcc6025f7f40ef700f1440172`  
		Last Modified: Sat, 19 Dec 2026 03:16:47 GMT  
		Size: 1.2 MB (1219365 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:495ed3a43a57fe685c05956daec4cca578b88b2ef3178317d7af83b19e0be0bb`  
		Last Modified: Sat, 19 Dec 2026 03:16:47 GMT  
		Size: 190.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6cfdf7b922c7b4987d2f3287d0e7d3bb6576200fa958a3953729b0381894ad6c`  
		Last Modified: Sat, 19 Dec 2026 03:16:48 GMT  
		Size: 42.2 MB (42191427 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a07c9e73b92e0b4bc57b19e1d269d909dc67119596009e9b6f11f09fa19735fd`  
		Last Modified: Sat, 19 Dec 2026 03:16:47 GMT  
		Size: 144.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6fbc23fc68c60989b66cde0b483529342dbd59e0bf65df0eeb1dbd82d27a9bcc`  
		Last Modified: Sat, 19 Dec 2026 04:25:28 GMT  
		Size: 6.2 MB (6182121 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f40d00539d4bd35f3ebb30d5bf4061b8996cdebb4834c4426265465ff25123a`  
		Last Modified: Sat, 19 Dec 2026 04:25:28 GMT  
		Size: 1.2 KB (1180 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e349d5320173e8eae31cb3ca1cbb681cbe10faa2e10eeb513da939a9c60561f`  
		Last Modified: Sat, 19 Dec 2026 04:25:28 GMT  
		Size: 402.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f4bac2fb1a0d169692143cc51a94eedb5822463e8083f0bc31a1f9bebf831d5a`  
		Last Modified: Sat, 19 Dec 2026 04:25:28 GMT  
		Size: 474.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `fluentd:v1.19-debian-1` - unknown; unknown

```console
$ docker pull fluentd@sha256:d2e92309bb5d7dfc9a5f6b61928372d785b7716f73a416db963528cfbe2b35b4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2322176 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3845d7591bc4f3decee6c49894c6035cf25fcc15c6e7b9cce80cef00f1f1da99`

```dockerfile
```

-	Layers:
	-	`sha256:2e35eb1f539d895c5e2eac42948c0e2270dbe5e4404ee96da794bfc47843cbfd`  
		Last Modified: Sat, 19 Dec 2026 04:25:28 GMT  
		Size: 2.3 MB (2300716 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:64d41ff09ba821fdbcb8b506814817fd4178fe3d20856b6f899a0f076823fb16`  
		Last Modified: Sat, 19 Dec 2026 04:25:28 GMT  
		Size: 21.5 KB (21460 bytes)  
		MIME: application/vnd.in-toto+json

### `fluentd:v1.19-debian-1` - linux; 386

```console
$ docker pull fluentd@sha256:2fe8e8cd64ff80aeee322bf1d670394c205ca0da3ffee84845c9e8569793e1b8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **76.6 MB (76636663 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:34f85e950a0a112a5706c340656cd06ba57765c1e12b0cd9c7baa48f79d8df1d`
-	Entrypoint: `["tini","--","\/bin\/entrypoint.sh"]`
-	Default Command: `["fluentd"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:03:22 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:03:22 GMT
RUN set -eux; 	mkdir -p /usr/local/etc; 	echo 'gem: --no-document' >> /usr/local/etc/gemrc # buildkit
# Sat, 19 Dec 2026 03:08:47 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 03:08:47 GMT
ENV RUBY_VERSION=3.4.13
# Sat, 19 Dec 2026 03:08:47 GMT
ENV RUBY_DOWNLOAD_URL=https://cache.ruby-lang.org/pub/ruby/3.4/ruby-3.4.13.tar.xz
# Sat, 19 Dec 2026 03:08:47 GMT
ENV RUBY_DOWNLOAD_SHA256=6474dff9c02ea685fc44877a4807a27366bf109b176dad182108bb8c96d09589
# Sat, 19 Dec 2026 03:08:47 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		dpkg-dev 		libgdbm-dev 		ruby 		autoconf 		bzip2 		g++ 		gcc 		libbz2-dev 		libffi-dev 		libgdbm-compat-dev 		libglib2.0-dev 		libgmp-dev 		libncurses-dev 		libssl-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		wget 		xz-utils 		zlib1g-dev 	; 		rustArch=; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		'amd64') rustArch='x86_64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/x86_64-unknown-linux-gnu/rustup-init'; rustupSha256='20a06e644b0d9bd2fbdbfd52d42540bdde820ea7df86e92e533c073da0cdd43c' ;; 		'arm64') rustArch='aarch64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/aarch64-unknown-linux-gnu/rustup-init'; rustupSha256='e3853c5a252fca15252d07cb23a1bdd9377a8c6f3efa01531109281ae47f841c' ;; 	esac; 		if [ -n "$rustArch" ]; then 		mkdir -p /tmp/rust; 				wget -O /tmp/rust/rustup-init "$rustupUrl"; 		echo "$rustupSha256 */tmp/rust/rustup-init" | sha256sum --check --strict; 		chmod +x /tmp/rust/rustup-init; 				export RUSTUP_HOME='/tmp/rust/rustup' CARGO_HOME='/tmp/rust/cargo'; 		export PATH="$CARGO_HOME/bin:$PATH"; 		/tmp/rust/rustup-init -y --no-modify-path --profile minimal --default-toolchain '1.91.1' --default-host "$rustArch"; 				rustc --version; 		cargo --version; 	fi; 		wget -O ruby.tar.xz "$RUBY_DOWNLOAD_URL"; 	echo "$RUBY_DOWNLOAD_SHA256 *ruby.tar.xz" | sha256sum --check --strict; 		mkdir -p /usr/src/ruby; 	tar -xJf ruby.tar.xz -C /usr/src/ruby --strip-components=1; 	rm ruby.tar.xz; 		cd /usr/src/ruby; 		autoconf; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	export LDFLAGS='-Wl,-z,relro -Wl,-z,now'; 	./configure 		--build="$gnuArch" 		--disable-install-doc 		--enable-shared 		${rustArch:+--enable-yjit} 	; 	make -j "$(nproc)"; 	make install; 		rm -rf /tmp/rust; 	apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		cd /; 	rm -r /usr/src/ruby; 	if dpkg -l | grep -i ruby; then exit 1; fi; 	[ "$(command -v ruby)" = '/usr/local/bin/ruby' ]; 	ruby --version; 	gem --version; 	bundle --version # buildkit
# Sat, 19 Dec 2026 03:08:47 GMT
ENV GEM_HOME=/usr/local/bundle
# Sat, 19 Dec 2026 03:08:47 GMT
ENV BUNDLE_SILENCE_ROOT_WARNING=1 BUNDLE_APP_CONFIG=/usr/local/bundle
# Sat, 19 Dec 2026 03:08:47 GMT
ENV PATH=/usr/local/bundle/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:08:47 GMT
RUN set -eux; 	mkdir "$GEM_HOME"; 	chmod 1777 "$GEM_HOME" # buildkit
# Sat, 19 Dec 2026 03:08:47 GMT
CMD ["irb"]
# Sat, 19 Dec 2026 03:44:48 GMT
LABEL maintainer=Fluentd developers <fluentd@googlegroups.com>
# Sat, 19 Dec 2026 03:44:48 GMT
LABEL Description=Fluentd docker image Vendor=Fluent Organization Version=1.19.4
# Sat, 19 Dec 2026 03:44:48 GMT
RUN apt-get update  && apt-get install -y --no-install-recommends             ca-certificates tini  && buildDeps="       make gcc g++ libc-dev       wget bzip2 gnupg dirmngr     "  && apt-get install -y --no-install-recommends $buildDeps  && echo 'gem: --no-document' >> /etc/gemrc  && export MAKEFLAGS=-j$(nproc)  && gem install oj -v 3.17.3  && gem install json -v 2.19.9  && gem install rexml -v 3.4.4  && gem install async -v 2.24.0  && gem install async-http -v 0.89.0  && gem install fluentd -v 1.19.4  && unset MAKEFLAGS  && export GEM_DIR=$(ruby -e 'puts Gem.dir')  && echo GEM_DIR=$GEM_DIR  && rm -rf $GEM_DIR/cache/*.gem  && find $GEM_DIR -maxdepth 3 -type d -name test -or -name ext -or -name spec -or -name benchmark | xargs -r rm -rfv  && find $GEM_DIR -name "*.so" | xargs -r strip  && dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"  && wget -O /tmp/jemalloc-5.3.0.tar.bz2 https://github.com/jemalloc/jemalloc/releases/download/5.3.0/jemalloc-5.3.0.tar.bz2  && cd /tmp && tar -xjf jemalloc-5.3.0.tar.bz2 --no-same-owner && cd jemalloc-5.3.0/  && (echo "je_cv_madv_free=no" > config.cache) && ./configure -C && make  && mv lib/libjemalloc.so.2 /usr/lib  && apt-get purge -y --auto-remove                   -o APT::AutoRemove::RecommendsImportant=false                   $buildDeps                   '*-dev'  && rm -rf /var/lib/apt/lists/*  && rm -rf /tmp/* /var/tmp/* # buildkit
# Sat, 19 Dec 2026 03:44:48 GMT
RUN groupadd -r fluent && useradd -r -g fluent fluent     && mkdir -p /fluentd/log     && mkdir -p /fluentd/etc /fluentd/plugins     && chown -R fluent /fluentd && chgrp -R fluent /fluentd # buildkit
# Sat, 19 Dec 2026 03:44:48 GMT
COPY fluent.conf /fluentd/etc/ # buildkit
# Sat, 19 Dec 2026 03:44:48 GMT
COPY entrypoint.sh /bin/ # buildkit
# Sat, 19 Dec 2026 03:44:48 GMT
ENV FLUENTD_CONF=fluent.conf
# Sat, 19 Dec 2026 03:44:48 GMT
ENV LD_PRELOAD=/usr/lib/libjemalloc.so.2
# Sat, 19 Dec 2026 03:44:48 GMT
EXPOSE map[24224/tcp:{} 5140/tcp:{}]
# Sat, 19 Dec 2026 03:44:48 GMT
USER fluent
# Sat, 19 Dec 2026 03:44:48 GMT
ENTRYPOINT ["tini" "--" "/bin/entrypoint.sh"]
# Sat, 19 Dec 2026 03:44:48 GMT
CMD ["fluentd"]
```

-	Layers:
	-	`sha256:fa3b425bceec8c30f26c22d8a5db7c56ee56338a3482a586601cac5c53df26c6`  
		Last Modified: Sat, 19 Dec 2026 01:16:48 GMT  
		Size: 31.4 MB (31445065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a6fdf82d6fecbfab8b9ff1a6dcca38d267ef39b011be00dadedd86e5b244a7f3`  
		Last Modified: Sat, 19 Dec 2026 03:06:09 GMT  
		Size: 1.2 MB (1245332 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:542f1fcb787824c0eb1fcca3579f80e5bcc4f81aac9f1660fd7c6c0dd3826740`  
		Last Modified: Sat, 19 Dec 2026 03:06:09 GMT  
		Size: 190.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a968658bfd5e76fd8df337ebf9ee41b0e2eb6cbee348dd1eb94c84015252845`  
		Last Modified: Sat, 19 Dec 2026 03:09:01 GMT  
		Size: 37.8 MB (37766809 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ebb888bb68b12c12720346532068ec1d4cad90979fb199d3b343cabbc0633006`  
		Last Modified: Sat, 19 Dec 2026 03:09:00 GMT  
		Size: 143.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f40ed24c1b34d72cb1e60fafc922b6dc9106f4130acbd862fffa56c9a09a596`  
		Last Modified: Sat, 19 Dec 2026 03:45:53 GMT  
		Size: 6.2 MB (6177066 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f83a1951e29703c2f1165dd859e3981c1e8b3c72511de76d1fc4bc0409050c83`  
		Last Modified: Sat, 19 Dec 2026 03:45:52 GMT  
		Size: 1.2 KB (1179 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1f3e65b27305b907ce82aee15eae836af18fcc1d022da4a2066fe583d009d1fb`  
		Last Modified: Sat, 19 Dec 2026 03:45:52 GMT  
		Size: 403.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ec0e62a7cb7879068dc312b3d079a58d3a7b7c456aedbe2f389dce37b848bfda`  
		Last Modified: Sat, 19 Dec 2026 03:45:52 GMT  
		Size: 476.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `fluentd:v1.19-debian-1` - unknown; unknown

```console
$ docker pull fluentd@sha256:303783cc15eab9caabb8b05cee7dbdddf8b786f7710b3a648365f1334b9272e7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2318818 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4f3c8d40980b11ce8482156263b6a733d93d3210eaa2f6183dd7094f11d95f2e`

```dockerfile
```

-	Layers:
	-	`sha256:cde534796d480aebb8ec22e84bb38b1fc59e9b0af543d78715782d4d478b3517`  
		Last Modified: Sat, 19 Dec 2026 03:45:52 GMT  
		Size: 2.3 MB (2297528 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f4925ee06d1586bebb24790f2ddc8a1bf61951568c2d8ebf5def83620a7ca475`  
		Last Modified: Sat, 19 Dec 2026 03:45:52 GMT  
		Size: 21.3 KB (21290 bytes)  
		MIME: application/vnd.in-toto+json

### `fluentd:v1.19-debian-1` - linux; ppc64le

```console
$ docker pull fluentd@sha256:ddab96d4b0964b8e07a8a06292c3f9877e396fae1f01461a02088f8837ba3fe5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **81.4 MB (81380792 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:10446fb1646a68c230c2fe59ec53029401ae96968e033435093324066f5fa213`
-	Entrypoint: `["tini","--","\/bin\/entrypoint.sh"]`
-	Default Command: `["fluentd"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 09:17:34 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 09:17:34 GMT
RUN set -eux; 	mkdir -p /usr/local/etc; 	echo 'gem: --no-document' >> /usr/local/etc/gemrc # buildkit
# Sat, 19 Dec 2026 09:40:02 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 09:40:02 GMT
ENV RUBY_VERSION=3.4.13
# Sat, 19 Dec 2026 09:40:02 GMT
ENV RUBY_DOWNLOAD_URL=https://cache.ruby-lang.org/pub/ruby/3.4/ruby-3.4.13.tar.xz
# Sat, 19 Dec 2026 09:40:02 GMT
ENV RUBY_DOWNLOAD_SHA256=6474dff9c02ea685fc44877a4807a27366bf109b176dad182108bb8c96d09589
# Sat, 19 Dec 2026 09:40:02 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		dpkg-dev 		libgdbm-dev 		ruby 		autoconf 		bzip2 		g++ 		gcc 		libbz2-dev 		libffi-dev 		libgdbm-compat-dev 		libglib2.0-dev 		libgmp-dev 		libncurses-dev 		libssl-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		wget 		xz-utils 		zlib1g-dev 	; 		rustArch=; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		'amd64') rustArch='x86_64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/x86_64-unknown-linux-gnu/rustup-init'; rustupSha256='20a06e644b0d9bd2fbdbfd52d42540bdde820ea7df86e92e533c073da0cdd43c' ;; 		'arm64') rustArch='aarch64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/aarch64-unknown-linux-gnu/rustup-init'; rustupSha256='e3853c5a252fca15252d07cb23a1bdd9377a8c6f3efa01531109281ae47f841c' ;; 	esac; 		if [ -n "$rustArch" ]; then 		mkdir -p /tmp/rust; 				wget -O /tmp/rust/rustup-init "$rustupUrl"; 		echo "$rustupSha256 */tmp/rust/rustup-init" | sha256sum --check --strict; 		chmod +x /tmp/rust/rustup-init; 				export RUSTUP_HOME='/tmp/rust/rustup' CARGO_HOME='/tmp/rust/cargo'; 		export PATH="$CARGO_HOME/bin:$PATH"; 		/tmp/rust/rustup-init -y --no-modify-path --profile minimal --default-toolchain '1.91.1' --default-host "$rustArch"; 				rustc --version; 		cargo --version; 	fi; 		wget -O ruby.tar.xz "$RUBY_DOWNLOAD_URL"; 	echo "$RUBY_DOWNLOAD_SHA256 *ruby.tar.xz" | sha256sum --check --strict; 		mkdir -p /usr/src/ruby; 	tar -xJf ruby.tar.xz -C /usr/src/ruby --strip-components=1; 	rm ruby.tar.xz; 		cd /usr/src/ruby; 		autoconf; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	export LDFLAGS='-Wl,-z,relro -Wl,-z,now'; 	./configure 		--build="$gnuArch" 		--disable-install-doc 		--enable-shared 		${rustArch:+--enable-yjit} 	; 	make -j "$(nproc)"; 	make install; 		rm -rf /tmp/rust; 	apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		cd /; 	rm -r /usr/src/ruby; 	if dpkg -l | grep -i ruby; then exit 1; fi; 	[ "$(command -v ruby)" = '/usr/local/bin/ruby' ]; 	ruby --version; 	gem --version; 	bundle --version # buildkit
# Sat, 19 Dec 2026 09:40:02 GMT
ENV GEM_HOME=/usr/local/bundle
# Sat, 19 Dec 2026 09:40:02 GMT
ENV BUNDLE_SILENCE_ROOT_WARNING=1 BUNDLE_APP_CONFIG=/usr/local/bundle
# Sat, 19 Dec 2026 09:40:02 GMT
ENV PATH=/usr/local/bundle/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 09:40:03 GMT
RUN set -eux; 	mkdir "$GEM_HOME"; 	chmod 1777 "$GEM_HOME" # buildkit
# Sat, 19 Dec 2026 09:40:03 GMT
CMD ["irb"]
# Sat, 19 Dec 2026 14:29:25 GMT
LABEL maintainer=Fluentd developers <fluentd@googlegroups.com>
# Sat, 19 Dec 2026 14:29:25 GMT
LABEL Description=Fluentd docker image Vendor=Fluent Organization Version=1.19.4
# Sat, 19 Dec 2026 14:29:25 GMT
RUN apt-get update  && apt-get install -y --no-install-recommends             ca-certificates tini  && buildDeps="       make gcc g++ libc-dev       wget bzip2 gnupg dirmngr     "  && apt-get install -y --no-install-recommends $buildDeps  && echo 'gem: --no-document' >> /etc/gemrc  && export MAKEFLAGS=-j$(nproc)  && gem install oj -v 3.17.3  && gem install json -v 2.19.9  && gem install rexml -v 3.4.4  && gem install async -v 2.24.0  && gem install async-http -v 0.89.0  && gem install fluentd -v 1.19.4  && unset MAKEFLAGS  && export GEM_DIR=$(ruby -e 'puts Gem.dir')  && echo GEM_DIR=$GEM_DIR  && rm -rf $GEM_DIR/cache/*.gem  && find $GEM_DIR -maxdepth 3 -type d -name test -or -name ext -or -name spec -or -name benchmark | xargs -r rm -rfv  && find $GEM_DIR -name "*.so" | xargs -r strip  && dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"  && wget -O /tmp/jemalloc-5.3.0.tar.bz2 https://github.com/jemalloc/jemalloc/releases/download/5.3.0/jemalloc-5.3.0.tar.bz2  && cd /tmp && tar -xjf jemalloc-5.3.0.tar.bz2 --no-same-owner && cd jemalloc-5.3.0/  && (echo "je_cv_madv_free=no" > config.cache) && ./configure -C && make  && mv lib/libjemalloc.so.2 /usr/lib  && apt-get purge -y --auto-remove                   -o APT::AutoRemove::RecommendsImportant=false                   $buildDeps                   '*-dev'  && rm -rf /var/lib/apt/lists/*  && rm -rf /tmp/* /var/tmp/* # buildkit
# Sat, 19 Dec 2026 14:29:26 GMT
RUN groupadd -r fluent && useradd -r -g fluent fluent     && mkdir -p /fluentd/log     && mkdir -p /fluentd/etc /fluentd/plugins     && chown -R fluent /fluentd && chgrp -R fluent /fluentd # buildkit
# Sat, 19 Dec 2026 14:29:26 GMT
COPY fluent.conf /fluentd/etc/ # buildkit
# Sat, 19 Dec 2026 14:29:26 GMT
COPY entrypoint.sh /bin/ # buildkit
# Sat, 19 Dec 2026 14:29:26 GMT
ENV FLUENTD_CONF=fluent.conf
# Sat, 19 Dec 2026 14:29:26 GMT
ENV LD_PRELOAD=/usr/lib/libjemalloc.so.2
# Sat, 19 Dec 2026 14:29:26 GMT
EXPOSE map[24224/tcp:{} 5140/tcp:{}]
# Sat, 19 Dec 2026 14:29:26 GMT
USER fluent
# Sat, 19 Dec 2026 14:29:26 GMT
ENTRYPOINT ["tini" "--" "/bin/entrypoint.sh"]
# Sat, 19 Dec 2026 14:29:26 GMT
CMD ["fluentd"]
```

-	Layers:
	-	`sha256:a00ffc9f1441bd3e97b65fb4fe3c14a6963af981adf5b5b920791a131eb2384a`  
		Last Modified: Sat, 19 Dec 2026 01:18:24 GMT  
		Size: 33.7 MB (33738339 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c360fd6cb1ef1712abe90a360c12f932440bd289b36daca38ce3a0d09ba8a320`  
		Last Modified: Sat, 19 Dec 2026 09:23:22 GMT  
		Size: 1.3 MB (1268082 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7a8cc93959937592eeb97c71daa648caced1a043307fe053dd818b06e7802f65`  
		Last Modified: Sat, 19 Dec 2026 09:23:22 GMT  
		Size: 190.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d6d919e52dc46355fc8997539bf8220ecec84a7ce202ea28a78422427f32c0b`  
		Last Modified: Sat, 19 Dec 2026 09:40:32 GMT  
		Size: 39.6 MB (39648193 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2df9b58165515d9319a6953640f97d696da04b23cc0db36a2046bf3fd20d2c9e`  
		Last Modified: Sat, 19 Dec 2026 09:40:31 GMT  
		Size: 142.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:711e473543fb306a377e89547e4e7e5f657ca1b992cc574079d1c3356edbb32a`  
		Last Modified: Sat, 19 Dec 2026 14:30:57 GMT  
		Size: 6.7 MB (6723786 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9abf660bd95c78e8dcd78cfc7f0e083113f25d8c82f64702dc1f0d0f5675ad50`  
		Last Modified: Sat, 19 Dec 2026 14:30:57 GMT  
		Size: 1.2 KB (1177 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3701622acd4858446305d7f73ee370ad9a11a4b3a264d1cd1005bc4fb0143199`  
		Last Modified: Sat, 19 Dec 2026 14:30:57 GMT  
		Size: 405.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6f6f328397a9586365a7754b907b7b713a6011b90b3fe61de22d72d4deff0796`  
		Last Modified: Sat, 19 Dec 2026 14:30:57 GMT  
		Size: 478.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `fluentd:v1.19-debian-1` - unknown; unknown

```console
$ docker pull fluentd@sha256:31624cc5f468826b9b0ac5088744348b77eff7ab9a50fc243556a4101bf5eb73
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2325508 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7a241e32e078c816acc4eb7232a3c6bce396b93fd0de6cf4bbc70b629e065209`

```dockerfile
```

-	Layers:
	-	`sha256:29b480990231b8532e3ba9a8366595ffaa96852732db6f9dde8fced0560a2863`  
		Last Modified: Sat, 19 Dec 2026 14:30:57 GMT  
		Size: 2.3 MB (2304127 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0a91acb725517b35662c4b6c8e4ec0bd635205b11f037aadd9754db4a68bdf21`  
		Last Modified: Sat, 19 Dec 2026 14:30:57 GMT  
		Size: 21.4 KB (21381 bytes)  
		MIME: application/vnd.in-toto+json

### `fluentd:v1.19-debian-1` - linux; s390x

```console
$ docker pull fluentd@sha256:fc20a2a1074c44a4445bd5b0da3e7ef88f11118310b1fbb443abb721b107ecdc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **77.1 MB (77138613 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:87edb08ff8e56ac41f7cfac620332e74cd46e8683f8105282a8ce696fd445311`
-	Entrypoint: `["tini","--","\/bin\/entrypoint.sh"]`
-	Default Command: `["fluentd"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:59:11 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:59:11 GMT
RUN set -eux; 	mkdir -p /usr/local/etc; 	echo 'gem: --no-document' >> /usr/local/etc/gemrc # buildkit
# Sat, 19 Dec 2026 04:10:35 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 04:10:35 GMT
ENV RUBY_VERSION=3.4.13
# Sat, 19 Dec 2026 04:10:35 GMT
ENV RUBY_DOWNLOAD_URL=https://cache.ruby-lang.org/pub/ruby/3.4/ruby-3.4.13.tar.xz
# Sat, 19 Dec 2026 04:10:35 GMT
ENV RUBY_DOWNLOAD_SHA256=6474dff9c02ea685fc44877a4807a27366bf109b176dad182108bb8c96d09589
# Sat, 19 Dec 2026 04:10:35 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		dpkg-dev 		libgdbm-dev 		ruby 		autoconf 		bzip2 		g++ 		gcc 		libbz2-dev 		libffi-dev 		libgdbm-compat-dev 		libglib2.0-dev 		libgmp-dev 		libncurses-dev 		libssl-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		wget 		xz-utils 		zlib1g-dev 	; 		rustArch=; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		'amd64') rustArch='x86_64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/x86_64-unknown-linux-gnu/rustup-init'; rustupSha256='20a06e644b0d9bd2fbdbfd52d42540bdde820ea7df86e92e533c073da0cdd43c' ;; 		'arm64') rustArch='aarch64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/aarch64-unknown-linux-gnu/rustup-init'; rustupSha256='e3853c5a252fca15252d07cb23a1bdd9377a8c6f3efa01531109281ae47f841c' ;; 	esac; 		if [ -n "$rustArch" ]; then 		mkdir -p /tmp/rust; 				wget -O /tmp/rust/rustup-init "$rustupUrl"; 		echo "$rustupSha256 */tmp/rust/rustup-init" | sha256sum --check --strict; 		chmod +x /tmp/rust/rustup-init; 				export RUSTUP_HOME='/tmp/rust/rustup' CARGO_HOME='/tmp/rust/cargo'; 		export PATH="$CARGO_HOME/bin:$PATH"; 		/tmp/rust/rustup-init -y --no-modify-path --profile minimal --default-toolchain '1.91.1' --default-host "$rustArch"; 				rustc --version; 		cargo --version; 	fi; 		wget -O ruby.tar.xz "$RUBY_DOWNLOAD_URL"; 	echo "$RUBY_DOWNLOAD_SHA256 *ruby.tar.xz" | sha256sum --check --strict; 		mkdir -p /usr/src/ruby; 	tar -xJf ruby.tar.xz -C /usr/src/ruby --strip-components=1; 	rm ruby.tar.xz; 		cd /usr/src/ruby; 		autoconf; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	export LDFLAGS='-Wl,-z,relro -Wl,-z,now'; 	./configure 		--build="$gnuArch" 		--disable-install-doc 		--enable-shared 		${rustArch:+--enable-yjit} 	; 	make -j "$(nproc)"; 	make install; 		rm -rf /tmp/rust; 	apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		cd /; 	rm -r /usr/src/ruby; 	if dpkg -l | grep -i ruby; then exit 1; fi; 	[ "$(command -v ruby)" = '/usr/local/bin/ruby' ]; 	ruby --version; 	gem --version; 	bundle --version # buildkit
# Sat, 19 Dec 2026 04:10:35 GMT
ENV GEM_HOME=/usr/local/bundle
# Sat, 19 Dec 2026 04:10:35 GMT
ENV BUNDLE_SILENCE_ROOT_WARNING=1 BUNDLE_APP_CONFIG=/usr/local/bundle
# Sat, 19 Dec 2026 04:10:35 GMT
ENV PATH=/usr/local/bundle/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 04:10:35 GMT
RUN set -eux; 	mkdir "$GEM_HOME"; 	chmod 1777 "$GEM_HOME" # buildkit
# Sat, 19 Dec 2026 04:10:35 GMT
CMD ["irb"]
# Sat, 19 Dec 2026 05:17:24 GMT
LABEL maintainer=Fluentd developers <fluentd@googlegroups.com>
# Sat, 19 Dec 2026 05:17:24 GMT
LABEL Description=Fluentd docker image Vendor=Fluent Organization Version=1.19.4
# Sat, 19 Dec 2026 05:17:24 GMT
RUN apt-get update  && apt-get install -y --no-install-recommends             ca-certificates tini  && buildDeps="       make gcc g++ libc-dev       wget bzip2 gnupg dirmngr     "  && apt-get install -y --no-install-recommends $buildDeps  && echo 'gem: --no-document' >> /etc/gemrc  && export MAKEFLAGS=-j$(nproc)  && gem install oj -v 3.17.3  && gem install json -v 2.19.9  && gem install rexml -v 3.4.4  && gem install async -v 2.24.0  && gem install async-http -v 0.89.0  && gem install fluentd -v 1.19.4  && unset MAKEFLAGS  && export GEM_DIR=$(ruby -e 'puts Gem.dir')  && echo GEM_DIR=$GEM_DIR  && rm -rf $GEM_DIR/cache/*.gem  && find $GEM_DIR -maxdepth 3 -type d -name test -or -name ext -or -name spec -or -name benchmark | xargs -r rm -rfv  && find $GEM_DIR -name "*.so" | xargs -r strip  && dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"  && wget -O /tmp/jemalloc-5.3.0.tar.bz2 https://github.com/jemalloc/jemalloc/releases/download/5.3.0/jemalloc-5.3.0.tar.bz2  && cd /tmp && tar -xjf jemalloc-5.3.0.tar.bz2 --no-same-owner && cd jemalloc-5.3.0/  && (echo "je_cv_madv_free=no" > config.cache) && ./configure -C && make  && mv lib/libjemalloc.so.2 /usr/lib  && apt-get purge -y --auto-remove                   -o APT::AutoRemove::RecommendsImportant=false                   $buildDeps                   '*-dev'  && rm -rf /var/lib/apt/lists/*  && rm -rf /tmp/* /var/tmp/* # buildkit
# Sat, 19 Dec 2026 05:17:24 GMT
RUN groupadd -r fluent && useradd -r -g fluent fluent     && mkdir -p /fluentd/log     && mkdir -p /fluentd/etc /fluentd/plugins     && chown -R fluent /fluentd && chgrp -R fluent /fluentd # buildkit
# Sat, 19 Dec 2026 05:17:25 GMT
COPY fluent.conf /fluentd/etc/ # buildkit
# Sat, 19 Dec 2026 05:17:25 GMT
COPY entrypoint.sh /bin/ # buildkit
# Sat, 19 Dec 2026 05:17:25 GMT
ENV FLUENTD_CONF=fluent.conf
# Sat, 19 Dec 2026 05:17:25 GMT
ENV LD_PRELOAD=/usr/lib/libjemalloc.so.2
# Sat, 19 Dec 2026 05:17:25 GMT
EXPOSE map[24224/tcp:{} 5140/tcp:{}]
# Sat, 19 Dec 2026 05:17:25 GMT
USER fluent
# Sat, 19 Dec 2026 05:17:25 GMT
ENTRYPOINT ["tini" "--" "/bin/entrypoint.sh"]
# Sat, 19 Dec 2026 05:17:25 GMT
CMD ["fluentd"]
```

-	Layers:
	-	`sha256:f125d8b13baf3a55a16153639c3289f9c3c054b56d62c9ffad887c39f55b6ce5`  
		Last Modified: Sat, 19 Dec 2026 01:16:26 GMT  
		Size: 30.0 MB (29994235 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20fe27accf04934750e006a3cd4faf936631a1f9b3958aacee6a648a0adf35b7`  
		Last Modified: Sat, 19 Dec 2026 04:03:02 GMT  
		Size: 1.3 MB (1251345 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2abd87554b452adda0c13228a4d03329067a19ca5999820b04b5cb398fef2079`  
		Last Modified: Sat, 19 Dec 2026 04:03:02 GMT  
		Size: 188.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba14998c2edade98a14703a983eb82a2abdcdd4f2ac941fdbfc2ac1c9b1602ad`  
		Last Modified: Sat, 19 Dec 2026 04:10:59 GMT  
		Size: 39.3 MB (39322273 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9d2f219cc7da7c97a23676ae0779609158284379af0ce4bfd1d206ffa2f3755`  
		Last Modified: Sat, 19 Dec 2026 04:10:58 GMT  
		Size: 143.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:95519e2e587d83e5714e224528277acb579cc1a81e0fffbf280c60788649f669`  
		Last Modified: Sat, 19 Dec 2026 05:18:14 GMT  
		Size: 6.6 MB (6568367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:63a2ec46f66931bbaa39947d7c9d3a7c38446d0d3059be0ed835caa0eaf68940`  
		Last Modified: Sat, 19 Dec 2026 05:18:13 GMT  
		Size: 1.2 KB (1181 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e0cff2f54868a76a82ab5f1d2aa52d842f9810c47028a16aedea492bd0de2b7`  
		Last Modified: Sat, 19 Dec 2026 05:18:13 GMT  
		Size: 404.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9a4de27e72d9a070978f01b1e28a958b1e90081f86a06bbda875bc54333f047f`  
		Last Modified: Sat, 19 Dec 2026 05:18:13 GMT  
		Size: 477.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `fluentd:v1.19-debian-1` - unknown; unknown

```console
$ docker pull fluentd@sha256:2f70e680e94f976354842c5fef59ba683120f7303696a26e36691de0ef3637f0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2323198 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ea707045c71e84b1fda2665a5b36a688359168f9949583c8435daf080593b1aa`

```dockerfile
```

-	Layers:
	-	`sha256:107dbe673695a85feeb5f5471b8f4b227d0d7d2259cfe718f9faa4e2b742e46c`  
		Last Modified: Sat, 19 Dec 2026 05:18:13 GMT  
		Size: 2.3 MB (2301869 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:21b78bf3b3223fea5f12fd1d9975ca3775f6b05b717c57ce029f02a6b9e5ab1c`  
		Last Modified: Sat, 19 Dec 2026 05:18:13 GMT  
		Size: 21.3 KB (21329 bytes)  
		MIME: application/vnd.in-toto+json

## `fluentd:v1.19.4-1.0`

```console
$ docker pull fluentd@sha256:62c7d143556fb6ba07eb04b2daf7a942ac926c0c1dc4a63d78ab1720b0678ad4
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 14
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v5
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown
	-	linux; s390x
	-	unknown; unknown

### `fluentd:v1.19.4-1.0` - linux; amd64

```console
$ docker pull fluentd@sha256:eb6716a85934f76abb6f16fccc5b30d3fdc1676a480b4c6c2dcad99aba7bfd16
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **79.6 MB (79607972 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d9964677414225bd6cf8dcbe113318e67ace4dc892952840025a87fe7ab24993`
-	Entrypoint: `["tini","--","\/bin\/entrypoint.sh"]`
-	Default Command: `["fluentd"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:01:45 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:01:45 GMT
RUN set -eux; 	mkdir -p /usr/local/etc; 	echo 'gem: --no-document' >> /usr/local/etc/gemrc # buildkit
# Sat, 19 Dec 2026 03:07:45 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 03:07:45 GMT
ENV RUBY_VERSION=3.4.13
# Sat, 19 Dec 2026 03:07:45 GMT
ENV RUBY_DOWNLOAD_URL=https://cache.ruby-lang.org/pub/ruby/3.4/ruby-3.4.13.tar.xz
# Sat, 19 Dec 2026 03:07:45 GMT
ENV RUBY_DOWNLOAD_SHA256=6474dff9c02ea685fc44877a4807a27366bf109b176dad182108bb8c96d09589
# Sat, 19 Dec 2026 03:07:45 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		dpkg-dev 		libgdbm-dev 		ruby 		autoconf 		bzip2 		g++ 		gcc 		libbz2-dev 		libffi-dev 		libgdbm-compat-dev 		libglib2.0-dev 		libgmp-dev 		libncurses-dev 		libssl-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		wget 		xz-utils 		zlib1g-dev 	; 		rustArch=; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		'amd64') rustArch='x86_64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/x86_64-unknown-linux-gnu/rustup-init'; rustupSha256='20a06e644b0d9bd2fbdbfd52d42540bdde820ea7df86e92e533c073da0cdd43c' ;; 		'arm64') rustArch='aarch64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/aarch64-unknown-linux-gnu/rustup-init'; rustupSha256='e3853c5a252fca15252d07cb23a1bdd9377a8c6f3efa01531109281ae47f841c' ;; 	esac; 		if [ -n "$rustArch" ]; then 		mkdir -p /tmp/rust; 				wget -O /tmp/rust/rustup-init "$rustupUrl"; 		echo "$rustupSha256 */tmp/rust/rustup-init" | sha256sum --check --strict; 		chmod +x /tmp/rust/rustup-init; 				export RUSTUP_HOME='/tmp/rust/rustup' CARGO_HOME='/tmp/rust/cargo'; 		export PATH="$CARGO_HOME/bin:$PATH"; 		/tmp/rust/rustup-init -y --no-modify-path --profile minimal --default-toolchain '1.91.1' --default-host "$rustArch"; 				rustc --version; 		cargo --version; 	fi; 		wget -O ruby.tar.xz "$RUBY_DOWNLOAD_URL"; 	echo "$RUBY_DOWNLOAD_SHA256 *ruby.tar.xz" | sha256sum --check --strict; 		mkdir -p /usr/src/ruby; 	tar -xJf ruby.tar.xz -C /usr/src/ruby --strip-components=1; 	rm ruby.tar.xz; 		cd /usr/src/ruby; 		autoconf; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	export LDFLAGS='-Wl,-z,relro -Wl,-z,now'; 	./configure 		--build="$gnuArch" 		--disable-install-doc 		--enable-shared 		${rustArch:+--enable-yjit} 	; 	make -j "$(nproc)"; 	make install; 		rm -rf /tmp/rust; 	apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		cd /; 	rm -r /usr/src/ruby; 	if dpkg -l | grep -i ruby; then exit 1; fi; 	[ "$(command -v ruby)" = '/usr/local/bin/ruby' ]; 	ruby --version; 	gem --version; 	bundle --version # buildkit
# Sat, 19 Dec 2026 03:07:45 GMT
ENV GEM_HOME=/usr/local/bundle
# Sat, 19 Dec 2026 03:07:45 GMT
ENV BUNDLE_SILENCE_ROOT_WARNING=1 BUNDLE_APP_CONFIG=/usr/local/bundle
# Sat, 19 Dec 2026 03:07:45 GMT
ENV PATH=/usr/local/bundle/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:07:45 GMT
RUN set -eux; 	mkdir "$GEM_HOME"; 	chmod 1777 "$GEM_HOME" # buildkit
# Sat, 19 Dec 2026 03:07:45 GMT
CMD ["irb"]
# Sat, 19 Dec 2026 03:48:33 GMT
LABEL maintainer=Fluentd developers <fluentd@googlegroups.com>
# Sat, 19 Dec 2026 03:48:33 GMT
LABEL Description=Fluentd docker image Vendor=Fluent Organization Version=1.19.4
# Sat, 19 Dec 2026 03:48:33 GMT
RUN apt-get update  && apt-get install -y --no-install-recommends             ca-certificates tini  && buildDeps="       make gcc g++ libc-dev       wget bzip2 gnupg dirmngr     "  && apt-get install -y --no-install-recommends $buildDeps  && echo 'gem: --no-document' >> /etc/gemrc  && export MAKEFLAGS=-j$(nproc)  && gem install oj -v 3.17.3  && gem install json -v 2.19.9  && gem install rexml -v 3.4.4  && gem install async -v 2.24.0  && gem install async-http -v 0.89.0  && gem install fluentd -v 1.19.4  && unset MAKEFLAGS  && export GEM_DIR=$(ruby -e 'puts Gem.dir')  && echo GEM_DIR=$GEM_DIR  && rm -rf $GEM_DIR/cache/*.gem  && find $GEM_DIR -maxdepth 3 -type d -name test -or -name ext -or -name spec -or -name benchmark | xargs -r rm -rfv  && find $GEM_DIR -name "*.so" | xargs -r strip  && dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"  && wget -O /tmp/jemalloc-5.3.0.tar.bz2 https://github.com/jemalloc/jemalloc/releases/download/5.3.0/jemalloc-5.3.0.tar.bz2  && cd /tmp && tar -xjf jemalloc-5.3.0.tar.bz2 --no-same-owner && cd jemalloc-5.3.0/  && (echo "je_cv_madv_free=no" > config.cache) && ./configure -C && make  && mv lib/libjemalloc.so.2 /usr/lib  && apt-get purge -y --auto-remove                   -o APT::AutoRemove::RecommendsImportant=false                   $buildDeps                   '*-dev'  && rm -rf /var/lib/apt/lists/*  && rm -rf /tmp/* /var/tmp/* # buildkit
# Sat, 19 Dec 2026 03:48:34 GMT
RUN groupadd -r fluent && useradd -r -g fluent fluent     && mkdir -p /fluentd/log     && mkdir -p /fluentd/etc /fluentd/plugins     && chown -R fluent /fluentd && chgrp -R fluent /fluentd # buildkit
# Sat, 19 Dec 2026 03:48:34 GMT
COPY fluent.conf /fluentd/etc/ # buildkit
# Sat, 19 Dec 2026 03:48:34 GMT
COPY entrypoint.sh /bin/ # buildkit
# Sat, 19 Dec 2026 03:48:34 GMT
ENV FLUENTD_CONF=fluent.conf
# Sat, 19 Dec 2026 03:48:34 GMT
ENV LD_PRELOAD=/usr/lib/libjemalloc.so.2
# Sat, 19 Dec 2026 03:48:34 GMT
EXPOSE map[24224/tcp:{} 5140/tcp:{}]
# Sat, 19 Dec 2026 03:48:34 GMT
USER fluent
# Sat, 19 Dec 2026 03:48:34 GMT
ENTRYPOINT ["tini" "--" "/bin/entrypoint.sh"]
# Sat, 19 Dec 2026 03:48:34 GMT
CMD ["fluentd"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5d1736fe17724b96bbffad4e2b42a74437218dd829dd59f39e8249311e0b754c`  
		Last Modified: Sat, 19 Dec 2026 03:05:13 GMT  
		Size: 1.2 MB (1237122 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fbd736b03abc21ee3974a3794264e91a6cfd56b19f9912d185704cdaaf58c496`  
		Last Modified: Sat, 19 Dec 2026 03:05:13 GMT  
		Size: 189.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b4b99416c2d0f93523a92b4cabd63c01a1ba8a6c73568d3aa2caaf747cde677`  
		Last Modified: Sat, 19 Dec 2026 03:08:00 GMT  
		Size: 42.2 MB (42233650 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e72793ab26bb2a9df9c0020c26cf4417840c69736180daf81d00710490c0d5c`  
		Last Modified: Sat, 19 Dec 2026 03:07:58 GMT  
		Size: 143.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ab9c3ad09bc3cac8c1f57d5e3a735cfdc84f92e10e2d07f981c1d525d59efb5`  
		Last Modified: Sat, 19 Dec 2026 03:49:22 GMT  
		Size: 6.2 MB (6204996 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e4d21c1d78d370550029d2bfefb81aa95e6b09c283ca1a27b0fcf72a14a65d0`  
		Last Modified: Sat, 19 Dec 2026 03:49:22 GMT  
		Size: 1.2 KB (1179 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:21d906e30905133b67a6c85345396b13d661aa325ecca9222605d432790d65fc`  
		Last Modified: Sat, 19 Dec 2026 03:49:22 GMT  
		Size: 401.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d82e2b0d126c3a5a140671694dbc80193909e5b91ce40db888c025bd818af15`  
		Last Modified: Sat, 19 Dec 2026 03:49:22 GMT  
		Size: 477.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `fluentd:v1.19.4-1.0` - unknown; unknown

```console
$ docker pull fluentd@sha256:2e59e9d216a40422c9d45aaafdd53ba5f7d0dc0f6ba4ea0a1563ac149bb67729
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2321753 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:aa6e1bd346d92544aee404473541c684b7fd80e51a3e60e752685b5535a04e51`

```dockerfile
```

-	Layers:
	-	`sha256:25353baccecdfee314e5e2296edd3e74eaaec92b10b68492899d23b8302c2622`  
		Last Modified: Sat, 19 Dec 2026 03:49:22 GMT  
		Size: 2.3 MB (2300424 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:aeb26c41a05fc2a4d4b5dd85a7b0d566ce1525a215bad7d012b1ab0c51efe3d5`  
		Last Modified: Sat, 19 Dec 2026 03:49:22 GMT  
		Size: 21.3 KB (21329 bytes)  
		MIME: application/vnd.in-toto+json

### `fluentd:v1.19.4-1.0` - linux; arm variant v5

```console
$ docker pull fluentd@sha256:c443dc18d9bfbff2a500b99156d8543b4fe1b6bb9a88d7656ef3487a3ded1151
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **73.4 MB (73422493 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a416bd3dcf963a1068c3ce95d5db0d9642f60014b51e11f8f36bf89f5213448d`
-	Entrypoint: `["tini","--","\/bin\/entrypoint.sh"]`
-	Default Command: `["fluentd"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armel' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:00:48 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:00:48 GMT
RUN set -eux; 	mkdir -p /usr/local/etc; 	echo 'gem: --no-document' >> /usr/local/etc/gemrc # buildkit
# Sat, 19 Dec 2026 03:03:59 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 03:03:59 GMT
ENV RUBY_VERSION=3.4.13
# Sat, 19 Dec 2026 03:03:59 GMT
ENV RUBY_DOWNLOAD_URL=https://cache.ruby-lang.org/pub/ruby/3.4/ruby-3.4.13.tar.xz
# Sat, 19 Dec 2026 03:03:59 GMT
ENV RUBY_DOWNLOAD_SHA256=6474dff9c02ea685fc44877a4807a27366bf109b176dad182108bb8c96d09589
# Sat, 19 Dec 2026 03:03:59 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		dpkg-dev 		libgdbm-dev 		ruby 		autoconf 		bzip2 		g++ 		gcc 		libbz2-dev 		libffi-dev 		libgdbm-compat-dev 		libglib2.0-dev 		libgmp-dev 		libncurses-dev 		libssl-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		wget 		xz-utils 		zlib1g-dev 	; 		rustArch=; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		'amd64') rustArch='x86_64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/x86_64-unknown-linux-gnu/rustup-init'; rustupSha256='20a06e644b0d9bd2fbdbfd52d42540bdde820ea7df86e92e533c073da0cdd43c' ;; 		'arm64') rustArch='aarch64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/aarch64-unknown-linux-gnu/rustup-init'; rustupSha256='e3853c5a252fca15252d07cb23a1bdd9377a8c6f3efa01531109281ae47f841c' ;; 	esac; 		if [ -n "$rustArch" ]; then 		mkdir -p /tmp/rust; 				wget -O /tmp/rust/rustup-init "$rustupUrl"; 		echo "$rustupSha256 */tmp/rust/rustup-init" | sha256sum --check --strict; 		chmod +x /tmp/rust/rustup-init; 				export RUSTUP_HOME='/tmp/rust/rustup' CARGO_HOME='/tmp/rust/cargo'; 		export PATH="$CARGO_HOME/bin:$PATH"; 		/tmp/rust/rustup-init -y --no-modify-path --profile minimal --default-toolchain '1.91.1' --default-host "$rustArch"; 				rustc --version; 		cargo --version; 	fi; 		wget -O ruby.tar.xz "$RUBY_DOWNLOAD_URL"; 	echo "$RUBY_DOWNLOAD_SHA256 *ruby.tar.xz" | sha256sum --check --strict; 		mkdir -p /usr/src/ruby; 	tar -xJf ruby.tar.xz -C /usr/src/ruby --strip-components=1; 	rm ruby.tar.xz; 		cd /usr/src/ruby; 		autoconf; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	export LDFLAGS='-Wl,-z,relro -Wl,-z,now'; 	./configure 		--build="$gnuArch" 		--disable-install-doc 		--enable-shared 		${rustArch:+--enable-yjit} 	; 	make -j "$(nproc)"; 	make install; 		rm -rf /tmp/rust; 	apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		cd /; 	rm -r /usr/src/ruby; 	if dpkg -l | grep -i ruby; then exit 1; fi; 	[ "$(command -v ruby)" = '/usr/local/bin/ruby' ]; 	ruby --version; 	gem --version; 	bundle --version # buildkit
# Sat, 19 Dec 2026 03:03:59 GMT
ENV GEM_HOME=/usr/local/bundle
# Sat, 19 Dec 2026 03:03:59 GMT
ENV BUNDLE_SILENCE_ROOT_WARNING=1 BUNDLE_APP_CONFIG=/usr/local/bundle
# Sat, 19 Dec 2026 03:03:59 GMT
ENV PATH=/usr/local/bundle/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:03:59 GMT
RUN set -eux; 	mkdir "$GEM_HOME"; 	chmod 1777 "$GEM_HOME" # buildkit
# Sat, 19 Dec 2026 03:03:59 GMT
CMD ["irb"]
# Sat, 19 Dec 2026 04:25:30 GMT
LABEL maintainer=Fluentd developers <fluentd@googlegroups.com>
# Sat, 19 Dec 2026 04:25:30 GMT
LABEL Description=Fluentd docker image Vendor=Fluent Organization Version=1.19.4
# Sat, 19 Dec 2026 04:25:30 GMT
RUN apt-get update  && apt-get install -y --no-install-recommends             ca-certificates tini  && buildDeps="       make gcc g++ libc-dev       wget bzip2 gnupg dirmngr     "  && apt-get install -y --no-install-recommends $buildDeps  && echo 'gem: --no-document' >> /etc/gemrc  && export MAKEFLAGS=-j$(nproc)  && gem install oj -v 3.17.3  && gem install json -v 2.19.9  && gem install rexml -v 3.4.4  && gem install async -v 2.24.0  && gem install async-http -v 0.89.0  && gem install fluentd -v 1.19.4  && unset MAKEFLAGS  && export GEM_DIR=$(ruby -e 'puts Gem.dir')  && echo GEM_DIR=$GEM_DIR  && rm -rf $GEM_DIR/cache/*.gem  && find $GEM_DIR -maxdepth 3 -type d -name test -or -name ext -or -name spec -or -name benchmark | xargs -r rm -rfv  && find $GEM_DIR -name "*.so" | xargs -r strip  && dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"  && wget -O /tmp/jemalloc-5.3.0.tar.bz2 https://github.com/jemalloc/jemalloc/releases/download/5.3.0/jemalloc-5.3.0.tar.bz2  && cd /tmp && tar -xjf jemalloc-5.3.0.tar.bz2 --no-same-owner && cd jemalloc-5.3.0/  && (echo "je_cv_madv_free=no" > config.cache) && ./configure -C && make  && mv lib/libjemalloc.so.2 /usr/lib  && apt-get purge -y --auto-remove                   -o APT::AutoRemove::RecommendsImportant=false                   $buildDeps                   '*-dev'  && rm -rf /var/lib/apt/lists/*  && rm -rf /tmp/* /var/tmp/* # buildkit
# Sat, 19 Dec 2026 04:25:31 GMT
RUN groupadd -r fluent && useradd -r -g fluent fluent     && mkdir -p /fluentd/log     && mkdir -p /fluentd/etc /fluentd/plugins     && chown -R fluent /fluentd && chgrp -R fluent /fluentd # buildkit
# Sat, 19 Dec 2026 04:25:31 GMT
COPY fluent.conf /fluentd/etc/ # buildkit
# Sat, 19 Dec 2026 04:25:31 GMT
COPY entrypoint.sh /bin/ # buildkit
# Sat, 19 Dec 2026 04:25:31 GMT
ENV FLUENTD_CONF=fluent.conf
# Sat, 19 Dec 2026 04:25:31 GMT
ENV LD_PRELOAD=/usr/lib/libjemalloc.so.2
# Sat, 19 Dec 2026 04:25:31 GMT
EXPOSE map[24224/tcp:{} 5140/tcp:{}]
# Sat, 19 Dec 2026 04:25:31 GMT
USER fluent
# Sat, 19 Dec 2026 04:25:31 GMT
ENTRYPOINT ["tini" "--" "/bin/entrypoint.sh"]
# Sat, 19 Dec 2026 04:25:31 GMT
CMD ["fluentd"]
```

-	Layers:
	-	`sha256:3d0dabce55fb6fcd7ffd88ac78361d9c054eb1f9df99ca2b138f247463822874`  
		Last Modified: Sat, 19 Dec 2026 01:14:59 GMT  
		Size: 28.1 MB (28096397 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7fd69832e917a4028c8b789bd4817fda7d1b9db958cea4f6816623908cb0964a`  
		Last Modified: Sat, 19 Dec 2026 03:04:14 GMT  
		Size: 1.2 MB (1221416 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c0a1e3339b299ad58261797ee72fc4bfdc37475651a004edd60885a06fe28086`  
		Last Modified: Sat, 19 Dec 2026 03:04:14 GMT  
		Size: 189.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8154ed1c77fe8fc9a5ce52d7d533b0644cb7d0264fdafd52251969c8374ea3a1`  
		Last Modified: Sat, 19 Dec 2026 03:04:15 GMT  
		Size: 38.0 MB (38010928 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:720f5c116841dbedb35ed12b1c18f7dd478a16588538bd6dada504b607dfd722`  
		Last Modified: Sat, 19 Dec 2026 03:04:14 GMT  
		Size: 141.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2eb7e2750429650c9cefb9d57158c37d91c7d1534e96058d72d1bbfd48289496`  
		Last Modified: Sat, 19 Dec 2026 04:26:31 GMT  
		Size: 6.1 MB (6091360 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c4cef9fe8958e966f47a3d8b3b4fa4e40b511648cd08d6beee2fb1e91d5493d8`  
		Last Modified: Sat, 19 Dec 2026 04:26:31 GMT  
		Size: 1.2 KB (1181 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:271c4b8fdb266db2d28e71b031c9f04c2c7bd187b5d7564b06650412da2fbda4`  
		Last Modified: Sat, 19 Dec 2026 04:26:31 GMT  
		Size: 403.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d5ff1c5f75630d1bdfdc68545099601eb0e87b9a64ad2f6f3cb400cabcabd33f`  
		Last Modified: Sat, 19 Dec 2026 04:26:31 GMT  
		Size: 478.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `fluentd:v1.19.4-1.0` - unknown; unknown

```console
$ docker pull fluentd@sha256:f31024192d9165b17c751eca8350e61b9951ebbd0e41aae42f05d774d4b446be
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2326286 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b9c1411b35152f8df17ae85115b043009cabd8cc625fa319819d6f333e03c514`

```dockerfile
```

-	Layers:
	-	`sha256:30fd04e9d6fccbc582da5e06cd24a9f4eb519c0fb49059b2672b990e41f7af59`  
		Last Modified: Sat, 19 Dec 2026 04:26:31 GMT  
		Size: 2.3 MB (2304856 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:88a39ce59fd97414e36aadcb114cd02ebd5a7c72650b4abbc2a43b75e5f4dca1`  
		Last Modified: Sat, 19 Dec 2026 04:26:31 GMT  
		Size: 21.4 KB (21430 bytes)  
		MIME: application/vnd.in-toto+json

### `fluentd:v1.19.4-1.0` - linux; arm variant v7

```console
$ docker pull fluentd@sha256:43f33f480d4b2c5c171fa2e74aca05643a175de13b2d89c60c0c4f981f55a5a3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **71.3 MB (71281870 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ec35a9c25cc5a8135fd54f35724cd095173e2d65bb24a664086e3777d3dccbb2`
-	Entrypoint: `["tini","--","\/bin\/entrypoint.sh"]`
-	Default Command: `["fluentd"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:45:06 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:45:06 GMT
RUN set -eux; 	mkdir -p /usr/local/etc; 	echo 'gem: --no-document' >> /usr/local/etc/gemrc # buildkit
# Sat, 19 Dec 2026 03:54:49 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 03:54:49 GMT
ENV RUBY_VERSION=3.4.13
# Sat, 19 Dec 2026 03:54:49 GMT
ENV RUBY_DOWNLOAD_URL=https://cache.ruby-lang.org/pub/ruby/3.4/ruby-3.4.13.tar.xz
# Sat, 19 Dec 2026 03:54:49 GMT
ENV RUBY_DOWNLOAD_SHA256=6474dff9c02ea685fc44877a4807a27366bf109b176dad182108bb8c96d09589
# Sat, 19 Dec 2026 03:54:49 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		dpkg-dev 		libgdbm-dev 		ruby 		autoconf 		bzip2 		g++ 		gcc 		libbz2-dev 		libffi-dev 		libgdbm-compat-dev 		libglib2.0-dev 		libgmp-dev 		libncurses-dev 		libssl-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		wget 		xz-utils 		zlib1g-dev 	; 		rustArch=; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		'amd64') rustArch='x86_64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/x86_64-unknown-linux-gnu/rustup-init'; rustupSha256='20a06e644b0d9bd2fbdbfd52d42540bdde820ea7df86e92e533c073da0cdd43c' ;; 		'arm64') rustArch='aarch64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/aarch64-unknown-linux-gnu/rustup-init'; rustupSha256='e3853c5a252fca15252d07cb23a1bdd9377a8c6f3efa01531109281ae47f841c' ;; 	esac; 		if [ -n "$rustArch" ]; then 		mkdir -p /tmp/rust; 				wget -O /tmp/rust/rustup-init "$rustupUrl"; 		echo "$rustupSha256 */tmp/rust/rustup-init" | sha256sum --check --strict; 		chmod +x /tmp/rust/rustup-init; 				export RUSTUP_HOME='/tmp/rust/rustup' CARGO_HOME='/tmp/rust/cargo'; 		export PATH="$CARGO_HOME/bin:$PATH"; 		/tmp/rust/rustup-init -y --no-modify-path --profile minimal --default-toolchain '1.91.1' --default-host "$rustArch"; 				rustc --version; 		cargo --version; 	fi; 		wget -O ruby.tar.xz "$RUBY_DOWNLOAD_URL"; 	echo "$RUBY_DOWNLOAD_SHA256 *ruby.tar.xz" | sha256sum --check --strict; 		mkdir -p /usr/src/ruby; 	tar -xJf ruby.tar.xz -C /usr/src/ruby --strip-components=1; 	rm ruby.tar.xz; 		cd /usr/src/ruby; 		autoconf; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	export LDFLAGS='-Wl,-z,relro -Wl,-z,now'; 	./configure 		--build="$gnuArch" 		--disable-install-doc 		--enable-shared 		${rustArch:+--enable-yjit} 	; 	make -j "$(nproc)"; 	make install; 		rm -rf /tmp/rust; 	apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		cd /; 	rm -r /usr/src/ruby; 	if dpkg -l | grep -i ruby; then exit 1; fi; 	[ "$(command -v ruby)" = '/usr/local/bin/ruby' ]; 	ruby --version; 	gem --version; 	bundle --version # buildkit
# Sat, 19 Dec 2026 03:54:49 GMT
ENV GEM_HOME=/usr/local/bundle
# Sat, 19 Dec 2026 03:54:49 GMT
ENV BUNDLE_SILENCE_ROOT_WARNING=1 BUNDLE_APP_CONFIG=/usr/local/bundle
# Sat, 19 Dec 2026 03:54:49 GMT
ENV PATH=/usr/local/bundle/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:54:49 GMT
RUN set -eux; 	mkdir "$GEM_HOME"; 	chmod 1777 "$GEM_HOME" # buildkit
# Sat, 19 Dec 2026 03:54:49 GMT
CMD ["irb"]
# Sat, 19 Dec 2026 04:51:25 GMT
LABEL maintainer=Fluentd developers <fluentd@googlegroups.com>
# Sat, 19 Dec 2026 04:51:25 GMT
LABEL Description=Fluentd docker image Vendor=Fluent Organization Version=1.19.4
# Sat, 19 Dec 2026 04:51:25 GMT
RUN apt-get update  && apt-get install -y --no-install-recommends             ca-certificates tini  && buildDeps="       make gcc g++ libc-dev       wget bzip2 gnupg dirmngr     "  && apt-get install -y --no-install-recommends $buildDeps  && echo 'gem: --no-document' >> /etc/gemrc  && export MAKEFLAGS=-j$(nproc)  && gem install oj -v 3.17.3  && gem install json -v 2.19.9  && gem install rexml -v 3.4.4  && gem install async -v 2.24.0  && gem install async-http -v 0.89.0  && gem install fluentd -v 1.19.4  && unset MAKEFLAGS  && export GEM_DIR=$(ruby -e 'puts Gem.dir')  && echo GEM_DIR=$GEM_DIR  && rm -rf $GEM_DIR/cache/*.gem  && find $GEM_DIR -maxdepth 3 -type d -name test -or -name ext -or -name spec -or -name benchmark | xargs -r rm -rfv  && find $GEM_DIR -name "*.so" | xargs -r strip  && dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"  && wget -O /tmp/jemalloc-5.3.0.tar.bz2 https://github.com/jemalloc/jemalloc/releases/download/5.3.0/jemalloc-5.3.0.tar.bz2  && cd /tmp && tar -xjf jemalloc-5.3.0.tar.bz2 --no-same-owner && cd jemalloc-5.3.0/  && (echo "je_cv_madv_free=no" > config.cache) && ./configure -C && make  && mv lib/libjemalloc.so.2 /usr/lib  && apt-get purge -y --auto-remove                   -o APT::AutoRemove::RecommendsImportant=false                   $buildDeps                   '*-dev'  && rm -rf /var/lib/apt/lists/*  && rm -rf /tmp/* /var/tmp/* # buildkit
# Sat, 19 Dec 2026 04:51:26 GMT
RUN groupadd -r fluent && useradd -r -g fluent fluent     && mkdir -p /fluentd/log     && mkdir -p /fluentd/etc /fluentd/plugins     && chown -R fluent /fluentd && chgrp -R fluent /fluentd # buildkit
# Sat, 19 Dec 2026 04:51:26 GMT
COPY fluent.conf /fluentd/etc/ # buildkit
# Sat, 19 Dec 2026 04:51:26 GMT
COPY entrypoint.sh /bin/ # buildkit
# Sat, 19 Dec 2026 04:51:26 GMT
ENV FLUENTD_CONF=fluent.conf
# Sat, 19 Dec 2026 04:51:26 GMT
ENV LD_PRELOAD=/usr/lib/libjemalloc.so.2
# Sat, 19 Dec 2026 04:51:26 GMT
EXPOSE map[24224/tcp:{} 5140/tcp:{}]
# Sat, 19 Dec 2026 04:51:26 GMT
USER fluent
# Sat, 19 Dec 2026 04:51:26 GMT
ENTRYPOINT ["tini" "--" "/bin/entrypoint.sh"]
# Sat, 19 Dec 2026 04:51:26 GMT
CMD ["fluentd"]
```

-	Layers:
	-	`sha256:67ddc0e63a62f9370b2107407107cd4b1bc90be9db4d27a74cd0283f1beac1d2`  
		Last Modified: Sat, 19 Dec 2026 01:15:40 GMT  
		Size: 26.3 MB (26348740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca88abbcf80d2959f6665ff06d0b248bf08e6971c09ebf84a82a5152e819d919`  
		Last Modified: Sat, 19 Dec 2026 03:48:46 GMT  
		Size: 1.2 MB (1195798 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:75df8a8cd75d7ea87370a29218864955f0cf7693c5f0e68757f457ae02ae3b2b`  
		Last Modified: Sat, 19 Dec 2026 03:48:46 GMT  
		Size: 190.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca51994b66f1e224b359040291bae3635336460cedeee28d496f90d141b96acc`  
		Last Modified: Sat, 19 Dec 2026 03:55:05 GMT  
		Size: 37.9 MB (37877467 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48b65faa48e9ed1597fff3dc9bd8a242c8b6827d1a50ee5f7956e75024ad8355`  
		Last Modified: Sat, 19 Dec 2026 03:55:04 GMT  
		Size: 141.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:13216fc6029546fbec90d9f126bfa0a799cae2af571031972dbc353c6b2da31b`  
		Last Modified: Sat, 19 Dec 2026 04:52:15 GMT  
		Size: 5.9 MB (5857471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e52ca65946428413f4b6ab0b1c1575ccc63ddb7a7e7d67e0f8dd2674dcc4b6ce`  
		Last Modified: Sat, 19 Dec 2026 04:52:15 GMT  
		Size: 1.2 KB (1180 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8466c215408590833df8e89504c4b83b2150b1231b6d8436ffd5b63953645260`  
		Last Modified: Sat, 19 Dec 2026 04:52:15 GMT  
		Size: 406.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bbbaf7083377360ae5186e8a74190711cfe2b245180352c58ef2193f05ec8f21`  
		Last Modified: Sat, 19 Dec 2026 04:52:15 GMT  
		Size: 477.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `fluentd:v1.19.4-1.0` - unknown; unknown

```console
$ docker pull fluentd@sha256:57d4ee97fa478a017098d65fde510269c03136ab1a4aec60a79e4c230623f044
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2323266 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:235be7ffa05779780ca882df24ea3efc79490e2b35bca4d51b057da6e086b8c1`

```dockerfile
```

-	Layers:
	-	`sha256:d39610330260517d28e68978bfaa3cb601029c3fc377a57497b785d3156316cd`  
		Last Modified: Sat, 19 Dec 2026 04:52:14 GMT  
		Size: 2.3 MB (2301836 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ca2fac77351552c104a2ad7acc9affeb816bb49f37e016628759407293465110`  
		Last Modified: Sat, 19 Dec 2026 04:52:14 GMT  
		Size: 21.4 KB (21430 bytes)  
		MIME: application/vnd.in-toto+json

### `fluentd:v1.19.4-1.0` - linux; arm64 variant v8

```console
$ docker pull fluentd@sha256:aa0a60e65f7c6ca3c3218805daa0bf77b2fbacf79bb398f1d16460260dee5403
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **79.9 MB (79879594 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ca5f85efe8f9e8833849a814a82af53e120ecc22117d65ae5641130d2e6eaa12`
-	Entrypoint: `["tini","--","\/bin\/entrypoint.sh"]`
-	Default Command: `["fluentd"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:13:56 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:13:57 GMT
RUN set -eux; 	mkdir -p /usr/local/etc; 	echo 'gem: --no-document' >> /usr/local/etc/gemrc # buildkit
# Sat, 19 Dec 2026 03:16:32 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 03:16:32 GMT
ENV RUBY_VERSION=3.4.13
# Sat, 19 Dec 2026 03:16:32 GMT
ENV RUBY_DOWNLOAD_URL=https://cache.ruby-lang.org/pub/ruby/3.4/ruby-3.4.13.tar.xz
# Sat, 19 Dec 2026 03:16:32 GMT
ENV RUBY_DOWNLOAD_SHA256=6474dff9c02ea685fc44877a4807a27366bf109b176dad182108bb8c96d09589
# Sat, 19 Dec 2026 03:16:32 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		dpkg-dev 		libgdbm-dev 		ruby 		autoconf 		bzip2 		g++ 		gcc 		libbz2-dev 		libffi-dev 		libgdbm-compat-dev 		libglib2.0-dev 		libgmp-dev 		libncurses-dev 		libssl-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		wget 		xz-utils 		zlib1g-dev 	; 		rustArch=; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		'amd64') rustArch='x86_64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/x86_64-unknown-linux-gnu/rustup-init'; rustupSha256='20a06e644b0d9bd2fbdbfd52d42540bdde820ea7df86e92e533c073da0cdd43c' ;; 		'arm64') rustArch='aarch64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/aarch64-unknown-linux-gnu/rustup-init'; rustupSha256='e3853c5a252fca15252d07cb23a1bdd9377a8c6f3efa01531109281ae47f841c' ;; 	esac; 		if [ -n "$rustArch" ]; then 		mkdir -p /tmp/rust; 				wget -O /tmp/rust/rustup-init "$rustupUrl"; 		echo "$rustupSha256 */tmp/rust/rustup-init" | sha256sum --check --strict; 		chmod +x /tmp/rust/rustup-init; 				export RUSTUP_HOME='/tmp/rust/rustup' CARGO_HOME='/tmp/rust/cargo'; 		export PATH="$CARGO_HOME/bin:$PATH"; 		/tmp/rust/rustup-init -y --no-modify-path --profile minimal --default-toolchain '1.91.1' --default-host "$rustArch"; 				rustc --version; 		cargo --version; 	fi; 		wget -O ruby.tar.xz "$RUBY_DOWNLOAD_URL"; 	echo "$RUBY_DOWNLOAD_SHA256 *ruby.tar.xz" | sha256sum --check --strict; 		mkdir -p /usr/src/ruby; 	tar -xJf ruby.tar.xz -C /usr/src/ruby --strip-components=1; 	rm ruby.tar.xz; 		cd /usr/src/ruby; 		autoconf; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	export LDFLAGS='-Wl,-z,relro -Wl,-z,now'; 	./configure 		--build="$gnuArch" 		--disable-install-doc 		--enable-shared 		${rustArch:+--enable-yjit} 	; 	make -j "$(nproc)"; 	make install; 		rm -rf /tmp/rust; 	apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		cd /; 	rm -r /usr/src/ruby; 	if dpkg -l | grep -i ruby; then exit 1; fi; 	[ "$(command -v ruby)" = '/usr/local/bin/ruby' ]; 	ruby --version; 	gem --version; 	bundle --version # buildkit
# Sat, 19 Dec 2026 03:16:32 GMT
ENV GEM_HOME=/usr/local/bundle
# Sat, 19 Dec 2026 03:16:32 GMT
ENV BUNDLE_SILENCE_ROOT_WARNING=1 BUNDLE_APP_CONFIG=/usr/local/bundle
# Sat, 19 Dec 2026 03:16:32 GMT
ENV PATH=/usr/local/bundle/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:16:32 GMT
RUN set -eux; 	mkdir "$GEM_HOME"; 	chmod 1777 "$GEM_HOME" # buildkit
# Sat, 19 Dec 2026 03:16:32 GMT
CMD ["irb"]
# Sat, 19 Dec 2026 04:24:40 GMT
LABEL maintainer=Fluentd developers <fluentd@googlegroups.com>
# Sat, 19 Dec 2026 04:24:40 GMT
LABEL Description=Fluentd docker image Vendor=Fluent Organization Version=1.19.4
# Sat, 19 Dec 2026 04:24:40 GMT
RUN apt-get update  && apt-get install -y --no-install-recommends             ca-certificates tini  && buildDeps="       make gcc g++ libc-dev       wget bzip2 gnupg dirmngr     "  && apt-get install -y --no-install-recommends $buildDeps  && echo 'gem: --no-document' >> /etc/gemrc  && export MAKEFLAGS=-j$(nproc)  && gem install oj -v 3.17.3  && gem install json -v 2.19.9  && gem install rexml -v 3.4.4  && gem install async -v 2.24.0  && gem install async-http -v 0.89.0  && gem install fluentd -v 1.19.4  && unset MAKEFLAGS  && export GEM_DIR=$(ruby -e 'puts Gem.dir')  && echo GEM_DIR=$GEM_DIR  && rm -rf $GEM_DIR/cache/*.gem  && find $GEM_DIR -maxdepth 3 -type d -name test -or -name ext -or -name spec -or -name benchmark | xargs -r rm -rfv  && find $GEM_DIR -name "*.so" | xargs -r strip  && dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"  && wget -O /tmp/jemalloc-5.3.0.tar.bz2 https://github.com/jemalloc/jemalloc/releases/download/5.3.0/jemalloc-5.3.0.tar.bz2  && cd /tmp && tar -xjf jemalloc-5.3.0.tar.bz2 --no-same-owner && cd jemalloc-5.3.0/  && (echo "je_cv_madv_free=no" > config.cache) && ./configure -C && make  && mv lib/libjemalloc.so.2 /usr/lib  && apt-get purge -y --auto-remove                   -o APT::AutoRemove::RecommendsImportant=false                   $buildDeps                   '*-dev'  && rm -rf /var/lib/apt/lists/*  && rm -rf /tmp/* /var/tmp/* # buildkit
# Sat, 19 Dec 2026 04:24:40 GMT
RUN groupadd -r fluent && useradd -r -g fluent fluent     && mkdir -p /fluentd/log     && mkdir -p /fluentd/etc /fluentd/plugins     && chown -R fluent /fluentd && chgrp -R fluent /fluentd # buildkit
# Sat, 19 Dec 2026 04:24:40 GMT
COPY fluent.conf /fluentd/etc/ # buildkit
# Sat, 19 Dec 2026 04:24:40 GMT
COPY entrypoint.sh /bin/ # buildkit
# Sat, 19 Dec 2026 04:24:40 GMT
ENV FLUENTD_CONF=fluent.conf
# Sat, 19 Dec 2026 04:24:40 GMT
ENV LD_PRELOAD=/usr/lib/libjemalloc.so.2
# Sat, 19 Dec 2026 04:24:40 GMT
EXPOSE map[24224/tcp:{} 5140/tcp:{}]
# Sat, 19 Dec 2026 04:24:40 GMT
USER fluent
# Sat, 19 Dec 2026 04:24:40 GMT
ENTRYPOINT ["tini" "--" "/bin/entrypoint.sh"]
# Sat, 19 Dec 2026 04:24:40 GMT
CMD ["fluentd"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd6161d2d42b1ef503bc15bec6106b635da3a51fcc6025f7f40ef700f1440172`  
		Last Modified: Sat, 19 Dec 2026 03:16:47 GMT  
		Size: 1.2 MB (1219365 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:495ed3a43a57fe685c05956daec4cca578b88b2ef3178317d7af83b19e0be0bb`  
		Last Modified: Sat, 19 Dec 2026 03:16:47 GMT  
		Size: 190.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6cfdf7b922c7b4987d2f3287d0e7d3bb6576200fa958a3953729b0381894ad6c`  
		Last Modified: Sat, 19 Dec 2026 03:16:48 GMT  
		Size: 42.2 MB (42191427 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a07c9e73b92e0b4bc57b19e1d269d909dc67119596009e9b6f11f09fa19735fd`  
		Last Modified: Sat, 19 Dec 2026 03:16:47 GMT  
		Size: 144.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6fbc23fc68c60989b66cde0b483529342dbd59e0bf65df0eeb1dbd82d27a9bcc`  
		Last Modified: Sat, 19 Dec 2026 04:25:28 GMT  
		Size: 6.2 MB (6182121 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f40d00539d4bd35f3ebb30d5bf4061b8996cdebb4834c4426265465ff25123a`  
		Last Modified: Sat, 19 Dec 2026 04:25:28 GMT  
		Size: 1.2 KB (1180 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e349d5320173e8eae31cb3ca1cbb681cbe10faa2e10eeb513da939a9c60561f`  
		Last Modified: Sat, 19 Dec 2026 04:25:28 GMT  
		Size: 402.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f4bac2fb1a0d169692143cc51a94eedb5822463e8083f0bc31a1f9bebf831d5a`  
		Last Modified: Sat, 19 Dec 2026 04:25:28 GMT  
		Size: 474.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `fluentd:v1.19.4-1.0` - unknown; unknown

```console
$ docker pull fluentd@sha256:d2e92309bb5d7dfc9a5f6b61928372d785b7716f73a416db963528cfbe2b35b4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2322176 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3845d7591bc4f3decee6c49894c6035cf25fcc15c6e7b9cce80cef00f1f1da99`

```dockerfile
```

-	Layers:
	-	`sha256:2e35eb1f539d895c5e2eac42948c0e2270dbe5e4404ee96da794bfc47843cbfd`  
		Last Modified: Sat, 19 Dec 2026 04:25:28 GMT  
		Size: 2.3 MB (2300716 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:64d41ff09ba821fdbcb8b506814817fd4178fe3d20856b6f899a0f076823fb16`  
		Last Modified: Sat, 19 Dec 2026 04:25:28 GMT  
		Size: 21.5 KB (21460 bytes)  
		MIME: application/vnd.in-toto+json

### `fluentd:v1.19.4-1.0` - linux; 386

```console
$ docker pull fluentd@sha256:2fe8e8cd64ff80aeee322bf1d670394c205ca0da3ffee84845c9e8569793e1b8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **76.6 MB (76636663 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:34f85e950a0a112a5706c340656cd06ba57765c1e12b0cd9c7baa48f79d8df1d`
-	Entrypoint: `["tini","--","\/bin\/entrypoint.sh"]`
-	Default Command: `["fluentd"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:03:22 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:03:22 GMT
RUN set -eux; 	mkdir -p /usr/local/etc; 	echo 'gem: --no-document' >> /usr/local/etc/gemrc # buildkit
# Sat, 19 Dec 2026 03:08:47 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 03:08:47 GMT
ENV RUBY_VERSION=3.4.13
# Sat, 19 Dec 2026 03:08:47 GMT
ENV RUBY_DOWNLOAD_URL=https://cache.ruby-lang.org/pub/ruby/3.4/ruby-3.4.13.tar.xz
# Sat, 19 Dec 2026 03:08:47 GMT
ENV RUBY_DOWNLOAD_SHA256=6474dff9c02ea685fc44877a4807a27366bf109b176dad182108bb8c96d09589
# Sat, 19 Dec 2026 03:08:47 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		dpkg-dev 		libgdbm-dev 		ruby 		autoconf 		bzip2 		g++ 		gcc 		libbz2-dev 		libffi-dev 		libgdbm-compat-dev 		libglib2.0-dev 		libgmp-dev 		libncurses-dev 		libssl-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		wget 		xz-utils 		zlib1g-dev 	; 		rustArch=; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		'amd64') rustArch='x86_64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/x86_64-unknown-linux-gnu/rustup-init'; rustupSha256='20a06e644b0d9bd2fbdbfd52d42540bdde820ea7df86e92e533c073da0cdd43c' ;; 		'arm64') rustArch='aarch64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/aarch64-unknown-linux-gnu/rustup-init'; rustupSha256='e3853c5a252fca15252d07cb23a1bdd9377a8c6f3efa01531109281ae47f841c' ;; 	esac; 		if [ -n "$rustArch" ]; then 		mkdir -p /tmp/rust; 				wget -O /tmp/rust/rustup-init "$rustupUrl"; 		echo "$rustupSha256 */tmp/rust/rustup-init" | sha256sum --check --strict; 		chmod +x /tmp/rust/rustup-init; 				export RUSTUP_HOME='/tmp/rust/rustup' CARGO_HOME='/tmp/rust/cargo'; 		export PATH="$CARGO_HOME/bin:$PATH"; 		/tmp/rust/rustup-init -y --no-modify-path --profile minimal --default-toolchain '1.91.1' --default-host "$rustArch"; 				rustc --version; 		cargo --version; 	fi; 		wget -O ruby.tar.xz "$RUBY_DOWNLOAD_URL"; 	echo "$RUBY_DOWNLOAD_SHA256 *ruby.tar.xz" | sha256sum --check --strict; 		mkdir -p /usr/src/ruby; 	tar -xJf ruby.tar.xz -C /usr/src/ruby --strip-components=1; 	rm ruby.tar.xz; 		cd /usr/src/ruby; 		autoconf; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	export LDFLAGS='-Wl,-z,relro -Wl,-z,now'; 	./configure 		--build="$gnuArch" 		--disable-install-doc 		--enable-shared 		${rustArch:+--enable-yjit} 	; 	make -j "$(nproc)"; 	make install; 		rm -rf /tmp/rust; 	apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		cd /; 	rm -r /usr/src/ruby; 	if dpkg -l | grep -i ruby; then exit 1; fi; 	[ "$(command -v ruby)" = '/usr/local/bin/ruby' ]; 	ruby --version; 	gem --version; 	bundle --version # buildkit
# Sat, 19 Dec 2026 03:08:47 GMT
ENV GEM_HOME=/usr/local/bundle
# Sat, 19 Dec 2026 03:08:47 GMT
ENV BUNDLE_SILENCE_ROOT_WARNING=1 BUNDLE_APP_CONFIG=/usr/local/bundle
# Sat, 19 Dec 2026 03:08:47 GMT
ENV PATH=/usr/local/bundle/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:08:47 GMT
RUN set -eux; 	mkdir "$GEM_HOME"; 	chmod 1777 "$GEM_HOME" # buildkit
# Sat, 19 Dec 2026 03:08:47 GMT
CMD ["irb"]
# Sat, 19 Dec 2026 03:44:48 GMT
LABEL maintainer=Fluentd developers <fluentd@googlegroups.com>
# Sat, 19 Dec 2026 03:44:48 GMT
LABEL Description=Fluentd docker image Vendor=Fluent Organization Version=1.19.4
# Sat, 19 Dec 2026 03:44:48 GMT
RUN apt-get update  && apt-get install -y --no-install-recommends             ca-certificates tini  && buildDeps="       make gcc g++ libc-dev       wget bzip2 gnupg dirmngr     "  && apt-get install -y --no-install-recommends $buildDeps  && echo 'gem: --no-document' >> /etc/gemrc  && export MAKEFLAGS=-j$(nproc)  && gem install oj -v 3.17.3  && gem install json -v 2.19.9  && gem install rexml -v 3.4.4  && gem install async -v 2.24.0  && gem install async-http -v 0.89.0  && gem install fluentd -v 1.19.4  && unset MAKEFLAGS  && export GEM_DIR=$(ruby -e 'puts Gem.dir')  && echo GEM_DIR=$GEM_DIR  && rm -rf $GEM_DIR/cache/*.gem  && find $GEM_DIR -maxdepth 3 -type d -name test -or -name ext -or -name spec -or -name benchmark | xargs -r rm -rfv  && find $GEM_DIR -name "*.so" | xargs -r strip  && dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"  && wget -O /tmp/jemalloc-5.3.0.tar.bz2 https://github.com/jemalloc/jemalloc/releases/download/5.3.0/jemalloc-5.3.0.tar.bz2  && cd /tmp && tar -xjf jemalloc-5.3.0.tar.bz2 --no-same-owner && cd jemalloc-5.3.0/  && (echo "je_cv_madv_free=no" > config.cache) && ./configure -C && make  && mv lib/libjemalloc.so.2 /usr/lib  && apt-get purge -y --auto-remove                   -o APT::AutoRemove::RecommendsImportant=false                   $buildDeps                   '*-dev'  && rm -rf /var/lib/apt/lists/*  && rm -rf /tmp/* /var/tmp/* # buildkit
# Sat, 19 Dec 2026 03:44:48 GMT
RUN groupadd -r fluent && useradd -r -g fluent fluent     && mkdir -p /fluentd/log     && mkdir -p /fluentd/etc /fluentd/plugins     && chown -R fluent /fluentd && chgrp -R fluent /fluentd # buildkit
# Sat, 19 Dec 2026 03:44:48 GMT
COPY fluent.conf /fluentd/etc/ # buildkit
# Sat, 19 Dec 2026 03:44:48 GMT
COPY entrypoint.sh /bin/ # buildkit
# Sat, 19 Dec 2026 03:44:48 GMT
ENV FLUENTD_CONF=fluent.conf
# Sat, 19 Dec 2026 03:44:48 GMT
ENV LD_PRELOAD=/usr/lib/libjemalloc.so.2
# Sat, 19 Dec 2026 03:44:48 GMT
EXPOSE map[24224/tcp:{} 5140/tcp:{}]
# Sat, 19 Dec 2026 03:44:48 GMT
USER fluent
# Sat, 19 Dec 2026 03:44:48 GMT
ENTRYPOINT ["tini" "--" "/bin/entrypoint.sh"]
# Sat, 19 Dec 2026 03:44:48 GMT
CMD ["fluentd"]
```

-	Layers:
	-	`sha256:fa3b425bceec8c30f26c22d8a5db7c56ee56338a3482a586601cac5c53df26c6`  
		Last Modified: Sat, 19 Dec 2026 01:16:48 GMT  
		Size: 31.4 MB (31445065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a6fdf82d6fecbfab8b9ff1a6dcca38d267ef39b011be00dadedd86e5b244a7f3`  
		Last Modified: Sat, 19 Dec 2026 03:06:09 GMT  
		Size: 1.2 MB (1245332 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:542f1fcb787824c0eb1fcca3579f80e5bcc4f81aac9f1660fd7c6c0dd3826740`  
		Last Modified: Sat, 19 Dec 2026 03:06:09 GMT  
		Size: 190.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a968658bfd5e76fd8df337ebf9ee41b0e2eb6cbee348dd1eb94c84015252845`  
		Last Modified: Sat, 19 Dec 2026 03:09:01 GMT  
		Size: 37.8 MB (37766809 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ebb888bb68b12c12720346532068ec1d4cad90979fb199d3b343cabbc0633006`  
		Last Modified: Sat, 19 Dec 2026 03:09:00 GMT  
		Size: 143.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f40ed24c1b34d72cb1e60fafc922b6dc9106f4130acbd862fffa56c9a09a596`  
		Last Modified: Sat, 19 Dec 2026 03:45:53 GMT  
		Size: 6.2 MB (6177066 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f83a1951e29703c2f1165dd859e3981c1e8b3c72511de76d1fc4bc0409050c83`  
		Last Modified: Sat, 19 Dec 2026 03:45:52 GMT  
		Size: 1.2 KB (1179 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1f3e65b27305b907ce82aee15eae836af18fcc1d022da4a2066fe583d009d1fb`  
		Last Modified: Sat, 19 Dec 2026 03:45:52 GMT  
		Size: 403.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ec0e62a7cb7879068dc312b3d079a58d3a7b7c456aedbe2f389dce37b848bfda`  
		Last Modified: Sat, 19 Dec 2026 03:45:52 GMT  
		Size: 476.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `fluentd:v1.19.4-1.0` - unknown; unknown

```console
$ docker pull fluentd@sha256:303783cc15eab9caabb8b05cee7dbdddf8b786f7710b3a648365f1334b9272e7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2318818 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4f3c8d40980b11ce8482156263b6a733d93d3210eaa2f6183dd7094f11d95f2e`

```dockerfile
```

-	Layers:
	-	`sha256:cde534796d480aebb8ec22e84bb38b1fc59e9b0af543d78715782d4d478b3517`  
		Last Modified: Sat, 19 Dec 2026 03:45:52 GMT  
		Size: 2.3 MB (2297528 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f4925ee06d1586bebb24790f2ddc8a1bf61951568c2d8ebf5def83620a7ca475`  
		Last Modified: Sat, 19 Dec 2026 03:45:52 GMT  
		Size: 21.3 KB (21290 bytes)  
		MIME: application/vnd.in-toto+json

### `fluentd:v1.19.4-1.0` - linux; ppc64le

```console
$ docker pull fluentd@sha256:ddab96d4b0964b8e07a8a06292c3f9877e396fae1f01461a02088f8837ba3fe5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **81.4 MB (81380792 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:10446fb1646a68c230c2fe59ec53029401ae96968e033435093324066f5fa213`
-	Entrypoint: `["tini","--","\/bin\/entrypoint.sh"]`
-	Default Command: `["fluentd"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 09:17:34 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 09:17:34 GMT
RUN set -eux; 	mkdir -p /usr/local/etc; 	echo 'gem: --no-document' >> /usr/local/etc/gemrc # buildkit
# Sat, 19 Dec 2026 09:40:02 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 09:40:02 GMT
ENV RUBY_VERSION=3.4.13
# Sat, 19 Dec 2026 09:40:02 GMT
ENV RUBY_DOWNLOAD_URL=https://cache.ruby-lang.org/pub/ruby/3.4/ruby-3.4.13.tar.xz
# Sat, 19 Dec 2026 09:40:02 GMT
ENV RUBY_DOWNLOAD_SHA256=6474dff9c02ea685fc44877a4807a27366bf109b176dad182108bb8c96d09589
# Sat, 19 Dec 2026 09:40:02 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		dpkg-dev 		libgdbm-dev 		ruby 		autoconf 		bzip2 		g++ 		gcc 		libbz2-dev 		libffi-dev 		libgdbm-compat-dev 		libglib2.0-dev 		libgmp-dev 		libncurses-dev 		libssl-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		wget 		xz-utils 		zlib1g-dev 	; 		rustArch=; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		'amd64') rustArch='x86_64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/x86_64-unknown-linux-gnu/rustup-init'; rustupSha256='20a06e644b0d9bd2fbdbfd52d42540bdde820ea7df86e92e533c073da0cdd43c' ;; 		'arm64') rustArch='aarch64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/aarch64-unknown-linux-gnu/rustup-init'; rustupSha256='e3853c5a252fca15252d07cb23a1bdd9377a8c6f3efa01531109281ae47f841c' ;; 	esac; 		if [ -n "$rustArch" ]; then 		mkdir -p /tmp/rust; 				wget -O /tmp/rust/rustup-init "$rustupUrl"; 		echo "$rustupSha256 */tmp/rust/rustup-init" | sha256sum --check --strict; 		chmod +x /tmp/rust/rustup-init; 				export RUSTUP_HOME='/tmp/rust/rustup' CARGO_HOME='/tmp/rust/cargo'; 		export PATH="$CARGO_HOME/bin:$PATH"; 		/tmp/rust/rustup-init -y --no-modify-path --profile minimal --default-toolchain '1.91.1' --default-host "$rustArch"; 				rustc --version; 		cargo --version; 	fi; 		wget -O ruby.tar.xz "$RUBY_DOWNLOAD_URL"; 	echo "$RUBY_DOWNLOAD_SHA256 *ruby.tar.xz" | sha256sum --check --strict; 		mkdir -p /usr/src/ruby; 	tar -xJf ruby.tar.xz -C /usr/src/ruby --strip-components=1; 	rm ruby.tar.xz; 		cd /usr/src/ruby; 		autoconf; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	export LDFLAGS='-Wl,-z,relro -Wl,-z,now'; 	./configure 		--build="$gnuArch" 		--disable-install-doc 		--enable-shared 		${rustArch:+--enable-yjit} 	; 	make -j "$(nproc)"; 	make install; 		rm -rf /tmp/rust; 	apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		cd /; 	rm -r /usr/src/ruby; 	if dpkg -l | grep -i ruby; then exit 1; fi; 	[ "$(command -v ruby)" = '/usr/local/bin/ruby' ]; 	ruby --version; 	gem --version; 	bundle --version # buildkit
# Sat, 19 Dec 2026 09:40:02 GMT
ENV GEM_HOME=/usr/local/bundle
# Sat, 19 Dec 2026 09:40:02 GMT
ENV BUNDLE_SILENCE_ROOT_WARNING=1 BUNDLE_APP_CONFIG=/usr/local/bundle
# Sat, 19 Dec 2026 09:40:02 GMT
ENV PATH=/usr/local/bundle/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 09:40:03 GMT
RUN set -eux; 	mkdir "$GEM_HOME"; 	chmod 1777 "$GEM_HOME" # buildkit
# Sat, 19 Dec 2026 09:40:03 GMT
CMD ["irb"]
# Sat, 19 Dec 2026 14:29:25 GMT
LABEL maintainer=Fluentd developers <fluentd@googlegroups.com>
# Sat, 19 Dec 2026 14:29:25 GMT
LABEL Description=Fluentd docker image Vendor=Fluent Organization Version=1.19.4
# Sat, 19 Dec 2026 14:29:25 GMT
RUN apt-get update  && apt-get install -y --no-install-recommends             ca-certificates tini  && buildDeps="       make gcc g++ libc-dev       wget bzip2 gnupg dirmngr     "  && apt-get install -y --no-install-recommends $buildDeps  && echo 'gem: --no-document' >> /etc/gemrc  && export MAKEFLAGS=-j$(nproc)  && gem install oj -v 3.17.3  && gem install json -v 2.19.9  && gem install rexml -v 3.4.4  && gem install async -v 2.24.0  && gem install async-http -v 0.89.0  && gem install fluentd -v 1.19.4  && unset MAKEFLAGS  && export GEM_DIR=$(ruby -e 'puts Gem.dir')  && echo GEM_DIR=$GEM_DIR  && rm -rf $GEM_DIR/cache/*.gem  && find $GEM_DIR -maxdepth 3 -type d -name test -or -name ext -or -name spec -or -name benchmark | xargs -r rm -rfv  && find $GEM_DIR -name "*.so" | xargs -r strip  && dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"  && wget -O /tmp/jemalloc-5.3.0.tar.bz2 https://github.com/jemalloc/jemalloc/releases/download/5.3.0/jemalloc-5.3.0.tar.bz2  && cd /tmp && tar -xjf jemalloc-5.3.0.tar.bz2 --no-same-owner && cd jemalloc-5.3.0/  && (echo "je_cv_madv_free=no" > config.cache) && ./configure -C && make  && mv lib/libjemalloc.so.2 /usr/lib  && apt-get purge -y --auto-remove                   -o APT::AutoRemove::RecommendsImportant=false                   $buildDeps                   '*-dev'  && rm -rf /var/lib/apt/lists/*  && rm -rf /tmp/* /var/tmp/* # buildkit
# Sat, 19 Dec 2026 14:29:26 GMT
RUN groupadd -r fluent && useradd -r -g fluent fluent     && mkdir -p /fluentd/log     && mkdir -p /fluentd/etc /fluentd/plugins     && chown -R fluent /fluentd && chgrp -R fluent /fluentd # buildkit
# Sat, 19 Dec 2026 14:29:26 GMT
COPY fluent.conf /fluentd/etc/ # buildkit
# Sat, 19 Dec 2026 14:29:26 GMT
COPY entrypoint.sh /bin/ # buildkit
# Sat, 19 Dec 2026 14:29:26 GMT
ENV FLUENTD_CONF=fluent.conf
# Sat, 19 Dec 2026 14:29:26 GMT
ENV LD_PRELOAD=/usr/lib/libjemalloc.so.2
# Sat, 19 Dec 2026 14:29:26 GMT
EXPOSE map[24224/tcp:{} 5140/tcp:{}]
# Sat, 19 Dec 2026 14:29:26 GMT
USER fluent
# Sat, 19 Dec 2026 14:29:26 GMT
ENTRYPOINT ["tini" "--" "/bin/entrypoint.sh"]
# Sat, 19 Dec 2026 14:29:26 GMT
CMD ["fluentd"]
```

-	Layers:
	-	`sha256:a00ffc9f1441bd3e97b65fb4fe3c14a6963af981adf5b5b920791a131eb2384a`  
		Last Modified: Sat, 19 Dec 2026 01:18:24 GMT  
		Size: 33.7 MB (33738339 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c360fd6cb1ef1712abe90a360c12f932440bd289b36daca38ce3a0d09ba8a320`  
		Last Modified: Sat, 19 Dec 2026 09:23:22 GMT  
		Size: 1.3 MB (1268082 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7a8cc93959937592eeb97c71daa648caced1a043307fe053dd818b06e7802f65`  
		Last Modified: Sat, 19 Dec 2026 09:23:22 GMT  
		Size: 190.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d6d919e52dc46355fc8997539bf8220ecec84a7ce202ea28a78422427f32c0b`  
		Last Modified: Sat, 19 Dec 2026 09:40:32 GMT  
		Size: 39.6 MB (39648193 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2df9b58165515d9319a6953640f97d696da04b23cc0db36a2046bf3fd20d2c9e`  
		Last Modified: Sat, 19 Dec 2026 09:40:31 GMT  
		Size: 142.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:711e473543fb306a377e89547e4e7e5f657ca1b992cc574079d1c3356edbb32a`  
		Last Modified: Sat, 19 Dec 2026 14:30:57 GMT  
		Size: 6.7 MB (6723786 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9abf660bd95c78e8dcd78cfc7f0e083113f25d8c82f64702dc1f0d0f5675ad50`  
		Last Modified: Sat, 19 Dec 2026 14:30:57 GMT  
		Size: 1.2 KB (1177 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3701622acd4858446305d7f73ee370ad9a11a4b3a264d1cd1005bc4fb0143199`  
		Last Modified: Sat, 19 Dec 2026 14:30:57 GMT  
		Size: 405.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6f6f328397a9586365a7754b907b7b713a6011b90b3fe61de22d72d4deff0796`  
		Last Modified: Sat, 19 Dec 2026 14:30:57 GMT  
		Size: 478.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `fluentd:v1.19.4-1.0` - unknown; unknown

```console
$ docker pull fluentd@sha256:31624cc5f468826b9b0ac5088744348b77eff7ab9a50fc243556a4101bf5eb73
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2325508 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7a241e32e078c816acc4eb7232a3c6bce396b93fd0de6cf4bbc70b629e065209`

```dockerfile
```

-	Layers:
	-	`sha256:29b480990231b8532e3ba9a8366595ffaa96852732db6f9dde8fced0560a2863`  
		Last Modified: Sat, 19 Dec 2026 14:30:57 GMT  
		Size: 2.3 MB (2304127 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0a91acb725517b35662c4b6c8e4ec0bd635205b11f037aadd9754db4a68bdf21`  
		Last Modified: Sat, 19 Dec 2026 14:30:57 GMT  
		Size: 21.4 KB (21381 bytes)  
		MIME: application/vnd.in-toto+json

### `fluentd:v1.19.4-1.0` - linux; s390x

```console
$ docker pull fluentd@sha256:fc20a2a1074c44a4445bd5b0da3e7ef88f11118310b1fbb443abb721b107ecdc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **77.1 MB (77138613 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:87edb08ff8e56ac41f7cfac620332e74cd46e8683f8105282a8ce696fd445311`
-	Entrypoint: `["tini","--","\/bin\/entrypoint.sh"]`
-	Default Command: `["fluentd"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:59:11 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:59:11 GMT
RUN set -eux; 	mkdir -p /usr/local/etc; 	echo 'gem: --no-document' >> /usr/local/etc/gemrc # buildkit
# Sat, 19 Dec 2026 04:10:35 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 04:10:35 GMT
ENV RUBY_VERSION=3.4.13
# Sat, 19 Dec 2026 04:10:35 GMT
ENV RUBY_DOWNLOAD_URL=https://cache.ruby-lang.org/pub/ruby/3.4/ruby-3.4.13.tar.xz
# Sat, 19 Dec 2026 04:10:35 GMT
ENV RUBY_DOWNLOAD_SHA256=6474dff9c02ea685fc44877a4807a27366bf109b176dad182108bb8c96d09589
# Sat, 19 Dec 2026 04:10:35 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		dpkg-dev 		libgdbm-dev 		ruby 		autoconf 		bzip2 		g++ 		gcc 		libbz2-dev 		libffi-dev 		libgdbm-compat-dev 		libglib2.0-dev 		libgmp-dev 		libncurses-dev 		libssl-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		wget 		xz-utils 		zlib1g-dev 	; 		rustArch=; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		'amd64') rustArch='x86_64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/x86_64-unknown-linux-gnu/rustup-init'; rustupSha256='20a06e644b0d9bd2fbdbfd52d42540bdde820ea7df86e92e533c073da0cdd43c' ;; 		'arm64') rustArch='aarch64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/aarch64-unknown-linux-gnu/rustup-init'; rustupSha256='e3853c5a252fca15252d07cb23a1bdd9377a8c6f3efa01531109281ae47f841c' ;; 	esac; 		if [ -n "$rustArch" ]; then 		mkdir -p /tmp/rust; 				wget -O /tmp/rust/rustup-init "$rustupUrl"; 		echo "$rustupSha256 */tmp/rust/rustup-init" | sha256sum --check --strict; 		chmod +x /tmp/rust/rustup-init; 				export RUSTUP_HOME='/tmp/rust/rustup' CARGO_HOME='/tmp/rust/cargo'; 		export PATH="$CARGO_HOME/bin:$PATH"; 		/tmp/rust/rustup-init -y --no-modify-path --profile minimal --default-toolchain '1.91.1' --default-host "$rustArch"; 				rustc --version; 		cargo --version; 	fi; 		wget -O ruby.tar.xz "$RUBY_DOWNLOAD_URL"; 	echo "$RUBY_DOWNLOAD_SHA256 *ruby.tar.xz" | sha256sum --check --strict; 		mkdir -p /usr/src/ruby; 	tar -xJf ruby.tar.xz -C /usr/src/ruby --strip-components=1; 	rm ruby.tar.xz; 		cd /usr/src/ruby; 		autoconf; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	export LDFLAGS='-Wl,-z,relro -Wl,-z,now'; 	./configure 		--build="$gnuArch" 		--disable-install-doc 		--enable-shared 		${rustArch:+--enable-yjit} 	; 	make -j "$(nproc)"; 	make install; 		rm -rf /tmp/rust; 	apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		cd /; 	rm -r /usr/src/ruby; 	if dpkg -l | grep -i ruby; then exit 1; fi; 	[ "$(command -v ruby)" = '/usr/local/bin/ruby' ]; 	ruby --version; 	gem --version; 	bundle --version # buildkit
# Sat, 19 Dec 2026 04:10:35 GMT
ENV GEM_HOME=/usr/local/bundle
# Sat, 19 Dec 2026 04:10:35 GMT
ENV BUNDLE_SILENCE_ROOT_WARNING=1 BUNDLE_APP_CONFIG=/usr/local/bundle
# Sat, 19 Dec 2026 04:10:35 GMT
ENV PATH=/usr/local/bundle/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 04:10:35 GMT
RUN set -eux; 	mkdir "$GEM_HOME"; 	chmod 1777 "$GEM_HOME" # buildkit
# Sat, 19 Dec 2026 04:10:35 GMT
CMD ["irb"]
# Sat, 19 Dec 2026 05:17:24 GMT
LABEL maintainer=Fluentd developers <fluentd@googlegroups.com>
# Sat, 19 Dec 2026 05:17:24 GMT
LABEL Description=Fluentd docker image Vendor=Fluent Organization Version=1.19.4
# Sat, 19 Dec 2026 05:17:24 GMT
RUN apt-get update  && apt-get install -y --no-install-recommends             ca-certificates tini  && buildDeps="       make gcc g++ libc-dev       wget bzip2 gnupg dirmngr     "  && apt-get install -y --no-install-recommends $buildDeps  && echo 'gem: --no-document' >> /etc/gemrc  && export MAKEFLAGS=-j$(nproc)  && gem install oj -v 3.17.3  && gem install json -v 2.19.9  && gem install rexml -v 3.4.4  && gem install async -v 2.24.0  && gem install async-http -v 0.89.0  && gem install fluentd -v 1.19.4  && unset MAKEFLAGS  && export GEM_DIR=$(ruby -e 'puts Gem.dir')  && echo GEM_DIR=$GEM_DIR  && rm -rf $GEM_DIR/cache/*.gem  && find $GEM_DIR -maxdepth 3 -type d -name test -or -name ext -or -name spec -or -name benchmark | xargs -r rm -rfv  && find $GEM_DIR -name "*.so" | xargs -r strip  && dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"  && wget -O /tmp/jemalloc-5.3.0.tar.bz2 https://github.com/jemalloc/jemalloc/releases/download/5.3.0/jemalloc-5.3.0.tar.bz2  && cd /tmp && tar -xjf jemalloc-5.3.0.tar.bz2 --no-same-owner && cd jemalloc-5.3.0/  && (echo "je_cv_madv_free=no" > config.cache) && ./configure -C && make  && mv lib/libjemalloc.so.2 /usr/lib  && apt-get purge -y --auto-remove                   -o APT::AutoRemove::RecommendsImportant=false                   $buildDeps                   '*-dev'  && rm -rf /var/lib/apt/lists/*  && rm -rf /tmp/* /var/tmp/* # buildkit
# Sat, 19 Dec 2026 05:17:24 GMT
RUN groupadd -r fluent && useradd -r -g fluent fluent     && mkdir -p /fluentd/log     && mkdir -p /fluentd/etc /fluentd/plugins     && chown -R fluent /fluentd && chgrp -R fluent /fluentd # buildkit
# Sat, 19 Dec 2026 05:17:25 GMT
COPY fluent.conf /fluentd/etc/ # buildkit
# Sat, 19 Dec 2026 05:17:25 GMT
COPY entrypoint.sh /bin/ # buildkit
# Sat, 19 Dec 2026 05:17:25 GMT
ENV FLUENTD_CONF=fluent.conf
# Sat, 19 Dec 2026 05:17:25 GMT
ENV LD_PRELOAD=/usr/lib/libjemalloc.so.2
# Sat, 19 Dec 2026 05:17:25 GMT
EXPOSE map[24224/tcp:{} 5140/tcp:{}]
# Sat, 19 Dec 2026 05:17:25 GMT
USER fluent
# Sat, 19 Dec 2026 05:17:25 GMT
ENTRYPOINT ["tini" "--" "/bin/entrypoint.sh"]
# Sat, 19 Dec 2026 05:17:25 GMT
CMD ["fluentd"]
```

-	Layers:
	-	`sha256:f125d8b13baf3a55a16153639c3289f9c3c054b56d62c9ffad887c39f55b6ce5`  
		Last Modified: Sat, 19 Dec 2026 01:16:26 GMT  
		Size: 30.0 MB (29994235 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20fe27accf04934750e006a3cd4faf936631a1f9b3958aacee6a648a0adf35b7`  
		Last Modified: Sat, 19 Dec 2026 04:03:02 GMT  
		Size: 1.3 MB (1251345 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2abd87554b452adda0c13228a4d03329067a19ca5999820b04b5cb398fef2079`  
		Last Modified: Sat, 19 Dec 2026 04:03:02 GMT  
		Size: 188.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba14998c2edade98a14703a983eb82a2abdcdd4f2ac941fdbfc2ac1c9b1602ad`  
		Last Modified: Sat, 19 Dec 2026 04:10:59 GMT  
		Size: 39.3 MB (39322273 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9d2f219cc7da7c97a23676ae0779609158284379af0ce4bfd1d206ffa2f3755`  
		Last Modified: Sat, 19 Dec 2026 04:10:58 GMT  
		Size: 143.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:95519e2e587d83e5714e224528277acb579cc1a81e0fffbf280c60788649f669`  
		Last Modified: Sat, 19 Dec 2026 05:18:14 GMT  
		Size: 6.6 MB (6568367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:63a2ec46f66931bbaa39947d7c9d3a7c38446d0d3059be0ed835caa0eaf68940`  
		Last Modified: Sat, 19 Dec 2026 05:18:13 GMT  
		Size: 1.2 KB (1181 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e0cff2f54868a76a82ab5f1d2aa52d842f9810c47028a16aedea492bd0de2b7`  
		Last Modified: Sat, 19 Dec 2026 05:18:13 GMT  
		Size: 404.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9a4de27e72d9a070978f01b1e28a958b1e90081f86a06bbda875bc54333f047f`  
		Last Modified: Sat, 19 Dec 2026 05:18:13 GMT  
		Size: 477.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `fluentd:v1.19.4-1.0` - unknown; unknown

```console
$ docker pull fluentd@sha256:2f70e680e94f976354842c5fef59ba683120f7303696a26e36691de0ef3637f0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2323198 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ea707045c71e84b1fda2665a5b36a688359168f9949583c8435daf080593b1aa`

```dockerfile
```

-	Layers:
	-	`sha256:107dbe673695a85feeb5f5471b8f4b227d0d7d2259cfe718f9faa4e2b742e46c`  
		Last Modified: Sat, 19 Dec 2026 05:18:13 GMT  
		Size: 2.3 MB (2301869 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:21b78bf3b3223fea5f12fd1d9975ca3775f6b05b717c57ce029f02a6b9e5ab1c`  
		Last Modified: Sat, 19 Dec 2026 05:18:13 GMT  
		Size: 21.3 KB (21329 bytes)  
		MIME: application/vnd.in-toto+json

## `fluentd:v1.19.4-debian-1.0`

```console
$ docker pull fluentd@sha256:62c7d143556fb6ba07eb04b2daf7a942ac926c0c1dc4a63d78ab1720b0678ad4
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 14
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v5
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown
	-	linux; s390x
	-	unknown; unknown

### `fluentd:v1.19.4-debian-1.0` - linux; amd64

```console
$ docker pull fluentd@sha256:eb6716a85934f76abb6f16fccc5b30d3fdc1676a480b4c6c2dcad99aba7bfd16
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **79.6 MB (79607972 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d9964677414225bd6cf8dcbe113318e67ace4dc892952840025a87fe7ab24993`
-	Entrypoint: `["tini","--","\/bin\/entrypoint.sh"]`
-	Default Command: `["fluentd"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:01:45 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:01:45 GMT
RUN set -eux; 	mkdir -p /usr/local/etc; 	echo 'gem: --no-document' >> /usr/local/etc/gemrc # buildkit
# Sat, 19 Dec 2026 03:07:45 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 03:07:45 GMT
ENV RUBY_VERSION=3.4.13
# Sat, 19 Dec 2026 03:07:45 GMT
ENV RUBY_DOWNLOAD_URL=https://cache.ruby-lang.org/pub/ruby/3.4/ruby-3.4.13.tar.xz
# Sat, 19 Dec 2026 03:07:45 GMT
ENV RUBY_DOWNLOAD_SHA256=6474dff9c02ea685fc44877a4807a27366bf109b176dad182108bb8c96d09589
# Sat, 19 Dec 2026 03:07:45 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		dpkg-dev 		libgdbm-dev 		ruby 		autoconf 		bzip2 		g++ 		gcc 		libbz2-dev 		libffi-dev 		libgdbm-compat-dev 		libglib2.0-dev 		libgmp-dev 		libncurses-dev 		libssl-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		wget 		xz-utils 		zlib1g-dev 	; 		rustArch=; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		'amd64') rustArch='x86_64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/x86_64-unknown-linux-gnu/rustup-init'; rustupSha256='20a06e644b0d9bd2fbdbfd52d42540bdde820ea7df86e92e533c073da0cdd43c' ;; 		'arm64') rustArch='aarch64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/aarch64-unknown-linux-gnu/rustup-init'; rustupSha256='e3853c5a252fca15252d07cb23a1bdd9377a8c6f3efa01531109281ae47f841c' ;; 	esac; 		if [ -n "$rustArch" ]; then 		mkdir -p /tmp/rust; 				wget -O /tmp/rust/rustup-init "$rustupUrl"; 		echo "$rustupSha256 */tmp/rust/rustup-init" | sha256sum --check --strict; 		chmod +x /tmp/rust/rustup-init; 				export RUSTUP_HOME='/tmp/rust/rustup' CARGO_HOME='/tmp/rust/cargo'; 		export PATH="$CARGO_HOME/bin:$PATH"; 		/tmp/rust/rustup-init -y --no-modify-path --profile minimal --default-toolchain '1.91.1' --default-host "$rustArch"; 				rustc --version; 		cargo --version; 	fi; 		wget -O ruby.tar.xz "$RUBY_DOWNLOAD_URL"; 	echo "$RUBY_DOWNLOAD_SHA256 *ruby.tar.xz" | sha256sum --check --strict; 		mkdir -p /usr/src/ruby; 	tar -xJf ruby.tar.xz -C /usr/src/ruby --strip-components=1; 	rm ruby.tar.xz; 		cd /usr/src/ruby; 		autoconf; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	export LDFLAGS='-Wl,-z,relro -Wl,-z,now'; 	./configure 		--build="$gnuArch" 		--disable-install-doc 		--enable-shared 		${rustArch:+--enable-yjit} 	; 	make -j "$(nproc)"; 	make install; 		rm -rf /tmp/rust; 	apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		cd /; 	rm -r /usr/src/ruby; 	if dpkg -l | grep -i ruby; then exit 1; fi; 	[ "$(command -v ruby)" = '/usr/local/bin/ruby' ]; 	ruby --version; 	gem --version; 	bundle --version # buildkit
# Sat, 19 Dec 2026 03:07:45 GMT
ENV GEM_HOME=/usr/local/bundle
# Sat, 19 Dec 2026 03:07:45 GMT
ENV BUNDLE_SILENCE_ROOT_WARNING=1 BUNDLE_APP_CONFIG=/usr/local/bundle
# Sat, 19 Dec 2026 03:07:45 GMT
ENV PATH=/usr/local/bundle/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:07:45 GMT
RUN set -eux; 	mkdir "$GEM_HOME"; 	chmod 1777 "$GEM_HOME" # buildkit
# Sat, 19 Dec 2026 03:07:45 GMT
CMD ["irb"]
# Sat, 19 Dec 2026 03:48:33 GMT
LABEL maintainer=Fluentd developers <fluentd@googlegroups.com>
# Sat, 19 Dec 2026 03:48:33 GMT
LABEL Description=Fluentd docker image Vendor=Fluent Organization Version=1.19.4
# Sat, 19 Dec 2026 03:48:33 GMT
RUN apt-get update  && apt-get install -y --no-install-recommends             ca-certificates tini  && buildDeps="       make gcc g++ libc-dev       wget bzip2 gnupg dirmngr     "  && apt-get install -y --no-install-recommends $buildDeps  && echo 'gem: --no-document' >> /etc/gemrc  && export MAKEFLAGS=-j$(nproc)  && gem install oj -v 3.17.3  && gem install json -v 2.19.9  && gem install rexml -v 3.4.4  && gem install async -v 2.24.0  && gem install async-http -v 0.89.0  && gem install fluentd -v 1.19.4  && unset MAKEFLAGS  && export GEM_DIR=$(ruby -e 'puts Gem.dir')  && echo GEM_DIR=$GEM_DIR  && rm -rf $GEM_DIR/cache/*.gem  && find $GEM_DIR -maxdepth 3 -type d -name test -or -name ext -or -name spec -or -name benchmark | xargs -r rm -rfv  && find $GEM_DIR -name "*.so" | xargs -r strip  && dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"  && wget -O /tmp/jemalloc-5.3.0.tar.bz2 https://github.com/jemalloc/jemalloc/releases/download/5.3.0/jemalloc-5.3.0.tar.bz2  && cd /tmp && tar -xjf jemalloc-5.3.0.tar.bz2 --no-same-owner && cd jemalloc-5.3.0/  && (echo "je_cv_madv_free=no" > config.cache) && ./configure -C && make  && mv lib/libjemalloc.so.2 /usr/lib  && apt-get purge -y --auto-remove                   -o APT::AutoRemove::RecommendsImportant=false                   $buildDeps                   '*-dev'  && rm -rf /var/lib/apt/lists/*  && rm -rf /tmp/* /var/tmp/* # buildkit
# Sat, 19 Dec 2026 03:48:34 GMT
RUN groupadd -r fluent && useradd -r -g fluent fluent     && mkdir -p /fluentd/log     && mkdir -p /fluentd/etc /fluentd/plugins     && chown -R fluent /fluentd && chgrp -R fluent /fluentd # buildkit
# Sat, 19 Dec 2026 03:48:34 GMT
COPY fluent.conf /fluentd/etc/ # buildkit
# Sat, 19 Dec 2026 03:48:34 GMT
COPY entrypoint.sh /bin/ # buildkit
# Sat, 19 Dec 2026 03:48:34 GMT
ENV FLUENTD_CONF=fluent.conf
# Sat, 19 Dec 2026 03:48:34 GMT
ENV LD_PRELOAD=/usr/lib/libjemalloc.so.2
# Sat, 19 Dec 2026 03:48:34 GMT
EXPOSE map[24224/tcp:{} 5140/tcp:{}]
# Sat, 19 Dec 2026 03:48:34 GMT
USER fluent
# Sat, 19 Dec 2026 03:48:34 GMT
ENTRYPOINT ["tini" "--" "/bin/entrypoint.sh"]
# Sat, 19 Dec 2026 03:48:34 GMT
CMD ["fluentd"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5d1736fe17724b96bbffad4e2b42a74437218dd829dd59f39e8249311e0b754c`  
		Last Modified: Sat, 19 Dec 2026 03:05:13 GMT  
		Size: 1.2 MB (1237122 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fbd736b03abc21ee3974a3794264e91a6cfd56b19f9912d185704cdaaf58c496`  
		Last Modified: Sat, 19 Dec 2026 03:05:13 GMT  
		Size: 189.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b4b99416c2d0f93523a92b4cabd63c01a1ba8a6c73568d3aa2caaf747cde677`  
		Last Modified: Sat, 19 Dec 2026 03:08:00 GMT  
		Size: 42.2 MB (42233650 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e72793ab26bb2a9df9c0020c26cf4417840c69736180daf81d00710490c0d5c`  
		Last Modified: Sat, 19 Dec 2026 03:07:58 GMT  
		Size: 143.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ab9c3ad09bc3cac8c1f57d5e3a735cfdc84f92e10e2d07f981c1d525d59efb5`  
		Last Modified: Sat, 19 Dec 2026 03:49:22 GMT  
		Size: 6.2 MB (6204996 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e4d21c1d78d370550029d2bfefb81aa95e6b09c283ca1a27b0fcf72a14a65d0`  
		Last Modified: Sat, 19 Dec 2026 03:49:22 GMT  
		Size: 1.2 KB (1179 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:21d906e30905133b67a6c85345396b13d661aa325ecca9222605d432790d65fc`  
		Last Modified: Sat, 19 Dec 2026 03:49:22 GMT  
		Size: 401.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d82e2b0d126c3a5a140671694dbc80193909e5b91ce40db888c025bd818af15`  
		Last Modified: Sat, 19 Dec 2026 03:49:22 GMT  
		Size: 477.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `fluentd:v1.19.4-debian-1.0` - unknown; unknown

```console
$ docker pull fluentd@sha256:2e59e9d216a40422c9d45aaafdd53ba5f7d0dc0f6ba4ea0a1563ac149bb67729
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2321753 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:aa6e1bd346d92544aee404473541c684b7fd80e51a3e60e752685b5535a04e51`

```dockerfile
```

-	Layers:
	-	`sha256:25353baccecdfee314e5e2296edd3e74eaaec92b10b68492899d23b8302c2622`  
		Last Modified: Sat, 19 Dec 2026 03:49:22 GMT  
		Size: 2.3 MB (2300424 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:aeb26c41a05fc2a4d4b5dd85a7b0d566ce1525a215bad7d012b1ab0c51efe3d5`  
		Last Modified: Sat, 19 Dec 2026 03:49:22 GMT  
		Size: 21.3 KB (21329 bytes)  
		MIME: application/vnd.in-toto+json

### `fluentd:v1.19.4-debian-1.0` - linux; arm variant v5

```console
$ docker pull fluentd@sha256:c443dc18d9bfbff2a500b99156d8543b4fe1b6bb9a88d7656ef3487a3ded1151
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **73.4 MB (73422493 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a416bd3dcf963a1068c3ce95d5db0d9642f60014b51e11f8f36bf89f5213448d`
-	Entrypoint: `["tini","--","\/bin\/entrypoint.sh"]`
-	Default Command: `["fluentd"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armel' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:00:48 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:00:48 GMT
RUN set -eux; 	mkdir -p /usr/local/etc; 	echo 'gem: --no-document' >> /usr/local/etc/gemrc # buildkit
# Sat, 19 Dec 2026 03:03:59 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 03:03:59 GMT
ENV RUBY_VERSION=3.4.13
# Sat, 19 Dec 2026 03:03:59 GMT
ENV RUBY_DOWNLOAD_URL=https://cache.ruby-lang.org/pub/ruby/3.4/ruby-3.4.13.tar.xz
# Sat, 19 Dec 2026 03:03:59 GMT
ENV RUBY_DOWNLOAD_SHA256=6474dff9c02ea685fc44877a4807a27366bf109b176dad182108bb8c96d09589
# Sat, 19 Dec 2026 03:03:59 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		dpkg-dev 		libgdbm-dev 		ruby 		autoconf 		bzip2 		g++ 		gcc 		libbz2-dev 		libffi-dev 		libgdbm-compat-dev 		libglib2.0-dev 		libgmp-dev 		libncurses-dev 		libssl-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		wget 		xz-utils 		zlib1g-dev 	; 		rustArch=; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		'amd64') rustArch='x86_64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/x86_64-unknown-linux-gnu/rustup-init'; rustupSha256='20a06e644b0d9bd2fbdbfd52d42540bdde820ea7df86e92e533c073da0cdd43c' ;; 		'arm64') rustArch='aarch64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/aarch64-unknown-linux-gnu/rustup-init'; rustupSha256='e3853c5a252fca15252d07cb23a1bdd9377a8c6f3efa01531109281ae47f841c' ;; 	esac; 		if [ -n "$rustArch" ]; then 		mkdir -p /tmp/rust; 				wget -O /tmp/rust/rustup-init "$rustupUrl"; 		echo "$rustupSha256 */tmp/rust/rustup-init" | sha256sum --check --strict; 		chmod +x /tmp/rust/rustup-init; 				export RUSTUP_HOME='/tmp/rust/rustup' CARGO_HOME='/tmp/rust/cargo'; 		export PATH="$CARGO_HOME/bin:$PATH"; 		/tmp/rust/rustup-init -y --no-modify-path --profile minimal --default-toolchain '1.91.1' --default-host "$rustArch"; 				rustc --version; 		cargo --version; 	fi; 		wget -O ruby.tar.xz "$RUBY_DOWNLOAD_URL"; 	echo "$RUBY_DOWNLOAD_SHA256 *ruby.tar.xz" | sha256sum --check --strict; 		mkdir -p /usr/src/ruby; 	tar -xJf ruby.tar.xz -C /usr/src/ruby --strip-components=1; 	rm ruby.tar.xz; 		cd /usr/src/ruby; 		autoconf; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	export LDFLAGS='-Wl,-z,relro -Wl,-z,now'; 	./configure 		--build="$gnuArch" 		--disable-install-doc 		--enable-shared 		${rustArch:+--enable-yjit} 	; 	make -j "$(nproc)"; 	make install; 		rm -rf /tmp/rust; 	apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		cd /; 	rm -r /usr/src/ruby; 	if dpkg -l | grep -i ruby; then exit 1; fi; 	[ "$(command -v ruby)" = '/usr/local/bin/ruby' ]; 	ruby --version; 	gem --version; 	bundle --version # buildkit
# Sat, 19 Dec 2026 03:03:59 GMT
ENV GEM_HOME=/usr/local/bundle
# Sat, 19 Dec 2026 03:03:59 GMT
ENV BUNDLE_SILENCE_ROOT_WARNING=1 BUNDLE_APP_CONFIG=/usr/local/bundle
# Sat, 19 Dec 2026 03:03:59 GMT
ENV PATH=/usr/local/bundle/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:03:59 GMT
RUN set -eux; 	mkdir "$GEM_HOME"; 	chmod 1777 "$GEM_HOME" # buildkit
# Sat, 19 Dec 2026 03:03:59 GMT
CMD ["irb"]
# Sat, 19 Dec 2026 04:25:30 GMT
LABEL maintainer=Fluentd developers <fluentd@googlegroups.com>
# Sat, 19 Dec 2026 04:25:30 GMT
LABEL Description=Fluentd docker image Vendor=Fluent Organization Version=1.19.4
# Sat, 19 Dec 2026 04:25:30 GMT
RUN apt-get update  && apt-get install -y --no-install-recommends             ca-certificates tini  && buildDeps="       make gcc g++ libc-dev       wget bzip2 gnupg dirmngr     "  && apt-get install -y --no-install-recommends $buildDeps  && echo 'gem: --no-document' >> /etc/gemrc  && export MAKEFLAGS=-j$(nproc)  && gem install oj -v 3.17.3  && gem install json -v 2.19.9  && gem install rexml -v 3.4.4  && gem install async -v 2.24.0  && gem install async-http -v 0.89.0  && gem install fluentd -v 1.19.4  && unset MAKEFLAGS  && export GEM_DIR=$(ruby -e 'puts Gem.dir')  && echo GEM_DIR=$GEM_DIR  && rm -rf $GEM_DIR/cache/*.gem  && find $GEM_DIR -maxdepth 3 -type d -name test -or -name ext -or -name spec -or -name benchmark | xargs -r rm -rfv  && find $GEM_DIR -name "*.so" | xargs -r strip  && dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"  && wget -O /tmp/jemalloc-5.3.0.tar.bz2 https://github.com/jemalloc/jemalloc/releases/download/5.3.0/jemalloc-5.3.0.tar.bz2  && cd /tmp && tar -xjf jemalloc-5.3.0.tar.bz2 --no-same-owner && cd jemalloc-5.3.0/  && (echo "je_cv_madv_free=no" > config.cache) && ./configure -C && make  && mv lib/libjemalloc.so.2 /usr/lib  && apt-get purge -y --auto-remove                   -o APT::AutoRemove::RecommendsImportant=false                   $buildDeps                   '*-dev'  && rm -rf /var/lib/apt/lists/*  && rm -rf /tmp/* /var/tmp/* # buildkit
# Sat, 19 Dec 2026 04:25:31 GMT
RUN groupadd -r fluent && useradd -r -g fluent fluent     && mkdir -p /fluentd/log     && mkdir -p /fluentd/etc /fluentd/plugins     && chown -R fluent /fluentd && chgrp -R fluent /fluentd # buildkit
# Sat, 19 Dec 2026 04:25:31 GMT
COPY fluent.conf /fluentd/etc/ # buildkit
# Sat, 19 Dec 2026 04:25:31 GMT
COPY entrypoint.sh /bin/ # buildkit
# Sat, 19 Dec 2026 04:25:31 GMT
ENV FLUENTD_CONF=fluent.conf
# Sat, 19 Dec 2026 04:25:31 GMT
ENV LD_PRELOAD=/usr/lib/libjemalloc.so.2
# Sat, 19 Dec 2026 04:25:31 GMT
EXPOSE map[24224/tcp:{} 5140/tcp:{}]
# Sat, 19 Dec 2026 04:25:31 GMT
USER fluent
# Sat, 19 Dec 2026 04:25:31 GMT
ENTRYPOINT ["tini" "--" "/bin/entrypoint.sh"]
# Sat, 19 Dec 2026 04:25:31 GMT
CMD ["fluentd"]
```

-	Layers:
	-	`sha256:3d0dabce55fb6fcd7ffd88ac78361d9c054eb1f9df99ca2b138f247463822874`  
		Last Modified: Sat, 19 Dec 2026 01:14:59 GMT  
		Size: 28.1 MB (28096397 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7fd69832e917a4028c8b789bd4817fda7d1b9db958cea4f6816623908cb0964a`  
		Last Modified: Sat, 19 Dec 2026 03:04:14 GMT  
		Size: 1.2 MB (1221416 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c0a1e3339b299ad58261797ee72fc4bfdc37475651a004edd60885a06fe28086`  
		Last Modified: Sat, 19 Dec 2026 03:04:14 GMT  
		Size: 189.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8154ed1c77fe8fc9a5ce52d7d533b0644cb7d0264fdafd52251969c8374ea3a1`  
		Last Modified: Sat, 19 Dec 2026 03:04:15 GMT  
		Size: 38.0 MB (38010928 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:720f5c116841dbedb35ed12b1c18f7dd478a16588538bd6dada504b607dfd722`  
		Last Modified: Sat, 19 Dec 2026 03:04:14 GMT  
		Size: 141.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2eb7e2750429650c9cefb9d57158c37d91c7d1534e96058d72d1bbfd48289496`  
		Last Modified: Sat, 19 Dec 2026 04:26:31 GMT  
		Size: 6.1 MB (6091360 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c4cef9fe8958e966f47a3d8b3b4fa4e40b511648cd08d6beee2fb1e91d5493d8`  
		Last Modified: Sat, 19 Dec 2026 04:26:31 GMT  
		Size: 1.2 KB (1181 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:271c4b8fdb266db2d28e71b031c9f04c2c7bd187b5d7564b06650412da2fbda4`  
		Last Modified: Sat, 19 Dec 2026 04:26:31 GMT  
		Size: 403.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d5ff1c5f75630d1bdfdc68545099601eb0e87b9a64ad2f6f3cb400cabcabd33f`  
		Last Modified: Sat, 19 Dec 2026 04:26:31 GMT  
		Size: 478.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `fluentd:v1.19.4-debian-1.0` - unknown; unknown

```console
$ docker pull fluentd@sha256:f31024192d9165b17c751eca8350e61b9951ebbd0e41aae42f05d774d4b446be
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2326286 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b9c1411b35152f8df17ae85115b043009cabd8cc625fa319819d6f333e03c514`

```dockerfile
```

-	Layers:
	-	`sha256:30fd04e9d6fccbc582da5e06cd24a9f4eb519c0fb49059b2672b990e41f7af59`  
		Last Modified: Sat, 19 Dec 2026 04:26:31 GMT  
		Size: 2.3 MB (2304856 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:88a39ce59fd97414e36aadcb114cd02ebd5a7c72650b4abbc2a43b75e5f4dca1`  
		Last Modified: Sat, 19 Dec 2026 04:26:31 GMT  
		Size: 21.4 KB (21430 bytes)  
		MIME: application/vnd.in-toto+json

### `fluentd:v1.19.4-debian-1.0` - linux; arm variant v7

```console
$ docker pull fluentd@sha256:43f33f480d4b2c5c171fa2e74aca05643a175de13b2d89c60c0c4f981f55a5a3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **71.3 MB (71281870 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ec35a9c25cc5a8135fd54f35724cd095173e2d65bb24a664086e3777d3dccbb2`
-	Entrypoint: `["tini","--","\/bin\/entrypoint.sh"]`
-	Default Command: `["fluentd"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:45:06 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:45:06 GMT
RUN set -eux; 	mkdir -p /usr/local/etc; 	echo 'gem: --no-document' >> /usr/local/etc/gemrc # buildkit
# Sat, 19 Dec 2026 03:54:49 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 03:54:49 GMT
ENV RUBY_VERSION=3.4.13
# Sat, 19 Dec 2026 03:54:49 GMT
ENV RUBY_DOWNLOAD_URL=https://cache.ruby-lang.org/pub/ruby/3.4/ruby-3.4.13.tar.xz
# Sat, 19 Dec 2026 03:54:49 GMT
ENV RUBY_DOWNLOAD_SHA256=6474dff9c02ea685fc44877a4807a27366bf109b176dad182108bb8c96d09589
# Sat, 19 Dec 2026 03:54:49 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		dpkg-dev 		libgdbm-dev 		ruby 		autoconf 		bzip2 		g++ 		gcc 		libbz2-dev 		libffi-dev 		libgdbm-compat-dev 		libglib2.0-dev 		libgmp-dev 		libncurses-dev 		libssl-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		wget 		xz-utils 		zlib1g-dev 	; 		rustArch=; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		'amd64') rustArch='x86_64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/x86_64-unknown-linux-gnu/rustup-init'; rustupSha256='20a06e644b0d9bd2fbdbfd52d42540bdde820ea7df86e92e533c073da0cdd43c' ;; 		'arm64') rustArch='aarch64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/aarch64-unknown-linux-gnu/rustup-init'; rustupSha256='e3853c5a252fca15252d07cb23a1bdd9377a8c6f3efa01531109281ae47f841c' ;; 	esac; 		if [ -n "$rustArch" ]; then 		mkdir -p /tmp/rust; 				wget -O /tmp/rust/rustup-init "$rustupUrl"; 		echo "$rustupSha256 */tmp/rust/rustup-init" | sha256sum --check --strict; 		chmod +x /tmp/rust/rustup-init; 				export RUSTUP_HOME='/tmp/rust/rustup' CARGO_HOME='/tmp/rust/cargo'; 		export PATH="$CARGO_HOME/bin:$PATH"; 		/tmp/rust/rustup-init -y --no-modify-path --profile minimal --default-toolchain '1.91.1' --default-host "$rustArch"; 				rustc --version; 		cargo --version; 	fi; 		wget -O ruby.tar.xz "$RUBY_DOWNLOAD_URL"; 	echo "$RUBY_DOWNLOAD_SHA256 *ruby.tar.xz" | sha256sum --check --strict; 		mkdir -p /usr/src/ruby; 	tar -xJf ruby.tar.xz -C /usr/src/ruby --strip-components=1; 	rm ruby.tar.xz; 		cd /usr/src/ruby; 		autoconf; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	export LDFLAGS='-Wl,-z,relro -Wl,-z,now'; 	./configure 		--build="$gnuArch" 		--disable-install-doc 		--enable-shared 		${rustArch:+--enable-yjit} 	; 	make -j "$(nproc)"; 	make install; 		rm -rf /tmp/rust; 	apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		cd /; 	rm -r /usr/src/ruby; 	if dpkg -l | grep -i ruby; then exit 1; fi; 	[ "$(command -v ruby)" = '/usr/local/bin/ruby' ]; 	ruby --version; 	gem --version; 	bundle --version # buildkit
# Sat, 19 Dec 2026 03:54:49 GMT
ENV GEM_HOME=/usr/local/bundle
# Sat, 19 Dec 2026 03:54:49 GMT
ENV BUNDLE_SILENCE_ROOT_WARNING=1 BUNDLE_APP_CONFIG=/usr/local/bundle
# Sat, 19 Dec 2026 03:54:49 GMT
ENV PATH=/usr/local/bundle/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:54:49 GMT
RUN set -eux; 	mkdir "$GEM_HOME"; 	chmod 1777 "$GEM_HOME" # buildkit
# Sat, 19 Dec 2026 03:54:49 GMT
CMD ["irb"]
# Sat, 19 Dec 2026 04:51:25 GMT
LABEL maintainer=Fluentd developers <fluentd@googlegroups.com>
# Sat, 19 Dec 2026 04:51:25 GMT
LABEL Description=Fluentd docker image Vendor=Fluent Organization Version=1.19.4
# Sat, 19 Dec 2026 04:51:25 GMT
RUN apt-get update  && apt-get install -y --no-install-recommends             ca-certificates tini  && buildDeps="       make gcc g++ libc-dev       wget bzip2 gnupg dirmngr     "  && apt-get install -y --no-install-recommends $buildDeps  && echo 'gem: --no-document' >> /etc/gemrc  && export MAKEFLAGS=-j$(nproc)  && gem install oj -v 3.17.3  && gem install json -v 2.19.9  && gem install rexml -v 3.4.4  && gem install async -v 2.24.0  && gem install async-http -v 0.89.0  && gem install fluentd -v 1.19.4  && unset MAKEFLAGS  && export GEM_DIR=$(ruby -e 'puts Gem.dir')  && echo GEM_DIR=$GEM_DIR  && rm -rf $GEM_DIR/cache/*.gem  && find $GEM_DIR -maxdepth 3 -type d -name test -or -name ext -or -name spec -or -name benchmark | xargs -r rm -rfv  && find $GEM_DIR -name "*.so" | xargs -r strip  && dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"  && wget -O /tmp/jemalloc-5.3.0.tar.bz2 https://github.com/jemalloc/jemalloc/releases/download/5.3.0/jemalloc-5.3.0.tar.bz2  && cd /tmp && tar -xjf jemalloc-5.3.0.tar.bz2 --no-same-owner && cd jemalloc-5.3.0/  && (echo "je_cv_madv_free=no" > config.cache) && ./configure -C && make  && mv lib/libjemalloc.so.2 /usr/lib  && apt-get purge -y --auto-remove                   -o APT::AutoRemove::RecommendsImportant=false                   $buildDeps                   '*-dev'  && rm -rf /var/lib/apt/lists/*  && rm -rf /tmp/* /var/tmp/* # buildkit
# Sat, 19 Dec 2026 04:51:26 GMT
RUN groupadd -r fluent && useradd -r -g fluent fluent     && mkdir -p /fluentd/log     && mkdir -p /fluentd/etc /fluentd/plugins     && chown -R fluent /fluentd && chgrp -R fluent /fluentd # buildkit
# Sat, 19 Dec 2026 04:51:26 GMT
COPY fluent.conf /fluentd/etc/ # buildkit
# Sat, 19 Dec 2026 04:51:26 GMT
COPY entrypoint.sh /bin/ # buildkit
# Sat, 19 Dec 2026 04:51:26 GMT
ENV FLUENTD_CONF=fluent.conf
# Sat, 19 Dec 2026 04:51:26 GMT
ENV LD_PRELOAD=/usr/lib/libjemalloc.so.2
# Sat, 19 Dec 2026 04:51:26 GMT
EXPOSE map[24224/tcp:{} 5140/tcp:{}]
# Sat, 19 Dec 2026 04:51:26 GMT
USER fluent
# Sat, 19 Dec 2026 04:51:26 GMT
ENTRYPOINT ["tini" "--" "/bin/entrypoint.sh"]
# Sat, 19 Dec 2026 04:51:26 GMT
CMD ["fluentd"]
```

-	Layers:
	-	`sha256:67ddc0e63a62f9370b2107407107cd4b1bc90be9db4d27a74cd0283f1beac1d2`  
		Last Modified: Sat, 19 Dec 2026 01:15:40 GMT  
		Size: 26.3 MB (26348740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca88abbcf80d2959f6665ff06d0b248bf08e6971c09ebf84a82a5152e819d919`  
		Last Modified: Sat, 19 Dec 2026 03:48:46 GMT  
		Size: 1.2 MB (1195798 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:75df8a8cd75d7ea87370a29218864955f0cf7693c5f0e68757f457ae02ae3b2b`  
		Last Modified: Sat, 19 Dec 2026 03:48:46 GMT  
		Size: 190.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca51994b66f1e224b359040291bae3635336460cedeee28d496f90d141b96acc`  
		Last Modified: Sat, 19 Dec 2026 03:55:05 GMT  
		Size: 37.9 MB (37877467 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48b65faa48e9ed1597fff3dc9bd8a242c8b6827d1a50ee5f7956e75024ad8355`  
		Last Modified: Sat, 19 Dec 2026 03:55:04 GMT  
		Size: 141.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:13216fc6029546fbec90d9f126bfa0a799cae2af571031972dbc353c6b2da31b`  
		Last Modified: Sat, 19 Dec 2026 04:52:15 GMT  
		Size: 5.9 MB (5857471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e52ca65946428413f4b6ab0b1c1575ccc63ddb7a7e7d67e0f8dd2674dcc4b6ce`  
		Last Modified: Sat, 19 Dec 2026 04:52:15 GMT  
		Size: 1.2 KB (1180 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8466c215408590833df8e89504c4b83b2150b1231b6d8436ffd5b63953645260`  
		Last Modified: Sat, 19 Dec 2026 04:52:15 GMT  
		Size: 406.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bbbaf7083377360ae5186e8a74190711cfe2b245180352c58ef2193f05ec8f21`  
		Last Modified: Sat, 19 Dec 2026 04:52:15 GMT  
		Size: 477.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `fluentd:v1.19.4-debian-1.0` - unknown; unknown

```console
$ docker pull fluentd@sha256:57d4ee97fa478a017098d65fde510269c03136ab1a4aec60a79e4c230623f044
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2323266 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:235be7ffa05779780ca882df24ea3efc79490e2b35bca4d51b057da6e086b8c1`

```dockerfile
```

-	Layers:
	-	`sha256:d39610330260517d28e68978bfaa3cb601029c3fc377a57497b785d3156316cd`  
		Last Modified: Sat, 19 Dec 2026 04:52:14 GMT  
		Size: 2.3 MB (2301836 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ca2fac77351552c104a2ad7acc9affeb816bb49f37e016628759407293465110`  
		Last Modified: Sat, 19 Dec 2026 04:52:14 GMT  
		Size: 21.4 KB (21430 bytes)  
		MIME: application/vnd.in-toto+json

### `fluentd:v1.19.4-debian-1.0` - linux; arm64 variant v8

```console
$ docker pull fluentd@sha256:aa0a60e65f7c6ca3c3218805daa0bf77b2fbacf79bb398f1d16460260dee5403
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **79.9 MB (79879594 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ca5f85efe8f9e8833849a814a82af53e120ecc22117d65ae5641130d2e6eaa12`
-	Entrypoint: `["tini","--","\/bin\/entrypoint.sh"]`
-	Default Command: `["fluentd"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:13:56 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:13:57 GMT
RUN set -eux; 	mkdir -p /usr/local/etc; 	echo 'gem: --no-document' >> /usr/local/etc/gemrc # buildkit
# Sat, 19 Dec 2026 03:16:32 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 03:16:32 GMT
ENV RUBY_VERSION=3.4.13
# Sat, 19 Dec 2026 03:16:32 GMT
ENV RUBY_DOWNLOAD_URL=https://cache.ruby-lang.org/pub/ruby/3.4/ruby-3.4.13.tar.xz
# Sat, 19 Dec 2026 03:16:32 GMT
ENV RUBY_DOWNLOAD_SHA256=6474dff9c02ea685fc44877a4807a27366bf109b176dad182108bb8c96d09589
# Sat, 19 Dec 2026 03:16:32 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		dpkg-dev 		libgdbm-dev 		ruby 		autoconf 		bzip2 		g++ 		gcc 		libbz2-dev 		libffi-dev 		libgdbm-compat-dev 		libglib2.0-dev 		libgmp-dev 		libncurses-dev 		libssl-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		wget 		xz-utils 		zlib1g-dev 	; 		rustArch=; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		'amd64') rustArch='x86_64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/x86_64-unknown-linux-gnu/rustup-init'; rustupSha256='20a06e644b0d9bd2fbdbfd52d42540bdde820ea7df86e92e533c073da0cdd43c' ;; 		'arm64') rustArch='aarch64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/aarch64-unknown-linux-gnu/rustup-init'; rustupSha256='e3853c5a252fca15252d07cb23a1bdd9377a8c6f3efa01531109281ae47f841c' ;; 	esac; 		if [ -n "$rustArch" ]; then 		mkdir -p /tmp/rust; 				wget -O /tmp/rust/rustup-init "$rustupUrl"; 		echo "$rustupSha256 */tmp/rust/rustup-init" | sha256sum --check --strict; 		chmod +x /tmp/rust/rustup-init; 				export RUSTUP_HOME='/tmp/rust/rustup' CARGO_HOME='/tmp/rust/cargo'; 		export PATH="$CARGO_HOME/bin:$PATH"; 		/tmp/rust/rustup-init -y --no-modify-path --profile minimal --default-toolchain '1.91.1' --default-host "$rustArch"; 				rustc --version; 		cargo --version; 	fi; 		wget -O ruby.tar.xz "$RUBY_DOWNLOAD_URL"; 	echo "$RUBY_DOWNLOAD_SHA256 *ruby.tar.xz" | sha256sum --check --strict; 		mkdir -p /usr/src/ruby; 	tar -xJf ruby.tar.xz -C /usr/src/ruby --strip-components=1; 	rm ruby.tar.xz; 		cd /usr/src/ruby; 		autoconf; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	export LDFLAGS='-Wl,-z,relro -Wl,-z,now'; 	./configure 		--build="$gnuArch" 		--disable-install-doc 		--enable-shared 		${rustArch:+--enable-yjit} 	; 	make -j "$(nproc)"; 	make install; 		rm -rf /tmp/rust; 	apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		cd /; 	rm -r /usr/src/ruby; 	if dpkg -l | grep -i ruby; then exit 1; fi; 	[ "$(command -v ruby)" = '/usr/local/bin/ruby' ]; 	ruby --version; 	gem --version; 	bundle --version # buildkit
# Sat, 19 Dec 2026 03:16:32 GMT
ENV GEM_HOME=/usr/local/bundle
# Sat, 19 Dec 2026 03:16:32 GMT
ENV BUNDLE_SILENCE_ROOT_WARNING=1 BUNDLE_APP_CONFIG=/usr/local/bundle
# Sat, 19 Dec 2026 03:16:32 GMT
ENV PATH=/usr/local/bundle/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:16:32 GMT
RUN set -eux; 	mkdir "$GEM_HOME"; 	chmod 1777 "$GEM_HOME" # buildkit
# Sat, 19 Dec 2026 03:16:32 GMT
CMD ["irb"]
# Sat, 19 Dec 2026 04:24:40 GMT
LABEL maintainer=Fluentd developers <fluentd@googlegroups.com>
# Sat, 19 Dec 2026 04:24:40 GMT
LABEL Description=Fluentd docker image Vendor=Fluent Organization Version=1.19.4
# Sat, 19 Dec 2026 04:24:40 GMT
RUN apt-get update  && apt-get install -y --no-install-recommends             ca-certificates tini  && buildDeps="       make gcc g++ libc-dev       wget bzip2 gnupg dirmngr     "  && apt-get install -y --no-install-recommends $buildDeps  && echo 'gem: --no-document' >> /etc/gemrc  && export MAKEFLAGS=-j$(nproc)  && gem install oj -v 3.17.3  && gem install json -v 2.19.9  && gem install rexml -v 3.4.4  && gem install async -v 2.24.0  && gem install async-http -v 0.89.0  && gem install fluentd -v 1.19.4  && unset MAKEFLAGS  && export GEM_DIR=$(ruby -e 'puts Gem.dir')  && echo GEM_DIR=$GEM_DIR  && rm -rf $GEM_DIR/cache/*.gem  && find $GEM_DIR -maxdepth 3 -type d -name test -or -name ext -or -name spec -or -name benchmark | xargs -r rm -rfv  && find $GEM_DIR -name "*.so" | xargs -r strip  && dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"  && wget -O /tmp/jemalloc-5.3.0.tar.bz2 https://github.com/jemalloc/jemalloc/releases/download/5.3.0/jemalloc-5.3.0.tar.bz2  && cd /tmp && tar -xjf jemalloc-5.3.0.tar.bz2 --no-same-owner && cd jemalloc-5.3.0/  && (echo "je_cv_madv_free=no" > config.cache) && ./configure -C && make  && mv lib/libjemalloc.so.2 /usr/lib  && apt-get purge -y --auto-remove                   -o APT::AutoRemove::RecommendsImportant=false                   $buildDeps                   '*-dev'  && rm -rf /var/lib/apt/lists/*  && rm -rf /tmp/* /var/tmp/* # buildkit
# Sat, 19 Dec 2026 04:24:40 GMT
RUN groupadd -r fluent && useradd -r -g fluent fluent     && mkdir -p /fluentd/log     && mkdir -p /fluentd/etc /fluentd/plugins     && chown -R fluent /fluentd && chgrp -R fluent /fluentd # buildkit
# Sat, 19 Dec 2026 04:24:40 GMT
COPY fluent.conf /fluentd/etc/ # buildkit
# Sat, 19 Dec 2026 04:24:40 GMT
COPY entrypoint.sh /bin/ # buildkit
# Sat, 19 Dec 2026 04:24:40 GMT
ENV FLUENTD_CONF=fluent.conf
# Sat, 19 Dec 2026 04:24:40 GMT
ENV LD_PRELOAD=/usr/lib/libjemalloc.so.2
# Sat, 19 Dec 2026 04:24:40 GMT
EXPOSE map[24224/tcp:{} 5140/tcp:{}]
# Sat, 19 Dec 2026 04:24:40 GMT
USER fluent
# Sat, 19 Dec 2026 04:24:40 GMT
ENTRYPOINT ["tini" "--" "/bin/entrypoint.sh"]
# Sat, 19 Dec 2026 04:24:40 GMT
CMD ["fluentd"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd6161d2d42b1ef503bc15bec6106b635da3a51fcc6025f7f40ef700f1440172`  
		Last Modified: Sat, 19 Dec 2026 03:16:47 GMT  
		Size: 1.2 MB (1219365 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:495ed3a43a57fe685c05956daec4cca578b88b2ef3178317d7af83b19e0be0bb`  
		Last Modified: Sat, 19 Dec 2026 03:16:47 GMT  
		Size: 190.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6cfdf7b922c7b4987d2f3287d0e7d3bb6576200fa958a3953729b0381894ad6c`  
		Last Modified: Sat, 19 Dec 2026 03:16:48 GMT  
		Size: 42.2 MB (42191427 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a07c9e73b92e0b4bc57b19e1d269d909dc67119596009e9b6f11f09fa19735fd`  
		Last Modified: Sat, 19 Dec 2026 03:16:47 GMT  
		Size: 144.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6fbc23fc68c60989b66cde0b483529342dbd59e0bf65df0eeb1dbd82d27a9bcc`  
		Last Modified: Sat, 19 Dec 2026 04:25:28 GMT  
		Size: 6.2 MB (6182121 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f40d00539d4bd35f3ebb30d5bf4061b8996cdebb4834c4426265465ff25123a`  
		Last Modified: Sat, 19 Dec 2026 04:25:28 GMT  
		Size: 1.2 KB (1180 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e349d5320173e8eae31cb3ca1cbb681cbe10faa2e10eeb513da939a9c60561f`  
		Last Modified: Sat, 19 Dec 2026 04:25:28 GMT  
		Size: 402.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f4bac2fb1a0d169692143cc51a94eedb5822463e8083f0bc31a1f9bebf831d5a`  
		Last Modified: Sat, 19 Dec 2026 04:25:28 GMT  
		Size: 474.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `fluentd:v1.19.4-debian-1.0` - unknown; unknown

```console
$ docker pull fluentd@sha256:d2e92309bb5d7dfc9a5f6b61928372d785b7716f73a416db963528cfbe2b35b4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2322176 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3845d7591bc4f3decee6c49894c6035cf25fcc15c6e7b9cce80cef00f1f1da99`

```dockerfile
```

-	Layers:
	-	`sha256:2e35eb1f539d895c5e2eac42948c0e2270dbe5e4404ee96da794bfc47843cbfd`  
		Last Modified: Sat, 19 Dec 2026 04:25:28 GMT  
		Size: 2.3 MB (2300716 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:64d41ff09ba821fdbcb8b506814817fd4178fe3d20856b6f899a0f076823fb16`  
		Last Modified: Sat, 19 Dec 2026 04:25:28 GMT  
		Size: 21.5 KB (21460 bytes)  
		MIME: application/vnd.in-toto+json

### `fluentd:v1.19.4-debian-1.0` - linux; 386

```console
$ docker pull fluentd@sha256:2fe8e8cd64ff80aeee322bf1d670394c205ca0da3ffee84845c9e8569793e1b8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **76.6 MB (76636663 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:34f85e950a0a112a5706c340656cd06ba57765c1e12b0cd9c7baa48f79d8df1d`
-	Entrypoint: `["tini","--","\/bin\/entrypoint.sh"]`
-	Default Command: `["fluentd"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:03:22 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:03:22 GMT
RUN set -eux; 	mkdir -p /usr/local/etc; 	echo 'gem: --no-document' >> /usr/local/etc/gemrc # buildkit
# Sat, 19 Dec 2026 03:08:47 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 03:08:47 GMT
ENV RUBY_VERSION=3.4.13
# Sat, 19 Dec 2026 03:08:47 GMT
ENV RUBY_DOWNLOAD_URL=https://cache.ruby-lang.org/pub/ruby/3.4/ruby-3.4.13.tar.xz
# Sat, 19 Dec 2026 03:08:47 GMT
ENV RUBY_DOWNLOAD_SHA256=6474dff9c02ea685fc44877a4807a27366bf109b176dad182108bb8c96d09589
# Sat, 19 Dec 2026 03:08:47 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		dpkg-dev 		libgdbm-dev 		ruby 		autoconf 		bzip2 		g++ 		gcc 		libbz2-dev 		libffi-dev 		libgdbm-compat-dev 		libglib2.0-dev 		libgmp-dev 		libncurses-dev 		libssl-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		wget 		xz-utils 		zlib1g-dev 	; 		rustArch=; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		'amd64') rustArch='x86_64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/x86_64-unknown-linux-gnu/rustup-init'; rustupSha256='20a06e644b0d9bd2fbdbfd52d42540bdde820ea7df86e92e533c073da0cdd43c' ;; 		'arm64') rustArch='aarch64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/aarch64-unknown-linux-gnu/rustup-init'; rustupSha256='e3853c5a252fca15252d07cb23a1bdd9377a8c6f3efa01531109281ae47f841c' ;; 	esac; 		if [ -n "$rustArch" ]; then 		mkdir -p /tmp/rust; 				wget -O /tmp/rust/rustup-init "$rustupUrl"; 		echo "$rustupSha256 */tmp/rust/rustup-init" | sha256sum --check --strict; 		chmod +x /tmp/rust/rustup-init; 				export RUSTUP_HOME='/tmp/rust/rustup' CARGO_HOME='/tmp/rust/cargo'; 		export PATH="$CARGO_HOME/bin:$PATH"; 		/tmp/rust/rustup-init -y --no-modify-path --profile minimal --default-toolchain '1.91.1' --default-host "$rustArch"; 				rustc --version; 		cargo --version; 	fi; 		wget -O ruby.tar.xz "$RUBY_DOWNLOAD_URL"; 	echo "$RUBY_DOWNLOAD_SHA256 *ruby.tar.xz" | sha256sum --check --strict; 		mkdir -p /usr/src/ruby; 	tar -xJf ruby.tar.xz -C /usr/src/ruby --strip-components=1; 	rm ruby.tar.xz; 		cd /usr/src/ruby; 		autoconf; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	export LDFLAGS='-Wl,-z,relro -Wl,-z,now'; 	./configure 		--build="$gnuArch" 		--disable-install-doc 		--enable-shared 		${rustArch:+--enable-yjit} 	; 	make -j "$(nproc)"; 	make install; 		rm -rf /tmp/rust; 	apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		cd /; 	rm -r /usr/src/ruby; 	if dpkg -l | grep -i ruby; then exit 1; fi; 	[ "$(command -v ruby)" = '/usr/local/bin/ruby' ]; 	ruby --version; 	gem --version; 	bundle --version # buildkit
# Sat, 19 Dec 2026 03:08:47 GMT
ENV GEM_HOME=/usr/local/bundle
# Sat, 19 Dec 2026 03:08:47 GMT
ENV BUNDLE_SILENCE_ROOT_WARNING=1 BUNDLE_APP_CONFIG=/usr/local/bundle
# Sat, 19 Dec 2026 03:08:47 GMT
ENV PATH=/usr/local/bundle/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:08:47 GMT
RUN set -eux; 	mkdir "$GEM_HOME"; 	chmod 1777 "$GEM_HOME" # buildkit
# Sat, 19 Dec 2026 03:08:47 GMT
CMD ["irb"]
# Sat, 19 Dec 2026 03:44:48 GMT
LABEL maintainer=Fluentd developers <fluentd@googlegroups.com>
# Sat, 19 Dec 2026 03:44:48 GMT
LABEL Description=Fluentd docker image Vendor=Fluent Organization Version=1.19.4
# Sat, 19 Dec 2026 03:44:48 GMT
RUN apt-get update  && apt-get install -y --no-install-recommends             ca-certificates tini  && buildDeps="       make gcc g++ libc-dev       wget bzip2 gnupg dirmngr     "  && apt-get install -y --no-install-recommends $buildDeps  && echo 'gem: --no-document' >> /etc/gemrc  && export MAKEFLAGS=-j$(nproc)  && gem install oj -v 3.17.3  && gem install json -v 2.19.9  && gem install rexml -v 3.4.4  && gem install async -v 2.24.0  && gem install async-http -v 0.89.0  && gem install fluentd -v 1.19.4  && unset MAKEFLAGS  && export GEM_DIR=$(ruby -e 'puts Gem.dir')  && echo GEM_DIR=$GEM_DIR  && rm -rf $GEM_DIR/cache/*.gem  && find $GEM_DIR -maxdepth 3 -type d -name test -or -name ext -or -name spec -or -name benchmark | xargs -r rm -rfv  && find $GEM_DIR -name "*.so" | xargs -r strip  && dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"  && wget -O /tmp/jemalloc-5.3.0.tar.bz2 https://github.com/jemalloc/jemalloc/releases/download/5.3.0/jemalloc-5.3.0.tar.bz2  && cd /tmp && tar -xjf jemalloc-5.3.0.tar.bz2 --no-same-owner && cd jemalloc-5.3.0/  && (echo "je_cv_madv_free=no" > config.cache) && ./configure -C && make  && mv lib/libjemalloc.so.2 /usr/lib  && apt-get purge -y --auto-remove                   -o APT::AutoRemove::RecommendsImportant=false                   $buildDeps                   '*-dev'  && rm -rf /var/lib/apt/lists/*  && rm -rf /tmp/* /var/tmp/* # buildkit
# Sat, 19 Dec 2026 03:44:48 GMT
RUN groupadd -r fluent && useradd -r -g fluent fluent     && mkdir -p /fluentd/log     && mkdir -p /fluentd/etc /fluentd/plugins     && chown -R fluent /fluentd && chgrp -R fluent /fluentd # buildkit
# Sat, 19 Dec 2026 03:44:48 GMT
COPY fluent.conf /fluentd/etc/ # buildkit
# Sat, 19 Dec 2026 03:44:48 GMT
COPY entrypoint.sh /bin/ # buildkit
# Sat, 19 Dec 2026 03:44:48 GMT
ENV FLUENTD_CONF=fluent.conf
# Sat, 19 Dec 2026 03:44:48 GMT
ENV LD_PRELOAD=/usr/lib/libjemalloc.so.2
# Sat, 19 Dec 2026 03:44:48 GMT
EXPOSE map[24224/tcp:{} 5140/tcp:{}]
# Sat, 19 Dec 2026 03:44:48 GMT
USER fluent
# Sat, 19 Dec 2026 03:44:48 GMT
ENTRYPOINT ["tini" "--" "/bin/entrypoint.sh"]
# Sat, 19 Dec 2026 03:44:48 GMT
CMD ["fluentd"]
```

-	Layers:
	-	`sha256:fa3b425bceec8c30f26c22d8a5db7c56ee56338a3482a586601cac5c53df26c6`  
		Last Modified: Sat, 19 Dec 2026 01:16:48 GMT  
		Size: 31.4 MB (31445065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a6fdf82d6fecbfab8b9ff1a6dcca38d267ef39b011be00dadedd86e5b244a7f3`  
		Last Modified: Sat, 19 Dec 2026 03:06:09 GMT  
		Size: 1.2 MB (1245332 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:542f1fcb787824c0eb1fcca3579f80e5bcc4f81aac9f1660fd7c6c0dd3826740`  
		Last Modified: Sat, 19 Dec 2026 03:06:09 GMT  
		Size: 190.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a968658bfd5e76fd8df337ebf9ee41b0e2eb6cbee348dd1eb94c84015252845`  
		Last Modified: Sat, 19 Dec 2026 03:09:01 GMT  
		Size: 37.8 MB (37766809 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ebb888bb68b12c12720346532068ec1d4cad90979fb199d3b343cabbc0633006`  
		Last Modified: Sat, 19 Dec 2026 03:09:00 GMT  
		Size: 143.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f40ed24c1b34d72cb1e60fafc922b6dc9106f4130acbd862fffa56c9a09a596`  
		Last Modified: Sat, 19 Dec 2026 03:45:53 GMT  
		Size: 6.2 MB (6177066 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f83a1951e29703c2f1165dd859e3981c1e8b3c72511de76d1fc4bc0409050c83`  
		Last Modified: Sat, 19 Dec 2026 03:45:52 GMT  
		Size: 1.2 KB (1179 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1f3e65b27305b907ce82aee15eae836af18fcc1d022da4a2066fe583d009d1fb`  
		Last Modified: Sat, 19 Dec 2026 03:45:52 GMT  
		Size: 403.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ec0e62a7cb7879068dc312b3d079a58d3a7b7c456aedbe2f389dce37b848bfda`  
		Last Modified: Sat, 19 Dec 2026 03:45:52 GMT  
		Size: 476.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `fluentd:v1.19.4-debian-1.0` - unknown; unknown

```console
$ docker pull fluentd@sha256:303783cc15eab9caabb8b05cee7dbdddf8b786f7710b3a648365f1334b9272e7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2318818 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4f3c8d40980b11ce8482156263b6a733d93d3210eaa2f6183dd7094f11d95f2e`

```dockerfile
```

-	Layers:
	-	`sha256:cde534796d480aebb8ec22e84bb38b1fc59e9b0af543d78715782d4d478b3517`  
		Last Modified: Sat, 19 Dec 2026 03:45:52 GMT  
		Size: 2.3 MB (2297528 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f4925ee06d1586bebb24790f2ddc8a1bf61951568c2d8ebf5def83620a7ca475`  
		Last Modified: Sat, 19 Dec 2026 03:45:52 GMT  
		Size: 21.3 KB (21290 bytes)  
		MIME: application/vnd.in-toto+json

### `fluentd:v1.19.4-debian-1.0` - linux; ppc64le

```console
$ docker pull fluentd@sha256:ddab96d4b0964b8e07a8a06292c3f9877e396fae1f01461a02088f8837ba3fe5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **81.4 MB (81380792 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:10446fb1646a68c230c2fe59ec53029401ae96968e033435093324066f5fa213`
-	Entrypoint: `["tini","--","\/bin\/entrypoint.sh"]`
-	Default Command: `["fluentd"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 09:17:34 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 09:17:34 GMT
RUN set -eux; 	mkdir -p /usr/local/etc; 	echo 'gem: --no-document' >> /usr/local/etc/gemrc # buildkit
# Sat, 19 Dec 2026 09:40:02 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 09:40:02 GMT
ENV RUBY_VERSION=3.4.13
# Sat, 19 Dec 2026 09:40:02 GMT
ENV RUBY_DOWNLOAD_URL=https://cache.ruby-lang.org/pub/ruby/3.4/ruby-3.4.13.tar.xz
# Sat, 19 Dec 2026 09:40:02 GMT
ENV RUBY_DOWNLOAD_SHA256=6474dff9c02ea685fc44877a4807a27366bf109b176dad182108bb8c96d09589
# Sat, 19 Dec 2026 09:40:02 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		dpkg-dev 		libgdbm-dev 		ruby 		autoconf 		bzip2 		g++ 		gcc 		libbz2-dev 		libffi-dev 		libgdbm-compat-dev 		libglib2.0-dev 		libgmp-dev 		libncurses-dev 		libssl-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		wget 		xz-utils 		zlib1g-dev 	; 		rustArch=; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		'amd64') rustArch='x86_64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/x86_64-unknown-linux-gnu/rustup-init'; rustupSha256='20a06e644b0d9bd2fbdbfd52d42540bdde820ea7df86e92e533c073da0cdd43c' ;; 		'arm64') rustArch='aarch64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/aarch64-unknown-linux-gnu/rustup-init'; rustupSha256='e3853c5a252fca15252d07cb23a1bdd9377a8c6f3efa01531109281ae47f841c' ;; 	esac; 		if [ -n "$rustArch" ]; then 		mkdir -p /tmp/rust; 				wget -O /tmp/rust/rustup-init "$rustupUrl"; 		echo "$rustupSha256 */tmp/rust/rustup-init" | sha256sum --check --strict; 		chmod +x /tmp/rust/rustup-init; 				export RUSTUP_HOME='/tmp/rust/rustup' CARGO_HOME='/tmp/rust/cargo'; 		export PATH="$CARGO_HOME/bin:$PATH"; 		/tmp/rust/rustup-init -y --no-modify-path --profile minimal --default-toolchain '1.91.1' --default-host "$rustArch"; 				rustc --version; 		cargo --version; 	fi; 		wget -O ruby.tar.xz "$RUBY_DOWNLOAD_URL"; 	echo "$RUBY_DOWNLOAD_SHA256 *ruby.tar.xz" | sha256sum --check --strict; 		mkdir -p /usr/src/ruby; 	tar -xJf ruby.tar.xz -C /usr/src/ruby --strip-components=1; 	rm ruby.tar.xz; 		cd /usr/src/ruby; 		autoconf; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	export LDFLAGS='-Wl,-z,relro -Wl,-z,now'; 	./configure 		--build="$gnuArch" 		--disable-install-doc 		--enable-shared 		${rustArch:+--enable-yjit} 	; 	make -j "$(nproc)"; 	make install; 		rm -rf /tmp/rust; 	apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		cd /; 	rm -r /usr/src/ruby; 	if dpkg -l | grep -i ruby; then exit 1; fi; 	[ "$(command -v ruby)" = '/usr/local/bin/ruby' ]; 	ruby --version; 	gem --version; 	bundle --version # buildkit
# Sat, 19 Dec 2026 09:40:02 GMT
ENV GEM_HOME=/usr/local/bundle
# Sat, 19 Dec 2026 09:40:02 GMT
ENV BUNDLE_SILENCE_ROOT_WARNING=1 BUNDLE_APP_CONFIG=/usr/local/bundle
# Sat, 19 Dec 2026 09:40:02 GMT
ENV PATH=/usr/local/bundle/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 09:40:03 GMT
RUN set -eux; 	mkdir "$GEM_HOME"; 	chmod 1777 "$GEM_HOME" # buildkit
# Sat, 19 Dec 2026 09:40:03 GMT
CMD ["irb"]
# Sat, 19 Dec 2026 14:29:25 GMT
LABEL maintainer=Fluentd developers <fluentd@googlegroups.com>
# Sat, 19 Dec 2026 14:29:25 GMT
LABEL Description=Fluentd docker image Vendor=Fluent Organization Version=1.19.4
# Sat, 19 Dec 2026 14:29:25 GMT
RUN apt-get update  && apt-get install -y --no-install-recommends             ca-certificates tini  && buildDeps="       make gcc g++ libc-dev       wget bzip2 gnupg dirmngr     "  && apt-get install -y --no-install-recommends $buildDeps  && echo 'gem: --no-document' >> /etc/gemrc  && export MAKEFLAGS=-j$(nproc)  && gem install oj -v 3.17.3  && gem install json -v 2.19.9  && gem install rexml -v 3.4.4  && gem install async -v 2.24.0  && gem install async-http -v 0.89.0  && gem install fluentd -v 1.19.4  && unset MAKEFLAGS  && export GEM_DIR=$(ruby -e 'puts Gem.dir')  && echo GEM_DIR=$GEM_DIR  && rm -rf $GEM_DIR/cache/*.gem  && find $GEM_DIR -maxdepth 3 -type d -name test -or -name ext -or -name spec -or -name benchmark | xargs -r rm -rfv  && find $GEM_DIR -name "*.so" | xargs -r strip  && dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"  && wget -O /tmp/jemalloc-5.3.0.tar.bz2 https://github.com/jemalloc/jemalloc/releases/download/5.3.0/jemalloc-5.3.0.tar.bz2  && cd /tmp && tar -xjf jemalloc-5.3.0.tar.bz2 --no-same-owner && cd jemalloc-5.3.0/  && (echo "je_cv_madv_free=no" > config.cache) && ./configure -C && make  && mv lib/libjemalloc.so.2 /usr/lib  && apt-get purge -y --auto-remove                   -o APT::AutoRemove::RecommendsImportant=false                   $buildDeps                   '*-dev'  && rm -rf /var/lib/apt/lists/*  && rm -rf /tmp/* /var/tmp/* # buildkit
# Sat, 19 Dec 2026 14:29:26 GMT
RUN groupadd -r fluent && useradd -r -g fluent fluent     && mkdir -p /fluentd/log     && mkdir -p /fluentd/etc /fluentd/plugins     && chown -R fluent /fluentd && chgrp -R fluent /fluentd # buildkit
# Sat, 19 Dec 2026 14:29:26 GMT
COPY fluent.conf /fluentd/etc/ # buildkit
# Sat, 19 Dec 2026 14:29:26 GMT
COPY entrypoint.sh /bin/ # buildkit
# Sat, 19 Dec 2026 14:29:26 GMT
ENV FLUENTD_CONF=fluent.conf
# Sat, 19 Dec 2026 14:29:26 GMT
ENV LD_PRELOAD=/usr/lib/libjemalloc.so.2
# Sat, 19 Dec 2026 14:29:26 GMT
EXPOSE map[24224/tcp:{} 5140/tcp:{}]
# Sat, 19 Dec 2026 14:29:26 GMT
USER fluent
# Sat, 19 Dec 2026 14:29:26 GMT
ENTRYPOINT ["tini" "--" "/bin/entrypoint.sh"]
# Sat, 19 Dec 2026 14:29:26 GMT
CMD ["fluentd"]
```

-	Layers:
	-	`sha256:a00ffc9f1441bd3e97b65fb4fe3c14a6963af981adf5b5b920791a131eb2384a`  
		Last Modified: Sat, 19 Dec 2026 01:18:24 GMT  
		Size: 33.7 MB (33738339 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c360fd6cb1ef1712abe90a360c12f932440bd289b36daca38ce3a0d09ba8a320`  
		Last Modified: Sat, 19 Dec 2026 09:23:22 GMT  
		Size: 1.3 MB (1268082 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7a8cc93959937592eeb97c71daa648caced1a043307fe053dd818b06e7802f65`  
		Last Modified: Sat, 19 Dec 2026 09:23:22 GMT  
		Size: 190.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d6d919e52dc46355fc8997539bf8220ecec84a7ce202ea28a78422427f32c0b`  
		Last Modified: Sat, 19 Dec 2026 09:40:32 GMT  
		Size: 39.6 MB (39648193 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2df9b58165515d9319a6953640f97d696da04b23cc0db36a2046bf3fd20d2c9e`  
		Last Modified: Sat, 19 Dec 2026 09:40:31 GMT  
		Size: 142.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:711e473543fb306a377e89547e4e7e5f657ca1b992cc574079d1c3356edbb32a`  
		Last Modified: Sat, 19 Dec 2026 14:30:57 GMT  
		Size: 6.7 MB (6723786 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9abf660bd95c78e8dcd78cfc7f0e083113f25d8c82f64702dc1f0d0f5675ad50`  
		Last Modified: Sat, 19 Dec 2026 14:30:57 GMT  
		Size: 1.2 KB (1177 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3701622acd4858446305d7f73ee370ad9a11a4b3a264d1cd1005bc4fb0143199`  
		Last Modified: Sat, 19 Dec 2026 14:30:57 GMT  
		Size: 405.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6f6f328397a9586365a7754b907b7b713a6011b90b3fe61de22d72d4deff0796`  
		Last Modified: Sat, 19 Dec 2026 14:30:57 GMT  
		Size: 478.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `fluentd:v1.19.4-debian-1.0` - unknown; unknown

```console
$ docker pull fluentd@sha256:31624cc5f468826b9b0ac5088744348b77eff7ab9a50fc243556a4101bf5eb73
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2325508 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7a241e32e078c816acc4eb7232a3c6bce396b93fd0de6cf4bbc70b629e065209`

```dockerfile
```

-	Layers:
	-	`sha256:29b480990231b8532e3ba9a8366595ffaa96852732db6f9dde8fced0560a2863`  
		Last Modified: Sat, 19 Dec 2026 14:30:57 GMT  
		Size: 2.3 MB (2304127 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0a91acb725517b35662c4b6c8e4ec0bd635205b11f037aadd9754db4a68bdf21`  
		Last Modified: Sat, 19 Dec 2026 14:30:57 GMT  
		Size: 21.4 KB (21381 bytes)  
		MIME: application/vnd.in-toto+json

### `fluentd:v1.19.4-debian-1.0` - linux; s390x

```console
$ docker pull fluentd@sha256:fc20a2a1074c44a4445bd5b0da3e7ef88f11118310b1fbb443abb721b107ecdc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **77.1 MB (77138613 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:87edb08ff8e56ac41f7cfac620332e74cd46e8683f8105282a8ce696fd445311`
-	Entrypoint: `["tini","--","\/bin\/entrypoint.sh"]`
-	Default Command: `["fluentd"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:59:11 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:59:11 GMT
RUN set -eux; 	mkdir -p /usr/local/etc; 	echo 'gem: --no-document' >> /usr/local/etc/gemrc # buildkit
# Sat, 19 Dec 2026 04:10:35 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 04:10:35 GMT
ENV RUBY_VERSION=3.4.13
# Sat, 19 Dec 2026 04:10:35 GMT
ENV RUBY_DOWNLOAD_URL=https://cache.ruby-lang.org/pub/ruby/3.4/ruby-3.4.13.tar.xz
# Sat, 19 Dec 2026 04:10:35 GMT
ENV RUBY_DOWNLOAD_SHA256=6474dff9c02ea685fc44877a4807a27366bf109b176dad182108bb8c96d09589
# Sat, 19 Dec 2026 04:10:35 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		dpkg-dev 		libgdbm-dev 		ruby 		autoconf 		bzip2 		g++ 		gcc 		libbz2-dev 		libffi-dev 		libgdbm-compat-dev 		libglib2.0-dev 		libgmp-dev 		libncurses-dev 		libssl-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		wget 		xz-utils 		zlib1g-dev 	; 		rustArch=; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		'amd64') rustArch='x86_64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/x86_64-unknown-linux-gnu/rustup-init'; rustupSha256='20a06e644b0d9bd2fbdbfd52d42540bdde820ea7df86e92e533c073da0cdd43c' ;; 		'arm64') rustArch='aarch64-unknown-linux-gnu'; rustupUrl='https://static.rust-lang.org/rustup/archive/1.28.2/aarch64-unknown-linux-gnu/rustup-init'; rustupSha256='e3853c5a252fca15252d07cb23a1bdd9377a8c6f3efa01531109281ae47f841c' ;; 	esac; 		if [ -n "$rustArch" ]; then 		mkdir -p /tmp/rust; 				wget -O /tmp/rust/rustup-init "$rustupUrl"; 		echo "$rustupSha256 */tmp/rust/rustup-init" | sha256sum --check --strict; 		chmod +x /tmp/rust/rustup-init; 				export RUSTUP_HOME='/tmp/rust/rustup' CARGO_HOME='/tmp/rust/cargo'; 		export PATH="$CARGO_HOME/bin:$PATH"; 		/tmp/rust/rustup-init -y --no-modify-path --profile minimal --default-toolchain '1.91.1' --default-host "$rustArch"; 				rustc --version; 		cargo --version; 	fi; 		wget -O ruby.tar.xz "$RUBY_DOWNLOAD_URL"; 	echo "$RUBY_DOWNLOAD_SHA256 *ruby.tar.xz" | sha256sum --check --strict; 		mkdir -p /usr/src/ruby; 	tar -xJf ruby.tar.xz -C /usr/src/ruby --strip-components=1; 	rm ruby.tar.xz; 		cd /usr/src/ruby; 		autoconf; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	export LDFLAGS='-Wl,-z,relro -Wl,-z,now'; 	./configure 		--build="$gnuArch" 		--disable-install-doc 		--enable-shared 		${rustArch:+--enable-yjit} 	; 	make -j "$(nproc)"; 	make install; 		rm -rf /tmp/rust; 	apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		cd /; 	rm -r /usr/src/ruby; 	if dpkg -l | grep -i ruby; then exit 1; fi; 	[ "$(command -v ruby)" = '/usr/local/bin/ruby' ]; 	ruby --version; 	gem --version; 	bundle --version # buildkit
# Sat, 19 Dec 2026 04:10:35 GMT
ENV GEM_HOME=/usr/local/bundle
# Sat, 19 Dec 2026 04:10:35 GMT
ENV BUNDLE_SILENCE_ROOT_WARNING=1 BUNDLE_APP_CONFIG=/usr/local/bundle
# Sat, 19 Dec 2026 04:10:35 GMT
ENV PATH=/usr/local/bundle/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 04:10:35 GMT
RUN set -eux; 	mkdir "$GEM_HOME"; 	chmod 1777 "$GEM_HOME" # buildkit
# Sat, 19 Dec 2026 04:10:35 GMT
CMD ["irb"]
# Sat, 19 Dec 2026 05:17:24 GMT
LABEL maintainer=Fluentd developers <fluentd@googlegroups.com>
# Sat, 19 Dec 2026 05:17:24 GMT
LABEL Description=Fluentd docker image Vendor=Fluent Organization Version=1.19.4
# Sat, 19 Dec 2026 05:17:24 GMT
RUN apt-get update  && apt-get install -y --no-install-recommends             ca-certificates tini  && buildDeps="       make gcc g++ libc-dev       wget bzip2 gnupg dirmngr     "  && apt-get install -y --no-install-recommends $buildDeps  && echo 'gem: --no-document' >> /etc/gemrc  && export MAKEFLAGS=-j$(nproc)  && gem install oj -v 3.17.3  && gem install json -v 2.19.9  && gem install rexml -v 3.4.4  && gem install async -v 2.24.0  && gem install async-http -v 0.89.0  && gem install fluentd -v 1.19.4  && unset MAKEFLAGS  && export GEM_DIR=$(ruby -e 'puts Gem.dir')  && echo GEM_DIR=$GEM_DIR  && rm -rf $GEM_DIR/cache/*.gem  && find $GEM_DIR -maxdepth 3 -type d -name test -or -name ext -or -name spec -or -name benchmark | xargs -r rm -rfv  && find $GEM_DIR -name "*.so" | xargs -r strip  && dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"  && wget -O /tmp/jemalloc-5.3.0.tar.bz2 https://github.com/jemalloc/jemalloc/releases/download/5.3.0/jemalloc-5.3.0.tar.bz2  && cd /tmp && tar -xjf jemalloc-5.3.0.tar.bz2 --no-same-owner && cd jemalloc-5.3.0/  && (echo "je_cv_madv_free=no" > config.cache) && ./configure -C && make  && mv lib/libjemalloc.so.2 /usr/lib  && apt-get purge -y --auto-remove                   -o APT::AutoRemove::RecommendsImportant=false                   $buildDeps                   '*-dev'  && rm -rf /var/lib/apt/lists/*  && rm -rf /tmp/* /var/tmp/* # buildkit
# Sat, 19 Dec 2026 05:17:24 GMT
RUN groupadd -r fluent && useradd -r -g fluent fluent     && mkdir -p /fluentd/log     && mkdir -p /fluentd/etc /fluentd/plugins     && chown -R fluent /fluentd && chgrp -R fluent /fluentd # buildkit
# Sat, 19 Dec 2026 05:17:25 GMT
COPY fluent.conf /fluentd/etc/ # buildkit
# Sat, 19 Dec 2026 05:17:25 GMT
COPY entrypoint.sh /bin/ # buildkit
# Sat, 19 Dec 2026 05:17:25 GMT
ENV FLUENTD_CONF=fluent.conf
# Sat, 19 Dec 2026 05:17:25 GMT
ENV LD_PRELOAD=/usr/lib/libjemalloc.so.2
# Sat, 19 Dec 2026 05:17:25 GMT
EXPOSE map[24224/tcp:{} 5140/tcp:{}]
# Sat, 19 Dec 2026 05:17:25 GMT
USER fluent
# Sat, 19 Dec 2026 05:17:25 GMT
ENTRYPOINT ["tini" "--" "/bin/entrypoint.sh"]
# Sat, 19 Dec 2026 05:17:25 GMT
CMD ["fluentd"]
```

-	Layers:
	-	`sha256:f125d8b13baf3a55a16153639c3289f9c3c054b56d62c9ffad887c39f55b6ce5`  
		Last Modified: Sat, 19 Dec 2026 01:16:26 GMT  
		Size: 30.0 MB (29994235 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20fe27accf04934750e006a3cd4faf936631a1f9b3958aacee6a648a0adf35b7`  
		Last Modified: Sat, 19 Dec 2026 04:03:02 GMT  
		Size: 1.3 MB (1251345 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2abd87554b452adda0c13228a4d03329067a19ca5999820b04b5cb398fef2079`  
		Last Modified: Sat, 19 Dec 2026 04:03:02 GMT  
		Size: 188.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba14998c2edade98a14703a983eb82a2abdcdd4f2ac941fdbfc2ac1c9b1602ad`  
		Last Modified: Sat, 19 Dec 2026 04:10:59 GMT  
		Size: 39.3 MB (39322273 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9d2f219cc7da7c97a23676ae0779609158284379af0ce4bfd1d206ffa2f3755`  
		Last Modified: Sat, 19 Dec 2026 04:10:58 GMT  
		Size: 143.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:95519e2e587d83e5714e224528277acb579cc1a81e0fffbf280c60788649f669`  
		Last Modified: Sat, 19 Dec 2026 05:18:14 GMT  
		Size: 6.6 MB (6568367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:63a2ec46f66931bbaa39947d7c9d3a7c38446d0d3059be0ed835caa0eaf68940`  
		Last Modified: Sat, 19 Dec 2026 05:18:13 GMT  
		Size: 1.2 KB (1181 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e0cff2f54868a76a82ab5f1d2aa52d842f9810c47028a16aedea492bd0de2b7`  
		Last Modified: Sat, 19 Dec 2026 05:18:13 GMT  
		Size: 404.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9a4de27e72d9a070978f01b1e28a958b1e90081f86a06bbda875bc54333f047f`  
		Last Modified: Sat, 19 Dec 2026 05:18:13 GMT  
		Size: 477.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `fluentd:v1.19.4-debian-1.0` - unknown; unknown

```console
$ docker pull fluentd@sha256:2f70e680e94f976354842c5fef59ba683120f7303696a26e36691de0ef3637f0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2323198 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ea707045c71e84b1fda2665a5b36a688359168f9949583c8435daf080593b1aa`

```dockerfile
```

-	Layers:
	-	`sha256:107dbe673695a85feeb5f5471b8f4b227d0d7d2259cfe718f9faa4e2b742e46c`  
		Last Modified: Sat, 19 Dec 2026 05:18:13 GMT  
		Size: 2.3 MB (2301869 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:21b78bf3b3223fea5f12fd1d9975ca3775f6b05b717c57ce029f02a6b9e5ab1c`  
		Last Modified: Sat, 19 Dec 2026 05:18:13 GMT  
		Size: 21.3 KB (21329 bytes)  
		MIME: application/vnd.in-toto+json
