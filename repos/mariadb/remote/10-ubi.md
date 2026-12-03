## `mariadb:10-ubi`

```console
$ docker pull mariadb@sha256:a4572a6e202938ac968a40ca9d86276ec17509259bb0ff8fc5cdc5162ac23e85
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

### `mariadb:10-ubi` - linux; amd64

```console
$ docker pull mariadb@sha256:994ffcef7fbc240abb2a2420c0f4655222ab468cfd0206a743d9e914ddc59bb5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **162.9 MB (162855488 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:64b236226adb2a2921bf2e62a708408fe816be4b84d73f81af5082fe6fc8fec8`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mariadbd"]`

```dockerfile
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL io.openshift.expose-services=""
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL io.openshift.tags="minimal rhel9"
# Tue, 01 Dec 2026 21:34:34 GMT
ENV container oci
# Tue, 01 Dec 2026 21:34:35 GMT
COPY dir:cefea1640d0cd83c49def4d0e273690664ab18d6cc555c6b6ac5c59329f13d3e in /      
# Tue, 01 Dec 2026 21:34:35 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Tue, 01 Dec 2026 21:34:35 GMT
CMD ["/bin/bash"]
# Tue, 01 Dec 2026 21:34:35 GMT
COPY dir:877b0093d6a5ad61a08e41aa06499ccc2ae5b34be4292b8d85cf877cc3a40721 in /usr/share/buildinfo/      
# Tue, 01 Dec 2026 21:34:35 GMT
COPY dir:877b0093d6a5ad61a08e41aa06499ccc2ae5b34be4292b8d85cf877cc3a40721 in /root/buildinfo/      
# Tue, 01 Dec 2026 21:34:36 GMT
LABEL "org.opencontainers.image.created"="2026-12-01T21:34:11Z" "org.opencontainers.image.revision"="145ee2bf4de5901056839f18b4fbc0cd018b3110" "build-date"="2026-12-01T21:34:11Z" "architecture"="x86_64" "vcs-ref"="145ee2bf4de5901056839f18b4fbc0cd018b3110" "vcs-type"="git" "release"="1796160797"org.opencontainers.image.created=2026-12-01T21:34:11Z,org.opencontainers.image.revision=145ee2bf4de5901056839f18b4fbc0cd018b3110
# Wed, 02 Dec 2026 20:00:40 GMT
COPY openssl-fips.conf /etc/pki/tls/openssl-fips.cnf # buildkit
# Wed, 02 Dec 2026 20:00:43 GMT
ENV OPENSSL_CONF=/etc/pki/tls/openssl-fips.cnf
# Wed, 02 Dec 2026 20:00:43 GMT
RUN microdnf install -y shadow-utils && 	groupadd --gid 999 -r mysql && 	useradd -r -g mysql mysql --home-dir /var/lib/mysql --uid 999 && 	microdnf remove -y shadow-utils && 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:00:43 GMT
ENV GOSU_VERSION=1.20
# Wed, 02 Dec 2026 20:00:48 GMT
RUN set -eux; 	rpmArch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$rpmArch" in 		aarch64) dpkgArch='arm64' ;; 		armv7*) dpkgArch='armhf' ;; 		i686) dpkgArch='i386' ;; 		ppc64le) dpkgArch='ppc64el' ;; 		s390x|riscv64) dpkgArch=$rpmArch ;; 		x86_64) dpkgArch='amd64' ;; 		*) echo >&2 "error: unknown/unsupported architecture '$rpmArch'"; exit 1 ;; 	esac; 	curl --fail --location --output /usr/local/bin/gosu https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch} ; 	curl --fail --location --output /usr/local/bin/gosu.asc https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch}.asc; 	GNUPGHOME="$(mktemp -d)"; 	export GNUPGHOME; 	microdnf install -y gnupg2; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	chmod a+x /usr/local/bin/gosu; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:00:48 GMT
COPY --chmod=0644 docker.cnf /etc/my.cnf.d/ # buildkit
# Wed, 02 Dec 2026 20:00:48 GMT
COPY MariaDB.repo /etc/yum.repos.d/ # buildkit
# Wed, 02 Dec 2026 20:00:48 GMT
LABEL name=MariaDB Server vendor=MariaDB Community version=10.11.20 release=Refer to Annotations org.opencontainers.image.{revision,source} summary=MariaDB Database description=MariaDB Database for relational SQL
# Wed, 02 Dec 2026 20:00:48 GMT
LABEL org.opencontainers.image.authors=MariaDB Community org.opencontainers.image.title=MariaDB Database org.opencontainers.image.description=MariaDB Database for relational SQL org.opencontainers.image.documentation=https://hub.docker.com/_/mariadb/ org.opencontainers.image.base.name=docker.io/redhat/ubi9-minimal org.opencontainers.image.licenses=GPL-2.0 org.opencontainers.image.source=https://github.com/MariaDB/mariadb-docker org.opencontainers.image.vendor=MariaDB Community org.opencontainers.image.version=10.11.20 org.opencontainers.image.url=https://github.com/MariaDB/mariadb-docker
# Wed, 02 Dec 2026 20:00:48 GMT
ARG MARIADB_VERSION=10.11.20
# Wed, 02 Dec 2026 20:00:48 GMT
ENV MARIADB_VERSION=10.11.20
# Wed, 02 Dec 2026 20:01:14 GMT
# ARGS: MARIADB_VERSION=10.11.20
RUN set -eux ; 	curl --fail https://dl.fedoraproject.org/pub/epel/RPM-GPG-KEY-EPEL-9 --output /tmp/epelkey.txt ; 	GNUPGHOME="$(mktemp -d)"; export GNUPGHOME ; 	gpg --batch --import /tmp/epelkey.txt ; 	gpg --batch --armor --export FF8AD1344597106ECE813B918A3872BF3228467C > /tmp/epelkey.txt ; 	rpmkeys --import /tmp/epelkey.txt ; 	curl --fail https://dl.fedoraproject.org/pub/epel/epel-release-latest-9.noarch.rpm --output /tmp/epel-release-latest-9.noarch.rpm ; 	rpm -K /tmp/epel-release-latest-9.noarch.rpm ; 	rpm -ivh /tmp/epel-release-latest-9.noarch.rpm ; 	rm /tmp/epelkey.txt /tmp/epel-release-latest-9.noarch.rpm ; 	curl --fail https://archive.mariadb.org/PublicKey --output /tmp/MariaDB-Server-GPG-KEY ; 	gpg --batch --import /tmp/MariaDB-Server-GPG-KEY; 	gpg --batch --armor --export 177F4010FE56CA3336300305F1656F24C74CD1D8 > /tmp/MariaDB-Server-GPG-KEY ; 	rpmkeys --import /tmp/MariaDB-Server-GPG-KEY ; 	rm -rf "$GNUPGHOME" /tmp/MariaDB-Server-GPG-KEY ; 	unset GNUPGHOME ; 	microdnf update -y ; 	microdnf reinstall -y tzdata ; 	microdnf install -y procps-ng zstd xz gzip tar jemalloc gperftools-libs pwgen pv util-linux-core ; 	mkdir -p /etc/mysql/conf.d /etc/mysql/mariadb.conf.d/ /var/lib/mysql/mysql /run/mariadb /usr/lib64/galera ; 	chmod ugo+rwx,o+t /run/mariadb ; 	microdnf install -y MariaDB-backup-${MARIADB_VERSION}  MariaDB-server-${MARIADB_VERSION} ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib/libgalera_smm.so ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib64/galera/libgalera_smm.so ; 	openssl list -providers | awk '/^\s*fips/{f=1} f && /status: active/{print "FIPS is active"; found=1; exit 0} END { if (!found) { print "FIPS is not active"; exit 1} }'; 	microdnf clean all ; 	rmdir /var/lib/mysql/mysql ; 	chown -R mysql:mysql /var/lib/mysql /run/mariadb ; 	mkdir /licenses ; 	ln -s /usr/share/doc/MariaDB-server-${MARIADB_VERSION}/COPYING /licenses/GPL-2 ; 	ln -s /usr/share/licenses /licenses/package-licenses ; 	ln -s Apache-2.0-license /licenses/gosu # buildkit
# Wed, 02 Dec 2026 20:01:14 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:01:15 GMT
# ARGS: MARIADB_VERSION=10.11.20
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 02 Dec 2026 20:01:15 GMT
COPY healthcheck.sh /usr/local/bin/healthcheck.sh # buildkit
# Wed, 02 Dec 2026 20:01:15 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:01:15 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:01:15 GMT
USER mysql
# Wed, 02 Dec 2026 20:01:15 GMT
EXPOSE map[3306/tcp:{}]
# Wed, 02 Dec 2026 20:01:15 GMT
CMD ["mariadbd"]
```

-	Layers:
	-	`sha256:37e6ece709553a41a568adc6b7d6d403df708d1face1f93b2dc00120a1047c16`  
		Last Modified: Tue, 01 Dec 2026 22:44:16 GMT  
		Size: 40.7 MB (40661795 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7a89836eadc743c5b615e4f913424949f0ad5892da992ae736e8bd1818b2b331`  
		Last Modified: Wed, 02 Dec 2026 20:01:32 GMT  
		Size: 284.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:78940ba22e2b74a46987a46baeaf4c5c768021582baef01c6e6ad0c7f0237d5b`  
		Last Modified: Wed, 02 Dec 2026 20:01:32 GMT  
		Size: 2.0 MB (1980598 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c00122f1df26b80dc61f8782cf57e673d012a773858ec4fdcb892d8f2dfac1fc`  
		Last Modified: Wed, 02 Dec 2026 20:01:32 GMT  
		Size: 8.3 MB (8349442 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84ab32a50a34e95826e619ebed934f2c59a41be2af1c597e520fbc250124aea2`  
		Last Modified: Wed, 02 Dec 2026 20:01:32 GMT  
		Size: 338.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:63fc6313984fe6d0c3813969f2f5a4397da627a3affd94ee1a54280010442157`  
		Last Modified: Wed, 02 Dec 2026 20:01:33 GMT  
		Size: 333.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c6847414499390b00e1a4cdb9dcf8abdf4ca0802a45569e193396fed19b1a5da`  
		Last Modified: Wed, 02 Dec 2026 20:01:36 GMT  
		Size: 111.8 MB (111849920 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:989932555271039820042df6c81092e00ca2fa659b719518ad5335e4095ae28b`  
		Last Modified: Wed, 02 Dec 2026 20:01:34 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ace5f87930cb193437df2db9b5807617e3e472902a482f9f7261a1cee57a72d`  
		Last Modified: Wed, 02 Dec 2026 20:01:34 GMT  
		Size: 4.2 KB (4201 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1c39e34d9995c9f66378452ddcda550a05ff0bbbdcbd03ed7ba1941f2917eecf`  
		Last Modified: Wed, 02 Dec 2026 20:01:34 GMT  
		Size: 8.5 KB (8461 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mariadb:10-ubi` - unknown; unknown

```console
$ docker pull mariadb@sha256:5d1b5ffdea9bff223f1b86b7b95b85eabb20fdcb0715f4d550a3e75084b6a99a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.8 MB (4754427 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:75dd3cb320f85159cde31fef71916437e71d7b3cc007b2e85ce69bb26d41c2fc`

```dockerfile
```

-	Layers:
	-	`sha256:b981154b319adac1c0cfd3e74b44ed3be6ed194a2e8ee0ae69ce67397bc29b54`  
		Last Modified: Wed, 02 Dec 2026 20:01:32 GMT  
		Size: 4.7 MB (4720758 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:148b8490dfb1ec4948ef26a20e8af5b16325fce89b671c93a098ee1c826081e8`  
		Last Modified: Wed, 02 Dec 2026 20:01:32 GMT  
		Size: 33.7 KB (33669 bytes)  
		MIME: application/vnd.in-toto+json

### `mariadb:10-ubi` - linux; arm64 variant v8

```console
$ docker pull mariadb@sha256:85aecf771b3a46160bcc171ffdc9a7191a881cb1e6d323c3bac9891cc1b6c24a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **158.3 MB (158282430 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f8100e790f2c84a6b06b32b5398581852dcb7a4fbc68abfebed18d733adc5d0c`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mariadbd"]`

```dockerfile
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL io.openshift.expose-services=""
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL io.openshift.tags="minimal rhel9"
# Tue, 01 Dec 2026 21:36:27 GMT
ENV container oci
# Tue, 01 Dec 2026 21:36:29 GMT
COPY dir:200dc58724adb187a6619a367a1d93bd80017990a771b394d66154ae2fbfab55 in /      
# Tue, 01 Dec 2026 21:36:29 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Tue, 01 Dec 2026 21:36:29 GMT
CMD ["/bin/bash"]
# Tue, 01 Dec 2026 21:36:29 GMT
COPY dir:c33ade21aa68008547b334989b4486efbcb45914f3222ecbb96170fe8a73a6dc in /usr/share/buildinfo/      
# Tue, 01 Dec 2026 21:36:30 GMT
COPY dir:c33ade21aa68008547b334989b4486efbcb45914f3222ecbb96170fe8a73a6dc in /root/buildinfo/      
# Tue, 01 Dec 2026 21:36:30 GMT
LABEL "org.opencontainers.image.created"="2026-12-01T21:35:56Z" "org.opencontainers.image.revision"="145ee2bf4de5901056839f18b4fbc0cd018b3110" "build-date"="2026-12-01T21:35:56Z" "architecture"="aarch64" "vcs-ref"="145ee2bf4de5901056839f18b4fbc0cd018b3110" "vcs-type"="git" "release"="1796160797"org.opencontainers.image.created=2026-12-01T21:35:56Z,org.opencontainers.image.revision=145ee2bf4de5901056839f18b4fbc0cd018b3110
# Wed, 02 Dec 2026 19:58:10 GMT
COPY openssl-fips.conf /etc/pki/tls/openssl-fips.cnf # buildkit
# Wed, 02 Dec 2026 19:58:14 GMT
ENV OPENSSL_CONF=/etc/pki/tls/openssl-fips.cnf
# Wed, 02 Dec 2026 19:58:14 GMT
RUN microdnf install -y shadow-utils && 	groupadd --gid 999 -r mysql && 	useradd -r -g mysql mysql --home-dir /var/lib/mysql --uid 999 && 	microdnf remove -y shadow-utils && 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 19:58:14 GMT
ENV GOSU_VERSION=1.20
# Wed, 02 Dec 2026 19:58:19 GMT
RUN set -eux; 	rpmArch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$rpmArch" in 		aarch64) dpkgArch='arm64' ;; 		armv7*) dpkgArch='armhf' ;; 		i686) dpkgArch='i386' ;; 		ppc64le) dpkgArch='ppc64el' ;; 		s390x|riscv64) dpkgArch=$rpmArch ;; 		x86_64) dpkgArch='amd64' ;; 		*) echo >&2 "error: unknown/unsupported architecture '$rpmArch'"; exit 1 ;; 	esac; 	curl --fail --location --output /usr/local/bin/gosu https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch} ; 	curl --fail --location --output /usr/local/bin/gosu.asc https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch}.asc; 	GNUPGHOME="$(mktemp -d)"; 	export GNUPGHOME; 	microdnf install -y gnupg2; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	chmod a+x /usr/local/bin/gosu; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 19:58:19 GMT
COPY --chmod=0644 docker.cnf /etc/my.cnf.d/ # buildkit
# Wed, 02 Dec 2026 19:58:19 GMT
COPY MariaDB.repo /etc/yum.repos.d/ # buildkit
# Wed, 02 Dec 2026 19:58:19 GMT
LABEL name=MariaDB Server vendor=MariaDB Community version=10.11.20 release=Refer to Annotations org.opencontainers.image.{revision,source} summary=MariaDB Database description=MariaDB Database for relational SQL
# Wed, 02 Dec 2026 19:58:19 GMT
LABEL org.opencontainers.image.authors=MariaDB Community org.opencontainers.image.title=MariaDB Database org.opencontainers.image.description=MariaDB Database for relational SQL org.opencontainers.image.documentation=https://hub.docker.com/_/mariadb/ org.opencontainers.image.base.name=docker.io/redhat/ubi9-minimal org.opencontainers.image.licenses=GPL-2.0 org.opencontainers.image.source=https://github.com/MariaDB/mariadb-docker org.opencontainers.image.vendor=MariaDB Community org.opencontainers.image.version=10.11.20 org.opencontainers.image.url=https://github.com/MariaDB/mariadb-docker
# Wed, 02 Dec 2026 19:58:19 GMT
ARG MARIADB_VERSION=10.11.20
# Wed, 02 Dec 2026 19:58:19 GMT
ENV MARIADB_VERSION=10.11.20
# Wed, 02 Dec 2026 19:58:56 GMT
# ARGS: MARIADB_VERSION=10.11.20
RUN set -eux ; 	curl --fail https://dl.fedoraproject.org/pub/epel/RPM-GPG-KEY-EPEL-9 --output /tmp/epelkey.txt ; 	GNUPGHOME="$(mktemp -d)"; export GNUPGHOME ; 	gpg --batch --import /tmp/epelkey.txt ; 	gpg --batch --armor --export FF8AD1344597106ECE813B918A3872BF3228467C > /tmp/epelkey.txt ; 	rpmkeys --import /tmp/epelkey.txt ; 	curl --fail https://dl.fedoraproject.org/pub/epel/epel-release-latest-9.noarch.rpm --output /tmp/epel-release-latest-9.noarch.rpm ; 	rpm -K /tmp/epel-release-latest-9.noarch.rpm ; 	rpm -ivh /tmp/epel-release-latest-9.noarch.rpm ; 	rm /tmp/epelkey.txt /tmp/epel-release-latest-9.noarch.rpm ; 	curl --fail https://archive.mariadb.org/PublicKey --output /tmp/MariaDB-Server-GPG-KEY ; 	gpg --batch --import /tmp/MariaDB-Server-GPG-KEY; 	gpg --batch --armor --export 177F4010FE56CA3336300305F1656F24C74CD1D8 > /tmp/MariaDB-Server-GPG-KEY ; 	rpmkeys --import /tmp/MariaDB-Server-GPG-KEY ; 	rm -rf "$GNUPGHOME" /tmp/MariaDB-Server-GPG-KEY ; 	unset GNUPGHOME ; 	microdnf update -y ; 	microdnf reinstall -y tzdata ; 	microdnf install -y procps-ng zstd xz gzip tar jemalloc gperftools-libs pwgen pv util-linux-core ; 	mkdir -p /etc/mysql/conf.d /etc/mysql/mariadb.conf.d/ /var/lib/mysql/mysql /run/mariadb /usr/lib64/galera ; 	chmod ugo+rwx,o+t /run/mariadb ; 	microdnf install -y MariaDB-backup-${MARIADB_VERSION}  MariaDB-server-${MARIADB_VERSION} ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib/libgalera_smm.so ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib64/galera/libgalera_smm.so ; 	openssl list -providers | awk '/^\s*fips/{f=1} f && /status: active/{print "FIPS is active"; found=1; exit 0} END { if (!found) { print "FIPS is not active"; exit 1} }'; 	microdnf clean all ; 	rmdir /var/lib/mysql/mysql ; 	chown -R mysql:mysql /var/lib/mysql /run/mariadb ; 	mkdir /licenses ; 	ln -s /usr/share/doc/MariaDB-server-${MARIADB_VERSION}/COPYING /licenses/GPL-2 ; 	ln -s /usr/share/licenses /licenses/package-licenses ; 	ln -s Apache-2.0-license /licenses/gosu # buildkit
# Wed, 02 Dec 2026 19:58:56 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 19:58:57 GMT
# ARGS: MARIADB_VERSION=10.11.20
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 02 Dec 2026 19:58:57 GMT
COPY healthcheck.sh /usr/local/bin/healthcheck.sh # buildkit
# Wed, 02 Dec 2026 19:58:57 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 19:58:57 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 19:58:57 GMT
USER mysql
# Wed, 02 Dec 2026 19:58:57 GMT
EXPOSE map[3306/tcp:{}]
# Wed, 02 Dec 2026 19:58:57 GMT
CMD ["mariadbd"]
```

-	Layers:
	-	`sha256:fe6ecc6aec5b275a2ab37dee9b2f1dc169506894a6dfd8862c2cebe9eb6f1670`  
		Last Modified: Wed, 02 Dec 2026 00:15:13 GMT  
		Size: 38.7 MB (38742815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55f1ea2f2d4a8ee915afcf9635caf9bfa83bd6175f040cd47076f30865793ec1`  
		Last Modified: Wed, 02 Dec 2026 19:59:17 GMT  
		Size: 285.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:866302d7f1b6d5507dd98e2514d45fbef1f146e6aadd6a26910a75c05a3a6f0e`  
		Last Modified: Wed, 02 Dec 2026 19:59:17 GMT  
		Size: 2.0 MB (1965870 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ae86ffe9de0ab771aefb847bc9ae108089d8195ece5d93fdfa65ab0566dcf65`  
		Last Modified: Wed, 02 Dec 2026 19:59:17 GMT  
		Size: 7.1 MB (7075895 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5fc7f46563dc65f8d6b4ffc10a4204f76de421fe3726378b1bf51cf9005f6582`  
		Last Modified: Wed, 02 Dec 2026 19:59:17 GMT  
		Size: 338.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f96b13f477108749181d23391cc0778fef8ac44f9186627b9b217e7c6490f514`  
		Last Modified: Wed, 02 Dec 2026 19:59:18 GMT  
		Size: 335.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dcaa86be83631166088de9a59e915f0db90c55169df680eecafab6ffd04dc98f`  
		Last Modified: Wed, 02 Dec 2026 19:59:21 GMT  
		Size: 110.5 MB (110484119 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:580c0af3ffd68f6d880195609ecb0f7a2c71d22a5519c8ee4ea620137324dc36`  
		Last Modified: Wed, 02 Dec 2026 19:59:18 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b8b9fdbca764c65acc629b035a2c9b55327caecc68573ef77483eed72caf9b7c`  
		Last Modified: Wed, 02 Dec 2026 19:59:18 GMT  
		Size: 4.2 KB (4199 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:44d7439a01e27e306eba78b82b52ecba84dc0b9797921189d33012b71b99d0ba`  
		Last Modified: Wed, 02 Dec 2026 19:59:19 GMT  
		Size: 8.5 KB (8458 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mariadb:10-ubi` - unknown; unknown

```console
$ docker pull mariadb@sha256:b0961279cb9357cc9a75598fcafe14f12ef3dc78b88e0cffe0120319a3d9254d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.8 MB (4751622 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:76f649fecd2c8d476b48dca40d3194f3c9a35a0689ad1e57648313a2343d2d11`

```dockerfile
```

-	Layers:
	-	`sha256:6b1ea3838d5e6741b43406d92269553ad25626c25019283a41f65fb6fc25eb8d`  
		Last Modified: Wed, 02 Dec 2026 19:59:17 GMT  
		Size: 4.7 MB (4717787 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ec1870ec292cfd5f6d3e636e885007b0423c78a783e09ec6152f4948986f5ec2`  
		Last Modified: Wed, 02 Dec 2026 19:59:17 GMT  
		Size: 33.8 KB (33835 bytes)  
		MIME: application/vnd.in-toto+json

### `mariadb:10-ubi` - linux; ppc64le

```console
$ docker pull mariadb@sha256:44780e446804f1806095e18262af00b9086515894befa01f7416dce20e7b4bdf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **172.9 MB (172905810 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:308e284d682d55c43456240a223a5dc7ca26200f8d0c7e0e2e1be1fd03b8b343`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mariadbd"]`

```dockerfile
# Tue, 01 Dec 2026 21:37:22 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 01 Dec 2026 21:37:22 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 01 Dec 2026 21:37:22 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 01 Dec 2026 21:37:22 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Tue, 01 Dec 2026 21:37:22 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 01 Dec 2026 21:37:22 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Tue, 01 Dec 2026 21:37:22 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 21:37:22 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 21:37:22 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Tue, 01 Dec 2026 21:37:22 GMT
LABEL io.openshift.expose-services=""
# Tue, 01 Dec 2026 21:37:22 GMT
LABEL io.openshift.tags="minimal rhel9"
# Tue, 01 Dec 2026 21:37:23 GMT
ENV container oci
# Tue, 01 Dec 2026 21:37:23 GMT
COPY dir:5016add4d2f8f2c9f05ff50c0b7b8a7e45c87ae377726f7084d31d5eb4390772 in /      
# Tue, 01 Dec 2026 21:37:24 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Tue, 01 Dec 2026 21:37:24 GMT
CMD ["/bin/bash"]
# Tue, 01 Dec 2026 21:37:24 GMT
COPY dir:63cc0b191cbb742f57631c403210eaab679d6b7c2fcfbc7d231b79c7877ab564 in /usr/share/buildinfo/      
# Tue, 01 Dec 2026 21:37:24 GMT
COPY dir:63cc0b191cbb742f57631c403210eaab679d6b7c2fcfbc7d231b79c7877ab564 in /root/buildinfo/      
# Tue, 01 Dec 2026 21:37:25 GMT
LABEL "org.opencontainers.image.created"="2026-12-01T21:37:00Z" "org.opencontainers.image.revision"="145ee2bf4de5901056839f18b4fbc0cd018b3110" "build-date"="2026-12-01T21:37:00Z" "architecture"="ppc64le" "vcs-ref"="145ee2bf4de5901056839f18b4fbc0cd018b3110" "vcs-type"="git" "release"="1796160797"org.opencontainers.image.created=2026-12-01T21:37:00Z,org.opencontainers.image.revision=145ee2bf4de5901056839f18b4fbc0cd018b3110
# Wed, 02 Dec 2026 20:17:47 GMT
COPY openssl-fips.conf /etc/pki/tls/openssl-fips.cnf # buildkit
# Wed, 02 Dec 2026 20:17:54 GMT
ENV OPENSSL_CONF=/etc/pki/tls/openssl-fips.cnf
# Wed, 02 Dec 2026 20:17:54 GMT
RUN microdnf install -y shadow-utils && 	groupadd --gid 999 -r mysql && 	useradd -r -g mysql mysql --home-dir /var/lib/mysql --uid 999 && 	microdnf remove -y shadow-utils && 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:17:54 GMT
ENV GOSU_VERSION=1.20
# Wed, 02 Dec 2026 20:18:02 GMT
RUN set -eux; 	rpmArch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$rpmArch" in 		aarch64) dpkgArch='arm64' ;; 		armv7*) dpkgArch='armhf' ;; 		i686) dpkgArch='i386' ;; 		ppc64le) dpkgArch='ppc64el' ;; 		s390x|riscv64) dpkgArch=$rpmArch ;; 		x86_64) dpkgArch='amd64' ;; 		*) echo >&2 "error: unknown/unsupported architecture '$rpmArch'"; exit 1 ;; 	esac; 	curl --fail --location --output /usr/local/bin/gosu https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch} ; 	curl --fail --location --output /usr/local/bin/gosu.asc https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch}.asc; 	GNUPGHOME="$(mktemp -d)"; 	export GNUPGHOME; 	microdnf install -y gnupg2; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	chmod a+x /usr/local/bin/gosu; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:25:19 GMT
COPY --chmod=0644 docker.cnf /etc/my.cnf.d/ # buildkit
# Wed, 02 Dec 2026 20:25:19 GMT
COPY MariaDB.repo /etc/yum.repos.d/ # buildkit
# Wed, 02 Dec 2026 20:25:19 GMT
LABEL name=MariaDB Server vendor=MariaDB Community version=10.11.20 release=Refer to Annotations org.opencontainers.image.{revision,source} summary=MariaDB Database description=MariaDB Database for relational SQL
# Wed, 02 Dec 2026 20:25:19 GMT
LABEL org.opencontainers.image.authors=MariaDB Community org.opencontainers.image.title=MariaDB Database org.opencontainers.image.description=MariaDB Database for relational SQL org.opencontainers.image.documentation=https://hub.docker.com/_/mariadb/ org.opencontainers.image.base.name=docker.io/redhat/ubi9-minimal org.opencontainers.image.licenses=GPL-2.0 org.opencontainers.image.source=https://github.com/MariaDB/mariadb-docker org.opencontainers.image.vendor=MariaDB Community org.opencontainers.image.version=10.11.20 org.opencontainers.image.url=https://github.com/MariaDB/mariadb-docker
# Wed, 02 Dec 2026 20:25:19 GMT
ARG MARIADB_VERSION=10.11.20
# Wed, 02 Dec 2026 20:25:19 GMT
ENV MARIADB_VERSION=10.11.20
# Wed, 02 Dec 2026 20:27:49 GMT
# ARGS: MARIADB_VERSION=10.11.20
RUN set -eux ; 	curl --fail https://dl.fedoraproject.org/pub/epel/RPM-GPG-KEY-EPEL-9 --output /tmp/epelkey.txt ; 	GNUPGHOME="$(mktemp -d)"; export GNUPGHOME ; 	gpg --batch --import /tmp/epelkey.txt ; 	gpg --batch --armor --export FF8AD1344597106ECE813B918A3872BF3228467C > /tmp/epelkey.txt ; 	rpmkeys --import /tmp/epelkey.txt ; 	curl --fail https://dl.fedoraproject.org/pub/epel/epel-release-latest-9.noarch.rpm --output /tmp/epel-release-latest-9.noarch.rpm ; 	rpm -K /tmp/epel-release-latest-9.noarch.rpm ; 	rpm -ivh /tmp/epel-release-latest-9.noarch.rpm ; 	rm /tmp/epelkey.txt /tmp/epel-release-latest-9.noarch.rpm ; 	curl --fail https://archive.mariadb.org/PublicKey --output /tmp/MariaDB-Server-GPG-KEY ; 	gpg --batch --import /tmp/MariaDB-Server-GPG-KEY; 	gpg --batch --armor --export 177F4010FE56CA3336300305F1656F24C74CD1D8 > /tmp/MariaDB-Server-GPG-KEY ; 	rpmkeys --import /tmp/MariaDB-Server-GPG-KEY ; 	rm -rf "$GNUPGHOME" /tmp/MariaDB-Server-GPG-KEY ; 	unset GNUPGHOME ; 	microdnf update -y ; 	microdnf reinstall -y tzdata ; 	microdnf install -y procps-ng zstd xz gzip tar jemalloc gperftools-libs pwgen pv util-linux-core ; 	mkdir -p /etc/mysql/conf.d /etc/mysql/mariadb.conf.d/ /var/lib/mysql/mysql /run/mariadb /usr/lib64/galera ; 	chmod ugo+rwx,o+t /run/mariadb ; 	microdnf install -y MariaDB-backup-${MARIADB_VERSION}  MariaDB-server-${MARIADB_VERSION} ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib/libgalera_smm.so ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib64/galera/libgalera_smm.so ; 	openssl list -providers | awk '/^\s*fips/{f=1} f && /status: active/{print "FIPS is active"; found=1; exit 0} END { if (!found) { print "FIPS is not active"; exit 1} }'; 	microdnf clean all ; 	rmdir /var/lib/mysql/mysql ; 	chown -R mysql:mysql /var/lib/mysql /run/mariadb ; 	mkdir /licenses ; 	ln -s /usr/share/doc/MariaDB-server-${MARIADB_VERSION}/COPYING /licenses/GPL-2 ; 	ln -s /usr/share/licenses /licenses/package-licenses ; 	ln -s Apache-2.0-license /licenses/gosu # buildkit
# Wed, 02 Dec 2026 20:27:49 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:27:50 GMT
# ARGS: MARIADB_VERSION=10.11.20
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 02 Dec 2026 20:27:50 GMT
COPY healthcheck.sh /usr/local/bin/healthcheck.sh # buildkit
# Wed, 02 Dec 2026 20:27:51 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:27:51 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:27:51 GMT
USER mysql
# Wed, 02 Dec 2026 20:27:51 GMT
EXPOSE map[3306/tcp:{}]
# Wed, 02 Dec 2026 20:27:51 GMT
CMD ["mariadbd"]
```

-	Layers:
	-	`sha256:ee79b787962d7bbe9d3ac3a09796a1096317192716bef39003059af1cf123111`  
		Last Modified: Wed, 02 Dec 2026 00:15:37 GMT  
		Size: 45.1 MB (45055537 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3c3bf6287120d4c82e56bc95a53f69713abc9aba98d2b4049e1c0425ba22efae`  
		Last Modified: Wed, 02 Dec 2026 20:25:02 GMT  
		Size: 284.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c653af22c92db848137b8e2fc22446ec6423353c3ec46635ddfef08d807c4600`  
		Last Modified: Wed, 02 Dec 2026 20:25:02 GMT  
		Size: 2.0 MB (1961177 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:56c107cbb755e1938a45f970c75c5ac07da9b4d603fe1f44410dbfb13ea71c42`  
		Last Modified: Wed, 02 Dec 2026 20:25:02 GMT  
		Size: 7.1 MB (7058343 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:272a0040b1aa7a7dcb518a982abe91016ff5c47f95448342d42a9c70d6ba2df5`  
		Last Modified: Wed, 02 Dec 2026 20:28:37 GMT  
		Size: 337.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b2a2295b09c063c0738842a8c8fa714591657400b808a0f19ae8779da796cae6`  
		Last Modified: Wed, 02 Dec 2026 20:28:37 GMT  
		Size: 336.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f603b93a0f57bb0a67123900c048fdf474563b9730857c59b3220b8cdc6e1fd1`  
		Last Modified: Wed, 02 Dec 2026 20:28:40 GMT  
		Size: 118.8 MB (118817024 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f1a7518f59afb3e57e9eec949cb82ea578683d8045eca9fc565e54829977889c`  
		Last Modified: Wed, 02 Dec 2026 20:28:37 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:595377eee6da3dc4c6310ada61ebe5d322bfa7ab44d729646f8ae4f7374b1009`  
		Last Modified: Wed, 02 Dec 2026 20:28:38 GMT  
		Size: 4.2 KB (4199 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:00ec7952e6e996b2819a1eccc4ed6940452916eb4fe78c41f08e849611f687c0`  
		Last Modified: Wed, 02 Dec 2026 20:28:38 GMT  
		Size: 8.5 KB (8457 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mariadb:10-ubi` - unknown; unknown

```console
$ docker pull mariadb@sha256:97a88e4ace4e48e6013436e89b8c0bcb62287babe402557a4ef92e9d5c64e834
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.7 MB (4746368 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f0a874fd88a7934d282c627e1cfdb9de54628d71322a03e35de88a34e8f73bcc`

```dockerfile
```

-	Layers:
	-	`sha256:8f0be60fcce5adb78c0b1dfdfcc29c4ffb6b6b5bbe719a44d0c91ffd33fef9ee`  
		Last Modified: Wed, 02 Dec 2026 20:28:37 GMT  
		Size: 4.7 MB (4713292 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b8ba3dcd38a65938131dcf580b9985f93a92aca6b3f2f4b4b1dd9094add3086c`  
		Last Modified: Wed, 02 Dec 2026 20:28:37 GMT  
		Size: 33.1 KB (33076 bytes)  
		MIME: application/vnd.in-toto+json

### `mariadb:10-ubi` - linux; s390x

```console
$ docker pull mariadb@sha256:7d4077b3ad50e6ebcac738a1efa4538b95ebe208838184bd8132831a7cffd802
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **159.8 MB (159843664 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:41373a06cf4f5c65a1dbcc80be712137e1366e713f373175dd81041578660236`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mariadbd"]`

```dockerfile
# Tue, 01 Dec 2026 21:42:15 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 01 Dec 2026 21:42:15 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 01 Dec 2026 21:42:15 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 01 Dec 2026 21:42:15 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Tue, 01 Dec 2026 21:42:15 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 01 Dec 2026 21:42:15 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Tue, 01 Dec 2026 21:42:15 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 21:42:15 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 21:42:15 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Tue, 01 Dec 2026 21:42:15 GMT
LABEL io.openshift.expose-services=""
# Tue, 01 Dec 2026 21:42:15 GMT
LABEL io.openshift.tags="minimal rhel9"
# Tue, 01 Dec 2026 21:42:15 GMT
ENV container oci
# Tue, 01 Dec 2026 21:42:16 GMT
COPY dir:2338dc94941f441be80bf2bb2aef690c413a0ac835aa836d74a79cec92049341 in /      
# Tue, 01 Dec 2026 21:42:16 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Tue, 01 Dec 2026 21:42:16 GMT
CMD ["/bin/bash"]
# Tue, 01 Dec 2026 21:42:17 GMT
COPY dir:45461fd3cae8ce67640d9131b2b48cb00ba84f1783d582f663274b86b75c4570 in /usr/share/buildinfo/      
# Tue, 01 Dec 2026 21:42:17 GMT
COPY dir:45461fd3cae8ce67640d9131b2b48cb00ba84f1783d582f663274b86b75c4570 in /root/buildinfo/      
# Tue, 01 Dec 2026 21:42:17 GMT
LABEL "org.opencontainers.image.created"="2026-12-01T21:41:25Z" "org.opencontainers.image.revision"="145ee2bf4de5901056839f18b4fbc0cd018b3110" "build-date"="2026-12-01T21:41:25Z" "architecture"="s390x" "vcs-ref"="145ee2bf4de5901056839f18b4fbc0cd018b3110" "vcs-type"="git" "release"="1796160797"org.opencontainers.image.created=2026-12-01T21:41:25Z,org.opencontainers.image.revision=145ee2bf4de5901056839f18b4fbc0cd018b3110
# Wed, 02 Dec 2026 19:59:07 GMT
COPY openssl-fips.conf /etc/pki/tls/openssl-fips.cnf # buildkit
# Wed, 02 Dec 2026 19:59:11 GMT
ENV OPENSSL_CONF=/etc/pki/tls/openssl-fips.cnf
# Wed, 02 Dec 2026 19:59:11 GMT
RUN microdnf install -y shadow-utils && 	groupadd --gid 999 -r mysql && 	useradd -r -g mysql mysql --home-dir /var/lib/mysql --uid 999 && 	microdnf remove -y shadow-utils && 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 19:59:11 GMT
ENV GOSU_VERSION=1.20
# Wed, 02 Dec 2026 19:59:16 GMT
RUN set -eux; 	rpmArch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$rpmArch" in 		aarch64) dpkgArch='arm64' ;; 		armv7*) dpkgArch='armhf' ;; 		i686) dpkgArch='i386' ;; 		ppc64le) dpkgArch='ppc64el' ;; 		s390x|riscv64) dpkgArch=$rpmArch ;; 		x86_64) dpkgArch='amd64' ;; 		*) echo >&2 "error: unknown/unsupported architecture '$rpmArch'"; exit 1 ;; 	esac; 	curl --fail --location --output /usr/local/bin/gosu https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch} ; 	curl --fail --location --output /usr/local/bin/gosu.asc https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch}.asc; 	GNUPGHOME="$(mktemp -d)"; 	export GNUPGHOME; 	microdnf install -y gnupg2; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	chmod a+x /usr/local/bin/gosu; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 19:59:16 GMT
COPY --chmod=0644 docker.cnf /etc/my.cnf.d/ # buildkit
# Wed, 02 Dec 2026 19:59:16 GMT
COPY MariaDB.repo /etc/yum.repos.d/ # buildkit
# Wed, 02 Dec 2026 19:59:16 GMT
LABEL name=MariaDB Server vendor=MariaDB Community version=10.11.20 release=Refer to Annotations org.opencontainers.image.{revision,source} summary=MariaDB Database description=MariaDB Database for relational SQL
# Wed, 02 Dec 2026 19:59:16 GMT
LABEL org.opencontainers.image.authors=MariaDB Community org.opencontainers.image.title=MariaDB Database org.opencontainers.image.description=MariaDB Database for relational SQL org.opencontainers.image.documentation=https://hub.docker.com/_/mariadb/ org.opencontainers.image.base.name=docker.io/redhat/ubi9-minimal org.opencontainers.image.licenses=GPL-2.0 org.opencontainers.image.source=https://github.com/MariaDB/mariadb-docker org.opencontainers.image.vendor=MariaDB Community org.opencontainers.image.version=10.11.20 org.opencontainers.image.url=https://github.com/MariaDB/mariadb-docker
# Wed, 02 Dec 2026 19:59:16 GMT
ARG MARIADB_VERSION=10.11.20
# Wed, 02 Dec 2026 19:59:16 GMT
ENV MARIADB_VERSION=10.11.20
# Wed, 02 Dec 2026 19:59:49 GMT
# ARGS: MARIADB_VERSION=10.11.20
RUN set -eux ; 	curl --fail https://dl.fedoraproject.org/pub/epel/RPM-GPG-KEY-EPEL-9 --output /tmp/epelkey.txt ; 	GNUPGHOME="$(mktemp -d)"; export GNUPGHOME ; 	gpg --batch --import /tmp/epelkey.txt ; 	gpg --batch --armor --export FF8AD1344597106ECE813B918A3872BF3228467C > /tmp/epelkey.txt ; 	rpmkeys --import /tmp/epelkey.txt ; 	curl --fail https://dl.fedoraproject.org/pub/epel/epel-release-latest-9.noarch.rpm --output /tmp/epel-release-latest-9.noarch.rpm ; 	rpm -K /tmp/epel-release-latest-9.noarch.rpm ; 	rpm -ivh /tmp/epel-release-latest-9.noarch.rpm ; 	rm /tmp/epelkey.txt /tmp/epel-release-latest-9.noarch.rpm ; 	curl --fail https://archive.mariadb.org/PublicKey --output /tmp/MariaDB-Server-GPG-KEY ; 	gpg --batch --import /tmp/MariaDB-Server-GPG-KEY; 	gpg --batch --armor --export 177F4010FE56CA3336300305F1656F24C74CD1D8 > /tmp/MariaDB-Server-GPG-KEY ; 	rpmkeys --import /tmp/MariaDB-Server-GPG-KEY ; 	rm -rf "$GNUPGHOME" /tmp/MariaDB-Server-GPG-KEY ; 	unset GNUPGHOME ; 	microdnf update -y ; 	microdnf reinstall -y tzdata ; 	microdnf install -y procps-ng zstd xz gzip tar jemalloc gperftools-libs pwgen pv util-linux-core ; 	mkdir -p /etc/mysql/conf.d /etc/mysql/mariadb.conf.d/ /var/lib/mysql/mysql /run/mariadb /usr/lib64/galera ; 	chmod ugo+rwx,o+t /run/mariadb ; 	microdnf install -y MariaDB-backup-${MARIADB_VERSION}  MariaDB-server-${MARIADB_VERSION} ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib/libgalera_smm.so ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib64/galera/libgalera_smm.so ; 	openssl list -providers | awk '/^\s*fips/{f=1} f && /status: active/{print "FIPS is active"; found=1; exit 0} END { if (!found) { print "FIPS is not active"; exit 1} }'; 	microdnf clean all ; 	rmdir /var/lib/mysql/mysql ; 	chown -R mysql:mysql /var/lib/mysql /run/mariadb ; 	mkdir /licenses ; 	ln -s /usr/share/doc/MariaDB-server-${MARIADB_VERSION}/COPYING /licenses/GPL-2 ; 	ln -s /usr/share/licenses /licenses/package-licenses ; 	ln -s Apache-2.0-license /licenses/gosu # buildkit
# Wed, 02 Dec 2026 19:59:49 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 19:59:49 GMT
# ARGS: MARIADB_VERSION=10.11.20
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 02 Dec 2026 19:59:49 GMT
COPY healthcheck.sh /usr/local/bin/healthcheck.sh # buildkit
# Wed, 02 Dec 2026 19:59:50 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 19:59:50 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 19:59:50 GMT
USER mysql
# Wed, 02 Dec 2026 19:59:50 GMT
EXPOSE map[3306/tcp:{}]
# Wed, 02 Dec 2026 19:59:50 GMT
CMD ["mariadbd"]
```

-	Layers:
	-	`sha256:15e5984013c41367309520f32ab9a78194940d84ebfb13c24de8234fa07412ce`  
		Last Modified: Wed, 02 Dec 2026 00:15:26 GMT  
		Size: 38.7 MB (38701367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7229b32d5777f7576a0812cfc7b229863fa26927da0ba04da431fb903a8911ae`  
		Last Modified: Wed, 02 Dec 2026 20:00:29 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:321ef28af26211861fc759d78cb8837a0a616440c77f77e31f75d9305e00349d`  
		Last Modified: Wed, 02 Dec 2026 20:00:28 GMT  
		Size: 2.0 MB (1983009 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7b51800158ffcc82326e7b8b221b1f27c4db339522e3ea24ebc1b9b8549a72de`  
		Last Modified: Wed, 02 Dec 2026 20:00:29 GMT  
		Size: 7.1 MB (7079683 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c21a8eac8b4e84c2b0b350e633f2c17b544506206e983ef672fd12712132d325`  
		Last Modified: Wed, 02 Dec 2026 20:00:30 GMT  
		Size: 337.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:09e2629f1f3b8c2ec5330fd02860b2fb15a8866871d09a4cdee880da4008d81a`  
		Last Modified: Wed, 02 Dec 2026 20:00:30 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6bea611dfec3992ba6b03c54f39cbe36ec41640414e586146e5ace0712dcac6`  
		Last Modified: Wed, 02 Dec 2026 20:00:33 GMT  
		Size: 112.1 MB (112065877 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:77928e2668877497587aa55eba6edebb0902beff3bed1e85b5c9ba48b3467732`  
		Last Modified: Wed, 02 Dec 2026 20:00:30 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:29c515c7feefc71f56a3e2f46a24c6b19cfe31023a9de1882697a30e8da450bb`  
		Last Modified: Wed, 02 Dec 2026 20:00:31 GMT  
		Size: 4.2 KB (4199 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9a4b1465a550d1e1eb9378dca4140b4682c39f637e4ba41d1b3578821dd8efda`  
		Last Modified: Wed, 02 Dec 2026 20:00:31 GMT  
		Size: 8.5 KB (8460 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mariadb:10-ubi` - unknown; unknown

```console
$ docker pull mariadb@sha256:004d4104364232fbbaaf6624257ddbc4b1b4bd7347d59ea3195060a08bafb6fe
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.7 MB (4739905 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:045b1bd80dd3ee211b8a3671ed1959f462629819d2d86eaacac23494b345e898`

```dockerfile
```

-	Layers:
	-	`sha256:2fd0028c041dd8027b0abe5ebe54f8d5142b457800c5e8e2bd27ac1fe1a6ae17`  
		Last Modified: Wed, 02 Dec 2026 20:00:30 GMT  
		Size: 4.7 MB (4707710 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:65cefd965418e295df9f3f25c6178ac556a8ac68c4f535c14ff5e4c9e152d5d2`  
		Last Modified: Wed, 02 Dec 2026 20:00:30 GMT  
		Size: 32.2 KB (32195 bytes)  
		MIME: application/vnd.in-toto+json
