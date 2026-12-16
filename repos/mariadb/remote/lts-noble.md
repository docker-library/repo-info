## `mariadb:lts-noble`

```console
$ docker pull mariadb@sha256:b34e1f2b9d369e43e98f3345357ad009bbbe05ccba97c83f1ee616b6f614d021
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 8
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown
	-	linux; s390x
	-	unknown; unknown

### `mariadb:lts-noble` - linux; amd64

```console
$ docker pull mariadb@sha256:535cf0cf5ce7a526af8f544d8ec92f75c4ca349e40fa9ef6a3d69cee7d7c098c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **105.7 MB (105722269 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e22bd7dec3aca69f7b9536a5572472a8cd9ccb27a881825885c65ac3cb998757`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mariadbd"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:33 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:33 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:33 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:28:36 GMT
ADD file:386e8095830c34a79fdb0d6c794ef42edc41f22d265be423b66bf5f7812db703 in / 
# Mon, 14 Dec 2026 21:28:37 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:44:53 GMT
RUN groupadd -r mysql && useradd -r -g mysql mysql --home-dir /var/lib/mysql && userdel --remove ubuntu # buildkit
# Wed, 16 Dec 2026 02:45:08 GMT
ENV GOSU_VERSION=1.20
# Wed, 16 Dec 2026 02:45:08 GMT
ARG GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8
# Wed, 16 Dec 2026 02:45:08 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8
RUN set -eux; 	apt-get update; 	DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends 		ca-certificates 		gpg 		gpgv 		libjemalloc2 		libtcmalloc-minimal4t64 		pwgen 		tzdata 		xz-utils 		zstd ; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get install -y --no-install-recommends 		dirmngr 		gpg-agent 		wget; 	rm -rf /var/lib/apt/lists/*; 	dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -q -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -q -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 	GNUPGHOME="$(mktemp -d)"; 	export GNUPGHOME; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$GPG_KEYS"; 	gpg --batch --export "$GPG_KEYS" > /etc/apt/trusted.gpg.d/mariadb.gpg; 	if command -v gpgconf >/dev/null; then 		gpgconf --kill all; 	fi; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] ||	apt-mark manual $savedAptMark >/dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 16 Dec 2026 02:45:08 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:45:08 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 02:45:08 GMT
LABEL org.opencontainers.image.authors=MariaDB Community org.opencontainers.image.title=MariaDB Database org.opencontainers.image.description=MariaDB Database for relational SQL org.opencontainers.image.documentation=https://hub.docker.com/_/mariadb/ org.opencontainers.image.base.name=docker.io/library/ubuntu:noble org.opencontainers.image.licenses=GPL-2.0 org.opencontainers.image.source=https://github.com/MariaDB/mariadb-docker org.opencontainers.image.vendor=MariaDB Community org.opencontainers.image.version=12.3.4 org.opencontainers.image.url=https://github.com/MariaDB/mariadb-docker
# Wed, 16 Dec 2026 02:45:08 GMT
ARG MARIADB_VERSION=1:12.3.4+maria~ubu2404
# Wed, 16 Dec 2026 02:45:08 GMT
ENV MARIADB_VERSION=1:12.3.4+maria~ubu2404
# Wed, 16 Dec 2026 02:45:08 GMT
ARG REPOSITORY=https://archive.mariadb.org/mariadb-12.3.4/repo/ubuntu/ noble main main/debug
# Wed, 16 Dec 2026 02:45:08 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8 MARIADB_VERSION=1:12.3.4+maria~ubu2404 REPOSITORY=https://archive.mariadb.org/mariadb-12.3.4/repo/ubuntu/ noble main main/debug
RUN set -e;	echo "deb ${REPOSITORY}" > /etc/apt/sources.list.d/mariadb.list; 	{ 		echo 'Package: *'; 		echo 'Pin: release o=MariaDB'; 		echo 'Pin-Priority: 999'; 	} > /etc/apt/preferences.d/mariadb # buildkit
# Wed, 16 Dec 2026 02:45:26 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8 MARIADB_VERSION=1:12.3.4+maria~ubu2404 REPOSITORY=https://archive.mariadb.org/mariadb-12.3.4/repo/ubuntu/ noble main main/debug
RUN set -ex; 	{ 		echo "mariadb-server" mysql-server/root_password password 'unused'; 		echo "mariadb-server" mysql-server/root_password_again password 'unused'; 	} | debconf-set-selections; 	apt-get update; 	mkdir -p /var/lib/mysql/mysql ; touch /var/lib/mysql/mysql/user.frm ; 	apt-get install -y --no-install-recommends mariadb-server-galera="$MARIADB_VERSION" mariadb-backup socat 	; 	rm -rf /var/lib/apt/lists/*; 	rm -rf /var/lib/mysql; 	mkdir -p /var/lib/mysql /run/mysqld; 	chown -R mysql:mysql /var/lib/mysql /run/mysqld; 	chmod 1777 /run/mysqld; 	find /etc/mysql/ -name '*.cnf' -print0 		| xargs -0 grep -lZE '^(bind-address|log|user\s)' 		| xargs -rt -0 sed -Ei 's/^(bind-address|log|user\s)/#&/'; 	printf "[mariadb]\nhost-cache-size=0\nskip-name-resolve\n" > /etc/mysql/mariadb.conf.d/05-skipcache.cnf; 	if [ -L /etc/mysql/my.cnf ]; then 		sed -i -e '/includedir/ {N;s/\(.*\)\n\(.*\)/\n\2\n\1/}' /etc/mysql/mariadb.cnf; 	fi # buildkit
# Wed, 16 Dec 2026 02:45:26 GMT
VOLUME [/var/lib/mysql]
# Wed, 16 Dec 2026 02:45:26 GMT
COPY healthcheck.sh /usr/local/bin/healthcheck.sh # buildkit
# Wed, 16 Dec 2026 02:45:26 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 02:45:26 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:45:26 GMT
EXPOSE map[3306/tcp:{}]
# Wed, 16 Dec 2026 02:45:26 GMT
CMD ["mariadbd"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8c6108558e2e9015b7fe79b770bdd53b20daf2a53f099db7c40a90d06fe5ffce`  
		Last Modified: Wed, 16 Dec 2026 02:45:44 GMT  
		Size: 1.3 KB (1339 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1860b74a19b67ebc117cbe7fe865100b5e8d3022ecb9b39114ed462ebf21c567`  
		Last Modified: Wed, 16 Dec 2026 02:45:45 GMT  
		Size: 5.2 MB (5232637 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:127a832af67f0c5e716e10c97d67137d995e37b3e6c07d1a2a7da30679cd3873`  
		Last Modified: Wed, 16 Dec 2026 02:45:42 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:68afb5e6ec73e8e565a6fdaca735167e2274b9092a4355f7e3bc286973186fbc`  
		Last Modified: Wed, 16 Dec 2026 02:45:44 GMT  
		Size: 331.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:95939ea1d89af56c5cea74382c8388769fb4808d54caa16a6ec6fb2d38045d74`  
		Last Modified: Wed, 16 Dec 2026 02:45:46 GMT  
		Size: 70.7 MB (70679312 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c375c9a4f847c062dcfe2977516b0682f994d15a752e18d73d4cf88247a21812`  
		Last Modified: Wed, 16 Dec 2026 02:45:45 GMT  
		Size: 4.2 KB (4218 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d8dc432d37b7fbdc76f657b71fd3de2ee45e3f073b5a21ea62ff420efbf7f2e1`  
		Last Modified: Wed, 16 Dec 2026 02:45:46 GMT  
		Size: 8.5 KB (8491 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mariadb:lts-noble` - unknown; unknown

```console
$ docker pull mariadb@sha256:09964603a609fdf5b4686062532b3c14431ca6ffbf190ba85d8089ea4e976f05
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4323240 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:21227f939691ce976c7e6de54879be35798c1efeb314cdbe130741f28bca5ff1`

```dockerfile
```

-	Layers:
	-	`sha256:aebea29254612c2654259a075f738b34405c2d2aa19c101a7c5e16bdd5cdac4d`  
		Last Modified: Wed, 16 Dec 2026 02:45:45 GMT  
		Size: 4.3 MB (4291922 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:67811a80c10a640f5a22f550fe2a40647bd5d241cb335267a673ce0914f39ddf`  
		Last Modified: Wed, 16 Dec 2026 02:45:44 GMT  
		Size: 31.3 KB (31318 bytes)  
		MIME: application/vnd.in-toto+json

### `mariadb:lts-noble` - linux; arm64 variant v8

```console
$ docker pull mariadb@sha256:37b3a652ee5a5eaa75704c1f738099692827877a8c79059aeb8e0abb38871565
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **103.5 MB (103529024 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d97468da1427056d04df9502b25997d6df6d5d29c1fa2ef4a10bec5da6ce130b`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mariadbd"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:59 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:59 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:29:02 GMT
ADD file:4083c8fc46a7ac99a1dbd21c49b0aac6cbb5f4b22a18d9ea2e5006913a76784d in / 
# Mon, 14 Dec 2026 21:29:02 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:45:50 GMT
RUN groupadd -r mysql && useradd -r -g mysql mysql --home-dir /var/lib/mysql && userdel --remove ubuntu # buildkit
# Wed, 16 Dec 2026 02:46:07 GMT
ENV GOSU_VERSION=1.20
# Wed, 16 Dec 2026 02:46:07 GMT
ARG GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8
# Wed, 16 Dec 2026 02:46:07 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8
RUN set -eux; 	apt-get update; 	DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends 		ca-certificates 		gpg 		gpgv 		libjemalloc2 		libtcmalloc-minimal4t64 		pwgen 		tzdata 		xz-utils 		zstd ; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get install -y --no-install-recommends 		dirmngr 		gpg-agent 		wget; 	rm -rf /var/lib/apt/lists/*; 	dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -q -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -q -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 	GNUPGHOME="$(mktemp -d)"; 	export GNUPGHOME; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$GPG_KEYS"; 	gpg --batch --export "$GPG_KEYS" > /etc/apt/trusted.gpg.d/mariadb.gpg; 	if command -v gpgconf >/dev/null; then 		gpgconf --kill all; 	fi; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] ||	apt-mark manual $savedAptMark >/dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 16 Dec 2026 02:46:07 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:46:07 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 02:46:07 GMT
LABEL org.opencontainers.image.authors=MariaDB Community org.opencontainers.image.title=MariaDB Database org.opencontainers.image.description=MariaDB Database for relational SQL org.opencontainers.image.documentation=https://hub.docker.com/_/mariadb/ org.opencontainers.image.base.name=docker.io/library/ubuntu:noble org.opencontainers.image.licenses=GPL-2.0 org.opencontainers.image.source=https://github.com/MariaDB/mariadb-docker org.opencontainers.image.vendor=MariaDB Community org.opencontainers.image.version=12.3.4 org.opencontainers.image.url=https://github.com/MariaDB/mariadb-docker
# Wed, 16 Dec 2026 02:46:07 GMT
ARG MARIADB_VERSION=1:12.3.4+maria~ubu2404
# Wed, 16 Dec 2026 02:46:07 GMT
ENV MARIADB_VERSION=1:12.3.4+maria~ubu2404
# Wed, 16 Dec 2026 02:46:07 GMT
ARG REPOSITORY=https://archive.mariadb.org/mariadb-12.3.4/repo/ubuntu/ noble main main/debug
# Wed, 16 Dec 2026 02:46:07 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8 MARIADB_VERSION=1:12.3.4+maria~ubu2404 REPOSITORY=https://archive.mariadb.org/mariadb-12.3.4/repo/ubuntu/ noble main main/debug
RUN set -e;	echo "deb ${REPOSITORY}" > /etc/apt/sources.list.d/mariadb.list; 	{ 		echo 'Package: *'; 		echo 'Pin: release o=MariaDB'; 		echo 'Pin-Priority: 999'; 	} > /etc/apt/preferences.d/mariadb # buildkit
# Wed, 16 Dec 2026 02:46:29 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8 MARIADB_VERSION=1:12.3.4+maria~ubu2404 REPOSITORY=https://archive.mariadb.org/mariadb-12.3.4/repo/ubuntu/ noble main main/debug
RUN set -ex; 	{ 		echo "mariadb-server" mysql-server/root_password password 'unused'; 		echo "mariadb-server" mysql-server/root_password_again password 'unused'; 	} | debconf-set-selections; 	apt-get update; 	mkdir -p /var/lib/mysql/mysql ; touch /var/lib/mysql/mysql/user.frm ; 	apt-get install -y --no-install-recommends mariadb-server-galera="$MARIADB_VERSION" mariadb-backup socat 	; 	rm -rf /var/lib/apt/lists/*; 	rm -rf /var/lib/mysql; 	mkdir -p /var/lib/mysql /run/mysqld; 	chown -R mysql:mysql /var/lib/mysql /run/mysqld; 	chmod 1777 /run/mysqld; 	find /etc/mysql/ -name '*.cnf' -print0 		| xargs -0 grep -lZE '^(bind-address|log|user\s)' 		| xargs -rt -0 sed -Ei 's/^(bind-address|log|user\s)/#&/'; 	printf "[mariadb]\nhost-cache-size=0\nskip-name-resolve\n" > /etc/mysql/mariadb.conf.d/05-skipcache.cnf; 	if [ -L /etc/mysql/my.cnf ]; then 		sed -i -e '/includedir/ {N;s/\(.*\)\n\(.*\)/\n\2\n\1/}' /etc/mysql/mariadb.cnf; 	fi # buildkit
# Wed, 16 Dec 2026 02:46:29 GMT
VOLUME [/var/lib/mysql]
# Wed, 16 Dec 2026 02:46:29 GMT
COPY healthcheck.sh /usr/local/bin/healthcheck.sh # buildkit
# Wed, 16 Dec 2026 02:46:29 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 02:46:29 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:46:29 GMT
EXPOSE map[3306/tcp:{}]
# Wed, 16 Dec 2026 02:46:29 GMT
CMD ["mariadbd"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:52848e1ca8bcaeb35a09d2f74e08992b81343234eda26095d303c9e8ea40ade4`  
		Last Modified: Wed, 16 Dec 2026 02:46:47 GMT  
		Size: 1.3 KB (1338 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:22e68b00e0ea56e5cb8a5c136121ba49829bb4234c8835ad7a14a9921da02226`  
		Last Modified: Wed, 16 Dec 2026 02:46:47 GMT  
		Size: 5.0 MB (5042162 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a0f3ac5dcba9c08b8d5578d1aeeb38e8d5801adbebe54a8d8da9e001c05ecd2`  
		Last Modified: Wed, 16 Dec 2026 02:46:47 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:56d08c066deecdc547057edda8bc52eeb10066946a7b778a98272fa9fa98311f`  
		Last Modified: Wed, 16 Dec 2026 02:46:47 GMT  
		Size: 331.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:74db8798aec9c2381bc21efb224bf5b8d0e2feab9c6507f17c229bad69614ceb`  
		Last Modified: Wed, 16 Dec 2026 02:46:50 GMT  
		Size: 69.5 MB (69504653 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d8109f4f413cd264bdf61208d15d832f8b3b04a3dbb400ee2181bb7044a95465`  
		Last Modified: Wed, 16 Dec 2026 02:46:48 GMT  
		Size: 4.2 KB (4217 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c147c12af4cf20cab5b806142da8b76c30d5054bd2beff9b2d99188e2b1421f3`  
		Last Modified: Wed, 16 Dec 2026 02:46:48 GMT  
		Size: 8.5 KB (8491 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mariadb:lts-noble` - unknown; unknown

```console
$ docker pull mariadb@sha256:0f451401f6bded03c45c9e71482823f3a916b07659eaf50907654fda94d2e7af
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4330731 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4c28ead56d461cb6dd83ab203848d24d72b96f2a2387c56712804dc23a2ea187`

```dockerfile
```

-	Layers:
	-	`sha256:d6b0c99f53babb703bbbfe1e6b8042293769a422fad3d81932c3d6932bd574b0`  
		Last Modified: Wed, 16 Dec 2026 02:46:47 GMT  
		Size: 4.3 MB (4299199 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f98714b134cd2b2b3a7354e0022806a6a789b72e72afc615dfa17823b5dcb173`  
		Last Modified: Wed, 16 Dec 2026 02:46:47 GMT  
		Size: 31.5 KB (31532 bytes)  
		MIME: application/vnd.in-toto+json

### `mariadb:lts-noble` - linux; ppc64le

```console
$ docker pull mariadb@sha256:b42ec7f5e7e76fe5dbfc9dbf4ab56f1955e0c63d3f148835ae3dac93674a843a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **118.1 MB (118131257 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:25d2126131f347f4b8ebe8d9246a78825fdab673227bf006bcfde47ecb20b4d0`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mariadbd"]`

```dockerfile
# Mon, 14 Dec 2026 21:29:58 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:29:58 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:29:58 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:30:02 GMT
ADD file:1a076e2544e1837892fbd5041fd01422247d88e9d21fdc317453fa0aa494c7b4 in / 
# Mon, 14 Dec 2026 21:30:02 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 04:49:17 GMT
RUN groupadd -r mysql && useradd -r -g mysql mysql --home-dir /var/lib/mysql && userdel --remove ubuntu # buildkit
# Wed, 16 Dec 2026 04:49:44 GMT
ENV GOSU_VERSION=1.20
# Wed, 16 Dec 2026 04:49:44 GMT
ARG GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8
# Wed, 16 Dec 2026 04:49:44 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8
RUN set -eux; 	apt-get update; 	DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends 		ca-certificates 		gpg 		gpgv 		libjemalloc2 		libtcmalloc-minimal4t64 		pwgen 		tzdata 		xz-utils 		zstd ; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get install -y --no-install-recommends 		dirmngr 		gpg-agent 		wget; 	rm -rf /var/lib/apt/lists/*; 	dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -q -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -q -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 	GNUPGHOME="$(mktemp -d)"; 	export GNUPGHOME; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$GPG_KEYS"; 	gpg --batch --export "$GPG_KEYS" > /etc/apt/trusted.gpg.d/mariadb.gpg; 	if command -v gpgconf >/dev/null; then 		gpgconf --kill all; 	fi; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] ||	apt-mark manual $savedAptMark >/dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 16 Dec 2026 04:49:44 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 04:49:44 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 04:49:44 GMT
LABEL org.opencontainers.image.authors=MariaDB Community org.opencontainers.image.title=MariaDB Database org.opencontainers.image.description=MariaDB Database for relational SQL org.opencontainers.image.documentation=https://hub.docker.com/_/mariadb/ org.opencontainers.image.base.name=docker.io/library/ubuntu:noble org.opencontainers.image.licenses=GPL-2.0 org.opencontainers.image.source=https://github.com/MariaDB/mariadb-docker org.opencontainers.image.vendor=MariaDB Community org.opencontainers.image.version=12.3.4 org.opencontainers.image.url=https://github.com/MariaDB/mariadb-docker
# Wed, 16 Dec 2026 04:49:44 GMT
ARG MARIADB_VERSION=1:12.3.4+maria~ubu2404
# Wed, 16 Dec 2026 04:49:44 GMT
ENV MARIADB_VERSION=1:12.3.4+maria~ubu2404
# Wed, 16 Dec 2026 04:49:44 GMT
ARG REPOSITORY=https://archive.mariadb.org/mariadb-12.3.4/repo/ubuntu/ noble main main/debug
# Wed, 16 Dec 2026 04:49:44 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8 MARIADB_VERSION=1:12.3.4+maria~ubu2404 REPOSITORY=https://archive.mariadb.org/mariadb-12.3.4/repo/ubuntu/ noble main main/debug
RUN set -e;	echo "deb ${REPOSITORY}" > /etc/apt/sources.list.d/mariadb.list; 	{ 		echo 'Package: *'; 		echo 'Pin: release o=MariaDB'; 		echo 'Pin-Priority: 999'; 	} > /etc/apt/preferences.d/mariadb # buildkit
# Wed, 16 Dec 2026 04:50:36 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8 MARIADB_VERSION=1:12.3.4+maria~ubu2404 REPOSITORY=https://archive.mariadb.org/mariadb-12.3.4/repo/ubuntu/ noble main main/debug
RUN set -ex; 	{ 		echo "mariadb-server" mysql-server/root_password password 'unused'; 		echo "mariadb-server" mysql-server/root_password_again password 'unused'; 	} | debconf-set-selections; 	apt-get update; 	mkdir -p /var/lib/mysql/mysql ; touch /var/lib/mysql/mysql/user.frm ; 	apt-get install -y --no-install-recommends mariadb-server-galera="$MARIADB_VERSION" mariadb-backup socat 	; 	rm -rf /var/lib/apt/lists/*; 	rm -rf /var/lib/mysql; 	mkdir -p /var/lib/mysql /run/mysqld; 	chown -R mysql:mysql /var/lib/mysql /run/mysqld; 	chmod 1777 /run/mysqld; 	find /etc/mysql/ -name '*.cnf' -print0 		| xargs -0 grep -lZE '^(bind-address|log|user\s)' 		| xargs -rt -0 sed -Ei 's/^(bind-address|log|user\s)/#&/'; 	printf "[mariadb]\nhost-cache-size=0\nskip-name-resolve\n" > /etc/mysql/mariadb.conf.d/05-skipcache.cnf; 	if [ -L /etc/mysql/my.cnf ]; then 		sed -i -e '/includedir/ {N;s/\(.*\)\n\(.*\)/\n\2\n\1/}' /etc/mysql/mariadb.cnf; 	fi # buildkit
# Wed, 16 Dec 2026 04:50:36 GMT
VOLUME [/var/lib/mysql]
# Wed, 16 Dec 2026 04:50:36 GMT
COPY healthcheck.sh /usr/local/bin/healthcheck.sh # buildkit
# Wed, 16 Dec 2026 04:50:37 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 04:50:37 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 04:50:37 GMT
EXPOSE map[3306/tcp:{}]
# Wed, 16 Dec 2026 04:50:37 GMT
CMD ["mariadbd"]
```

-	Layers:
	-	`sha256:f70b2dfb8fb4efabcf564cd21a1fcac1661ab65f2513ab91ecbf9c7b59327c97`  
		Last Modified: Mon, 14 Dec 2026 22:16:17 GMT  
		Size: 34.4 MB (34410773 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fb291cf3903843cd7f7fc40741b04ad845798757f5e005f941466a956a3db431`  
		Last Modified: Wed, 16 Dec 2026 04:51:19 GMT  
		Size: 1.3 KB (1346 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:27c8d6415f0d2630b5fd28b99f82ed71b774847ae86c07fc95e288dd9e561e6f`  
		Last Modified: Wed, 16 Dec 2026 04:51:20 GMT  
		Size: 5.9 MB (5870152 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a1a8420ca3f5f470f7d48dbd4a6fbd2bd5d1780919a0c0ca23cb635d3ee84b32`  
		Last Modified: Wed, 16 Dec 2026 04:51:20 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1958449e3834f08130db7bab957bdf2d44a315a27999cd2d924a8b37993ccb25`  
		Last Modified: Wed, 16 Dec 2026 04:51:20 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ad7077c80b1aedd7d9fdc61ff8a1b6de2e1c67808412704989e821c8830be42`  
		Last Modified: Wed, 16 Dec 2026 04:51:23 GMT  
		Size: 77.8 MB (77835826 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3c18f5504b587ef8773e03bdbed7232338402209f400ac37f76bb51c8ee8fd0e`  
		Last Modified: Wed, 16 Dec 2026 04:51:21 GMT  
		Size: 4.2 KB (4218 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:140224c904e515937fd9aea52c31838c0e005f873fef559ffdc7aa7c596250b9`  
		Last Modified: Wed, 16 Dec 2026 04:51:21 GMT  
		Size: 8.5 KB (8492 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mariadb:lts-noble` - unknown; unknown

```console
$ docker pull mariadb@sha256:9477b7e931a12233c788744b8e04889bd243c1665d2bdb39ef743c11cfed9df4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4331253 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5bdba43e21db389d6c8234b2602a0841a74664ad949050c56a54011da9b1b0e0`

```dockerfile
```

-	Layers:
	-	`sha256:8011a80ae9023a8e9e8e6c514306e95b915ce127ee728ba1759e8d61a77bf234`  
		Last Modified: Wed, 16 Dec 2026 04:51:20 GMT  
		Size: 4.3 MB (4299857 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9d5b28abbd6849c9023221d31d310fe2ccf2dce01af59138ed83fc165415d66d`  
		Last Modified: Wed, 16 Dec 2026 04:51:20 GMT  
		Size: 31.4 KB (31396 bytes)  
		MIME: application/vnd.in-toto+json

### `mariadb:lts-noble` - linux; s390x

```console
$ docker pull mariadb@sha256:8beba94267bfb55811f611c25befdf4edc4281b5d58658aad8db99720fdeb4e4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **112.7 MB (112706664 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2f049e8aed86b2e774ceec297916bf3e2f0f79a717c8ba63336a4763beda5a8f`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mariadbd"]`

```dockerfile
# Mon, 14 Dec 2026 21:29:07 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:29:07 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:29:07 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:29:09 GMT
ADD file:4198cadc0aa3ea3f6da34cb1919b5e5f3aaf6227c882e1d1e3f2bf15c2072b2c in / 
# Mon, 14 Dec 2026 21:29:09 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 04:17:46 GMT
RUN groupadd -r mysql && useradd -r -g mysql mysql --home-dir /var/lib/mysql && userdel --remove ubuntu # buildkit
# Wed, 16 Dec 2026 04:17:58 GMT
ENV GOSU_VERSION=1.20
# Wed, 16 Dec 2026 04:17:58 GMT
ARG GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8
# Wed, 16 Dec 2026 04:17:58 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8
RUN set -eux; 	apt-get update; 	DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends 		ca-certificates 		gpg 		gpgv 		libjemalloc2 		libtcmalloc-minimal4t64 		pwgen 		tzdata 		xz-utils 		zstd ; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get install -y --no-install-recommends 		dirmngr 		gpg-agent 		wget; 	rm -rf /var/lib/apt/lists/*; 	dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -q -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -q -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 	GNUPGHOME="$(mktemp -d)"; 	export GNUPGHOME; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$GPG_KEYS"; 	gpg --batch --export "$GPG_KEYS" > /etc/apt/trusted.gpg.d/mariadb.gpg; 	if command -v gpgconf >/dev/null; then 		gpgconf --kill all; 	fi; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] ||	apt-mark manual $savedAptMark >/dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 16 Dec 2026 04:17:58 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 04:17:58 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 04:17:58 GMT
LABEL org.opencontainers.image.authors=MariaDB Community org.opencontainers.image.title=MariaDB Database org.opencontainers.image.description=MariaDB Database for relational SQL org.opencontainers.image.documentation=https://hub.docker.com/_/mariadb/ org.opencontainers.image.base.name=docker.io/library/ubuntu:noble org.opencontainers.image.licenses=GPL-2.0 org.opencontainers.image.source=https://github.com/MariaDB/mariadb-docker org.opencontainers.image.vendor=MariaDB Community org.opencontainers.image.version=12.3.4 org.opencontainers.image.url=https://github.com/MariaDB/mariadb-docker
# Wed, 16 Dec 2026 04:17:58 GMT
ARG MARIADB_VERSION=1:12.3.4+maria~ubu2404
# Wed, 16 Dec 2026 04:17:58 GMT
ENV MARIADB_VERSION=1:12.3.4+maria~ubu2404
# Wed, 16 Dec 2026 04:17:58 GMT
ARG REPOSITORY=https://archive.mariadb.org/mariadb-12.3.4/repo/ubuntu/ noble main main/debug
# Wed, 16 Dec 2026 04:17:58 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8 MARIADB_VERSION=1:12.3.4+maria~ubu2404 REPOSITORY=https://archive.mariadb.org/mariadb-12.3.4/repo/ubuntu/ noble main main/debug
RUN set -e;	echo "deb ${REPOSITORY}" > /etc/apt/sources.list.d/mariadb.list; 	{ 		echo 'Package: *'; 		echo 'Pin: release o=MariaDB'; 		echo 'Pin-Priority: 999'; 	} > /etc/apt/preferences.d/mariadb # buildkit
# Wed, 16 Dec 2026 04:18:14 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8 MARIADB_VERSION=1:12.3.4+maria~ubu2404 REPOSITORY=https://archive.mariadb.org/mariadb-12.3.4/repo/ubuntu/ noble main main/debug
RUN set -ex; 	{ 		echo "mariadb-server" mysql-server/root_password password 'unused'; 		echo "mariadb-server" mysql-server/root_password_again password 'unused'; 	} | debconf-set-selections; 	apt-get update; 	mkdir -p /var/lib/mysql/mysql ; touch /var/lib/mysql/mysql/user.frm ; 	apt-get install -y --no-install-recommends mariadb-server-galera="$MARIADB_VERSION" mariadb-backup socat 	; 	rm -rf /var/lib/apt/lists/*; 	rm -rf /var/lib/mysql; 	mkdir -p /var/lib/mysql /run/mysqld; 	chown -R mysql:mysql /var/lib/mysql /run/mysqld; 	chmod 1777 /run/mysqld; 	find /etc/mysql/ -name '*.cnf' -print0 		| xargs -0 grep -lZE '^(bind-address|log|user\s)' 		| xargs -rt -0 sed -Ei 's/^(bind-address|log|user\s)/#&/'; 	printf "[mariadb]\nhost-cache-size=0\nskip-name-resolve\n" > /etc/mysql/mariadb.conf.d/05-skipcache.cnf; 	if [ -L /etc/mysql/my.cnf ]; then 		sed -i -e '/includedir/ {N;s/\(.*\)\n\(.*\)/\n\2\n\1/}' /etc/mysql/mariadb.cnf; 	fi # buildkit
# Wed, 16 Dec 2026 04:18:14 GMT
VOLUME [/var/lib/mysql]
# Wed, 16 Dec 2026 04:18:14 GMT
COPY healthcheck.sh /usr/local/bin/healthcheck.sh # buildkit
# Wed, 16 Dec 2026 04:18:14 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 04:18:14 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 04:18:14 GMT
EXPOSE map[3306/tcp:{}]
# Wed, 16 Dec 2026 04:18:14 GMT
CMD ["mariadbd"]
```

-	Layers:
	-	`sha256:1e5924416e3d6418aa61b94586232b9243ecd0ea7be131e393a40da32712ed66`  
		Last Modified: Mon, 14 Dec 2026 22:16:31 GMT  
		Size: 30.0 MB (29977171 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:118839ca07c177b5eefca786eaedf63308528f83d86f8775df70e16a147a0c9e`  
		Last Modified: Wed, 16 Dec 2026 04:18:40 GMT  
		Size: 1.3 KB (1337 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:853122a529b18760d97d3da8740a28d7e3274a570722356fc941a0e2dd95a15d`  
		Last Modified: Wed, 16 Dec 2026 04:18:40 GMT  
		Size: 5.4 MB (5387917 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a48986560e9e1edbe50f737430c7307828844045e606762ffd4bc83f552e9490`  
		Last Modified: Wed, 16 Dec 2026 04:18:40 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a98b20f6528a123fb23e8704a324208a2b16519986e9495105aa213db13ef17a`  
		Last Modified: Wed, 16 Dec 2026 04:18:40 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b60f191993a7154d8c47938b3c820ad3f3a2ac6fe2698fdaa03dc51aa3346a00`  
		Last Modified: Wed, 16 Dec 2026 04:18:43 GMT  
		Size: 77.3 MB (77327084 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:19ff1b96a1ef04d456698e02ce3c9b124edd13cefbbdddfeb81555c4918e0203`  
		Last Modified: Wed, 16 Dec 2026 04:18:41 GMT  
		Size: 4.2 KB (4216 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:77cdb75d025970f5b350d31ebf6cb019c99d85aaa6b456cd11bbaf3da06eefb2`  
		Last Modified: Wed, 16 Dec 2026 04:18:41 GMT  
		Size: 8.5 KB (8491 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mariadb:lts-noble` - unknown; unknown

```console
$ docker pull mariadb@sha256:5842c270564146ddd5682ec008dfd082967c23d567013877648eb1c7a183100e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4324961 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:008469ed9759f25979913324c639dd5a88a0c260921b1d1c367a0d1024197167`

```dockerfile
```

-	Layers:
	-	`sha256:50c57632946e369e46da7a023f86f34003b423ca92603f5d7bae844dc177cf0b`  
		Last Modified: Wed, 16 Dec 2026 04:18:40 GMT  
		Size: 4.3 MB (4293641 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:16780cdd77dc7a3a8a13f1e3b4bd31a6fa2f315895e1ca64287e4d4e8757d2ee`  
		Last Modified: Wed, 16 Dec 2026 04:18:40 GMT  
		Size: 31.3 KB (31320 bytes)  
		MIME: application/vnd.in-toto+json
