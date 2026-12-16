## `postgres:17-bookworm`

```console
$ docker pull postgres@sha256:d37cf83f425854e3332fe14def56d7f1562ee512fe7b7888b9754e3b62d32a85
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
$ docker pull postgres@sha256:d77b12f0cf2948cd22e3399a965e2fc73d59e6b2b34c4e103738999a5464393c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **171.3 MB (171279723 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e6553d0c058e08730eefcf8a8e9bddf6301c4837bf2e0912ff6fc71f0dbb6c69`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Wed, 16 Dec 2026 00:55:34 GMT
RUN set -eux; 	groupadd -r postgres --gid=999; 	useradd -r -g postgres --uid=999 --home-dir=/var/lib/postgresql --shell=/bin/bash postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql; 		mkdir -p /usr/local/lib/tmpfiles.d; 	printf '%s\n' 		'd /var/lib/postgresql 1777 postgres postgres' 		'd /run/postgresql 3777 postgres postgres' 		> /usr/local/lib/tmpfiles.d/postgresql-common.conf # buildkit
# Wed, 16 Dec 2026 00:55:38 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		gnupg 		less 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 00:55:44 GMT
ENV GOSU_VERSION=1.20
# Wed, 16 Dec 2026 00:55:44 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates wget; 	rm -rf /var/lib/apt/lists/*; 	dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 16 Dec 2026 00:55:51 GMT
RUN set -eux; 	if [ -f /etc/dpkg/dpkg.cfg.d/docker ]; then 		grep -q '/usr/share/locale' /etc/dpkg/dpkg.cfg.d/docker; 		sed -ri '/\/usr\/share\/locale/d' /etc/dpkg/dpkg.cfg.d/docker; 		! grep -q '/usr/share/locale' /etc/dpkg/dpkg.cfg.d/docker; 	fi; 	apt-get update; apt-get install -y --no-install-recommends locales; rm -rf /var/lib/apt/lists/*; 	echo 'en_US.UTF-8 UTF-8' >> /etc/locale.gen; 	locale-gen; 	locale -a | grep 'en_US.utf8' # buildkit
# Wed, 16 Dec 2026 00:55:51 GMT
ENV LANG=en_US.utf8
# Wed, 16 Dec 2026 00:55:53 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libnss-wrapper 		xz-utils 		zstd 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 00:55:53 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 00:55:54 GMT
RUN set -ex; 	key='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'; 	export GNUPGHOME="$(mktemp -d)"; 	mkdir -p /usr/local/share/keyrings/; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /usr/local/share/keyrings/postgres.gpg.asc; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 16 Dec 2026 00:55:54 GMT
ENV PG_MAJOR=17
# Wed, 16 Dec 2026 00:55:54 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/lib/postgresql/17/bin
# Wed, 16 Dec 2026 00:55:54 GMT
ENV PG_VERSION=17.12-1.pgdg12+1
# Wed, 16 Dec 2026 00:56:09 GMT
RUN set -ex; 		export PYTHONDONTWRITEBYTECODE=1; 		dpkgArch="$(dpkg --print-architecture)"; 	aptRepo="[ signed-by=/usr/local/share/keyrings/postgres.gpg.asc ] http://apt.postgresql.org/pub/repos/apt bookworm-pgdg main $PG_MAJOR"; 	case "$dpkgArch" in 		amd64 | arm64 | ppc64el) 			echo "deb $aptRepo" > /etc/apt/sources.list.d/pgdg.list; 			apt-get update; 			;; 		*) 			echo "deb-src $aptRepo" > /etc/apt/sources.list.d/pgdg.list; 						savedAptMark="$(apt-mark showmanual)"; 						tempDir="$(mktemp -d)"; 			cd "$tempDir"; 						apt-get update; 			apt-get install -y --no-install-recommends dpkg-dev; 			echo "deb [ trusted=yes ] file://$tempDir ./" > /etc/apt/sources.list.d/temp.list; 			_update_repo() { 				dpkg-scanpackages . > Packages; 				apt-get -o Acquire::GzipIndexes=false update; 			}; 			_update_repo; 						nproc="$(nproc)"; 			export DEB_BUILD_OPTIONS="nocheck parallel=$nproc"; 			apt-get build-dep -y postgresql-common-dev; 			apt-get source --compile postgresql-common-dev; 			_update_repo; 			apt-get build-dep -y "postgresql-$PG_MAJOR=$PG_VERSION"; 			apt-get source --compile "postgresql-$PG_MAJOR=$PG_VERSION"; 									apt-mark showmanual | xargs apt-mark auto > /dev/null; 			apt-mark manual $savedAptMark; 						ls -lAFh; 			_update_repo; 			grep '^Package: ' Packages; 			cd /; 			;; 	esac; 		apt-get install -y --no-install-recommends postgresql-common; 	sed -ri 's/#(create_main_cluster) .*$/\1 = false/' /etc/postgresql-common/createcluster.conf; 	apt-get install -y --no-install-recommends 		"postgresql-$PG_MAJOR=$PG_VERSION" 	; 		rm -rf /var/lib/apt/lists/*; 		if [ -n "$tempDir" ]; then 		apt-get purge -y --auto-remove; 		rm -rf "$tempDir" /etc/apt/sources.list.d/temp.list; 	fi; 		find /usr -name '*.pyc' -type f -exec bash -c 'for pyc; do dpkg -S "$pyc" &> /dev/null || rm -vf "$pyc"; done' -- '{}' +; 		postgres --version # buildkit
# Wed, 16 Dec 2026 00:56:09 GMT
RUN set -eux; 	dpkg-divert --add --rename --divert "/usr/share/postgresql/postgresql.conf.sample.dpkg" "/usr/share/postgresql/$PG_MAJOR/postgresql.conf.sample"; 	cp -v /usr/share/postgresql/postgresql.conf.sample.dpkg /usr/share/postgresql/postgresql.conf.sample; 	ln -sv ../postgresql.conf.sample "/usr/share/postgresql/$PG_MAJOR/"; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/share/postgresql/postgresql.conf.sample # buildkit
# Wed, 16 Dec 2026 00:56:09 GMT
ENV PGDATA=/var/lib/postgresql/data
# Wed, 16 Dec 2026 00:56:09 GMT
RUN install --verbose --directory --owner postgres --group postgres --mode 1777 "$PGDATA" # buildkit
# Wed, 16 Dec 2026 00:56:09 GMT
VOLUME [/var/lib/postgresql/data]
# Wed, 16 Dec 2026 00:56:09 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 00:56:09 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Wed, 16 Dec 2026 00:56:09 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 00:56:09 GMT
STOPSIGNAL SIGINT
# Wed, 16 Dec 2026 00:56:09 GMT
EXPOSE map[5432/tcp:{}]
# Wed, 16 Dec 2026 00:56:09 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8bea284e8a5eebf0b9423cdb44961ac6dc5cc9399e559dbe4570b1ab45e924c8`  
		Last Modified: Wed, 16 Dec 2026 00:56:30 GMT  
		Size: 1.3 KB (1323 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:77c89bb8d0bd6649216983491d79f0571ff594811816bd7ac92f33e958aebe08`  
		Last Modified: Wed, 16 Dec 2026 00:56:31 GMT  
		Size: 4.5 MB (4534245 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:156f7076be9a1d7f0cf1ddd512bc2853e17b8f5db4d3b31706a0f09bf9e36f0b`  
		Last Modified: Wed, 16 Dec 2026 00:56:31 GMT  
		Size: 1.3 MB (1251402 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:397102f9b42117849f4ab8991481fa4daa544ae941b93cb2e2a5a19a9da0a703`  
		Last Modified: Wed, 16 Dec 2026 00:56:31 GMT  
		Size: 13.9 MB (13853790 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa04d3bd83112a3943e98bbd7a1502157f675d3aafdc6bb92d6defd708a795c4`  
		Last Modified: Wed, 16 Dec 2026 00:56:32 GMT  
		Size: 1.5 MB (1536278 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4bccea5bb22cf1f815741cae23694fa3a9238b69a526dc1ec7c99c2cc960a122`  
		Last Modified: Wed, 16 Dec 2026 00:56:32 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1e00dfaabfeee5a74bd55ba9d53eca7a5e00c810593d63000155b3e85becc021`  
		Last Modified: Wed, 16 Dec 2026 00:56:32 GMT  
		Size: 3.1 KB (3144 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5171c348f85bc228609621a6ed2e0c2b6f271ed6ba10823136da6ea04bf34091`  
		Last Modified: Wed, 16 Dec 2026 00:56:35 GMT  
		Size: 121.8 MB (121834588 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f0f4a917e1cc1acaba650d1f74eb38ae020294d90ddef3b64120ffdabaa1999f`  
		Last Modified: Wed, 16 Dec 2026 00:56:33 GMT  
		Size: 10.4 KB (10354 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1848df8edc0a9c9c308ba73bc4b1bfe6f7e9de5b26d84718dca69c3925b432cd`  
		Last Modified: Wed, 16 Dec 2026 00:56:33 GMT  
		Size: 166.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2eb714f935bef6e837572316ce6311e633c4e8f035ee995ecb83d56a030acd48`  
		Last Modified: Wed, 16 Dec 2026 00:56:33 GMT  
		Size: 6.2 KB (6173 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e0a53ddd3509d27c61a9bdd558b663c19a414808c2f890eba947b17c3e60442`  
		Last Modified: Wed, 16 Dec 2026 00:56:34 GMT  
		Size: 184.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:17-bookworm` - unknown; unknown

```console
$ docker pull postgres@sha256:c4202b9203769280be3e91ae72ed28fa87325936ac44f094394a61bfe4089117
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.4 MB (6385124 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:55271923a3e81346600fd988efa6e74e83e6d56daedd9c0af9b873cab1c43aa8`

```dockerfile
```

-	Layers:
	-	`sha256:c08872c6547043c5176bd8d021a7d67711396af22792af3784a067a7165ebfbe`  
		Last Modified: Wed, 16 Dec 2026 00:56:31 GMT  
		Size: 6.3 MB (6333555 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:16954c659411e5276d85965fb89d7d5816cdba4e558c01ed81c00d1a05497209`  
		Last Modified: Wed, 16 Dec 2026 00:56:30 GMT  
		Size: 51.6 KB (51569 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:17-bookworm` - linux; arm variant v7

```console
$ docker pull postgres@sha256:5bce3ff14b3a9c3cbe89835b2574f30b68ae805259ed84c707e3f34b4864b427
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **96.0 MB (95987313 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:abf0e8954adced40dc365d0acbb7468b8d14a8bdc4301c66b28025ec54f9b3a1`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1795392000'
# Wed, 16 Dec 2026 01:09:38 GMT
RUN set -eux; 	groupadd -r postgres --gid=999; 	useradd -r -g postgres --uid=999 --home-dir=/var/lib/postgresql --shell=/bin/bash postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql; 		mkdir -p /usr/local/lib/tmpfiles.d; 	printf '%s\n' 		'd /var/lib/postgresql 1777 postgres postgres' 		'd /run/postgresql 3777 postgres postgres' 		> /usr/local/lib/tmpfiles.d/postgresql-common.conf # buildkit
# Wed, 16 Dec 2026 01:09:43 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		gnupg 		less 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 01:09:50 GMT
ENV GOSU_VERSION=1.20
# Wed, 16 Dec 2026 01:09:50 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates wget; 	rm -rf /var/lib/apt/lists/*; 	dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 16 Dec 2026 01:09:59 GMT
RUN set -eux; 	if [ -f /etc/dpkg/dpkg.cfg.d/docker ]; then 		grep -q '/usr/share/locale' /etc/dpkg/dpkg.cfg.d/docker; 		sed -ri '/\/usr\/share\/locale/d' /etc/dpkg/dpkg.cfg.d/docker; 		! grep -q '/usr/share/locale' /etc/dpkg/dpkg.cfg.d/docker; 	fi; 	apt-get update; apt-get install -y --no-install-recommends locales; rm -rf /var/lib/apt/lists/*; 	echo 'en_US.UTF-8 UTF-8' >> /etc/locale.gen; 	locale-gen; 	locale -a | grep 'en_US.utf8' # buildkit
# Wed, 16 Dec 2026 01:09:59 GMT
ENV LANG=en_US.utf8
# Wed, 16 Dec 2026 01:10:03 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libnss-wrapper 		xz-utils 		zstd 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 01:10:03 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 01:10:04 GMT
RUN set -ex; 	key='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'; 	export GNUPGHOME="$(mktemp -d)"; 	mkdir -p /usr/local/share/keyrings/; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /usr/local/share/keyrings/postgres.gpg.asc; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 16 Dec 2026 01:10:04 GMT
ENV PG_MAJOR=17
# Wed, 16 Dec 2026 01:10:04 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/lib/postgresql/17/bin
# Wed, 16 Dec 2026 01:10:04 GMT
ENV PG_VERSION=17.12-1.pgdg12+1
# Wed, 16 Dec 2026 01:21:47 GMT
RUN set -ex; 		export PYTHONDONTWRITEBYTECODE=1; 		dpkgArch="$(dpkg --print-architecture)"; 	aptRepo="[ signed-by=/usr/local/share/keyrings/postgres.gpg.asc ] http://apt.postgresql.org/pub/repos/apt bookworm-pgdg main $PG_MAJOR"; 	case "$dpkgArch" in 		amd64 | arm64 | ppc64el) 			echo "deb $aptRepo" > /etc/apt/sources.list.d/pgdg.list; 			apt-get update; 			;; 		*) 			echo "deb-src $aptRepo" > /etc/apt/sources.list.d/pgdg.list; 						savedAptMark="$(apt-mark showmanual)"; 						tempDir="$(mktemp -d)"; 			cd "$tempDir"; 						apt-get update; 			apt-get install -y --no-install-recommends dpkg-dev; 			echo "deb [ trusted=yes ] file://$tempDir ./" > /etc/apt/sources.list.d/temp.list; 			_update_repo() { 				dpkg-scanpackages . > Packages; 				apt-get -o Acquire::GzipIndexes=false update; 			}; 			_update_repo; 						nproc="$(nproc)"; 			export DEB_BUILD_OPTIONS="nocheck parallel=$nproc"; 			apt-get build-dep -y postgresql-common-dev; 			apt-get source --compile postgresql-common-dev; 			_update_repo; 			apt-get build-dep -y "postgresql-$PG_MAJOR=$PG_VERSION"; 			apt-get source --compile "postgresql-$PG_MAJOR=$PG_VERSION"; 									apt-mark showmanual | xargs apt-mark auto > /dev/null; 			apt-mark manual $savedAptMark; 						ls -lAFh; 			_update_repo; 			grep '^Package: ' Packages; 			cd /; 			;; 	esac; 		apt-get install -y --no-install-recommends postgresql-common; 	sed -ri 's/#(create_main_cluster) .*$/\1 = false/' /etc/postgresql-common/createcluster.conf; 	apt-get install -y --no-install-recommends 		"postgresql-$PG_MAJOR=$PG_VERSION" 	; 		rm -rf /var/lib/apt/lists/*; 		if [ -n "$tempDir" ]; then 		apt-get purge -y --auto-remove; 		rm -rf "$tempDir" /etc/apt/sources.list.d/temp.list; 	fi; 		find /usr -name '*.pyc' -type f -exec bash -c 'for pyc; do dpkg -S "$pyc" &> /dev/null || rm -vf "$pyc"; done' -- '{}' +; 		postgres --version # buildkit
# Wed, 16 Dec 2026 01:21:47 GMT
RUN set -eux; 	dpkg-divert --add --rename --divert "/usr/share/postgresql/postgresql.conf.sample.dpkg" "/usr/share/postgresql/$PG_MAJOR/postgresql.conf.sample"; 	cp -v /usr/share/postgresql/postgresql.conf.sample.dpkg /usr/share/postgresql/postgresql.conf.sample; 	ln -sv ../postgresql.conf.sample "/usr/share/postgresql/$PG_MAJOR/"; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/share/postgresql/postgresql.conf.sample # buildkit
# Wed, 16 Dec 2026 01:21:47 GMT
ENV PGDATA=/var/lib/postgresql/data
# Wed, 16 Dec 2026 01:21:47 GMT
RUN install --verbose --directory --owner postgres --group postgres --mode 1777 "$PGDATA" # buildkit
# Wed, 16 Dec 2026 01:21:47 GMT
VOLUME [/var/lib/postgresql/data]
# Wed, 16 Dec 2026 01:21:47 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 01:21:47 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Wed, 16 Dec 2026 01:21:47 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 01:21:47 GMT
STOPSIGNAL SIGINT
# Wed, 16 Dec 2026 01:21:47 GMT
EXPOSE map[5432/tcp:{}]
# Wed, 16 Dec 2026 01:21:47 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:dbe4636f037e07987ed4c9269c75a4aa8678e0b031a1905bc2239bdd57cdf136`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 24.0 MB (23961330 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bec1732a463be1537e929a5b053362c8979d3e96a2afc1cf4cc729e44cde6685`  
		Last Modified: Wed, 16 Dec 2026 01:22:03 GMT  
		Size: 1.3 KB (1327 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:56b2c085acb17a019a8beab7520844dbafcb1ca6d30a6075ef00eb400e149350`  
		Last Modified: Wed, 16 Dec 2026 01:22:03 GMT  
		Size: 3.7 MB (3742457 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f9daf7daacde65cf95449e4942671cf1a86b1ef35f0272a963a6df84a7c50eb6`  
		Last Modified: Wed, 16 Dec 2026 01:22:03 GMT  
		Size: 1.2 MB (1217369 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a7afa97a579c975a253ec20e99291812f30828c0a72426d249c06172d69fec6c`  
		Last Modified: Wed, 16 Dec 2026 01:22:04 GMT  
		Size: 12.4 MB (12433181 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3dc4ab9d4e4e8d923db4c02253dd2e52bab813a43a8b2feeb967b584c715a959`  
		Last Modified: Wed, 16 Dec 2026 01:22:04 GMT  
		Size: 1.4 MB (1352399 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a657277258bdd611aca9442d5698296e421e8c00cd090878b9cb45bb6d496ff`  
		Last Modified: Wed, 16 Dec 2026 01:22:04 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:09ad3133355af14872b035610e3939ef4e86d58e023afe1d4c799ac3c8675118`  
		Last Modified: Wed, 16 Dec 2026 01:22:04 GMT  
		Size: 3.1 KB (3141 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e2f0b9df9f4bf5cec0d4a82d239e412536c68785e11e0168b31fa59f69500311`  
		Last Modified: Wed, 16 Dec 2026 01:22:06 GMT  
		Size: 53.3 MB (53259113 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5f370fce3c3be83822935d420168a8e89ec4ef8d7c2cbf3cada868596e5a5250`  
		Last Modified: Wed, 16 Dec 2026 01:22:05 GMT  
		Size: 10.4 KB (10353 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dbf007aa33de538adcee6897cf3a02087a76dd4900251e22021e612a2df87a14`  
		Last Modified: Wed, 16 Dec 2026 01:22:06 GMT  
		Size: 166.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f34392ee7139bcfc798219b4ed2866085c841603e1c138809eee572597f4aaf5`  
		Last Modified: Wed, 16 Dec 2026 01:22:06 GMT  
		Size: 6.2 KB (6175 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:85266c51d8ea3b5f5e97efe4595a522444f47b06affecf775fcc8990f9f202d1`  
		Last Modified: Wed, 16 Dec 2026 01:22:07 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:17-bookworm` - unknown; unknown

```console
$ docker pull postgres@sha256:dd844dcd4ec063a5d3aef6750f409e863c340e1cec97108f7511c8e703d10b25
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.8 MB (5816328 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f3d18eda28829c91f58351fee98ababaf0650b81d78107a34c1c0946ace7b79d`

```dockerfile
```

-	Layers:
	-	`sha256:ef1959374d1f558fbf1a029e9ed9db45fa25b0b4d08f05df8557eeeca38c64da`  
		Last Modified: Wed, 16 Dec 2026 01:22:03 GMT  
		Size: 5.8 MB (5764570 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:54f8c6360d75f214ca46b481851b77469e5b665793b19e1daa40263ea7a99341`  
		Last Modified: Wed, 16 Dec 2026 01:22:03 GMT  
		Size: 51.8 KB (51758 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:17-bookworm` - linux; arm64 variant v8

```console
$ docker pull postgres@sha256:db3cf56319c275014a8189039b674e223b2a36f58aaf16595e24c1e2066fc82f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **169.6 MB (169597847 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c0623175b51d3ed37ab6c2aa08f8121a29a92c8601bf0ef88417c36c2e8f659a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Wed, 16 Dec 2026 00:55:24 GMT
RUN set -eux; 	groupadd -r postgres --gid=999; 	useradd -r -g postgres --uid=999 --home-dir=/var/lib/postgresql --shell=/bin/bash postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql; 		mkdir -p /usr/local/lib/tmpfiles.d; 	printf '%s\n' 		'd /var/lib/postgresql 1777 postgres postgres' 		'd /run/postgresql 3777 postgres postgres' 		> /usr/local/lib/tmpfiles.d/postgresql-common.conf # buildkit
# Wed, 16 Dec 2026 00:55:28 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		gnupg 		less 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 00:55:34 GMT
ENV GOSU_VERSION=1.20
# Wed, 16 Dec 2026 00:55:34 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates wget; 	rm -rf /var/lib/apt/lists/*; 	dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 16 Dec 2026 00:55:41 GMT
RUN set -eux; 	if [ -f /etc/dpkg/dpkg.cfg.d/docker ]; then 		grep -q '/usr/share/locale' /etc/dpkg/dpkg.cfg.d/docker; 		sed -ri '/\/usr\/share\/locale/d' /etc/dpkg/dpkg.cfg.d/docker; 		! grep -q '/usr/share/locale' /etc/dpkg/dpkg.cfg.d/docker; 	fi; 	apt-get update; apt-get install -y --no-install-recommends locales; rm -rf /var/lib/apt/lists/*; 	echo 'en_US.UTF-8 UTF-8' >> /etc/locale.gen; 	locale-gen; 	locale -a | grep 'en_US.utf8' # buildkit
# Wed, 16 Dec 2026 00:55:41 GMT
ENV LANG=en_US.utf8
# Wed, 16 Dec 2026 00:55:43 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libnss-wrapper 		xz-utils 		zstd 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 00:55:43 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 00:55:44 GMT
RUN set -ex; 	key='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'; 	export GNUPGHOME="$(mktemp -d)"; 	mkdir -p /usr/local/share/keyrings/; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /usr/local/share/keyrings/postgres.gpg.asc; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 16 Dec 2026 00:55:44 GMT
ENV PG_MAJOR=17
# Wed, 16 Dec 2026 00:55:44 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/lib/postgresql/17/bin
# Wed, 16 Dec 2026 00:55:44 GMT
ENV PG_VERSION=17.12-1.pgdg12+1
# Wed, 16 Dec 2026 00:55:59 GMT
RUN set -ex; 		export PYTHONDONTWRITEBYTECODE=1; 		dpkgArch="$(dpkg --print-architecture)"; 	aptRepo="[ signed-by=/usr/local/share/keyrings/postgres.gpg.asc ] http://apt.postgresql.org/pub/repos/apt bookworm-pgdg main $PG_MAJOR"; 	case "$dpkgArch" in 		amd64 | arm64 | ppc64el) 			echo "deb $aptRepo" > /etc/apt/sources.list.d/pgdg.list; 			apt-get update; 			;; 		*) 			echo "deb-src $aptRepo" > /etc/apt/sources.list.d/pgdg.list; 						savedAptMark="$(apt-mark showmanual)"; 						tempDir="$(mktemp -d)"; 			cd "$tempDir"; 						apt-get update; 			apt-get install -y --no-install-recommends dpkg-dev; 			echo "deb [ trusted=yes ] file://$tempDir ./" > /etc/apt/sources.list.d/temp.list; 			_update_repo() { 				dpkg-scanpackages . > Packages; 				apt-get -o Acquire::GzipIndexes=false update; 			}; 			_update_repo; 						nproc="$(nproc)"; 			export DEB_BUILD_OPTIONS="nocheck parallel=$nproc"; 			apt-get build-dep -y postgresql-common-dev; 			apt-get source --compile postgresql-common-dev; 			_update_repo; 			apt-get build-dep -y "postgresql-$PG_MAJOR=$PG_VERSION"; 			apt-get source --compile "postgresql-$PG_MAJOR=$PG_VERSION"; 									apt-mark showmanual | xargs apt-mark auto > /dev/null; 			apt-mark manual $savedAptMark; 						ls -lAFh; 			_update_repo; 			grep '^Package: ' Packages; 			cd /; 			;; 	esac; 		apt-get install -y --no-install-recommends postgresql-common; 	sed -ri 's/#(create_main_cluster) .*$/\1 = false/' /etc/postgresql-common/createcluster.conf; 	apt-get install -y --no-install-recommends 		"postgresql-$PG_MAJOR=$PG_VERSION" 	; 		rm -rf /var/lib/apt/lists/*; 		if [ -n "$tempDir" ]; then 		apt-get purge -y --auto-remove; 		rm -rf "$tempDir" /etc/apt/sources.list.d/temp.list; 	fi; 		find /usr -name '*.pyc' -type f -exec bash -c 'for pyc; do dpkg -S "$pyc" &> /dev/null || rm -vf "$pyc"; done' -- '{}' +; 		postgres --version # buildkit
# Wed, 16 Dec 2026 00:55:59 GMT
RUN set -eux; 	dpkg-divert --add --rename --divert "/usr/share/postgresql/postgresql.conf.sample.dpkg" "/usr/share/postgresql/$PG_MAJOR/postgresql.conf.sample"; 	cp -v /usr/share/postgresql/postgresql.conf.sample.dpkg /usr/share/postgresql/postgresql.conf.sample; 	ln -sv ../postgresql.conf.sample "/usr/share/postgresql/$PG_MAJOR/"; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/share/postgresql/postgresql.conf.sample # buildkit
# Wed, 16 Dec 2026 00:55:59 GMT
ENV PGDATA=/var/lib/postgresql/data
# Wed, 16 Dec 2026 00:55:59 GMT
RUN install --verbose --directory --owner postgres --group postgres --mode 1777 "$PGDATA" # buildkit
# Wed, 16 Dec 2026 00:55:59 GMT
VOLUME [/var/lib/postgresql/data]
# Wed, 16 Dec 2026 00:55:59 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 00:55:59 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Wed, 16 Dec 2026 00:55:59 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 00:55:59 GMT
STOPSIGNAL SIGINT
# Wed, 16 Dec 2026 00:55:59 GMT
EXPOSE map[5432/tcp:{}]
# Wed, 16 Dec 2026 00:55:59 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:7f1aa0b5c351d0542b2066749ed47608e5873bcdd1fd14f4df6f0a05cac02f8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:09 GMT  
		Size: 28.1 MB (28144305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:54bc02f59fb3fec990f01747a7427772e0055617df6dc61a2b0b8459bdc0c04e`  
		Last Modified: Wed, 16 Dec 2026 00:56:21 GMT  
		Size: 1.3 KB (1327 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1464065e5fcd024e02c86bb9ba60841698d1a80bd789e22ebd36b3b1788c0d8e`  
		Last Modified: Wed, 16 Dec 2026 00:56:22 GMT  
		Size: 4.5 MB (4519476 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3a1e3c5a80e455b243eeaa825238959595c58610e620d8b5932835d0d01d285`  
		Last Modified: Wed, 16 Dec 2026 00:56:22 GMT  
		Size: 1.2 MB (1204607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dcd1f82f0b9e354008c6e17a0368a0fd520293e5f6190170fffee417b26eea32`  
		Last Modified: Wed, 16 Dec 2026 00:56:22 GMT  
		Size: 13.9 MB (13850677 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a06980071f3bcd4545cb58c9f84c490cf446ec606cba94e9f8dfb672eed8c80b`  
		Last Modified: Wed, 16 Dec 2026 00:56:23 GMT  
		Size: 1.4 MB (1427099 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ada93a9a0d76882b944777358e975f1ada65633cd7b327178dfceef8ea89c90`  
		Last Modified: Wed, 16 Dec 2026 00:56:23 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d9701830f7a6fc44de099328385636c147d29861b1e2c1f4de9d01d7cde556fd`  
		Last Modified: Wed, 16 Dec 2026 00:56:23 GMT  
		Size: 3.1 KB (3144 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:27438029e9496ba3323f6bf3976fcca84afc6fd328c8b836c5bee373976317d5`  
		Last Modified: Wed, 16 Dec 2026 00:56:26 GMT  
		Size: 120.4 MB (120430222 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ee82634197960cb110b111de5639cc2e85f37a5974b159d820726b04e1308a3`  
		Last Modified: Wed, 16 Dec 2026 00:56:24 GMT  
		Size: 10.4 KB (10353 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d2a069ada083713ae956765176c76d9f0229684d7625188ee18b8f4a5a672bf`  
		Last Modified: Wed, 16 Dec 2026 00:56:24 GMT  
		Size: 165.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e92594748a3263d14bb072d3f2be3f9fff4122b22d67375c3b1d21171b1b4e6e`  
		Last Modified: Wed, 16 Dec 2026 00:56:24 GMT  
		Size: 6.2 KB (6172 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a9b4028f767ff145fb4ce946ea2539220d2c41189fd18f914415436e4ad8d7ea`  
		Last Modified: Wed, 16 Dec 2026 00:56:25 GMT  
		Size: 184.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:17-bookworm` - unknown; unknown

```console
$ docker pull postgres@sha256:297f0fa8d96b8e2ec8aff68f6c35eb263d6be2e4dbcd125bc3b5f5bcd688729d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.4 MB (6391678 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5986eb99343e1221d3e4aab7a4731368eff44275defe54c3e52ec458787c5740`

```dockerfile
```

-	Layers:
	-	`sha256:788a093a02394188bf1b51c899961ecdce171eb80bfa3f6caf76e9d5c494af44`  
		Last Modified: Wed, 16 Dec 2026 00:56:22 GMT  
		Size: 6.3 MB (6339879 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:06872d30a64766d6fca8848e211715dc08fbb70efa9078306a4ccd2cc5c247ed`  
		Last Modified: Wed, 16 Dec 2026 00:56:21 GMT  
		Size: 51.8 KB (51799 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:17-bookworm` - linux; 386

```console
$ docker pull postgres@sha256:aef8e498d21b602a4f5c275ea6087a9644b7f3c6659dc7f05d3e4d9f18dfc944
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **109.0 MB (109036520 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b729c025f7785ed9653e5e29acdc958b45712baf77c8ca1c6d99e85452a474e1`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1795392000'
# Wed, 16 Dec 2026 00:55:31 GMT
RUN set -eux; 	groupadd -r postgres --gid=999; 	useradd -r -g postgres --uid=999 --home-dir=/var/lib/postgresql --shell=/bin/bash postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql; 		mkdir -p /usr/local/lib/tmpfiles.d; 	printf '%s\n' 		'd /var/lib/postgresql 1777 postgres postgres' 		'd /run/postgresql 3777 postgres postgres' 		> /usr/local/lib/tmpfiles.d/postgresql-common.conf # buildkit
# Wed, 16 Dec 2026 00:55:36 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		gnupg 		less 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 00:55:43 GMT
ENV GOSU_VERSION=1.20
# Wed, 16 Dec 2026 00:55:43 GMT
RUN set -eux; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates wget; 	rm -rf /var/lib/apt/lists/*; 	dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 16 Dec 2026 00:55:50 GMT
RUN set -eux; 	if [ -f /etc/dpkg/dpkg.cfg.d/docker ]; then 		grep -q '/usr/share/locale' /etc/dpkg/dpkg.cfg.d/docker; 		sed -ri '/\/usr\/share\/locale/d' /etc/dpkg/dpkg.cfg.d/docker; 		! grep -q '/usr/share/locale' /etc/dpkg/dpkg.cfg.d/docker; 	fi; 	apt-get update; apt-get install -y --no-install-recommends locales; rm -rf /var/lib/apt/lists/*; 	echo 'en_US.UTF-8 UTF-8' >> /etc/locale.gen; 	locale-gen; 	locale -a | grep 'en_US.utf8' # buildkit
# Wed, 16 Dec 2026 00:55:50 GMT
ENV LANG=en_US.utf8
# Wed, 16 Dec 2026 00:55:53 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libnss-wrapper 		xz-utils 		zstd 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 00:55:53 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 00:55:54 GMT
RUN set -ex; 	key='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8'; 	export GNUPGHOME="$(mktemp -d)"; 	mkdir -p /usr/local/share/keyrings/; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	gpg --batch --export --armor "$key" > /usr/local/share/keyrings/postgres.gpg.asc; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" # buildkit
# Wed, 16 Dec 2026 00:55:54 GMT
ENV PG_MAJOR=17
# Wed, 16 Dec 2026 00:55:54 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/lib/postgresql/17/bin
# Wed, 16 Dec 2026 00:55:54 GMT
ENV PG_VERSION=17.12-1.pgdg12+1
# Wed, 16 Dec 2026 01:04:02 GMT
RUN set -ex; 		export PYTHONDONTWRITEBYTECODE=1; 		dpkgArch="$(dpkg --print-architecture)"; 	aptRepo="[ signed-by=/usr/local/share/keyrings/postgres.gpg.asc ] http://apt.postgresql.org/pub/repos/apt bookworm-pgdg main $PG_MAJOR"; 	case "$dpkgArch" in 		amd64 | arm64 | ppc64el) 			echo "deb $aptRepo" > /etc/apt/sources.list.d/pgdg.list; 			apt-get update; 			;; 		*) 			echo "deb-src $aptRepo" > /etc/apt/sources.list.d/pgdg.list; 						savedAptMark="$(apt-mark showmanual)"; 						tempDir="$(mktemp -d)"; 			cd "$tempDir"; 						apt-get update; 			apt-get install -y --no-install-recommends dpkg-dev; 			echo "deb [ trusted=yes ] file://$tempDir ./" > /etc/apt/sources.list.d/temp.list; 			_update_repo() { 				dpkg-scanpackages . > Packages; 				apt-get -o Acquire::GzipIndexes=false update; 			}; 			_update_repo; 						nproc="$(nproc)"; 			export DEB_BUILD_OPTIONS="nocheck parallel=$nproc"; 			apt-get build-dep -y postgresql-common-dev; 			apt-get source --compile postgresql-common-dev; 			_update_repo; 			apt-get build-dep -y "postgresql-$PG_MAJOR=$PG_VERSION"; 			apt-get source --compile "postgresql-$PG_MAJOR=$PG_VERSION"; 									apt-mark showmanual | xargs apt-mark auto > /dev/null; 			apt-mark manual $savedAptMark; 						ls -lAFh; 			_update_repo; 			grep '^Package: ' Packages; 			cd /; 			;; 	esac; 		apt-get install -y --no-install-recommends postgresql-common; 	sed -ri 's/#(create_main_cluster) .*$/\1 = false/' /etc/postgresql-common/createcluster.conf; 	apt-get install -y --no-install-recommends 		"postgresql-$PG_MAJOR=$PG_VERSION" 	; 		rm -rf /var/lib/apt/lists/*; 		if [ -n "$tempDir" ]; then 		apt-get purge -y --auto-remove; 		rm -rf "$tempDir" /etc/apt/sources.list.d/temp.list; 	fi; 		find /usr -name '*.pyc' -type f -exec bash -c 'for pyc; do dpkg -S "$pyc" &> /dev/null || rm -vf "$pyc"; done' -- '{}' +; 		postgres --version # buildkit
# Wed, 16 Dec 2026 01:04:02 GMT
RUN set -eux; 	dpkg-divert --add --rename --divert "/usr/share/postgresql/postgresql.conf.sample.dpkg" "/usr/share/postgresql/$PG_MAJOR/postgresql.conf.sample"; 	cp -v /usr/share/postgresql/postgresql.conf.sample.dpkg /usr/share/postgresql/postgresql.conf.sample; 	ln -sv ../postgresql.conf.sample "/usr/share/postgresql/$PG_MAJOR/"; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/share/postgresql/postgresql.conf.sample # buildkit
# Wed, 16 Dec 2026 01:04:02 GMT
ENV PGDATA=/var/lib/postgresql/data
# Wed, 16 Dec 2026 01:04:02 GMT
RUN install --verbose --directory --owner postgres --group postgres --mode 1777 "$PGDATA" # buildkit
# Wed, 16 Dec 2026 01:04:02 GMT
VOLUME [/var/lib/postgresql/data]
# Wed, 16 Dec 2026 01:04:02 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 01:04:02 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Wed, 16 Dec 2026 01:04:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 01:04:02 GMT
STOPSIGNAL SIGINT
# Wed, 16 Dec 2026 01:04:02 GMT
EXPOSE map[5432/tcp:{}]
# Wed, 16 Dec 2026 01:04:02 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:1cde02d171534450b668912ef8ef66ab259bfca33204cf933a2860bfd06fe63b`  
		Last Modified: Tue, 24 Nov 2026 03:40:03 GMT  
		Size: 29.2 MB (29239212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:83938781b8698266bd540533824bb19bbf586aef00396f6d9835a0c8c6a7d265`  
		Last Modified: Wed, 16 Dec 2026 01:04:18 GMT  
		Size: 1.3 KB (1330 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2745d2bb11f84241d717d850823af5788d8a79a7a7a42096b6b16044f6e5e90c`  
		Last Modified: Wed, 16 Dec 2026 01:04:18 GMT  
		Size: 5.0 MB (4966145 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8bf52689aa2999c8f25c51c8124942feab4518081de7aa6b6f3c71121b64a35d`  
		Last Modified: Wed, 16 Dec 2026 01:04:18 GMT  
		Size: 1.2 MB (1219592 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:348ed88d2cecc226b69a5e4f6d5d2dc3c11d9ee04aa757585195ea4e10a2f4da`  
		Last Modified: Wed, 16 Dec 2026 01:04:18 GMT  
		Size: 13.5 MB (13454882 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:42e48ebe7a014aa1d3938e2098e154203f485c3c7346a16992058066f257401d`  
		Last Modified: Wed, 16 Dec 2026 01:04:19 GMT  
		Size: 1.5 MB (1457358 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4bccea5bb22cf1f815741cae23694fa3a9238b69a526dc1ec7c99c2cc960a122`  
		Last Modified: Wed, 16 Dec 2026 00:56:32 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1e00dfaabfeee5a74bd55ba9d53eca7a5e00c810593d63000155b3e85becc021`  
		Last Modified: Wed, 16 Dec 2026 00:56:32 GMT  
		Size: 3.1 KB (3144 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9048635d24bc10bfb6c50beb8dd5a9499fa5fd9db3de389ec178bf5a247dc811`  
		Last Modified: Wed, 16 Dec 2026 01:04:21 GMT  
		Size: 58.7 MB (58677863 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:17bef3d8d63649827cc844f6715a73a15b94bfa6bf568e9826c98e93a34f2ded`  
		Last Modified: Wed, 16 Dec 2026 01:04:20 GMT  
		Size: 10.4 KB (10353 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0bb1273597660bb590009faaa548a5b297aea0c7f2e5e5c06fa98145daf5bac2`  
		Last Modified: Wed, 16 Dec 2026 01:04:20 GMT  
		Size: 166.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f4d9dfd1aa690168429e6134fe52c5b07d9ed56655fc90c18935642750f151da`  
		Last Modified: Wed, 16 Dec 2026 01:04:20 GMT  
		Size: 6.2 KB (6174 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7c0e7e834aa61c4c85404d9163618da1dfcace9b9c79252463a448c65a1f90af`  
		Last Modified: Wed, 16 Dec 2026 01:04:21 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:17-bookworm` - unknown; unknown

```console
$ docker pull postgres@sha256:8fe748530d3846dbaf70434c32816d4d7787c75432b384fb0c2c36ed0191869c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.8 MB (5811216 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:33cb33c27f58d63e6eb4a22f1164ea067928e171ef1baa0526c15ccef02a9963`

```dockerfile
```

-	Layers:
	-	`sha256:9090d390e89a6195d894a02ea7d1af10ee4d07769189a4027338a6516a4a66bf`  
		Last Modified: Wed, 16 Dec 2026 01:04:18 GMT  
		Size: 5.8 MB (5759694 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:efb0f5cb2042c8593886eebf60c608872b66280264c415dc1d422d25d8ddd90d`  
		Last Modified: Wed, 16 Dec 2026 01:04:18 GMT  
		Size: 51.5 KB (51522 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:17-bookworm` - linux; ppc64le

```console
$ docker pull postgres@sha256:1182f4fa4e8a56ee0793ea908cbc673b0da626b340a798bb4abecee71b49552a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **186.4 MB (186383503 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4f15766ab9289ec96cbc1655de35f08da2df3d2610ea73fa28387e75a7e66083`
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
ENV PG_MAJOR=17
# Wed, 16 Dec 2026 00:54:14 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/lib/postgresql/17/bin
# Wed, 16 Dec 2026 00:54:14 GMT
ENV PG_VERSION=17.12-1.pgdg12+1
# Wed, 16 Dec 2026 01:11:14 GMT
RUN set -ex; 		export PYTHONDONTWRITEBYTECODE=1; 		dpkgArch="$(dpkg --print-architecture)"; 	aptRepo="[ signed-by=/usr/local/share/keyrings/postgres.gpg.asc ] http://apt.postgresql.org/pub/repos/apt bookworm-pgdg main $PG_MAJOR"; 	case "$dpkgArch" in 		amd64 | arm64 | ppc64el) 			echo "deb $aptRepo" > /etc/apt/sources.list.d/pgdg.list; 			apt-get update; 			;; 		*) 			echo "deb-src $aptRepo" > /etc/apt/sources.list.d/pgdg.list; 						savedAptMark="$(apt-mark showmanual)"; 						tempDir="$(mktemp -d)"; 			cd "$tempDir"; 						apt-get update; 			apt-get install -y --no-install-recommends dpkg-dev; 			echo "deb [ trusted=yes ] file://$tempDir ./" > /etc/apt/sources.list.d/temp.list; 			_update_repo() { 				dpkg-scanpackages . > Packages; 				apt-get -o Acquire::GzipIndexes=false update; 			}; 			_update_repo; 						nproc="$(nproc)"; 			export DEB_BUILD_OPTIONS="nocheck parallel=$nproc"; 			apt-get build-dep -y postgresql-common-dev; 			apt-get source --compile postgresql-common-dev; 			_update_repo; 			apt-get build-dep -y "postgresql-$PG_MAJOR=$PG_VERSION"; 			apt-get source --compile "postgresql-$PG_MAJOR=$PG_VERSION"; 									apt-mark showmanual | xargs apt-mark auto > /dev/null; 			apt-mark manual $savedAptMark; 						ls -lAFh; 			_update_repo; 			grep '^Package: ' Packages; 			cd /; 			;; 	esac; 		apt-get install -y --no-install-recommends postgresql-common; 	sed -ri 's/#(create_main_cluster) .*$/\1 = false/' /etc/postgresql-common/createcluster.conf; 	apt-get install -y --no-install-recommends 		"postgresql-$PG_MAJOR=$PG_VERSION" 	; 		rm -rf /var/lib/apt/lists/*; 		if [ -n "$tempDir" ]; then 		apt-get purge -y --auto-remove; 		rm -rf "$tempDir" /etc/apt/sources.list.d/temp.list; 	fi; 		find /usr -name '*.pyc' -type f -exec bash -c 'for pyc; do dpkg -S "$pyc" &> /dev/null || rm -vf "$pyc"; done' -- '{}' +; 		postgres --version # buildkit
# Wed, 16 Dec 2026 01:11:15 GMT
RUN set -eux; 	dpkg-divert --add --rename --divert "/usr/share/postgresql/postgresql.conf.sample.dpkg" "/usr/share/postgresql/$PG_MAJOR/postgresql.conf.sample"; 	cp -v /usr/share/postgresql/postgresql.conf.sample.dpkg /usr/share/postgresql/postgresql.conf.sample; 	ln -sv ../postgresql.conf.sample "/usr/share/postgresql/$PG_MAJOR/"; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/share/postgresql/postgresql.conf.sample # buildkit
# Wed, 16 Dec 2026 01:11:15 GMT
ENV PGDATA=/var/lib/postgresql/data
# Wed, 16 Dec 2026 01:11:16 GMT
RUN install --verbose --directory --owner postgres --group postgres --mode 1777 "$PGDATA" # buildkit
# Wed, 16 Dec 2026 01:11:16 GMT
VOLUME [/var/lib/postgresql/data]
# Wed, 16 Dec 2026 01:11:17 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 01:11:20 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Wed, 16 Dec 2026 01:11:20 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 01:11:20 GMT
STOPSIGNAL SIGINT
# Wed, 16 Dec 2026 01:11:20 GMT
EXPOSE map[5432/tcp:{}]
# Wed, 16 Dec 2026 01:11:20 GMT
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
	-	`sha256:0acf025f46289477bf66fc49046f5e5f18cb45b9a58dbb57e1b16138554054f6`  
		Last Modified: Wed, 16 Dec 2026 01:12:32 GMT  
		Size: 131.3 MB (131299762 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6731ab27c8e541b88fe4e7d2b3d09022a0f0b02e29dcc9fa8b51c1ef4478ca75`  
		Last Modified: Wed, 16 Dec 2026 01:12:29 GMT  
		Size: 10.4 KB (10356 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:90b7f6f308119951ac731d554b67013f8ec1d1628f2540cc26692693985fe98c`  
		Last Modified: Wed, 16 Dec 2026 01:12:29 GMT  
		Size: 168.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3937f8e5539f3e51b58ce176fc5e872e687184766b0fbb46914bc1ff45b8c649`  
		Last Modified: Wed, 16 Dec 2026 01:12:29 GMT  
		Size: 6.2 KB (6174 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98969130acaf0e92603e55548116c12d536e24bade8b0591d9456d27117d23d6`  
		Last Modified: Wed, 16 Dec 2026 01:12:23 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:17-bookworm` - unknown; unknown

```console
$ docker pull postgres@sha256:f94045afdcef1bda0510363d08183ea32017cfd75ed210be9219e19d70262b0e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.4 MB (6389161 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ca1f81878fdc4c3dce52a2e1ad8c607d4bca5c622e5f7531d6f113d6e9c3e2e7`

```dockerfile
```

-	Layers:
	-	`sha256:1432fc673fda3331818c8fdd983f0fa78670d6a9a30b5050d5acd3280600db0a`  
		Last Modified: Wed, 16 Dec 2026 01:12:29 GMT  
		Size: 6.3 MB (6337541 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:63617f4e4c7982296c65070f53ad8b4d5269f1b2eb233b0153807e4b952b27a2`  
		Last Modified: Wed, 16 Dec 2026 01:12:28 GMT  
		Size: 51.6 KB (51620 bytes)  
		MIME: application/vnd.in-toto+json
