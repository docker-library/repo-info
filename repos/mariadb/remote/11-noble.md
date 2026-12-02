## `mariadb:11-noble`

```console
$ docker pull mariadb@sha256:f9c8e1499321d4fef75cd16828bfa6e64a108710ab50c27a27e27812f22afc24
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
$ docker pull mariadb@sha256:18a884978dccdcf201eafc7a38d0ca86fec6d37000abf68da951337e1abb4529
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **106.6 MB (106623900 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d7d3f42ec59a7c3650c2037ffa4989c16c7f75790b4fd6ed47f76e407bab801d`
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
# Wed, 02 Dec 2026 05:16:49 GMT
RUN groupadd -r mysql && useradd -r -g mysql mysql --home-dir /var/lib/mysql && userdel --remove ubuntu # buildkit
# Wed, 02 Dec 2026 05:17:01 GMT
ENV GOSU_VERSION=1.20
# Wed, 02 Dec 2026 05:17:01 GMT
ARG GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8
# Wed, 02 Dec 2026 05:17:01 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8
RUN set -eux; 	apt-get update; 	DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends 		ca-certificates 		gpg 		gpgv 		libjemalloc2 		libtcmalloc-minimal4t64 		pwgen 		tzdata 		xz-utils 		zstd ; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get install -y --no-install-recommends 		dirmngr 		gpg-agent 		wget; 	rm -rf /var/lib/apt/lists/*; 	dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -q -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -q -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 	GNUPGHOME="$(mktemp -d)"; 	export GNUPGHOME; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$GPG_KEYS"; 	gpg --batch --export "$GPG_KEYS" > /etc/apt/trusted.gpg.d/mariadb.gpg; 	if command -v gpgconf >/dev/null; then 		gpgconf --kill all; 	fi; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] ||	apt-mark manual $savedAptMark >/dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 05:17:01 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 02 Dec 2026 05:17:01 GMT
ENV LANG=C.UTF-8
# Wed, 02 Dec 2026 05:17:01 GMT
LABEL org.opencontainers.image.authors=MariaDB Community org.opencontainers.image.title=MariaDB Database org.opencontainers.image.description=MariaDB Database for relational SQL org.opencontainers.image.documentation=https://hub.docker.com/_/mariadb/ org.opencontainers.image.base.name=docker.io/library/ubuntu:noble org.opencontainers.image.licenses=GPL-2.0 org.opencontainers.image.source=https://github.com/MariaDB/mariadb-docker org.opencontainers.image.vendor=MariaDB Community org.opencontainers.image.version=11.8.10 org.opencontainers.image.url=https://github.com/MariaDB/mariadb-docker
# Wed, 02 Dec 2026 05:17:01 GMT
ARG MARIADB_VERSION=1:11.8.10+maria~ubu2404
# Wed, 02 Dec 2026 05:17:01 GMT
ENV MARIADB_VERSION=1:11.8.10+maria~ubu2404
# Wed, 02 Dec 2026 05:17:01 GMT
ARG REPOSITORY=https://archive.mariadb.org/mariadb-11.8.10/repo/ubuntu/ noble main main/debug
# Wed, 02 Dec 2026 05:17:01 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8 MARIADB_VERSION=1:11.8.10+maria~ubu2404 REPOSITORY=https://archive.mariadb.org/mariadb-11.8.10/repo/ubuntu/ noble main main/debug
RUN set -e;	echo "deb ${REPOSITORY}" > /etc/apt/sources.list.d/mariadb.list; 	{ 		echo 'Package: *'; 		echo 'Pin: release o=MariaDB'; 		echo 'Pin-Priority: 999'; 	} > /etc/apt/preferences.d/mariadb # buildkit
# Wed, 02 Dec 2026 05:17:15 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8 MARIADB_VERSION=1:11.8.10+maria~ubu2404 REPOSITORY=https://archive.mariadb.org/mariadb-11.8.10/repo/ubuntu/ noble main main/debug
RUN set -ex; 	{ 		echo "mariadb-server" mysql-server/root_password password 'unused'; 		echo "mariadb-server" mysql-server/root_password_again password 'unused'; 	} | debconf-set-selections; 	apt-get update; 	mkdir -p /var/lib/mysql/mysql ; touch /var/lib/mysql/mysql/user.frm ; 	apt-get install -y --no-install-recommends mariadb-server="$MARIADB_VERSION" mariadb-backup socat 	; 	rm -rf /var/lib/apt/lists/*; 	rm -rf /var/lib/mysql; 	mkdir -p /var/lib/mysql /run/mysqld; 	chown -R mysql:mysql /var/lib/mysql /run/mysqld; 	chmod 1777 /run/mysqld; 	find /etc/mysql/ -name '*.cnf' -print0 		| xargs -0 grep -lZE '^(bind-address|log|user\s)' 		| xargs -rt -0 sed -Ei 's/^(bind-address|log|user\s)/#&/'; 	printf "[mariadb]\nhost-cache-size=0\nskip-name-resolve\n" > /etc/mysql/mariadb.conf.d/05-skipcache.cnf; 	if [ -L /etc/mysql/my.cnf ]; then 		sed -i -e '/includedir/ {N;s/\(.*\)\n\(.*\)/\n\2\n\1/}' /etc/mysql/mariadb.cnf; 	fi # buildkit
# Wed, 02 Dec 2026 05:17:15 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 05:17:15 GMT
COPY healthcheck.sh /usr/local/bin/healthcheck.sh # buildkit
# Wed, 02 Dec 2026 05:17:15 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 05:17:15 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 05:17:15 GMT
EXPOSE map[3306/tcp:{}]
# Wed, 02 Dec 2026 05:17:15 GMT
CMD ["mariadbd"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:808be4f3a338954d9d77af3decc8eeea3fc967e35888ca7bf3910cf0f5b648a5`  
		Last Modified: Wed, 02 Dec 2026 05:17:29 GMT  
		Size: 1.3 KB (1342 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f29a1b68e7c3e06f004095a8e563e9642d720257e5c54aed63a7e9d491f93c06`  
		Last Modified: Wed, 02 Dec 2026 05:17:29 GMT  
		Size: 7.6 MB (7642011 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:32d6d8bf1ab888dcf9cdc6ebf048cd03c1b9073ce77d083dfc0d1f09b0fa1242`  
		Last Modified: Wed, 02 Dec 2026 05:17:29 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c39eb975a158bc17292ebd286940d42db7e17249581e7ec93d94fa3e673357cd`  
		Last Modified: Wed, 02 Dec 2026 05:17:29 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5b33d1ae4944239160e7a2c3415f0a19c66eabafe67721c71bc46e1bfe6a0d8c`  
		Last Modified: Wed, 02 Dec 2026 05:17:32 GMT  
		Size: 69.2 MB (69173566 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:253bd8dbc51a53177d187222dca10c0939d50f3f78d96bdb3b71700e7bde0928`  
		Last Modified: Wed, 02 Dec 2026 05:17:30 GMT  
		Size: 4.2 KB (4216 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:331c32db490f815e0cc43ac58a75bf53ade52fa2b7cca2acf70f009bf3efd54d`  
		Last Modified: Wed, 02 Dec 2026 05:17:30 GMT  
		Size: 8.5 KB (8494 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mariadb:11-noble` - unknown; unknown

```console
$ docker pull mariadb@sha256:f72ca41ac834e966b0bfd1f5605eb86a41eec12f337ddea6f769499f832fdc0d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4283337 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:75576c8b1c7b30c4237ca9c637e668ae0eb662937970912ea0f388c8db44a426`

```dockerfile
```

-	Layers:
	-	`sha256:40170cb033425f837d23af5345f55b3df80999e75257eed945209f4e0620b5f9`  
		Last Modified: Wed, 02 Dec 2026 05:17:29 GMT  
		Size: 4.3 MB (4252624 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ea8ec87738fa1362f093b94e91ab736190eb8b23090b7405c4d73603cf0f8427`  
		Last Modified: Wed, 02 Dec 2026 05:17:29 GMT  
		Size: 30.7 KB (30713 bytes)  
		MIME: application/vnd.in-toto+json

### `mariadb:11-noble` - linux; arm64 variant v8

```console
$ docker pull mariadb@sha256:84449b541683ad2a9a5c79000aa7b83cc72b075fd8216f6aef18b8622430ef3d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **104.6 MB (104595912 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:59b59697410f3f5ff0c971771fd9e15eb098df39d9661b470a8887a15c771604`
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
# Wed, 02 Dec 2026 05:16:27 GMT
RUN groupadd -r mysql && useradd -r -g mysql mysql --home-dir /var/lib/mysql && userdel --remove ubuntu # buildkit
# Wed, 02 Dec 2026 05:16:40 GMT
ENV GOSU_VERSION=1.20
# Wed, 02 Dec 2026 05:16:40 GMT
ARG GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8
# Wed, 02 Dec 2026 05:16:40 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8
RUN set -eux; 	apt-get update; 	DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends 		ca-certificates 		gpg 		gpgv 		libjemalloc2 		libtcmalloc-minimal4t64 		pwgen 		tzdata 		xz-utils 		zstd ; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get install -y --no-install-recommends 		dirmngr 		gpg-agent 		wget; 	rm -rf /var/lib/apt/lists/*; 	dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -q -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -q -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 	GNUPGHOME="$(mktemp -d)"; 	export GNUPGHOME; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$GPG_KEYS"; 	gpg --batch --export "$GPG_KEYS" > /etc/apt/trusted.gpg.d/mariadb.gpg; 	if command -v gpgconf >/dev/null; then 		gpgconf --kill all; 	fi; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] ||	apt-mark manual $savedAptMark >/dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 05:16:40 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 02 Dec 2026 05:16:40 GMT
ENV LANG=C.UTF-8
# Wed, 02 Dec 2026 05:16:40 GMT
LABEL org.opencontainers.image.authors=MariaDB Community org.opencontainers.image.title=MariaDB Database org.opencontainers.image.description=MariaDB Database for relational SQL org.opencontainers.image.documentation=https://hub.docker.com/_/mariadb/ org.opencontainers.image.base.name=docker.io/library/ubuntu:noble org.opencontainers.image.licenses=GPL-2.0 org.opencontainers.image.source=https://github.com/MariaDB/mariadb-docker org.opencontainers.image.vendor=MariaDB Community org.opencontainers.image.version=11.8.10 org.opencontainers.image.url=https://github.com/MariaDB/mariadb-docker
# Wed, 02 Dec 2026 05:16:40 GMT
ARG MARIADB_VERSION=1:11.8.10+maria~ubu2404
# Wed, 02 Dec 2026 05:16:40 GMT
ENV MARIADB_VERSION=1:11.8.10+maria~ubu2404
# Wed, 02 Dec 2026 05:16:40 GMT
ARG REPOSITORY=https://archive.mariadb.org/mariadb-11.8.10/repo/ubuntu/ noble main main/debug
# Wed, 02 Dec 2026 05:16:40 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8 MARIADB_VERSION=1:11.8.10+maria~ubu2404 REPOSITORY=https://archive.mariadb.org/mariadb-11.8.10/repo/ubuntu/ noble main main/debug
RUN set -e;	echo "deb ${REPOSITORY}" > /etc/apt/sources.list.d/mariadb.list; 	{ 		echo 'Package: *'; 		echo 'Pin: release o=MariaDB'; 		echo 'Pin-Priority: 999'; 	} > /etc/apt/preferences.d/mariadb # buildkit
# Wed, 02 Dec 2026 05:16:54 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8 MARIADB_VERSION=1:11.8.10+maria~ubu2404 REPOSITORY=https://archive.mariadb.org/mariadb-11.8.10/repo/ubuntu/ noble main main/debug
RUN set -ex; 	{ 		echo "mariadb-server" mysql-server/root_password password 'unused'; 		echo "mariadb-server" mysql-server/root_password_again password 'unused'; 	} | debconf-set-selections; 	apt-get update; 	mkdir -p /var/lib/mysql/mysql ; touch /var/lib/mysql/mysql/user.frm ; 	apt-get install -y --no-install-recommends mariadb-server="$MARIADB_VERSION" mariadb-backup socat 	; 	rm -rf /var/lib/apt/lists/*; 	rm -rf /var/lib/mysql; 	mkdir -p /var/lib/mysql /run/mysqld; 	chown -R mysql:mysql /var/lib/mysql /run/mysqld; 	chmod 1777 /run/mysqld; 	find /etc/mysql/ -name '*.cnf' -print0 		| xargs -0 grep -lZE '^(bind-address|log|user\s)' 		| xargs -rt -0 sed -Ei 's/^(bind-address|log|user\s)/#&/'; 	printf "[mariadb]\nhost-cache-size=0\nskip-name-resolve\n" > /etc/mysql/mariadb.conf.d/05-skipcache.cnf; 	if [ -L /etc/mysql/my.cnf ]; then 		sed -i -e '/includedir/ {N;s/\(.*\)\n\(.*\)/\n\2\n\1/}' /etc/mysql/mariadb.cnf; 	fi # buildkit
# Wed, 02 Dec 2026 05:16:54 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 05:16:54 GMT
COPY healthcheck.sh /usr/local/bin/healthcheck.sh # buildkit
# Wed, 02 Dec 2026 05:16:54 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 05:16:54 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 05:16:54 GMT
EXPOSE map[3306/tcp:{}]
# Wed, 02 Dec 2026 05:16:54 GMT
CMD ["mariadbd"]
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fa57a9ed677f563ce86ab62260f261f505c5a1be4d88e2392ff2905f0ee1d928`  
		Last Modified: Wed, 02 Dec 2026 05:17:09 GMT  
		Size: 1.3 KB (1341 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c149ae530e27150d80c831763de34bf2757c860647b977cdb1cec4d72373fa55`  
		Last Modified: Wed, 02 Dec 2026 05:17:09 GMT  
		Size: 7.3 MB (7309053 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:becb950d9458cc33d8e39c410fd98ba03874c3483e5adec889238674b4608982`  
		Last Modified: Wed, 02 Dec 2026 05:17:09 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f0e422abf02283babcce2ffe4aa567acfbcfe3c94334b3c5ea3c1d80af8a01a1`  
		Last Modified: Wed, 02 Dec 2026 05:17:09 GMT  
		Size: 333.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c104e25de727f40cab52f95bed968452e302b3db8819f94ac3432deda65b6be9`  
		Last Modified: Wed, 02 Dec 2026 05:17:12 GMT  
		Size: 68.3 MB (68307983 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ee7946931f502311091dbc8c8546defc33e26a3b638341567205985305778a1`  
		Last Modified: Wed, 02 Dec 2026 05:17:10 GMT  
		Size: 4.2 KB (4215 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3d28f578a4fefcf32c039bb580776777ecd02aed97a4b4768fba8045ec7bd4fc`  
		Last Modified: Wed, 02 Dec 2026 05:17:10 GMT  
		Size: 8.5 KB (8492 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mariadb:11-noble` - unknown; unknown

```console
$ docker pull mariadb@sha256:e0b99d7ddf9b2110583cae5237a4f6b4626d9586000ff072f04714657e35372b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4290778 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f9faa4ea21f3696c03df7039804126963ba9b9b3c9712360bf0ae86f5bc302a0`

```dockerfile
```

-	Layers:
	-	`sha256:883153ea84411207111adc4bd507d41ac5e80095c0a8b229729d2982379b0db3`  
		Last Modified: Wed, 02 Dec 2026 05:17:09 GMT  
		Size: 4.3 MB (4259877 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fa05f589cee6014dcf0467eed3d5362c9cfbbce66fdac18c89342d296519e44a`  
		Last Modified: Wed, 02 Dec 2026 05:17:09 GMT  
		Size: 30.9 KB (30901 bytes)  
		MIME: application/vnd.in-toto+json

### `mariadb:11-noble` - linux; ppc64le

```console
$ docker pull mariadb@sha256:eb7b5dbad1ea20d5cdf4ed87b012ef8eb1b3656e23e302cc461f63158eea4bee
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **116.9 MB (116863181 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cf366f02d01e89be92484568f79f2ea199ed5420d3a6991ab5818052553a00b4`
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
LABEL org.opencontainers.image.authors=MariaDB Community org.opencontainers.image.title=MariaDB Database org.opencontainers.image.description=MariaDB Database for relational SQL org.opencontainers.image.documentation=https://hub.docker.com/_/mariadb/ org.opencontainers.image.base.name=docker.io/library/ubuntu:noble org.opencontainers.image.licenses=GPL-2.0 org.opencontainers.image.source=https://github.com/MariaDB/mariadb-docker org.opencontainers.image.vendor=MariaDB Community org.opencontainers.image.version=11.8.10 org.opencontainers.image.url=https://github.com/MariaDB/mariadb-docker
# Wed, 02 Dec 2026 05:46:38 GMT
ARG MARIADB_VERSION=1:11.8.10+maria~ubu2404
# Wed, 02 Dec 2026 05:46:38 GMT
ENV MARIADB_VERSION=1:11.8.10+maria~ubu2404
# Wed, 02 Dec 2026 05:46:38 GMT
ARG REPOSITORY=https://archive.mariadb.org/mariadb-11.8.10/repo/ubuntu/ noble main main/debug
# Wed, 02 Dec 2026 05:46:38 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8 MARIADB_VERSION=1:11.8.10+maria~ubu2404 REPOSITORY=https://archive.mariadb.org/mariadb-11.8.10/repo/ubuntu/ noble main main/debug
RUN set -e;	echo "deb ${REPOSITORY}" > /etc/apt/sources.list.d/mariadb.list; 	{ 		echo 'Package: *'; 		echo 'Pin: release o=MariaDB'; 		echo 'Pin-Priority: 999'; 	} > /etc/apt/preferences.d/mariadb # buildkit
# Wed, 02 Dec 2026 05:50:04 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8 MARIADB_VERSION=1:11.8.10+maria~ubu2404 REPOSITORY=https://archive.mariadb.org/mariadb-11.8.10/repo/ubuntu/ noble main main/debug
RUN set -ex; 	{ 		echo "mariadb-server" mysql-server/root_password password 'unused'; 		echo "mariadb-server" mysql-server/root_password_again password 'unused'; 	} | debconf-set-selections; 	apt-get update; 	mkdir -p /var/lib/mysql/mysql ; touch /var/lib/mysql/mysql/user.frm ; 	apt-get install -y --no-install-recommends mariadb-server="$MARIADB_VERSION" mariadb-backup socat 	; 	rm -rf /var/lib/apt/lists/*; 	rm -rf /var/lib/mysql; 	mkdir -p /var/lib/mysql /run/mysqld; 	chown -R mysql:mysql /var/lib/mysql /run/mysqld; 	chmod 1777 /run/mysqld; 	find /etc/mysql/ -name '*.cnf' -print0 		| xargs -0 grep -lZE '^(bind-address|log|user\s)' 		| xargs -rt -0 sed -Ei 's/^(bind-address|log|user\s)/#&/'; 	printf "[mariadb]\nhost-cache-size=0\nskip-name-resolve\n" > /etc/mysql/mariadb.conf.d/05-skipcache.cnf; 	if [ -L /etc/mysql/my.cnf ]; then 		sed -i -e '/includedir/ {N;s/\(.*\)\n\(.*\)/\n\2\n\1/}' /etc/mysql/mariadb.cnf; 	fi # buildkit
# Wed, 02 Dec 2026 05:50:04 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 05:50:04 GMT
COPY healthcheck.sh /usr/local/bin/healthcheck.sh # buildkit
# Wed, 02 Dec 2026 05:50:05 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 05:50:05 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 05:50:05 GMT
EXPOSE map[3306/tcp:{}]
# Wed, 02 Dec 2026 05:50:05 GMT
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
	-	`sha256:b3db12a16c0db58705b37e9e2b650a91461b35fac3fa0a9a4d9f2ea6ae7f6334`  
		Last Modified: Wed, 02 Dec 2026 05:50:38 GMT  
		Size: 335.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:30adf2662cb656b7f633aa25b7bd155a3a98c2c63689c001a1e14ad0a1fbdd1a`  
		Last Modified: Wed, 02 Dec 2026 05:50:41 GMT  
		Size: 73.9 MB (73882130 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64ac229112768fef96a9bb49d17bbd25832ffbdc251a0b322913791bb956a6b3`  
		Last Modified: Wed, 02 Dec 2026 05:50:38 GMT  
		Size: 4.2 KB (4219 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c3f274e6a7e56151afeb82fe68e03ce85e75cd125f819dcc0ee8ad505281d694`  
		Last Modified: Wed, 02 Dec 2026 05:50:38 GMT  
		Size: 8.5 KB (8497 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mariadb:11-noble` - unknown; unknown

```console
$ docker pull mariadb@sha256:78be3fc9b103f1912b67e895ee613c890026cc243a5382e27d2dbbdfcca43889
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4291323 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ed6a93f861356007e43bf6968dd2905d65266be43c5be7f7f4d742179f759475`

```dockerfile
```

-	Layers:
	-	`sha256:63ba30ac5ab50eab1c5a9ad7737b8be09c8d2fe934e78c53313b3bc32b8c0e5d`  
		Last Modified: Wed, 02 Dec 2026 05:50:39 GMT  
		Size: 4.3 MB (4260547 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:308a04b1696bc3830438117b3e114e3c81ef5e8345f2300cfae850fde71840e3`  
		Last Modified: Wed, 02 Dec 2026 05:50:38 GMT  
		Size: 30.8 KB (30776 bytes)  
		MIME: application/vnd.in-toto+json

### `mariadb:11-noble` - linux; s390x

```console
$ docker pull mariadb@sha256:e1551b0972e3e8114dae7dca168f940a6897f3ad7cfb22584d770ffb39385996
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **110.6 MB (110590281 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3f8fe506f53179935ab492b6f90e02317b9db7fe8e6058c9d8fd7ba9f347f6e6`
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
# Wed, 02 Dec 2026 05:16:57 GMT
RUN groupadd -r mysql && useradd -r -g mysql mysql --home-dir /var/lib/mysql && userdel --remove ubuntu # buildkit
# Wed, 02 Dec 2026 05:17:06 GMT
ENV GOSU_VERSION=1.20
# Wed, 02 Dec 2026 05:17:06 GMT
ARG GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8
# Wed, 02 Dec 2026 05:17:06 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8
RUN set -eux; 	apt-get update; 	DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends 		ca-certificates 		gpg 		gpgv 		libjemalloc2 		libtcmalloc-minimal4t64 		pwgen 		tzdata 		xz-utils 		zstd ; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get install -y --no-install-recommends 		dirmngr 		gpg-agent 		wget; 	rm -rf /var/lib/apt/lists/*; 	dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -q -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -q -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 	GNUPGHOME="$(mktemp -d)"; 	export GNUPGHOME; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$GPG_KEYS"; 	gpg --batch --export "$GPG_KEYS" > /etc/apt/trusted.gpg.d/mariadb.gpg; 	if command -v gpgconf >/dev/null; then 		gpgconf --kill all; 	fi; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] ||	apt-mark manual $savedAptMark >/dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 05:17:06 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 02 Dec 2026 05:17:06 GMT
ENV LANG=C.UTF-8
# Wed, 02 Dec 2026 05:17:06 GMT
LABEL org.opencontainers.image.authors=MariaDB Community org.opencontainers.image.title=MariaDB Database org.opencontainers.image.description=MariaDB Database for relational SQL org.opencontainers.image.documentation=https://hub.docker.com/_/mariadb/ org.opencontainers.image.base.name=docker.io/library/ubuntu:noble org.opencontainers.image.licenses=GPL-2.0 org.opencontainers.image.source=https://github.com/MariaDB/mariadb-docker org.opencontainers.image.vendor=MariaDB Community org.opencontainers.image.version=11.8.10 org.opencontainers.image.url=https://github.com/MariaDB/mariadb-docker
# Wed, 02 Dec 2026 05:17:06 GMT
ARG MARIADB_VERSION=1:11.8.10+maria~ubu2404
# Wed, 02 Dec 2026 05:17:06 GMT
ENV MARIADB_VERSION=1:11.8.10+maria~ubu2404
# Wed, 02 Dec 2026 05:17:06 GMT
ARG REPOSITORY=https://archive.mariadb.org/mariadb-11.8.10/repo/ubuntu/ noble main main/debug
# Wed, 02 Dec 2026 05:17:06 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8 MARIADB_VERSION=1:11.8.10+maria~ubu2404 REPOSITORY=https://archive.mariadb.org/mariadb-11.8.10/repo/ubuntu/ noble main main/debug
RUN set -e;	echo "deb ${REPOSITORY}" > /etc/apt/sources.list.d/mariadb.list; 	{ 		echo 'Package: *'; 		echo 'Pin: release o=MariaDB'; 		echo 'Pin-Priority: 999'; 	} > /etc/apt/preferences.d/mariadb # buildkit
# Wed, 02 Dec 2026 05:17:16 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8 MARIADB_VERSION=1:11.8.10+maria~ubu2404 REPOSITORY=https://archive.mariadb.org/mariadb-11.8.10/repo/ubuntu/ noble main main/debug
RUN set -ex; 	{ 		echo "mariadb-server" mysql-server/root_password password 'unused'; 		echo "mariadb-server" mysql-server/root_password_again password 'unused'; 	} | debconf-set-selections; 	apt-get update; 	mkdir -p /var/lib/mysql/mysql ; touch /var/lib/mysql/mysql/user.frm ; 	apt-get install -y --no-install-recommends mariadb-server="$MARIADB_VERSION" mariadb-backup socat 	; 	rm -rf /var/lib/apt/lists/*; 	rm -rf /var/lib/mysql; 	mkdir -p /var/lib/mysql /run/mysqld; 	chown -R mysql:mysql /var/lib/mysql /run/mysqld; 	chmod 1777 /run/mysqld; 	find /etc/mysql/ -name '*.cnf' -print0 		| xargs -0 grep -lZE '^(bind-address|log|user\s)' 		| xargs -rt -0 sed -Ei 's/^(bind-address|log|user\s)/#&/'; 	printf "[mariadb]\nhost-cache-size=0\nskip-name-resolve\n" > /etc/mysql/mariadb.conf.d/05-skipcache.cnf; 	if [ -L /etc/mysql/my.cnf ]; then 		sed -i -e '/includedir/ {N;s/\(.*\)\n\(.*\)/\n\2\n\1/}' /etc/mysql/mariadb.cnf; 	fi # buildkit
# Wed, 02 Dec 2026 05:17:16 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 05:17:16 GMT
COPY healthcheck.sh /usr/local/bin/healthcheck.sh # buildkit
# Wed, 02 Dec 2026 05:17:16 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 05:17:16 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 05:17:16 GMT
EXPOSE map[3306/tcp:{}]
# Wed, 02 Dec 2026 05:17:16 GMT
CMD ["mariadbd"]
```

-	Layers:
	-	`sha256:1a4b1bfe97fe99ce992fe834545cb274caa10d85cb337ad66064ba6ea85ea565`  
		Last Modified: Mon, 23 Nov 2026 11:44:04 GMT  
		Size: 30.0 MB (29969368 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd7b60e983fef96c15d53d92afc198be000989e8126e0c92e9668447052fb6d3`  
		Last Modified: Wed, 02 Dec 2026 05:17:37 GMT  
		Size: 1.3 KB (1341 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5455ddfc564ca728f043c466aca59afd8c716781b8bf4920df0d3a647d6997fe`  
		Last Modified: Wed, 02 Dec 2026 05:17:37 GMT  
		Size: 7.5 MB (7486546 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1e2b2a525318345f48da34716fefc9391a95657d6882af9ad502dd7660298454`  
		Last Modified: Wed, 02 Dec 2026 05:17:37 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:57540aeaa4894f0b95c38f238e2ac75707125bc86b85a2f64822914ec2e113be`  
		Last Modified: Wed, 02 Dec 2026 05:17:37 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:219c08d31912de322e39b580ba4802a6eeba4c00dc3afa5b0cd374102dace8de`  
		Last Modified: Wed, 02 Dec 2026 05:17:40 GMT  
		Size: 73.1 MB (73119864 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:18b1925bbf4d9af25ef438dad931f4d459b591ff06c60b951c6afcbef6727c96`  
		Last Modified: Wed, 02 Dec 2026 05:17:38 GMT  
		Size: 4.2 KB (4217 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cc8b55a255833a087a0f050465ff0c86b6d0641561bc5d589cba31dc4faa5e4b`  
		Last Modified: Wed, 02 Dec 2026 05:17:38 GMT  
		Size: 8.5 KB (8495 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mariadb:11-noble` - unknown; unknown

```console
$ docker pull mariadb@sha256:ee30133d2d9300145fafce2aaa96db944c43fa11cbfbd79e8b2b6c3c8fee2502
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4285056 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:651f5ef9daf5c2facc24bd73ae1d2cd7af14e19935822f5a52ace6bd9cdccb6a`

```dockerfile
```

-	Layers:
	-	`sha256:a46adcdb0b5f08a9351f605a07a2eaccc20935c958e81ba4b48592824610e9e2`  
		Last Modified: Wed, 02 Dec 2026 05:17:37 GMT  
		Size: 4.3 MB (4254343 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bb7010e7a02d78fb8dc2107a3f751c2969c757b2fc3512ef0b97ccc64a62c1ca`  
		Last Modified: Wed, 02 Dec 2026 05:17:37 GMT  
		Size: 30.7 KB (30713 bytes)  
		MIME: application/vnd.in-toto+json
