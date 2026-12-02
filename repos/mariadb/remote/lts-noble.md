## `mariadb:lts-noble`

```console
$ docker pull mariadb@sha256:627879448e584e4483ca080e2278c504e222324a745185b4e313a4e9a5ae3bba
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
$ docker pull mariadb@sha256:c4186ae3f2e420e9e378fdea6b641a17f353174bfc2f13317bb8c2adcc3164e5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **108.1 MB (108128934 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:95efc8020f1112d18d3bc32367d7c49b137d565932d9016edf8082d7d860de0a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mariadbd"]`

```dockerfile
# Mon, 23 Nov 2026 10:52:26 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:52:26 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:52:26 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:52:29 GMT
ADD file:99999b0090aa60eb32b002ac67315dd17be1a25f6e9314695ee8096a19cd8146 in / 
# Mon, 23 Nov 2026 10:52:29 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:16:38 GMT
RUN groupadd -r mysql && useradd -r -g mysql mysql --home-dir /var/lib/mysql && userdel --remove ubuntu # buildkit
# Wed, 02 Dec 2026 05:16:49 GMT
ENV GOSU_VERSION=1.20
# Wed, 02 Dec 2026 05:16:49 GMT
ARG GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8
# Wed, 02 Dec 2026 05:16:49 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8
RUN set -eux; 	apt-get update; 	DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends 		ca-certificates 		gpg 		gpgv 		libjemalloc2 		libtcmalloc-minimal4t64 		pwgen 		tzdata 		xz-utils 		zstd ; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get install -y --no-install-recommends 		dirmngr 		gpg-agent 		wget; 	rm -rf /var/lib/apt/lists/*; 	dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -q -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -q -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 	GNUPGHOME="$(mktemp -d)"; 	export GNUPGHOME; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$GPG_KEYS"; 	gpg --batch --export "$GPG_KEYS" > /etc/apt/trusted.gpg.d/mariadb.gpg; 	if command -v gpgconf >/dev/null; then 		gpgconf --kill all; 	fi; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] ||	apt-mark manual $savedAptMark >/dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 05:16:49 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 02 Dec 2026 05:16:49 GMT
ENV LANG=C.UTF-8
# Wed, 02 Dec 2026 05:16:49 GMT
LABEL org.opencontainers.image.authors=MariaDB Community org.opencontainers.image.title=MariaDB Database org.opencontainers.image.description=MariaDB Database for relational SQL org.opencontainers.image.documentation=https://hub.docker.com/_/mariadb/ org.opencontainers.image.base.name=docker.io/library/ubuntu:noble org.opencontainers.image.licenses=GPL-2.0 org.opencontainers.image.source=https://github.com/MariaDB/mariadb-docker org.opencontainers.image.vendor=MariaDB Community org.opencontainers.image.version=12.3.4 org.opencontainers.image.url=https://github.com/MariaDB/mariadb-docker
# Wed, 02 Dec 2026 05:16:49 GMT
ARG MARIADB_VERSION=1:12.3.4+maria~ubu2404
# Wed, 02 Dec 2026 05:16:49 GMT
ENV MARIADB_VERSION=1:12.3.4+maria~ubu2404
# Wed, 02 Dec 2026 05:16:49 GMT
ARG REPOSITORY=https://archive.mariadb.org/mariadb-12.3.4/repo/ubuntu/ noble main main/debug
# Wed, 02 Dec 2026 05:16:50 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8 MARIADB_VERSION=1:12.3.4+maria~ubu2404 REPOSITORY=https://archive.mariadb.org/mariadb-12.3.4/repo/ubuntu/ noble main main/debug
RUN set -e;	echo "deb ${REPOSITORY}" > /etc/apt/sources.list.d/mariadb.list; 	{ 		echo 'Package: *'; 		echo 'Pin: release o=MariaDB'; 		echo 'Pin-Priority: 999'; 	} > /etc/apt/preferences.d/mariadb # buildkit
# Wed, 02 Dec 2026 05:17:03 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8 MARIADB_VERSION=1:12.3.4+maria~ubu2404 REPOSITORY=https://archive.mariadb.org/mariadb-12.3.4/repo/ubuntu/ noble main main/debug
RUN set -ex; 	{ 		echo "mariadb-server" mysql-server/root_password password 'unused'; 		echo "mariadb-server" mysql-server/root_password_again password 'unused'; 	} | debconf-set-selections; 	apt-get update; 	mkdir -p /var/lib/mysql/mysql ; touch /var/lib/mysql/mysql/user.frm ; 	apt-get install -y --no-install-recommends mariadb-server-galera="$MARIADB_VERSION" mariadb-backup socat 	; 	rm -rf /var/lib/apt/lists/*; 	rm -rf /var/lib/mysql; 	mkdir -p /var/lib/mysql /run/mysqld; 	chown -R mysql:mysql /var/lib/mysql /run/mysqld; 	chmod 1777 /run/mysqld; 	find /etc/mysql/ -name '*.cnf' -print0 		| xargs -0 grep -lZE '^(bind-address|log|user\s)' 		| xargs -rt -0 sed -Ei 's/^(bind-address|log|user\s)/#&/'; 	printf "[mariadb]\nhost-cache-size=0\nskip-name-resolve\n" > /etc/mysql/mariadb.conf.d/05-skipcache.cnf; 	if [ -L /etc/mysql/my.cnf ]; then 		sed -i -e '/includedir/ {N;s/\(.*\)\n\(.*\)/\n\2\n\1/}' /etc/mysql/mariadb.cnf; 	fi # buildkit
# Wed, 02 Dec 2026 05:17:03 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 05:17:03 GMT
COPY healthcheck.sh /usr/local/bin/healthcheck.sh # buildkit
# Wed, 02 Dec 2026 05:17:03 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 05:17:03 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 05:17:03 GMT
EXPOSE map[3306/tcp:{}]
# Wed, 02 Dec 2026 05:17:03 GMT
CMD ["mariadbd"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fe9814022a71ec8093ae5d339e4785916d2a97b5a1bc50e8d4d54b75de31c5a8`  
		Last Modified: Wed, 02 Dec 2026 05:17:18 GMT  
		Size: 1.3 KB (1342 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cbd1029b222f9b79e35c79b6d3de05f9bacf412d17cd5226fd13b4b6e7d267b4`  
		Last Modified: Wed, 02 Dec 2026 05:17:19 GMT  
		Size: 7.6 MB (7641977 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:51e171ad7d8fbc4fc7757101bce269003995ba539a04dda4fec8240703b14ce2`  
		Last Modified: Wed, 02 Dec 2026 05:17:18 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f03c85941e1c3c55ecae1581fcb35de158f8e3ca11a87bf6b2b5d84c103464be`  
		Last Modified: Wed, 02 Dec 2026 05:17:19 GMT  
		Size: 333.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:93be7206dd90b9d220548ab35563b22af732fed72dec84a722fa24bb73db9fc2`  
		Last Modified: Wed, 02 Dec 2026 05:17:22 GMT  
		Size: 70.7 MB (70678635 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:35da259c4d7979327923dafb5a6be0dc051d76fcaaf862cd382ecb0b2fa7b27f`  
		Last Modified: Wed, 02 Dec 2026 05:17:20 GMT  
		Size: 4.2 KB (4218 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c080fb2678bd7a607cd0e10be533db99afb5bac42b035b6a53cd9016312cb5f7`  
		Last Modified: Wed, 02 Dec 2026 05:17:20 GMT  
		Size: 8.5 KB (8492 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mariadb:lts-noble` - unknown; unknown

```console
$ docker pull mariadb@sha256:ce5e979fe15cb362159eb659fa6b5f094f0810e0f2a5a38e98029d5a93decf07
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4292196 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:01b83e101abee47b03fcbac2cc60412bd9e470dc407f16f35a0d50e785b28918`

```dockerfile
```

-	Layers:
	-	`sha256:67da08b5dbcf7b69e1e9e79c66cf35edc0f59775d3bb37b5cd981197635162cf`  
		Last Modified: Wed, 02 Dec 2026 05:17:19 GMT  
		Size: 4.3 MB (4260877 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e849f720162c5e85ba58d96c773c46599e67bf75840dd92cdaf7eacca39f3395`  
		Last Modified: Wed, 02 Dec 2026 05:17:18 GMT  
		Size: 31.3 KB (31319 bytes)  
		MIME: application/vnd.in-toto+json

### `mariadb:lts-noble` - linux; arm64 variant v8

```console
$ docker pull mariadb@sha256:67311ed6b0550c66cfa5c49ac9acb34c58e38fa97bec36f36b3218ccf6ea9774
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **105.8 MB (105792636 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:11124faabe9861c561281561794b1113fdd8d7743197861a234d7ffa1fc7ae73`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mariadbd"]`

```dockerfile
# Mon, 23 Nov 2026 10:53:45 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:53:45 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:53:45 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:53:48 GMT
ADD file:5d9d432b7493eecc31fc5397e52d363328aa43879d40a60f39926d69b387e98a in / 
# Mon, 23 Nov 2026 10:53:48 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:16:25 GMT
RUN groupadd -r mysql && useradd -r -g mysql mysql --home-dir /var/lib/mysql && userdel --remove ubuntu # buildkit
# Wed, 02 Dec 2026 05:16:38 GMT
ENV GOSU_VERSION=1.20
# Wed, 02 Dec 2026 05:16:38 GMT
ARG GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8
# Wed, 02 Dec 2026 05:16:38 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8
RUN set -eux; 	apt-get update; 	DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends 		ca-certificates 		gpg 		gpgv 		libjemalloc2 		libtcmalloc-minimal4t64 		pwgen 		tzdata 		xz-utils 		zstd ; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get install -y --no-install-recommends 		dirmngr 		gpg-agent 		wget; 	rm -rf /var/lib/apt/lists/*; 	dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -q -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -q -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 	GNUPGHOME="$(mktemp -d)"; 	export GNUPGHOME; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$GPG_KEYS"; 	gpg --batch --export "$GPG_KEYS" > /etc/apt/trusted.gpg.d/mariadb.gpg; 	if command -v gpgconf >/dev/null; then 		gpgconf --kill all; 	fi; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] ||	apt-mark manual $savedAptMark >/dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 05:16:38 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 02 Dec 2026 05:16:38 GMT
ENV LANG=C.UTF-8
# Wed, 02 Dec 2026 05:16:38 GMT
LABEL org.opencontainers.image.authors=MariaDB Community org.opencontainers.image.title=MariaDB Database org.opencontainers.image.description=MariaDB Database for relational SQL org.opencontainers.image.documentation=https://hub.docker.com/_/mariadb/ org.opencontainers.image.base.name=docker.io/library/ubuntu:noble org.opencontainers.image.licenses=GPL-2.0 org.opencontainers.image.source=https://github.com/MariaDB/mariadb-docker org.opencontainers.image.vendor=MariaDB Community org.opencontainers.image.version=12.3.4 org.opencontainers.image.url=https://github.com/MariaDB/mariadb-docker
# Wed, 02 Dec 2026 05:16:38 GMT
ARG MARIADB_VERSION=1:12.3.4+maria~ubu2404
# Wed, 02 Dec 2026 05:16:38 GMT
ENV MARIADB_VERSION=1:12.3.4+maria~ubu2404
# Wed, 02 Dec 2026 05:16:38 GMT
ARG REPOSITORY=https://archive.mariadb.org/mariadb-12.3.4/repo/ubuntu/ noble main main/debug
# Wed, 02 Dec 2026 05:16:38 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8 MARIADB_VERSION=1:12.3.4+maria~ubu2404 REPOSITORY=https://archive.mariadb.org/mariadb-12.3.4/repo/ubuntu/ noble main main/debug
RUN set -e;	echo "deb ${REPOSITORY}" > /etc/apt/sources.list.d/mariadb.list; 	{ 		echo 'Package: *'; 		echo 'Pin: release o=MariaDB'; 		echo 'Pin-Priority: 999'; 	} > /etc/apt/preferences.d/mariadb # buildkit
# Wed, 02 Dec 2026 05:16:52 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8 MARIADB_VERSION=1:12.3.4+maria~ubu2404 REPOSITORY=https://archive.mariadb.org/mariadb-12.3.4/repo/ubuntu/ noble main main/debug
RUN set -ex; 	{ 		echo "mariadb-server" mysql-server/root_password password 'unused'; 		echo "mariadb-server" mysql-server/root_password_again password 'unused'; 	} | debconf-set-selections; 	apt-get update; 	mkdir -p /var/lib/mysql/mysql ; touch /var/lib/mysql/mysql/user.frm ; 	apt-get install -y --no-install-recommends mariadb-server-galera="$MARIADB_VERSION" mariadb-backup socat 	; 	rm -rf /var/lib/apt/lists/*; 	rm -rf /var/lib/mysql; 	mkdir -p /var/lib/mysql /run/mysqld; 	chown -R mysql:mysql /var/lib/mysql /run/mysqld; 	chmod 1777 /run/mysqld; 	find /etc/mysql/ -name '*.cnf' -print0 		| xargs -0 grep -lZE '^(bind-address|log|user\s)' 		| xargs -rt -0 sed -Ei 's/^(bind-address|log|user\s)/#&/'; 	printf "[mariadb]\nhost-cache-size=0\nskip-name-resolve\n" > /etc/mysql/mariadb.conf.d/05-skipcache.cnf; 	if [ -L /etc/mysql/my.cnf ]; then 		sed -i -e '/includedir/ {N;s/\(.*\)\n\(.*\)/\n\2\n\1/}' /etc/mysql/mariadb.cnf; 	fi # buildkit
# Wed, 02 Dec 2026 05:16:52 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 05:16:52 GMT
COPY healthcheck.sh /usr/local/bin/healthcheck.sh # buildkit
# Wed, 02 Dec 2026 05:16:52 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 05:16:52 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 05:16:52 GMT
EXPOSE map[3306/tcp:{}]
# Wed, 02 Dec 2026 05:16:52 GMT
CMD ["mariadbd"]
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2f3d9000525ffea57a4ededc29f7923fec646d4e2feceb4d329c3ed721eae194`  
		Last Modified: Wed, 02 Dec 2026 05:17:07 GMT  
		Size: 1.3 KB (1338 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2f832c13294e38f2be270c33d31a659a3cc27a511d4f4045cdeb258b4bab7909`  
		Last Modified: Wed, 02 Dec 2026 05:17:08 GMT  
		Size: 7.3 MB (7309107 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:824b7c61675bde009ed9b39c49b7cd0389a8a16b47fb70324f4b6804c3959eef`  
		Last Modified: Wed, 02 Dec 2026 05:17:07 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8769ac517236cbe12fb5b6160c7823485fc55516662ae378f964e6a9c8dc1fd4`  
		Last Modified: Wed, 02 Dec 2026 05:17:07 GMT  
		Size: 331.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c86544b8c9f5e5e3d21211037fbdf488316066a1e4bc7c52b58f083919441270`  
		Last Modified: Wed, 02 Dec 2026 05:17:10 GMT  
		Size: 69.5 MB (69504662 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:482771ba0953c49cdff9d28f5df6c4f94915a9b5fb931f301d22804f3743a50f`  
		Last Modified: Wed, 02 Dec 2026 05:17:08 GMT  
		Size: 4.2 KB (4215 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6f06ec99d69ef67b74fffee1dffc7c93fb28980d6b198cf0742726ecbd16c470`  
		Last Modified: Wed, 02 Dec 2026 05:17:08 GMT  
		Size: 8.5 KB (8488 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mariadb:lts-noble` - unknown; unknown

```console
$ docker pull mariadb@sha256:35ab7739256d52cf7ce7f58df7bc43116e2d8da66b014f31ca7fec7aa99e3c1b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4299684 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:673fe9e90ee54a77d78f9b93c475a24d4be54d97660e6ccb10f7d864400b92d8`

```dockerfile
```

-	Layers:
	-	`sha256:4582cd48c048ac108b9c91400bc60c045ddd59afaef1323dce0c75526382dff0`  
		Last Modified: Wed, 02 Dec 2026 05:17:07 GMT  
		Size: 4.3 MB (4268154 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6adfc9298ed53bf88b5e006b29599905b4a970796f606b6be6ffa3f4121b49fb`  
		Last Modified: Wed, 02 Dec 2026 05:17:07 GMT  
		Size: 31.5 KB (31530 bytes)  
		MIME: application/vnd.in-toto+json

### `mariadb:lts-noble` - linux; ppc64le

```console
$ docker pull mariadb@sha256:5930da63f3da801633c7b122d056f4a99d3c855851678783f85cd617852cc644
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **118.2 MB (118230070 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d8319b0cd536dba7aefbe18726ea9285f2de2b043edcd3455d82f5be6fd810e8`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mariadbd"]`

```dockerfile
# Mon, 23 Nov 2026 10:51:47 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:51:47 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:51:47 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:51:50 GMT
ADD file:919222065eeb9f17fc6f294aa5c8def031d5da8933592cf8349e405ab619f174 in / 
# Mon, 23 Nov 2026 10:51:51 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:46:07 GMT
RUN groupadd -r mysql && useradd -r -g mysql mysql --home-dir /var/lib/mysql && userdel --remove ubuntu # buildkit
# Wed, 02 Dec 2026 05:46:37 GMT
ENV GOSU_VERSION=1.20
# Wed, 02 Dec 2026 05:46:37 GMT
ARG GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8
# Wed, 02 Dec 2026 05:46:37 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8
RUN set -eux; 	apt-get update; 	DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends 		ca-certificates 		gpg 		gpgv 		libjemalloc2 		libtcmalloc-minimal4t64 		pwgen 		tzdata 		xz-utils 		zstd ; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get install -y --no-install-recommends 		dirmngr 		gpg-agent 		wget; 	rm -rf /var/lib/apt/lists/*; 	dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -q -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -q -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 	GNUPGHOME="$(mktemp -d)"; 	export GNUPGHOME; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$GPG_KEYS"; 	gpg --batch --export "$GPG_KEYS" > /etc/apt/trusted.gpg.d/mariadb.gpg; 	if command -v gpgconf >/dev/null; then 		gpgconf --kill all; 	fi; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] ||	apt-mark manual $savedAptMark >/dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 05:46:38 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 02 Dec 2026 05:46:38 GMT
ENV LANG=C.UTF-8
# Wed, 02 Dec 2026 05:46:38 GMT
LABEL org.opencontainers.image.authors=MariaDB Community org.opencontainers.image.title=MariaDB Database org.opencontainers.image.description=MariaDB Database for relational SQL org.opencontainers.image.documentation=https://hub.docker.com/_/mariadb/ org.opencontainers.image.base.name=docker.io/library/ubuntu:noble org.opencontainers.image.licenses=GPL-2.0 org.opencontainers.image.source=https://github.com/MariaDB/mariadb-docker org.opencontainers.image.vendor=MariaDB Community org.opencontainers.image.version=12.3.4 org.opencontainers.image.url=https://github.com/MariaDB/mariadb-docker
# Wed, 02 Dec 2026 05:46:38 GMT
ARG MARIADB_VERSION=1:12.3.4+maria~ubu2404
# Wed, 02 Dec 2026 05:46:38 GMT
ENV MARIADB_VERSION=1:12.3.4+maria~ubu2404
# Wed, 02 Dec 2026 05:46:38 GMT
ARG REPOSITORY=https://archive.mariadb.org/mariadb-12.3.4/repo/ubuntu/ noble main main/debug
# Wed, 02 Dec 2026 05:46:39 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8 MARIADB_VERSION=1:12.3.4+maria~ubu2404 REPOSITORY=https://archive.mariadb.org/mariadb-12.3.4/repo/ubuntu/ noble main main/debug
RUN set -e;	echo "deb ${REPOSITORY}" > /etc/apt/sources.list.d/mariadb.list; 	{ 		echo 'Package: *'; 		echo 'Pin: release o=MariaDB'; 		echo 'Pin-Priority: 999'; 	} > /etc/apt/preferences.d/mariadb # buildkit
# Wed, 02 Dec 2026 05:49:48 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8 MARIADB_VERSION=1:12.3.4+maria~ubu2404 REPOSITORY=https://archive.mariadb.org/mariadb-12.3.4/repo/ubuntu/ noble main main/debug
RUN set -ex; 	{ 		echo "mariadb-server" mysql-server/root_password password 'unused'; 		echo "mariadb-server" mysql-server/root_password_again password 'unused'; 	} | debconf-set-selections; 	apt-get update; 	mkdir -p /var/lib/mysql/mysql ; touch /var/lib/mysql/mysql/user.frm ; 	apt-get install -y --no-install-recommends mariadb-server-galera="$MARIADB_VERSION" mariadb-backup socat 	; 	rm -rf /var/lib/apt/lists/*; 	rm -rf /var/lib/mysql; 	mkdir -p /var/lib/mysql /run/mysqld; 	chown -R mysql:mysql /var/lib/mysql /run/mysqld; 	chmod 1777 /run/mysqld; 	find /etc/mysql/ -name '*.cnf' -print0 		| xargs -0 grep -lZE '^(bind-address|log|user\s)' 		| xargs -rt -0 sed -Ei 's/^(bind-address|log|user\s)/#&/'; 	printf "[mariadb]\nhost-cache-size=0\nskip-name-resolve\n" > /etc/mysql/mariadb.conf.d/05-skipcache.cnf; 	if [ -L /etc/mysql/my.cnf ]; then 		sed -i -e '/includedir/ {N;s/\(.*\)\n\(.*\)/\n\2\n\1/}' /etc/mysql/mariadb.cnf; 	fi # buildkit
# Wed, 02 Dec 2026 05:49:48 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 05:49:50 GMT
COPY healthcheck.sh /usr/local/bin/healthcheck.sh # buildkit
# Wed, 02 Dec 2026 05:49:52 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 05:49:52 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 05:49:52 GMT
EXPOSE map[3306/tcp:{}]
# Wed, 02 Dec 2026 05:49:52 GMT
CMD ["mariadbd"]
```

-	Layers:
	-	`sha256:6e570f26e207769606ea78a680e6edcd45ff3ba9a050b8de50890511ab46817a`  
		Last Modified: Mon, 23 Nov 2026 11:43:49 GMT  
		Size: 34.4 MB (34409785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9dae09e0c69bea4e45e36f29b5c71e139e2a14a9b8d5c65c8e18e65e52dc65a`  
		Last Modified: Wed, 02 Dec 2026 05:50:30 GMT  
		Size: 1.3 KB (1340 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48759237a40c19a3d5f3cde7e9158f32d6ca9f1cf74a2c3fef9d40bc3a8674cb`  
		Last Modified: Wed, 02 Dec 2026 05:50:30 GMT  
		Size: 8.6 MB (8556759 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5d820df90a6531f1b81702334472626a5f05b149fd2632728fc3038501236249`  
		Last Modified: Wed, 02 Dec 2026 05:50:30 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7eb7a03b1614dd0fb52a9b24aebd4d07395f06d1ccd251689427d6c828498a83`  
		Last Modified: Wed, 02 Dec 2026 05:50:30 GMT  
		Size: 333.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1cdedc0efa1ef69967ba9f5af2f26a5daf9907485e34eda7d9e8e85673f699be`  
		Last Modified: Wed, 02 Dec 2026 05:50:33 GMT  
		Size: 75.2 MB (75249028 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37026b57ba922115329c26f44c56c6951de4d37374d6806a7f20b7e461fe8aa8`  
		Last Modified: Wed, 02 Dec 2026 05:50:31 GMT  
		Size: 4.2 KB (4217 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:531070c7ba3b907bdb31a46732a46f60a053ca652b8f227689a6b8071e0daf28`  
		Last Modified: Wed, 02 Dec 2026 05:50:31 GMT  
		Size: 8.5 KB (8492 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mariadb:lts-noble` - unknown; unknown

```console
$ docker pull mariadb@sha256:85ccaadf3af854026f72af60614547fe835d04088fca7f7f8c89a3fdc90fa6e5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4300208 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:01fe5e4d0d8b8a8d7b0cb20dea13dd26c87792a91dec1322642f2051a01df06a`

```dockerfile
```

-	Layers:
	-	`sha256:d049f03dc3fed28926d1929c6bdb77977d95b274544f85b13b9bd8e7e84883e1`  
		Last Modified: Wed, 02 Dec 2026 05:50:30 GMT  
		Size: 4.3 MB (4268812 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8eaf046951473f10c26c6e3c5c0859fafca7879dd5d75626f3ff212fb104a2c7`  
		Last Modified: Wed, 02 Dec 2026 05:50:30 GMT  
		Size: 31.4 KB (31396 bytes)  
		MIME: application/vnd.in-toto+json

### `mariadb:lts-noble` - linux; s390x

```console
$ docker pull mariadb@sha256:c61041604300b42dc52a7dc4672b3cbcc3bd93be6c95a2c4b3a7031fd0837394
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **112.2 MB (112155815 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d992b2989cd7077bfe898f542e9669ad83d160ce901bac3136c2122909b2d4f4`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mariadbd"]`

```dockerfile
# Mon, 23 Nov 2026 10:51:25 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:51:25 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:51:25 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:51:26 GMT
ADD file:7f7afeaf9dcc91eb4ea279e527398d51b4ca403be49ee34714e4d5b3a2501b8e in / 
# Mon, 23 Nov 2026 10:51:26 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:16:49 GMT
RUN groupadd -r mysql && useradd -r -g mysql mysql --home-dir /var/lib/mysql && userdel --remove ubuntu # buildkit
# Wed, 02 Dec 2026 05:16:58 GMT
ENV GOSU_VERSION=1.20
# Wed, 02 Dec 2026 05:16:58 GMT
ARG GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8
# Wed, 02 Dec 2026 05:16:58 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8
RUN set -eux; 	apt-get update; 	DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends 		ca-certificates 		gpg 		gpgv 		libjemalloc2 		libtcmalloc-minimal4t64 		pwgen 		tzdata 		xz-utils 		zstd ; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get install -y --no-install-recommends 		dirmngr 		gpg-agent 		wget; 	rm -rf /var/lib/apt/lists/*; 	dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -q -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -q -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 	GNUPGHOME="$(mktemp -d)"; 	export GNUPGHOME; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$GPG_KEYS"; 	gpg --batch --export "$GPG_KEYS" > /etc/apt/trusted.gpg.d/mariadb.gpg; 	if command -v gpgconf >/dev/null; then 		gpgconf --kill all; 	fi; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] ||	apt-mark manual $savedAptMark >/dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 05:16:58 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 02 Dec 2026 05:16:58 GMT
ENV LANG=C.UTF-8
# Wed, 02 Dec 2026 05:16:58 GMT
LABEL org.opencontainers.image.authors=MariaDB Community org.opencontainers.image.title=MariaDB Database org.opencontainers.image.description=MariaDB Database for relational SQL org.opencontainers.image.documentation=https://hub.docker.com/_/mariadb/ org.opencontainers.image.base.name=docker.io/library/ubuntu:noble org.opencontainers.image.licenses=GPL-2.0 org.opencontainers.image.source=https://github.com/MariaDB/mariadb-docker org.opencontainers.image.vendor=MariaDB Community org.opencontainers.image.version=12.3.4 org.opencontainers.image.url=https://github.com/MariaDB/mariadb-docker
# Wed, 02 Dec 2026 05:16:58 GMT
ARG MARIADB_VERSION=1:12.3.4+maria~ubu2404
# Wed, 02 Dec 2026 05:16:58 GMT
ENV MARIADB_VERSION=1:12.3.4+maria~ubu2404
# Wed, 02 Dec 2026 05:16:58 GMT
ARG REPOSITORY=https://archive.mariadb.org/mariadb-12.3.4/repo/ubuntu/ noble main main/debug
# Wed, 02 Dec 2026 05:16:58 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8 MARIADB_VERSION=1:12.3.4+maria~ubu2404 REPOSITORY=https://archive.mariadb.org/mariadb-12.3.4/repo/ubuntu/ noble main main/debug
RUN set -e;	echo "deb ${REPOSITORY}" > /etc/apt/sources.list.d/mariadb.list; 	{ 		echo 'Package: *'; 		echo 'Pin: release o=MariaDB'; 		echo 'Pin-Priority: 999'; 	} > /etc/apt/preferences.d/mariadb # buildkit
# Wed, 02 Dec 2026 05:17:08 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8 MARIADB_VERSION=1:12.3.4+maria~ubu2404 REPOSITORY=https://archive.mariadb.org/mariadb-12.3.4/repo/ubuntu/ noble main main/debug
RUN set -ex; 	{ 		echo "mariadb-server" mysql-server/root_password password 'unused'; 		echo "mariadb-server" mysql-server/root_password_again password 'unused'; 	} | debconf-set-selections; 	apt-get update; 	mkdir -p /var/lib/mysql/mysql ; touch /var/lib/mysql/mysql/user.frm ; 	apt-get install -y --no-install-recommends mariadb-server-galera="$MARIADB_VERSION" mariadb-backup socat 	; 	rm -rf /var/lib/apt/lists/*; 	rm -rf /var/lib/mysql; 	mkdir -p /var/lib/mysql /run/mysqld; 	chown -R mysql:mysql /var/lib/mysql /run/mysqld; 	chmod 1777 /run/mysqld; 	find /etc/mysql/ -name '*.cnf' -print0 		| xargs -0 grep -lZE '^(bind-address|log|user\s)' 		| xargs -rt -0 sed -Ei 's/^(bind-address|log|user\s)/#&/'; 	printf "[mariadb]\nhost-cache-size=0\nskip-name-resolve\n" > /etc/mysql/mariadb.conf.d/05-skipcache.cnf; 	if [ -L /etc/mysql/my.cnf ]; then 		sed -i -e '/includedir/ {N;s/\(.*\)\n\(.*\)/\n\2\n\1/}' /etc/mysql/mariadb.cnf; 	fi # buildkit
# Wed, 02 Dec 2026 05:17:08 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 05:17:08 GMT
COPY healthcheck.sh /usr/local/bin/healthcheck.sh # buildkit
# Wed, 02 Dec 2026 05:17:08 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 05:17:08 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 05:17:08 GMT
EXPOSE map[3306/tcp:{}]
# Wed, 02 Dec 2026 05:17:08 GMT
CMD ["mariadbd"]
```

-	Layers:
	-	`sha256:1a4b1bfe97fe99ce992fe834545cb274caa10d85cb337ad66064ba6ea85ea565`  
		Last Modified: Mon, 23 Nov 2026 11:44:04 GMT  
		Size: 30.0 MB (29969368 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a2c999a6fc5fda9d5e96b10a572edb009f06eaf939de2369ba4064464014be6`  
		Last Modified: Wed, 02 Dec 2026 05:17:29 GMT  
		Size: 1.3 KB (1348 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ce2998d125beec0d14b1e1528366dc2e28d02256f11e3b4ac224e6b5c1f57b8`  
		Last Modified: Wed, 02 Dec 2026 05:17:29 GMT  
		Size: 7.5 MB (7486509 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1848c3290321335df50c8fb06037bf439fe0b08276d58dea1e6fdc22676e9023`  
		Last Modified: Wed, 02 Dec 2026 05:17:29 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:544b4ba7b2d24635730f917274a619aa8533478b96746c532399a29964f408a4`  
		Last Modified: Wed, 02 Dec 2026 05:17:29 GMT  
		Size: 331.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:80aeee98d954518e13b9304bd98f3e782b93977c76c7ecf1284013cba4d2744a`  
		Last Modified: Wed, 02 Dec 2026 05:17:31 GMT  
		Size: 74.7 MB (74685438 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e279595620d10f0f0d24443898a5c7da36e7a5d8a089d2f2de1f99a98ebc9d8d`  
		Last Modified: Wed, 02 Dec 2026 05:17:30 GMT  
		Size: 4.2 KB (4215 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:849244f32ac2fbf163e4bfd39dce71b08da2a94970732f3ea21733831a862c06`  
		Last Modified: Wed, 02 Dec 2026 05:17:30 GMT  
		Size: 8.5 KB (8490 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mariadb:lts-noble` - unknown; unknown

```console
$ docker pull mariadb@sha256:39a0bc5fabe304bc12c1af8d656fd492b93d555a42fc7de461ec50e8395f36f5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4293915 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bd62ed5bfc38d2f1e679d5474612d5e21be74da298d5f23b110c703b3819bfd3`

```dockerfile
```

-	Layers:
	-	`sha256:d577f672b07414b1767567c486d788ee8d73096e5b98c899e350027370a8596b`  
		Last Modified: Wed, 02 Dec 2026 05:17:29 GMT  
		Size: 4.3 MB (4262596 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:12dda732d29a7f7d262e6f2ccbd2d0875f794b12c3107995a16e9f0f16a7cd3c`  
		Last Modified: Wed, 02 Dec 2026 05:17:29 GMT  
		Size: 31.3 KB (31319 bytes)  
		MIME: application/vnd.in-toto+json
