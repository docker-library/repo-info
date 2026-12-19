## `postgres:16-bookworm`

```console
$ docker pull postgres@sha256:13549a9e842d6c688c77087e518976f54fa998fb961eeb642e9f86ff0af27caa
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

### `postgres:16-bookworm` - linux; amd64

```console
$ docker pull postgres@sha256:da65aeb3d0418e47f1939a325595e6d33d2679bba09a8b52dbca501ce9f705f6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **161.4 MB (161392166 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2124713147eba71a96bc8d4ba2614cb30f5ff42da4326afaaaff0f53cfdd5164`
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
ENV PG_MAJOR=16
# Sat, 19 Dec 2026 02:31:07 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/lib/postgresql/16/bin
# Sat, 19 Dec 2026 02:31:07 GMT
ENV PG_VERSION=16.16-1.pgdg12+1
# Sat, 19 Dec 2026 02:32:08 GMT
RUN set -ex; 		export PYTHONDONTWRITEBYTECODE=1; 		dpkgArch="$(dpkg --print-architecture)"; 	aptRepo="[ signed-by=/usr/local/share/keyrings/postgres.gpg.asc ] http://apt.postgresql.org/pub/repos/apt bookworm-pgdg main $PG_MAJOR"; 	case "$dpkgArch" in 		amd64 | arm64 | ppc64el) 			echo "deb $aptRepo" > /etc/apt/sources.list.d/pgdg.list; 			apt-get update; 			;; 		*) 			echo "deb-src $aptRepo" > /etc/apt/sources.list.d/pgdg.list; 						savedAptMark="$(apt-mark showmanual)"; 						tempDir="$(mktemp -d)"; 			cd "$tempDir"; 						apt-get update; 			apt-get install -y --no-install-recommends dpkg-dev; 			echo "deb [ trusted=yes ] file://$tempDir ./" > /etc/apt/sources.list.d/temp.list; 			_update_repo() { 				dpkg-scanpackages . > Packages; 				apt-get -o Acquire::GzipIndexes=false update; 			}; 			_update_repo; 						nproc="$(nproc)"; 			export DEB_BUILD_OPTIONS="nocheck parallel=$nproc"; 			apt-get build-dep -y postgresql-common-dev; 			apt-get source --compile postgresql-common-dev; 			_update_repo; 			apt-get build-dep -y "postgresql-$PG_MAJOR=$PG_VERSION"; 			apt-get source --compile "postgresql-$PG_MAJOR=$PG_VERSION"; 									apt-mark showmanual | xargs apt-mark auto > /dev/null; 			apt-mark manual $savedAptMark; 						ls -lAFh; 			_update_repo; 			grep '^Package: ' Packages; 			cd /; 			;; 	esac; 		apt-get install -y --no-install-recommends postgresql-common; 	sed -ri 's/#(create_main_cluster) .*$/\1 = false/' /etc/postgresql-common/createcluster.conf; 	apt-get install -y --no-install-recommends 		"postgresql-$PG_MAJOR=$PG_VERSION" 	; 		rm -rf /var/lib/apt/lists/*; 		if [ -n "$tempDir" ]; then 		apt-get purge -y --auto-remove; 		rm -rf "$tempDir" /etc/apt/sources.list.d/temp.list; 	fi; 		find /usr -name '*.pyc' -type f -exec bash -c 'for pyc; do dpkg -S "$pyc" &> /dev/null || rm -vf "$pyc"; done' -- '{}' +; 		postgres --version # buildkit
# Sat, 19 Dec 2026 02:32:08 GMT
RUN set -eux; 	dpkg-divert --add --rename --divert "/usr/share/postgresql/postgresql.conf.sample.dpkg" "/usr/share/postgresql/$PG_MAJOR/postgresql.conf.sample"; 	cp -v /usr/share/postgresql/postgresql.conf.sample.dpkg /usr/share/postgresql/postgresql.conf.sample; 	ln -sv ../postgresql.conf.sample "/usr/share/postgresql/$PG_MAJOR/"; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/share/postgresql/postgresql.conf.sample # buildkit
# Sat, 19 Dec 2026 02:32:08 GMT
ENV PGDATA=/var/lib/postgresql/data
# Sat, 19 Dec 2026 02:32:08 GMT
RUN install --verbose --directory --owner postgres --group postgres --mode 1777 "$PGDATA" # buildkit
# Sat, 19 Dec 2026 02:32:08 GMT
VOLUME [/var/lib/postgresql/data]
# Sat, 19 Dec 2026 02:32:08 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:32:08 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Sat, 19 Dec 2026 02:32:08 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:32:08 GMT
STOPSIGNAL SIGINT
# Sat, 19 Dec 2026 02:32:08 GMT
EXPOSE map[5432/tcp:{}]
# Sat, 19 Dec 2026 02:32:08 GMT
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
	-	`sha256:d47e61d2e8b964e8594dcf84f4948f296dc176e24341c036d20989a7d03be48a`  
		Last Modified: Sat, 19 Dec 2026 02:32:31 GMT  
		Size: 118.1 MB (118067495 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff73ff72a489fa0c3d3445f682c8515a1e1b88014b33b9172f90563727fa6ef2`  
		Last Modified: Sat, 19 Dec 2026 02:32:28 GMT  
		Size: 10.0 KB (10015 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f02b3eb968170b6ac408c5c76715e1348f3512c260e464f996673152cd0b01d`  
		Last Modified: Sat, 19 Dec 2026 02:32:28 GMT  
		Size: 167.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:31eed302c5ec5cebb7301655e0f6d596e452cc49a0a0dc974fda4328a87ed203`  
		Last Modified: Sat, 19 Dec 2026 02:32:28 GMT  
		Size: 6.2 KB (6170 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9a287b6ac6f7745ef62ab49e44da83fe29dcda93d19898cbacc69b34ca1f737f`  
		Last Modified: Sat, 19 Dec 2026 02:32:30 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:16-bookworm` - unknown; unknown

```console
$ docker pull postgres@sha256:01874503534a40a462c786648fe0a9a37bacf97fda48c73fc25391cd9fbeb45e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.4 MB (6361621 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3273d7182ae27e6346e1835f722a60637fdcca6f854537443ebf76f578c7c51c`

```dockerfile
```

-	Layers:
	-	`sha256:6bf3ded1c38d997902ad03eb9c1118b6e1d51f162d670b1ad00047fb45dd6639`  
		Last Modified: Sat, 19 Dec 2026 02:32:29 GMT  
		Size: 6.3 MB (6310062 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:69a7fcc96874b273a81510a16ebdf4bf10743781a45d4c27589143526d162ca3`  
		Last Modified: Sat, 19 Dec 2026 02:32:28 GMT  
		Size: 51.6 KB (51559 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:16-bookworm` - linux; arm variant v7

```console
$ docker pull postgres@sha256:7ac5b8064fd7a94dd3299de3d3d7aac80b10a58499f16626e9ac21cbf5893da3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **88.0 MB (87990141 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:20175e61b54c0ecd764557e58e7ee421fe28ee374948551b4a1c746eecd6982a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:14:25 GMT
RUN set -eux; 	groupadd -r postgres --gid=999; 	useradd -r -g postgres --uid=999 --home-dir=/var/lib/postgresql --shell=/bin/bash postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql; 		mkdir -p /usr/local/lib/tmpfiles.d; 	printf '%s\n' 		'd /var/lib/postgresql 1777 postgres postgres' 		'd /run/postgresql 3777 postgres postgres' 		> /usr/local/lib/tmpfiles.d/postgresql-common.conf # buildkit
# Sat, 19 Dec 2026 03:14:31 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		gnupg 		less 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:14:39 GMT
ENV GOSU_VERSION=1.20
# Sat, 19 Dec 2026 03:14:39 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates wget; 	rm -rf /var/lib/apt/lists/*; 	dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Sat, 19 Dec 2026 03:14:45 GMT
RUN set -eux; 	if [ -f /etc/dpkg/dpkg.cfg.d/docker ]; then 		grep -q '/usr/share/locale' /etc/dpkg/dpkg.cfg.d/docker; 		sed -ri '/\/usr\/share\/locale/d' /etc/dpkg/dpkg.cfg.d/docker; 		! grep -q '/usr/share/locale' /etc/dpkg/dpkg.cfg.d/docker; 	fi; 	apt-get update; apt-get install -y --no-install-recommends locales; rm -rf /var/lib/apt/lists/*; 	echo 'en_US.UTF-8 UTF-8' >> /etc/locale.gen; 	locale-gen; 	locale -a | grep 'en_US.utf8' # buildkit
# Sat, 19 Dec 2026 03:14:45 GMT
ENV LANG=en_US.utf8
# Sat, 19 Dec 2026 03:14:49 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libnss-wrapper 		xz-utils 		zstd 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:14:49 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Sat, 19 Dec 2026 03:14:50 GMT
RUN set -ex; 	key='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'; 	export GNUPGHOME="$(mktemp -d)"; 	mkdir -p /usr/local/share/keyrings/; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /usr/local/share/keyrings/postgres.gpg.asc; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 03:14:50 GMT
ENV PG_MAJOR=16
# Sat, 19 Dec 2026 03:14:50 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/lib/postgresql/16/bin
# Sat, 19 Dec 2026 03:14:50 GMT
ENV PG_VERSION=16.16-1.pgdg12+1
# Sat, 19 Dec 2026 03:25:53 GMT
RUN set -ex; 		export PYTHONDONTWRITEBYTECODE=1; 		dpkgArch="$(dpkg --print-architecture)"; 	aptRepo="[ signed-by=/usr/local/share/keyrings/postgres.gpg.asc ] http://apt.postgresql.org/pub/repos/apt bookworm-pgdg main $PG_MAJOR"; 	case "$dpkgArch" in 		amd64 | arm64 | ppc64el) 			echo "deb $aptRepo" > /etc/apt/sources.list.d/pgdg.list; 			apt-get update; 			;; 		*) 			echo "deb-src $aptRepo" > /etc/apt/sources.list.d/pgdg.list; 						savedAptMark="$(apt-mark showmanual)"; 						tempDir="$(mktemp -d)"; 			cd "$tempDir"; 						apt-get update; 			apt-get install -y --no-install-recommends dpkg-dev; 			echo "deb [ trusted=yes ] file://$tempDir ./" > /etc/apt/sources.list.d/temp.list; 			_update_repo() { 				dpkg-scanpackages . > Packages; 				apt-get -o Acquire::GzipIndexes=false update; 			}; 			_update_repo; 						nproc="$(nproc)"; 			export DEB_BUILD_OPTIONS="nocheck parallel=$nproc"; 			apt-get build-dep -y postgresql-common-dev; 			apt-get source --compile postgresql-common-dev; 			_update_repo; 			apt-get build-dep -y "postgresql-$PG_MAJOR=$PG_VERSION"; 			apt-get source --compile "postgresql-$PG_MAJOR=$PG_VERSION"; 									apt-mark showmanual | xargs apt-mark auto > /dev/null; 			apt-mark manual $savedAptMark; 						ls -lAFh; 			_update_repo; 			grep '^Package: ' Packages; 			cd /; 			;; 	esac; 		apt-get install -y --no-install-recommends postgresql-common; 	sed -ri 's/#(create_main_cluster) .*$/\1 = false/' /etc/postgresql-common/createcluster.conf; 	apt-get install -y --no-install-recommends 		"postgresql-$PG_MAJOR=$PG_VERSION" 	; 		rm -rf /var/lib/apt/lists/*; 		if [ -n "$tempDir" ]; then 		apt-get purge -y --auto-remove; 		rm -rf "$tempDir" /etc/apt/sources.list.d/temp.list; 	fi; 		find /usr -name '*.pyc' -type f -exec bash -c 'for pyc; do dpkg -S "$pyc" &> /dev/null || rm -vf "$pyc"; done' -- '{}' +; 		postgres --version # buildkit
# Sat, 19 Dec 2026 03:25:53 GMT
RUN set -eux; 	dpkg-divert --add --rename --divert "/usr/share/postgresql/postgresql.conf.sample.dpkg" "/usr/share/postgresql/$PG_MAJOR/postgresql.conf.sample"; 	cp -v /usr/share/postgresql/postgresql.conf.sample.dpkg /usr/share/postgresql/postgresql.conf.sample; 	ln -sv ../postgresql.conf.sample "/usr/share/postgresql/$PG_MAJOR/"; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/share/postgresql/postgresql.conf.sample # buildkit
# Sat, 19 Dec 2026 03:25:53 GMT
ENV PGDATA=/var/lib/postgresql/data
# Sat, 19 Dec 2026 03:25:53 GMT
RUN install --verbose --directory --owner postgres --group postgres --mode 1777 "$PGDATA" # buildkit
# Sat, 19 Dec 2026 03:25:53 GMT
VOLUME [/var/lib/postgresql/data]
# Sat, 19 Dec 2026 03:25:53 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 03:25:54 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Sat, 19 Dec 2026 03:25:54 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 03:25:54 GMT
STOPSIGNAL SIGINT
# Sat, 19 Dec 2026 03:25:54 GMT
EXPOSE map[5432/tcp:{}]
# Sat, 19 Dec 2026 03:25:54 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:a126e0a0ce2b104ead657bb5f53a33d62e864479a04749d8b19c47b0d5aaceb9`  
		Last Modified: Sat, 19 Dec 2026 01:15:04 GMT  
		Size: 24.0 MB (23965348 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c656aee690ed54ffc6f9003b9ab952ac55f970ee2daa10ecafbd4afbc338c144`  
		Last Modified: Sat, 19 Dec 2026 03:26:09 GMT  
		Size: 1.3 KB (1324 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e822dcebd0ae2dc96c4de65aa2c6538c759ea08c40f438305e6c8ffb0f5f17e2`  
		Last Modified: Sat, 19 Dec 2026 03:26:09 GMT  
		Size: 3.7 MB (3742545 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:31bbaabb9e9a0d61ce012e7c15c76bf38c0d0811c252deb6b8c32f394c27716c`  
		Last Modified: Sat, 19 Dec 2026 03:26:09 GMT  
		Size: 1.2 MB (1217393 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7444077a066e11b15d53c92071e9308eb035337e581aa889e4142f792d6d2a68`  
		Last Modified: Sat, 19 Dec 2026 03:26:09 GMT  
		Size: 8.1 MB (8066528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b581b444489a4ef626165f19f9bd9b88ddf77cc571b2f102b2070c27b93aa346`  
		Last Modified: Sat, 19 Dec 2026 03:26:10 GMT  
		Size: 1.1 MB (1068205 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:49de6d6a94092140656a0a3708da902048b0e3a810e550016ac6da8ff75851c9`  
		Last Modified: Sat, 19 Dec 2026 03:26:10 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c22a2bf6543f32eed6ac8821f3127253ae1fb8be240d9d1df3db21ac3bd9af18`  
		Last Modified: Sat, 19 Dec 2026 03:26:10 GMT  
		Size: 3.1 KB (3139 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7b0d9096ecf7161763d370cb7b7cf63d4f7efb28b7b7a34b980bd43787c7b068`  
		Last Modified: Sat, 19 Dec 2026 03:26:12 GMT  
		Size: 49.9 MB (49908999 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5f16d1fee77cb3b6c22ead5308a01f44dfe63bad672e028ea400707aa6b608e7`  
		Last Modified: Sat, 19 Dec 2026 03:26:11 GMT  
		Size: 10.0 KB (10021 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0a48a2b8d00928fc471a42e898d34d130e02c5344c8649c29e4df6ab96ac5ecd`  
		Last Modified: Sat, 19 Dec 2026 03:26:11 GMT  
		Size: 165.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3c2d4b174b31c4a47530df33b96217a9c0e62090d04ce30f1c0253b8173fdd5b`  
		Last Modified: Sat, 19 Dec 2026 03:26:11 GMT  
		Size: 6.2 KB (6173 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:978d71a3756990d8f77b576c52b4b0f02e2cb9e1f44becd9593c14ac55cbc0be`  
		Last Modified: Sat, 19 Dec 2026 03:26:12 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:16-bookworm` - unknown; unknown

```console
$ docker pull postgres@sha256:1e8332c8990f7f004c7e08b71ec67a3662886595bcb273723c9228366e8e7be0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.7 MB (5734170 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bf54ff4fdc817351c3973c7bf3ddff95e82d2662655ef32a74c70915a5d41255`

```dockerfile
```

-	Layers:
	-	`sha256:7b5f3b3c3d5e45751ea1522c730b9f8f6a7e2bc9b06c89a3a5e4e58c36e2f810`  
		Last Modified: Sat, 19 Dec 2026 03:26:09 GMT  
		Size: 5.7 MB (5682421 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:022301e10fc71358c52ad0167de8aefe332030f160b9094c989109bcc5e19bbf`  
		Last Modified: Sat, 19 Dec 2026 03:26:09 GMT  
		Size: 51.7 KB (51749 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:16-bookworm` - linux; arm64 variant v8

```console
$ docker pull postgres@sha256:5ed4c76b6cf3d3e56b8f2472a25d1313f73cf4465ec22ddb0cc1033264cadacd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **159.3 MB (159301126 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2852d7814e642a2b37e29c8ce01e19a508dd57b7f9f6bd1f29ee1a771c21202f`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:35:35 GMT
RUN set -eux; 	groupadd -r postgres --gid=999; 	useradd -r -g postgres --uid=999 --home-dir=/var/lib/postgresql --shell=/bin/bash postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql; 		mkdir -p /usr/local/lib/tmpfiles.d; 	printf '%s\n' 		'd /var/lib/postgresql 1777 postgres postgres' 		'd /run/postgresql 3777 postgres postgres' 		> /usr/local/lib/tmpfiles.d/postgresql-common.conf # buildkit
# Sat, 19 Dec 2026 02:35:40 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		gnupg 		less 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:35:47 GMT
ENV GOSU_VERSION=1.20
# Sat, 19 Dec 2026 02:35:47 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates wget; 	rm -rf /var/lib/apt/lists/*; 	dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Sat, 19 Dec 2026 02:35:51 GMT
RUN set -eux; 	if [ -f /etc/dpkg/dpkg.cfg.d/docker ]; then 		grep -q '/usr/share/locale' /etc/dpkg/dpkg.cfg.d/docker; 		sed -ri '/\/usr\/share\/locale/d' /etc/dpkg/dpkg.cfg.d/docker; 		! grep -q '/usr/share/locale' /etc/dpkg/dpkg.cfg.d/docker; 	fi; 	apt-get update; apt-get install -y --no-install-recommends locales; rm -rf /var/lib/apt/lists/*; 	echo 'en_US.UTF-8 UTF-8' >> /etc/locale.gen; 	locale-gen; 	locale -a | grep 'en_US.utf8' # buildkit
# Sat, 19 Dec 2026 02:35:51 GMT
ENV LANG=en_US.utf8
# Sat, 19 Dec 2026 02:35:54 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libnss-wrapper 		xz-utils 		zstd 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:35:54 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Sat, 19 Dec 2026 02:35:55 GMT
RUN set -ex; 	key='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'; 	export GNUPGHOME="$(mktemp -d)"; 	mkdir -p /usr/local/share/keyrings/; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /usr/local/share/keyrings/postgres.gpg.asc; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:35:55 GMT
ENV PG_MAJOR=16
# Sat, 19 Dec 2026 02:35:55 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/lib/postgresql/16/bin
# Sat, 19 Dec 2026 02:35:55 GMT
ENV PG_VERSION=16.16-1.pgdg12+1
# Sat, 19 Dec 2026 02:36:08 GMT
RUN set -ex; 		export PYTHONDONTWRITEBYTECODE=1; 		dpkgArch="$(dpkg --print-architecture)"; 	aptRepo="[ signed-by=/usr/local/share/keyrings/postgres.gpg.asc ] http://apt.postgresql.org/pub/repos/apt bookworm-pgdg main $PG_MAJOR"; 	case "$dpkgArch" in 		amd64 | arm64 | ppc64el) 			echo "deb $aptRepo" > /etc/apt/sources.list.d/pgdg.list; 			apt-get update; 			;; 		*) 			echo "deb-src $aptRepo" > /etc/apt/sources.list.d/pgdg.list; 						savedAptMark="$(apt-mark showmanual)"; 						tempDir="$(mktemp -d)"; 			cd "$tempDir"; 						apt-get update; 			apt-get install -y --no-install-recommends dpkg-dev; 			echo "deb [ trusted=yes ] file://$tempDir ./" > /etc/apt/sources.list.d/temp.list; 			_update_repo() { 				dpkg-scanpackages . > Packages; 				apt-get -o Acquire::GzipIndexes=false update; 			}; 			_update_repo; 						nproc="$(nproc)"; 			export DEB_BUILD_OPTIONS="nocheck parallel=$nproc"; 			apt-get build-dep -y postgresql-common-dev; 			apt-get source --compile postgresql-common-dev; 			_update_repo; 			apt-get build-dep -y "postgresql-$PG_MAJOR=$PG_VERSION"; 			apt-get source --compile "postgresql-$PG_MAJOR=$PG_VERSION"; 									apt-mark showmanual | xargs apt-mark auto > /dev/null; 			apt-mark manual $savedAptMark; 						ls -lAFh; 			_update_repo; 			grep '^Package: ' Packages; 			cd /; 			;; 	esac; 		apt-get install -y --no-install-recommends postgresql-common; 	sed -ri 's/#(create_main_cluster) .*$/\1 = false/' /etc/postgresql-common/createcluster.conf; 	apt-get install -y --no-install-recommends 		"postgresql-$PG_MAJOR=$PG_VERSION" 	; 		rm -rf /var/lib/apt/lists/*; 		if [ -n "$tempDir" ]; then 		apt-get purge -y --auto-remove; 		rm -rf "$tempDir" /etc/apt/sources.list.d/temp.list; 	fi; 		find /usr -name '*.pyc' -type f -exec bash -c 'for pyc; do dpkg -S "$pyc" &> /dev/null || rm -vf "$pyc"; done' -- '{}' +; 		postgres --version # buildkit
# Sat, 19 Dec 2026 02:36:09 GMT
RUN set -eux; 	dpkg-divert --add --rename --divert "/usr/share/postgresql/postgresql.conf.sample.dpkg" "/usr/share/postgresql/$PG_MAJOR/postgresql.conf.sample"; 	cp -v /usr/share/postgresql/postgresql.conf.sample.dpkg /usr/share/postgresql/postgresql.conf.sample; 	ln -sv ../postgresql.conf.sample "/usr/share/postgresql/$PG_MAJOR/"; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/share/postgresql/postgresql.conf.sample # buildkit
# Sat, 19 Dec 2026 02:36:09 GMT
ENV PGDATA=/var/lib/postgresql/data
# Sat, 19 Dec 2026 02:36:09 GMT
RUN install --verbose --directory --owner postgres --group postgres --mode 1777 "$PGDATA" # buildkit
# Sat, 19 Dec 2026 02:36:09 GMT
VOLUME [/var/lib/postgresql/data]
# Sat, 19 Dec 2026 02:36:09 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:36:09 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Sat, 19 Dec 2026 02:36:09 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:36:09 GMT
STOPSIGNAL SIGINT
# Sat, 19 Dec 2026 02:36:09 GMT
EXPOSE map[5432/tcp:{}]
# Sat, 19 Dec 2026 02:36:09 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:e8aec582d9747d2837a39db4c7b4a443b1e28562159b1ad600f6237f25b83900`  
		Last Modified: Sat, 19 Dec 2026 01:15:56 GMT  
		Size: 28.2 MB (28154115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9550b54029e6241a7c8b564b3e179f5713b639c2eaca5bf311a09314df2c7543`  
		Last Modified: Sat, 19 Dec 2026 02:36:30 GMT  
		Size: 1.3 KB (1326 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eb62aeb1246f1d8b1cd60509198ff21bab4e94c602056f550af9060f5ec24f27`  
		Last Modified: Sat, 19 Dec 2026 02:36:30 GMT  
		Size: 4.5 MB (4519537 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d28366747d7895fda148fecee51dabf6ef54a75fb8e4bab35a938eb8722352ac`  
		Last Modified: Sat, 19 Dec 2026 02:36:30 GMT  
		Size: 1.2 MB (1204618 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fde85eb7d085ca5f491c77776f1c0978c0a14072b358a92fc3ef03202ff051f2`  
		Last Modified: Sat, 19 Dec 2026 02:36:31 GMT  
		Size: 8.1 MB (8066584 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:69050eae68f94cb7b90f829cf728c8d06623ed799ad5d07ad945349b664afc30`  
		Last Modified: Sat, 19 Dec 2026 02:36:31 GMT  
		Size: 1.1 MB (1112929 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d79a84c34336ecae144ec77f3ff50339372434ee958ed7681fab504eccd538e8`  
		Last Modified: Sat, 19 Dec 2026 02:36:31 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e5eb1916da5b450778103236e6619a48a391566fddb151872a3b78b1e15ac46f`  
		Last Modified: Sat, 19 Dec 2026 02:36:32 GMT  
		Size: 3.1 KB (3146 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f04aefb0345ca025ba5486e98eb2822a6a21b9769722b7ec2dff5ab7cbd0024`  
		Last Modified: Sat, 19 Dec 2026 02:36:34 GMT  
		Size: 116.2 MB (116222214 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e157bd23fc92051b224aaa078f3ebe098209aa5665e135e7c618a238257ef957`  
		Last Modified: Sat, 19 Dec 2026 02:36:33 GMT  
		Size: 10.0 KB (10017 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c83e63105e48abf7cb853cbd65943406759c8afe1ae57d4c8b8510f4b42574d4`  
		Last Modified: Sat, 19 Dec 2026 02:36:33 GMT  
		Size: 166.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:34e14e24f32cd6a22aa0a65ddca612244927023942d8820b9480e30fca81916a`  
		Last Modified: Sat, 19 Dec 2026 02:36:33 GMT  
		Size: 6.2 KB (6173 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:598aefc7e28e27d5f7b1ca24f5c0f283d5339b383583c4eb36b836144bb9a110`  
		Last Modified: Sat, 19 Dec 2026 02:36:34 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:16-bookworm` - unknown; unknown

```console
$ docker pull postgres@sha256:6d2e256013bb976341ee3ec43d2ea60dab5d98185f77739d96f85c414db36a4b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.4 MB (6368176 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7779c1c1378156c10fbe12ac2a70dc6dbb1305560bf83177b07da16b1eb6b4c4`

```dockerfile
```

-	Layers:
	-	`sha256:a7aabd864f480eed0fe24a37c59f77433ac431a64f3c0d1397ca9a6bb2aea2b2`  
		Last Modified: Sat, 19 Dec 2026 02:36:31 GMT  
		Size: 6.3 MB (6316386 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a65f9eecadd0bbf9baf6950ab6cb998ddcf1dca8f2176bb35a94f579e7becd99`  
		Last Modified: Sat, 19 Dec 2026 02:36:30 GMT  
		Size: 51.8 KB (51790 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:16-bookworm` - linux; 386

```console
$ docker pull postgres@sha256:e1ee20021272eea9b9b274fbf805baeb0def4951d49f3ac8428e1f0bf13e3b93
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **99.1 MB (99071194 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8c8c44a873df0684b9f2735597fe105b4055f6f4da9d202c79ed1ff8f0a1ab0c`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:33:16 GMT
RUN set -eux; 	groupadd -r postgres --gid=999; 	useradd -r -g postgres --uid=999 --home-dir=/var/lib/postgresql --shell=/bin/bash postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql; 		mkdir -p /usr/local/lib/tmpfiles.d; 	printf '%s\n' 		'd /var/lib/postgresql 1777 postgres postgres' 		'd /run/postgresql 3777 postgres postgres' 		> /usr/local/lib/tmpfiles.d/postgresql-common.conf # buildkit
# Sat, 19 Dec 2026 02:33:21 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		gnupg 		less 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:33:27 GMT
ENV GOSU_VERSION=1.20
# Sat, 19 Dec 2026 02:33:27 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates wget; 	rm -rf /var/lib/apt/lists/*; 	dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Sat, 19 Dec 2026 02:33:31 GMT
RUN set -eux; 	if [ -f /etc/dpkg/dpkg.cfg.d/docker ]; then 		grep -q '/usr/share/locale' /etc/dpkg/dpkg.cfg.d/docker; 		sed -ri '/\/usr\/share\/locale/d' /etc/dpkg/dpkg.cfg.d/docker; 		! grep -q '/usr/share/locale' /etc/dpkg/dpkg.cfg.d/docker; 	fi; 	apt-get update; apt-get install -y --no-install-recommends locales; rm -rf /var/lib/apt/lists/*; 	echo 'en_US.UTF-8 UTF-8' >> /etc/locale.gen; 	locale-gen; 	locale -a | grep 'en_US.utf8' # buildkit
# Sat, 19 Dec 2026 02:33:31 GMT
ENV LANG=en_US.utf8
# Sat, 19 Dec 2026 02:33:34 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libnss-wrapper 		xz-utils 		zstd 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:33:34 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Sat, 19 Dec 2026 02:33:35 GMT
RUN set -ex; 	key='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'; 	export GNUPGHOME="$(mktemp -d)"; 	mkdir -p /usr/local/share/keyrings/; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /usr/local/share/keyrings/postgres.gpg.asc; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:33:35 GMT
ENV PG_MAJOR=16
# Sat, 19 Dec 2026 02:33:35 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/lib/postgresql/16/bin
# Sat, 19 Dec 2026 02:33:35 GMT
ENV PG_VERSION=16.16-1.pgdg12+1
# Sat, 19 Dec 2026 02:41:28 GMT
RUN set -ex; 		export PYTHONDONTWRITEBYTECODE=1; 		dpkgArch="$(dpkg --print-architecture)"; 	aptRepo="[ signed-by=/usr/local/share/keyrings/postgres.gpg.asc ] http://apt.postgresql.org/pub/repos/apt bookworm-pgdg main $PG_MAJOR"; 	case "$dpkgArch" in 		amd64 | arm64 | ppc64el) 			echo "deb $aptRepo" > /etc/apt/sources.list.d/pgdg.list; 			apt-get update; 			;; 		*) 			echo "deb-src $aptRepo" > /etc/apt/sources.list.d/pgdg.list; 						savedAptMark="$(apt-mark showmanual)"; 						tempDir="$(mktemp -d)"; 			cd "$tempDir"; 						apt-get update; 			apt-get install -y --no-install-recommends dpkg-dev; 			echo "deb [ trusted=yes ] file://$tempDir ./" > /etc/apt/sources.list.d/temp.list; 			_update_repo() { 				dpkg-scanpackages . > Packages; 				apt-get -o Acquire::GzipIndexes=false update; 			}; 			_update_repo; 						nproc="$(nproc)"; 			export DEB_BUILD_OPTIONS="nocheck parallel=$nproc"; 			apt-get build-dep -y postgresql-common-dev; 			apt-get source --compile postgresql-common-dev; 			_update_repo; 			apt-get build-dep -y "postgresql-$PG_MAJOR=$PG_VERSION"; 			apt-get source --compile "postgresql-$PG_MAJOR=$PG_VERSION"; 									apt-mark showmanual | xargs apt-mark auto > /dev/null; 			apt-mark manual $savedAptMark; 						ls -lAFh; 			_update_repo; 			grep '^Package: ' Packages; 			cd /; 			;; 	esac; 		apt-get install -y --no-install-recommends postgresql-common; 	sed -ri 's/#(create_main_cluster) .*$/\1 = false/' /etc/postgresql-common/createcluster.conf; 	apt-get install -y --no-install-recommends 		"postgresql-$PG_MAJOR=$PG_VERSION" 	; 		rm -rf /var/lib/apt/lists/*; 		if [ -n "$tempDir" ]; then 		apt-get purge -y --auto-remove; 		rm -rf "$tempDir" /etc/apt/sources.list.d/temp.list; 	fi; 		find /usr -name '*.pyc' -type f -exec bash -c 'for pyc; do dpkg -S "$pyc" &> /dev/null || rm -vf "$pyc"; done' -- '{}' +; 		postgres --version # buildkit
# Sat, 19 Dec 2026 02:41:28 GMT
RUN set -eux; 	dpkg-divert --add --rename --divert "/usr/share/postgresql/postgresql.conf.sample.dpkg" "/usr/share/postgresql/$PG_MAJOR/postgresql.conf.sample"; 	cp -v /usr/share/postgresql/postgresql.conf.sample.dpkg /usr/share/postgresql/postgresql.conf.sample; 	ln -sv ../postgresql.conf.sample "/usr/share/postgresql/$PG_MAJOR/"; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/share/postgresql/postgresql.conf.sample # buildkit
# Sat, 19 Dec 2026 02:41:28 GMT
ENV PGDATA=/var/lib/postgresql/data
# Sat, 19 Dec 2026 02:41:28 GMT
RUN install --verbose --directory --owner postgres --group postgres --mode 1777 "$PGDATA" # buildkit
# Sat, 19 Dec 2026 02:41:28 GMT
VOLUME [/var/lib/postgresql/data]
# Sat, 19 Dec 2026 02:41:28 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:41:28 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Sat, 19 Dec 2026 02:41:28 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:41:28 GMT
STOPSIGNAL SIGINT
# Sat, 19 Dec 2026 02:41:28 GMT
EXPOSE map[5432/tcp:{}]
# Sat, 19 Dec 2026 02:41:28 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:ce502e81c411fea7dc8dc984a1aa077481403e8bf74efaf5e9f0ce2b6882a5f3`  
		Last Modified: Sat, 19 Dec 2026 01:16:22 GMT  
		Size: 29.2 MB (29242517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5c28c512e31a4333de242b6935f1f7055fec8f68c5acbf3679bf09029add00b2`  
		Last Modified: Sat, 19 Dec 2026 02:41:42 GMT  
		Size: 1.3 KB (1325 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3ecdf95cf2fcb0c56927ff66d1c6c35466cce2263fe07b66c677ddbf258a8917`  
		Last Modified: Sat, 19 Dec 2026 02:41:43 GMT  
		Size: 5.0 MB (4966175 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fb3447949d38b9b89d727f03146c7c56c909da9f1c77597912ea9a1e22a18e4c`  
		Last Modified: Sat, 19 Dec 2026 02:41:43 GMT  
		Size: 1.2 MB (1219592 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2bd6801c588cf05ed9f2b18656e2bcae4a219f29d7790a652a7d7146cefdfcd8`  
		Last Modified: Sat, 19 Dec 2026 02:41:43 GMT  
		Size: 8.1 MB (8066567 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c0c8892e557bc434ca8a7cf0012ecaa5731267ba5753228da3b864eac98777b9`  
		Last Modified: Sat, 19 Dec 2026 02:41:44 GMT  
		Size: 1.1 MB (1138415 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84c10895f46c1a6a07b102262631b2b9e3ebdfc3f5352dae379dd2be38e54989`  
		Last Modified: Sat, 19 Dec 2026 02:41:44 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ca70acb6dc42b772ca1a7d2d56689f2dd7b5d43b212678bb48246c82fc7ba00`  
		Last Modified: Sat, 19 Dec 2026 02:41:44 GMT  
		Size: 3.1 KB (3144 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a278ada4c6e26fae31ecc7146aa3ad3e7018f55224faa7fb6afe5cba92ac293`  
		Last Modified: Sat, 19 Dec 2026 02:41:46 GMT  
		Size: 54.4 MB (54416801 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fd1818ab0103e44172b6fec13b68aed19413f27bfaa3e052394c315ed1ac4332`  
		Last Modified: Sat, 19 Dec 2026 02:41:45 GMT  
		Size: 10.0 KB (10018 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:873dad0f02d5afd569f3e98b86bd945ce1c1a753b0cf797c71cc9f8a0fbbf410`  
		Last Modified: Sat, 19 Dec 2026 02:41:45 GMT  
		Size: 167.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef077897162aa20fd636c5c54d0fd0d2b12878f59db96df0d209550119021788`  
		Last Modified: Sat, 19 Dec 2026 02:41:45 GMT  
		Size: 6.2 KB (6172 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d11e64cccc0a5da9c12d516893f22e89aee863c355cbdaca65064bd1de2ae8e5`  
		Last Modified: Sat, 19 Dec 2026 02:41:46 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:16-bookworm` - unknown; unknown

```console
$ docker pull postgres@sha256:e9fa7114d929c553cbf0061b428ab701dde8a4acbff92326302418a77f25065a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.7 MB (5729057 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:58b6e6bb589c8e407760f7248f7fb96cbd68f10d42a3ef7da3d85a1b63d95767`

```dockerfile
```

-	Layers:
	-	`sha256:31806d9ab0611037d919d9ddd7b7a6213b447203d1b139851b29487d1b034d81`  
		Last Modified: Sat, 19 Dec 2026 02:41:43 GMT  
		Size: 5.7 MB (5677545 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3e6ea5318a875ea387dba80ad0f3e6cccc70aa514a5c7e3bdbb8013dc1e6fe83`  
		Last Modified: Sat, 19 Dec 2026 02:41:43 GMT  
		Size: 51.5 KB (51512 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:16-bookworm` - linux; ppc64le

```console
$ docker pull postgres@sha256:936f60d58793ff13243c48bf1461508cfc3a34fd696fd2c03c1356fc9eac44c8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **174.9 MB (174882600 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b4e0639d67978da786db959d6f7df761c0898fdfbb84226274424fbb36b238a9`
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
ENV PG_MAJOR=16
# Sat, 19 Dec 2026 04:26:26 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/lib/postgresql/16/bin
# Sat, 19 Dec 2026 04:26:26 GMT
ENV PG_VERSION=16.16-1.pgdg12+1
# Sat, 19 Dec 2026 04:32:25 GMT
RUN set -ex; 		export PYTHONDONTWRITEBYTECODE=1; 		dpkgArch="$(dpkg --print-architecture)"; 	aptRepo="[ signed-by=/usr/local/share/keyrings/postgres.gpg.asc ] http://apt.postgresql.org/pub/repos/apt bookworm-pgdg main $PG_MAJOR"; 	case "$dpkgArch" in 		amd64 | arm64 | ppc64el) 			echo "deb $aptRepo" > /etc/apt/sources.list.d/pgdg.list; 			apt-get update; 			;; 		*) 			echo "deb-src $aptRepo" > /etc/apt/sources.list.d/pgdg.list; 						savedAptMark="$(apt-mark showmanual)"; 						tempDir="$(mktemp -d)"; 			cd "$tempDir"; 						apt-get update; 			apt-get install -y --no-install-recommends dpkg-dev; 			echo "deb [ trusted=yes ] file://$tempDir ./" > /etc/apt/sources.list.d/temp.list; 			_update_repo() { 				dpkg-scanpackages . > Packages; 				apt-get -o Acquire::GzipIndexes=false update; 			}; 			_update_repo; 						nproc="$(nproc)"; 			export DEB_BUILD_OPTIONS="nocheck parallel=$nproc"; 			apt-get build-dep -y postgresql-common-dev; 			apt-get source --compile postgresql-common-dev; 			_update_repo; 			apt-get build-dep -y "postgresql-$PG_MAJOR=$PG_VERSION"; 			apt-get source --compile "postgresql-$PG_MAJOR=$PG_VERSION"; 									apt-mark showmanual | xargs apt-mark auto > /dev/null; 			apt-mark manual $savedAptMark; 						ls -lAFh; 			_update_repo; 			grep '^Package: ' Packages; 			cd /; 			;; 	esac; 		apt-get install -y --no-install-recommends postgresql-common; 	sed -ri 's/#(create_main_cluster) .*$/\1 = false/' /etc/postgresql-common/createcluster.conf; 	apt-get install -y --no-install-recommends 		"postgresql-$PG_MAJOR=$PG_VERSION" 	; 		rm -rf /var/lib/apt/lists/*; 		if [ -n "$tempDir" ]; then 		apt-get purge -y --auto-remove; 		rm -rf "$tempDir" /etc/apt/sources.list.d/temp.list; 	fi; 		find /usr -name '*.pyc' -type f -exec bash -c 'for pyc; do dpkg -S "$pyc" &> /dev/null || rm -vf "$pyc"; done' -- '{}' +; 		postgres --version # buildkit
# Sat, 19 Dec 2026 04:32:25 GMT
RUN set -eux; 	dpkg-divert --add --rename --divert "/usr/share/postgresql/postgresql.conf.sample.dpkg" "/usr/share/postgresql/$PG_MAJOR/postgresql.conf.sample"; 	cp -v /usr/share/postgresql/postgresql.conf.sample.dpkg /usr/share/postgresql/postgresql.conf.sample; 	ln -sv ../postgresql.conf.sample "/usr/share/postgresql/$PG_MAJOR/"; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/share/postgresql/postgresql.conf.sample # buildkit
# Sat, 19 Dec 2026 04:32:25 GMT
ENV PGDATA=/var/lib/postgresql/data
# Sat, 19 Dec 2026 04:32:26 GMT
RUN install --verbose --directory --owner postgres --group postgres --mode 1777 "$PGDATA" # buildkit
# Sat, 19 Dec 2026 04:32:26 GMT
VOLUME [/var/lib/postgresql/data]
# Sat, 19 Dec 2026 04:32:26 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 04:32:27 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Sat, 19 Dec 2026 04:32:27 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 04:32:27 GMT
STOPSIGNAL SIGINT
# Sat, 19 Dec 2026 04:32:27 GMT
EXPOSE map[5432/tcp:{}]
# Sat, 19 Dec 2026 04:32:27 GMT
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
	-	`sha256:2262586d0a35e0f19ff48db603cff67e8ede72a921c8d18b35da93d2913b8aef`  
		Last Modified: Sat, 19 Dec 2026 04:33:19 GMT  
		Size: 126.8 MB (126844510 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:059a48010fd11810a56a748d7beffed789a9e6ce5225e6d1064c90a945b6295d`  
		Last Modified: Sat, 19 Dec 2026 04:33:15 GMT  
		Size: 10.0 KB (10024 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ac0d36b62bd0d2f572293a807c0df59b3ab489727a7d33864d6f28b094fe615`  
		Last Modified: Sat, 19 Dec 2026 04:33:16 GMT  
		Size: 166.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b706bdcd2e50db4d3793b9ecdb8b0bfb2eb785034fd06329dba76cf900dd0229`  
		Last Modified: Sat, 19 Dec 2026 04:33:16 GMT  
		Size: 6.2 KB (6171 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b608a0826064d6e5d3ac417a0114b57e1e249be57e8a098e699d738f6630d774`  
		Last Modified: Sat, 19 Dec 2026 04:33:17 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:16-bookworm` - unknown; unknown

```console
$ docker pull postgres@sha256:0bde5021c757f7e6fddc969af01f1ce53c2750573191a4fba6a2cc105042166c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.4 MB (6365660 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e8c186fef0b81f95c2d064fd6bf8cbaad66e478812a74cd7d40ed50896dfc38a`

```dockerfile
```

-	Layers:
	-	`sha256:22988396895865ff818e0ec811e96549bf08fcddf6b88ba7550f3d71b3620bfd`  
		Last Modified: Sat, 19 Dec 2026 04:33:16 GMT  
		Size: 6.3 MB (6314048 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4849f997f6f52eac4a81bc9e1e10f374724ea603286535698ee08b22e9a474cd`  
		Last Modified: Sat, 19 Dec 2026 04:33:15 GMT  
		Size: 51.6 KB (51612 bytes)  
		MIME: application/vnd.in-toto+json
