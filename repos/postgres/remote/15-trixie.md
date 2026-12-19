## `postgres:15-trixie`

```console
$ docker pull postgres@sha256:dc4093953f104054d485ef4829eb20b7e72d7aec8851de75408333d4002f9dcd
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 16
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
	-	linux; riscv64
	-	unknown; unknown
	-	linux; s390x
	-	unknown; unknown

### `postgres:15-trixie` - linux; amd64

```console
$ docker pull postgres@sha256:214e313d7c40ae310772ea60c4c677643d3a14cc9040dd8f69c04c87e615ff60
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **164.3 MB (164308950 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a6c6bbb2e8908a4efd6a04dbbcd7098fe3f63136c34a5e633c63edc1b89d0b11`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:32:03 GMT
RUN set -eux; 	groupadd -r postgres --gid=999; 	useradd -r -g postgres --uid=999 --home-dir=/var/lib/postgresql --shell=/bin/bash postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql; 		mkdir -p /usr/local/lib/tmpfiles.d; 	printf '%s\n' 		'd /var/lib/postgresql 1777 postgres postgres' 		'd /run/postgresql 3777 postgres postgres' 		> /usr/local/lib/tmpfiles.d/postgresql-common.conf # buildkit
# Sat, 19 Dec 2026 02:32:09 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		gnupg 		less 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:32:15 GMT
ENV GOSU_VERSION=1.20
# Sat, 19 Dec 2026 02:32:15 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates wget; 	rm -rf /var/lib/apt/lists/*; 	dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Sat, 19 Dec 2026 02:32:20 GMT
RUN set -eux; 	if [ -f /etc/dpkg/dpkg.cfg.d/docker ]; then 		grep -q '/usr/share/locale' /etc/dpkg/dpkg.cfg.d/docker; 		sed -ri '/\/usr\/share\/locale/d' /etc/dpkg/dpkg.cfg.d/docker; 		! grep -q '/usr/share/locale' /etc/dpkg/dpkg.cfg.d/docker; 	fi; 	apt-get update; apt-get install -y --no-install-recommends locales; rm -rf /var/lib/apt/lists/*; 	echo 'en_US.UTF-8 UTF-8' >> /etc/locale.gen; 	locale-gen; 	locale -a | grep 'en_US.utf8' # buildkit
# Sat, 19 Dec 2026 02:32:20 GMT
ENV LANG=en_US.utf8
# Sat, 19 Dec 2026 02:32:22 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libnss-wrapper 		xz-utils 		zstd 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:32:22 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Sat, 19 Dec 2026 02:32:23 GMT
RUN set -ex; 	key='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'; 	export GNUPGHOME="$(mktemp -d)"; 	mkdir -p /usr/local/share/keyrings/; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /usr/local/share/keyrings/postgres.gpg.asc; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:32:23 GMT
ENV PG_MAJOR=15
# Sat, 19 Dec 2026 02:32:23 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/lib/postgresql/15/bin
# Sat, 19 Dec 2026 02:32:23 GMT
ENV PG_VERSION=15.20-1.pgdg13+1
# Sat, 19 Dec 2026 02:32:36 GMT
RUN set -ex; 		export PYTHONDONTWRITEBYTECODE=1; 		dpkgArch="$(dpkg --print-architecture)"; 	aptRepo="[ signed-by=/usr/local/share/keyrings/postgres.gpg.asc ] http://apt.postgresql.org/pub/repos/apt trixie-pgdg main $PG_MAJOR"; 	case "$dpkgArch" in 		amd64 | arm64 | loong64 | ppc64el) 			echo "deb $aptRepo" > /etc/apt/sources.list.d/pgdg.list; 			apt-get update; 			;; 		*) 			echo "deb-src $aptRepo" > /etc/apt/sources.list.d/pgdg.list; 						savedAptMark="$(apt-mark showmanual)"; 						tempDir="$(mktemp -d)"; 			cd "$tempDir"; 						apt-get update; 			apt-get install -y --no-install-recommends dpkg-dev; 			echo "deb [ trusted=yes ] file://$tempDir ./" > /etc/apt/sources.list.d/temp.list; 			_update_repo() { 				dpkg-scanpackages . > Packages; 				apt-get -o Acquire::GzipIndexes=false update; 			}; 			_update_repo; 						nproc="$(nproc)"; 			export DEB_BUILD_OPTIONS="nocheck parallel=$nproc"; 			apt-get build-dep -y postgresql-common-dev; 			apt-get source --compile postgresql-common-dev; 			_update_repo; 			apt-get build-dep -y "postgresql-$PG_MAJOR=$PG_VERSION"; 			apt-get source --compile "postgresql-$PG_MAJOR=$PG_VERSION"; 									apt-mark showmanual | xargs apt-mark auto > /dev/null; 			apt-mark manual $savedAptMark; 						ls -lAFh; 			_update_repo; 			grep '^Package: ' Packages; 			cd /; 			;; 	esac; 		apt-get install -y --no-install-recommends postgresql-common; 	sed -ri 's/#(create_main_cluster) .*$/\1 = false/' /etc/postgresql-common/createcluster.conf; 	apt-get install -y --no-install-recommends 		"postgresql-$PG_MAJOR=$PG_VERSION" 	; 		rm -rf /var/lib/apt/lists/*; 		if [ -n "$tempDir" ]; then 		apt-get purge -y --auto-remove; 		rm -rf "$tempDir" /etc/apt/sources.list.d/temp.list; 	fi; 		find /usr -name '*.pyc' -type f -exec bash -c 'for pyc; do dpkg -S "$pyc" &> /dev/null || rm -vf "$pyc"; done' -- '{}' +; 		postgres --version # buildkit
# Sat, 19 Dec 2026 02:32:36 GMT
RUN set -eux; 	dpkg-divert --add --rename --divert "/usr/share/postgresql/postgresql.conf.sample.dpkg" "/usr/share/postgresql/$PG_MAJOR/postgresql.conf.sample"; 	cp -v /usr/share/postgresql/postgresql.conf.sample.dpkg /usr/share/postgresql/postgresql.conf.sample; 	ln -sv ../postgresql.conf.sample "/usr/share/postgresql/$PG_MAJOR/"; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/share/postgresql/postgresql.conf.sample # buildkit
# Sat, 19 Dec 2026 02:32:36 GMT
ENV PGDATA=/var/lib/postgresql/data
# Sat, 19 Dec 2026 02:32:36 GMT
RUN install --verbose --directory --owner postgres --group postgres --mode 1777 "$PGDATA" # buildkit
# Sat, 19 Dec 2026 02:32:36 GMT
VOLUME [/var/lib/postgresql/data]
# Sat, 19 Dec 2026 02:32:36 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:32:36 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Sat, 19 Dec 2026 02:32:36 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:32:36 GMT
STOPSIGNAL SIGINT
# Sat, 19 Dec 2026 02:32:36 GMT
EXPOSE map[5432/tcp:{}]
# Sat, 19 Dec 2026 02:32:36 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8b5128e101ba9875b94d77e8bb3f4d70cb1006be5b0da2123bc5f7fc180668f3`  
		Last Modified: Sat, 19 Dec 2026 02:32:57 GMT  
		Size: 1.3 KB (1326 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48dc53e33f9c4af87be4b9b351e5ef88c040db23cb330201ec9d0bcce2070ef3`  
		Last Modified: Sat, 19 Dec 2026 02:32:57 GMT  
		Size: 6.4 MB (6443114 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:df65ac01555ce88869488964013aa87fe1df7476481e400fcda8ef992d7f9a70`  
		Last Modified: Sat, 19 Dec 2026 02:32:57 GMT  
		Size: 1.3 MB (1261766 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:295900aa948739411f3484f305cc6f39107095bedbdd216e7954d942a0f7f57d`  
		Last Modified: Sat, 19 Dec 2026 02:32:57 GMT  
		Size: 8.2 MB (8207753 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:81c3d587f073a99221a13f03a195e3461f3a1726398fe8a1d1e80a29b2a42639`  
		Last Modified: Sat, 19 Dec 2026 02:32:58 GMT  
		Size: 1.3 MB (1312174 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d63a54136fcddb557436bff1f5be8465f525e35aaf0d53218de7c927e1a892b`  
		Last Modified: Sat, 19 Dec 2026 02:32:59 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25f00d9e74a548a1d00c0c625952930df03ddde979348c383691c37807d06aed`  
		Last Modified: Sat, 19 Dec 2026 02:32:59 GMT  
		Size: 3.1 KB (3144 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d482f9bd02fecb9911cc2224be8bf7a400fe65bde341e755cb161f3a02278e76`  
		Last Modified: Sat, 19 Dec 2026 02:33:01 GMT  
		Size: 117.1 MB (117133282 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:53962c1174d8a490ea7f8ea528fa2e918b527b9d75e4731edd4405b8bbd26ee0`  
		Last Modified: Sat, 19 Dec 2026 02:33:00 GMT  
		Size: 9.9 KB (9937 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba116501bbc2f59ddc876fb130371ceb9d736d877bbcaba73fdf299a9a889f2b`  
		Last Modified: Sat, 19 Dec 2026 02:33:00 GMT  
		Size: 167.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3af13a71c2d031d9c963eea9b4583e3b21f7168a57d88bab1a4213ccb124d039`  
		Last Modified: Sat, 19 Dec 2026 02:33:00 GMT  
		Size: 6.2 KB (6172 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7a39096074da1b337e1fbe54dec162d799fa93005c9297db0f836721cd395ef3`  
		Last Modified: Sat, 19 Dec 2026 02:33:01 GMT  
		Size: 184.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:15-trixie` - unknown; unknown

```console
$ docker pull postgres@sha256:3d1952157e1a381f97a6e921c470cbbe21b5856ad875814ce3872f66cb69e2ec
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.1 MB (6102440 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9aaab303236b1f56f7107d44b0bf2a4b761fc4b47d49aedbd1d51aaeb2a6209a`

```dockerfile
```

-	Layers:
	-	`sha256:0360cc66c05d6533d6e945629c4268ada2fb868bc4359f11b731527f1b5826e5`  
		Last Modified: Sat, 19 Dec 2026 02:32:57 GMT  
		Size: 6.1 MB (6050291 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:28dd597015ec5c2a7d6e2157819485f4a1ef5bface71b0ce03ffc5bee81d9a26`  
		Last Modified: Sat, 19 Dec 2026 02:32:57 GMT  
		Size: 52.1 KB (52149 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:15-trixie` - linux; arm variant v5

```console
$ docker pull postgres@sha256:8a7c938f90b4287955a2007b83a6575c2c4f661795271deddd0bb0087c4961f0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **94.9 MB (94948384 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ca4b7821cec0e72b93f6363b98baff5e69ded83532cceda1618ef809c3965708`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armel' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:31:35 GMT
RUN set -eux; 	groupadd -r postgres --gid=999; 	useradd -r -g postgres --uid=999 --home-dir=/var/lib/postgresql --shell=/bin/bash postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql; 		mkdir -p /usr/local/lib/tmpfiles.d; 	printf '%s\n' 		'd /var/lib/postgresql 1777 postgres postgres' 		'd /run/postgresql 3777 postgres postgres' 		> /usr/local/lib/tmpfiles.d/postgresql-common.conf # buildkit
# Sat, 19 Dec 2026 02:31:45 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		gnupg 		less 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:31:55 GMT
ENV GOSU_VERSION=1.20
# Sat, 19 Dec 2026 02:31:55 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates wget; 	rm -rf /var/lib/apt/lists/*; 	dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Sat, 19 Dec 2026 02:32:03 GMT
RUN set -eux; 	if [ -f /etc/dpkg/dpkg.cfg.d/docker ]; then 		grep -q '/usr/share/locale' /etc/dpkg/dpkg.cfg.d/docker; 		sed -ri '/\/usr\/share\/locale/d' /etc/dpkg/dpkg.cfg.d/docker; 		! grep -q '/usr/share/locale' /etc/dpkg/dpkg.cfg.d/docker; 	fi; 	apt-get update; apt-get install -y --no-install-recommends locales; rm -rf /var/lib/apt/lists/*; 	echo 'en_US.UTF-8 UTF-8' >> /etc/locale.gen; 	locale-gen; 	locale -a | grep 'en_US.utf8' # buildkit
# Sat, 19 Dec 2026 02:32:03 GMT
ENV LANG=en_US.utf8
# Sat, 19 Dec 2026 02:32:10 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libnss-wrapper 		xz-utils 		zstd 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:32:10 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Sat, 19 Dec 2026 02:32:10 GMT
RUN set -ex; 	key='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'; 	export GNUPGHOME="$(mktemp -d)"; 	mkdir -p /usr/local/share/keyrings/; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /usr/local/share/keyrings/postgres.gpg.asc; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:32:10 GMT
ENV PG_MAJOR=15
# Sat, 19 Dec 2026 02:32:10 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/lib/postgresql/15/bin
# Sat, 19 Dec 2026 02:32:10 GMT
ENV PG_VERSION=15.20-1.pgdg13+1
# Sat, 19 Dec 2026 02:44:10 GMT
RUN set -ex; 		export PYTHONDONTWRITEBYTECODE=1; 		dpkgArch="$(dpkg --print-architecture)"; 	aptRepo="[ signed-by=/usr/local/share/keyrings/postgres.gpg.asc ] http://apt.postgresql.org/pub/repos/apt trixie-pgdg main $PG_MAJOR"; 	case "$dpkgArch" in 		amd64 | arm64 | loong64 | ppc64el) 			echo "deb $aptRepo" > /etc/apt/sources.list.d/pgdg.list; 			apt-get update; 			;; 		*) 			echo "deb-src $aptRepo" > /etc/apt/sources.list.d/pgdg.list; 						savedAptMark="$(apt-mark showmanual)"; 						tempDir="$(mktemp -d)"; 			cd "$tempDir"; 						apt-get update; 			apt-get install -y --no-install-recommends dpkg-dev; 			echo "deb [ trusted=yes ] file://$tempDir ./" > /etc/apt/sources.list.d/temp.list; 			_update_repo() { 				dpkg-scanpackages . > Packages; 				apt-get -o Acquire::GzipIndexes=false update; 			}; 			_update_repo; 						nproc="$(nproc)"; 			export DEB_BUILD_OPTIONS="nocheck parallel=$nproc"; 			apt-get build-dep -y postgresql-common-dev; 			apt-get source --compile postgresql-common-dev; 			_update_repo; 			apt-get build-dep -y "postgresql-$PG_MAJOR=$PG_VERSION"; 			apt-get source --compile "postgresql-$PG_MAJOR=$PG_VERSION"; 									apt-mark showmanual | xargs apt-mark auto > /dev/null; 			apt-mark manual $savedAptMark; 						ls -lAFh; 			_update_repo; 			grep '^Package: ' Packages; 			cd /; 			;; 	esac; 		apt-get install -y --no-install-recommends postgresql-common; 	sed -ri 's/#(create_main_cluster) .*$/\1 = false/' /etc/postgresql-common/createcluster.conf; 	apt-get install -y --no-install-recommends 		"postgresql-$PG_MAJOR=$PG_VERSION" 	; 		rm -rf /var/lib/apt/lists/*; 		if [ -n "$tempDir" ]; then 		apt-get purge -y --auto-remove; 		rm -rf "$tempDir" /etc/apt/sources.list.d/temp.list; 	fi; 		find /usr -name '*.pyc' -type f -exec bash -c 'for pyc; do dpkg -S "$pyc" &> /dev/null || rm -vf "$pyc"; done' -- '{}' +; 		postgres --version # buildkit
# Sat, 19 Dec 2026 02:44:10 GMT
RUN set -eux; 	dpkg-divert --add --rename --divert "/usr/share/postgresql/postgresql.conf.sample.dpkg" "/usr/share/postgresql/$PG_MAJOR/postgresql.conf.sample"; 	cp -v /usr/share/postgresql/postgresql.conf.sample.dpkg /usr/share/postgresql/postgresql.conf.sample; 	ln -sv ../postgresql.conf.sample "/usr/share/postgresql/$PG_MAJOR/"; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/share/postgresql/postgresql.conf.sample # buildkit
# Sat, 19 Dec 2026 02:44:10 GMT
ENV PGDATA=/var/lib/postgresql/data
# Sat, 19 Dec 2026 02:44:10 GMT
RUN install --verbose --directory --owner postgres --group postgres --mode 1777 "$PGDATA" # buildkit
# Sat, 19 Dec 2026 02:44:10 GMT
VOLUME [/var/lib/postgresql/data]
# Sat, 19 Dec 2026 02:44:10 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:44:10 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Sat, 19 Dec 2026 02:44:10 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:44:10 GMT
STOPSIGNAL SIGINT
# Sat, 19 Dec 2026 02:44:10 GMT
EXPOSE map[5432/tcp:{}]
# Sat, 19 Dec 2026 02:44:10 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:3d0dabce55fb6fcd7ffd88ac78361d9c054eb1f9df99ca2b138f247463822874`  
		Last Modified: Sat, 19 Dec 2026 01:14:59 GMT  
		Size: 28.1 MB (28096397 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e8e01e1d9a6a2f410d7216cd8e2fbfd5fa0b1a1479799ab0096d34485c991b2d`  
		Last Modified: Sat, 19 Dec 2026 02:44:25 GMT  
		Size: 1.3 KB (1326 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:290426f6d76993506435192e5cd7b5b5cd14d65e02e62e45b682c439525c9fae`  
		Last Modified: Sat, 19 Dec 2026 02:44:26 GMT  
		Size: 5.9 MB (5932506 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab369e3bc4d30380697c37d16da62f122e1fe63ccad3f838f6b8694691af38b2`  
		Last Modified: Sat, 19 Dec 2026 02:44:26 GMT  
		Size: 1.2 MB (1233188 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61a1e5f8528e191150166337823c2f7946ec794df0d5c522b815956b430042fd`  
		Last Modified: Sat, 19 Dec 2026 02:44:26 GMT  
		Size: 8.2 MB (8208164 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd481dbcfe95464363b497e7cf0a0fc38f6e47804286b8273ef1f62aab940184`  
		Last Modified: Sat, 19 Dec 2026 02:44:26 GMT  
		Size: 1.3 MB (1317945 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:28645b9f96474f71f4a0b2235f2ffaafa7023891cf174d841e2edd83d14d1f49`  
		Last Modified: Sat, 19 Dec 2026 02:44:27 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a535528306e08d934fcec3bf16dcba481bde0f86147c0a1f9da3f74952f63901`  
		Last Modified: Sat, 19 Dec 2026 02:44:27 GMT  
		Size: 3.1 KB (3140 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc7382b38c365947866095b444059ee2a5f89ae938d95cc3b563e2c20ebe1906`  
		Last Modified: Sat, 19 Dec 2026 02:44:28 GMT  
		Size: 50.1 MB (50139142 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62d38cd6f92cc0a5aa9188735a4ebe37641fb4e3ecfdd46bb5c2d39548c98f69`  
		Last Modified: Sat, 19 Dec 2026 02:44:28 GMT  
		Size: 9.9 KB (9935 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:abdc97521eeff34bc20ee41d78cb02bc890cfedbf0611251c086ba6ae452acca`  
		Last Modified: Sat, 19 Dec 2026 02:44:28 GMT  
		Size: 167.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c3c40e919d2c6c73746793b25305ecff4e11e3d65466d296080df8ab280dca91`  
		Last Modified: Sat, 19 Dec 2026 02:44:28 GMT  
		Size: 6.2 KB (6173 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9a025f9fc26cb4d6e19f96326d9b67aa0d75144e5d9d54cc1d9aa516299f3c3a`  
		Last Modified: Sat, 19 Dec 2026 02:44:29 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:15-trixie` - unknown; unknown

```console
$ docker pull postgres@sha256:d2584b52626e53df24e04dfec8da317486872c1983f2858dc2b611efb847b2ab
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.5 MB (5478538 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8a9711f3901b7e0a42818948917ebbb3bba9e2b7486d6f9bac6b0c7519ff9470`

```dockerfile
```

-	Layers:
	-	`sha256:79ea81aa8a9434d5dd8c0c5a6f0993dc3b24be4771abd8d5a476f45251941733`  
		Last Modified: Sat, 19 Dec 2026 02:44:26 GMT  
		Size: 5.4 MB (5426183 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5ee8fb06f4801f2772e860d9904bfd3107be08db870427cf27de90eed4ae1540`  
		Last Modified: Sat, 19 Dec 2026 02:44:25 GMT  
		Size: 52.4 KB (52355 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:15-trixie` - linux; arm variant v7

```console
$ docker pull postgres@sha256:dba9373b30995046a56dd4346a735533c10da462931e186f9167dec9b2cb70bb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **90.9 MB (90935131 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8986c22dcf731a31b292fcc4de9ad651d04fc85c560efda7bb1aa374fd2ec93a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:14:28 GMT
RUN set -eux; 	groupadd -r postgres --gid=999; 	useradd -r -g postgres --uid=999 --home-dir=/var/lib/postgresql --shell=/bin/bash postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql; 		mkdir -p /usr/local/lib/tmpfiles.d; 	printf '%s\n' 		'd /var/lib/postgresql 1777 postgres postgres' 		'd /run/postgresql 3777 postgres postgres' 		> /usr/local/lib/tmpfiles.d/postgresql-common.conf # buildkit
# Sat, 19 Dec 2026 03:14:38 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		gnupg 		less 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:14:47 GMT
ENV GOSU_VERSION=1.20
# Sat, 19 Dec 2026 03:14:47 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates wget; 	rm -rf /var/lib/apt/lists/*; 	dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Sat, 19 Dec 2026 03:14:53 GMT
RUN set -eux; 	if [ -f /etc/dpkg/dpkg.cfg.d/docker ]; then 		grep -q '/usr/share/locale' /etc/dpkg/dpkg.cfg.d/docker; 		sed -ri '/\/usr\/share\/locale/d' /etc/dpkg/dpkg.cfg.d/docker; 		! grep -q '/usr/share/locale' /etc/dpkg/dpkg.cfg.d/docker; 	fi; 	apt-get update; apt-get install -y --no-install-recommends locales; rm -rf /var/lib/apt/lists/*; 	echo 'en_US.UTF-8 UTF-8' >> /etc/locale.gen; 	locale-gen; 	locale -a | grep 'en_US.utf8' # buildkit
# Sat, 19 Dec 2026 03:14:53 GMT
ENV LANG=en_US.utf8
# Sat, 19 Dec 2026 03:14:58 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libnss-wrapper 		xz-utils 		zstd 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:14:58 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Sat, 19 Dec 2026 03:14:59 GMT
RUN set -ex; 	key='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'; 	export GNUPGHOME="$(mktemp -d)"; 	mkdir -p /usr/local/share/keyrings/; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /usr/local/share/keyrings/postgres.gpg.asc; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 03:14:59 GMT
ENV PG_MAJOR=15
# Sat, 19 Dec 2026 03:14:59 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/lib/postgresql/15/bin
# Sat, 19 Dec 2026 03:14:59 GMT
ENV PG_VERSION=15.20-1.pgdg13+1
# Sat, 19 Dec 2026 03:26:00 GMT
RUN set -ex; 		export PYTHONDONTWRITEBYTECODE=1; 		dpkgArch="$(dpkg --print-architecture)"; 	aptRepo="[ signed-by=/usr/local/share/keyrings/postgres.gpg.asc ] http://apt.postgresql.org/pub/repos/apt trixie-pgdg main $PG_MAJOR"; 	case "$dpkgArch" in 		amd64 | arm64 | loong64 | ppc64el) 			echo "deb $aptRepo" > /etc/apt/sources.list.d/pgdg.list; 			apt-get update; 			;; 		*) 			echo "deb-src $aptRepo" > /etc/apt/sources.list.d/pgdg.list; 						savedAptMark="$(apt-mark showmanual)"; 						tempDir="$(mktemp -d)"; 			cd "$tempDir"; 						apt-get update; 			apt-get install -y --no-install-recommends dpkg-dev; 			echo "deb [ trusted=yes ] file://$tempDir ./" > /etc/apt/sources.list.d/temp.list; 			_update_repo() { 				dpkg-scanpackages . > Packages; 				apt-get -o Acquire::GzipIndexes=false update; 			}; 			_update_repo; 						nproc="$(nproc)"; 			export DEB_BUILD_OPTIONS="nocheck parallel=$nproc"; 			apt-get build-dep -y postgresql-common-dev; 			apt-get source --compile postgresql-common-dev; 			_update_repo; 			apt-get build-dep -y "postgresql-$PG_MAJOR=$PG_VERSION"; 			apt-get source --compile "postgresql-$PG_MAJOR=$PG_VERSION"; 									apt-mark showmanual | xargs apt-mark auto > /dev/null; 			apt-mark manual $savedAptMark; 						ls -lAFh; 			_update_repo; 			grep '^Package: ' Packages; 			cd /; 			;; 	esac; 		apt-get install -y --no-install-recommends postgresql-common; 	sed -ri 's/#(create_main_cluster) .*$/\1 = false/' /etc/postgresql-common/createcluster.conf; 	apt-get install -y --no-install-recommends 		"postgresql-$PG_MAJOR=$PG_VERSION" 	; 		rm -rf /var/lib/apt/lists/*; 		if [ -n "$tempDir" ]; then 		apt-get purge -y --auto-remove; 		rm -rf "$tempDir" /etc/apt/sources.list.d/temp.list; 	fi; 		find /usr -name '*.pyc' -type f -exec bash -c 'for pyc; do dpkg -S "$pyc" &> /dev/null || rm -vf "$pyc"; done' -- '{}' +; 		postgres --version # buildkit
# Sat, 19 Dec 2026 03:26:00 GMT
RUN set -eux; 	dpkg-divert --add --rename --divert "/usr/share/postgresql/postgresql.conf.sample.dpkg" "/usr/share/postgresql/$PG_MAJOR/postgresql.conf.sample"; 	cp -v /usr/share/postgresql/postgresql.conf.sample.dpkg /usr/share/postgresql/postgresql.conf.sample; 	ln -sv ../postgresql.conf.sample "/usr/share/postgresql/$PG_MAJOR/"; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/share/postgresql/postgresql.conf.sample # buildkit
# Sat, 19 Dec 2026 03:26:00 GMT
ENV PGDATA=/var/lib/postgresql/data
# Sat, 19 Dec 2026 03:26:00 GMT
RUN install --verbose --directory --owner postgres --group postgres --mode 1777 "$PGDATA" # buildkit
# Sat, 19 Dec 2026 03:26:00 GMT
VOLUME [/var/lib/postgresql/data]
# Sat, 19 Dec 2026 03:26:00 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 03:26:00 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Sat, 19 Dec 2026 03:26:00 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 03:26:00 GMT
STOPSIGNAL SIGINT
# Sat, 19 Dec 2026 03:26:00 GMT
EXPOSE map[5432/tcp:{}]
# Sat, 19 Dec 2026 03:26:00 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:67ddc0e63a62f9370b2107407107cd4b1bc90be9db4d27a74cd0283f1beac1d2`  
		Last Modified: Sat, 19 Dec 2026 01:15:40 GMT  
		Size: 26.3 MB (26348740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:06e1e825f966026071a87f4995c921a3ac018d62dcd7e130f9aa3ba42ae9d1cd`  
		Last Modified: Sat, 19 Dec 2026 03:26:16 GMT  
		Size: 1.3 KB (1323 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c9d32fb610648ecc12882b8eb485e0945c5571a3fdc4829c095cc2f6ba8f3b5c`  
		Last Modified: Sat, 19 Dec 2026 03:26:16 GMT  
		Size: 5.5 MB (5497431 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6e82277a48e6a27dc24c523439daf3d5d35c7080ed2b07667291d9db02485842`  
		Last Modified: Sat, 19 Dec 2026 03:26:16 GMT  
		Size: 1.2 MB (1227413 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4960acab760be43ca52714e62a6855bfafafa0621c5f858db3a8395a29be50a6`  
		Last Modified: Sat, 19 Dec 2026 03:26:16 GMT  
		Size: 8.2 MB (8207965 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5407929ba8b015854296208b3b192839a34e6bb16fc4f516fa57398cfaa067fe`  
		Last Modified: Sat, 19 Dec 2026 03:26:17 GMT  
		Size: 1.2 MB (1173220 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:44b3e55612f68ffb5e072149a18eee669a7c2dcd6933ee9eac1bbbcc35979fd5`  
		Last Modified: Sat, 19 Dec 2026 03:26:17 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c27271efc3ddceb0d845c4abab143a7c22c0924835fb92fd4febfa3891753f51`  
		Last Modified: Sat, 19 Dec 2026 03:26:17 GMT  
		Size: 3.1 KB (3144 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64bd3f51f87d2230519d25cb31dfa758295bb2e620ca002d352f01778e4d1a21`  
		Last Modified: Sat, 19 Dec 2026 03:26:19 GMT  
		Size: 48.5 MB (48459309 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fb36320738ddcede9357b292688db992023c2f97ec2097dc8d62f46a3b317ca8`  
		Last Modified: Sat, 19 Dec 2026 03:26:18 GMT  
		Size: 9.9 KB (9948 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a4cd48ee38aa042d11e68b1882acbe2329e0980258b51aef56aab22b535a7e4b`  
		Last Modified: Sat, 19 Dec 2026 03:26:18 GMT  
		Size: 165.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8536b3014201cc90dbccb887d2406aac848dd8c650cdf9b5c5333679b560a9dd`  
		Last Modified: Sat, 19 Dec 2026 03:26:19 GMT  
		Size: 6.2 KB (6173 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:88f4df2d43c5105bd9ab3bdee45048798ed85ef4f206ad412a34b73fad61e983`  
		Last Modified: Sat, 19 Dec 2026 03:26:19 GMT  
		Size: 184.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:15-trixie` - unknown; unknown

```console
$ docker pull postgres@sha256:08f46ae7d4cc80b1b46960f2f2c8f3e9ab9ce39474d444671cc003159075166a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.5 MB (5489772 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:83700c3c044f3603ed73f6fa9c7cf74aa93d7c744ba9ea7a0c0908ab43ef666f`

```dockerfile
```

-	Layers:
	-	`sha256:1faf7a54f4591b1122a025b8de89c962c16af3cfcf61656a1161abc472b74d1c`  
		Last Modified: Sat, 19 Dec 2026 03:26:16 GMT  
		Size: 5.4 MB (5437417 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fb363d68e3715973fea0d32630f6ad83f30d2c91daa394ff054806b529c25c66`  
		Last Modified: Sat, 19 Dec 2026 03:26:16 GMT  
		Size: 52.4 KB (52355 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:15-trixie` - linux; arm64 variant v8

```console
$ docker pull postgres@sha256:e352ba0d724f89bcd36dc0b6fddb08ec2cf2ac3de99c3f1de35ce903b1e725d1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **162.8 MB (162846117 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e601afd08ee15a1bd3f23a1d80c9e0edaba76149e5ccd76c56231d35dffd382e`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:35:43 GMT
RUN set -eux; 	groupadd -r postgres --gid=999; 	useradd -r -g postgres --uid=999 --home-dir=/var/lib/postgresql --shell=/bin/bash postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql; 		mkdir -p /usr/local/lib/tmpfiles.d; 	printf '%s\n' 		'd /var/lib/postgresql 1777 postgres postgres' 		'd /run/postgresql 3777 postgres postgres' 		> /usr/local/lib/tmpfiles.d/postgresql-common.conf # buildkit
# Sat, 19 Dec 2026 02:35:49 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		gnupg 		less 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:35:56 GMT
ENV GOSU_VERSION=1.20
# Sat, 19 Dec 2026 02:35:56 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates wget; 	rm -rf /var/lib/apt/lists/*; 	dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Sat, 19 Dec 2026 02:36:02 GMT
RUN set -eux; 	if [ -f /etc/dpkg/dpkg.cfg.d/docker ]; then 		grep -q '/usr/share/locale' /etc/dpkg/dpkg.cfg.d/docker; 		sed -ri '/\/usr\/share\/locale/d' /etc/dpkg/dpkg.cfg.d/docker; 		! grep -q '/usr/share/locale' /etc/dpkg/dpkg.cfg.d/docker; 	fi; 	apt-get update; apt-get install -y --no-install-recommends locales; rm -rf /var/lib/apt/lists/*; 	echo 'en_US.UTF-8 UTF-8' >> /etc/locale.gen; 	locale-gen; 	locale -a | grep 'en_US.utf8' # buildkit
# Sat, 19 Dec 2026 02:36:02 GMT
ENV LANG=en_US.utf8
# Sat, 19 Dec 2026 02:36:06 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libnss-wrapper 		xz-utils 		zstd 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:36:06 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Sat, 19 Dec 2026 02:36:06 GMT
RUN set -ex; 	key='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'; 	export GNUPGHOME="$(mktemp -d)"; 	mkdir -p /usr/local/share/keyrings/; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /usr/local/share/keyrings/postgres.gpg.asc; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:36:06 GMT
ENV PG_MAJOR=15
# Sat, 19 Dec 2026 02:36:06 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/lib/postgresql/15/bin
# Sat, 19 Dec 2026 02:36:06 GMT
ENV PG_VERSION=15.20-1.pgdg13+1
# Sat, 19 Dec 2026 02:36:21 GMT
RUN set -ex; 		export PYTHONDONTWRITEBYTECODE=1; 		dpkgArch="$(dpkg --print-architecture)"; 	aptRepo="[ signed-by=/usr/local/share/keyrings/postgres.gpg.asc ] http://apt.postgresql.org/pub/repos/apt trixie-pgdg main $PG_MAJOR"; 	case "$dpkgArch" in 		amd64 | arm64 | loong64 | ppc64el) 			echo "deb $aptRepo" > /etc/apt/sources.list.d/pgdg.list; 			apt-get update; 			;; 		*) 			echo "deb-src $aptRepo" > /etc/apt/sources.list.d/pgdg.list; 						savedAptMark="$(apt-mark showmanual)"; 						tempDir="$(mktemp -d)"; 			cd "$tempDir"; 						apt-get update; 			apt-get install -y --no-install-recommends dpkg-dev; 			echo "deb [ trusted=yes ] file://$tempDir ./" > /etc/apt/sources.list.d/temp.list; 			_update_repo() { 				dpkg-scanpackages . > Packages; 				apt-get -o Acquire::GzipIndexes=false update; 			}; 			_update_repo; 						nproc="$(nproc)"; 			export DEB_BUILD_OPTIONS="nocheck parallel=$nproc"; 			apt-get build-dep -y postgresql-common-dev; 			apt-get source --compile postgresql-common-dev; 			_update_repo; 			apt-get build-dep -y "postgresql-$PG_MAJOR=$PG_VERSION"; 			apt-get source --compile "postgresql-$PG_MAJOR=$PG_VERSION"; 									apt-mark showmanual | xargs apt-mark auto > /dev/null; 			apt-mark manual $savedAptMark; 						ls -lAFh; 			_update_repo; 			grep '^Package: ' Packages; 			cd /; 			;; 	esac; 		apt-get install -y --no-install-recommends postgresql-common; 	sed -ri 's/#(create_main_cluster) .*$/\1 = false/' /etc/postgresql-common/createcluster.conf; 	apt-get install -y --no-install-recommends 		"postgresql-$PG_MAJOR=$PG_VERSION" 	; 		rm -rf /var/lib/apt/lists/*; 		if [ -n "$tempDir" ]; then 		apt-get purge -y --auto-remove; 		rm -rf "$tempDir" /etc/apt/sources.list.d/temp.list; 	fi; 		find /usr -name '*.pyc' -type f -exec bash -c 'for pyc; do dpkg -S "$pyc" &> /dev/null || rm -vf "$pyc"; done' -- '{}' +; 		postgres --version # buildkit
# Sat, 19 Dec 2026 02:36:21 GMT
RUN set -eux; 	dpkg-divert --add --rename --divert "/usr/share/postgresql/postgresql.conf.sample.dpkg" "/usr/share/postgresql/$PG_MAJOR/postgresql.conf.sample"; 	cp -v /usr/share/postgresql/postgresql.conf.sample.dpkg /usr/share/postgresql/postgresql.conf.sample; 	ln -sv ../postgresql.conf.sample "/usr/share/postgresql/$PG_MAJOR/"; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/share/postgresql/postgresql.conf.sample # buildkit
# Sat, 19 Dec 2026 02:36:21 GMT
ENV PGDATA=/var/lib/postgresql/data
# Sat, 19 Dec 2026 02:36:21 GMT
RUN install --verbose --directory --owner postgres --group postgres --mode 1777 "$PGDATA" # buildkit
# Sat, 19 Dec 2026 02:36:21 GMT
VOLUME [/var/lib/postgresql/data]
# Sat, 19 Dec 2026 02:36:21 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:36:21 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Sat, 19 Dec 2026 02:36:21 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:36:21 GMT
STOPSIGNAL SIGINT
# Sat, 19 Dec 2026 02:36:21 GMT
EXPOSE map[5432/tcp:{}]
# Sat, 19 Dec 2026 02:36:21 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9cc88724a675bfb19f07a465005ab0694abeeaf9c29f1101170e4789943235ac`  
		Last Modified: Sat, 19 Dec 2026 02:36:43 GMT  
		Size: 1.3 KB (1325 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ea5a2f0497e8b21b069e52d5f6ec4a960bfe49caf4ea5be4d34f41a60cdfe2d2`  
		Last Modified: Sat, 19 Dec 2026 02:36:44 GMT  
		Size: 6.2 MB (6235078 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1a92b4113b960d7556de0f8a4778e3adb2aacae2ea2f0aeae959f6238148be5f`  
		Last Modified: Sat, 19 Dec 2026 02:36:43 GMT  
		Size: 1.2 MB (1214117 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d49d61613af40d412356a5bc972d1412542b769f6f41d69b5461f8bfccd4daf3`  
		Last Modified: Sat, 19 Dec 2026 02:36:44 GMT  
		Size: 8.2 MB (8207909 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:be634da2895f3fc94f9b131897ca698706c697c8e9fc566c27af3c96d835f2ce`  
		Last Modified: Sat, 19 Dec 2026 02:36:44 GMT  
		Size: 1.2 MB (1221097 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6994170f9621700f3a4ee4ad264d621ad559f42228140e260b13393ced09dc80`  
		Last Modified: Sat, 19 Dec 2026 02:36:44 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:341c63c4d85c337941b814f14cfc188023ce3b6bee8d1309419c836bace5af33`  
		Last Modified: Sat, 19 Dec 2026 02:36:45 GMT  
		Size: 3.1 KB (3140 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f1a7d1e3308f64d08a5d8045ab86cc9579c7af8986ade98026dddfc827263311`  
		Last Modified: Sat, 19 Dec 2026 02:36:47 GMT  
		Size: 115.7 MB (115662577 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5d1ce1359976f445d17dbfd11d7955bfed72bbfaf70ff19d01d72946f6b21afc`  
		Last Modified: Sat, 19 Dec 2026 02:36:46 GMT  
		Size: 9.9 KB (9941 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e56834c3b97834bd0318d76605ece44a6f14f71553f1cc09b649782ab83417f1`  
		Last Modified: Sat, 19 Dec 2026 02:36:46 GMT  
		Size: 168.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:002b4620665759551ce27010c3d8267aaa7bfe3f608b15e967c392a2c4440272`  
		Last Modified: Sat, 19 Dec 2026 02:36:46 GMT  
		Size: 6.2 KB (6173 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9cafb8829adf959dd0221f6235b25aa4d35124b2fdd18058bb3abb3f99b9b362`  
		Last Modified: Sat, 19 Dec 2026 02:36:47 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:15-trixie` - unknown; unknown

```console
$ docker pull postgres@sha256:39cc27481ab31f295673d8951a785f120c7ab00eeaa43f548702a1f02c4cd9f5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.1 MB (6109063 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:561cf159040e3e803eb0b3986268fc76779546b1a2e30475a07f1c61941a863d`

```dockerfile
```

-	Layers:
	-	`sha256:864039d0ef20119d0955da51ab888173ebb147373c0aa2ceb00e4d2b1718e974`  
		Last Modified: Sat, 19 Dec 2026 02:36:44 GMT  
		Size: 6.1 MB (6056660 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:271a06e7154ab566587b332e25554c8108c4d564830c050fe9a465bcfdd279df`  
		Last Modified: Sat, 19 Dec 2026 02:36:43 GMT  
		Size: 52.4 KB (52403 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:15-trixie` - linux; 386

```console
$ docker pull postgres@sha256:9d75fc7406cd5c5399655d91955731077e85910b6b113e371b78212bf73a0a15
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **100.8 MB (100829883 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:85dea67b7654210ed3ea06992e45768061eb52a7545a2ef501717f477e39be8d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:33:29 GMT
RUN set -eux; 	groupadd -r postgres --gid=999; 	useradd -r -g postgres --uid=999 --home-dir=/var/lib/postgresql --shell=/bin/bash postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql; 		mkdir -p /usr/local/lib/tmpfiles.d; 	printf '%s\n' 		'd /var/lib/postgresql 1777 postgres postgres' 		'd /run/postgresql 3777 postgres postgres' 		> /usr/local/lib/tmpfiles.d/postgresql-common.conf # buildkit
# Sat, 19 Dec 2026 02:33:36 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		gnupg 		less 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:33:44 GMT
ENV GOSU_VERSION=1.20
# Sat, 19 Dec 2026 02:33:44 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates wget; 	rm -rf /var/lib/apt/lists/*; 	dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Sat, 19 Dec 2026 02:33:49 GMT
RUN set -eux; 	if [ -f /etc/dpkg/dpkg.cfg.d/docker ]; then 		grep -q '/usr/share/locale' /etc/dpkg/dpkg.cfg.d/docker; 		sed -ri '/\/usr\/share\/locale/d' /etc/dpkg/dpkg.cfg.d/docker; 		! grep -q '/usr/share/locale' /etc/dpkg/dpkg.cfg.d/docker; 	fi; 	apt-get update; apt-get install -y --no-install-recommends locales; rm -rf /var/lib/apt/lists/*; 	echo 'en_US.UTF-8 UTF-8' >> /etc/locale.gen; 	locale-gen; 	locale -a | grep 'en_US.utf8' # buildkit
# Sat, 19 Dec 2026 02:33:49 GMT
ENV LANG=en_US.utf8
# Sat, 19 Dec 2026 02:33:53 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libnss-wrapper 		xz-utils 		zstd 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:33:53 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Sat, 19 Dec 2026 02:33:54 GMT
RUN set -ex; 	key='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'; 	export GNUPGHOME="$(mktemp -d)"; 	mkdir -p /usr/local/share/keyrings/; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /usr/local/share/keyrings/postgres.gpg.asc; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:33:54 GMT
ENV PG_MAJOR=15
# Sat, 19 Dec 2026 02:33:54 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/lib/postgresql/15/bin
# Sat, 19 Dec 2026 02:33:54 GMT
ENV PG_VERSION=15.20-1.pgdg13+1
# Sat, 19 Dec 2026 02:42:16 GMT
RUN set -ex; 		export PYTHONDONTWRITEBYTECODE=1; 		dpkgArch="$(dpkg --print-architecture)"; 	aptRepo="[ signed-by=/usr/local/share/keyrings/postgres.gpg.asc ] http://apt.postgresql.org/pub/repos/apt trixie-pgdg main $PG_MAJOR"; 	case "$dpkgArch" in 		amd64 | arm64 | loong64 | ppc64el) 			echo "deb $aptRepo" > /etc/apt/sources.list.d/pgdg.list; 			apt-get update; 			;; 		*) 			echo "deb-src $aptRepo" > /etc/apt/sources.list.d/pgdg.list; 						savedAptMark="$(apt-mark showmanual)"; 						tempDir="$(mktemp -d)"; 			cd "$tempDir"; 						apt-get update; 			apt-get install -y --no-install-recommends dpkg-dev; 			echo "deb [ trusted=yes ] file://$tempDir ./" > /etc/apt/sources.list.d/temp.list; 			_update_repo() { 				dpkg-scanpackages . > Packages; 				apt-get -o Acquire::GzipIndexes=false update; 			}; 			_update_repo; 						nproc="$(nproc)"; 			export DEB_BUILD_OPTIONS="nocheck parallel=$nproc"; 			apt-get build-dep -y postgresql-common-dev; 			apt-get source --compile postgresql-common-dev; 			_update_repo; 			apt-get build-dep -y "postgresql-$PG_MAJOR=$PG_VERSION"; 			apt-get source --compile "postgresql-$PG_MAJOR=$PG_VERSION"; 									apt-mark showmanual | xargs apt-mark auto > /dev/null; 			apt-mark manual $savedAptMark; 						ls -lAFh; 			_update_repo; 			grep '^Package: ' Packages; 			cd /; 			;; 	esac; 		apt-get install -y --no-install-recommends postgresql-common; 	sed -ri 's/#(create_main_cluster) .*$/\1 = false/' /etc/postgresql-common/createcluster.conf; 	apt-get install -y --no-install-recommends 		"postgresql-$PG_MAJOR=$PG_VERSION" 	; 		rm -rf /var/lib/apt/lists/*; 		if [ -n "$tempDir" ]; then 		apt-get purge -y --auto-remove; 		rm -rf "$tempDir" /etc/apt/sources.list.d/temp.list; 	fi; 		find /usr -name '*.pyc' -type f -exec bash -c 'for pyc; do dpkg -S "$pyc" &> /dev/null || rm -vf "$pyc"; done' -- '{}' +; 		postgres --version # buildkit
# Sat, 19 Dec 2026 02:42:17 GMT
RUN set -eux; 	dpkg-divert --add --rename --divert "/usr/share/postgresql/postgresql.conf.sample.dpkg" "/usr/share/postgresql/$PG_MAJOR/postgresql.conf.sample"; 	cp -v /usr/share/postgresql/postgresql.conf.sample.dpkg /usr/share/postgresql/postgresql.conf.sample; 	ln -sv ../postgresql.conf.sample "/usr/share/postgresql/$PG_MAJOR/"; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/share/postgresql/postgresql.conf.sample # buildkit
# Sat, 19 Dec 2026 02:42:17 GMT
ENV PGDATA=/var/lib/postgresql/data
# Sat, 19 Dec 2026 02:42:17 GMT
RUN install --verbose --directory --owner postgres --group postgres --mode 1777 "$PGDATA" # buildkit
# Sat, 19 Dec 2026 02:42:17 GMT
VOLUME [/var/lib/postgresql/data]
# Sat, 19 Dec 2026 02:42:17 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:42:17 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Sat, 19 Dec 2026 02:42:17 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:42:17 GMT
STOPSIGNAL SIGINT
# Sat, 19 Dec 2026 02:42:17 GMT
EXPOSE map[5432/tcp:{}]
# Sat, 19 Dec 2026 02:42:17 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:fa3b425bceec8c30f26c22d8a5db7c56ee56338a3482a586601cac5c53df26c6`  
		Last Modified: Sat, 19 Dec 2026 01:16:48 GMT  
		Size: 31.4 MB (31445065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2f24f0a554e0453eb57bc99e531bcdb286f3f76e3670412fec7191cb23dd7392`  
		Last Modified: Sat, 19 Dec 2026 02:42:32 GMT  
		Size: 1.3 KB (1324 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:220633bdef4f2f2efe041a4d4f5338908fdd68f7164d9ca5c866643ed899ae65`  
		Last Modified: Sat, 19 Dec 2026 02:42:32 GMT  
		Size: 6.6 MB (6631573 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2241b3e7e7a0fee50c8e9ca7b5d876fcc4575356c9674675e5f05c1d4914d1f7`  
		Last Modified: Sat, 19 Dec 2026 02:42:32 GMT  
		Size: 1.2 MB (1230311 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1be9444ca02c3a6f6ef30b87df0085a27427935ca86301dc52c78c939ebab148`  
		Last Modified: Sat, 19 Dec 2026 02:42:32 GMT  
		Size: 8.2 MB (8207896 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c08648b568b692b08e7cfd1382e7a795fd8c970ce3bd2e1681fef793b7917425`  
		Last Modified: Sat, 19 Dec 2026 02:42:33 GMT  
		Size: 1.3 MB (1309244 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84ddb25e7504eeed17a434a611f1e7dbc1b2b09858c4fbf1e93a59ba1949a215`  
		Last Modified: Sat, 19 Dec 2026 02:42:33 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2618816cb148b0dea61d2806c6c29525b1c2ae8bc91d69fd5bb44feef98e0291`  
		Last Modified: Sat, 19 Dec 2026 02:42:33 GMT  
		Size: 3.1 KB (3143 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3a228e68fa5ea05a71bb359f9de3383e6e3002df9b407808ce3f496ef2453c3d`  
		Last Modified: Sat, 19 Dec 2026 02:42:35 GMT  
		Size: 52.0 MB (51984753 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:00d17a200c8de0dbf6dd8dcebcec495168d27a36f70cbaa07f374df2fa1de4ee`  
		Last Modified: Sat, 19 Dec 2026 02:42:34 GMT  
		Size: 9.9 KB (9937 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20cbe93b3714e9e5ce71484071f76593aa5ec9f60158e15114fbb748e329b6d5`  
		Last Modified: Sat, 19 Dec 2026 02:42:34 GMT  
		Size: 166.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:44b9b88a0c382aae4b70ddba2d622c97ed2841c87ff8d69ea858dfcba859623a`  
		Last Modified: Sat, 19 Dec 2026 02:42:35 GMT  
		Size: 6.2 KB (6171 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:15e359e8350c709d40b71254c93a62b35981e11c787b881bc3535537165884d7`  
		Last Modified: Sat, 19 Dec 2026 02:42:35 GMT  
		Size: 184.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:15-trixie` - unknown; unknown

```console
$ docker pull postgres@sha256:95a8a2e20883c0fa7582c72405cf9e852ed8aa1b394798daf63af6796a6676a2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.5 MB (5485424 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:86ff60f19a69d691556cd1a036f674d8a1238a887690ea1203b7ae30f75a18d2`

```dockerfile
```

-	Layers:
	-	`sha256:545c86960c0243011210177e1e8a94658341a8a7aac818295da2dee0b84da28b`  
		Last Modified: Sat, 19 Dec 2026 02:42:32 GMT  
		Size: 5.4 MB (5433331 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:673710d1f5d919338c0cab8a7a6db2b5c7b11362cee048884f2ca3777f9eed1e`  
		Last Modified: Sat, 19 Dec 2026 02:42:32 GMT  
		Size: 52.1 KB (52093 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:15-trixie` - linux; ppc64le

```console
$ docker pull postgres@sha256:0c53fceb4b0b8181082223521d9096c7b878e240e07a1b3b4f46bb0db9cadbe7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **177.2 MB (177150791 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:523f333ed6d0a412ade470bf817d2b725131f92b82631ee2505693ce67327148`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 04:22:57 GMT
RUN set -eux; 	groupadd -r postgres --gid=999; 	useradd -r -g postgres --uid=999 --home-dir=/var/lib/postgresql --shell=/bin/bash postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql; 		mkdir -p /usr/local/lib/tmpfiles.d; 	printf '%s\n' 		'd /var/lib/postgresql 1777 postgres postgres' 		'd /run/postgresql 3777 postgres postgres' 		> /usr/local/lib/tmpfiles.d/postgresql-common.conf # buildkit
# Sat, 19 Dec 2026 04:23:09 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		gnupg 		less 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 04:23:25 GMT
ENV GOSU_VERSION=1.20
# Sat, 19 Dec 2026 04:23:25 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates wget; 	rm -rf /var/lib/apt/lists/*; 	dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Sat, 19 Dec 2026 04:23:38 GMT
RUN set -eux; 	if [ -f /etc/dpkg/dpkg.cfg.d/docker ]; then 		grep -q '/usr/share/locale' /etc/dpkg/dpkg.cfg.d/docker; 		sed -ri '/\/usr\/share\/locale/d' /etc/dpkg/dpkg.cfg.d/docker; 		! grep -q '/usr/share/locale' /etc/dpkg/dpkg.cfg.d/docker; 	fi; 	apt-get update; apt-get install -y --no-install-recommends locales; rm -rf /var/lib/apt/lists/*; 	echo 'en_US.UTF-8 UTF-8' >> /etc/locale.gen; 	locale-gen; 	locale -a | grep 'en_US.utf8' # buildkit
# Sat, 19 Dec 2026 04:23:38 GMT
ENV LANG=en_US.utf8
# Sat, 19 Dec 2026 04:23:47 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libnss-wrapper 		xz-utils 		zstd 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 04:23:48 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Sat, 19 Dec 2026 04:23:49 GMT
RUN set -ex; 	key='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'; 	export GNUPGHOME="$(mktemp -d)"; 	mkdir -p /usr/local/share/keyrings/; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /usr/local/share/keyrings/postgres.gpg.asc; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 04:23:49 GMT
ENV PG_MAJOR=15
# Sat, 19 Dec 2026 04:23:49 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/lib/postgresql/15/bin
# Sat, 19 Dec 2026 04:23:49 GMT
ENV PG_VERSION=15.20-1.pgdg13+1
# Sat, 19 Dec 2026 04:33:02 GMT
RUN set -ex; 		export PYTHONDONTWRITEBYTECODE=1; 		dpkgArch="$(dpkg --print-architecture)"; 	aptRepo="[ signed-by=/usr/local/share/keyrings/postgres.gpg.asc ] http://apt.postgresql.org/pub/repos/apt trixie-pgdg main $PG_MAJOR"; 	case "$dpkgArch" in 		amd64 | arm64 | loong64 | ppc64el) 			echo "deb $aptRepo" > /etc/apt/sources.list.d/pgdg.list; 			apt-get update; 			;; 		*) 			echo "deb-src $aptRepo" > /etc/apt/sources.list.d/pgdg.list; 						savedAptMark="$(apt-mark showmanual)"; 						tempDir="$(mktemp -d)"; 			cd "$tempDir"; 						apt-get update; 			apt-get install -y --no-install-recommends dpkg-dev; 			echo "deb [ trusted=yes ] file://$tempDir ./" > /etc/apt/sources.list.d/temp.list; 			_update_repo() { 				dpkg-scanpackages . > Packages; 				apt-get -o Acquire::GzipIndexes=false update; 			}; 			_update_repo; 						nproc="$(nproc)"; 			export DEB_BUILD_OPTIONS="nocheck parallel=$nproc"; 			apt-get build-dep -y postgresql-common-dev; 			apt-get source --compile postgresql-common-dev; 			_update_repo; 			apt-get build-dep -y "postgresql-$PG_MAJOR=$PG_VERSION"; 			apt-get source --compile "postgresql-$PG_MAJOR=$PG_VERSION"; 									apt-mark showmanual | xargs apt-mark auto > /dev/null; 			apt-mark manual $savedAptMark; 						ls -lAFh; 			_update_repo; 			grep '^Package: ' Packages; 			cd /; 			;; 	esac; 		apt-get install -y --no-install-recommends postgresql-common; 	sed -ri 's/#(create_main_cluster) .*$/\1 = false/' /etc/postgresql-common/createcluster.conf; 	apt-get install -y --no-install-recommends 		"postgresql-$PG_MAJOR=$PG_VERSION" 	; 		rm -rf /var/lib/apt/lists/*; 		if [ -n "$tempDir" ]; then 		apt-get purge -y --auto-remove; 		rm -rf "$tempDir" /etc/apt/sources.list.d/temp.list; 	fi; 		find /usr -name '*.pyc' -type f -exec bash -c 'for pyc; do dpkg -S "$pyc" &> /dev/null || rm -vf "$pyc"; done' -- '{}' +; 		postgres --version # buildkit
# Sat, 19 Dec 2026 04:33:03 GMT
RUN set -eux; 	dpkg-divert --add --rename --divert "/usr/share/postgresql/postgresql.conf.sample.dpkg" "/usr/share/postgresql/$PG_MAJOR/postgresql.conf.sample"; 	cp -v /usr/share/postgresql/postgresql.conf.sample.dpkg /usr/share/postgresql/postgresql.conf.sample; 	ln -sv ../postgresql.conf.sample "/usr/share/postgresql/$PG_MAJOR/"; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/share/postgresql/postgresql.conf.sample # buildkit
# Sat, 19 Dec 2026 04:33:03 GMT
ENV PGDATA=/var/lib/postgresql/data
# Sat, 19 Dec 2026 04:33:04 GMT
RUN install --verbose --directory --owner postgres --group postgres --mode 1777 "$PGDATA" # buildkit
# Sat, 19 Dec 2026 04:33:04 GMT
VOLUME [/var/lib/postgresql/data]
# Sat, 19 Dec 2026 04:33:04 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 04:33:05 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Sat, 19 Dec 2026 04:33:05 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 04:33:05 GMT
STOPSIGNAL SIGINT
# Sat, 19 Dec 2026 04:33:05 GMT
EXPOSE map[5432/tcp:{}]
# Sat, 19 Dec 2026 04:33:05 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:a00ffc9f1441bd3e97b65fb4fe3c14a6963af981adf5b5b920791a131eb2384a`  
		Last Modified: Sat, 19 Dec 2026 01:18:24 GMT  
		Size: 33.7 MB (33738339 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98b05eebefb03a340e547017fa4eec2fdf0c764fcf613fc2cf9fa94d5c43bc04`  
		Last Modified: Sat, 19 Dec 2026 04:25:26 GMT  
		Size: 1.3 KB (1325 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f454012d45df09a28be236868f025f88a743168d10c5a215190700ff96e1c4c2`  
		Last Modified: Sat, 19 Dec 2026 04:25:27 GMT  
		Size: 7.1 MB (7076900 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:426581fa0f9fbcc459a7afd5f9ece34bfe858591b0e9d9cb5956e82bbdfee06a`  
		Last Modified: Sat, 19 Dec 2026 04:25:27 GMT  
		Size: 1.2 MB (1219212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1033e121b37ed3757545fd7e990a76ca65d0122906bacc4e0d9cf032f3c3e9d4`  
		Last Modified: Sat, 19 Dec 2026 04:25:27 GMT  
		Size: 8.2 MB (8207925 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99fe3a2c2c9500b42ab6c30080d69469ef7fb181c9c5e891ed2d943d4023d23e`  
		Last Modified: Sat, 19 Dec 2026 04:25:27 GMT  
		Size: 1.4 MB (1395246 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:daf7b4c43dd10b449c3eb8d381f3ee10b8759de8112523141cb994d373dd73ea`  
		Last Modified: Sat, 19 Dec 2026 04:25:28 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9c214337c0e3285eb5e67deb4abee31b12e86bb813c2c4c0a51bf24a3eb968db`  
		Last Modified: Sat, 19 Dec 2026 04:25:28 GMT  
		Size: 3.1 KB (3144 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:932602cde6bfc26558a48396b79779c22a142e8193706ebcb4518247315625e2`  
		Last Modified: Sat, 19 Dec 2026 04:33:57 GMT  
		Size: 125.5 MB (125492129 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6f4cb526a66e1c4923eaa7a3bea10fa3041387c5016f55b5ddcfabd078346f86`  
		Last Modified: Sat, 19 Dec 2026 04:33:54 GMT  
		Size: 9.9 KB (9932 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee4c30375e007121d2137ae606e763b4ac14c79ae9440c757c66857d11ab28bd`  
		Last Modified: Sat, 19 Dec 2026 04:33:54 GMT  
		Size: 167.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1e182e9e9e07b7f36b7132fb743667aaa2b372b386e1c677458473a311c73b7e`  
		Last Modified: Sat, 19 Dec 2026 04:33:54 GMT  
		Size: 6.2 KB (6171 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0ea4e6b8bbadb4c8cdfa570062b2cb1ab69239918d78ce5e9a60c9086ba061f5`  
		Last Modified: Sat, 19 Dec 2026 04:33:55 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:15-trixie` - unknown; unknown

```console
$ docker pull postgres@sha256:ffc7d33077a0720b31df34909e1b4c13d82e8f88e52b8228ce071a7505b0da22
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.1 MB (6096033 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:707045a064a1f1c1f85c8131488c0008d2fe8970f244b2505d104039838413a4`

```dockerfile
```

-	Layers:
	-	`sha256:1e9e50065a8136449d79776ba6af8f1653a6cf36e46e2ff3fe2743de9df0e153`  
		Last Modified: Sat, 19 Dec 2026 04:33:54 GMT  
		Size: 6.0 MB (6043819 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:61580341c8d0c69a8a74ae4d634963013cc1be526c36dfdc82b7ffd144d875c8`  
		Last Modified: Sat, 19 Dec 2026 04:33:54 GMT  
		Size: 52.2 KB (52214 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:15-trixie` - linux; riscv64

```console
$ docker pull postgres@sha256:9cf1042d0b543e6528af46883798eb358c50cd218cc6bc6b28e480e7c4e01b23
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **96.4 MB (96356177 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bd567b0df5b5aae4f7c65b7bb3eeeed16b3d405879cb4249068b5902f1ebe858`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1795392000'
# Thu, 26 Nov 2026 10:41:53 GMT
RUN set -eux; 	groupadd -r postgres --gid=999; 	useradd -r -g postgres --uid=999 --home-dir=/var/lib/postgresql --shell=/bin/bash postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql; 		mkdir -p /usr/local/lib/tmpfiles.d; 	printf '%s\n' 		'd /var/lib/postgresql 1777 postgres postgres' 		'd /run/postgresql 3777 postgres postgres' 		> /usr/local/lib/tmpfiles.d/postgresql-common.conf # buildkit
# Thu, 26 Nov 2026 10:42:52 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		gnupg 		less 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 26 Nov 2026 10:43:55 GMT
ENV GOSU_VERSION=1.20
# Thu, 26 Nov 2026 10:43:55 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates wget; 	rm -rf /var/lib/apt/lists/*; 	dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 26 Nov 2026 10:45:00 GMT
RUN set -eux; 	if [ -f /etc/dpkg/dpkg.cfg.d/docker ]; then 		grep -q '/usr/share/locale' /etc/dpkg/dpkg.cfg.d/docker; 		sed -ri '/\/usr\/share\/locale/d' /etc/dpkg/dpkg.cfg.d/docker; 		! grep -q '/usr/share/locale' /etc/dpkg/dpkg.cfg.d/docker; 	fi; 	apt-get update; apt-get install -y --no-install-recommends locales; rm -rf /var/lib/apt/lists/*; 	echo 'en_US.UTF-8 UTF-8' >> /etc/locale.gen; 	locale-gen; 	locale -a | grep 'en_US.utf8' # buildkit
# Thu, 26 Nov 2026 10:45:00 GMT
ENV LANG=en_US.utf8
# Thu, 26 Nov 2026 10:45:43 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libnss-wrapper 		xz-utils 		zstd 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 26 Nov 2026 10:45:44 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Thu, 26 Nov 2026 10:45:45 GMT
RUN set -ex; 	key='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'; 	export GNUPGHOME="$(mktemp -d)"; 	mkdir -p /usr/local/share/keyrings/; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /usr/local/share/keyrings/postgres.gpg.asc; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" # buildkit
# Thu, 26 Nov 2026 10:45:45 GMT
ENV PG_MAJOR=15
# Thu, 26 Nov 2026 10:45:45 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/lib/postgresql/15/bin
# Thu, 26 Nov 2026 10:45:45 GMT
ENV PG_VERSION=15.20-1.pgdg13+1
# Thu, 26 Nov 2026 21:44:28 GMT
RUN set -ex; 		export PYTHONDONTWRITEBYTECODE=1; 		dpkgArch="$(dpkg --print-architecture)"; 	aptRepo="[ signed-by=/usr/local/share/keyrings/postgres.gpg.asc ] http://apt.postgresql.org/pub/repos/apt trixie-pgdg main $PG_MAJOR"; 	case "$dpkgArch" in 		amd64 | arm64 | loong64 | ppc64el) 			echo "deb $aptRepo" > /etc/apt/sources.list.d/pgdg.list; 			apt-get update; 			;; 		*) 			echo "deb-src $aptRepo" > /etc/apt/sources.list.d/pgdg.list; 						savedAptMark="$(apt-mark showmanual)"; 						tempDir="$(mktemp -d)"; 			cd "$tempDir"; 						apt-get update; 			apt-get install -y --no-install-recommends dpkg-dev; 			echo "deb [ trusted=yes ] file://$tempDir ./" > /etc/apt/sources.list.d/temp.list; 			_update_repo() { 				dpkg-scanpackages . > Packages; 				apt-get -o Acquire::GzipIndexes=false update; 			}; 			_update_repo; 						nproc="$(nproc)"; 			export DEB_BUILD_OPTIONS="nocheck parallel=$nproc"; 			apt-get build-dep -y postgresql-common-dev; 			apt-get source --compile postgresql-common-dev; 			_update_repo; 			apt-get build-dep -y "postgresql-$PG_MAJOR=$PG_VERSION"; 			apt-get source --compile "postgresql-$PG_MAJOR=$PG_VERSION"; 									apt-mark showmanual | xargs apt-mark auto > /dev/null; 			apt-mark manual $savedAptMark; 						ls -lAFh; 			_update_repo; 			grep '^Package: ' Packages; 			cd /; 			;; 	esac; 		apt-get install -y --no-install-recommends postgresql-common; 	sed -ri 's/#(create_main_cluster) .*$/\1 = false/' /etc/postgresql-common/createcluster.conf; 	apt-get install -y --no-install-recommends 		"postgresql-$PG_MAJOR=$PG_VERSION" 	; 		rm -rf /var/lib/apt/lists/*; 		if [ -n "$tempDir" ]; then 		apt-get purge -y --auto-remove; 		rm -rf "$tempDir" /etc/apt/sources.list.d/temp.list; 	fi; 		find /usr -name '*.pyc' -type f -exec bash -c 'for pyc; do dpkg -S "$pyc" &> /dev/null || rm -vf "$pyc"; done' -- '{}' +; 		postgres --version # buildkit
# Thu, 26 Nov 2026 21:44:29 GMT
RUN set -eux; 	dpkg-divert --add --rename --divert "/usr/share/postgresql/postgresql.conf.sample.dpkg" "/usr/share/postgresql/$PG_MAJOR/postgresql.conf.sample"; 	cp -v /usr/share/postgresql/postgresql.conf.sample.dpkg /usr/share/postgresql/postgresql.conf.sample; 	ln -sv ../postgresql.conf.sample "/usr/share/postgresql/$PG_MAJOR/"; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/share/postgresql/postgresql.conf.sample # buildkit
# Thu, 26 Nov 2026 21:44:29 GMT
ENV PGDATA=/var/lib/postgresql/data
# Thu, 26 Nov 2026 21:44:29 GMT
RUN install --verbose --directory --owner postgres --group postgres --mode 1777 "$PGDATA" # buildkit
# Thu, 26 Nov 2026 21:44:29 GMT
VOLUME [/var/lib/postgresql/data]
# Thu, 26 Nov 2026 21:44:29 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Thu, 26 Nov 2026 21:44:30 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Thu, 26 Nov 2026 21:44:30 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 26 Nov 2026 21:44:30 GMT
STOPSIGNAL SIGINT
# Thu, 26 Nov 2026 21:44:30 GMT
EXPOSE map[5432/tcp:{}]
# Thu, 26 Nov 2026 21:44:30 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:b07b5cc48f273ac97ec9a206cde2c52bcddea72c7c92bb45fdccce25449d7ee7`  
		Last Modified: Tue, 24 Nov 2026 03:57:16 GMT  
		Size: 28.3 MB (28333648 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a30ea98b6496f1ce82fecd1e77323085616a23c25bde1ecce3669422ea77f6be`  
		Last Modified: Thu, 26 Nov 2026 12:59:29 GMT  
		Size: 1.3 KB (1322 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:08bd72b5ea3a574969e51705572c5f8963722f952cfee8128c7eb3939ce9af95`  
		Last Modified: Thu, 26 Nov 2026 12:59:32 GMT  
		Size: 6.3 MB (6293064 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f84d4ed02040c33ddc62bc1ef4aa26e38bc1ed21ddd1dafafd582ef66964eac9`  
		Last Modified: Thu, 26 Nov 2026 12:59:30 GMT  
		Size: 1.2 MB (1202796 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d2199953116dcd8f80d2320ca02251111e692e785a5dc3c9a85550e10b6a517`  
		Last Modified: Thu, 26 Nov 2026 12:59:33 GMT  
		Size: 8.2 MB (8203772 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c9c365d3ec4f4b251e8143c8fb80f5e406b7e7aabb53a25878388ea91a53d7eb`  
		Last Modified: Thu, 26 Nov 2026 12:59:33 GMT  
		Size: 1.8 MB (1825615 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7f2fc1ea1b912611eef3e2825ebc9bed044060202f772519b6297f9e36980ece`  
		Last Modified: Thu, 26 Nov 2026 12:59:32 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:04535e0cd35ac57633164a9bb882821a503ecbd3c5dc4bd97f5ac641558ced4e`  
		Last Modified: Thu, 26 Nov 2026 12:59:34 GMT  
		Size: 3.1 KB (3142 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:129b81103266ee732d4c61b9bc6f696f7d972a079b9d65ef9205c57af0be4cf5`  
		Last Modified: Thu, 26 Nov 2026 21:47:16 GMT  
		Size: 50.5 MB (50476304 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:003fe521b800ae239f0880a7371691440f4c8164ba746fabb722a731b696d590`  
		Last Modified: Thu, 26 Nov 2026 21:47:08 GMT  
		Size: 9.9 KB (9943 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5ddc19565599f29bcecfd45c067c25b11c7df43b67c7c1fd1d34881520a41f71`  
		Last Modified: Thu, 26 Nov 2026 21:47:08 GMT  
		Size: 166.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e94507c8db5fcdb35c5dd6674764e0b0a633d12a112248c8653138bf36432922`  
		Last Modified: Thu, 26 Nov 2026 21:47:08 GMT  
		Size: 6.1 KB (6105 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed54b774fa07cef5447b7f84fd6798dc81cb90d607f2cb0c9b7d02a73d6a1aaa`  
		Last Modified: Thu, 26 Nov 2026 21:47:09 GMT  
		Size: 184.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:15-trixie` - unknown; unknown

```console
$ docker pull postgres@sha256:50321a0e56e75f842dd9d5080cd5b4f5e03b63337f2deb69328a8c6df288fb73
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5448482 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d6eef5970177fb888666e3837cce05c4c8f0887f51afdcc77ea0480f56badbf8`

```dockerfile
```

-	Layers:
	-	`sha256:3d1342cd33d979c1834958b74892b68dbee53c730d7aec466148de6f57da8d4a`  
		Last Modified: Thu, 26 Nov 2026 21:47:09 GMT  
		Size: 5.4 MB (5396273 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c5b4492b3a6d95ef919b883ef5bef23ad8db3d56ddd3e44bb3aba3d1cef84780`  
		Last Modified: Thu, 26 Nov 2026 21:47:07 GMT  
		Size: 52.2 KB (52209 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:15-trixie` - linux; s390x

```console
$ docker pull postgres@sha256:dd19e6b908c579380bc33c30bf5791ec8ce8063390a774b17455b84e90e2e54a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **178.8 MB (178789665 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:976fee003437bd31ac180b4131d291db9cceaf1602eed9982284c7b09d031471`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:54:39 GMT
RUN set -eux; 	groupadd -r postgres --gid=999; 	useradd -r -g postgres --uid=999 --home-dir=/var/lib/postgresql --shell=/bin/bash postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql; 		mkdir -p /usr/local/lib/tmpfiles.d; 	printf '%s\n' 		'd /var/lib/postgresql 1777 postgres postgres' 		'd /run/postgresql 3777 postgres postgres' 		> /usr/local/lib/tmpfiles.d/postgresql-common.conf # buildkit
# Sat, 19 Dec 2026 02:54:51 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		gnupg 		less 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:55:01 GMT
ENV GOSU_VERSION=1.20
# Sat, 19 Dec 2026 02:55:01 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates wget; 	rm -rf /var/lib/apt/lists/*; 	dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Sat, 19 Dec 2026 02:55:07 GMT
RUN set -eux; 	if [ -f /etc/dpkg/dpkg.cfg.d/docker ]; then 		grep -q '/usr/share/locale' /etc/dpkg/dpkg.cfg.d/docker; 		sed -ri '/\/usr\/share\/locale/d' /etc/dpkg/dpkg.cfg.d/docker; 		! grep -q '/usr/share/locale' /etc/dpkg/dpkg.cfg.d/docker; 	fi; 	apt-get update; apt-get install -y --no-install-recommends locales; rm -rf /var/lib/apt/lists/*; 	echo 'en_US.UTF-8 UTF-8' >> /etc/locale.gen; 	locale-gen; 	locale -a | grep 'en_US.utf8' # buildkit
# Sat, 19 Dec 2026 02:55:07 GMT
ENV LANG=en_US.utf8
# Sat, 19 Dec 2026 02:55:12 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libnss-wrapper 		xz-utils 		zstd 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:55:12 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Sat, 19 Dec 2026 02:55:13 GMT
RUN set -ex; 	key='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'; 	export GNUPGHOME="$(mktemp -d)"; 	mkdir -p /usr/local/share/keyrings/; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /usr/local/share/keyrings/postgres.gpg.asc; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:55:13 GMT
ENV PG_MAJOR=15
# Sat, 19 Dec 2026 02:55:13 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/lib/postgresql/15/bin
# Sat, 19 Dec 2026 02:55:13 GMT
ENV PG_VERSION=15.20-1.pgdg13+1
# Sat, 19 Dec 2026 03:29:02 GMT
RUN set -ex; 		export PYTHONDONTWRITEBYTECODE=1; 		dpkgArch="$(dpkg --print-architecture)"; 	aptRepo="[ signed-by=/usr/local/share/keyrings/postgres.gpg.asc ] http://apt.postgresql.org/pub/repos/apt trixie-pgdg main $PG_MAJOR"; 	case "$dpkgArch" in 		amd64 | arm64 | loong64 | ppc64el) 			echo "deb $aptRepo" > /etc/apt/sources.list.d/pgdg.list; 			apt-get update; 			;; 		*) 			echo "deb-src $aptRepo" > /etc/apt/sources.list.d/pgdg.list; 						savedAptMark="$(apt-mark showmanual)"; 						tempDir="$(mktemp -d)"; 			cd "$tempDir"; 						apt-get update; 			apt-get install -y --no-install-recommends dpkg-dev; 			echo "deb [ trusted=yes ] file://$tempDir ./" > /etc/apt/sources.list.d/temp.list; 			_update_repo() { 				dpkg-scanpackages . > Packages; 				apt-get -o Acquire::GzipIndexes=false update; 			}; 			_update_repo; 						nproc="$(nproc)"; 			export DEB_BUILD_OPTIONS="nocheck parallel=$nproc"; 			apt-get build-dep -y postgresql-common-dev; 			apt-get source --compile postgresql-common-dev; 			_update_repo; 			apt-get build-dep -y "postgresql-$PG_MAJOR=$PG_VERSION"; 			apt-get source --compile "postgresql-$PG_MAJOR=$PG_VERSION"; 									apt-mark showmanual | xargs apt-mark auto > /dev/null; 			apt-mark manual $savedAptMark; 						ls -lAFh; 			_update_repo; 			grep '^Package: ' Packages; 			cd /; 			;; 	esac; 		apt-get install -y --no-install-recommends postgresql-common; 	sed -ri 's/#(create_main_cluster) .*$/\1 = false/' /etc/postgresql-common/createcluster.conf; 	apt-get install -y --no-install-recommends 		"postgresql-$PG_MAJOR=$PG_VERSION" 	; 		rm -rf /var/lib/apt/lists/*; 		if [ -n "$tempDir" ]; then 		apt-get purge -y --auto-remove; 		rm -rf "$tempDir" /etc/apt/sources.list.d/temp.list; 	fi; 		find /usr -name '*.pyc' -type f -exec bash -c 'for pyc; do dpkg -S "$pyc" &> /dev/null || rm -vf "$pyc"; done' -- '{}' +; 		postgres --version # buildkit
# Sat, 19 Dec 2026 03:29:02 GMT
RUN set -eux; 	dpkg-divert --add --rename --divert "/usr/share/postgresql/postgresql.conf.sample.dpkg" "/usr/share/postgresql/$PG_MAJOR/postgresql.conf.sample"; 	cp -v /usr/share/postgresql/postgresql.conf.sample.dpkg /usr/share/postgresql/postgresql.conf.sample; 	ln -sv ../postgresql.conf.sample "/usr/share/postgresql/$PG_MAJOR/"; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/share/postgresql/postgresql.conf.sample # buildkit
# Sat, 19 Dec 2026 03:29:02 GMT
ENV PGDATA=/var/lib/postgresql/data
# Sat, 19 Dec 2026 03:29:03 GMT
RUN install --verbose --directory --owner postgres --group postgres --mode 1777 "$PGDATA" # buildkit
# Sat, 19 Dec 2026 03:29:03 GMT
VOLUME [/var/lib/postgresql/data]
# Sat, 19 Dec 2026 03:29:03 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 03:29:04 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Sat, 19 Dec 2026 03:29:04 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 03:29:04 GMT
STOPSIGNAL SIGINT
# Sat, 19 Dec 2026 03:29:04 GMT
EXPOSE map[5432/tcp:{}]
# Sat, 19 Dec 2026 03:29:04 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:f125d8b13baf3a55a16153639c3289f9c3c054b56d62c9ffad887c39f55b6ce5`  
		Last Modified: Sat, 19 Dec 2026 01:16:26 GMT  
		Size: 30.0 MB (29994235 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:011c6672547063bee45f82917aa134cd5109a6eedfd03d6ee669bc6cefbf9962`  
		Last Modified: Sat, 19 Dec 2026 03:14:01 GMT  
		Size: 1.3 KB (1325 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:315c871ac05d5cabdcd96c35831fffa776cb590ae9d1be37108325c29c06fd9c`  
		Last Modified: Sat, 19 Dec 2026 03:14:01 GMT  
		Size: 6.4 MB (6408809 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e728dec188e6267e5bee9e3bed8c901871ab3068e8583e44823b5cb45f4d1ff8`  
		Last Modified: Sat, 19 Dec 2026 03:14:01 GMT  
		Size: 1.2 MB (1235724 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f72fdc67df4ae4e02712a884bbec909ef7e17d425646e4c0393f8740b0250019`  
		Last Modified: Sat, 19 Dec 2026 03:14:01 GMT  
		Size: 8.3 MB (8263136 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f972d572a4be0fda6fdca09deb6f2772f1c2ace892685cc2574271bc2200b2ff`  
		Last Modified: Sat, 19 Dec 2026 03:14:02 GMT  
		Size: 1.4 MB (1398983 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55c7444eb79f9edfeee7d79e2c24ce28119f4d171994924af5ed6f588390ed4a`  
		Last Modified: Sat, 19 Dec 2026 03:14:02 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:50d7cfc7bbe2e3fa2fdea3170e4e47f188863879f382bc0a2cc27bc696839756`  
		Last Modified: Sat, 19 Dec 2026 03:14:02 GMT  
		Size: 3.1 KB (3139 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad9aaa2ef678583b80a9ff2e18d4d8bf858cf72975b16051af0735a6f54374b7`  
		Last Modified: Sat, 19 Dec 2026 03:29:55 GMT  
		Size: 131.5 MB (131467733 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5b334ba00474784f76317fa80e4ddb6c5576417b5f7fcf526b585975bccd090e`  
		Last Modified: Sat, 19 Dec 2026 03:29:52 GMT  
		Size: 9.9 KB (9941 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aab7fab40f593010a73398933352acf9c477f0a4e084355dc0eda5c4424e4f11`  
		Last Modified: Sat, 19 Dec 2026 03:29:52 GMT  
		Size: 167.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:08ac6abb239d3ba9d31bf37e68b64e1cf02c054e52210a7d44fad462b61c4972`  
		Last Modified: Sat, 19 Dec 2026 03:29:52 GMT  
		Size: 6.2 KB (6172 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:765dc86f977cb8ae65d4c14087e5e0f4da235a895a50092d9a19d8b685df6256`  
		Last Modified: Sat, 19 Dec 2026 03:29:53 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:15-trixie` - unknown; unknown

```console
$ docker pull postgres@sha256:828158b390b0e3ba80061778301263ccc34f063ad8fd909d4a3b1aa6d47feb35
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.1 MB (6106261 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ed5bc3ae4b689a1be0ea997ca9f931a07d9e9f59e9c782e42c0a60a391e03ce7`

```dockerfile
```

-	Layers:
	-	`sha256:c21de5e10bd38b4515628ad810802893ff28c16c147fda95a5e4321fc71311b7`  
		Last Modified: Sat, 19 Dec 2026 03:29:52 GMT  
		Size: 6.1 MB (6054111 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a6489520493c0e19327968a121230f157580600fc298f27e5592590057f46c87`  
		Last Modified: Sat, 19 Dec 2026 03:29:52 GMT  
		Size: 52.1 KB (52150 bytes)  
		MIME: application/vnd.in-toto+json
