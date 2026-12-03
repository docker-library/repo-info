## `mariadb:11-ubi`

```console
$ docker pull mariadb@sha256:829a94ce4712d24f2ed889b2842fa2bcbb4c3a2674c4271631e0b226863882e5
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

### `mariadb:11-ubi` - linux; amd64

```console
$ docker pull mariadb@sha256:fb9aadb6418d37d4c0b1bc274116f9ad2afe4690ef1f2933286b585d5bef6ba6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **165.2 MB (165181875 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ccc24b7d6c21a18f920dc6ac9e723d5f3062bf2e90cf3aa57a1850376c278ad6`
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
# Wed, 02 Dec 2026 20:00:07 GMT
COPY openssl-fips.conf /etc/pki/tls/openssl-fips.cnf # buildkit
# Wed, 02 Dec 2026 20:00:11 GMT
ENV OPENSSL_CONF=/etc/pki/tls/openssl-fips.cnf
# Wed, 02 Dec 2026 20:00:11 GMT
RUN microdnf install -y shadow-utils && 	groupadd --gid 999 -r mysql && 	useradd -r -g mysql mysql --home-dir /var/lib/mysql --uid 999 && 	microdnf remove -y shadow-utils && 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:00:11 GMT
ENV GOSU_VERSION=1.20
# Wed, 02 Dec 2026 20:00:16 GMT
RUN set -eux; 	rpmArch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$rpmArch" in 		aarch64) dpkgArch='arm64' ;; 		armv7*) dpkgArch='armhf' ;; 		i686) dpkgArch='i386' ;; 		ppc64le) dpkgArch='ppc64el' ;; 		s390x|riscv64) dpkgArch=$rpmArch ;; 		x86_64) dpkgArch='amd64' ;; 		*) echo >&2 "error: unknown/unsupported architecture '$rpmArch'"; exit 1 ;; 	esac; 	curl --fail --location --output /usr/local/bin/gosu https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch} ; 	curl --fail --location --output /usr/local/bin/gosu.asc https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch}.asc; 	GNUPGHOME="$(mktemp -d)"; 	export GNUPGHOME; 	microdnf install -y gnupg2; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	chmod a+x /usr/local/bin/gosu; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:00:17 GMT
COPY --chmod=0644 docker.cnf /etc/my.cnf.d/ # buildkit
# Wed, 02 Dec 2026 20:00:17 GMT
COPY MariaDB.repo /etc/yum.repos.d/ # buildkit
# Wed, 02 Dec 2026 20:00:17 GMT
LABEL name=MariaDB Server vendor=MariaDB Community version=11.8.10 release=Refer to Annotations org.opencontainers.image.{revision,source} summary=MariaDB Database description=MariaDB Database for relational SQL
# Wed, 02 Dec 2026 20:00:17 GMT
LABEL org.opencontainers.image.authors=MariaDB Community org.opencontainers.image.title=MariaDB Database org.opencontainers.image.description=MariaDB Database for relational SQL org.opencontainers.image.documentation=https://hub.docker.com/_/mariadb/ org.opencontainers.image.base.name=docker.io/redhat/ubi9-minimal org.opencontainers.image.licenses=GPL-2.0 org.opencontainers.image.source=https://github.com/MariaDB/mariadb-docker org.opencontainers.image.vendor=MariaDB Community org.opencontainers.image.version=11.8.10 org.opencontainers.image.url=https://github.com/MariaDB/mariadb-docker
# Wed, 02 Dec 2026 20:00:17 GMT
ARG MARIADB_VERSION=11.8.10
# Wed, 02 Dec 2026 20:00:17 GMT
ENV MARIADB_VERSION=11.8.10
# Wed, 02 Dec 2026 20:00:43 GMT
# ARGS: MARIADB_VERSION=11.8.10
RUN set -eux ; 	curl --fail https://dl.fedoraproject.org/pub/epel/RPM-GPG-KEY-EPEL-9 --output /tmp/epelkey.txt ; 	GNUPGHOME="$(mktemp -d)"; export GNUPGHOME ; 	gpg --batch --import /tmp/epelkey.txt ; 	gpg --batch --armor --export FF8AD1344597106ECE813B918A3872BF3228467C > /tmp/epelkey.txt ; 	rpmkeys --import /tmp/epelkey.txt ; 	curl --fail https://dl.fedoraproject.org/pub/epel/epel-release-latest-9.noarch.rpm --output /tmp/epel-release-latest-9.noarch.rpm ; 	rpm -K /tmp/epel-release-latest-9.noarch.rpm ; 	rpm -ivh /tmp/epel-release-latest-9.noarch.rpm ; 	rm /tmp/epelkey.txt /tmp/epel-release-latest-9.noarch.rpm ; 	curl --fail https://archive.mariadb.org/PublicKey --output /tmp/MariaDB-Server-GPG-KEY ; 	gpg --batch --import /tmp/MariaDB-Server-GPG-KEY; 	gpg --batch --armor --export 177F4010FE56CA3336300305F1656F24C74CD1D8 > /tmp/MariaDB-Server-GPG-KEY ; 	rpmkeys --import /tmp/MariaDB-Server-GPG-KEY ; 	rm -rf "$GNUPGHOME" /tmp/MariaDB-Server-GPG-KEY ; 	unset GNUPGHOME ; 	microdnf update -y ; 	microdnf reinstall -y tzdata ; 	microdnf install -y procps-ng zstd xz gzip tar jemalloc gperftools-libs pwgen pv util-linux-core ; 	mkdir -p /etc/mysql/conf.d /etc/mysql/mariadb.conf.d/ /var/lib/mysql/mysql /run/mariadb /usr/lib64/galera ; 	chmod ugo+rwx,o+t /run/mariadb ; 	microdnf install -y MariaDB-backup-${MARIADB_VERSION}  MariaDB-server-${MARIADB_VERSION} ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib/libgalera_smm.so ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib64/galera/libgalera_smm.so ; 	openssl list -providers | awk '/^\s*fips/{f=1} f && /status: active/{print "FIPS is active"; found=1; exit 0} END { if (!found) { print "FIPS is not active"; exit 1} }'; 	microdnf clean all ; 	rmdir /var/lib/mysql/mysql ; 	chown -R mysql:mysql /var/lib/mysql /run/mariadb ; 	mkdir /licenses ; 	ln -s /usr/share/doc/MariaDB-server-${MARIADB_VERSION}/COPYING /licenses/GPL-2 ; 	ln -s /usr/share/licenses /licenses/package-licenses ; 	ln -s Apache-2.0-license /licenses/gosu # buildkit
# Wed, 02 Dec 2026 20:00:43 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:00:43 GMT
# ARGS: MARIADB_VERSION=11.8.10
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 02 Dec 2026 20:00:43 GMT
COPY healthcheck.sh /usr/local/bin/healthcheck.sh # buildkit
# Wed, 02 Dec 2026 20:00:43 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:00:43 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:00:43 GMT
USER mysql
# Wed, 02 Dec 2026 20:00:43 GMT
EXPOSE map[3306/tcp:{}]
# Wed, 02 Dec 2026 20:00:43 GMT
CMD ["mariadbd"]
```

-	Layers:
	-	`sha256:37e6ece709553a41a568adc6b7d6d403df708d1face1f93b2dc00120a1047c16`  
		Last Modified: Tue, 01 Dec 2026 22:44:16 GMT  
		Size: 40.7 MB (40661795 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cc500593fca382547fe467349a98596d13bb1082da8a04bef5d614ac58ac11a2`  
		Last Modified: Wed, 02 Dec 2026 20:01:03 GMT  
		Size: 280.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:946328204b40658fa92b323cd4e0688023bc0ded893c64b6025e80cbc7185fbf`  
		Last Modified: Wed, 02 Dec 2026 20:01:03 GMT  
		Size: 2.0 MB (1980586 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de0969f7d4d31476a9cbda8f45fcfa5f18c50b2110af8f1c41418ba7587e9c93`  
		Last Modified: Wed, 02 Dec 2026 20:01:03 GMT  
		Size: 8.3 MB (8349449 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:70bd40ba666d98aed87faa358ff7fd2a6acf644445a72d3a4e42d8f2a67f732f`  
		Last Modified: Wed, 02 Dec 2026 20:01:03 GMT  
		Size: 301.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab13f32c9a016fc6c01741da526a1e8faf0b8335d1dc5fb18c86d76aaee6cd00`  
		Last Modified: Wed, 02 Dec 2026 20:01:04 GMT  
		Size: 336.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9c6ee5db08d026146bfb7f7b3faaff5e4052c18b6b6adaaa750db51bc3988817`  
		Last Modified: Wed, 02 Dec 2026 20:01:06 GMT  
		Size: 114.2 MB (114176297 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e7bf6e7fa6a16f418b024c63405ab11862b4f7d866e8fd43b103beef3204cd5c`  
		Last Modified: Wed, 02 Dec 2026 20:01:04 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6cceca35c7d2529634e4ccf27799b464c6c8e7c57bf33a8d93691d37261b5a7e`  
		Last Modified: Wed, 02 Dec 2026 20:01:05 GMT  
		Size: 4.2 KB (4219 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b2c98055c631bb6a6f52f9fa9020ffaac57dca6db003a9ac86c817452640de8b`  
		Last Modified: Wed, 02 Dec 2026 20:01:05 GMT  
		Size: 8.5 KB (8496 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mariadb:11-ubi` - unknown; unknown

```console
$ docker pull mariadb@sha256:8fb657363959ae4f51994a721007f9e866e41b95ebfe6e984954fdeeed0011f2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.8 MB (4759791 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:80067090068987a15b4a4ed483c06624f5fc073990e99b98a7d40ef6e4298357`

```dockerfile
```

-	Layers:
	-	`sha256:0e1944a8cffc82af72ef4ac94469d4819970ebb26fd4678e902dbd75a05418f9`  
		Last Modified: Wed, 02 Dec 2026 20:01:03 GMT  
		Size: 4.7 MB (4726140 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:efffa13e7162a4341380a97243513b73c573db6aa4b319e00cc898a1205d8c8f`  
		Last Modified: Wed, 02 Dec 2026 20:01:03 GMT  
		Size: 33.7 KB (33651 bytes)  
		MIME: application/vnd.in-toto+json

### `mariadb:11-ubi` - linux; arm64 variant v8

```console
$ docker pull mariadb@sha256:835679b5f4dbf788cb35961957cc42086f48d2fb6054e1ec6b7152924ac4bc02
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **160.6 MB (160628832 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6838c4ad02c173460829f334d0e36b3bbbbc596b636df4070d37a38e24e5fb73`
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
# Wed, 02 Dec 2026 19:58:02 GMT
COPY openssl-fips.conf /etc/pki/tls/openssl-fips.cnf # buildkit
# Wed, 02 Dec 2026 19:58:06 GMT
ENV OPENSSL_CONF=/etc/pki/tls/openssl-fips.cnf
# Wed, 02 Dec 2026 19:58:06 GMT
RUN microdnf install -y shadow-utils && 	groupadd --gid 999 -r mysql && 	useradd -r -g mysql mysql --home-dir /var/lib/mysql --uid 999 && 	microdnf remove -y shadow-utils && 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 19:58:06 GMT
ENV GOSU_VERSION=1.20
# Wed, 02 Dec 2026 19:58:10 GMT
RUN set -eux; 	rpmArch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$rpmArch" in 		aarch64) dpkgArch='arm64' ;; 		armv7*) dpkgArch='armhf' ;; 		i686) dpkgArch='i386' ;; 		ppc64le) dpkgArch='ppc64el' ;; 		s390x|riscv64) dpkgArch=$rpmArch ;; 		x86_64) dpkgArch='amd64' ;; 		*) echo >&2 "error: unknown/unsupported architecture '$rpmArch'"; exit 1 ;; 	esac; 	curl --fail --location --output /usr/local/bin/gosu https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch} ; 	curl --fail --location --output /usr/local/bin/gosu.asc https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch}.asc; 	GNUPGHOME="$(mktemp -d)"; 	export GNUPGHOME; 	microdnf install -y gnupg2; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	chmod a+x /usr/local/bin/gosu; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 19:58:10 GMT
COPY --chmod=0644 docker.cnf /etc/my.cnf.d/ # buildkit
# Wed, 02 Dec 2026 19:58:10 GMT
COPY MariaDB.repo /etc/yum.repos.d/ # buildkit
# Wed, 02 Dec 2026 19:58:10 GMT
LABEL name=MariaDB Server vendor=MariaDB Community version=11.8.10 release=Refer to Annotations org.opencontainers.image.{revision,source} summary=MariaDB Database description=MariaDB Database for relational SQL
# Wed, 02 Dec 2026 19:58:10 GMT
LABEL org.opencontainers.image.authors=MariaDB Community org.opencontainers.image.title=MariaDB Database org.opencontainers.image.description=MariaDB Database for relational SQL org.opencontainers.image.documentation=https://hub.docker.com/_/mariadb/ org.opencontainers.image.base.name=docker.io/redhat/ubi9-minimal org.opencontainers.image.licenses=GPL-2.0 org.opencontainers.image.source=https://github.com/MariaDB/mariadb-docker org.opencontainers.image.vendor=MariaDB Community org.opencontainers.image.version=11.8.10 org.opencontainers.image.url=https://github.com/MariaDB/mariadb-docker
# Wed, 02 Dec 2026 19:58:10 GMT
ARG MARIADB_VERSION=11.8.10
# Wed, 02 Dec 2026 19:58:10 GMT
ENV MARIADB_VERSION=11.8.10
# Wed, 02 Dec 2026 19:58:41 GMT
# ARGS: MARIADB_VERSION=11.8.10
RUN set -eux ; 	curl --fail https://dl.fedoraproject.org/pub/epel/RPM-GPG-KEY-EPEL-9 --output /tmp/epelkey.txt ; 	GNUPGHOME="$(mktemp -d)"; export GNUPGHOME ; 	gpg --batch --import /tmp/epelkey.txt ; 	gpg --batch --armor --export FF8AD1344597106ECE813B918A3872BF3228467C > /tmp/epelkey.txt ; 	rpmkeys --import /tmp/epelkey.txt ; 	curl --fail https://dl.fedoraproject.org/pub/epel/epel-release-latest-9.noarch.rpm --output /tmp/epel-release-latest-9.noarch.rpm ; 	rpm -K /tmp/epel-release-latest-9.noarch.rpm ; 	rpm -ivh /tmp/epel-release-latest-9.noarch.rpm ; 	rm /tmp/epelkey.txt /tmp/epel-release-latest-9.noarch.rpm ; 	curl --fail https://archive.mariadb.org/PublicKey --output /tmp/MariaDB-Server-GPG-KEY ; 	gpg --batch --import /tmp/MariaDB-Server-GPG-KEY; 	gpg --batch --armor --export 177F4010FE56CA3336300305F1656F24C74CD1D8 > /tmp/MariaDB-Server-GPG-KEY ; 	rpmkeys --import /tmp/MariaDB-Server-GPG-KEY ; 	rm -rf "$GNUPGHOME" /tmp/MariaDB-Server-GPG-KEY ; 	unset GNUPGHOME ; 	microdnf update -y ; 	microdnf reinstall -y tzdata ; 	microdnf install -y procps-ng zstd xz gzip tar jemalloc gperftools-libs pwgen pv util-linux-core ; 	mkdir -p /etc/mysql/conf.d /etc/mysql/mariadb.conf.d/ /var/lib/mysql/mysql /run/mariadb /usr/lib64/galera ; 	chmod ugo+rwx,o+t /run/mariadb ; 	microdnf install -y MariaDB-backup-${MARIADB_VERSION}  MariaDB-server-${MARIADB_VERSION} ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib/libgalera_smm.so ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib64/galera/libgalera_smm.so ; 	openssl list -providers | awk '/^\s*fips/{f=1} f && /status: active/{print "FIPS is active"; found=1; exit 0} END { if (!found) { print "FIPS is not active"; exit 1} }'; 	microdnf clean all ; 	rmdir /var/lib/mysql/mysql ; 	chown -R mysql:mysql /var/lib/mysql /run/mariadb ; 	mkdir /licenses ; 	ln -s /usr/share/doc/MariaDB-server-${MARIADB_VERSION}/COPYING /licenses/GPL-2 ; 	ln -s /usr/share/licenses /licenses/package-licenses ; 	ln -s Apache-2.0-license /licenses/gosu # buildkit
# Wed, 02 Dec 2026 19:58:41 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 19:58:41 GMT
# ARGS: MARIADB_VERSION=11.8.10
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 02 Dec 2026 19:58:41 GMT
COPY healthcheck.sh /usr/local/bin/healthcheck.sh # buildkit
# Wed, 02 Dec 2026 19:58:41 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 19:58:41 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 19:58:41 GMT
USER mysql
# Wed, 02 Dec 2026 19:58:41 GMT
EXPOSE map[3306/tcp:{}]
# Wed, 02 Dec 2026 19:58:41 GMT
CMD ["mariadbd"]
```

-	Layers:
	-	`sha256:fe6ecc6aec5b275a2ab37dee9b2f1dc169506894a6dfd8862c2cebe9eb6f1670`  
		Last Modified: Wed, 02 Dec 2026 00:15:13 GMT  
		Size: 38.7 MB (38742815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:30d0ce704027dd4f3bb88c53c31b7b23d630ad8187120ef9f914f481d047a861`  
		Last Modified: Wed, 02 Dec 2026 19:58:58 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1047f7c22bcf0e23fd56f7c7a195834050a042834c9ebb10fc67ff7f037495c4`  
		Last Modified: Wed, 02 Dec 2026 19:59:01 GMT  
		Size: 2.0 MB (1965868 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:38c8363aa51366efd303025b7848a7b9690965ecc0e6d5e18e8339b6f013121e`  
		Last Modified: Wed, 02 Dec 2026 19:59:01 GMT  
		Size: 7.1 MB (7075904 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ea0f084d154ee786ee71e14f40fd4976b0c28222a007bcf65563ffa30975b3a4`  
		Last Modified: Wed, 02 Dec 2026 19:59:01 GMT  
		Size: 298.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:29fae2692e521f3a2fe8fe9d87bebb25ba16cec915311c248e07594bf301e57d`  
		Last Modified: Wed, 02 Dec 2026 19:59:01 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:86fd99960daefb34b7a7402e4eed0337b0cd365132fa3cb5660af8f49fa00202`  
		Last Modified: Wed, 02 Dec 2026 19:59:04 GMT  
		Size: 112.8 MB (112830504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b7695561a2c4ec72ec116a709f7eb0f7de08a63f634b53594d491e4ee2384739`  
		Last Modified: Wed, 02 Dec 2026 19:59:02 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:68770d30315ce131642a7d7f7979424bad831f62c7aee59d48c1fd29a5aef37b`  
		Last Modified: Wed, 02 Dec 2026 19:59:02 GMT  
		Size: 4.2 KB (4216 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c58016a7d1fee5bb5d6fc6829685201612023361436fc0e27560a8d6e3eafc1`  
		Last Modified: Wed, 02 Dec 2026 19:59:02 GMT  
		Size: 8.5 KB (8495 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mariadb:11-ubi` - unknown; unknown

```console
$ docker pull mariadb@sha256:d0f12b920cc2700cc9206ef3a4981fa3237ee4b265797bae203675568314bf6b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.8 MB (4756988 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2ffad476ed78863db915f901b6f34bf0f3f465cdc558a91216982a96e9ab69e4`

```dockerfile
```

-	Layers:
	-	`sha256:aa1254e8006bca8e863c60093304ab38fb9045bde30bc99bbabd2bdfc583e39b`  
		Last Modified: Wed, 02 Dec 2026 19:59:01 GMT  
		Size: 4.7 MB (4723169 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7747be15a9c047c91dd6cafb6888b6661325632e3b042e6ea95046f7085c351c`  
		Last Modified: Wed, 02 Dec 2026 19:59:01 GMT  
		Size: 33.8 KB (33819 bytes)  
		MIME: application/vnd.in-toto+json

### `mariadb:11-ubi` - linux; ppc64le

```console
$ docker pull mariadb@sha256:1d2cea0f49fc0c36d1a23ff64190e9f4fc5068a1aff2b644e1169b831c906a70
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **175.5 MB (175531058 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0a6116f9ec774a93e99b2f79f5efae2620d84d8debc76b74955ec4ce015abb33`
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
# Wed, 02 Dec 2026 20:18:03 GMT
COPY --chmod=0644 docker.cnf /etc/my.cnf.d/ # buildkit
# Wed, 02 Dec 2026 20:18:03 GMT
COPY MariaDB.repo /etc/yum.repos.d/ # buildkit
# Wed, 02 Dec 2026 20:18:03 GMT
LABEL name=MariaDB Server vendor=MariaDB Community version=11.8.10 release=Refer to Annotations org.opencontainers.image.{revision,source} summary=MariaDB Database description=MariaDB Database for relational SQL
# Wed, 02 Dec 2026 20:18:03 GMT
LABEL org.opencontainers.image.authors=MariaDB Community org.opencontainers.image.title=MariaDB Database org.opencontainers.image.description=MariaDB Database for relational SQL org.opencontainers.image.documentation=https://hub.docker.com/_/mariadb/ org.opencontainers.image.base.name=docker.io/redhat/ubi9-minimal org.opencontainers.image.licenses=GPL-2.0 org.opencontainers.image.source=https://github.com/MariaDB/mariadb-docker org.opencontainers.image.vendor=MariaDB Community org.opencontainers.image.version=11.8.10 org.opencontainers.image.url=https://github.com/MariaDB/mariadb-docker
# Wed, 02 Dec 2026 20:18:03 GMT
ARG MARIADB_VERSION=11.8.10
# Wed, 02 Dec 2026 20:18:03 GMT
ENV MARIADB_VERSION=11.8.10
# Wed, 02 Dec 2026 20:24:08 GMT
# ARGS: MARIADB_VERSION=11.8.10
RUN set -eux ; 	curl --fail https://dl.fedoraproject.org/pub/epel/RPM-GPG-KEY-EPEL-9 --output /tmp/epelkey.txt ; 	GNUPGHOME="$(mktemp -d)"; export GNUPGHOME ; 	gpg --batch --import /tmp/epelkey.txt ; 	gpg --batch --armor --export FF8AD1344597106ECE813B918A3872BF3228467C > /tmp/epelkey.txt ; 	rpmkeys --import /tmp/epelkey.txt ; 	curl --fail https://dl.fedoraproject.org/pub/epel/epel-release-latest-9.noarch.rpm --output /tmp/epel-release-latest-9.noarch.rpm ; 	rpm -K /tmp/epel-release-latest-9.noarch.rpm ; 	rpm -ivh /tmp/epel-release-latest-9.noarch.rpm ; 	rm /tmp/epelkey.txt /tmp/epel-release-latest-9.noarch.rpm ; 	curl --fail https://archive.mariadb.org/PublicKey --output /tmp/MariaDB-Server-GPG-KEY ; 	gpg --batch --import /tmp/MariaDB-Server-GPG-KEY; 	gpg --batch --armor --export 177F4010FE56CA3336300305F1656F24C74CD1D8 > /tmp/MariaDB-Server-GPG-KEY ; 	rpmkeys --import /tmp/MariaDB-Server-GPG-KEY ; 	rm -rf "$GNUPGHOME" /tmp/MariaDB-Server-GPG-KEY ; 	unset GNUPGHOME ; 	microdnf update -y ; 	microdnf reinstall -y tzdata ; 	microdnf install -y procps-ng zstd xz gzip tar jemalloc gperftools-libs pwgen pv util-linux-core ; 	mkdir -p /etc/mysql/conf.d /etc/mysql/mariadb.conf.d/ /var/lib/mysql/mysql /run/mariadb /usr/lib64/galera ; 	chmod ugo+rwx,o+t /run/mariadb ; 	microdnf install -y MariaDB-backup-${MARIADB_VERSION}  MariaDB-server-${MARIADB_VERSION} ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib/libgalera_smm.so ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib64/galera/libgalera_smm.so ; 	openssl list -providers | awk '/^\s*fips/{f=1} f && /status: active/{print "FIPS is active"; found=1; exit 0} END { if (!found) { print "FIPS is not active"; exit 1} }'; 	microdnf clean all ; 	rmdir /var/lib/mysql/mysql ; 	chown -R mysql:mysql /var/lib/mysql /run/mariadb ; 	mkdir /licenses ; 	ln -s /usr/share/doc/MariaDB-server-${MARIADB_VERSION}/COPYING /licenses/GPL-2 ; 	ln -s /usr/share/licenses /licenses/package-licenses ; 	ln -s Apache-2.0-license /licenses/gosu # buildkit
# Wed, 02 Dec 2026 20:24:08 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:24:08 GMT
# ARGS: MARIADB_VERSION=11.8.10
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 02 Dec 2026 20:24:09 GMT
COPY healthcheck.sh /usr/local/bin/healthcheck.sh # buildkit
# Wed, 02 Dec 2026 20:24:10 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:24:10 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:24:10 GMT
USER mysql
# Wed, 02 Dec 2026 20:24:10 GMT
EXPOSE map[3306/tcp:{}]
# Wed, 02 Dec 2026 20:24:10 GMT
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
	-	`sha256:46df95d7c6ba8b88b25294ec45a4f2d7d9457828a2ad7b0969ad886c326cb2a9`  
		Last Modified: Wed, 02 Dec 2026 20:25:02 GMT  
		Size: 299.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:358b49a0ced431dccedbfa7c987725906ca1d7abb18d83bcba364e556e113f2b`  
		Last Modified: Wed, 02 Dec 2026 20:25:03 GMT  
		Size: 336.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1e8434d9c059fb6b845ffb3506b0a68af5d05ecce0651e4adcc77b88d32b5028`  
		Last Modified: Wed, 02 Dec 2026 20:25:06 GMT  
		Size: 121.4 MB (121442253 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24ea3a9e6b45ca198a72d30ba7fef7801d165440d27f4b13c48a2e3b9f81a407`  
		Last Modified: Wed, 02 Dec 2026 20:25:03 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c48abb06f001cea1b84e6000acfacd6b16bee6cd4aaf837d734215749f5608c0`  
		Last Modified: Wed, 02 Dec 2026 20:25:03 GMT  
		Size: 4.2 KB (4217 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:129d19a01e25d83e245e73965efbb43e4e9e4b7493d268d80e5eb0d134193504`  
		Last Modified: Wed, 02 Dec 2026 20:25:04 GMT  
		Size: 8.5 KB (8496 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mariadb:11-ubi` - unknown; unknown

```console
$ docker pull mariadb@sha256:45a2efa66ad4f67db8f528e9fde2a309d2e10b287aeab630b5ccd78105f3f1dd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.8 MB (4752382 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7442bf36f75f766dd2e7808195ec9b9235f7803c2cc121ed1519a66c0c38c42a`

```dockerfile
```

-	Layers:
	-	`sha256:138a59b798583a3d9a4f6dd885894a18b194183798beeca807821a701aec0f2b`  
		Last Modified: Wed, 02 Dec 2026 20:25:02 GMT  
		Size: 4.7 MB (4718674 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f5c008a648fa5c70417b47402be22a5dff16b77fdcabbaf3d8677bce278eba39`  
		Last Modified: Wed, 02 Dec 2026 20:25:02 GMT  
		Size: 33.7 KB (33708 bytes)  
		MIME: application/vnd.in-toto+json

### `mariadb:11-ubi` - linux; s390x

```console
$ docker pull mariadb@sha256:a1e8581e143962cd277369695bddf854d9fee7cf6d0e578edc845cbc40044ce0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **162.4 MB (162396038 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:83a12bad2ec0de134d550d2893047e02c9a9c4f8d19e96db4715b4e1faea8d7c`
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
# Wed, 02 Dec 2026 19:57:07 GMT
COPY openssl-fips.conf /etc/pki/tls/openssl-fips.cnf # buildkit
# Wed, 02 Dec 2026 19:57:11 GMT
ENV OPENSSL_CONF=/etc/pki/tls/openssl-fips.cnf
# Wed, 02 Dec 2026 19:57:11 GMT
RUN microdnf install -y shadow-utils && 	groupadd --gid 999 -r mysql && 	useradd -r -g mysql mysql --home-dir /var/lib/mysql --uid 999 && 	microdnf remove -y shadow-utils && 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 19:57:11 GMT
ENV GOSU_VERSION=1.20
# Wed, 02 Dec 2026 19:57:16 GMT
RUN set -eux; 	rpmArch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$rpmArch" in 		aarch64) dpkgArch='arm64' ;; 		armv7*) dpkgArch='armhf' ;; 		i686) dpkgArch='i386' ;; 		ppc64le) dpkgArch='ppc64el' ;; 		s390x|riscv64) dpkgArch=$rpmArch ;; 		x86_64) dpkgArch='amd64' ;; 		*) echo >&2 "error: unknown/unsupported architecture '$rpmArch'"; exit 1 ;; 	esac; 	curl --fail --location --output /usr/local/bin/gosu https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch} ; 	curl --fail --location --output /usr/local/bin/gosu.asc https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch}.asc; 	GNUPGHOME="$(mktemp -d)"; 	export GNUPGHOME; 	microdnf install -y gnupg2; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	chmod a+x /usr/local/bin/gosu; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 19:57:17 GMT
COPY --chmod=0644 docker.cnf /etc/my.cnf.d/ # buildkit
# Wed, 02 Dec 2026 19:57:17 GMT
COPY MariaDB.repo /etc/yum.repos.d/ # buildkit
# Wed, 02 Dec 2026 19:57:17 GMT
LABEL name=MariaDB Server vendor=MariaDB Community version=11.8.10 release=Refer to Annotations org.opencontainers.image.{revision,source} summary=MariaDB Database description=MariaDB Database for relational SQL
# Wed, 02 Dec 2026 19:57:17 GMT
LABEL org.opencontainers.image.authors=MariaDB Community org.opencontainers.image.title=MariaDB Database org.opencontainers.image.description=MariaDB Database for relational SQL org.opencontainers.image.documentation=https://hub.docker.com/_/mariadb/ org.opencontainers.image.base.name=docker.io/redhat/ubi9-minimal org.opencontainers.image.licenses=GPL-2.0 org.opencontainers.image.source=https://github.com/MariaDB/mariadb-docker org.opencontainers.image.vendor=MariaDB Community org.opencontainers.image.version=11.8.10 org.opencontainers.image.url=https://github.com/MariaDB/mariadb-docker
# Wed, 02 Dec 2026 19:57:17 GMT
ARG MARIADB_VERSION=11.8.10
# Wed, 02 Dec 2026 19:57:17 GMT
ENV MARIADB_VERSION=11.8.10
# Wed, 02 Dec 2026 19:57:57 GMT
# ARGS: MARIADB_VERSION=11.8.10
RUN set -eux ; 	curl --fail https://dl.fedoraproject.org/pub/epel/RPM-GPG-KEY-EPEL-9 --output /tmp/epelkey.txt ; 	GNUPGHOME="$(mktemp -d)"; export GNUPGHOME ; 	gpg --batch --import /tmp/epelkey.txt ; 	gpg --batch --armor --export FF8AD1344597106ECE813B918A3872BF3228467C > /tmp/epelkey.txt ; 	rpmkeys --import /tmp/epelkey.txt ; 	curl --fail https://dl.fedoraproject.org/pub/epel/epel-release-latest-9.noarch.rpm --output /tmp/epel-release-latest-9.noarch.rpm ; 	rpm -K /tmp/epel-release-latest-9.noarch.rpm ; 	rpm -ivh /tmp/epel-release-latest-9.noarch.rpm ; 	rm /tmp/epelkey.txt /tmp/epel-release-latest-9.noarch.rpm ; 	curl --fail https://archive.mariadb.org/PublicKey --output /tmp/MariaDB-Server-GPG-KEY ; 	gpg --batch --import /tmp/MariaDB-Server-GPG-KEY; 	gpg --batch --armor --export 177F4010FE56CA3336300305F1656F24C74CD1D8 > /tmp/MariaDB-Server-GPG-KEY ; 	rpmkeys --import /tmp/MariaDB-Server-GPG-KEY ; 	rm -rf "$GNUPGHOME" /tmp/MariaDB-Server-GPG-KEY ; 	unset GNUPGHOME ; 	microdnf update -y ; 	microdnf reinstall -y tzdata ; 	microdnf install -y procps-ng zstd xz gzip tar jemalloc gperftools-libs pwgen pv util-linux-core ; 	mkdir -p /etc/mysql/conf.d /etc/mysql/mariadb.conf.d/ /var/lib/mysql/mysql /run/mariadb /usr/lib64/galera ; 	chmod ugo+rwx,o+t /run/mariadb ; 	microdnf install -y MariaDB-backup-${MARIADB_VERSION}  MariaDB-server-${MARIADB_VERSION} ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib/libgalera_smm.so ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib64/galera/libgalera_smm.so ; 	openssl list -providers | awk '/^\s*fips/{f=1} f && /status: active/{print "FIPS is active"; found=1; exit 0} END { if (!found) { print "FIPS is not active"; exit 1} }'; 	microdnf clean all ; 	rmdir /var/lib/mysql/mysql ; 	chown -R mysql:mysql /var/lib/mysql /run/mariadb ; 	mkdir /licenses ; 	ln -s /usr/share/doc/MariaDB-server-${MARIADB_VERSION}/COPYING /licenses/GPL-2 ; 	ln -s /usr/share/licenses /licenses/package-licenses ; 	ln -s Apache-2.0-license /licenses/gosu # buildkit
# Wed, 02 Dec 2026 19:57:57 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 19:57:58 GMT
# ARGS: MARIADB_VERSION=11.8.10
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 02 Dec 2026 19:57:59 GMT
COPY healthcheck.sh /usr/local/bin/healthcheck.sh # buildkit
# Wed, 02 Dec 2026 19:57:59 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 19:57:59 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 19:57:59 GMT
USER mysql
# Wed, 02 Dec 2026 19:57:59 GMT
EXPOSE map[3306/tcp:{}]
# Wed, 02 Dec 2026 19:57:59 GMT
CMD ["mariadbd"]
```

-	Layers:
	-	`sha256:15e5984013c41367309520f32ab9a78194940d84ebfb13c24de8234fa07412ce`  
		Last Modified: Wed, 02 Dec 2026 00:15:26 GMT  
		Size: 38.7 MB (38701367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e6553b3c5d87ee5d0eda1d676a47119cecbb8f82c983725d499ee3baca6e136`  
		Last Modified: Wed, 02 Dec 2026 19:58:45 GMT  
		Size: 283.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8293e2481a2ed4ba6c22ac143179bfa4eccd88f27ea2b8fcffa322da83f20736`  
		Last Modified: Wed, 02 Dec 2026 19:58:45 GMT  
		Size: 2.0 MB (1983004 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:66ed4134b7df78cd997f66eb02cc37d1d45c841d5c3fd31e7cc1b63dd9298bbf`  
		Last Modified: Wed, 02 Dec 2026 19:58:45 GMT  
		Size: 7.1 MB (7079681 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1e9d3189f90f2fba81538866d5e93c46d44ee30de61c84885c2bda95a0f14552`  
		Last Modified: Wed, 02 Dec 2026 19:58:44 GMT  
		Size: 299.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c61ef53d1fbbf388d264949ed23645cd5d852ef4966007f0737864bd57ebab0e`  
		Last Modified: Wed, 02 Dec 2026 19:58:45 GMT  
		Size: 333.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3af6cfbfa26560b730b1886b71bf1876e640bba197c3c59e466a1769c5ee50b3`  
		Last Modified: Wed, 02 Dec 2026 19:58:48 GMT  
		Size: 114.6 MB (114618245 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:01fd83052e3e8f4439be5922c858e2f64e707926f2f67663f09d6a75e9295292`  
		Last Modified: Wed, 02 Dec 2026 19:58:46 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:73dba5aa2ba5fa8ccab9a0a9dfef510006f56234e6d26e176d20531fc8bfe37a`  
		Last Modified: Wed, 02 Dec 2026 19:58:46 GMT  
		Size: 4.2 KB (4216 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:df4420b07c9c054624774013a1f634502e8c0112cd15ef1ff4d1fcd0a7e94038`  
		Last Modified: Wed, 02 Dec 2026 19:58:47 GMT  
		Size: 8.5 KB (8494 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mariadb:11-ubi` - unknown; unknown

```console
$ docker pull mariadb@sha256:06c8f219daad84e8ea57e1e6c6650f91e3f415e7f4cee5a8680100567d12a9a8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.7 MB (4746744 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:49f9bcf8e0df329271e7df7d5825e1e484452142b91fe18f3bd7aff3d30798cd`

```dockerfile
```

-	Layers:
	-	`sha256:74a71ff343d37ebb7c7fde62a482370ccbdddaef7c130c3fbca87e8b3099641b`  
		Last Modified: Wed, 02 Dec 2026 19:58:45 GMT  
		Size: 4.7 MB (4713092 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:45ffc33f8dc727f03b541e5c2a1f2861408dd386a96a550ba281b18b1b185afc`  
		Last Modified: Wed, 02 Dec 2026 19:58:44 GMT  
		Size: 33.7 KB (33652 bytes)  
		MIME: application/vnd.in-toto+json
