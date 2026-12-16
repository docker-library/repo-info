## `mariadb:11-noble`

```console
$ docker pull mariadb@sha256:2b25eed044d8a905fc485627cd479a424b44561ae5f5a39b63cc3e89edbb20d8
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

### `mariadb:11-noble` - linux; amd64

```console
$ docker pull mariadb@sha256:8ae188b3e7aef0a748fdaa35dbb6274e3c5ebbc0b21a33aca97077f8d52143a5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **104.2 MB (104218337 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d62ac7fc00f251800b5db06b14e87357495302561e45ab2b8f737484900a4550`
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
# Wed, 16 Dec 2026 02:44:54 GMT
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
LABEL org.opencontainers.image.authors=MariaDB Community org.opencontainers.image.title=MariaDB Database org.opencontainers.image.description=MariaDB Database for relational SQL org.opencontainers.image.documentation=https://hub.docker.com/_/mariadb/ org.opencontainers.image.base.name=docker.io/library/ubuntu:noble org.opencontainers.image.licenses=GPL-2.0 org.opencontainers.image.source=https://github.com/MariaDB/mariadb-docker org.opencontainers.image.vendor=MariaDB Community org.opencontainers.image.version=11.8.10 org.opencontainers.image.url=https://github.com/MariaDB/mariadb-docker
# Wed, 16 Dec 2026 02:45:08 GMT
ARG MARIADB_VERSION=1:11.8.10+maria~ubu2404
# Wed, 16 Dec 2026 02:45:08 GMT
ENV MARIADB_VERSION=1:11.8.10+maria~ubu2404
# Wed, 16 Dec 2026 02:45:08 GMT
ARG REPOSITORY=https://archive.mariadb.org/mariadb-11.8.10/repo/ubuntu/ noble main main/debug
# Wed, 16 Dec 2026 02:45:08 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8 MARIADB_VERSION=1:11.8.10+maria~ubu2404 REPOSITORY=https://archive.mariadb.org/mariadb-11.8.10/repo/ubuntu/ noble main main/debug
RUN set -e;	echo "deb ${REPOSITORY}" > /etc/apt/sources.list.d/mariadb.list; 	{ 		echo 'Package: *'; 		echo 'Pin: release o=MariaDB'; 		echo 'Pin-Priority: 999'; 	} > /etc/apt/preferences.d/mariadb # buildkit
# Wed, 16 Dec 2026 02:45:26 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8 MARIADB_VERSION=1:11.8.10+maria~ubu2404 REPOSITORY=https://archive.mariadb.org/mariadb-11.8.10/repo/ubuntu/ noble main main/debug
RUN set -ex; 	{ 		echo "mariadb-server" mysql-server/root_password password 'unused'; 		echo "mariadb-server" mysql-server/root_password_again password 'unused'; 	} | debconf-set-selections; 	apt-get update; 	mkdir -p /var/lib/mysql/mysql ; touch /var/lib/mysql/mysql/user.frm ; 	apt-get install -y --no-install-recommends mariadb-server="$MARIADB_VERSION" mariadb-backup socat 	; 	rm -rf /var/lib/apt/lists/*; 	rm -rf /var/lib/mysql; 	mkdir -p /var/lib/mysql /run/mysqld; 	chown -R mysql:mysql /var/lib/mysql /run/mysqld; 	chmod 1777 /run/mysqld; 	find /etc/mysql/ -name '*.cnf' -print0 		| xargs -0 grep -lZE '^(bind-address|log|user\s)' 		| xargs -rt -0 sed -Ei 's/^(bind-address|log|user\s)/#&/'; 	printf "[mariadb]\nhost-cache-size=0\nskip-name-resolve\n" > /etc/mysql/mariadb.conf.d/05-skipcache.cnf; 	if [ -L /etc/mysql/my.cnf ]; then 		sed -i -e '/includedir/ {N;s/\(.*\)\n\(.*\)/\n\2\n\1/}' /etc/mysql/mariadb.cnf; 	fi # buildkit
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
	-	`sha256:b686b43e7f2a83207d3ff928f7d7bc356338b39e1afb90a2fe9d38739ee238ce`  
		Last Modified: Wed, 16 Dec 2026 02:45:43 GMT  
		Size: 1.3 KB (1338 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7bf89b66d1267eba445dd3240ced2d20dbb2d3ae1423102229f9c16f7e8bac36`  
		Last Modified: Wed, 16 Dec 2026 02:45:43 GMT  
		Size: 5.2 MB (5232678 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:127a832af67f0c5e716e10c97d67137d995e37b3e6c07d1a2a7da30679cd3873`  
		Last Modified: Wed, 16 Dec 2026 02:45:42 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ba0f81391045e631e455d4a6ee32cb307168f258d74b5c23e034f14d2c7a1ad`  
		Last Modified: Wed, 16 Dec 2026 02:45:43 GMT  
		Size: 333.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7e9622735ad3f2cf6b88b4dafa0893479f57dacf27d59cef2dbed252fa98e336`  
		Last Modified: Wed, 16 Dec 2026 02:45:45 GMT  
		Size: 69.2 MB (69175336 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d8188d58f580096362f0e116e25cdf7b54cb0ff99cdc5a753c21f58fe01147ba`  
		Last Modified: Wed, 16 Dec 2026 02:45:44 GMT  
		Size: 4.2 KB (4217 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5cab4543461456d8d116862714988e347e501cf67aaa59ab1b22385a2e5cf36a`  
		Last Modified: Wed, 16 Dec 2026 02:45:44 GMT  
		Size: 8.5 KB (8494 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mariadb:11-noble` - unknown; unknown

```console
$ docker pull mariadb@sha256:5d4a7840d222900839bff341ce9aca99f8d14883782de99c56c131f3ba0f411d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4313490 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:370d4cfe03f1ffdd8931ec2c79576a6409445c8a0b7dff3727181840527c984b`

```dockerfile
```

-	Layers:
	-	`sha256:6de3d33ae8694cfc93d182cca9447b95b0262ee2120e9d819e6a2bc448b3d83b`  
		Last Modified: Wed, 16 Dec 2026 02:45:43 GMT  
		Size: 4.3 MB (4282777 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:90a6814b199c00015ba8757a7f5dc7b3e013fe16010071a639fc83c76e17ef8f`  
		Last Modified: Wed, 16 Dec 2026 02:45:43 GMT  
		Size: 30.7 KB (30713 bytes)  
		MIME: application/vnd.in-toto+json

### `mariadb:11-noble` - linux; arm64 variant v8

```console
$ docker pull mariadb@sha256:0ad47d14fbe528d07a77a1f46b0aeb5400bf14f160982b25c3eb08a98eaae351
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **102.3 MB (102336990 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:62d42ac4884972da6934b96c5e106849f39ce141df1bdbf1b7fb594343d733f8`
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
# Wed, 16 Dec 2026 02:46:14 GMT
RUN groupadd -r mysql && useradd -r -g mysql mysql --home-dir /var/lib/mysql && userdel --remove ubuntu # buildkit
# Wed, 16 Dec 2026 02:46:27 GMT
ENV GOSU_VERSION=1.20
# Wed, 16 Dec 2026 02:46:27 GMT
ARG GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8
# Wed, 16 Dec 2026 02:46:27 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8
RUN set -eux; 	apt-get update; 	DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends 		ca-certificates 		gpg 		gpgv 		libjemalloc2 		libtcmalloc-minimal4t64 		pwgen 		tzdata 		xz-utils 		zstd ; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get install -y --no-install-recommends 		dirmngr 		gpg-agent 		wget; 	rm -rf /var/lib/apt/lists/*; 	dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -q -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -q -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 	GNUPGHOME="$(mktemp -d)"; 	export GNUPGHOME; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$GPG_KEYS"; 	gpg --batch --export "$GPG_KEYS" > /etc/apt/trusted.gpg.d/mariadb.gpg; 	if command -v gpgconf >/dev/null; then 		gpgconf --kill all; 	fi; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] ||	apt-mark manual $savedAptMark >/dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 16 Dec 2026 02:46:27 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:46:27 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 02:46:27 GMT
LABEL org.opencontainers.image.authors=MariaDB Community org.opencontainers.image.title=MariaDB Database org.opencontainers.image.description=MariaDB Database for relational SQL org.opencontainers.image.documentation=https://hub.docker.com/_/mariadb/ org.opencontainers.image.base.name=docker.io/library/ubuntu:noble org.opencontainers.image.licenses=GPL-2.0 org.opencontainers.image.source=https://github.com/MariaDB/mariadb-docker org.opencontainers.image.vendor=MariaDB Community org.opencontainers.image.version=11.8.10 org.opencontainers.image.url=https://github.com/MariaDB/mariadb-docker
# Wed, 16 Dec 2026 02:46:27 GMT
ARG MARIADB_VERSION=1:11.8.10+maria~ubu2404
# Wed, 16 Dec 2026 02:46:27 GMT
ENV MARIADB_VERSION=1:11.8.10+maria~ubu2404
# Wed, 16 Dec 2026 02:46:27 GMT
ARG REPOSITORY=https://archive.mariadb.org/mariadb-11.8.10/repo/ubuntu/ noble main main/debug
# Wed, 16 Dec 2026 02:46:27 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8 MARIADB_VERSION=1:11.8.10+maria~ubu2404 REPOSITORY=https://archive.mariadb.org/mariadb-11.8.10/repo/ubuntu/ noble main main/debug
RUN set -e;	echo "deb ${REPOSITORY}" > /etc/apt/sources.list.d/mariadb.list; 	{ 		echo 'Package: *'; 		echo 'Pin: release o=MariaDB'; 		echo 'Pin-Priority: 999'; 	} > /etc/apt/preferences.d/mariadb # buildkit
# Wed, 16 Dec 2026 02:46:42 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8 MARIADB_VERSION=1:11.8.10+maria~ubu2404 REPOSITORY=https://archive.mariadb.org/mariadb-11.8.10/repo/ubuntu/ noble main main/debug
RUN set -ex; 	{ 		echo "mariadb-server" mysql-server/root_password password 'unused'; 		echo "mariadb-server" mysql-server/root_password_again password 'unused'; 	} | debconf-set-selections; 	apt-get update; 	mkdir -p /var/lib/mysql/mysql ; touch /var/lib/mysql/mysql/user.frm ; 	apt-get install -y --no-install-recommends mariadb-server="$MARIADB_VERSION" mariadb-backup socat 	; 	rm -rf /var/lib/apt/lists/*; 	rm -rf /var/lib/mysql; 	mkdir -p /var/lib/mysql /run/mysqld; 	chown -R mysql:mysql /var/lib/mysql /run/mysqld; 	chmod 1777 /run/mysqld; 	find /etc/mysql/ -name '*.cnf' -print0 		| xargs -0 grep -lZE '^(bind-address|log|user\s)' 		| xargs -rt -0 sed -Ei 's/^(bind-address|log|user\s)/#&/'; 	printf "[mariadb]\nhost-cache-size=0\nskip-name-resolve\n" > /etc/mysql/mariadb.conf.d/05-skipcache.cnf; 	if [ -L /etc/mysql/my.cnf ]; then 		sed -i -e '/includedir/ {N;s/\(.*\)\n\(.*\)/\n\2\n\1/}' /etc/mysql/mariadb.cnf; 	fi # buildkit
# Wed, 16 Dec 2026 02:46:42 GMT
VOLUME [/var/lib/mysql]
# Wed, 16 Dec 2026 02:46:42 GMT
COPY healthcheck.sh /usr/local/bin/healthcheck.sh # buildkit
# Wed, 16 Dec 2026 02:46:42 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 02:46:42 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:46:42 GMT
EXPOSE map[3306/tcp:{}]
# Wed, 16 Dec 2026 02:46:42 GMT
CMD ["mariadbd"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fb5809f20be6d4410e5ed1e654d0f6d245b792c1fdc739adc5676788b34f131d`  
		Last Modified: Wed, 16 Dec 2026 02:47:01 GMT  
		Size: 1.3 KB (1339 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7897d4eaa75a4527eddeb7c12e4382aaae07fe5f2ac046c73bbeff9d19616db9`  
		Last Modified: Wed, 16 Dec 2026 02:47:01 GMT  
		Size: 5.0 MB (5042176 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7d3c4e7ef5644342b57ab762c024d4c2e09b5dadaf06a7d4096006d762223156`  
		Last Modified: Wed, 16 Dec 2026 02:47:01 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6cbe49dbe5b8bc2deda93c362de9bbd71845cacbd67e57688daae861e8064b1a`  
		Last Modified: Wed, 16 Dec 2026 02:47:01 GMT  
		Size: 333.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:51618b77ec8e9efd28267bcf527f84a29f5e5fe694ab3c35de65e58e3f11eeed`  
		Last Modified: Wed, 16 Dec 2026 02:47:04 GMT  
		Size: 68.3 MB (68312597 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9dc3cefcd02eace19a84e813993251307274ad3bb99b245558dc05c4102c42d7`  
		Last Modified: Wed, 16 Dec 2026 02:47:02 GMT  
		Size: 4.2 KB (4218 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9178c820e63931c3da52d54f8888dee00ef0041651bf8083cc8e3ee23cf19cc3`  
		Last Modified: Wed, 16 Dec 2026 02:47:02 GMT  
		Size: 8.5 KB (8495 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mariadb:11-noble` - unknown; unknown

```console
$ docker pull mariadb@sha256:952b5548ebfeba99faa5a883ceccfe992d7b027c75c5bb24d45aa04967fff791
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4320931 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e45da22a1e019aa2687f30688d2df5cde3226929222bebfa7095fabade0e7bfc`

```dockerfile
```

-	Layers:
	-	`sha256:9a02cf54626b5fdd4217f4e6dfddb1d4363cedf71f623b4fb50bf90ae215b400`  
		Last Modified: Wed, 16 Dec 2026 02:47:01 GMT  
		Size: 4.3 MB (4290030 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1067597f5e1ec4bab49f9b8d55e634940bd69820058dba08e0b8ec11a3940b7a`  
		Last Modified: Wed, 16 Dec 2026 02:47:01 GMT  
		Size: 30.9 KB (30901 bytes)  
		MIME: application/vnd.in-toto+json

### `mariadb:11-noble` - linux; ppc64le

```console
$ docker pull mariadb@sha256:c06d23106139976e69bfce6064a0a825593b5815da905dc22d455cdea4fb117b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **116.8 MB (116758907 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:78b4ff69e587a58383a0f392b4e900281d61faf76348ec65637b7483fe4ec5ff`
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
LABEL org.opencontainers.image.authors=MariaDB Community org.opencontainers.image.title=MariaDB Database org.opencontainers.image.description=MariaDB Database for relational SQL org.opencontainers.image.documentation=https://hub.docker.com/_/mariadb/ org.opencontainers.image.base.name=docker.io/library/ubuntu:noble org.opencontainers.image.licenses=GPL-2.0 org.opencontainers.image.source=https://github.com/MariaDB/mariadb-docker org.opencontainers.image.vendor=MariaDB Community org.opencontainers.image.version=11.8.10 org.opencontainers.image.url=https://github.com/MariaDB/mariadb-docker
# Wed, 16 Dec 2026 04:49:44 GMT
ARG MARIADB_VERSION=1:11.8.10+maria~ubu2404
# Wed, 16 Dec 2026 04:49:44 GMT
ENV MARIADB_VERSION=1:11.8.10+maria~ubu2404
# Wed, 16 Dec 2026 04:49:44 GMT
ARG REPOSITORY=https://archive.mariadb.org/mariadb-11.8.10/repo/ubuntu/ noble main main/debug
# Wed, 16 Dec 2026 04:51:03 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8 MARIADB_VERSION=1:11.8.10+maria~ubu2404 REPOSITORY=https://archive.mariadb.org/mariadb-11.8.10/repo/ubuntu/ noble main main/debug
RUN set -e;	echo "deb ${REPOSITORY}" > /etc/apt/sources.list.d/mariadb.list; 	{ 		echo 'Package: *'; 		echo 'Pin: release o=MariaDB'; 		echo 'Pin-Priority: 999'; 	} > /etc/apt/preferences.d/mariadb # buildkit
# Wed, 16 Dec 2026 04:51:36 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8 MARIADB_VERSION=1:11.8.10+maria~ubu2404 REPOSITORY=https://archive.mariadb.org/mariadb-11.8.10/repo/ubuntu/ noble main main/debug
RUN set -ex; 	{ 		echo "mariadb-server" mysql-server/root_password password 'unused'; 		echo "mariadb-server" mysql-server/root_password_again password 'unused'; 	} | debconf-set-selections; 	apt-get update; 	mkdir -p /var/lib/mysql/mysql ; touch /var/lib/mysql/mysql/user.frm ; 	apt-get install -y --no-install-recommends mariadb-server="$MARIADB_VERSION" mariadb-backup socat 	; 	rm -rf /var/lib/apt/lists/*; 	rm -rf /var/lib/mysql; 	mkdir -p /var/lib/mysql /run/mysqld; 	chown -R mysql:mysql /var/lib/mysql /run/mysqld; 	chmod 1777 /run/mysqld; 	find /etc/mysql/ -name '*.cnf' -print0 		| xargs -0 grep -lZE '^(bind-address|log|user\s)' 		| xargs -rt -0 sed -Ei 's/^(bind-address|log|user\s)/#&/'; 	printf "[mariadb]\nhost-cache-size=0\nskip-name-resolve\n" > /etc/mysql/mariadb.conf.d/05-skipcache.cnf; 	if [ -L /etc/mysql/my.cnf ]; then 		sed -i -e '/includedir/ {N;s/\(.*\)\n\(.*\)/\n\2\n\1/}' /etc/mysql/mariadb.cnf; 	fi # buildkit
# Wed, 16 Dec 2026 04:51:36 GMT
VOLUME [/var/lib/mysql]
# Wed, 16 Dec 2026 04:51:37 GMT
COPY healthcheck.sh /usr/local/bin/healthcheck.sh # buildkit
# Wed, 16 Dec 2026 04:51:37 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 04:51:37 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 04:51:37 GMT
EXPOSE map[3306/tcp:{}]
# Wed, 16 Dec 2026 04:51:37 GMT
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
	-	`sha256:8f3402130e8e2b189ec9701acec3a9f0e86dcb9501ee5873da93dbbb21ef89b7`  
		Last Modified: Wed, 16 Dec 2026 04:52:16 GMT  
		Size: 336.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8323de46140e30554e24949af74d48e5c18bd9f3dbd148c8cf92ae15ef1ad248`  
		Last Modified: Wed, 16 Dec 2026 04:52:19 GMT  
		Size: 76.5 MB (76463472 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:12d48d8b11bf1a14dae68bc595e57d3c074b8d4d604f0e324a4ef576f084fd51`  
		Last Modified: Wed, 16 Dec 2026 04:52:16 GMT  
		Size: 4.2 KB (4217 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e8cb0f8a00f6bfd2eeac4293f28b3be8ad1670a8b45d4e2d96ac50ea1d62021`  
		Last Modified: Wed, 16 Dec 2026 04:52:16 GMT  
		Size: 8.5 KB (8495 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mariadb:11-noble` - unknown; unknown

```console
$ docker pull mariadb@sha256:72cc6a6afe7f49d3031687c2635c510c91ad5631068eed1e68d8a29af3b79f88
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4321477 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ad7580fbce612de0e6ff6a1ac146fc394e50c8d6ffc4ec0a1ef9953411ffc773`

```dockerfile
```

-	Layers:
	-	`sha256:0436ee8fd8d9b77ccb526e272d9a3d35da14dd734890c39ce6134365f2d958b0`  
		Last Modified: Wed, 16 Dec 2026 04:52:16 GMT  
		Size: 4.3 MB (4290700 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bd3876151cd2d7f5c6a78cdbee9a2c794f1a438f4885b85f075aefaec79fd2ed`  
		Last Modified: Wed, 16 Dec 2026 04:52:16 GMT  
		Size: 30.8 KB (30777 bytes)  
		MIME: application/vnd.in-toto+json

### `mariadb:11-noble` - linux; s390x

```console
$ docker pull mariadb@sha256:0000fcf02c1b6757c14bfc81e97557afe8e70954eb6897710ce9d05e0eb022f7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **111.1 MB (111134280 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e6783194624db1cd1180659af64bf24e381822000828ad942cc95944eccf3e02`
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
# Wed, 16 Dec 2026 04:17:55 GMT
RUN groupadd -r mysql && useradd -r -g mysql mysql --home-dir /var/lib/mysql && userdel --remove ubuntu # buildkit
# Wed, 16 Dec 2026 04:18:05 GMT
ENV GOSU_VERSION=1.20
# Wed, 16 Dec 2026 04:18:05 GMT
ARG GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8
# Wed, 16 Dec 2026 04:18:05 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8
RUN set -eux; 	apt-get update; 	DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends 		ca-certificates 		gpg 		gpgv 		libjemalloc2 		libtcmalloc-minimal4t64 		pwgen 		tzdata 		xz-utils 		zstd ; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get install -y --no-install-recommends 		dirmngr 		gpg-agent 		wget; 	rm -rf /var/lib/apt/lists/*; 	dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -q -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -q -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 	GNUPGHOME="$(mktemp -d)"; 	export GNUPGHOME; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$GPG_KEYS"; 	gpg --batch --export "$GPG_KEYS" > /etc/apt/trusted.gpg.d/mariadb.gpg; 	if command -v gpgconf >/dev/null; then 		gpgconf --kill all; 	fi; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] ||	apt-mark manual $savedAptMark >/dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 16 Dec 2026 04:18:05 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 04:18:05 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 04:18:05 GMT
LABEL org.opencontainers.image.authors=MariaDB Community org.opencontainers.image.title=MariaDB Database org.opencontainers.image.description=MariaDB Database for relational SQL org.opencontainers.image.documentation=https://hub.docker.com/_/mariadb/ org.opencontainers.image.base.name=docker.io/library/ubuntu:noble org.opencontainers.image.licenses=GPL-2.0 org.opencontainers.image.source=https://github.com/MariaDB/mariadb-docker org.opencontainers.image.vendor=MariaDB Community org.opencontainers.image.version=11.8.10 org.opencontainers.image.url=https://github.com/MariaDB/mariadb-docker
# Wed, 16 Dec 2026 04:18:05 GMT
ARG MARIADB_VERSION=1:11.8.10+maria~ubu2404
# Wed, 16 Dec 2026 04:18:05 GMT
ENV MARIADB_VERSION=1:11.8.10+maria~ubu2404
# Wed, 16 Dec 2026 04:18:05 GMT
ARG REPOSITORY=https://archive.mariadb.org/mariadb-11.8.10/repo/ubuntu/ noble main main/debug
# Wed, 16 Dec 2026 04:18:05 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8 MARIADB_VERSION=1:11.8.10+maria~ubu2404 REPOSITORY=https://archive.mariadb.org/mariadb-11.8.10/repo/ubuntu/ noble main main/debug
RUN set -e;	echo "deb ${REPOSITORY}" > /etc/apt/sources.list.d/mariadb.list; 	{ 		echo 'Package: *'; 		echo 'Pin: release o=MariaDB'; 		echo 'Pin-Priority: 999'; 	} > /etc/apt/preferences.d/mariadb # buildkit
# Wed, 16 Dec 2026 04:18:21 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8 MARIADB_VERSION=1:11.8.10+maria~ubu2404 REPOSITORY=https://archive.mariadb.org/mariadb-11.8.10/repo/ubuntu/ noble main main/debug
RUN set -ex; 	{ 		echo "mariadb-server" mysql-server/root_password password 'unused'; 		echo "mariadb-server" mysql-server/root_password_again password 'unused'; 	} | debconf-set-selections; 	apt-get update; 	mkdir -p /var/lib/mysql/mysql ; touch /var/lib/mysql/mysql/user.frm ; 	apt-get install -y --no-install-recommends mariadb-server="$MARIADB_VERSION" mariadb-backup socat 	; 	rm -rf /var/lib/apt/lists/*; 	rm -rf /var/lib/mysql; 	mkdir -p /var/lib/mysql /run/mysqld; 	chown -R mysql:mysql /var/lib/mysql /run/mysqld; 	chmod 1777 /run/mysqld; 	find /etc/mysql/ -name '*.cnf' -print0 		| xargs -0 grep -lZE '^(bind-address|log|user\s)' 		| xargs -rt -0 sed -Ei 's/^(bind-address|log|user\s)/#&/'; 	printf "[mariadb]\nhost-cache-size=0\nskip-name-resolve\n" > /etc/mysql/mariadb.conf.d/05-skipcache.cnf; 	if [ -L /etc/mysql/my.cnf ]; then 		sed -i -e '/includedir/ {N;s/\(.*\)\n\(.*\)/\n\2\n\1/}' /etc/mysql/mariadb.cnf; 	fi # buildkit
# Wed, 16 Dec 2026 04:18:21 GMT
VOLUME [/var/lib/mysql]
# Wed, 16 Dec 2026 04:18:21 GMT
COPY healthcheck.sh /usr/local/bin/healthcheck.sh # buildkit
# Wed, 16 Dec 2026 04:18:21 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 04:18:21 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 04:18:21 GMT
EXPOSE map[3306/tcp:{}]
# Wed, 16 Dec 2026 04:18:21 GMT
CMD ["mariadbd"]
```

-	Layers:
	-	`sha256:1e5924416e3d6418aa61b94586232b9243ecd0ea7be131e393a40da32712ed66`  
		Last Modified: Mon, 14 Dec 2026 22:16:31 GMT  
		Size: 30.0 MB (29977171 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:83dd0f27c8c60f231f0b2c548166109568cb824f2a787c7eb192ec5b31cfa809`  
		Last Modified: Wed, 16 Dec 2026 04:18:47 GMT  
		Size: 1.3 KB (1335 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ff1a923b769d4f7cba17c02ec7cc1ed9975f2a440838946046726e9f9dcd11b`  
		Last Modified: Wed, 16 Dec 2026 04:18:47 GMT  
		Size: 5.4 MB (5387956 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:537be3e746602eb1102cdaecf1055bc2dd8438173e264bd7fda13a3a6f4e7f73`  
		Last Modified: Wed, 16 Dec 2026 04:18:47 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79a7b0626edebb4fea3ee6c54f127927f150622565149e6c6f244dedb3b1cd9b`  
		Last Modified: Wed, 16 Dec 2026 04:18:47 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:973bf7762df1fb0948519962a9f0ff35008bc9754495f372254c32348f1ef766`  
		Last Modified: Wed, 16 Dec 2026 04:18:49 GMT  
		Size: 75.8 MB (75754658 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:feb6911858e1a635fcaf3cdc67855577243f2410c2b0a70d6d14b135819e0fe4`  
		Last Modified: Wed, 16 Dec 2026 04:18:48 GMT  
		Size: 4.2 KB (4216 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eb16de7a656226214dbf6e54a3778bd1f61316f425fb3443a8bdacc183754085`  
		Last Modified: Wed, 16 Dec 2026 04:18:48 GMT  
		Size: 8.5 KB (8494 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mariadb:11-noble` - unknown; unknown

```console
$ docker pull mariadb@sha256:05fa28364ede350f3bf2a905212ee83e53777039ebfd3aedccdc9177bee9b16d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4315208 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5b9cad4b856cf2306df86a2ca83d808131da518907341aa593e02cf96d51edee`

```dockerfile
```

-	Layers:
	-	`sha256:a78089978791865129999ce714b590ed39c63a3857e8f7d7a51f0d5862a509f8`  
		Last Modified: Wed, 16 Dec 2026 04:18:47 GMT  
		Size: 4.3 MB (4284496 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e300e5c51e31f9e0ef8093629cbe4cc0a34e52bd15c15ae757f7b52ffb306569`  
		Last Modified: Wed, 16 Dec 2026 04:18:47 GMT  
		Size: 30.7 KB (30712 bytes)  
		MIME: application/vnd.in-toto+json
