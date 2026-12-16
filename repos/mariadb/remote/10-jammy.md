## `mariadb:10-jammy`

```console
$ docker pull mariadb@sha256:c337adf7a93246ddfda55015e45c8c7a0c7cb04674e4fcde7f8c471dd4f1cf71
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

### `mariadb:10-jammy` - linux; amd64

```console
$ docker pull mariadb@sha256:db58a052f4740723862050c7593098a2948c798e65d61d7be224211659f05779
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **104.6 MB (104567050 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8d3cac5e0b39f6fb7d4de62596ae3b5e7ea22c7f2c5cdd37dd26098c51a083d9`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mariadbd"]`

```dockerfile
# Mon, 14 Dec 2026 20:14:08 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:14:08 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:14:08 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:14:13 GMT
ADD file:ce53e00103d03b64ec318929664474576ed41d42faedfc5e39176cabf8dedb07 in / 
# Mon, 14 Dec 2026 20:14:13 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:44:59 GMT
RUN groupadd -r mysql && useradd -r -g mysql mysql --home-dir /var/lib/mysql # buildkit
# Wed, 16 Dec 2026 02:45:14 GMT
ENV GOSU_VERSION=1.20
# Wed, 16 Dec 2026 02:45:14 GMT
ARG GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8
# Wed, 16 Dec 2026 02:45:14 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8
RUN set -eux; 	apt-get update; 	DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends 		ca-certificates 		gpg 		gpgv 		libjemalloc2 		libtcmalloc-minimal4 		pwgen 		tzdata 		xz-utils 		zstd ; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get install -y --no-install-recommends 		dirmngr 		gpg-agent 		wget; 	rm -rf /var/lib/apt/lists/*; 	dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -q -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -q -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 	GNUPGHOME="$(mktemp -d)"; 	export GNUPGHOME; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$GPG_KEYS"; 	gpg --batch --export "$GPG_KEYS" > /etc/apt/trusted.gpg.d/mariadb.gpg; 	if command -v gpgconf >/dev/null; then 		gpgconf --kill all; 	fi; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] ||	apt-mark manual $savedAptMark >/dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 16 Dec 2026 02:45:14 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:45:14 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 02:45:14 GMT
LABEL org.opencontainers.image.authors=MariaDB Community org.opencontainers.image.title=MariaDB Database org.opencontainers.image.description=MariaDB Database for relational SQL org.opencontainers.image.documentation=https://hub.docker.com/_/mariadb/ org.opencontainers.image.base.name=docker.io/library/ubuntu:jammy org.opencontainers.image.licenses=GPL-2.0 org.opencontainers.image.source=https://github.com/MariaDB/mariadb-docker org.opencontainers.image.vendor=MariaDB Community org.opencontainers.image.version=10.11.20 org.opencontainers.image.url=https://github.com/MariaDB/mariadb-docker
# Wed, 16 Dec 2026 02:45:14 GMT
ARG MARIADB_VERSION=1:10.11.20+maria~ubu2204
# Wed, 16 Dec 2026 02:45:14 GMT
ENV MARIADB_VERSION=1:10.11.20+maria~ubu2204
# Wed, 16 Dec 2026 02:45:14 GMT
ARG REPOSITORY=https://archive.mariadb.org/mariadb-10.11.20/repo/ubuntu/ jammy main main/debug
# Wed, 16 Dec 2026 02:45:14 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8 MARIADB_VERSION=1:10.11.20+maria~ubu2204 REPOSITORY=https://archive.mariadb.org/mariadb-10.11.20/repo/ubuntu/ jammy main main/debug
RUN set -e;	echo "deb ${REPOSITORY}" > /etc/apt/sources.list.d/mariadb.list; 	{ 		echo 'Package: *'; 		echo 'Pin: release o=MariaDB'; 		echo 'Pin-Priority: 999'; 	} > /etc/apt/preferences.d/mariadb # buildkit
# Wed, 16 Dec 2026 02:45:33 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8 MARIADB_VERSION=1:10.11.20+maria~ubu2204 REPOSITORY=https://archive.mariadb.org/mariadb-10.11.20/repo/ubuntu/ jammy main main/debug
RUN set -ex; 	{ 		echo "mariadb-server" mysql-server/root_password password 'unused'; 		echo "mariadb-server" mysql-server/root_password_again password 'unused'; 	} | debconf-set-selections; 	apt-get update; 	mkdir -p /var/lib/mysql/mysql ; touch /var/lib/mysql/mysql/user.frm ; 	apt-get install -y --no-install-recommends mariadb-server="$MARIADB_VERSION" mariadb-backup socat 	; 	rm -rf /var/lib/apt/lists/*; 	rm -rf /var/lib/mysql /etc/mysql/mariadb.conf.d/50-mysqld_safe.cnf; 	mkdir -p /var/lib/mysql /run/mysqld; 	chown -R mysql:mysql /var/lib/mysql /run/mysqld; 	chmod 1777 /run/mysqld; 	find /etc/mysql/ -name '*.cnf' -print0 		| xargs -0 grep -lZE '^(bind-address|log|user\s)' 		| xargs -rt -0 sed -Ei 's/^(bind-address|log|user\s)/#&/'; 	printf "[mariadb]\nhost-cache-size=0\nskip-name-resolve\n" > /etc/mysql/mariadb.conf.d/05-skipcache.cnf; 	if [ -L /etc/mysql/my.cnf ]; then 		sed -i -e '/includedir/ {N;s/\(.*\)\n\(.*\)/\n\2\n\1/}' /etc/mysql/mariadb.cnf; 	fi # buildkit
# Wed, 16 Dec 2026 02:45:33 GMT
VOLUME [/var/lib/mysql]
# Wed, 16 Dec 2026 02:45:33 GMT
COPY healthcheck.sh /usr/local/bin/healthcheck.sh # buildkit
# Wed, 16 Dec 2026 02:45:33 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 02:45:33 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:45:33 GMT
EXPOSE map[3306/tcp:{}]
# Wed, 16 Dec 2026 02:45:33 GMT
CMD ["mariadbd"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7129ca2c6d9f191de08187bd11d92db4f0fa8664fd3435411b2e644f56b915dd`  
		Last Modified: Wed, 16 Dec 2026 02:45:49 GMT  
		Size: 1.7 KB (1718 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:13f6605bb430b0d804d3cda347fc1e8fd66f7b7e2fbfce11b0e8ec0ce697a28d`  
		Last Modified: Wed, 16 Dec 2026 02:45:49 GMT  
		Size: 5.6 MB (5550168 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3a610e60739e21133e0958da83933c59c56635291db833a61c9654da634cd9d7`  
		Last Modified: Wed, 16 Dec 2026 02:45:49 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b57cea9b94d3f6326e4adfde7dad2f38962c183f247ed4904bd29937704d10a2`  
		Last Modified: Wed, 16 Dec 2026 02:45:49 GMT  
		Size: 331.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25f177fda2f66d687f05ea11df01f23d68797b80aa53ecd7daf1cc4ef157f94b`  
		Last Modified: Wed, 16 Dec 2026 02:45:51 GMT  
		Size: 69.1 MB (69124850 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5d563c47503c6424c53385ddbd539d652374149a9d4988d3b132bd29094140db`  
		Last Modified: Wed, 16 Dec 2026 02:45:50 GMT  
		Size: 4.2 KB (4200 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca36300c7a41eb45639dd5fdf4d928c1fa668f73eece21f6e758db7061ed0f3e`  
		Last Modified: Wed, 16 Dec 2026 02:45:50 GMT  
		Size: 8.5 KB (8459 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mariadb:10-jammy` - unknown; unknown

```console
$ docker pull mariadb@sha256:a30da40c20d5646d592d547be385b383105a8c3cb8391b3704f96208cfba71db
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.8 MB (4838803 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b331d3fb54cce3ad27c7be2c6a1ea9f961f9d07cbfa402902f7508029c3fbcfd`

```dockerfile
```

-	Layers:
	-	`sha256:f465e613da82aba6fb08f39fc3f54933b355de6a14580c07e900d020c477d8f8`  
		Last Modified: Wed, 16 Dec 2026 02:45:49 GMT  
		Size: 4.8 MB (4808050 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:11f5b844725eca814b853689609751aa7e3cc4c36979ef63e17af71d2e72c1a3`  
		Last Modified: Wed, 16 Dec 2026 02:45:49 GMT  
		Size: 30.8 KB (30753 bytes)  
		MIME: application/vnd.in-toto+json

### `mariadb:10-jammy` - linux; arm64 variant v8

```console
$ docker pull mariadb@sha256:24fa98c1c35a2ee2fb8256d17c42d0cc8292f8b88ab4a599c66d986872344b87
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **99.2 MB (99169796 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0596237a6b87f7eb2d4e189dd1edf1f6df029e1d04e1a58b230e31119c63fbd2`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mariadbd"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:56 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:56 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:56 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:59 GMT
ADD file:99e6c8f4e8aecfe6da8f9637b2dae462ccb9c9596be91df01e01805e76a7057f in / 
# Mon, 14 Dec 2026 20:15:59 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:46:21 GMT
RUN groupadd -r mysql && useradd -r -g mysql mysql --home-dir /var/lib/mysql # buildkit
# Wed, 16 Dec 2026 02:46:38 GMT
ENV GOSU_VERSION=1.20
# Wed, 16 Dec 2026 02:46:38 GMT
ARG GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8
# Wed, 16 Dec 2026 02:46:38 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8
RUN set -eux; 	apt-get update; 	DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends 		ca-certificates 		gpg 		gpgv 		libjemalloc2 		libtcmalloc-minimal4 		pwgen 		tzdata 		xz-utils 		zstd ; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get install -y --no-install-recommends 		dirmngr 		gpg-agent 		wget; 	rm -rf /var/lib/apt/lists/*; 	dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -q -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -q -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 	GNUPGHOME="$(mktemp -d)"; 	export GNUPGHOME; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$GPG_KEYS"; 	gpg --batch --export "$GPG_KEYS" > /etc/apt/trusted.gpg.d/mariadb.gpg; 	if command -v gpgconf >/dev/null; then 		gpgconf --kill all; 	fi; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] ||	apt-mark manual $savedAptMark >/dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 16 Dec 2026 02:46:38 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:46:38 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 02:46:38 GMT
LABEL org.opencontainers.image.authors=MariaDB Community org.opencontainers.image.title=MariaDB Database org.opencontainers.image.description=MariaDB Database for relational SQL org.opencontainers.image.documentation=https://hub.docker.com/_/mariadb/ org.opencontainers.image.base.name=docker.io/library/ubuntu:jammy org.opencontainers.image.licenses=GPL-2.0 org.opencontainers.image.source=https://github.com/MariaDB/mariadb-docker org.opencontainers.image.vendor=MariaDB Community org.opencontainers.image.version=10.11.20 org.opencontainers.image.url=https://github.com/MariaDB/mariadb-docker
# Wed, 16 Dec 2026 02:46:38 GMT
ARG MARIADB_VERSION=1:10.11.20+maria~ubu2204
# Wed, 16 Dec 2026 02:46:38 GMT
ENV MARIADB_VERSION=1:10.11.20+maria~ubu2204
# Wed, 16 Dec 2026 02:46:38 GMT
ARG REPOSITORY=https://archive.mariadb.org/mariadb-10.11.20/repo/ubuntu/ jammy main main/debug
# Wed, 16 Dec 2026 02:46:38 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8 MARIADB_VERSION=1:10.11.20+maria~ubu2204 REPOSITORY=https://archive.mariadb.org/mariadb-10.11.20/repo/ubuntu/ jammy main main/debug
RUN set -e;	echo "deb ${REPOSITORY}" > /etc/apt/sources.list.d/mariadb.list; 	{ 		echo 'Package: *'; 		echo 'Pin: release o=MariaDB'; 		echo 'Pin-Priority: 999'; 	} > /etc/apt/preferences.d/mariadb # buildkit
# Wed, 16 Dec 2026 02:47:00 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8 MARIADB_VERSION=1:10.11.20+maria~ubu2204 REPOSITORY=https://archive.mariadb.org/mariadb-10.11.20/repo/ubuntu/ jammy main main/debug
RUN set -ex; 	{ 		echo "mariadb-server" mysql-server/root_password password 'unused'; 		echo "mariadb-server" mysql-server/root_password_again password 'unused'; 	} | debconf-set-selections; 	apt-get update; 	mkdir -p /var/lib/mysql/mysql ; touch /var/lib/mysql/mysql/user.frm ; 	apt-get install -y --no-install-recommends mariadb-server="$MARIADB_VERSION" mariadb-backup socat 	; 	rm -rf /var/lib/apt/lists/*; 	rm -rf /var/lib/mysql /etc/mysql/mariadb.conf.d/50-mysqld_safe.cnf; 	mkdir -p /var/lib/mysql /run/mysqld; 	chown -R mysql:mysql /var/lib/mysql /run/mysqld; 	chmod 1777 /run/mysqld; 	find /etc/mysql/ -name '*.cnf' -print0 		| xargs -0 grep -lZE '^(bind-address|log|user\s)' 		| xargs -rt -0 sed -Ei 's/^(bind-address|log|user\s)/#&/'; 	printf "[mariadb]\nhost-cache-size=0\nskip-name-resolve\n" > /etc/mysql/mariadb.conf.d/05-skipcache.cnf; 	if [ -L /etc/mysql/my.cnf ]; then 		sed -i -e '/includedir/ {N;s/\(.*\)\n\(.*\)/\n\2\n\1/}' /etc/mysql/mariadb.cnf; 	fi # buildkit
# Wed, 16 Dec 2026 02:47:00 GMT
VOLUME [/var/lib/mysql]
# Wed, 16 Dec 2026 02:47:00 GMT
COPY healthcheck.sh /usr/local/bin/healthcheck.sh # buildkit
# Wed, 16 Dec 2026 02:47:00 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 02:47:00 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:47:00 GMT
EXPOSE map[3306/tcp:{}]
# Wed, 16 Dec 2026 02:47:00 GMT
CMD ["mariadbd"]
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a660eef7bf77b01452aa41f3c5db402ba17f8b08ffa967d7a028de1515dc890f`  
		Last Modified: Wed, 16 Dec 2026 02:47:18 GMT  
		Size: 1.7 KB (1721 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f070903565d26a6570038c90c9d315b17c12af280a6022d4a70290042dd543c0`  
		Last Modified: Wed, 16 Dec 2026 02:47:18 GMT  
		Size: 5.4 MB (5393503 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e38d28a2ef737f7b9dc49e642528c8ae9d8d3ab82a2190a641b7b7c092d8633c`  
		Last Modified: Wed, 16 Dec 2026 02:47:18 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5ed696a05cf55125c3ec5887e381e121d2304317c64a81d752f0072313175606`  
		Last Modified: Wed, 16 Dec 2026 02:47:18 GMT  
		Size: 331.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dfc873160463e148d8b5d0ed19648dda4e7a48a8938711befa90d4cae23f9430`  
		Last Modified: Wed, 16 Dec 2026 02:47:21 GMT  
		Size: 66.0 MB (65951098 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ee3624b3f462c22ccd4fd82f97bbb79e636908622e06b94d358895b6d7f4dc4`  
		Last Modified: Wed, 16 Dec 2026 02:47:19 GMT  
		Size: 4.2 KB (4201 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a195b20a88dad22d613facf0315506dc1ca7d0cafd8a6e48da8ed81b7e329ed5`  
		Last Modified: Wed, 16 Dec 2026 02:47:19 GMT  
		Size: 8.5 KB (8459 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mariadb:10-jammy` - unknown; unknown

```console
$ docker pull mariadb@sha256:08e536cc1a9484d4230d3f41fee2a7340cc000b474220c86bca001ceb815f5b1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.8 MB (4845429 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7b83a58da82efb6178094e1e483e5ae35a3202d3f814903178ba15d81f44e2a2`

```dockerfile
```

-	Layers:
	-	`sha256:a234c484a942dd1c5f73910380d95e75acb025b284c665b05d8108c63ad0c016`  
		Last Modified: Wed, 16 Dec 2026 02:47:18 GMT  
		Size: 4.8 MB (4814488 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:331092e7b6427fd1b69b15785b79e68a05e3472205414d4db5499b458e0fcf71`  
		Last Modified: Wed, 16 Dec 2026 02:47:18 GMT  
		Size: 30.9 KB (30941 bytes)  
		MIME: application/vnd.in-toto+json

### `mariadb:10-jammy` - linux; ppc64le

```console
$ docker pull mariadb@sha256:a37cdcb82abfb235a98d113196d00f6aa98b617438a9a96d48e7fd8c075c52e4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **114.7 MB (114702234 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ab17bf7b45125bf88ba83531f44c3d400081b79b62cafa9a0f1bbb7be5102328`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mariadbd"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:39 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:39 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:39 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:43 GMT
ADD file:87562c41e387d4c355f17dfe8b0ac1ddb9b377157df8e07aec931860a6295db8 in / 
# Mon, 14 Dec 2026 20:15:43 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 04:53:05 GMT
RUN groupadd -r mysql && useradd -r -g mysql mysql --home-dir /var/lib/mysql # buildkit
# Wed, 16 Dec 2026 04:53:42 GMT
ENV GOSU_VERSION=1.20
# Wed, 16 Dec 2026 04:53:42 GMT
ARG GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8
# Wed, 16 Dec 2026 04:53:42 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8
RUN set -eux; 	apt-get update; 	DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends 		ca-certificates 		gpg 		gpgv 		libjemalloc2 		libtcmalloc-minimal4 		pwgen 		tzdata 		xz-utils 		zstd ; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get install -y --no-install-recommends 		dirmngr 		gpg-agent 		wget; 	rm -rf /var/lib/apt/lists/*; 	dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -q -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -q -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 	GNUPGHOME="$(mktemp -d)"; 	export GNUPGHOME; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$GPG_KEYS"; 	gpg --batch --export "$GPG_KEYS" > /etc/apt/trusted.gpg.d/mariadb.gpg; 	if command -v gpgconf >/dev/null; then 		gpgconf --kill all; 	fi; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] ||	apt-mark manual $savedAptMark >/dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 16 Dec 2026 04:53:43 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 04:53:43 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 04:53:43 GMT
LABEL org.opencontainers.image.authors=MariaDB Community org.opencontainers.image.title=MariaDB Database org.opencontainers.image.description=MariaDB Database for relational SQL org.opencontainers.image.documentation=https://hub.docker.com/_/mariadb/ org.opencontainers.image.base.name=docker.io/library/ubuntu:jammy org.opencontainers.image.licenses=GPL-2.0 org.opencontainers.image.source=https://github.com/MariaDB/mariadb-docker org.opencontainers.image.vendor=MariaDB Community org.opencontainers.image.version=10.11.20 org.opencontainers.image.url=https://github.com/MariaDB/mariadb-docker
# Wed, 16 Dec 2026 04:53:43 GMT
ARG MARIADB_VERSION=1:10.11.20+maria~ubu2204
# Wed, 16 Dec 2026 04:53:43 GMT
ENV MARIADB_VERSION=1:10.11.20+maria~ubu2204
# Wed, 16 Dec 2026 04:53:43 GMT
ARG REPOSITORY=https://archive.mariadb.org/mariadb-10.11.20/repo/ubuntu/ jammy main main/debug
# Wed, 16 Dec 2026 04:53:43 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8 MARIADB_VERSION=1:10.11.20+maria~ubu2204 REPOSITORY=https://archive.mariadb.org/mariadb-10.11.20/repo/ubuntu/ jammy main main/debug
RUN set -e;	echo "deb ${REPOSITORY}" > /etc/apt/sources.list.d/mariadb.list; 	{ 		echo 'Package: *'; 		echo 'Pin: release o=MariaDB'; 		echo 'Pin-Priority: 999'; 	} > /etc/apt/preferences.d/mariadb # buildkit
# Wed, 16 Dec 2026 04:54:23 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8 MARIADB_VERSION=1:10.11.20+maria~ubu2204 REPOSITORY=https://archive.mariadb.org/mariadb-10.11.20/repo/ubuntu/ jammy main main/debug
RUN set -ex; 	{ 		echo "mariadb-server" mysql-server/root_password password 'unused'; 		echo "mariadb-server" mysql-server/root_password_again password 'unused'; 	} | debconf-set-selections; 	apt-get update; 	mkdir -p /var/lib/mysql/mysql ; touch /var/lib/mysql/mysql/user.frm ; 	apt-get install -y --no-install-recommends mariadb-server="$MARIADB_VERSION" mariadb-backup socat 	; 	rm -rf /var/lib/apt/lists/*; 	rm -rf /var/lib/mysql /etc/mysql/mariadb.conf.d/50-mysqld_safe.cnf; 	mkdir -p /var/lib/mysql /run/mysqld; 	chown -R mysql:mysql /var/lib/mysql /run/mysqld; 	chmod 1777 /run/mysqld; 	find /etc/mysql/ -name '*.cnf' -print0 		| xargs -0 grep -lZE '^(bind-address|log|user\s)' 		| xargs -rt -0 sed -Ei 's/^(bind-address|log|user\s)/#&/'; 	printf "[mariadb]\nhost-cache-size=0\nskip-name-resolve\n" > /etc/mysql/mariadb.conf.d/05-skipcache.cnf; 	if [ -L /etc/mysql/my.cnf ]; then 		sed -i -e '/includedir/ {N;s/\(.*\)\n\(.*\)/\n\2\n\1/}' /etc/mysql/mariadb.cnf; 	fi # buildkit
# Wed, 16 Dec 2026 04:54:23 GMT
VOLUME [/var/lib/mysql]
# Wed, 16 Dec 2026 04:54:23 GMT
COPY healthcheck.sh /usr/local/bin/healthcheck.sh # buildkit
# Wed, 16 Dec 2026 04:54:24 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 04:54:24 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 04:54:24 GMT
EXPOSE map[3306/tcp:{}]
# Wed, 16 Dec 2026 04:54:24 GMT
CMD ["mariadbd"]
```

-	Layers:
	-	`sha256:d77e526f27167d6b060b29323c6428cc8d64c206d5b9b1c9b84be8492cc8c3f8`  
		Last Modified: Mon, 14 Dec 2026 21:35:52 GMT  
		Size: 34.8 MB (34830993 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:113b1daed18d527500a5bd0d256d33499a7a0881d84a63ec44620e3a3ca313e2`  
		Last Modified: Wed, 16 Dec 2026 04:55:01 GMT  
		Size: 1.7 KB (1720 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc132521b52214789dc0d27083ee6943f94580ca23c83a3e253a42b93ddcadbb`  
		Last Modified: Wed, 16 Dec 2026 04:55:01 GMT  
		Size: 6.0 MB (6044033 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e612672558df929716f5434fdbd5e9dc8715e1f333734bd7f51ceb23d82ec72`  
		Last Modified: Wed, 16 Dec 2026 04:55:01 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2496fadef47491d9b8ee06114e2dc42d7a555350557f41e0bb952fd0e6007e84`  
		Last Modified: Wed, 16 Dec 2026 04:55:01 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:12d989c827cf12803a0fcf719542582c609b9d1695e460c868056d004dd3c128`  
		Last Modified: Wed, 16 Dec 2026 04:55:04 GMT  
		Size: 73.8 MB (73812381 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:02ba47d6be3e83436c3420fe7bfefc8b6f3b9386395eace5ebe2740a218ff49e`  
		Last Modified: Wed, 16 Dec 2026 04:55:02 GMT  
		Size: 4.2 KB (4198 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ca3fa931cf20fdd88a70b7ea9365683d42529f915dcace68bcec38c2838b562`  
		Last Modified: Wed, 16 Dec 2026 04:55:02 GMT  
		Size: 8.5 KB (8459 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mariadb:10-jammy` - unknown; unknown

```console
$ docker pull mariadb@sha256:6c57fb4c37cc41b2d688fe1881548e4cd3c36bc3a4bd0615607ece852ce28de6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.8 MB (4846675 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7ae29ea37b8421821f6c2eb9ef7b86cc6b6021b11a0bd064cea39db17bd7390a`

```dockerfile
```

-	Layers:
	-	`sha256:20069945fbf8d262902668c43e1ea02ef9ed4a7489643cb336724930e2bb2374`  
		Last Modified: Wed, 16 Dec 2026 04:55:01 GMT  
		Size: 4.8 MB (4815858 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d95126c2be58999eaf782458b4c3c5460b6f57ff24fb584bcc8dc41f55f996c8`  
		Last Modified: Wed, 16 Dec 2026 04:55:01 GMT  
		Size: 30.8 KB (30817 bytes)  
		MIME: application/vnd.in-toto+json

### `mariadb:10-jammy` - linux; s390x

```console
$ docker pull mariadb@sha256:f08a9cdeeb8609db690e9b591688b3d6f5f85414dc2deaae7e397216f381d168
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **104.5 MB (104528914 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a6e13f411bd5e4b3b8b45346b6c3c879141d2b1924f6729d094628e994585c87`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mariadbd"]`

```dockerfile
# Mon, 14 Dec 2026 20:14:48 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:14:48 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:14:48 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:14:49 GMT
ADD file:30824c4c48e357fcf148e8ee0fe3cf5cf087fee59fee3fc774223970266785b5 in / 
# Mon, 14 Dec 2026 20:14:49 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 04:19:07 GMT
RUN groupadd -r mysql && useradd -r -g mysql mysql --home-dir /var/lib/mysql # buildkit
# Wed, 16 Dec 2026 04:19:17 GMT
ENV GOSU_VERSION=1.20
# Wed, 16 Dec 2026 04:19:17 GMT
ARG GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8
# Wed, 16 Dec 2026 04:19:17 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8
RUN set -eux; 	apt-get update; 	DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends 		ca-certificates 		gpg 		gpgv 		libjemalloc2 		libtcmalloc-minimal4 		pwgen 		tzdata 		xz-utils 		zstd ; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get install -y --no-install-recommends 		dirmngr 		gpg-agent 		wget; 	rm -rf /var/lib/apt/lists/*; 	dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -q -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -q -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 	GNUPGHOME="$(mktemp -d)"; 	export GNUPGHOME; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$GPG_KEYS"; 	gpg --batch --export "$GPG_KEYS" > /etc/apt/trusted.gpg.d/mariadb.gpg; 	if command -v gpgconf >/dev/null; then 		gpgconf --kill all; 	fi; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] ||	apt-mark manual $savedAptMark >/dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 16 Dec 2026 04:19:17 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 04:19:17 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 04:19:17 GMT
LABEL org.opencontainers.image.authors=MariaDB Community org.opencontainers.image.title=MariaDB Database org.opencontainers.image.description=MariaDB Database for relational SQL org.opencontainers.image.documentation=https://hub.docker.com/_/mariadb/ org.opencontainers.image.base.name=docker.io/library/ubuntu:jammy org.opencontainers.image.licenses=GPL-2.0 org.opencontainers.image.source=https://github.com/MariaDB/mariadb-docker org.opencontainers.image.vendor=MariaDB Community org.opencontainers.image.version=10.11.20 org.opencontainers.image.url=https://github.com/MariaDB/mariadb-docker
# Wed, 16 Dec 2026 04:19:17 GMT
ARG MARIADB_VERSION=1:10.11.20+maria~ubu2204
# Wed, 16 Dec 2026 04:19:17 GMT
ENV MARIADB_VERSION=1:10.11.20+maria~ubu2204
# Wed, 16 Dec 2026 04:19:17 GMT
ARG REPOSITORY=https://archive.mariadb.org/mariadb-10.11.20/repo/ubuntu/ jammy main main/debug
# Wed, 16 Dec 2026 04:19:17 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8 MARIADB_VERSION=1:10.11.20+maria~ubu2204 REPOSITORY=https://archive.mariadb.org/mariadb-10.11.20/repo/ubuntu/ jammy main main/debug
RUN set -e;	echo "deb ${REPOSITORY}" > /etc/apt/sources.list.d/mariadb.list; 	{ 		echo 'Package: *'; 		echo 'Pin: release o=MariaDB'; 		echo 'Pin-Priority: 999'; 	} > /etc/apt/preferences.d/mariadb # buildkit
# Wed, 16 Dec 2026 04:19:34 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8 MARIADB_VERSION=1:10.11.20+maria~ubu2204 REPOSITORY=https://archive.mariadb.org/mariadb-10.11.20/repo/ubuntu/ jammy main main/debug
RUN set -ex; 	{ 		echo "mariadb-server" mysql-server/root_password password 'unused'; 		echo "mariadb-server" mysql-server/root_password_again password 'unused'; 	} | debconf-set-selections; 	apt-get update; 	mkdir -p /var/lib/mysql/mysql ; touch /var/lib/mysql/mysql/user.frm ; 	apt-get install -y --no-install-recommends mariadb-server="$MARIADB_VERSION" mariadb-backup socat 	; 	rm -rf /var/lib/apt/lists/*; 	rm -rf /var/lib/mysql /etc/mysql/mariadb.conf.d/50-mysqld_safe.cnf; 	mkdir -p /var/lib/mysql /run/mysqld; 	chown -R mysql:mysql /var/lib/mysql /run/mysqld; 	chmod 1777 /run/mysqld; 	find /etc/mysql/ -name '*.cnf' -print0 		| xargs -0 grep -lZE '^(bind-address|log|user\s)' 		| xargs -rt -0 sed -Ei 's/^(bind-address|log|user\s)/#&/'; 	printf "[mariadb]\nhost-cache-size=0\nskip-name-resolve\n" > /etc/mysql/mariadb.conf.d/05-skipcache.cnf; 	if [ -L /etc/mysql/my.cnf ]; then 		sed -i -e '/includedir/ {N;s/\(.*\)\n\(.*\)/\n\2\n\1/}' /etc/mysql/mariadb.cnf; 	fi # buildkit
# Wed, 16 Dec 2026 04:19:34 GMT
VOLUME [/var/lib/mysql]
# Wed, 16 Dec 2026 04:19:35 GMT
COPY healthcheck.sh /usr/local/bin/healthcheck.sh # buildkit
# Wed, 16 Dec 2026 04:19:35 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 04:19:35 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 04:19:35 GMT
EXPOSE map[3306/tcp:{}]
# Wed, 16 Dec 2026 04:19:35 GMT
CMD ["mariadbd"]
```

-	Layers:
	-	`sha256:baf3956426b583406249fa33cb11a6b6f45d2739c7afe9bd83a5e028ed571c81`  
		Last Modified: Mon, 14 Dec 2026 21:36:04 GMT  
		Size: 28.3 MB (28347483 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:834b13d91118e68df1746955aaf8db3dca5a895ab5bbc0e54c632acdbf38893f`  
		Last Modified: Wed, 16 Dec 2026 04:20:03 GMT  
		Size: 1.7 KB (1720 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:109cb2443f96bcd29d8750210e9899a7d973b608f3652a2ae892c2b6e9dc1fac`  
		Last Modified: Wed, 16 Dec 2026 04:20:04 GMT  
		Size: 5.4 MB (5437044 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:038087d05dfbc654bad4c02043a1d1c243a069675a0a75e1c5acc51574d58044`  
		Last Modified: Wed, 16 Dec 2026 04:20:03 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:607dc7b92c0cc985d5be0353b8a8e956c40f097da4bb1ae6ef048d5a8eb430c3`  
		Last Modified: Wed, 16 Dec 2026 04:20:03 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:762bc196ef14b448602488a2896362cb42cf4b83d6bfb9f65797f2d2476822e7`  
		Last Modified: Wed, 16 Dec 2026 04:20:06 GMT  
		Size: 70.7 MB (70729560 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:867df623f6160abd839a9c9584e23a324b0d37c364798faec8f383166e578906`  
		Last Modified: Wed, 16 Dec 2026 04:20:04 GMT  
		Size: 4.2 KB (4198 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:df6ac8687b25c354023994701d791efc76e2a53b6d43645fe0247e4520ca5ea9`  
		Last Modified: Wed, 16 Dec 2026 04:20:04 GMT  
		Size: 8.5 KB (8459 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mariadb:10-jammy` - unknown; unknown

```console
$ docker pull mariadb@sha256:d2326da02511a529f17bf8d3e952c6668e4e989b6b06f958b8dec68b809398d4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.8 MB (4839126 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e5cbab5ee80c7a2a7ae75eebd8e9028632fcc0099a8a0b76779807607d0a063f`

```dockerfile
```

-	Layers:
	-	`sha256:c1b0389eda8366e90e754983f6f9d293f4c365f1da0b3096a32d9bc4011a1449`  
		Last Modified: Wed, 16 Dec 2026 04:20:03 GMT  
		Size: 4.8 MB (4808373 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1811755a62df7962440af4ca5030ea67bedd3f40b6c69168bd558dea6fb16aa3`  
		Last Modified: Wed, 16 Dec 2026 04:20:03 GMT  
		Size: 30.8 KB (30753 bytes)  
		MIME: application/vnd.in-toto+json
