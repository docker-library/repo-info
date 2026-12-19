## `postgres:17-bookworm`

```console
$ docker pull postgres@sha256:b05ed042e6779f57c6a9b67eb475035c254a7ac8b6dfb1280491aa5bd83da3b8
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

### `postgres:17-bookworm` - linux; amd64

```console
$ docker pull postgres@sha256:c971265bf9c7e0a53d124a8d1d08ec8ced4d51476eba8ae119301a925f8b83f5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **162.5 MB (162535928 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:41bd62b1c39c6fc5d2d7d29f684f5a0039f7ffecd215e31a92a807494c201b09`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:31:26 GMT
RUN set -eux; 	groupadd -r postgres --gid=999; 	useradd -r -g postgres --uid=999 --home-dir=/var/lib/postgresql --shell=/bin/bash postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql; 		mkdir -p /usr/local/lib/tmpfiles.d; 	printf '%s\n' 		'd /var/lib/postgresql 1777 postgres postgres' 		'd /run/postgresql 3777 postgres postgres' 		> /usr/local/lib/tmpfiles.d/postgresql-common.conf # buildkit
# Sat, 19 Dec 2026 02:31:30 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		gnupg 		less 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:31:36 GMT
ENV GOSU_VERSION=1.20
# Sat, 19 Dec 2026 02:31:36 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates wget; 	rm -rf /var/lib/apt/lists/*; 	dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Sat, 19 Dec 2026 02:31:40 GMT
RUN set -eux; 	if [ -f /etc/dpkg/dpkg.cfg.d/docker ]; then 		grep -q '/usr/share/locale' /etc/dpkg/dpkg.cfg.d/docker; 		sed -ri '/\/usr\/share\/locale/d' /etc/dpkg/dpkg.cfg.d/docker; 		! grep -q '/usr/share/locale' /etc/dpkg/dpkg.cfg.d/docker; 	fi; 	apt-get update; apt-get install -y --no-install-recommends locales; rm -rf /var/lib/apt/lists/*; 	echo 'en_US.UTF-8 UTF-8' >> /etc/locale.gen; 	locale-gen; 	locale -a | grep 'en_US.utf8' # buildkit
# Sat, 19 Dec 2026 02:31:40 GMT
ENV LANG=en_US.utf8
# Sat, 19 Dec 2026 02:31:42 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libnss-wrapper 		xz-utils 		zstd 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:31:42 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Sat, 19 Dec 2026 02:31:43 GMT
RUN set -ex; 	key='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'; 	export GNUPGHOME="$(mktemp -d)"; 	mkdir -p /usr/local/share/keyrings/; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /usr/local/share/keyrings/postgres.gpg.asc; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:31:43 GMT
ENV PG_MAJOR=17
# Sat, 19 Dec 2026 02:31:43 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/lib/postgresql/17/bin
# Sat, 19 Dec 2026 02:31:43 GMT
ENV PG_VERSION=17.12-1.pgdg12+1
# Sat, 19 Dec 2026 02:31:55 GMT
RUN set -ex; 		export PYTHONDONTWRITEBYTECODE=1; 		dpkgArch="$(dpkg --print-architecture)"; 	aptRepo="[ signed-by=/usr/local/share/keyrings/postgres.gpg.asc ] http://apt.postgresql.org/pub/repos/apt bookworm-pgdg main $PG_MAJOR"; 	case "$dpkgArch" in 		amd64 | arm64 | ppc64el) 			echo "deb $aptRepo" > /etc/apt/sources.list.d/pgdg.list; 			apt-get update; 			;; 		*) 			echo "deb-src $aptRepo" > /etc/apt/sources.list.d/pgdg.list; 						savedAptMark="$(apt-mark showmanual)"; 						tempDir="$(mktemp -d)"; 			cd "$tempDir"; 						apt-get update; 			apt-get install -y --no-install-recommends dpkg-dev; 			echo "deb [ trusted=yes ] file://$tempDir ./" > /etc/apt/sources.list.d/temp.list; 			_update_repo() { 				dpkg-scanpackages . > Packages; 				apt-get -o Acquire::GzipIndexes=false update; 			}; 			_update_repo; 						nproc="$(nproc)"; 			export DEB_BUILD_OPTIONS="nocheck parallel=$nproc"; 			apt-get build-dep -y postgresql-common-dev; 			apt-get source --compile postgresql-common-dev; 			_update_repo; 			apt-get build-dep -y "postgresql-$PG_MAJOR=$PG_VERSION"; 			apt-get source --compile "postgresql-$PG_MAJOR=$PG_VERSION"; 									apt-mark showmanual | xargs apt-mark auto > /dev/null; 			apt-mark manual $savedAptMark; 						ls -lAFh; 			_update_repo; 			grep '^Package: ' Packages; 			cd /; 			;; 	esac; 		apt-get install -y --no-install-recommends postgresql-common; 	sed -ri 's/#(create_main_cluster) .*$/\1 = false/' /etc/postgresql-common/createcluster.conf; 	apt-get install -y --no-install-recommends 		"postgresql-$PG_MAJOR=$PG_VERSION" 	; 		rm -rf /var/lib/apt/lists/*; 		if [ -n "$tempDir" ]; then 		apt-get purge -y --auto-remove; 		rm -rf "$tempDir" /etc/apt/sources.list.d/temp.list; 	fi; 		find /usr -name '*.pyc' -type f -exec bash -c 'for pyc; do dpkg -S "$pyc" &> /dev/null || rm -vf "$pyc"; done' -- '{}' +; 		postgres --version # buildkit
# Sat, 19 Dec 2026 02:31:56 GMT
RUN set -eux; 	dpkg-divert --add --rename --divert "/usr/share/postgresql/postgresql.conf.sample.dpkg" "/usr/share/postgresql/$PG_MAJOR/postgresql.conf.sample"; 	cp -v /usr/share/postgresql/postgresql.conf.sample.dpkg /usr/share/postgresql/postgresql.conf.sample; 	ln -sv ../postgresql.conf.sample "/usr/share/postgresql/$PG_MAJOR/"; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/share/postgresql/postgresql.conf.sample # buildkit
# Sat, 19 Dec 2026 02:31:56 GMT
ENV PGDATA=/var/lib/postgresql/data
# Sat, 19 Dec 2026 02:31:56 GMT
RUN install --verbose --directory --owner postgres --group postgres --mode 1777 "$PGDATA" # buildkit
# Sat, 19 Dec 2026 02:31:56 GMT
VOLUME [/var/lib/postgresql/data]
# Sat, 19 Dec 2026 02:31:56 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:31:56 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Sat, 19 Dec 2026 02:31:56 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:31:56 GMT
STOPSIGNAL SIGINT
# Sat, 19 Dec 2026 02:31:56 GMT
EXPOSE map[5432/tcp:{}]
# Sat, 19 Dec 2026 02:31:56 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:4f533ded413922a274cb1da49863b31e97ccade8007d1238b7644a7534bc3200`  
		Last Modified: Sat, 19 Dec 2026 01:16:14 GMT  
		Size: 28.3 MB (28253783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:874fa737613a5df47658c45526dd5feb9c99eee9a52de4408f3072c41eefffc8`  
		Last Modified: Sat, 19 Dec 2026 02:32:17 GMT  
		Size: 1.3 KB (1325 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9874add2db3640ee3d481763484755726218c79aca3bd71ebdd855f867843b07`  
		Last Modified: Sat, 19 Dec 2026 02:32:17 GMT  
		Size: 4.5 MB (4534340 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:115d934598731909de38f5e2a000e5b3d8f6878930877a087ebd4d8d32cbce84`  
		Last Modified: Sat, 19 Dec 2026 02:32:17 GMT  
		Size: 1.3 MB (1251474 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fd9b637ab687ef7af80d76caac3f97f1bb504ded8365dd1d7b2edd54c82d3c57`  
		Last Modified: Sat, 19 Dec 2026 02:32:17 GMT  
		Size: 8.1 MB (8066544 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f6e645526191385a508eba49a32a194a5c41b879dd03c8c008529733e684767`  
		Last Modified: Sat, 19 Dec 2026 02:32:18 GMT  
		Size: 1.2 MB (1197409 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4bf4895930ec80e784a78b292f5f9dc7d8340eb2d6a254c4ce153f7cb8e9057a`  
		Last Modified: Sat, 19 Dec 2026 02:32:18 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1a22273b9e846e49858c695a57e411629b3a156f42062a83e754f54d2715be3d`  
		Last Modified: Sat, 19 Dec 2026 02:32:18 GMT  
		Size: 3.1 KB (3140 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1dd8efd4222518d4e04ad9ccccf61ecbe6967ac540f41c981d624d564a378b34`  
		Last Modified: Sat, 19 Dec 2026 02:32:21 GMT  
		Size: 119.2 MB (119210920 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f439c8fcacb431819017d83ef0b8ab37b9d41d9cfef206c43b03adfba08e2160`  
		Last Modified: Sat, 19 Dec 2026 02:32:19 GMT  
		Size: 10.4 KB (10353 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3e74bd71323f524ee712a2d1bbf2ca99d0e7ce49703ea21145a070449de85f24`  
		Last Modified: Sat, 19 Dec 2026 02:32:20 GMT  
		Size: 167.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e83aa9dfadac24066416c0c323ae69282d09ba7188feddbe011f40dba525e891`  
		Last Modified: Sat, 19 Dec 2026 02:32:20 GMT  
		Size: 6.2 KB (6172 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e0d4d13ac81ecfc0e92fb7048ddad1b871edd940a9e4fa1fa0643db9b8f87604`  
		Last Modified: Sat, 19 Dec 2026 02:32:20 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:17-bookworm` - unknown; unknown

```console
$ docker pull postgres@sha256:65c002e82b75045e3ea5991eb81af23349702669d411f4a2aa51e8e95a36038a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.4 MB (6385167 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9f076ec608b8a790c425bea6e70de3eb3981f144a19808a21e4f49efc62f3eff`

```dockerfile
```

-	Layers:
	-	`sha256:b1b9bcb7cfda7090b492e755cb0b43516fe49fef9b942891560ccd38f23027ee`  
		Last Modified: Sat, 19 Dec 2026 02:32:17 GMT  
		Size: 6.3 MB (6333607 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3472b64864e3d317447b0a35562188da9549371cabc3bf0e66f1517a3fe47b95`  
		Last Modified: Sat, 19 Dec 2026 02:32:17 GMT  
		Size: 51.6 KB (51560 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:17-bookworm` - linux; arm variant v7

```console
$ docker pull postgres@sha256:1ab9f4e0821394d01c6bdf97170c0c957511a6dfdc4ac207aa97b0c64837aaa8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **88.7 MB (88697695 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:50107de702dc72e4d6c90606cef222fe045d970894e0db5cfc56f94c980221ec`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:04:41 GMT
RUN set -eux; 	groupadd -r postgres --gid=999; 	useradd -r -g postgres --uid=999 --home-dir=/var/lib/postgresql --shell=/bin/bash postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql; 		mkdir -p /usr/local/lib/tmpfiles.d; 	printf '%s\n' 		'd /var/lib/postgresql 1777 postgres postgres' 		'd /run/postgresql 3777 postgres postgres' 		> /usr/local/lib/tmpfiles.d/postgresql-common.conf # buildkit
# Sat, 19 Dec 2026 03:04:46 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		gnupg 		less 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:04:54 GMT
ENV GOSU_VERSION=1.20
# Sat, 19 Dec 2026 03:04:54 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates wget; 	rm -rf /var/lib/apt/lists/*; 	dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Sat, 19 Dec 2026 03:05:00 GMT
RUN set -eux; 	if [ -f /etc/dpkg/dpkg.cfg.d/docker ]; then 		grep -q '/usr/share/locale' /etc/dpkg/dpkg.cfg.d/docker; 		sed -ri '/\/usr\/share\/locale/d' /etc/dpkg/dpkg.cfg.d/docker; 		! grep -q '/usr/share/locale' /etc/dpkg/dpkg.cfg.d/docker; 	fi; 	apt-get update; apt-get install -y --no-install-recommends locales; rm -rf /var/lib/apt/lists/*; 	echo 'en_US.UTF-8 UTF-8' >> /etc/locale.gen; 	locale-gen; 	locale -a | grep 'en_US.utf8' # buildkit
# Sat, 19 Dec 2026 03:05:00 GMT
ENV LANG=en_US.utf8
# Sat, 19 Dec 2026 03:05:04 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libnss-wrapper 		xz-utils 		zstd 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:05:04 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Sat, 19 Dec 2026 03:05:04 GMT
RUN set -ex; 	key='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'; 	export GNUPGHOME="$(mktemp -d)"; 	mkdir -p /usr/local/share/keyrings/; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /usr/local/share/keyrings/postgres.gpg.asc; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 03:05:04 GMT
ENV PG_MAJOR=17
# Sat, 19 Dec 2026 03:05:04 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/lib/postgresql/17/bin
# Sat, 19 Dec 2026 03:05:04 GMT
ENV PG_VERSION=17.12-1.pgdg12+1
# Sat, 19 Dec 2026 03:16:28 GMT
RUN set -ex; 		export PYTHONDONTWRITEBYTECODE=1; 		dpkgArch="$(dpkg --print-architecture)"; 	aptRepo="[ signed-by=/usr/local/share/keyrings/postgres.gpg.asc ] http://apt.postgresql.org/pub/repos/apt bookworm-pgdg main $PG_MAJOR"; 	case "$dpkgArch" in 		amd64 | arm64 | ppc64el) 			echo "deb $aptRepo" > /etc/apt/sources.list.d/pgdg.list; 			apt-get update; 			;; 		*) 			echo "deb-src $aptRepo" > /etc/apt/sources.list.d/pgdg.list; 						savedAptMark="$(apt-mark showmanual)"; 						tempDir="$(mktemp -d)"; 			cd "$tempDir"; 						apt-get update; 			apt-get install -y --no-install-recommends dpkg-dev; 			echo "deb [ trusted=yes ] file://$tempDir ./" > /etc/apt/sources.list.d/temp.list; 			_update_repo() { 				dpkg-scanpackages . > Packages; 				apt-get -o Acquire::GzipIndexes=false update; 			}; 			_update_repo; 						nproc="$(nproc)"; 			export DEB_BUILD_OPTIONS="nocheck parallel=$nproc"; 			apt-get build-dep -y postgresql-common-dev; 			apt-get source --compile postgresql-common-dev; 			_update_repo; 			apt-get build-dep -y "postgresql-$PG_MAJOR=$PG_VERSION"; 			apt-get source --compile "postgresql-$PG_MAJOR=$PG_VERSION"; 									apt-mark showmanual | xargs apt-mark auto > /dev/null; 			apt-mark manual $savedAptMark; 						ls -lAFh; 			_update_repo; 			grep '^Package: ' Packages; 			cd /; 			;; 	esac; 		apt-get install -y --no-install-recommends postgresql-common; 	sed -ri 's/#(create_main_cluster) .*$/\1 = false/' /etc/postgresql-common/createcluster.conf; 	apt-get install -y --no-install-recommends 		"postgresql-$PG_MAJOR=$PG_VERSION" 	; 		rm -rf /var/lib/apt/lists/*; 		if [ -n "$tempDir" ]; then 		apt-get purge -y --auto-remove; 		rm -rf "$tempDir" /etc/apt/sources.list.d/temp.list; 	fi; 		find /usr -name '*.pyc' -type f -exec bash -c 'for pyc; do dpkg -S "$pyc" &> /dev/null || rm -vf "$pyc"; done' -- '{}' +; 		postgres --version # buildkit
# Sat, 19 Dec 2026 03:16:28 GMT
RUN set -eux; 	dpkg-divert --add --rename --divert "/usr/share/postgresql/postgresql.conf.sample.dpkg" "/usr/share/postgresql/$PG_MAJOR/postgresql.conf.sample"; 	cp -v /usr/share/postgresql/postgresql.conf.sample.dpkg /usr/share/postgresql/postgresql.conf.sample; 	ln -sv ../postgresql.conf.sample "/usr/share/postgresql/$PG_MAJOR/"; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/share/postgresql/postgresql.conf.sample # buildkit
# Sat, 19 Dec 2026 03:16:28 GMT
ENV PGDATA=/var/lib/postgresql/data
# Sat, 19 Dec 2026 03:16:28 GMT
RUN install --verbose --directory --owner postgres --group postgres --mode 1777 "$PGDATA" # buildkit
# Sat, 19 Dec 2026 03:16:28 GMT
VOLUME [/var/lib/postgresql/data]
# Sat, 19 Dec 2026 03:16:29 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 03:16:29 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Sat, 19 Dec 2026 03:16:29 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 03:16:29 GMT
STOPSIGNAL SIGINT
# Sat, 19 Dec 2026 03:16:29 GMT
EXPOSE map[5432/tcp:{}]
# Sat, 19 Dec 2026 03:16:29 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:a126e0a0ce2b104ead657bb5f53a33d62e864479a04749d8b19c47b0d5aaceb9`  
		Last Modified: Sat, 19 Dec 2026 01:15:04 GMT  
		Size: 24.0 MB (23965348 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0a1a6e78772c822716cf9f196abfa5789def14634824d51fdc083a440b9c4015`  
		Last Modified: Sat, 19 Dec 2026 03:16:44 GMT  
		Size: 1.3 KB (1324 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2ba541866c4a98bd1cdd617602c00f50a34982fb1a12b340e5e183d303cf32a4`  
		Last Modified: Sat, 19 Dec 2026 03:16:44 GMT  
		Size: 3.7 MB (3742569 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a1fb13b3bbaf11ab7c5447fcecdd523a0171c8168d189977bfd2869b8921c306`  
		Last Modified: Sat, 19 Dec 2026 03:16:44 GMT  
		Size: 1.2 MB (1217406 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1876602c75d79dc3b3dc415e0a9e43d55d91bf7b6458a6dc16132d74c66f3edf`  
		Last Modified: Sat, 19 Dec 2026 03:16:45 GMT  
		Size: 8.1 MB (8066482 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa46fa752dc48a01de1176db922658ed2a22edb44f0d20eaf6341fe01de1964d`  
		Last Modified: Sat, 19 Dec 2026 03:16:45 GMT  
		Size: 1.1 MB (1068233 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba5fe7a26427f931121166b5155af06cc8ad338d02f5c0c607db4d9de684957c`  
		Last Modified: Sat, 19 Dec 2026 03:16:46 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:abe2433d276c9578060a6dadc8fdb8a42ee260c56e3f17bbf4fc934f02bf2bad`  
		Last Modified: Sat, 19 Dec 2026 03:16:46 GMT  
		Size: 3.1 KB (3139 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7e4a8bd178dd141930b596eb0b289ea00aeaa5a0e92be775915e435f6792ab1d`  
		Last Modified: Sat, 19 Dec 2026 03:16:47 GMT  
		Size: 50.6 MB (50616201 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c0b6b9932a0d2d3ebf34e3dc09e8c0f2a78e0600b023851d815a8896b7b07d0`  
		Last Modified: Sat, 19 Dec 2026 03:16:47 GMT  
		Size: 10.4 KB (10354 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d861ff5f53a0975dc7654386251156aba11cfb389ee8224733351d45608a5bd7`  
		Last Modified: Sat, 19 Dec 2026 03:16:47 GMT  
		Size: 167.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dbe3694af87afe585beb55c8efc2f7da080c9b7cfaf17aa477b6227e0431916a`  
		Last Modified: Sat, 19 Dec 2026 03:16:47 GMT  
		Size: 6.2 KB (6171 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8d0a8627312af0a36736fc74483f8d69128fe6d33137d4734a77c3dcb8bfcedd`  
		Last Modified: Sat, 19 Dec 2026 03:16:48 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:17-bookworm` - unknown; unknown

```console
$ docker pull postgres@sha256:59f56523d5dd0dfc594c917f381dd294239331a137d24c7ce0a671d1b601a6e1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.8 MB (5750871 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fd8e807d4d481c423719458086f9e3deb0ce8f9aa0facc4445b5e26daf7f9488`

```dockerfile
```

-	Layers:
	-	`sha256:7582e338f1e0b5f4d222e71999925cb2707b48991c8ba5efc5a008a3d046ac35`  
		Last Modified: Sat, 19 Dec 2026 03:16:47 GMT  
		Size: 5.7 MB (5699123 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5e5a6e617321d914b0399a3b8dc00ad13bba54784548d551116263024447c310`  
		Last Modified: Sat, 19 Dec 2026 03:16:44 GMT  
		Size: 51.7 KB (51748 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:17-bookworm` - linux; arm64 variant v8

```console
$ docker pull postgres@sha256:b8c48310284a3933076303c9dec9aaab124e08ffd58d974a6241487a8860f23f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **160.4 MB (160437774 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:943ee40f960dd5a990c54e1384cfef9a9b82fcc6cdae37667032df1a9174d976`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:35:23 GMT
RUN set -eux; 	groupadd -r postgres --gid=999; 	useradd -r -g postgres --uid=999 --home-dir=/var/lib/postgresql --shell=/bin/bash postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql; 		mkdir -p /usr/local/lib/tmpfiles.d; 	printf '%s\n' 		'd /var/lib/postgresql 1777 postgres postgres' 		'd /run/postgresql 3777 postgres postgres' 		> /usr/local/lib/tmpfiles.d/postgresql-common.conf # buildkit
# Sat, 19 Dec 2026 02:35:27 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		gnupg 		less 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:35:34 GMT
ENV GOSU_VERSION=1.20
# Sat, 19 Dec 2026 02:35:34 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates wget; 	rm -rf /var/lib/apt/lists/*; 	dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Sat, 19 Dec 2026 02:35:38 GMT
RUN set -eux; 	if [ -f /etc/dpkg/dpkg.cfg.d/docker ]; then 		grep -q '/usr/share/locale' /etc/dpkg/dpkg.cfg.d/docker; 		sed -ri '/\/usr\/share\/locale/d' /etc/dpkg/dpkg.cfg.d/docker; 		! grep -q '/usr/share/locale' /etc/dpkg/dpkg.cfg.d/docker; 	fi; 	apt-get update; apt-get install -y --no-install-recommends locales; rm -rf /var/lib/apt/lists/*; 	echo 'en_US.UTF-8 UTF-8' >> /etc/locale.gen; 	locale-gen; 	locale -a | grep 'en_US.utf8' # buildkit
# Sat, 19 Dec 2026 02:35:38 GMT
ENV LANG=en_US.utf8
# Sat, 19 Dec 2026 02:35:41 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libnss-wrapper 		xz-utils 		zstd 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:35:41 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Sat, 19 Dec 2026 02:35:42 GMT
RUN set -ex; 	key='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'; 	export GNUPGHOME="$(mktemp -d)"; 	mkdir -p /usr/local/share/keyrings/; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /usr/local/share/keyrings/postgres.gpg.asc; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:35:42 GMT
ENV PG_MAJOR=17
# Sat, 19 Dec 2026 02:35:42 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/lib/postgresql/17/bin
# Sat, 19 Dec 2026 02:35:42 GMT
ENV PG_VERSION=17.12-1.pgdg12+1
# Sat, 19 Dec 2026 02:35:56 GMT
RUN set -ex; 		export PYTHONDONTWRITEBYTECODE=1; 		dpkgArch="$(dpkg --print-architecture)"; 	aptRepo="[ signed-by=/usr/local/share/keyrings/postgres.gpg.asc ] http://apt.postgresql.org/pub/repos/apt bookworm-pgdg main $PG_MAJOR"; 	case "$dpkgArch" in 		amd64 | arm64 | ppc64el) 			echo "deb $aptRepo" > /etc/apt/sources.list.d/pgdg.list; 			apt-get update; 			;; 		*) 			echo "deb-src $aptRepo" > /etc/apt/sources.list.d/pgdg.list; 						savedAptMark="$(apt-mark showmanual)"; 						tempDir="$(mktemp -d)"; 			cd "$tempDir"; 						apt-get update; 			apt-get install -y --no-install-recommends dpkg-dev; 			echo "deb [ trusted=yes ] file://$tempDir ./" > /etc/apt/sources.list.d/temp.list; 			_update_repo() { 				dpkg-scanpackages . > Packages; 				apt-get -o Acquire::GzipIndexes=false update; 			}; 			_update_repo; 						nproc="$(nproc)"; 			export DEB_BUILD_OPTIONS="nocheck parallel=$nproc"; 			apt-get build-dep -y postgresql-common-dev; 			apt-get source --compile postgresql-common-dev; 			_update_repo; 			apt-get build-dep -y "postgresql-$PG_MAJOR=$PG_VERSION"; 			apt-get source --compile "postgresql-$PG_MAJOR=$PG_VERSION"; 									apt-mark showmanual | xargs apt-mark auto > /dev/null; 			apt-mark manual $savedAptMark; 						ls -lAFh; 			_update_repo; 			grep '^Package: ' Packages; 			cd /; 			;; 	esac; 		apt-get install -y --no-install-recommends postgresql-common; 	sed -ri 's/#(create_main_cluster) .*$/\1 = false/' /etc/postgresql-common/createcluster.conf; 	apt-get install -y --no-install-recommends 		"postgresql-$PG_MAJOR=$PG_VERSION" 	; 		rm -rf /var/lib/apt/lists/*; 		if [ -n "$tempDir" ]; then 		apt-get purge -y --auto-remove; 		rm -rf "$tempDir" /etc/apt/sources.list.d/temp.list; 	fi; 		find /usr -name '*.pyc' -type f -exec bash -c 'for pyc; do dpkg -S "$pyc" &> /dev/null || rm -vf "$pyc"; done' -- '{}' +; 		postgres --version # buildkit
# Sat, 19 Dec 2026 02:35:56 GMT
RUN set -eux; 	dpkg-divert --add --rename --divert "/usr/share/postgresql/postgresql.conf.sample.dpkg" "/usr/share/postgresql/$PG_MAJOR/postgresql.conf.sample"; 	cp -v /usr/share/postgresql/postgresql.conf.sample.dpkg /usr/share/postgresql/postgresql.conf.sample; 	ln -sv ../postgresql.conf.sample "/usr/share/postgresql/$PG_MAJOR/"; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/share/postgresql/postgresql.conf.sample # buildkit
# Sat, 19 Dec 2026 02:35:56 GMT
ENV PGDATA=/var/lib/postgresql/data
# Sat, 19 Dec 2026 02:35:56 GMT
RUN install --verbose --directory --owner postgres --group postgres --mode 1777 "$PGDATA" # buildkit
# Sat, 19 Dec 2026 02:35:56 GMT
VOLUME [/var/lib/postgresql/data]
# Sat, 19 Dec 2026 02:35:56 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:35:56 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Sat, 19 Dec 2026 02:35:56 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:35:56 GMT
STOPSIGNAL SIGINT
# Sat, 19 Dec 2026 02:35:56 GMT
EXPOSE map[5432/tcp:{}]
# Sat, 19 Dec 2026 02:35:56 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:e8aec582d9747d2837a39db4c7b4a443b1e28562159b1ad600f6237f25b83900`  
		Last Modified: Sat, 19 Dec 2026 01:15:56 GMT  
		Size: 28.2 MB (28154115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3321d3a2281560334a9b36a1a1888e612cd13b9112dfd1b045c0b942f9ea1ba5`  
		Last Modified: Sat, 19 Dec 2026 02:36:18 GMT  
		Size: 1.3 KB (1324 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dcb6acf1b3ee30fa1c13b1f801ede95b9792e59f8c6374b090a86bcd72c4eb29`  
		Last Modified: Sat, 19 Dec 2026 02:36:18 GMT  
		Size: 4.5 MB (4519537 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:802befafc5af75006b675325d735c7ce8c71c358759bda8704f4cbdfa5282f30`  
		Last Modified: Sat, 19 Dec 2026 02:36:19 GMT  
		Size: 1.2 MB (1204640 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4263c2fa9f688f27afb2e32ee1ee4a234d7a1444a691223328832577821e9196`  
		Last Modified: Sat, 19 Dec 2026 02:36:19 GMT  
		Size: 8.1 MB (8066574 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1001c1925a24d17b68e078cd379ec6a4ac8bf14cb32e7b45a3b027e419435b3e`  
		Last Modified: Sat, 19 Dec 2026 02:36:20 GMT  
		Size: 1.1 MB (1112909 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f05972c1e49c9a9ad45ef73cd2605db118b802b306cf32bc923452fb49368c7a`  
		Last Modified: Sat, 19 Dec 2026 02:36:20 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:77a8e1fe1413372f91b135082dba0cb507c482033d00bb542f6e9b512d309974`  
		Last Modified: Sat, 19 Dec 2026 02:36:20 GMT  
		Size: 3.1 KB (3144 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6b1cf2d92dc080a4671a83f054a165238194c8dd3565c4f1281da2b2b11546b4`  
		Last Modified: Sat, 19 Dec 2026 02:36:22 GMT  
		Size: 117.4 MB (117358539 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a545a12ae2db27b895c24352fa029904fe74420f5f2eee3bdb2de7d50ebb22d`  
		Last Modified: Sat, 19 Dec 2026 02:36:21 GMT  
		Size: 10.4 KB (10351 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25639b714be606d924777030c24eeab9e51811150722d9b39489a2bba50f9eb1`  
		Last Modified: Sat, 19 Dec 2026 02:36:21 GMT  
		Size: 166.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba4e78462414a8835582b5e2f4773a7d7c195eca54f16284b1b42180501dc008`  
		Last Modified: Sat, 19 Dec 2026 02:36:21 GMT  
		Size: 6.2 KB (6174 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f9b5e010207f3bc77caff66b62be681dc7d70b7b836289fa2e75331623631f1d`  
		Last Modified: Sat, 19 Dec 2026 02:36:22 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:17-bookworm` - unknown; unknown

```console
$ docker pull postgres@sha256:d4ae2b60e78e6a0c5e01492dc9ab187d51886fcace8d1254f8cd6d051fc2454d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.4 MB (6391720 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:28c42216201d7c6f92fa9f809d8baba0c8a4ccb37b347dcba67fb6547d824871`

```dockerfile
```

-	Layers:
	-	`sha256:f1ab31a63b38639d8268eac80438c616cc0b905673288240bf0c1fbb635ae2c8`  
		Last Modified: Sat, 19 Dec 2026 02:36:19 GMT  
		Size: 6.3 MB (6339931 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:efdd6a884927b4a6ae898e1d2c640e22894a2f7c1ce99630d1c32c467635aaed`  
		Last Modified: Sat, 19 Dec 2026 02:36:18 GMT  
		Size: 51.8 KB (51789 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:17-bookworm` - linux; 386

```console
$ docker pull postgres@sha256:454628f8f0c9df244daf8e2debf0ddd58d945e5c4708055219a88f064ac3735b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **99.9 MB (99886133 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c005b3e4b521f9362640883e240e5b78b6cb1178910e0bfc4e171d71cdd9fa5d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:32:30 GMT
RUN set -eux; 	groupadd -r postgres --gid=999; 	useradd -r -g postgres --uid=999 --home-dir=/var/lib/postgresql --shell=/bin/bash postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql; 		mkdir -p /usr/local/lib/tmpfiles.d; 	printf '%s\n' 		'd /var/lib/postgresql 1777 postgres postgres' 		'd /run/postgresql 3777 postgres postgres' 		> /usr/local/lib/tmpfiles.d/postgresql-common.conf # buildkit
# Sat, 19 Dec 2026 02:32:36 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		gnupg 		less 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:32:43 GMT
ENV GOSU_VERSION=1.20
# Sat, 19 Dec 2026 02:32:43 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates wget; 	rm -rf /var/lib/apt/lists/*; 	dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Sat, 19 Dec 2026 02:32:48 GMT
RUN set -eux; 	if [ -f /etc/dpkg/dpkg.cfg.d/docker ]; then 		grep -q '/usr/share/locale' /etc/dpkg/dpkg.cfg.d/docker; 		sed -ri '/\/usr\/share\/locale/d' /etc/dpkg/dpkg.cfg.d/docker; 		! grep -q '/usr/share/locale' /etc/dpkg/dpkg.cfg.d/docker; 	fi; 	apt-get update; apt-get install -y --no-install-recommends locales; rm -rf /var/lib/apt/lists/*; 	echo 'en_US.UTF-8 UTF-8' >> /etc/locale.gen; 	locale-gen; 	locale -a | grep 'en_US.utf8' # buildkit
# Sat, 19 Dec 2026 02:32:48 GMT
ENV LANG=en_US.utf8
# Sat, 19 Dec 2026 02:32:51 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libnss-wrapper 		xz-utils 		zstd 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:32:51 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Sat, 19 Dec 2026 02:32:52 GMT
RUN set -ex; 	key='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'; 	export GNUPGHOME="$(mktemp -d)"; 	mkdir -p /usr/local/share/keyrings/; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /usr/local/share/keyrings/postgres.gpg.asc; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:32:52 GMT
ENV PG_MAJOR=17
# Sat, 19 Dec 2026 02:32:52 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/lib/postgresql/17/bin
# Sat, 19 Dec 2026 02:32:52 GMT
ENV PG_VERSION=17.12-1.pgdg12+1
# Sat, 19 Dec 2026 02:42:13 GMT
RUN set -ex; 		export PYTHONDONTWRITEBYTECODE=1; 		dpkgArch="$(dpkg --print-architecture)"; 	aptRepo="[ signed-by=/usr/local/share/keyrings/postgres.gpg.asc ] http://apt.postgresql.org/pub/repos/apt bookworm-pgdg main $PG_MAJOR"; 	case "$dpkgArch" in 		amd64 | arm64 | ppc64el) 			echo "deb $aptRepo" > /etc/apt/sources.list.d/pgdg.list; 			apt-get update; 			;; 		*) 			echo "deb-src $aptRepo" > /etc/apt/sources.list.d/pgdg.list; 						savedAptMark="$(apt-mark showmanual)"; 						tempDir="$(mktemp -d)"; 			cd "$tempDir"; 						apt-get update; 			apt-get install -y --no-install-recommends dpkg-dev; 			echo "deb [ trusted=yes ] file://$tempDir ./" > /etc/apt/sources.list.d/temp.list; 			_update_repo() { 				dpkg-scanpackages . > Packages; 				apt-get -o Acquire::GzipIndexes=false update; 			}; 			_update_repo; 						nproc="$(nproc)"; 			export DEB_BUILD_OPTIONS="nocheck parallel=$nproc"; 			apt-get build-dep -y postgresql-common-dev; 			apt-get source --compile postgresql-common-dev; 			_update_repo; 			apt-get build-dep -y "postgresql-$PG_MAJOR=$PG_VERSION"; 			apt-get source --compile "postgresql-$PG_MAJOR=$PG_VERSION"; 									apt-mark showmanual | xargs apt-mark auto > /dev/null; 			apt-mark manual $savedAptMark; 						ls -lAFh; 			_update_repo; 			grep '^Package: ' Packages; 			cd /; 			;; 	esac; 		apt-get install -y --no-install-recommends postgresql-common; 	sed -ri 's/#(create_main_cluster) .*$/\1 = false/' /etc/postgresql-common/createcluster.conf; 	apt-get install -y --no-install-recommends 		"postgresql-$PG_MAJOR=$PG_VERSION" 	; 		rm -rf /var/lib/apt/lists/*; 		if [ -n "$tempDir" ]; then 		apt-get purge -y --auto-remove; 		rm -rf "$tempDir" /etc/apt/sources.list.d/temp.list; 	fi; 		find /usr -name '*.pyc' -type f -exec bash -c 'for pyc; do dpkg -S "$pyc" &> /dev/null || rm -vf "$pyc"; done' -- '{}' +; 		postgres --version # buildkit
# Sat, 19 Dec 2026 02:42:14 GMT
RUN set -eux; 	dpkg-divert --add --rename --divert "/usr/share/postgresql/postgresql.conf.sample.dpkg" "/usr/share/postgresql/$PG_MAJOR/postgresql.conf.sample"; 	cp -v /usr/share/postgresql/postgresql.conf.sample.dpkg /usr/share/postgresql/postgresql.conf.sample; 	ln -sv ../postgresql.conf.sample "/usr/share/postgresql/$PG_MAJOR/"; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/share/postgresql/postgresql.conf.sample # buildkit
# Sat, 19 Dec 2026 02:42:14 GMT
ENV PGDATA=/var/lib/postgresql/data
# Sat, 19 Dec 2026 02:42:14 GMT
RUN install --verbose --directory --owner postgres --group postgres --mode 1777 "$PGDATA" # buildkit
# Sat, 19 Dec 2026 02:42:14 GMT
VOLUME [/var/lib/postgresql/data]
# Sat, 19 Dec 2026 02:42:14 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:42:14 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Sat, 19 Dec 2026 02:42:14 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:42:14 GMT
STOPSIGNAL SIGINT
# Sat, 19 Dec 2026 02:42:14 GMT
EXPOSE map[5432/tcp:{}]
# Sat, 19 Dec 2026 02:42:14 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:ce502e81c411fea7dc8dc984a1aa077481403e8bf74efaf5e9f0ce2b6882a5f3`  
		Last Modified: Sat, 19 Dec 2026 01:16:22 GMT  
		Size: 29.2 MB (29242517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:714938f540a49bab23c2d5adffcaedb03319553da0e1d381e2d4c8143e9c52d1`  
		Last Modified: Sat, 19 Dec 2026 02:42:30 GMT  
		Size: 1.3 KB (1326 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5c3b43bba328fa3c2499b42abe92528b8f19b384033810803bb2f35ea1fa60fd`  
		Last Modified: Sat, 19 Dec 2026 02:42:30 GMT  
		Size: 5.0 MB (4966137 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e3f3ec16ddfb20fe287ba942f387cac6a2627cc65076b504ecad614af3912d6`  
		Last Modified: Sat, 19 Dec 2026 02:42:30 GMT  
		Size: 1.2 MB (1219590 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bb29f3cbd51ee1a72daf41e3fce21054423ac3ea023a4191585aee9f6a825cf3`  
		Last Modified: Sat, 19 Dec 2026 02:42:30 GMT  
		Size: 8.1 MB (8066564 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4991d6492f49300892c36f7b650362a0490d17cbafd2bb04ee5f8c5998526d6`  
		Last Modified: Sat, 19 Dec 2026 02:42:31 GMT  
		Size: 1.1 MB (1138421 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:768f3706396aa81f13861dfd37e06ffa6df04dba6d908b0da7fe0f21638e5d26`  
		Last Modified: Sat, 19 Dec 2026 02:42:31 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d78c5557e38158943298e6ec6f05e96b99d2981f8e8d50939e1a7b9420c5b4b5`  
		Last Modified: Sat, 19 Dec 2026 02:42:32 GMT  
		Size: 3.1 KB (3144 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7b4a74b96121118ca73165fb55f7da0268659631cd058805eaa387e774eb8fff`  
		Last Modified: Sat, 19 Dec 2026 02:42:33 GMT  
		Size: 55.2 MB (55231435 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c19ea44b129169398d0a36efb1bde2b3e92362e6f703253d2819d3679bfe68b4`  
		Last Modified: Sat, 19 Dec 2026 02:42:32 GMT  
		Size: 10.4 KB (10357 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7c9736491cd47f09415048f0df5d1c35aadd869a63bfe5c1caf93b894140eb6f`  
		Last Modified: Sat, 19 Dec 2026 02:42:32 GMT  
		Size: 166.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f33fb3ef6a3b6e0af2e7e0185ea20c8c2f2ba82a710c9099479e7fd08bb9fd24`  
		Last Modified: Sat, 19 Dec 2026 02:42:33 GMT  
		Size: 6.2 KB (6175 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b66d2e5e0a52f43e6906b47ec0069d471134bd3fccf424cf656094bafbe24ab1`  
		Last Modified: Sat, 19 Dec 2026 02:42:33 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:17-bookworm` - unknown; unknown

```console
$ docker pull postgres@sha256:c1fdf2091e15f15b01537b36a7562568cbd0a8f7ecaafae71d9844143fed950f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.7 MB (5745759 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5c785a28a1258b5b30e9bb5ff98e23669d6e13e93706fffb8a3939213e1d81c3`

```dockerfile
```

-	Layers:
	-	`sha256:c68262de3988b1b44a2a17aa3a1c88c315c8e55ebc019d704bed828df3d54d1f`  
		Last Modified: Sat, 19 Dec 2026 02:42:30 GMT  
		Size: 5.7 MB (5694247 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ab78a7989b781d11c13d7874990b6237a07ab3db4671b493fd66e569532137fd`  
		Last Modified: Sat, 19 Dec 2026 02:42:30 GMT  
		Size: 51.5 KB (51512 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:17-bookworm` - linux; ppc64le

```console
$ docker pull postgres@sha256:0a366e17df61c9ea153ab9c2bad037e7f6cc3fc0c44f475573ee0fa3161605a7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **176.1 MB (176087997 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:548979aa7c24998a8b215cb434835c2b385b97476163b57093d9974ffabd911e`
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
ENV PG_MAJOR=17
# Sat, 19 Dec 2026 04:26:26 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/lib/postgresql/17/bin
# Sat, 19 Dec 2026 04:26:26 GMT
ENV PG_VERSION=17.12-1.pgdg12+1
# Sat, 19 Dec 2026 04:30:42 GMT
RUN set -ex; 		export PYTHONDONTWRITEBYTECODE=1; 		dpkgArch="$(dpkg --print-architecture)"; 	aptRepo="[ signed-by=/usr/local/share/keyrings/postgres.gpg.asc ] http://apt.postgresql.org/pub/repos/apt bookworm-pgdg main $PG_MAJOR"; 	case "$dpkgArch" in 		amd64 | arm64 | ppc64el) 			echo "deb $aptRepo" > /etc/apt/sources.list.d/pgdg.list; 			apt-get update; 			;; 		*) 			echo "deb-src $aptRepo" > /etc/apt/sources.list.d/pgdg.list; 						savedAptMark="$(apt-mark showmanual)"; 						tempDir="$(mktemp -d)"; 			cd "$tempDir"; 						apt-get update; 			apt-get install -y --no-install-recommends dpkg-dev; 			echo "deb [ trusted=yes ] file://$tempDir ./" > /etc/apt/sources.list.d/temp.list; 			_update_repo() { 				dpkg-scanpackages . > Packages; 				apt-get -o Acquire::GzipIndexes=false update; 			}; 			_update_repo; 						nproc="$(nproc)"; 			export DEB_BUILD_OPTIONS="nocheck parallel=$nproc"; 			apt-get build-dep -y postgresql-common-dev; 			apt-get source --compile postgresql-common-dev; 			_update_repo; 			apt-get build-dep -y "postgresql-$PG_MAJOR=$PG_VERSION"; 			apt-get source --compile "postgresql-$PG_MAJOR=$PG_VERSION"; 									apt-mark showmanual | xargs apt-mark auto > /dev/null; 			apt-mark manual $savedAptMark; 						ls -lAFh; 			_update_repo; 			grep '^Package: ' Packages; 			cd /; 			;; 	esac; 		apt-get install -y --no-install-recommends postgresql-common; 	sed -ri 's/#(create_main_cluster) .*$/\1 = false/' /etc/postgresql-common/createcluster.conf; 	apt-get install -y --no-install-recommends 		"postgresql-$PG_MAJOR=$PG_VERSION" 	; 		rm -rf /var/lib/apt/lists/*; 		if [ -n "$tempDir" ]; then 		apt-get purge -y --auto-remove; 		rm -rf "$tempDir" /etc/apt/sources.list.d/temp.list; 	fi; 		find /usr -name '*.pyc' -type f -exec bash -c 'for pyc; do dpkg -S "$pyc" &> /dev/null || rm -vf "$pyc"; done' -- '{}' +; 		postgres --version # buildkit
# Sat, 19 Dec 2026 04:30:42 GMT
RUN set -eux; 	dpkg-divert --add --rename --divert "/usr/share/postgresql/postgresql.conf.sample.dpkg" "/usr/share/postgresql/$PG_MAJOR/postgresql.conf.sample"; 	cp -v /usr/share/postgresql/postgresql.conf.sample.dpkg /usr/share/postgresql/postgresql.conf.sample; 	ln -sv ../postgresql.conf.sample "/usr/share/postgresql/$PG_MAJOR/"; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/share/postgresql/postgresql.conf.sample # buildkit
# Sat, 19 Dec 2026 04:30:42 GMT
ENV PGDATA=/var/lib/postgresql/data
# Sat, 19 Dec 2026 04:30:42 GMT
RUN install --verbose --directory --owner postgres --group postgres --mode 1777 "$PGDATA" # buildkit
# Sat, 19 Dec 2026 04:30:42 GMT
VOLUME [/var/lib/postgresql/data]
# Sat, 19 Dec 2026 04:30:43 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 04:30:43 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Sat, 19 Dec 2026 04:30:43 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 04:30:43 GMT
STOPSIGNAL SIGINT
# Sat, 19 Dec 2026 04:30:43 GMT
EXPOSE map[5432/tcp:{}]
# Sat, 19 Dec 2026 04:30:43 GMT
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
	-	`sha256:54b231a14e48962dab5c60c5281caf3e885afe4794e704ebfba1d3bd2c0780bf`  
		Last Modified: Sat, 19 Dec 2026 04:31:35 GMT  
		Size: 128.0 MB (128049573 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e2dcc6aa50b8aa83641faa23e05d01c1925e33b4cfb28ced7f771a75602ea1b5`  
		Last Modified: Sat, 19 Dec 2026 04:31:32 GMT  
		Size: 10.4 KB (10358 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:330c28030925f7f1427667560d011d82e7d3ed3000d8516121b3b34f9ff74bab`  
		Last Modified: Sat, 19 Dec 2026 04:31:32 GMT  
		Size: 167.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b05c6f62f09937f114acbdb8da2d208bce22a4af35663c475df69f6b4dcdfefa`  
		Last Modified: Sat, 19 Dec 2026 04:31:32 GMT  
		Size: 6.2 KB (6171 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:10c0060ab021a2398d2f14bfada58c65a0e192f1fea1412c4b54407306f9efcd`  
		Last Modified: Sat, 19 Dec 2026 04:31:33 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:17-bookworm` - unknown; unknown

```console
$ docker pull postgres@sha256:43bae4284643c78bf4aa041678a234ff2f32380eebce22d84c20ee90e34509c3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.4 MB (6389205 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eb2c94dec5b0e508b6b677657d781e39aefd4af412d63b5edce3381bfb26fe85`

```dockerfile
```

-	Layers:
	-	`sha256:2b71946e4cbbb7bfab27a07fef7e19e4d36c7b1df7890ce48de42da802a42478`  
		Last Modified: Sat, 19 Dec 2026 04:31:32 GMT  
		Size: 6.3 MB (6337593 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0b0390ac002a0a29a49eea25a5a32d0f1213ccb6c2a304ee5359f87ab2a84dd0`  
		Last Modified: Sat, 19 Dec 2026 04:31:32 GMT  
		Size: 51.6 KB (51612 bytes)  
		MIME: application/vnd.in-toto+json
