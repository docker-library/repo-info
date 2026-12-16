## `postgres:18-bookworm`

```console
$ docker pull postgres@sha256:d61945156bb80d74caf2b77220d826eca2c1bc4e28fc8d9a4b3b7addd490ad3d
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

### `postgres:18-bookworm` - linux; amd64

```console
$ docker pull postgres@sha256:9de48fa2ddf18d60a94eca863cd5148ac818b5e896e5ec7801430e2bb9fec06a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **172.4 MB (172411183 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c6b75e08e99350dcccd98791a9a9992bb21e6d93bf5f00f2550a93ee71efe503`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Wed, 16 Dec 2026 00:55:11 GMT
RUN set -eux; 	groupadd -r postgres --gid=999; 	useradd -r -g postgres --uid=999 --home-dir=/var/lib/postgresql --shell=/bin/bash postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql; 		mkdir -p /usr/local/lib/tmpfiles.d; 	printf '%s\n' 		'd /var/lib/postgresql 1777 postgres postgres' 		'd /run/postgresql 3777 postgres postgres' 		> /usr/local/lib/tmpfiles.d/postgresql-common.conf # buildkit
# Wed, 16 Dec 2026 00:55:15 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		gnupg 		less 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 00:55:21 GMT
ENV GOSU_VERSION=1.20
# Wed, 16 Dec 2026 00:55:21 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates wget; 	rm -rf /var/lib/apt/lists/*; 	dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 16 Dec 2026 00:55:28 GMT
RUN set -eux; 	if [ -f /etc/dpkg/dpkg.cfg.d/docker ]; then 		grep -q '/usr/share/locale' /etc/dpkg/dpkg.cfg.d/docker; 		sed -ri '/\/usr\/share\/locale/d' /etc/dpkg/dpkg.cfg.d/docker; 		! grep -q '/usr/share/locale' /etc/dpkg/dpkg.cfg.d/docker; 	fi; 	apt-get update; apt-get install -y --no-install-recommends locales; rm -rf /var/lib/apt/lists/*; 	echo 'en_US.UTF-8 UTF-8' >> /etc/locale.gen; 	locale-gen; 	locale -a | grep 'en_US.utf8' # buildkit
# Wed, 16 Dec 2026 00:55:28 GMT
ENV LANG=en_US.utf8
# Wed, 16 Dec 2026 00:55:30 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libnss-wrapper 		xz-utils 		zstd 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 00:55:30 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 00:55:31 GMT
RUN set -ex; 	key='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'; 	export GNUPGHOME="$(mktemp -d)"; 	mkdir -p /usr/local/share/keyrings/; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /usr/local/share/keyrings/postgres.gpg.asc; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 16 Dec 2026 00:55:31 GMT
ENV PG_MAJOR=18
# Wed, 16 Dec 2026 00:55:31 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/lib/postgresql/18/bin
# Wed, 16 Dec 2026 00:55:31 GMT
ENV PG_VERSION=18.7-1.pgdg12+5
# Wed, 16 Dec 2026 00:55:48 GMT
RUN set -ex; 		export PYTHONDONTWRITEBYTECODE=1; 		dpkgArch="$(dpkg --print-architecture)"; 	aptRepo="[ signed-by=/usr/local/share/keyrings/postgres.gpg.asc ] http://apt.postgresql.org/pub/repos/apt bookworm-pgdg main $PG_MAJOR"; 	case "$dpkgArch" in 		amd64 | arm64 | ppc64el) 			echo "deb $aptRepo" > /etc/apt/sources.list.d/pgdg.list; 			apt-get update; 			;; 		*) 			echo "deb-src $aptRepo" > /etc/apt/sources.list.d/pgdg.list; 						savedAptMark="$(apt-mark showmanual)"; 						tempDir="$(mktemp -d)"; 			cd "$tempDir"; 						apt-get update; 			apt-get install -y --no-install-recommends dpkg-dev; 			echo "deb [ trusted=yes ] file://$tempDir ./" > /etc/apt/sources.list.d/temp.list; 			_update_repo() { 				dpkg-scanpackages . > Packages; 				apt-get -o Acquire::GzipIndexes=false update; 			}; 			_update_repo; 						nproc="$(nproc)"; 			export DEB_BUILD_OPTIONS="nocheck parallel=$nproc"; 			apt-get build-dep -y postgresql-common-dev; 			apt-get source --compile postgresql-common-dev; 			_update_repo; 			apt-get build-dep -y "postgresql-$PG_MAJOR=$PG_VERSION"; 			apt-get source --compile "postgresql-$PG_MAJOR=$PG_VERSION"; 									apt-mark showmanual | xargs apt-mark auto > /dev/null; 			apt-mark manual $savedAptMark; 						ls -lAFh; 			_update_repo; 			grep '^Package: ' Packages; 			cd /; 			;; 	esac; 		apt-get install -y --no-install-recommends postgresql-common; 	sed -ri 's/#(create_main_cluster) .*$/\1 = false/' /etc/postgresql-common/createcluster.conf; 	apt-get install -y --no-install-recommends 		"postgresql-$PG_MAJOR=$PG_VERSION" 	; 	if apt-get install -s "postgresql-$PG_MAJOR-jit" > /dev/null 2>&1; then 		apt-get install -y --no-install-recommends "postgresql-$PG_MAJOR-jit=$PG_VERSION"; 	fi; 		rm -rf /var/lib/apt/lists/*; 		if [ -n "$tempDir" ]; then 		apt-get purge -y --auto-remove; 		rm -rf "$tempDir" /etc/apt/sources.list.d/temp.list; 	fi; 		find /usr -name '*.pyc' -type f -exec bash -c 'for pyc; do dpkg -S "$pyc" &> /dev/null || rm -vf "$pyc"; done' -- '{}' +; 		postgres --version # buildkit
# Wed, 16 Dec 2026 00:55:48 GMT
RUN set -eux; 	dpkg-divert --add --rename --divert "/usr/share/postgresql/postgresql.conf.sample.dpkg" "/usr/share/postgresql/$PG_MAJOR/postgresql.conf.sample"; 	cp -v /usr/share/postgresql/postgresql.conf.sample.dpkg /usr/share/postgresql/postgresql.conf.sample; 	ln -sv ../postgresql.conf.sample "/usr/share/postgresql/$PG_MAJOR/"; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/share/postgresql/postgresql.conf.sample # buildkit
# Wed, 16 Dec 2026 00:55:48 GMT
ENV PGDATA=/var/lib/postgresql/18/docker
# Wed, 16 Dec 2026 00:55:48 GMT
VOLUME [/var/lib/postgresql]
# Wed, 16 Dec 2026 00:55:48 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 00:55:48 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Wed, 16 Dec 2026 00:55:48 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 00:55:48 GMT
STOPSIGNAL SIGINT
# Wed, 16 Dec 2026 00:55:48 GMT
EXPOSE map[5432/tcp:{}]
# Wed, 16 Dec 2026 00:55:48 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7573b351a988138bb32acb0bedc1177830fce73a8712ffd3693dcecde712506b`  
		Last Modified: Wed, 16 Dec 2026 00:56:10 GMT  
		Size: 1.3 KB (1324 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4336e98fe011c0b38bbfe1490e03ae101f1966dcd159fadd7783d0f920518877`  
		Last Modified: Wed, 16 Dec 2026 00:56:10 GMT  
		Size: 4.5 MB (4534219 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7b036db5dff993ff52f7e7afa977452452f79e1137498a39f6901731b19041b0`  
		Last Modified: Wed, 16 Dec 2026 00:56:10 GMT  
		Size: 1.3 MB (1251422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7949f9c047943909d59138230c1f9b14b1b8db440e748208eb59b12e8c87ba7c`  
		Last Modified: Wed, 16 Dec 2026 00:56:11 GMT  
		Size: 13.9 MB (13853795 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a7bee7cee0b40ccf5b2226536659f3f050cd522822ebc8ce262e54ee41681581`  
		Last Modified: Wed, 16 Dec 2026 00:56:11 GMT  
		Size: 1.5 MB (1536277 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b87d1fdb7e65d7ee13806a873e95306420d02608dac6039a3d882e7124a8cacd`  
		Last Modified: Wed, 16 Dec 2026 00:56:11 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e9cf8c0cfbb43eb0335069dc0dbce4063e53ce1100cd80bdd9dfbe6d0267f444`  
		Last Modified: Wed, 16 Dec 2026 00:56:11 GMT  
		Size: 3.1 KB (3144 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5bcd949fed238b805e78cdbc26d59630e0be6d7ab65b57ae08cac97ec1cfcd8a`  
		Last Modified: Wed, 16 Dec 2026 00:56:15 GMT  
		Size: 123.0 MB (122957245 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d2ccb98a9218ab14694f2b6becdc33b4227c6dc8f56d96bc9e7bf1f4cedba8d1`  
		Last Modified: Wed, 16 Dec 2026 00:56:12 GMT  
		Size: 19.3 KB (19323 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67529025299c775d57b487b444e427513de50baf2de68fe8b5b9a9e740b5f7b0`  
		Last Modified: Wed, 16 Dec 2026 00:56:13 GMT  
		Size: 6.2 KB (6173 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff03ea15d547b71f4fbe2447ab587aaf70bc19d3e7e031da1597643705c32790`  
		Last Modified: Wed, 16 Dec 2026 00:56:12 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:18-bookworm` - unknown; unknown

```console
$ docker pull postgres@sha256:5650025abc7e9455591c3b341cd45c4f21b1aa8a951cf88fc90490a0e2bef284
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.6 MB (6614722 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f27278d108cc73a889dc54096b42e3b3c48b4fe8efcb7e6e17dac2a3a1b38c6a`

```dockerfile
```

-	Layers:
	-	`sha256:0aa39395736d349a6215cb0e6c66373ff77cbad720bd948b7b70e7dbd59d68e2`  
		Last Modified: Wed, 16 Dec 2026 00:56:10 GMT  
		Size: 6.6 MB (6565016 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:87ba104ba17828b43328f8f4ef5b98e25f40409102408034dc39d1bfcbf43af3`  
		Last Modified: Wed, 16 Dec 2026 00:56:10 GMT  
		Size: 49.7 KB (49706 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:18-bookworm` - linux; arm variant v7

```console
$ docker pull postgres@sha256:d2b29be876fe648d451341616fcd572f4fd5fcab1a24f040e85e3e9dee1e4159
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **96.6 MB (96569537 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b64e83cbf84ff9f66a26eb063ff79e0e47d674bbe1e17542e58295d295de44d0`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1795392000'
# Wed, 16 Dec 2026 01:02:09 GMT
RUN set -eux; 	groupadd -r postgres --gid=999; 	useradd -r -g postgres --uid=999 --home-dir=/var/lib/postgresql --shell=/bin/bash postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql; 		mkdir -p /usr/local/lib/tmpfiles.d; 	printf '%s\n' 		'd /var/lib/postgresql 1777 postgres postgres' 		'd /run/postgresql 3777 postgres postgres' 		> /usr/local/lib/tmpfiles.d/postgresql-common.conf # buildkit
# Wed, 16 Dec 2026 01:02:15 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		gnupg 		less 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 01:02:23 GMT
ENV GOSU_VERSION=1.20
# Wed, 16 Dec 2026 01:02:23 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates wget; 	rm -rf /var/lib/apt/lists/*; 	dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 16 Dec 2026 01:02:31 GMT
RUN set -eux; 	if [ -f /etc/dpkg/dpkg.cfg.d/docker ]; then 		grep -q '/usr/share/locale' /etc/dpkg/dpkg.cfg.d/docker; 		sed -ri '/\/usr\/share\/locale/d' /etc/dpkg/dpkg.cfg.d/docker; 		! grep -q '/usr/share/locale' /etc/dpkg/dpkg.cfg.d/docker; 	fi; 	apt-get update; apt-get install -y --no-install-recommends locales; rm -rf /var/lib/apt/lists/*; 	echo 'en_US.UTF-8 UTF-8' >> /etc/locale.gen; 	locale-gen; 	locale -a | grep 'en_US.utf8' # buildkit
# Wed, 16 Dec 2026 01:02:31 GMT
ENV LANG=en_US.utf8
# Wed, 16 Dec 2026 01:02:35 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libnss-wrapper 		xz-utils 		zstd 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 01:02:35 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 01:02:35 GMT
RUN set -ex; 	key='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'; 	export GNUPGHOME="$(mktemp -d)"; 	mkdir -p /usr/local/share/keyrings/; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /usr/local/share/keyrings/postgres.gpg.asc; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 16 Dec 2026 01:02:35 GMT
ENV PG_MAJOR=18
# Wed, 16 Dec 2026 01:02:35 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/lib/postgresql/18/bin
# Wed, 16 Dec 2026 01:02:35 GMT
ENV PG_VERSION=18.7-1.pgdg12+5
# Wed, 16 Dec 2026 01:14:35 GMT
RUN set -ex; 		export PYTHONDONTWRITEBYTECODE=1; 		dpkgArch="$(dpkg --print-architecture)"; 	aptRepo="[ signed-by=/usr/local/share/keyrings/postgres.gpg.asc ] http://apt.postgresql.org/pub/repos/apt bookworm-pgdg main $PG_MAJOR"; 	case "$dpkgArch" in 		amd64 | arm64 | ppc64el) 			echo "deb $aptRepo" > /etc/apt/sources.list.d/pgdg.list; 			apt-get update; 			;; 		*) 			echo "deb-src $aptRepo" > /etc/apt/sources.list.d/pgdg.list; 						savedAptMark="$(apt-mark showmanual)"; 						tempDir="$(mktemp -d)"; 			cd "$tempDir"; 						apt-get update; 			apt-get install -y --no-install-recommends dpkg-dev; 			echo "deb [ trusted=yes ] file://$tempDir ./" > /etc/apt/sources.list.d/temp.list; 			_update_repo() { 				dpkg-scanpackages . > Packages; 				apt-get -o Acquire::GzipIndexes=false update; 			}; 			_update_repo; 						nproc="$(nproc)"; 			export DEB_BUILD_OPTIONS="nocheck parallel=$nproc"; 			apt-get build-dep -y postgresql-common-dev; 			apt-get source --compile postgresql-common-dev; 			_update_repo; 			apt-get build-dep -y "postgresql-$PG_MAJOR=$PG_VERSION"; 			apt-get source --compile "postgresql-$PG_MAJOR=$PG_VERSION"; 									apt-mark showmanual | xargs apt-mark auto > /dev/null; 			apt-mark manual $savedAptMark; 						ls -lAFh; 			_update_repo; 			grep '^Package: ' Packages; 			cd /; 			;; 	esac; 		apt-get install -y --no-install-recommends postgresql-common; 	sed -ri 's/#(create_main_cluster) .*$/\1 = false/' /etc/postgresql-common/createcluster.conf; 	apt-get install -y --no-install-recommends 		"postgresql-$PG_MAJOR=$PG_VERSION" 	; 	if apt-get install -s "postgresql-$PG_MAJOR-jit" > /dev/null 2>&1; then 		apt-get install -y --no-install-recommends "postgresql-$PG_MAJOR-jit=$PG_VERSION"; 	fi; 		rm -rf /var/lib/apt/lists/*; 		if [ -n "$tempDir" ]; then 		apt-get purge -y --auto-remove; 		rm -rf "$tempDir" /etc/apt/sources.list.d/temp.list; 	fi; 		find /usr -name '*.pyc' -type f -exec bash -c 'for pyc; do dpkg -S "$pyc" &> /dev/null || rm -vf "$pyc"; done' -- '{}' +; 		postgres --version # buildkit
# Wed, 16 Dec 2026 01:14:35 GMT
RUN set -eux; 	dpkg-divert --add --rename --divert "/usr/share/postgresql/postgresql.conf.sample.dpkg" "/usr/share/postgresql/$PG_MAJOR/postgresql.conf.sample"; 	cp -v /usr/share/postgresql/postgresql.conf.sample.dpkg /usr/share/postgresql/postgresql.conf.sample; 	ln -sv ../postgresql.conf.sample "/usr/share/postgresql/$PG_MAJOR/"; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/share/postgresql/postgresql.conf.sample # buildkit
# Wed, 16 Dec 2026 01:14:35 GMT
ENV PGDATA=/var/lib/postgresql/18/docker
# Wed, 16 Dec 2026 01:14:35 GMT
VOLUME [/var/lib/postgresql]
# Wed, 16 Dec 2026 01:14:35 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 01:14:35 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Wed, 16 Dec 2026 01:14:35 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 01:14:35 GMT
STOPSIGNAL SIGINT
# Wed, 16 Dec 2026 01:14:35 GMT
EXPOSE map[5432/tcp:{}]
# Wed, 16 Dec 2026 01:14:35 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:dbe4636f037e07987ed4c9269c75a4aa8678e0b031a1905bc2239bdd57cdf136`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 24.0 MB (23961330 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b72d0210ac1f1e6fee40b98cd8dac0d322923e8590852169f0f067a61a4f65c`  
		Last Modified: Wed, 16 Dec 2026 01:14:51 GMT  
		Size: 1.3 KB (1324 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:515e847ea0c0a184d01b20ede9f090e598af523f0e050f4a616a4155b6bc0977`  
		Last Modified: Wed, 16 Dec 2026 01:14:51 GMT  
		Size: 3.7 MB (3742477 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5da25af788119ae7fb32390b702dbf67d043312e979b7de6305dc47468eb76f6`  
		Last Modified: Wed, 16 Dec 2026 01:14:51 GMT  
		Size: 1.2 MB (1217395 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:40e51bc2dc9e3f5b7fd4fe5917369a798b1316587a454ff4e26c8810dd737cdc`  
		Last Modified: Wed, 16 Dec 2026 01:14:51 GMT  
		Size: 12.4 MB (12433168 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b0f877a60b59d274dc1bc7adce911606a61730342f38f087be99223ebcca81e6`  
		Last Modified: Wed, 16 Dec 2026 01:14:52 GMT  
		Size: 1.4 MB (1352381 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:edd6f88ddf66d732b014ddeefc6f841f6a43686119dc97af1209b3e1208b761a`  
		Last Modified: Wed, 16 Dec 2026 01:14:52 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:064e738e896e2b729a2ef66a0f76e6ed9f84b2a08f6ed4690c4b4395e3b2c6d2`  
		Last Modified: Wed, 16 Dec 2026 01:14:52 GMT  
		Size: 3.1 KB (3141 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:754231d4a58160e40f464ccf322e994931fcd7d17491a6dcfd54781c817115e1`  
		Last Modified: Wed, 16 Dec 2026 01:14:54 GMT  
		Size: 53.8 MB (53832525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c49cc2011b8d70dc726caf58b7afa831a9936d541dd7ae83c507bf13e247aee6`  
		Last Modified: Wed, 16 Dec 2026 01:14:53 GMT  
		Size: 19.3 KB (19323 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d407e91c65834e6a57baab609c83e01f3b0afb6aa99207c51f445115628df4fa`  
		Last Modified: Wed, 16 Dec 2026 01:14:54 GMT  
		Size: 6.2 KB (6173 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f35f1e1cdc904bfd234b981aa6caf3cee6078e7d880dea553b7bdeeacff627b8`  
		Last Modified: Wed, 16 Dec 2026 01:14:54 GMT  
		Size: 184.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:18-bookworm` - unknown; unknown

```console
$ docker pull postgres@sha256:8ea65d15bad6ad7967f0a7019c5ef6b14fa5cca2a4d947f930fd8bf7015bee57
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.8 MB (5838830 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cefba53caeceb69861d5e407ef97c1f27c1e135964ef905068c1709fd3deed10`

```dockerfile
```

-	Layers:
	-	`sha256:aea32c7275273a2327b2cad34afb7afab3de845fe293b47aed8e5c8ec9165dab`  
		Last Modified: Wed, 16 Dec 2026 01:14:51 GMT  
		Size: 5.8 MB (5788947 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ce68ab6e2c737784162129597b27a6ef9da9b8ded4e334c455c9fc2e5509baa7`  
		Last Modified: Wed, 16 Dec 2026 01:14:51 GMT  
		Size: 49.9 KB (49883 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:18-bookworm` - linux; arm64 variant v8

```console
$ docker pull postgres@sha256:3c5f224945ae6e14bc21b9f698b4c02fcda0adee05cf1090ce27755c79426d7e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **170.7 MB (170705288 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f65efc16d4ebcedf92b41951376d30ddbe42392c8f0484b10b9307f5aef45dc3`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Wed, 16 Dec 2026 00:54:52 GMT
RUN set -eux; 	groupadd -r postgres --gid=999; 	useradd -r -g postgres --uid=999 --home-dir=/var/lib/postgresql --shell=/bin/bash postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql; 		mkdir -p /usr/local/lib/tmpfiles.d; 	printf '%s\n' 		'd /var/lib/postgresql 1777 postgres postgres' 		'd /run/postgresql 3777 postgres postgres' 		> /usr/local/lib/tmpfiles.d/postgresql-common.conf # buildkit
# Wed, 16 Dec 2026 00:54:56 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		gnupg 		less 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 00:55:02 GMT
ENV GOSU_VERSION=1.20
# Wed, 16 Dec 2026 00:55:02 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates wget; 	rm -rf /var/lib/apt/lists/*; 	dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 16 Dec 2026 00:55:09 GMT
RUN set -eux; 	if [ -f /etc/dpkg/dpkg.cfg.d/docker ]; then 		grep -q '/usr/share/locale' /etc/dpkg/dpkg.cfg.d/docker; 		sed -ri '/\/usr\/share\/locale/d' /etc/dpkg/dpkg.cfg.d/docker; 		! grep -q '/usr/share/locale' /etc/dpkg/dpkg.cfg.d/docker; 	fi; 	apt-get update; apt-get install -y --no-install-recommends locales; rm -rf /var/lib/apt/lists/*; 	echo 'en_US.UTF-8 UTF-8' >> /etc/locale.gen; 	locale-gen; 	locale -a | grep 'en_US.utf8' # buildkit
# Wed, 16 Dec 2026 00:55:09 GMT
ENV LANG=en_US.utf8
# Wed, 16 Dec 2026 00:55:12 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libnss-wrapper 		xz-utils 		zstd 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 00:55:12 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 00:55:13 GMT
RUN set -ex; 	key='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'; 	export GNUPGHOME="$(mktemp -d)"; 	mkdir -p /usr/local/share/keyrings/; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /usr/local/share/keyrings/postgres.gpg.asc; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 16 Dec 2026 00:55:13 GMT
ENV PG_MAJOR=18
# Wed, 16 Dec 2026 00:55:13 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/lib/postgresql/18/bin
# Wed, 16 Dec 2026 00:55:13 GMT
ENV PG_VERSION=18.7-1.pgdg12+5
# Wed, 16 Dec 2026 00:55:32 GMT
RUN set -ex; 		export PYTHONDONTWRITEBYTECODE=1; 		dpkgArch="$(dpkg --print-architecture)"; 	aptRepo="[ signed-by=/usr/local/share/keyrings/postgres.gpg.asc ] http://apt.postgresql.org/pub/repos/apt bookworm-pgdg main $PG_MAJOR"; 	case "$dpkgArch" in 		amd64 | arm64 | ppc64el) 			echo "deb $aptRepo" > /etc/apt/sources.list.d/pgdg.list; 			apt-get update; 			;; 		*) 			echo "deb-src $aptRepo" > /etc/apt/sources.list.d/pgdg.list; 						savedAptMark="$(apt-mark showmanual)"; 						tempDir="$(mktemp -d)"; 			cd "$tempDir"; 						apt-get update; 			apt-get install -y --no-install-recommends dpkg-dev; 			echo "deb [ trusted=yes ] file://$tempDir ./" > /etc/apt/sources.list.d/temp.list; 			_update_repo() { 				dpkg-scanpackages . > Packages; 				apt-get -o Acquire::GzipIndexes=false update; 			}; 			_update_repo; 						nproc="$(nproc)"; 			export DEB_BUILD_OPTIONS="nocheck parallel=$nproc"; 			apt-get build-dep -y postgresql-common-dev; 			apt-get source --compile postgresql-common-dev; 			_update_repo; 			apt-get build-dep -y "postgresql-$PG_MAJOR=$PG_VERSION"; 			apt-get source --compile "postgresql-$PG_MAJOR=$PG_VERSION"; 									apt-mark showmanual | xargs apt-mark auto > /dev/null; 			apt-mark manual $savedAptMark; 						ls -lAFh; 			_update_repo; 			grep '^Package: ' Packages; 			cd /; 			;; 	esac; 		apt-get install -y --no-install-recommends postgresql-common; 	sed -ri 's/#(create_main_cluster) .*$/\1 = false/' /etc/postgresql-common/createcluster.conf; 	apt-get install -y --no-install-recommends 		"postgresql-$PG_MAJOR=$PG_VERSION" 	; 	if apt-get install -s "postgresql-$PG_MAJOR-jit" > /dev/null 2>&1; then 		apt-get install -y --no-install-recommends "postgresql-$PG_MAJOR-jit=$PG_VERSION"; 	fi; 		rm -rf /var/lib/apt/lists/*; 		if [ -n "$tempDir" ]; then 		apt-get purge -y --auto-remove; 		rm -rf "$tempDir" /etc/apt/sources.list.d/temp.list; 	fi; 		find /usr -name '*.pyc' -type f -exec bash -c 'for pyc; do dpkg -S "$pyc" &> /dev/null || rm -vf "$pyc"; done' -- '{}' +; 		postgres --version # buildkit
# Wed, 16 Dec 2026 00:55:32 GMT
RUN set -eux; 	dpkg-divert --add --rename --divert "/usr/share/postgresql/postgresql.conf.sample.dpkg" "/usr/share/postgresql/$PG_MAJOR/postgresql.conf.sample"; 	cp -v /usr/share/postgresql/postgresql.conf.sample.dpkg /usr/share/postgresql/postgresql.conf.sample; 	ln -sv ../postgresql.conf.sample "/usr/share/postgresql/$PG_MAJOR/"; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/share/postgresql/postgresql.conf.sample # buildkit
# Wed, 16 Dec 2026 00:55:32 GMT
ENV PGDATA=/var/lib/postgresql/18/docker
# Wed, 16 Dec 2026 00:55:32 GMT
VOLUME [/var/lib/postgresql]
# Wed, 16 Dec 2026 00:55:32 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 00:55:32 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Wed, 16 Dec 2026 00:55:32 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 00:55:32 GMT
STOPSIGNAL SIGINT
# Wed, 16 Dec 2026 00:55:32 GMT
EXPOSE map[5432/tcp:{}]
# Wed, 16 Dec 2026 00:55:32 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:7f1aa0b5c351d0542b2066749ed47608e5873bcdd1fd14f4df6f0a05cac02f8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:09 GMT  
		Size: 28.1 MB (28144305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:97af091f7bbfe4a70213add62eb866653360ef21a14a2ef139f9f69412165517`  
		Last Modified: Wed, 16 Dec 2026 00:55:55 GMT  
		Size: 1.3 KB (1323 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a02e378a97d5bb3797d6b720ebe67d4499c7e539e0ec4e17d15902b313886510`  
		Last Modified: Wed, 16 Dec 2026 00:55:55 GMT  
		Size: 4.5 MB (4519453 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1e4ae8c08fd42f2aa5dcbcb4b264bc633471b165001ac76478c706399fbc1dec`  
		Last Modified: Wed, 16 Dec 2026 00:55:55 GMT  
		Size: 1.2 MB (1204571 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4ff5bff892e6c2bab39fd2e48772025038a4ff47c57114c67256ee1e4aefdfb7`  
		Last Modified: Wed, 16 Dec 2026 00:55:55 GMT  
		Size: 13.9 MB (13850618 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:17d2ff4a955b910e8df77f759ffe5a53668d6fb2fb4276b017bca32dc9e5b015`  
		Last Modified: Wed, 16 Dec 2026 00:55:56 GMT  
		Size: 1.4 MB (1427101 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8eacb55bf4cd37d1f25aea0554393aba387474bb37be460ff256247b0c675c19`  
		Last Modified: Wed, 16 Dec 2026 00:55:56 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:abec3365dfa8443bc8f4689d8bbe4d14b279020bd9146557b8ff1027e9c29834`  
		Last Modified: Wed, 16 Dec 2026 00:55:56 GMT  
		Size: 3.1 KB (3143 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d4141730d6348b07ab93a349672b640ee6abefc7a308d566d9d7f2508904443b`  
		Last Modified: Wed, 16 Dec 2026 00:55:59 GMT  
		Size: 121.5 MB (121528977 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ec2321ac349a288e1ba2c844166b3bd3e73efc458e08c2be2e99715e484d45f`  
		Last Modified: Wed, 16 Dec 2026 00:55:57 GMT  
		Size: 19.3 KB (19326 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0657674eb80cd8d68e13c43f67336f4e726e6849291706c98ae76044519e4fcb`  
		Last Modified: Wed, 16 Dec 2026 00:55:57 GMT  
		Size: 6.2 KB (6171 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4ac73a52b757f69e3be1d4688ec82cbbd203ec9bafdcbc33e26682f6d47f087e`  
		Last Modified: Wed, 16 Dec 2026 00:55:57 GMT  
		Size: 184.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:18-bookworm` - unknown; unknown

```console
$ docker pull postgres@sha256:47df68572b54c3b057ae39b737d969d7419c8fde745d9ba59f509429c70fddae
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.6 MB (6621263 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e8f5e820e7725db8d05be6abb4ca5cb9d161e23a8f45e8d7005d7ee0e1512440`

```dockerfile
```

-	Layers:
	-	`sha256:866f36bafcddbfe57e3c50dc30324394e745278c473bab8b629a681cb18e004b`  
		Last Modified: Wed, 16 Dec 2026 00:55:55 GMT  
		Size: 6.6 MB (6571342 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9113c9208fadb631c8c952d2173f65380391e7c9bf49f3d0bfa0b460045dbfa3`  
		Last Modified: Wed, 16 Dec 2026 00:55:55 GMT  
		Size: 49.9 KB (49921 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:18-bookworm` - linux; 386

```console
$ docker pull postgres@sha256:933da6d411e1135d167e28f76153c56e191dd1b18697e1a7c79d5ad54514fdfe
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **109.7 MB (109725151 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:53d6088d4affce6b3e2a19a9fa23225b254d5e4525f92250fb281fc893fb349e`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1795392000'
# Wed, 16 Dec 2026 00:55:01 GMT
RUN set -eux; 	groupadd -r postgres --gid=999; 	useradd -r -g postgres --uid=999 --home-dir=/var/lib/postgresql --shell=/bin/bash postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql; 		mkdir -p /usr/local/lib/tmpfiles.d; 	printf '%s\n' 		'd /var/lib/postgresql 1777 postgres postgres' 		'd /run/postgresql 3777 postgres postgres' 		> /usr/local/lib/tmpfiles.d/postgresql-common.conf # buildkit
# Wed, 16 Dec 2026 00:55:06 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		gnupg 		less 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 00:55:13 GMT
ENV GOSU_VERSION=1.20
# Wed, 16 Dec 2026 00:55:13 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates wget; 	rm -rf /var/lib/apt/lists/*; 	dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 16 Dec 2026 00:55:20 GMT
RUN set -eux; 	if [ -f /etc/dpkg/dpkg.cfg.d/docker ]; then 		grep -q '/usr/share/locale' /etc/dpkg/dpkg.cfg.d/docker; 		sed -ri '/\/usr\/share\/locale/d' /etc/dpkg/dpkg.cfg.d/docker; 		! grep -q '/usr/share/locale' /etc/dpkg/dpkg.cfg.d/docker; 	fi; 	apt-get update; apt-get install -y --no-install-recommends locales; rm -rf /var/lib/apt/lists/*; 	echo 'en_US.UTF-8 UTF-8' >> /etc/locale.gen; 	locale-gen; 	locale -a | grep 'en_US.utf8' # buildkit
# Wed, 16 Dec 2026 00:55:20 GMT
ENV LANG=en_US.utf8
# Wed, 16 Dec 2026 00:55:23 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libnss-wrapper 		xz-utils 		zstd 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 00:55:23 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 00:55:24 GMT
RUN set -ex; 	key='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'; 	export GNUPGHOME="$(mktemp -d)"; 	mkdir -p /usr/local/share/keyrings/; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /usr/local/share/keyrings/postgres.gpg.asc; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 16 Dec 2026 00:55:24 GMT
ENV PG_MAJOR=18
# Wed, 16 Dec 2026 00:55:24 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/lib/postgresql/18/bin
# Wed, 16 Dec 2026 00:55:24 GMT
ENV PG_VERSION=18.7-1.pgdg12+5
# Wed, 16 Dec 2026 01:04:37 GMT
RUN set -ex; 		export PYTHONDONTWRITEBYTECODE=1; 		dpkgArch="$(dpkg --print-architecture)"; 	aptRepo="[ signed-by=/usr/local/share/keyrings/postgres.gpg.asc ] http://apt.postgresql.org/pub/repos/apt bookworm-pgdg main $PG_MAJOR"; 	case "$dpkgArch" in 		amd64 | arm64 | ppc64el) 			echo "deb $aptRepo" > /etc/apt/sources.list.d/pgdg.list; 			apt-get update; 			;; 		*) 			echo "deb-src $aptRepo" > /etc/apt/sources.list.d/pgdg.list; 						savedAptMark="$(apt-mark showmanual)"; 						tempDir="$(mktemp -d)"; 			cd "$tempDir"; 						apt-get update; 			apt-get install -y --no-install-recommends dpkg-dev; 			echo "deb [ trusted=yes ] file://$tempDir ./" > /etc/apt/sources.list.d/temp.list; 			_update_repo() { 				dpkg-scanpackages . > Packages; 				apt-get -o Acquire::GzipIndexes=false update; 			}; 			_update_repo; 						nproc="$(nproc)"; 			export DEB_BUILD_OPTIONS="nocheck parallel=$nproc"; 			apt-get build-dep -y postgresql-common-dev; 			apt-get source --compile postgresql-common-dev; 			_update_repo; 			apt-get build-dep -y "postgresql-$PG_MAJOR=$PG_VERSION"; 			apt-get source --compile "postgresql-$PG_MAJOR=$PG_VERSION"; 									apt-mark showmanual | xargs apt-mark auto > /dev/null; 			apt-mark manual $savedAptMark; 						ls -lAFh; 			_update_repo; 			grep '^Package: ' Packages; 			cd /; 			;; 	esac; 		apt-get install -y --no-install-recommends postgresql-common; 	sed -ri 's/#(create_main_cluster) .*$/\1 = false/' /etc/postgresql-common/createcluster.conf; 	apt-get install -y --no-install-recommends 		"postgresql-$PG_MAJOR=$PG_VERSION" 	; 	if apt-get install -s "postgresql-$PG_MAJOR-jit" > /dev/null 2>&1; then 		apt-get install -y --no-install-recommends "postgresql-$PG_MAJOR-jit=$PG_VERSION"; 	fi; 		rm -rf /var/lib/apt/lists/*; 		if [ -n "$tempDir" ]; then 		apt-get purge -y --auto-remove; 		rm -rf "$tempDir" /etc/apt/sources.list.d/temp.list; 	fi; 		find /usr -name '*.pyc' -type f -exec bash -c 'for pyc; do dpkg -S "$pyc" &> /dev/null || rm -vf "$pyc"; done' -- '{}' +; 		postgres --version # buildkit
# Wed, 16 Dec 2026 01:04:37 GMT
RUN set -eux; 	dpkg-divert --add --rename --divert "/usr/share/postgresql/postgresql.conf.sample.dpkg" "/usr/share/postgresql/$PG_MAJOR/postgresql.conf.sample"; 	cp -v /usr/share/postgresql/postgresql.conf.sample.dpkg /usr/share/postgresql/postgresql.conf.sample; 	ln -sv ../postgresql.conf.sample "/usr/share/postgresql/$PG_MAJOR/"; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/share/postgresql/postgresql.conf.sample # buildkit
# Wed, 16 Dec 2026 01:04:37 GMT
ENV PGDATA=/var/lib/postgresql/18/docker
# Wed, 16 Dec 2026 01:04:37 GMT
VOLUME [/var/lib/postgresql]
# Wed, 16 Dec 2026 01:04:37 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 01:04:37 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Wed, 16 Dec 2026 01:04:37 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 01:04:37 GMT
STOPSIGNAL SIGINT
# Wed, 16 Dec 2026 01:04:37 GMT
EXPOSE map[5432/tcp:{}]
# Wed, 16 Dec 2026 01:04:37 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:1cde02d171534450b668912ef8ef66ab259bfca33204cf933a2860bfd06fe63b`  
		Last Modified: Tue, 24 Nov 2026 03:40:03 GMT  
		Size: 29.2 MB (29239212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:675277a6685426b38951253da482f6857b80f57fb202be2b05291c2b0a875632`  
		Last Modified: Wed, 16 Dec 2026 00:56:04 GMT  
		Size: 1.3 KB (1326 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:be7612ec4b9460a185a7a9cd1c5b55387839ad6bd3d59de3c74f658ab9917f46`  
		Last Modified: Wed, 16 Dec 2026 01:04:54 GMT  
		Size: 5.0 MB (4966134 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de21575c38ad8bd7058619f7decca3030e54c2f89991b1ac1d13232371d14fff`  
		Last Modified: Wed, 16 Dec 2026 01:04:54 GMT  
		Size: 1.2 MB (1219609 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4825d7f2ce5664f54d1f3d1ee4562bfccfa274451d53e400721ac30f29292e5b`  
		Last Modified: Wed, 16 Dec 2026 01:04:55 GMT  
		Size: 13.5 MB (13454937 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:53e45a83b9af08b4410a281b30c748ebc3376cc3e2a22d43b4318ebe610b1221`  
		Last Modified: Wed, 16 Dec 2026 01:04:55 GMT  
		Size: 1.5 MB (1457323 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e89734614b1ba7a63bcd31401488adc16144effadf0b9cbd7a073d2ce36878d`  
		Last Modified: Wed, 16 Dec 2026 01:04:55 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a9af3d124a48dd86766b0523b85094c94ecd633abf13820d7544a6e81d6ff8d3`  
		Last Modified: Wed, 16 Dec 2026 01:04:55 GMT  
		Size: 3.1 KB (3144 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:26712164e98fd84c927d1328964a9a09fb4ab32b2fc217a14bbea1be7641800f`  
		Last Modified: Wed, 16 Dec 2026 01:04:58 GMT  
		Size: 59.4 MB (59357669 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c7612f0d5f11063682612262e97e23e514dfb865739ec220bc965d3b8251edd7`  
		Last Modified: Wed, 16 Dec 2026 01:04:56 GMT  
		Size: 19.3 KB (19322 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d32aa1ab0fabd2e56862f5f1cacd5d4b789eac2874ae62064344c14149416928`  
		Last Modified: Wed, 16 Dec 2026 01:04:57 GMT  
		Size: 6.2 KB (6174 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7aaede3749fe66aedf6093be02ac69d160202a05d9cdb27e76c6f05cc06de727`  
		Last Modified: Wed, 16 Dec 2026 01:04:57 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:18-bookworm` - unknown; unknown

```console
$ docker pull postgres@sha256:2cfdcfa3998d49743a839b49213e91c31bb42d1b6dce1b8fd532c8eb3290a9a9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.8 MB (5833721 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a240c6c3a406cbb3f8c28f87d9ada0ddaca977f95de152861ef9bab71512225b`

```dockerfile
```

-	Layers:
	-	`sha256:5389d03d5c7fd118f9ae986573f2b020de8d7dd89c86698ff2ceec37cd49b224`  
		Last Modified: Wed, 16 Dec 2026 01:04:54 GMT  
		Size: 5.8 MB (5784059 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1389f25370deb415d689c3755e0644159938166a9aaf18558645093d203fb43f`  
		Last Modified: Wed, 16 Dec 2026 01:04:54 GMT  
		Size: 49.7 KB (49662 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:18-bookworm` - linux; ppc64le

```console
$ docker pull postgres@sha256:f9a5f08be3322142fdb6e35e1ae7f3332895adfadaf7bc1b302716ade3fc69c6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **187.6 MB (187579325 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a261eb3e410e20cd8b392d2e92e9b0a696268dc9938bce94c902bed0778f8442`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1795392000'
# Wed, 16 Dec 2026 00:53:15 GMT
RUN set -eux; 	groupadd -r postgres --gid=999; 	useradd -r -g postgres --uid=999 --home-dir=/var/lib/postgresql --shell=/bin/bash postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql; 		mkdir -p /usr/local/lib/tmpfiles.d; 	printf '%s\n' 		'd /var/lib/postgresql 1777 postgres postgres' 		'd /run/postgresql 3777 postgres postgres' 		> /usr/local/lib/tmpfiles.d/postgresql-common.conf # buildkit
# Wed, 16 Dec 2026 00:53:31 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		gnupg 		less 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 00:53:46 GMT
ENV GOSU_VERSION=1.20
# Wed, 16 Dec 2026 00:53:46 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates wget; 	rm -rf /var/lib/apt/lists/*; 	dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 16 Dec 2026 00:54:03 GMT
RUN set -eux; 	if [ -f /etc/dpkg/dpkg.cfg.d/docker ]; then 		grep -q '/usr/share/locale' /etc/dpkg/dpkg.cfg.d/docker; 		sed -ri '/\/usr\/share\/locale/d' /etc/dpkg/dpkg.cfg.d/docker; 		! grep -q '/usr/share/locale' /etc/dpkg/dpkg.cfg.d/docker; 	fi; 	apt-get update; apt-get install -y --no-install-recommends locales; rm -rf /var/lib/apt/lists/*; 	echo 'en_US.UTF-8 UTF-8' >> /etc/locale.gen; 	locale-gen; 	locale -a | grep 'en_US.utf8' # buildkit
# Wed, 16 Dec 2026 00:54:03 GMT
ENV LANG=en_US.utf8
# Wed, 16 Dec 2026 00:54:12 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libnss-wrapper 		xz-utils 		zstd 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 00:54:12 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 00:54:14 GMT
RUN set -ex; 	key='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'; 	export GNUPGHOME="$(mktemp -d)"; 	mkdir -p /usr/local/share/keyrings/; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /usr/local/share/keyrings/postgres.gpg.asc; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 16 Dec 2026 00:54:14 GMT
ENV PG_MAJOR=18
# Wed, 16 Dec 2026 00:54:14 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/lib/postgresql/18/bin
# Wed, 16 Dec 2026 00:54:14 GMT
ENV PG_VERSION=18.7-1.pgdg12+5
# Wed, 16 Dec 2026 01:03:03 GMT
RUN set -ex; 		export PYTHONDONTWRITEBYTECODE=1; 		dpkgArch="$(dpkg --print-architecture)"; 	aptRepo="[ signed-by=/usr/local/share/keyrings/postgres.gpg.asc ] http://apt.postgresql.org/pub/repos/apt bookworm-pgdg main $PG_MAJOR"; 	case "$dpkgArch" in 		amd64 | arm64 | ppc64el) 			echo "deb $aptRepo" > /etc/apt/sources.list.d/pgdg.list; 			apt-get update; 			;; 		*) 			echo "deb-src $aptRepo" > /etc/apt/sources.list.d/pgdg.list; 						savedAptMark="$(apt-mark showmanual)"; 						tempDir="$(mktemp -d)"; 			cd "$tempDir"; 						apt-get update; 			apt-get install -y --no-install-recommends dpkg-dev; 			echo "deb [ trusted=yes ] file://$tempDir ./" > /etc/apt/sources.list.d/temp.list; 			_update_repo() { 				dpkg-scanpackages . > Packages; 				apt-get -o Acquire::GzipIndexes=false update; 			}; 			_update_repo; 						nproc="$(nproc)"; 			export DEB_BUILD_OPTIONS="nocheck parallel=$nproc"; 			apt-get build-dep -y postgresql-common-dev; 			apt-get source --compile postgresql-common-dev; 			_update_repo; 			apt-get build-dep -y "postgresql-$PG_MAJOR=$PG_VERSION"; 			apt-get source --compile "postgresql-$PG_MAJOR=$PG_VERSION"; 									apt-mark showmanual | xargs apt-mark auto > /dev/null; 			apt-mark manual $savedAptMark; 						ls -lAFh; 			_update_repo; 			grep '^Package: ' Packages; 			cd /; 			;; 	esac; 		apt-get install -y --no-install-recommends postgresql-common; 	sed -ri 's/#(create_main_cluster) .*$/\1 = false/' /etc/postgresql-common/createcluster.conf; 	apt-get install -y --no-install-recommends 		"postgresql-$PG_MAJOR=$PG_VERSION" 	; 	if apt-get install -s "postgresql-$PG_MAJOR-jit" > /dev/null 2>&1; then 		apt-get install -y --no-install-recommends "postgresql-$PG_MAJOR-jit=$PG_VERSION"; 	fi; 		rm -rf /var/lib/apt/lists/*; 		if [ -n "$tempDir" ]; then 		apt-get purge -y --auto-remove; 		rm -rf "$tempDir" /etc/apt/sources.list.d/temp.list; 	fi; 		find /usr -name '*.pyc' -type f -exec bash -c 'for pyc; do dpkg -S "$pyc" &> /dev/null || rm -vf "$pyc"; done' -- '{}' +; 		postgres --version # buildkit
# Wed, 16 Dec 2026 01:03:04 GMT
RUN set -eux; 	dpkg-divert --add --rename --divert "/usr/share/postgresql/postgresql.conf.sample.dpkg" "/usr/share/postgresql/$PG_MAJOR/postgresql.conf.sample"; 	cp -v /usr/share/postgresql/postgresql.conf.sample.dpkg /usr/share/postgresql/postgresql.conf.sample; 	ln -sv ../postgresql.conf.sample "/usr/share/postgresql/$PG_MAJOR/"; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/share/postgresql/postgresql.conf.sample # buildkit
# Wed, 16 Dec 2026 01:03:04 GMT
ENV PGDATA=/var/lib/postgresql/18/docker
# Wed, 16 Dec 2026 01:03:04 GMT
VOLUME [/var/lib/postgresql]
# Wed, 16 Dec 2026 01:03:05 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 01:03:05 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Wed, 16 Dec 2026 01:03:05 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 01:03:05 GMT
STOPSIGNAL SIGINT
# Wed, 16 Dec 2026 01:03:05 GMT
EXPOSE map[5432/tcp:{}]
# Wed, 16 Dec 2026 01:03:05 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:a6a60ee161e1a240cbcc7442cf284ad6d493b1dd2b14668095ddc44fbce029cc`  
		Last Modified: Tue, 24 Nov 2026 03:39:18 GMT  
		Size: 32.1 MB (32093504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b7f7a945d71c1b9456fb273c4f62e39efbbe42656c305d5007a102982462068`  
		Last Modified: Wed, 16 Dec 2026 00:56:03 GMT  
		Size: 1.3 KB (1329 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:04d2ce87406f76a75511a100ee554f08b3b8cfee4146b705d180637ac0a079e1`  
		Last Modified: Wed, 16 Dec 2026 00:56:03 GMT  
		Size: 5.4 MB (5368657 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:57f9e178cfb7180406bb245604f983d0ed6de6713a0cf8a21355c9b627d17fb4`  
		Last Modified: Wed, 16 Dec 2026 00:56:03 GMT  
		Size: 1.2 MB (1209849 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba1cf1442508b3e3244159144882519cbf307b438fd316766c84c473b7ddc663`  
		Last Modified: Wed, 16 Dec 2026 00:56:04 GMT  
		Size: 14.7 MB (14711511 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bfb489959fd531fdf60edb168a5377542687191697eb73f9455265686bf81e3b`  
		Last Modified: Wed, 16 Dec 2026 00:56:04 GMT  
		Size: 1.7 MB (1678748 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:075359aa44b06cdd9e87f0f380b4340956e27209d9241dea12006c0200da66f2`  
		Last Modified: Wed, 16 Dec 2026 00:56:04 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:73d1294136c86050fab0cac6c5c656f7b0539c7b143f28b9383a4cc8398e2076`  
		Last Modified: Wed, 16 Dec 2026 00:56:05 GMT  
		Size: 3.1 KB (3144 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dfa6641f5cabb234e62e9f3ad2ddc8780d7f50695f7b6f661ac35ffc63d0ce9f`  
		Last Modified: Wed, 16 Dec 2026 01:04:02 GMT  
		Size: 132.5 MB (132486791 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99f24277309d8146201e5a47c7f31740eb8ece8f73bd300c4a857ac56f2462cc`  
		Last Modified: Wed, 16 Dec 2026 01:03:59 GMT  
		Size: 19.3 KB (19319 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f90108bea6e399d95c6e9507929eb08345eb3daf220c5db97bd0f854cd187f82`  
		Last Modified: Wed, 16 Dec 2026 01:03:59 GMT  
		Size: 6.2 KB (6172 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55983e0b7d9ea6a08bb1c8b42586fb830650e627fe78e1b896b42b5685a0ce74`  
		Last Modified: Wed, 16 Dec 2026 01:03:59 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:18-bookworm` - unknown; unknown

```console
$ docker pull postgres@sha256:74f3b67cb3ef279762d2d308cc3ac6af90e17e76563b9b2a53b1de9db00aeea9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.6 MB (6618784 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:235c2565f20f2830edecd3fdb68a124019b76dd8041e339bc44a0aabb1172fc7`

```dockerfile
```

-	Layers:
	-	`sha256:533c3de8569116c69bea455d5901b3481ccd80e2f94ceee099305d983abd5d2f`  
		Last Modified: Wed, 16 Dec 2026 01:03:59 GMT  
		Size: 6.6 MB (6569028 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6351e0d7d2e64bfd2619d571c179621bb47efc5eaa6b5a31e206c359f9c01cb4`  
		Last Modified: Wed, 16 Dec 2026 01:03:59 GMT  
		Size: 49.8 KB (49756 bytes)  
		MIME: application/vnd.in-toto+json
