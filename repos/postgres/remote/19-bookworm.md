## `postgres:19-bookworm`

```console
$ docker pull postgres@sha256:4883da92f5782327992f60b6ce96c4f20040c73bad8486cf8c40f9ed4c0b578b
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

### `postgres:19-bookworm` - linux; amd64

```console
$ docker pull postgres@sha256:f421e087ff12ad46b3e93ae17172e618f48084308185c87d187140ed3c0bc4ed
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **165.0 MB (164979100 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9487e36582e594cc117587fd35a0c7ce4ca6e565607cefe7e0c6ce0cffa1c788`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:30:49 GMT
RUN set -eux; 	groupadd -r postgres --gid=999; 	useradd -r -g postgres --uid=999 --home-dir=/var/lib/postgresql --shell=/bin/bash postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql; 		mkdir -p /usr/local/lib/tmpfiles.d; 	printf '%s\n' 		'd /var/lib/postgresql 1777 postgres postgres' 		'd /run/postgresql 3777 postgres postgres' 		> /usr/local/lib/tmpfiles.d/postgresql-common.conf # buildkit
# Sat, 19 Dec 2026 02:30:53 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		gnupg 		less 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:31:00 GMT
ENV GOSU_VERSION=1.20
# Sat, 19 Dec 2026 02:31:00 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates wget; 	rm -rf /var/lib/apt/lists/*; 	dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Sat, 19 Dec 2026 02:31:03 GMT
RUN set -eux; 	if [ -f /etc/dpkg/dpkg.cfg.d/docker ]; then 		grep -q '/usr/share/locale' /etc/dpkg/dpkg.cfg.d/docker; 		sed -ri '/\/usr\/share\/locale/d' /etc/dpkg/dpkg.cfg.d/docker; 		! grep -q '/usr/share/locale' /etc/dpkg/dpkg.cfg.d/docker; 	fi; 	apt-get update; apt-get install -y --no-install-recommends locales; rm -rf /var/lib/apt/lists/*; 	echo 'en_US.UTF-8 UTF-8' >> /etc/locale.gen; 	locale-gen; 	locale -a | grep 'en_US.utf8' # buildkit
# Sat, 19 Dec 2026 02:31:03 GMT
ENV LANG=en_US.utf8
# Sat, 19 Dec 2026 02:31:06 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libnss-wrapper 		xz-utils 		zstd 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:31:06 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Sat, 19 Dec 2026 02:31:07 GMT
RUN set -ex; 	key='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'; 	export GNUPGHOME="$(mktemp -d)"; 	mkdir -p /usr/local/share/keyrings/; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /usr/local/share/keyrings/postgres.gpg.asc; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:31:07 GMT
ENV PG_MAJOR=19
# Sat, 19 Dec 2026 02:31:07 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/lib/postgresql/19/bin
# Sat, 19 Dec 2026 02:31:07 GMT
ENV PG_VERSION=19.0-2.pgdg12+1
# Sat, 19 Dec 2026 02:31:23 GMT
RUN set -ex; 		export PYTHONDONTWRITEBYTECODE=1; 		dpkgArch="$(dpkg --print-architecture)"; 	aptRepo="[ signed-by=/usr/local/share/keyrings/postgres.gpg.asc ] http://apt.postgresql.org/pub/repos/apt bookworm-pgdg main $PG_MAJOR"; 	case "$dpkgArch" in 		amd64 | arm64 | ppc64el) 			echo "deb $aptRepo" > /etc/apt/sources.list.d/pgdg.list; 			apt-get update; 			;; 		*) 			echo "deb-src $aptRepo" > /etc/apt/sources.list.d/pgdg.list; 						savedAptMark="$(apt-mark showmanual)"; 						tempDir="$(mktemp -d)"; 			cd "$tempDir"; 						apt-get update; 			apt-get install -y --no-install-recommends dpkg-dev; 			echo "deb [ trusted=yes ] file://$tempDir ./" > /etc/apt/sources.list.d/temp.list; 			_update_repo() { 				dpkg-scanpackages . > Packages; 				apt-get -o Acquire::GzipIndexes=false update; 			}; 			_update_repo; 						nproc="$(nproc)"; 			export DEB_BUILD_OPTIONS="nocheck parallel=$nproc"; 			apt-get build-dep -y postgresql-common-dev; 			apt-get source --compile postgresql-common-dev; 			_update_repo; 			apt-get build-dep -y "postgresql-$PG_MAJOR=$PG_VERSION"; 			apt-get source --compile "postgresql-$PG_MAJOR=$PG_VERSION"; 									apt-mark showmanual | xargs apt-mark auto > /dev/null; 			apt-mark manual $savedAptMark; 						ls -lAFh; 			_update_repo; 			grep '^Package: ' Packages; 			cd /; 			;; 	esac; 		apt-get install -y --no-install-recommends postgresql-common; 	sed -ri 's/#(create_main_cluster) .*$/\1 = false/' /etc/postgresql-common/createcluster.conf; 	apt-get install -y --no-install-recommends 		"postgresql-$PG_MAJOR=$PG_VERSION" 	; 	if apt-get install -s "postgresql-$PG_MAJOR-jit" > /dev/null 2>&1; then 		apt-get install -y --no-install-recommends "postgresql-$PG_MAJOR-jit=$PG_VERSION"; 	fi; 		rm -rf /var/lib/apt/lists/*; 		if [ -n "$tempDir" ]; then 		apt-get purge -y --auto-remove; 		rm -rf "$tempDir" /etc/apt/sources.list.d/temp.list; 	fi; 		find /usr -name '*.pyc' -type f -exec bash -c 'for pyc; do dpkg -S "$pyc" &> /dev/null || rm -vf "$pyc"; done' -- '{}' +; 		postgres --version # buildkit
# Sat, 19 Dec 2026 02:31:23 GMT
RUN set -eux; 	dpkg-divert --add --rename --divert "/usr/share/postgresql/postgresql.conf.sample.dpkg" "/usr/share/postgresql/$PG_MAJOR/postgresql.conf.sample"; 	cp -v /usr/share/postgresql/postgresql.conf.sample.dpkg /usr/share/postgresql/postgresql.conf.sample; 	ln -sv ../postgresql.conf.sample "/usr/share/postgresql/$PG_MAJOR/"; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/share/postgresql/postgresql.conf.sample # buildkit
# Sat, 19 Dec 2026 02:31:23 GMT
ENV PGDATA=/var/lib/postgresql/19/docker
# Sat, 19 Dec 2026 02:31:23 GMT
VOLUME [/var/lib/postgresql]
# Sat, 19 Dec 2026 02:31:23 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:31:23 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Sat, 19 Dec 2026 02:31:23 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:31:23 GMT
STOPSIGNAL SIGINT
# Sat, 19 Dec 2026 02:31:23 GMT
EXPOSE map[5432/tcp:{}]
# Sat, 19 Dec 2026 02:31:23 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:4f533ded413922a274cb1da49863b31e97ccade8007d1238b7644a7534bc3200`  
		Last Modified: Sat, 19 Dec 2026 01:16:14 GMT  
		Size: 28.3 MB (28253783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:41b1c5a9b9f0b5cdce26d7047a07ce04ef9342d79278ce69fb39244119972c6c`  
		Last Modified: Sat, 19 Dec 2026 02:31:44 GMT  
		Size: 1.3 KB (1324 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6a1005bab8c6b26856915af74d1cd2e3018cc790622c8afb9154c82d31f60117`  
		Last Modified: Sat, 19 Dec 2026 02:31:44 GMT  
		Size: 4.5 MB (4534323 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0002b02093c6fc77c9c7c58df3b7491e6785bae7b20e1573d5ca2ff09e5fccd6`  
		Last Modified: Sat, 19 Dec 2026 02:31:44 GMT  
		Size: 1.3 MB (1251455 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f89ec649c3f950d8049c0985c900905bfc7cf9f183827dcb08cf24e140b25edf`  
		Last Modified: Sat, 19 Dec 2026 02:31:44 GMT  
		Size: 8.1 MB (8066552 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca6be2f6e4f7fd8a411bc9aca02908c5f85ef93135635076c472aeb0fd4fc19a`  
		Last Modified: Sat, 19 Dec 2026 02:31:45 GMT  
		Size: 1.2 MB (1197437 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c782997ab8d20cd8414324d157c16473aec585e37da6844640d09f7971baa4a`  
		Last Modified: Sat, 19 Dec 2026 02:31:45 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:80de04b1dde5e807259e131e53d7b29d615f1622ed552cda9ee408fc1e5adac1`  
		Last Modified: Sat, 19 Dec 2026 02:31:45 GMT  
		Size: 3.1 KB (3144 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:255fee29a793ba23d3cbb1be2c36a3f5f4f442435daef5b35c53c916d894a4a0`  
		Last Modified: Sat, 19 Dec 2026 02:31:49 GMT  
		Size: 121.6 MB (121643104 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7dd89e437124c61a2ee1cef0f7d306a1b9a0be655fb891242e1400c7768cd3db`  
		Last Modified: Sat, 19 Dec 2026 02:31:46 GMT  
		Size: 21.5 KB (21506 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7cad4b24437cd51fa7dfd7b8bba9f005fbbc71f67ef16e7aecbfec46f68eea31`  
		Last Modified: Sat, 19 Dec 2026 02:31:46 GMT  
		Size: 6.2 KB (6171 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b17f3ec8d5cb63fbc1e6a2ce6cf9bbf4a6416c646dc9d06e5f33a1492e82a6fa`  
		Last Modified: Sat, 19 Dec 2026 02:31:47 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:19-bookworm` - unknown; unknown

```console
$ docker pull postgres@sha256:bdb0b0bfc0ba86607fc3fe1d8442381b11bd520bd5511eb35b87777b46691faf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.7 MB (6654926 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:519ad61b4aee7fe02710e22b2dbbb57b01b34eea0f72dff87c510a8fc786d915`

```dockerfile
```

-	Layers:
	-	`sha256:027b8e1bacb635fa08909f74fb3c68bfe3ac0254d8650b47439eb114c50fe098`  
		Last Modified: Sat, 19 Dec 2026 02:31:44 GMT  
		Size: 6.6 MB (6604922 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:73f3cbd91e7aeef069095196c99deeb472dd18cbf8fb7d0450c2ad9b3685851e`  
		Last Modified: Sat, 19 Dec 2026 02:31:44 GMT  
		Size: 50.0 KB (50004 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:19-bookworm` - linux; arm variant v7

```console
$ docker pull postgres@sha256:e067944809bebfb3e2f31941961f09eb012b6276558e8465d18a8ce1ecdece62
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **90.0 MB (89978791 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0895e5175d572f15ff8cd0036534707042f4a17e85584003d03b7156112b4b19`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:03:21 GMT
RUN set -eux; 	groupadd -r postgres --gid=999; 	useradd -r -g postgres --uid=999 --home-dir=/var/lib/postgresql --shell=/bin/bash postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql; 		mkdir -p /usr/local/lib/tmpfiles.d; 	printf '%s\n' 		'd /var/lib/postgresql 1777 postgres postgres' 		'd /run/postgresql 3777 postgres postgres' 		> /usr/local/lib/tmpfiles.d/postgresql-common.conf # buildkit
# Sat, 19 Dec 2026 03:03:27 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		gnupg 		less 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:03:35 GMT
ENV GOSU_VERSION=1.20
# Sat, 19 Dec 2026 03:03:35 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates wget; 	rm -rf /var/lib/apt/lists/*; 	dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Sat, 19 Dec 2026 03:03:41 GMT
RUN set -eux; 	if [ -f /etc/dpkg/dpkg.cfg.d/docker ]; then 		grep -q '/usr/share/locale' /etc/dpkg/dpkg.cfg.d/docker; 		sed -ri '/\/usr\/share\/locale/d' /etc/dpkg/dpkg.cfg.d/docker; 		! grep -q '/usr/share/locale' /etc/dpkg/dpkg.cfg.d/docker; 	fi; 	apt-get update; apt-get install -y --no-install-recommends locales; rm -rf /var/lib/apt/lists/*; 	echo 'en_US.UTF-8 UTF-8' >> /etc/locale.gen; 	locale-gen; 	locale -a | grep 'en_US.utf8' # buildkit
# Sat, 19 Dec 2026 03:03:41 GMT
ENV LANG=en_US.utf8
# Sat, 19 Dec 2026 03:03:45 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libnss-wrapper 		xz-utils 		zstd 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:03:45 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Sat, 19 Dec 2026 03:03:46 GMT
RUN set -ex; 	key='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'; 	export GNUPGHOME="$(mktemp -d)"; 	mkdir -p /usr/local/share/keyrings/; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /usr/local/share/keyrings/postgres.gpg.asc; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 03:03:46 GMT
ENV PG_MAJOR=19
# Sat, 19 Dec 2026 03:03:46 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/lib/postgresql/19/bin
# Sat, 19 Dec 2026 03:03:46 GMT
ENV PG_VERSION=19.0-2.pgdg12+1
# Sat, 19 Dec 2026 03:16:02 GMT
RUN set -ex; 		export PYTHONDONTWRITEBYTECODE=1; 		dpkgArch="$(dpkg --print-architecture)"; 	aptRepo="[ signed-by=/usr/local/share/keyrings/postgres.gpg.asc ] http://apt.postgresql.org/pub/repos/apt bookworm-pgdg main $PG_MAJOR"; 	case "$dpkgArch" in 		amd64 | arm64 | ppc64el) 			echo "deb $aptRepo" > /etc/apt/sources.list.d/pgdg.list; 			apt-get update; 			;; 		*) 			echo "deb-src $aptRepo" > /etc/apt/sources.list.d/pgdg.list; 						savedAptMark="$(apt-mark showmanual)"; 						tempDir="$(mktemp -d)"; 			cd "$tempDir"; 						apt-get update; 			apt-get install -y --no-install-recommends dpkg-dev; 			echo "deb [ trusted=yes ] file://$tempDir ./" > /etc/apt/sources.list.d/temp.list; 			_update_repo() { 				dpkg-scanpackages . > Packages; 				apt-get -o Acquire::GzipIndexes=false update; 			}; 			_update_repo; 						nproc="$(nproc)"; 			export DEB_BUILD_OPTIONS="nocheck parallel=$nproc"; 			apt-get build-dep -y postgresql-common-dev; 			apt-get source --compile postgresql-common-dev; 			_update_repo; 			apt-get build-dep -y "postgresql-$PG_MAJOR=$PG_VERSION"; 			apt-get source --compile "postgresql-$PG_MAJOR=$PG_VERSION"; 									apt-mark showmanual | xargs apt-mark auto > /dev/null; 			apt-mark manual $savedAptMark; 						ls -lAFh; 			_update_repo; 			grep '^Package: ' Packages; 			cd /; 			;; 	esac; 		apt-get install -y --no-install-recommends postgresql-common; 	sed -ri 's/#(create_main_cluster) .*$/\1 = false/' /etc/postgresql-common/createcluster.conf; 	apt-get install -y --no-install-recommends 		"postgresql-$PG_MAJOR=$PG_VERSION" 	; 	if apt-get install -s "postgresql-$PG_MAJOR-jit" > /dev/null 2>&1; then 		apt-get install -y --no-install-recommends "postgresql-$PG_MAJOR-jit=$PG_VERSION"; 	fi; 		rm -rf /var/lib/apt/lists/*; 		if [ -n "$tempDir" ]; then 		apt-get purge -y --auto-remove; 		rm -rf "$tempDir" /etc/apt/sources.list.d/temp.list; 	fi; 		find /usr -name '*.pyc' -type f -exec bash -c 'for pyc; do dpkg -S "$pyc" &> /dev/null || rm -vf "$pyc"; done' -- '{}' +; 		postgres --version # buildkit
# Sat, 19 Dec 2026 03:16:02 GMT
RUN set -eux; 	dpkg-divert --add --rename --divert "/usr/share/postgresql/postgresql.conf.sample.dpkg" "/usr/share/postgresql/$PG_MAJOR/postgresql.conf.sample"; 	cp -v /usr/share/postgresql/postgresql.conf.sample.dpkg /usr/share/postgresql/postgresql.conf.sample; 	ln -sv ../postgresql.conf.sample "/usr/share/postgresql/$PG_MAJOR/"; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/share/postgresql/postgresql.conf.sample # buildkit
# Sat, 19 Dec 2026 03:16:02 GMT
ENV PGDATA=/var/lib/postgresql/19/docker
# Sat, 19 Dec 2026 03:16:02 GMT
VOLUME [/var/lib/postgresql]
# Sat, 19 Dec 2026 03:16:02 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 03:16:02 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Sat, 19 Dec 2026 03:16:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 03:16:02 GMT
STOPSIGNAL SIGINT
# Sat, 19 Dec 2026 03:16:02 GMT
EXPOSE map[5432/tcp:{}]
# Sat, 19 Dec 2026 03:16:02 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:a126e0a0ce2b104ead657bb5f53a33d62e864479a04749d8b19c47b0d5aaceb9`  
		Last Modified: Sat, 19 Dec 2026 01:15:04 GMT  
		Size: 24.0 MB (23965348 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:49a8d5ca6432966c2943a2e73fefd46b7bfa92f810fdbe2a4c9302fe77ba9abb`  
		Last Modified: Sat, 19 Dec 2026 03:16:17 GMT  
		Size: 1.3 KB (1324 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:12bca06757095c52160c87ae1b9e03756f84b69e3d00ca926244672312053b87`  
		Last Modified: Sat, 19 Dec 2026 03:16:18 GMT  
		Size: 3.7 MB (3742547 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:428b4e009b2f39c01700e99aa635f74c994a1b443dd54b097c6c9cb70e1a34c7`  
		Last Modified: Sat, 19 Dec 2026 03:16:18 GMT  
		Size: 1.2 MB (1217411 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fe50027f7755193d10e31adcd0753821c7269aa3a038bd5a0a0efcfca401e187`  
		Last Modified: Sat, 19 Dec 2026 03:16:18 GMT  
		Size: 8.1 MB (8066527 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bfec6637cb01ab13899dfa2a27e02ce8a507d9ed9fdc98416bb54be65732032a`  
		Last Modified: Sat, 19 Dec 2026 03:16:18 GMT  
		Size: 1.1 MB (1068217 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f4fc69c53c1d7ea83c16869516934d06a704218ccb315470a51a6a5b66e5d1ba`  
		Last Modified: Sat, 19 Dec 2026 03:16:19 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:431159527f36760700ceb5041043ee97818a00730b5aa3c650bc2d505ee76244`  
		Last Modified: Sat, 19 Dec 2026 03:16:19 GMT  
		Size: 3.1 KB (3144 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:778b9ee2214080a67b693a6e4d7f722fe6d4c2486f41ebe83ac3cad250203863`  
		Last Modified: Sat, 19 Dec 2026 03:16:20 GMT  
		Size: 51.9 MB (51886294 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cf175830f8ede9adb5b7c057a04b103a46cdfcbb1237316f861d0a65ca39823b`  
		Last Modified: Sat, 19 Dec 2026 03:16:20 GMT  
		Size: 21.5 KB (21507 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:49a9fda3285fc9c67e3ae4c894e04927b5640a5398be89fc98c50f80c5488bb8`  
		Last Modified: Sat, 19 Dec 2026 03:16:20 GMT  
		Size: 6.2 KB (6171 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:75db5463bd81af59f37dd83ac012eb6fcc653767c7f342f69e433429f207a3cd`  
		Last Modified: Sat, 19 Dec 2026 03:16:20 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:19-bookworm` - unknown; unknown

```console
$ docker pull postgres@sha256:85d389bcfdbc230a6223c01a18c80a805250e8e8c554b39cd1e764e8500673cb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.8 MB (5785196 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c82fadb1f031ed9caffddd39f6bbac0dcef8e3da4004fb34cc52ae2d37cd805f`

```dockerfile
```

-	Layers:
	-	`sha256:397bcfb40be8f554bf6f10e7b541475d3c6b0bba38bbc7b952666f4cf43cd76a`  
		Last Modified: Sat, 19 Dec 2026 03:16:18 GMT  
		Size: 5.7 MB (5735007 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c7202a7d805dfa320ee87fde517428e8cd803e1929d36e702b42ae0a4f8bc418`  
		Last Modified: Sat, 19 Dec 2026 03:16:17 GMT  
		Size: 50.2 KB (50189 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:19-bookworm` - linux; arm64 variant v8

```console
$ docker pull postgres@sha256:36a262dd8ae89b85894431658a20b731a7b11c812dd9165868d2427bb29cb6e6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **162.8 MB (162842910 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:01a636b9f1ef46a307e27fa66efe451e80d860450c9e9d4ad7b814cec422546d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:34:10 GMT
RUN set -eux; 	groupadd -r postgres --gid=999; 	useradd -r -g postgres --uid=999 --home-dir=/var/lib/postgresql --shell=/bin/bash postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql; 		mkdir -p /usr/local/lib/tmpfiles.d; 	printf '%s\n' 		'd /var/lib/postgresql 1777 postgres postgres' 		'd /run/postgresql 3777 postgres postgres' 		> /usr/local/lib/tmpfiles.d/postgresql-common.conf # buildkit
# Sat, 19 Dec 2026 02:34:14 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		gnupg 		less 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:34:22 GMT
ENV GOSU_VERSION=1.20
# Sat, 19 Dec 2026 02:34:22 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates wget; 	rm -rf /var/lib/apt/lists/*; 	dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Sat, 19 Dec 2026 02:34:27 GMT
RUN set -eux; 	if [ -f /etc/dpkg/dpkg.cfg.d/docker ]; then 		grep -q '/usr/share/locale' /etc/dpkg/dpkg.cfg.d/docker; 		sed -ri '/\/usr\/share\/locale/d' /etc/dpkg/dpkg.cfg.d/docker; 		! grep -q '/usr/share/locale' /etc/dpkg/dpkg.cfg.d/docker; 	fi; 	apt-get update; apt-get install -y --no-install-recommends locales; rm -rf /var/lib/apt/lists/*; 	echo 'en_US.UTF-8 UTF-8' >> /etc/locale.gen; 	locale-gen; 	locale -a | grep 'en_US.utf8' # buildkit
# Sat, 19 Dec 2026 02:34:27 GMT
ENV LANG=en_US.utf8
# Sat, 19 Dec 2026 02:34:29 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libnss-wrapper 		xz-utils 		zstd 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:34:30 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Sat, 19 Dec 2026 02:34:30 GMT
RUN set -ex; 	key='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'; 	export GNUPGHOME="$(mktemp -d)"; 	mkdir -p /usr/local/share/keyrings/; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /usr/local/share/keyrings/postgres.gpg.asc; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:34:30 GMT
ENV PG_MAJOR=19
# Sat, 19 Dec 2026 02:34:30 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/lib/postgresql/19/bin
# Sat, 19 Dec 2026 02:34:30 GMT
ENV PG_VERSION=19.0-2.pgdg12+1
# Sat, 19 Dec 2026 02:34:50 GMT
RUN set -ex; 		export PYTHONDONTWRITEBYTECODE=1; 		dpkgArch="$(dpkg --print-architecture)"; 	aptRepo="[ signed-by=/usr/local/share/keyrings/postgres.gpg.asc ] http://apt.postgresql.org/pub/repos/apt bookworm-pgdg main $PG_MAJOR"; 	case "$dpkgArch" in 		amd64 | arm64 | ppc64el) 			echo "deb $aptRepo" > /etc/apt/sources.list.d/pgdg.list; 			apt-get update; 			;; 		*) 			echo "deb-src $aptRepo" > /etc/apt/sources.list.d/pgdg.list; 						savedAptMark="$(apt-mark showmanual)"; 						tempDir="$(mktemp -d)"; 			cd "$tempDir"; 						apt-get update; 			apt-get install -y --no-install-recommends dpkg-dev; 			echo "deb [ trusted=yes ] file://$tempDir ./" > /etc/apt/sources.list.d/temp.list; 			_update_repo() { 				dpkg-scanpackages . > Packages; 				apt-get -o Acquire::GzipIndexes=false update; 			}; 			_update_repo; 						nproc="$(nproc)"; 			export DEB_BUILD_OPTIONS="nocheck parallel=$nproc"; 			apt-get build-dep -y postgresql-common-dev; 			apt-get source --compile postgresql-common-dev; 			_update_repo; 			apt-get build-dep -y "postgresql-$PG_MAJOR=$PG_VERSION"; 			apt-get source --compile "postgresql-$PG_MAJOR=$PG_VERSION"; 									apt-mark showmanual | xargs apt-mark auto > /dev/null; 			apt-mark manual $savedAptMark; 						ls -lAFh; 			_update_repo; 			grep '^Package: ' Packages; 			cd /; 			;; 	esac; 		apt-get install -y --no-install-recommends postgresql-common; 	sed -ri 's/#(create_main_cluster) .*$/\1 = false/' /etc/postgresql-common/createcluster.conf; 	apt-get install -y --no-install-recommends 		"postgresql-$PG_MAJOR=$PG_VERSION" 	; 	if apt-get install -s "postgresql-$PG_MAJOR-jit" > /dev/null 2>&1; then 		apt-get install -y --no-install-recommends "postgresql-$PG_MAJOR-jit=$PG_VERSION"; 	fi; 		rm -rf /var/lib/apt/lists/*; 		if [ -n "$tempDir" ]; then 		apt-get purge -y --auto-remove; 		rm -rf "$tempDir" /etc/apt/sources.list.d/temp.list; 	fi; 		find /usr -name '*.pyc' -type f -exec bash -c 'for pyc; do dpkg -S "$pyc" &> /dev/null || rm -vf "$pyc"; done' -- '{}' +; 		postgres --version # buildkit
# Sat, 19 Dec 2026 02:34:50 GMT
RUN set -eux; 	dpkg-divert --add --rename --divert "/usr/share/postgresql/postgresql.conf.sample.dpkg" "/usr/share/postgresql/$PG_MAJOR/postgresql.conf.sample"; 	cp -v /usr/share/postgresql/postgresql.conf.sample.dpkg /usr/share/postgresql/postgresql.conf.sample; 	ln -sv ../postgresql.conf.sample "/usr/share/postgresql/$PG_MAJOR/"; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/share/postgresql/postgresql.conf.sample # buildkit
# Sat, 19 Dec 2026 02:34:50 GMT
ENV PGDATA=/var/lib/postgresql/19/docker
# Sat, 19 Dec 2026 02:34:50 GMT
VOLUME [/var/lib/postgresql]
# Sat, 19 Dec 2026 02:34:50 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:34:50 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Sat, 19 Dec 2026 02:34:50 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:34:50 GMT
STOPSIGNAL SIGINT
# Sat, 19 Dec 2026 02:34:50 GMT
EXPOSE map[5432/tcp:{}]
# Sat, 19 Dec 2026 02:34:50 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:e8aec582d9747d2837a39db4c7b4a443b1e28562159b1ad600f6237f25b83900`  
		Last Modified: Sat, 19 Dec 2026 01:15:56 GMT  
		Size: 28.2 MB (28154115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ad6bb9520c9ada666632ae9e3f3ab7cde1794be0aa96e900b1caeaa4c8c648a`  
		Last Modified: Sat, 19 Dec 2026 02:35:12 GMT  
		Size: 1.3 KB (1328 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a9bfac663083c0ab786623642776c8aecf5e1da2f92a79317a976766810013ac`  
		Last Modified: Sat, 19 Dec 2026 02:35:13 GMT  
		Size: 4.5 MB (4519473 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8d4ecf80410ecdb0da0a13aa959a6cff646ada088976707501f477c91b10dedb`  
		Last Modified: Sat, 19 Dec 2026 02:35:12 GMT  
		Size: 1.2 MB (1204610 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bdb051889ddb6065d342276c2ffe0f1430823f81f6edb40c19a1b2654d8095f6`  
		Last Modified: Sat, 19 Dec 2026 02:35:13 GMT  
		Size: 8.1 MB (8066591 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11da873f2093234344ab114a1b9819c9e6a7e85a565f921d7da99151b562d337`  
		Last Modified: Sat, 19 Dec 2026 02:35:13 GMT  
		Size: 1.1 MB (1112925 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8c4c4823a4d91702b6c99d63c56de618fe914e820835b447ce822e2606cd37ce`  
		Last Modified: Sat, 19 Dec 2026 02:35:14 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c5a557d41b7e4b492247edec5dfe6e43b3049ccbac44e482d2685f6680ecc775`  
		Last Modified: Sat, 19 Dec 2026 02:35:14 GMT  
		Size: 3.1 KB (3140 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24b4540cca145bba74d904aa9e7e0493aa4aa2d732618d90abec464fb259bf0d`  
		Last Modified: Sat, 19 Dec 2026 02:35:17 GMT  
		Size: 119.8 MB (119752743 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:47ab2762e1bea324996aeb1fe8c3d06f311a4bfc6653f7ceb6b8c63ce19f165e`  
		Last Modified: Sat, 19 Dec 2026 02:35:15 GMT  
		Size: 21.5 KB (21510 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9cebce537f75abc091b5d6addcb0e081e72dec536023917ec559031fc463007`  
		Last Modified: Sat, 19 Dec 2026 02:35:15 GMT  
		Size: 6.2 KB (6173 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3ac249dbe001f8733332580435e8fd93fa82c5ebbb12f6e1470b074c834e5533`  
		Last Modified: Sat, 19 Dec 2026 02:35:15 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:19-bookworm` - unknown; unknown

```console
$ docker pull postgres@sha256:d4832ea410f29133bdd8439e0c0923e36d5d081397f675e1897801e61f856256
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.7 MB (6661491 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d7085a565d6dcbb2c57394b639538e0ac58e24237d4b8bfa522701c0e8e880b4`

```dockerfile
```

-	Layers:
	-	`sha256:be053de37933bbde10f4315dab5ff057a5774130e442bb28fc5504ae2136cb20`  
		Last Modified: Sat, 19 Dec 2026 02:35:13 GMT  
		Size: 6.6 MB (6611260 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:18d2350a507daf048b399ffa51472419e79b460a5d7c164055543b107c19d61b`  
		Last Modified: Sat, 19 Dec 2026 02:35:12 GMT  
		Size: 50.2 KB (50231 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:19-bookworm` - linux; 386

```console
$ docker pull postgres@sha256:6302e8592237309493691b6730d52d7e08fba5d6ff4cf7956c3b59bb47aaa159
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **101.3 MB (101336686 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7092f4e9a88235313e2cd65566d9b76842f46ed44d8e336ab354df5a3c7a725c`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:31:00 GMT
RUN set -eux; 	groupadd -r postgres --gid=999; 	useradd -r -g postgres --uid=999 --home-dir=/var/lib/postgresql --shell=/bin/bash postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql; 		mkdir -p /usr/local/lib/tmpfiles.d; 	printf '%s\n' 		'd /var/lib/postgresql 1777 postgres postgres' 		'd /run/postgresql 3777 postgres postgres' 		> /usr/local/lib/tmpfiles.d/postgresql-common.conf # buildkit
# Sat, 19 Dec 2026 02:31:05 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		gnupg 		less 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:31:13 GMT
ENV GOSU_VERSION=1.20
# Sat, 19 Dec 2026 02:31:13 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates wget; 	rm -rf /var/lib/apt/lists/*; 	dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Sat, 19 Dec 2026 02:31:17 GMT
RUN set -eux; 	if [ -f /etc/dpkg/dpkg.cfg.d/docker ]; then 		grep -q '/usr/share/locale' /etc/dpkg/dpkg.cfg.d/docker; 		sed -ri '/\/usr\/share\/locale/d' /etc/dpkg/dpkg.cfg.d/docker; 		! grep -q '/usr/share/locale' /etc/dpkg/dpkg.cfg.d/docker; 	fi; 	apt-get update; apt-get install -y --no-install-recommends locales; rm -rf /var/lib/apt/lists/*; 	echo 'en_US.UTF-8 UTF-8' >> /etc/locale.gen; 	locale-gen; 	locale -a | grep 'en_US.utf8' # buildkit
# Sat, 19 Dec 2026 02:31:17 GMT
ENV LANG=en_US.utf8
# Sat, 19 Dec 2026 02:31:20 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libnss-wrapper 		xz-utils 		zstd 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:31:20 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Sat, 19 Dec 2026 02:31:21 GMT
RUN set -ex; 	key='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'; 	export GNUPGHOME="$(mktemp -d)"; 	mkdir -p /usr/local/share/keyrings/; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /usr/local/share/keyrings/postgres.gpg.asc; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:31:21 GMT
ENV PG_MAJOR=19
# Sat, 19 Dec 2026 02:31:21 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/lib/postgresql/19/bin
# Sat, 19 Dec 2026 02:31:21 GMT
ENV PG_VERSION=19.0-2.pgdg12+1
# Sat, 19 Dec 2026 02:40:42 GMT
RUN set -ex; 		export PYTHONDONTWRITEBYTECODE=1; 		dpkgArch="$(dpkg --print-architecture)"; 	aptRepo="[ signed-by=/usr/local/share/keyrings/postgres.gpg.asc ] http://apt.postgresql.org/pub/repos/apt bookworm-pgdg main $PG_MAJOR"; 	case "$dpkgArch" in 		amd64 | arm64 | ppc64el) 			echo "deb $aptRepo" > /etc/apt/sources.list.d/pgdg.list; 			apt-get update; 			;; 		*) 			echo "deb-src $aptRepo" > /etc/apt/sources.list.d/pgdg.list; 						savedAptMark="$(apt-mark showmanual)"; 						tempDir="$(mktemp -d)"; 			cd "$tempDir"; 						apt-get update; 			apt-get install -y --no-install-recommends dpkg-dev; 			echo "deb [ trusted=yes ] file://$tempDir ./" > /etc/apt/sources.list.d/temp.list; 			_update_repo() { 				dpkg-scanpackages . > Packages; 				apt-get -o Acquire::GzipIndexes=false update; 			}; 			_update_repo; 						nproc="$(nproc)"; 			export DEB_BUILD_OPTIONS="nocheck parallel=$nproc"; 			apt-get build-dep -y postgresql-common-dev; 			apt-get source --compile postgresql-common-dev; 			_update_repo; 			apt-get build-dep -y "postgresql-$PG_MAJOR=$PG_VERSION"; 			apt-get source --compile "postgresql-$PG_MAJOR=$PG_VERSION"; 									apt-mark showmanual | xargs apt-mark auto > /dev/null; 			apt-mark manual $savedAptMark; 						ls -lAFh; 			_update_repo; 			grep '^Package: ' Packages; 			cd /; 			;; 	esac; 		apt-get install -y --no-install-recommends postgresql-common; 	sed -ri 's/#(create_main_cluster) .*$/\1 = false/' /etc/postgresql-common/createcluster.conf; 	apt-get install -y --no-install-recommends 		"postgresql-$PG_MAJOR=$PG_VERSION" 	; 	if apt-get install -s "postgresql-$PG_MAJOR-jit" > /dev/null 2>&1; then 		apt-get install -y --no-install-recommends "postgresql-$PG_MAJOR-jit=$PG_VERSION"; 	fi; 		rm -rf /var/lib/apt/lists/*; 		if [ -n "$tempDir" ]; then 		apt-get purge -y --auto-remove; 		rm -rf "$tempDir" /etc/apt/sources.list.d/temp.list; 	fi; 		find /usr -name '*.pyc' -type f -exec bash -c 'for pyc; do dpkg -S "$pyc" &> /dev/null || rm -vf "$pyc"; done' -- '{}' +; 		postgres --version # buildkit
# Sat, 19 Dec 2026 02:40:42 GMT
RUN set -eux; 	dpkg-divert --add --rename --divert "/usr/share/postgresql/postgresql.conf.sample.dpkg" "/usr/share/postgresql/$PG_MAJOR/postgresql.conf.sample"; 	cp -v /usr/share/postgresql/postgresql.conf.sample.dpkg /usr/share/postgresql/postgresql.conf.sample; 	ln -sv ../postgresql.conf.sample "/usr/share/postgresql/$PG_MAJOR/"; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/share/postgresql/postgresql.conf.sample # buildkit
# Sat, 19 Dec 2026 02:40:42 GMT
ENV PGDATA=/var/lib/postgresql/19/docker
# Sat, 19 Dec 2026 02:40:42 GMT
VOLUME [/var/lib/postgresql]
# Sat, 19 Dec 2026 02:40:42 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:40:42 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Sat, 19 Dec 2026 02:40:42 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:40:42 GMT
STOPSIGNAL SIGINT
# Sat, 19 Dec 2026 02:40:42 GMT
EXPOSE map[5432/tcp:{}]
# Sat, 19 Dec 2026 02:40:42 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:ce502e81c411fea7dc8dc984a1aa077481403e8bf74efaf5e9f0ce2b6882a5f3`  
		Last Modified: Sat, 19 Dec 2026 01:16:22 GMT  
		Size: 29.2 MB (29242517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9e73a1b76d6c873f528d3d73c3194b6413736d69cd9dc040de28c6bbafd9ec0`  
		Last Modified: Sat, 19 Dec 2026 02:40:58 GMT  
		Size: 1.3 KB (1326 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:57736937189f2d87fc31d304a0aaa32b8d8de9f2d6738f914900088d0745c59e`  
		Last Modified: Sat, 19 Dec 2026 02:40:58 GMT  
		Size: 5.0 MB (4966161 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b58c99a834015d040af626428dd011ee52c543f3a44fab55b3a8fe8f41470342`  
		Last Modified: Sat, 19 Dec 2026 02:40:58 GMT  
		Size: 1.2 MB (1219608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eb30c1c7f7dd02a52aeed718e1a1b52ac30d779b1d9b7602e303de104230c513`  
		Last Modified: Sat, 19 Dec 2026 02:40:58 GMT  
		Size: 8.1 MB (8066565 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:41fc75a12b17f66cd4b8e854d97aec1bbcfe2ec5fff37b22782f3d2f7e5224b9`  
		Last Modified: Sat, 19 Dec 2026 02:40:59 GMT  
		Size: 1.1 MB (1138415 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc676be4daf46e745b2225f7b27978efe169d5e590af8a50176bb25f7933a102`  
		Last Modified: Sat, 19 Dec 2026 02:40:59 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3b49b49f8241be06f8ca06cd7344ecbd60e455b8c98959b3e245fa0389495d23`  
		Last Modified: Sat, 19 Dec 2026 02:40:59 GMT  
		Size: 3.1 KB (3142 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:18683aa61c861eebe56d834420871265816b933a35d26148d1584b99e17ff1b9`  
		Last Modified: Sat, 19 Dec 2026 02:41:01 GMT  
		Size: 56.7 MB (56670969 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4bebb01c92a7b88803a5415109d6fdb0bac99506d08ded5f6f6cf46c2b540a5e`  
		Last Modified: Sat, 19 Dec 2026 02:41:00 GMT  
		Size: 21.5 KB (21508 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61bb6fed2d0e9df9d8aa4b65e8e310156979eab5425acdea3e189f56f9404f5a`  
		Last Modified: Sat, 19 Dec 2026 02:41:00 GMT  
		Size: 6.2 KB (6174 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c90f6a89c07570a3a334773f50001b370a125715d304d0ac61e602507ab560d1`  
		Last Modified: Sat, 19 Dec 2026 02:41:01 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:19-bookworm` - unknown; unknown

```console
$ docker pull postgres@sha256:e6b47cc84f546be1785bebe3bcb6400d0183709638eb79b77c183ac0a17748fa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.8 MB (5780061 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3250792901d0783ebbac2201ae3639604a01e29e034a403d1f6cbcc47a04f554`

```dockerfile
```

-	Layers:
	-	`sha256:c00d21e2abeead1d5fba5b52abc8f3610dba1fa4742bde70bf5941860d5bd858`  
		Last Modified: Sat, 19 Dec 2026 02:40:58 GMT  
		Size: 5.7 MB (5730106 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9b3cd7b917fbe61b064efc8e6c167679cbcc0673e5290c8bbc96154b08aaded0`  
		Last Modified: Sat, 19 Dec 2026 02:40:58 GMT  
		Size: 50.0 KB (49955 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:19-bookworm` - linux; ppc64le

```console
$ docker pull postgres@sha256:92fb6804671a5fe776092c1d00f57a3e05787bb3827a66260c966cd96426ea21
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **178.7 MB (178690928 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:314060325e56a1548f111552c4bc04f8f5049698b2f6ad7b939731520e85979f`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 04:25:43 GMT
RUN set -eux; 	groupadd -r postgres --gid=999; 	useradd -r -g postgres --uid=999 --home-dir=/var/lib/postgresql --shell=/bin/bash postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql; 		mkdir -p /usr/local/lib/tmpfiles.d; 	printf '%s\n' 		'd /var/lib/postgresql 1777 postgres postgres' 		'd /run/postgresql 3777 postgres postgres' 		> /usr/local/lib/tmpfiles.d/postgresql-common.conf # buildkit
# Sat, 19 Dec 2026 04:25:53 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		gnupg 		less 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 04:26:08 GMT
ENV GOSU_VERSION=1.20
# Sat, 19 Dec 2026 04:26:08 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates wget; 	rm -rf /var/lib/apt/lists/*; 	dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Sat, 19 Dec 2026 04:26:18 GMT
RUN set -eux; 	if [ -f /etc/dpkg/dpkg.cfg.d/docker ]; then 		grep -q '/usr/share/locale' /etc/dpkg/dpkg.cfg.d/docker; 		sed -ri '/\/usr\/share\/locale/d' /etc/dpkg/dpkg.cfg.d/docker; 		! grep -q '/usr/share/locale' /etc/dpkg/dpkg.cfg.d/docker; 	fi; 	apt-get update; apt-get install -y --no-install-recommends locales; rm -rf /var/lib/apt/lists/*; 	echo 'en_US.UTF-8 UTF-8' >> /etc/locale.gen; 	locale-gen; 	locale -a | grep 'en_US.utf8' # buildkit
# Sat, 19 Dec 2026 04:26:18 GMT
ENV LANG=en_US.utf8
# Sat, 19 Dec 2026 04:26:24 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libnss-wrapper 		xz-utils 		zstd 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 04:26:25 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Sat, 19 Dec 2026 04:26:26 GMT
RUN set -ex; 	key='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'; 	export GNUPGHOME="$(mktemp -d)"; 	mkdir -p /usr/local/share/keyrings/; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /usr/local/share/keyrings/postgres.gpg.asc; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 04:26:26 GMT
ENV PG_MAJOR=19
# Sat, 19 Dec 2026 04:26:26 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/lib/postgresql/19/bin
# Sat, 19 Dec 2026 04:26:26 GMT
ENV PG_VERSION=19.0-2.pgdg12+1
# Sat, 19 Dec 2026 04:27:09 GMT
RUN set -ex; 		export PYTHONDONTWRITEBYTECODE=1; 		dpkgArch="$(dpkg --print-architecture)"; 	aptRepo="[ signed-by=/usr/local/share/keyrings/postgres.gpg.asc ] http://apt.postgresql.org/pub/repos/apt bookworm-pgdg main $PG_MAJOR"; 	case "$dpkgArch" in 		amd64 | arm64 | ppc64el) 			echo "deb $aptRepo" > /etc/apt/sources.list.d/pgdg.list; 			apt-get update; 			;; 		*) 			echo "deb-src $aptRepo" > /etc/apt/sources.list.d/pgdg.list; 						savedAptMark="$(apt-mark showmanual)"; 						tempDir="$(mktemp -d)"; 			cd "$tempDir"; 						apt-get update; 			apt-get install -y --no-install-recommends dpkg-dev; 			echo "deb [ trusted=yes ] file://$tempDir ./" > /etc/apt/sources.list.d/temp.list; 			_update_repo() { 				dpkg-scanpackages . > Packages; 				apt-get -o Acquire::GzipIndexes=false update; 			}; 			_update_repo; 						nproc="$(nproc)"; 			export DEB_BUILD_OPTIONS="nocheck parallel=$nproc"; 			apt-get build-dep -y postgresql-common-dev; 			apt-get source --compile postgresql-common-dev; 			_update_repo; 			apt-get build-dep -y "postgresql-$PG_MAJOR=$PG_VERSION"; 			apt-get source --compile "postgresql-$PG_MAJOR=$PG_VERSION"; 									apt-mark showmanual | xargs apt-mark auto > /dev/null; 			apt-mark manual $savedAptMark; 						ls -lAFh; 			_update_repo; 			grep '^Package: ' Packages; 			cd /; 			;; 	esac; 		apt-get install -y --no-install-recommends postgresql-common; 	sed -ri 's/#(create_main_cluster) .*$/\1 = false/' /etc/postgresql-common/createcluster.conf; 	apt-get install -y --no-install-recommends 		"postgresql-$PG_MAJOR=$PG_VERSION" 	; 	if apt-get install -s "postgresql-$PG_MAJOR-jit" > /dev/null 2>&1; then 		apt-get install -y --no-install-recommends "postgresql-$PG_MAJOR-jit=$PG_VERSION"; 	fi; 		rm -rf /var/lib/apt/lists/*; 		if [ -n "$tempDir" ]; then 		apt-get purge -y --auto-remove; 		rm -rf "$tempDir" /etc/apt/sources.list.d/temp.list; 	fi; 		find /usr -name '*.pyc' -type f -exec bash -c 'for pyc; do dpkg -S "$pyc" &> /dev/null || rm -vf "$pyc"; done' -- '{}' +; 		postgres --version # buildkit
# Sat, 19 Dec 2026 04:27:09 GMT
RUN set -eux; 	dpkg-divert --add --rename --divert "/usr/share/postgresql/postgresql.conf.sample.dpkg" "/usr/share/postgresql/$PG_MAJOR/postgresql.conf.sample"; 	cp -v /usr/share/postgresql/postgresql.conf.sample.dpkg /usr/share/postgresql/postgresql.conf.sample; 	ln -sv ../postgresql.conf.sample "/usr/share/postgresql/$PG_MAJOR/"; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/share/postgresql/postgresql.conf.sample # buildkit
# Sat, 19 Dec 2026 04:27:09 GMT
ENV PGDATA=/var/lib/postgresql/19/docker
# Sat, 19 Dec 2026 04:27:09 GMT
VOLUME [/var/lib/postgresql]
# Sat, 19 Dec 2026 04:27:10 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 04:27:10 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Sat, 19 Dec 2026 04:27:10 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 04:27:10 GMT
STOPSIGNAL SIGINT
# Sat, 19 Dec 2026 04:27:10 GMT
EXPOSE map[5432/tcp:{}]
# Sat, 19 Dec 2026 04:27:10 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:fbd221c38139283867b43213e565333d03e80e13ea06e98d50f7efdac0381ae6`  
		Last Modified: Sat, 19 Dec 2026 01:15:22 GMT  
		Size: 32.1 MB (32087386 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:098ed315ca283d7420ef0e277285981ae6be543dcb29d1668753e56eb08c46a1`  
		Last Modified: Sat, 19 Dec 2026 04:28:00 GMT  
		Size: 1.3 KB (1325 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bb742a13cc4c7ff15f9468ed42731000c3ab27a6368d8e77e1b07dcf1c6e187f`  
		Last Modified: Sat, 19 Dec 2026 04:28:01 GMT  
		Size: 5.4 MB (5368713 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:940da4781c1904659c83ef453522c11016d0eb7f48cec5df3c4b68a21ef09e81`  
		Last Modified: Sat, 19 Dec 2026 04:28:01 GMT  
		Size: 1.2 MB (1209845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:126e94b6d2f904e6b0fd679feaab52e0bc37ceb303706cae6c95445d4e1d027c`  
		Last Modified: Sat, 19 Dec 2026 04:28:01 GMT  
		Size: 8.1 MB (8066626 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a1c71d8cf2abeec5f89572ccbac40a2cf4ff53b0a0e0589845b4b8246aef1c4d`  
		Last Modified: Sat, 19 Dec 2026 04:28:02 GMT  
		Size: 1.3 MB (1284393 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd08bb2ca8baaf4a657f8dc61f4b25b070b976c18f6805bbfabefce4bc2278a3`  
		Last Modified: Sat, 19 Dec 2026 04:28:02 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1fdde4ea333366d4f6f31349bd54fe6efee80b7188f2711fe31c434026b80510`  
		Last Modified: Sat, 19 Dec 2026 04:28:02 GMT  
		Size: 3.1 KB (3139 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48908795770696b6c91f89b999aac01b48c040aa6b041eaeedc6061454d3bbeb`  
		Last Modified: Sat, 19 Dec 2026 04:28:05 GMT  
		Size: 130.6 MB (130641521 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:008082184d7c73bf8c36ba189fb872d45102c23b34b6119eadec62d04cba315b`  
		Last Modified: Sat, 19 Dec 2026 04:28:03 GMT  
		Size: 21.5 KB (21506 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b608bee7d12a585fcd7793cba0df6e15555b17e21ee425a8777bca5f484f3f75`  
		Last Modified: Sat, 19 Dec 2026 04:28:03 GMT  
		Size: 6.2 KB (6174 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ce53f8a6200841e74b2ee96d774714dce11a31589e532d55d6f2fa98c795dd5`  
		Last Modified: Sat, 19 Dec 2026 04:28:03 GMT  
		Size: 184.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:19-bookworm` - unknown; unknown

```console
$ docker pull postgres@sha256:70e5ce702c416383559ca0884845055d1a89416021855addafbf16737f55ef10
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.7 MB (6659002 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b7e6ac6d6caa2a0bd0002e9af7f2edfaa9ce6ea1436a97520b05650e97f1ab2d`

```dockerfile
```

-	Layers:
	-	`sha256:4c22519a5b51cc92492aeaa59a8e6709980a70c289faa35b4e0f0ffe06dfe75e`  
		Last Modified: Sat, 19 Dec 2026 04:28:01 GMT  
		Size: 6.6 MB (6608942 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:494e90af007cea4e4c1c3a50a37ecad6728c604a28603bee25f4161cbaa19939`  
		Last Modified: Sat, 19 Dec 2026 04:28:00 GMT  
		Size: 50.1 KB (50060 bytes)  
		MIME: application/vnd.in-toto+json
