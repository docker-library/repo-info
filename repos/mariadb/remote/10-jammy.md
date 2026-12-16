## `mariadb:10-jammy`

```console
$ docker pull mariadb@sha256:733515553577980834400aff5ed60d0596df4600f78f45b17323a14eeab9ef44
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
$ docker pull mariadb@sha256:725f7c42fe4297b8000f64d24234a0cab701e65865eee61e46ed7a503b726811
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **104.7 MB (104733906 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:84b16fe50d9455eab13964083614339e1a2a2bbc2633dc2c9c795a6b6edef31d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mariadbd"]`

```dockerfile
# Tue, 17 Nov 2026 09:18:24 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:18:24 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:18:24 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:18:27 GMT
ADD file:577abcbf057cdd5d520b6dbfa56d772c9fb1fa3dd63cb6db8942d63dfc9d902b in / 
# Tue, 17 Nov 2026 09:18:27 GMT
CMD ["/bin/bash"]
# Sat, 28 Nov 2026 06:00:48 GMT
RUN groupadd -r mysql && useradd -r -g mysql mysql --home-dir /var/lib/mysql # buildkit
# Sat, 28 Nov 2026 06:01:18 GMT
ENV GOSU_VERSION=1.20
# Sat, 28 Nov 2026 06:01:18 GMT
ARG GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8
# Sat, 28 Nov 2026 06:01:18 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8
RUN set -eux; 	apt-get update; 	DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends 		ca-certificates 		gpg 		gpgv 		libjemalloc2 		libtcmalloc-minimal4 		pwgen 		tzdata 		xz-utils 		zstd ; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get install -y --no-install-recommends 		dirmngr 		gpg-agent 		wget; 	rm -rf /var/lib/apt/lists/*; 	dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -q -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -q -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 	GNUPGHOME="$(mktemp -d)"; 	export GNUPGHOME; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$GPG_KEYS"; 	gpg --batch --export "$GPG_KEYS" > /etc/apt/trusted.gpg.d/mariadb.gpg; 	if command -v gpgconf >/dev/null; then 		gpgconf --kill all; 	fi; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] ||	apt-mark manual $savedAptMark >/dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Sat, 28 Nov 2026 06:01:18 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Sat, 28 Nov 2026 06:01:18 GMT
ENV LANG=C.UTF-8
# Sat, 28 Nov 2026 06:01:18 GMT
LABEL org.opencontainers.image.authors=MariaDB Community org.opencontainers.image.title=MariaDB Database org.opencontainers.image.description=MariaDB Database for relational SQL org.opencontainers.image.documentation=https://hub.docker.com/_/mariadb/ org.opencontainers.image.base.name=docker.io/library/ubuntu:jammy org.opencontainers.image.licenses=GPL-2.0 org.opencontainers.image.source=https://github.com/MariaDB/mariadb-docker org.opencontainers.image.vendor=MariaDB Community org.opencontainers.image.version=10.11.20 org.opencontainers.image.url=https://github.com/MariaDB/mariadb-docker
# Sat, 28 Nov 2026 06:01:18 GMT
ARG MARIADB_VERSION=1:10.11.20+maria~ubu2204
# Sat, 28 Nov 2026 06:01:18 GMT
ENV MARIADB_VERSION=1:10.11.20+maria~ubu2204
# Sat, 28 Nov 2026 06:01:18 GMT
ARG REPOSITORY=https://archive.mariadb.org/mariadb-10.11.20/repo/ubuntu/ jammy main main/debug
# Sat, 28 Nov 2026 06:01:19 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8 MARIADB_VERSION=1:10.11.20+maria~ubu2204 REPOSITORY=https://archive.mariadb.org/mariadb-10.11.20/repo/ubuntu/ jammy main main/debug
RUN set -e;	echo "deb ${REPOSITORY}" > /etc/apt/sources.list.d/mariadb.list; 	{ 		echo 'Package: *'; 		echo 'Pin: release o=MariaDB'; 		echo 'Pin-Priority: 999'; 	} > /etc/apt/preferences.d/mariadb # buildkit
# Sat, 28 Nov 2026 06:01:44 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8 MARIADB_VERSION=1:10.11.20+maria~ubu2204 REPOSITORY=https://archive.mariadb.org/mariadb-10.11.20/repo/ubuntu/ jammy main main/debug
RUN set -ex; 	{ 		echo "mariadb-server" mysql-server/root_password password 'unused'; 		echo "mariadb-server" mysql-server/root_password_again password 'unused'; 	} | debconf-set-selections; 	apt-get update; 	mkdir -p /var/lib/mysql/mysql ; touch /var/lib/mysql/mysql/user.frm ; 	apt-get install -y --no-install-recommends mariadb-server="$MARIADB_VERSION" mariadb-backup socat 	; 	rm -rf /var/lib/apt/lists/*; 	rm -rf /var/lib/mysql /etc/mysql/mariadb.conf.d/50-mysqld_safe.cnf; 	mkdir -p /var/lib/mysql /run/mysqld; 	chown -R mysql:mysql /var/lib/mysql /run/mysqld; 	chmod 1777 /run/mysqld; 	find /etc/mysql/ -name '*.cnf' -print0 		| xargs -0 grep -lZE '^(bind-address|log|user\s)' 		| xargs -rt -0 sed -Ei 's/^(bind-address|log|user\s)/#&/'; 	printf "[mariadb]\nhost-cache-size=0\nskip-name-resolve\n" > /etc/mysql/mariadb.conf.d/05-skipcache.cnf; 	if [ -L /etc/mysql/my.cnf ]; then 		sed -i -e '/includedir/ {N;s/\(.*\)\n\(.*\)/\n\2\n\1/}' /etc/mysql/mariadb.cnf; 	fi # buildkit
# Sat, 28 Nov 2026 06:01:44 GMT
VOLUME [/var/lib/mysql]
# Sat, 28 Nov 2026 06:01:44 GMT
COPY healthcheck.sh /usr/local/bin/healthcheck.sh # buildkit
# Sat, 28 Nov 2026 06:01:44 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 28 Nov 2026 06:01:44 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 28 Nov 2026 06:01:44 GMT
EXPOSE map[3306/tcp:{}]
# Sat, 28 Nov 2026 06:01:44 GMT
CMD ["mariadbd"]
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d40ea52ebca049f58459c2c733174795ccda5d0db90b9b83fc864fab506c702`  
		Last Modified: Sat, 28 Nov 2026 06:01:59 GMT  
		Size: 1.7 KB (1722 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:287ef6d65c3c16b6634bc6d02ea006c3651714e29903f516e18e3ba1526a6d51`  
		Last Modified: Sat, 28 Nov 2026 06:01:59 GMT  
		Size: 5.6 MB (5563887 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4cb7627880ac88c382184d691cd280a5aa1ba61d62c111e9ee0062889fb30477`  
		Last Modified: Sat, 28 Nov 2026 06:01:59 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:beaa8ce5cb6d09ba71ef09e126c79b28610575f9cec29789cccd61704be1c21f`  
		Last Modified: Sat, 28 Nov 2026 06:01:59 GMT  
		Size: 335.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c6d084dab77a603a41271971b6e5e9cd979b79f1bf52026cec47571c2659ad1c`  
		Last Modified: Sat, 28 Nov 2026 06:02:02 GMT  
		Size: 69.1 MB (69085372 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1a32ca5e0e739c15574f06551f1566428f200afb55f635025f771b59e167f664`  
		Last Modified: Sat, 28 Nov 2026 06:02:00 GMT  
		Size: 4.2 KB (4200 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d5401dc17d8d9014d137fe9415d0b6d90fa168767b8a44a181ecab72471f4c7`  
		Last Modified: Sat, 28 Nov 2026 06:02:00 GMT  
		Size: 8.5 KB (8459 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mariadb:10-jammy` - unknown; unknown

```console
$ docker pull mariadb@sha256:e2f443b4b9421b1ee60ba9116a08cb6a67663dc95d726022e3884cf84b86c298
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.8 MB (4815983 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:39ba82d94777aedd9ff15a62f267980140097ea7172cd38009ab96ae6249c8fb`

```dockerfile
```

-	Layers:
	-	`sha256:07ee280eadabdf11bb60ac84d098d59fbe925a86861ababe23be3af9b045f7dc`  
		Last Modified: Sat, 28 Nov 2026 06:01:59 GMT  
		Size: 4.8 MB (4785230 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:25de00a5c3723ae99c1c8f442e9bdea1344343da66346412b92a6692b6c4db9b`  
		Last Modified: Sat, 28 Nov 2026 06:01:58 GMT  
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
$ docker pull mariadb@sha256:b68c4943289c0249d15b8331b35c9aa5a276a59f0d468ff05ddc05aa5ff8abf5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **112.4 MB (112375495 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1ad2fb17249906f196794ea03b439c2e11c9f3504681f523038ebb1502673f1d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mariadbd"]`

```dockerfile
# Tue, 17 Nov 2026 09:20:22 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:20:22 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:20:22 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:20:25 GMT
ADD file:864e29ad8b1d92dce321e0401fe4ef4bbac836267e9967e73cb6394dc831cccb in / 
# Tue, 17 Nov 2026 09:20:26 GMT
CMD ["/bin/bash"]
# Sat, 28 Nov 2026 06:09:06 GMT
RUN groupadd -r mysql && useradd -r -g mysql mysql --home-dir /var/lib/mysql # buildkit
# Sat, 28 Nov 2026 06:10:06 GMT
ENV GOSU_VERSION=1.20
# Sat, 28 Nov 2026 06:10:06 GMT
ARG GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8
# Sat, 28 Nov 2026 06:10:06 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8
RUN set -eux; 	apt-get update; 	DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends 		ca-certificates 		gpg 		gpgv 		libjemalloc2 		libtcmalloc-minimal4 		pwgen 		tzdata 		xz-utils 		zstd ; 	savedAptMark="$(apt-mark showmanual)"; 	apt-get install -y --no-install-recommends 		dirmngr 		gpg-agent 		wget; 	rm -rf /var/lib/apt/lists/*; 	dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -q -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -q -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 	GNUPGHOME="$(mktemp -d)"; 	export GNUPGHOME; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$GPG_KEYS"; 	gpg --batch --export "$GPG_KEYS" > /etc/apt/trusted.gpg.d/mariadb.gpg; 	if command -v gpgconf >/dev/null; then 		gpgconf --kill all; 	fi; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] ||	apt-mark manual $savedAptMark >/dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Sat, 28 Nov 2026 06:10:07 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Sat, 28 Nov 2026 06:10:07 GMT
ENV LANG=C.UTF-8
# Sat, 28 Nov 2026 06:10:07 GMT
LABEL org.opencontainers.image.authors=MariaDB Community org.opencontainers.image.title=MariaDB Database org.opencontainers.image.description=MariaDB Database for relational SQL org.opencontainers.image.documentation=https://hub.docker.com/_/mariadb/ org.opencontainers.image.base.name=docker.io/library/ubuntu:jammy org.opencontainers.image.licenses=GPL-2.0 org.opencontainers.image.source=https://github.com/MariaDB/mariadb-docker org.opencontainers.image.vendor=MariaDB Community org.opencontainers.image.version=10.11.20 org.opencontainers.image.url=https://github.com/MariaDB/mariadb-docker
# Sat, 28 Nov 2026 06:10:07 GMT
ARG MARIADB_VERSION=1:10.11.20+maria~ubu2204
# Sat, 28 Nov 2026 06:10:07 GMT
ENV MARIADB_VERSION=1:10.11.20+maria~ubu2204
# Sat, 28 Nov 2026 06:10:07 GMT
ARG REPOSITORY=https://archive.mariadb.org/mariadb-10.11.20/repo/ubuntu/ jammy main main/debug
# Sat, 28 Nov 2026 06:10:07 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8 MARIADB_VERSION=1:10.11.20+maria~ubu2204 REPOSITORY=https://archive.mariadb.org/mariadb-10.11.20/repo/ubuntu/ jammy main main/debug
RUN set -e;	echo "deb ${REPOSITORY}" > /etc/apt/sources.list.d/mariadb.list; 	{ 		echo 'Package: *'; 		echo 'Pin: release o=MariaDB'; 		echo 'Pin-Priority: 999'; 	} > /etc/apt/preferences.d/mariadb # buildkit
# Sat, 28 Nov 2026 06:10:43 GMT
# ARGS: GPG_KEYS=177F4010FE56CA3336300305F1656F24C74CD1D8 MARIADB_VERSION=1:10.11.20+maria~ubu2204 REPOSITORY=https://archive.mariadb.org/mariadb-10.11.20/repo/ubuntu/ jammy main main/debug
RUN set -ex; 	{ 		echo "mariadb-server" mysql-server/root_password password 'unused'; 		echo "mariadb-server" mysql-server/root_password_again password 'unused'; 	} | debconf-set-selections; 	apt-get update; 	mkdir -p /var/lib/mysql/mysql ; touch /var/lib/mysql/mysql/user.frm ; 	apt-get install -y --no-install-recommends mariadb-server="$MARIADB_VERSION" mariadb-backup socat 	; 	rm -rf /var/lib/apt/lists/*; 	rm -rf /var/lib/mysql /etc/mysql/mariadb.conf.d/50-mysqld_safe.cnf; 	mkdir -p /var/lib/mysql /run/mysqld; 	chown -R mysql:mysql /var/lib/mysql /run/mysqld; 	chmod 1777 /run/mysqld; 	find /etc/mysql/ -name '*.cnf' -print0 		| xargs -0 grep -lZE '^(bind-address|log|user\s)' 		| xargs -rt -0 sed -Ei 's/^(bind-address|log|user\s)/#&/'; 	printf "[mariadb]\nhost-cache-size=0\nskip-name-resolve\n" > /etc/mysql/mariadb.conf.d/05-skipcache.cnf; 	if [ -L /etc/mysql/my.cnf ]; then 		sed -i -e '/includedir/ {N;s/\(.*\)\n\(.*\)/\n\2\n\1/}' /etc/mysql/mariadb.cnf; 	fi # buildkit
# Sat, 28 Nov 2026 06:10:43 GMT
VOLUME [/var/lib/mysql]
# Sat, 28 Nov 2026 06:10:43 GMT
COPY healthcheck.sh /usr/local/bin/healthcheck.sh # buildkit
# Sat, 28 Nov 2026 06:10:43 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 28 Nov 2026 06:10:43 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 28 Nov 2026 06:10:43 GMT
EXPOSE map[3306/tcp:{}]
# Sat, 28 Nov 2026 06:10:43 GMT
CMD ["mariadbd"]
```

-	Layers:
	-	`sha256:a7ab357fd9dc2ccd4042230501ebce1346ff82314b13a35f8a4382786359aba5`  
		Last Modified: Tue, 17 Nov 2026 10:29:26 GMT  
		Size: 35.0 MB (35021662 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:71f65441c64744292b4eabe61bebdb1f47f4c6b9723c6bab86875d67759f9756`  
		Last Modified: Sat, 28 Nov 2026 06:11:19 GMT  
		Size: 1.7 KB (1724 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61cf951be49cf0be384f003f2b0f03d5ee125f694ff9a031d1490fd9ecabad30`  
		Last Modified: Sat, 28 Nov 2026 06:11:19 GMT  
		Size: 6.1 MB (6058347 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5c00f988442ed22ed8f46874995202082c98c21da02c8ca69c43e2ae6816b0c`  
		Last Modified: Sat, 28 Nov 2026 06:11:19 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fb6e3cef795270e8308c723ec757e3609a05a4115a2c3cdcebca4e31f05412f3`  
		Last Modified: Sat, 28 Nov 2026 06:11:19 GMT  
		Size: 336.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:02962ceab4ad820f07f1ea75d3e9920a517305be8a265d012f2ac58b749951f6`  
		Last Modified: Sat, 28 Nov 2026 06:11:23 GMT  
		Size: 71.3 MB (71280648 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:41a6e7005cf95eaf624cbf5b4e117bcf59ed3827dbff00abd57ea2112e1a5424`  
		Last Modified: Sat, 28 Nov 2026 06:11:21 GMT  
		Size: 4.2 KB (4203 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:91c0b86764693245d1e0ab5722ea731172ae84f7f533ba518bee0933089e8f3a`  
		Last Modified: Sat, 28 Nov 2026 06:11:21 GMT  
		Size: 8.5 KB (8459 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mariadb:10-jammy` - unknown; unknown

```console
$ docker pull mariadb@sha256:b960279ec2ceb087c2ffc69bb4a5b7e1e3b9ddaa916503a03fca163e15504519
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.8 MB (4823855 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2d82554172069ea1f0175de1a34689b2d73af4dd5216065838a32b69e0f2b85d`

```dockerfile
```

-	Layers:
	-	`sha256:de683395f7e7701cb9df8a5f7dc08a954de4b90aad80d61cad94624f52248e1d`  
		Last Modified: Sat, 28 Nov 2026 06:11:19 GMT  
		Size: 4.8 MB (4793038 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b8bb33a616176adc4a8b09819d6b509b46ca0a1525b563ee5a030b6495c45439`  
		Last Modified: Sat, 28 Nov 2026 06:11:19 GMT  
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
