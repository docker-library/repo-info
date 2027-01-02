## `mariadb:lts-ubi10`

```console
$ docker pull mariadb@sha256:9a151263198cb1b6761a717f6ef874066b38589fb3d7c581d8bbb3f94ca0a1a5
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

### `mariadb:lts-ubi10` - linux; amd64

```console
$ docker pull mariadb@sha256:e1c843fb2d390671f7b7f45de192d6349b8c1d90a32f4ceb5f088bbf538f449d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **167.5 MB (167524850 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:18611c5552fba66ab08ef8d0ef03b0fcf657ba2ae76c14cef54a7096733db396`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mariadbd"]`

```dockerfile
# Tue, 22 Dec 2026 11:29:01 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Tue, 22 Dec 2026 11:29:01 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 22 Dec 2026 11:29:01 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 22 Dec 2026 11:29:01 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 22 Dec 2026 11:29:01 GMT
LABEL com.redhat.component="ubi10-minimal-container"       name="ubi10/ubi-minimal"       version="10.3"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       distribution-scope="public"
# Tue, 22 Dec 2026 11:29:01 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 22 Dec 2026 11:29:01 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 10."
# Tue, 22 Dec 2026 11:29:01 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 22 Dec 2026 11:29:01 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 22 Dec 2026 11:29:01 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10 Minimal"
# Tue, 22 Dec 2026 11:29:01 GMT
LABEL io.openshift.expose-services=""
# Tue, 22 Dec 2026 11:29:01 GMT
LABEL io.openshift.tags="minimal rhel10"
# Tue, 22 Dec 2026 11:29:01 GMT
ENV container oci
# Tue, 22 Dec 2026 11:29:02 GMT
COPY dir:732338dc385b78590e0e1fb350991a757e80a1fd8536a5c53661c25aa08d67e2 in /      
# Tue, 22 Dec 2026 11:29:02 GMT
COPY file:5de33b5fc08b00635bccf9134a18978dba13e2250aa51838f9969515a3957847 in /etc/yum.repos.d/.      
# Tue, 22 Dec 2026 11:29:02 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 11:29:02 GMT
COPY dir:e70852458ec9cb82c9f3a2c0fa94ccf8c25f29201713759dd42dde8e8e758808 in /usr/share/buildinfo/      
# Tue, 22 Dec 2026 11:29:02 GMT
COPY dir:e70852458ec9cb82c9f3a2c0fa94ccf8c25f29201713759dd42dde8e8e758808 in /root/buildinfo/      
# Tue, 22 Dec 2026 11:29:02 GMT
LABEL "org.opencontainers.image.created"="2026-12-22T11:28:40Z" "org.opencontainers.image.revision"="5a479c9bdc31d6812b32721760f37d09c9f2c696" "build-date"="2026-12-22T11:28:40Z" "architecture"="x86_64" "vcs-ref"="5a479c9bdc31d6812b32721760f37d09c9f2c696" "vcs-type"="git" "release"="1797938795"org.opencontainers.image.created=2026-12-22T11:28:40Z,org.opencontainers.image.revision=5a479c9bdc31d6812b32721760f37d09c9f2c696
# Mon, 28 Dec 2026 23:47:26 GMT
COPY openssl-fips.conf /etc/pki/tls/openssl-fips.cnf # buildkit
# Mon, 28 Dec 2026 23:47:29 GMT
ENV OPENSSL_CONF=/etc/pki/tls/openssl-fips.cnf
# Mon, 28 Dec 2026 23:47:29 GMT
RUN microdnf install -y shadow-utils && 	groupadd --gid 999 -r mysql && 	useradd -r -g mysql mysql --home-dir /var/lib/mysql --uid 999 && 	microdnf remove -y shadow-utils && 	microdnf clean all # buildkit
# Mon, 28 Dec 2026 23:47:29 GMT
ENV GOSU_VERSION=1.20
# Mon, 28 Dec 2026 23:47:34 GMT
RUN set -eux; 	rpmArch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$rpmArch" in 		aarch64) dpkgArch='arm64' ;; 		armv7*) dpkgArch='armhf' ;; 		i686) dpkgArch='i386' ;; 		ppc64le) dpkgArch='ppc64el' ;; 		s390x|riscv64) dpkgArch=$rpmArch ;; 		x86_64) dpkgArch='amd64' ;; 		*) echo >&2 "error: unknown/unsupported architecture '$rpmArch'"; exit 1 ;; 	esac; 	curl --fail --location --output /usr/local/bin/gosu https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch} ; 	curl --fail --location --output /usr/local/bin/gosu.asc https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch}.asc; 	GNUPGHOME="$(mktemp -d)"; 	export GNUPGHOME; 	microdnf install -y gnupg2; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	chmod a+x /usr/local/bin/gosu; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 28 Dec 2026 23:47:35 GMT
COPY --chmod=0644 docker.cnf /etc/my.cnf.d/ # buildkit
# Mon, 28 Dec 2026 23:47:40 GMT
COPY MariaDB.repo /etc/yum.repos.d/ # buildkit
# Mon, 28 Dec 2026 23:47:40 GMT
LABEL name=MariaDB Server vendor=MariaDB Community version=12.3.4 release=Refer to Annotations org.opencontainers.image.{revision,source} summary=MariaDB Database description=MariaDB Database for relational SQL
# Mon, 28 Dec 2026 23:47:40 GMT
LABEL org.opencontainers.image.authors=MariaDB Community org.opencontainers.image.title=MariaDB Database org.opencontainers.image.description=MariaDB Database for relational SQL org.opencontainers.image.documentation=https://hub.docker.com/_/mariadb/ org.opencontainers.image.base.name=docker.io/redhat/ubi9-minimal org.opencontainers.image.licenses=GPL-2.0 org.opencontainers.image.source=https://github.com/MariaDB/mariadb-docker org.opencontainers.image.vendor=MariaDB Community org.opencontainers.image.version=12.3.4 org.opencontainers.image.url=https://github.com/MariaDB/mariadb-docker
# Mon, 28 Dec 2026 23:47:40 GMT
ARG MARIADB_VERSION=12.3.4
# Mon, 28 Dec 2026 23:47:40 GMT
ENV MARIADB_VERSION=12.3.4
# Mon, 28 Dec 2026 23:48:10 GMT
# ARGS: MARIADB_VERSION=12.3.4
RUN set -eux ; 	curl --fail https://dl.fedoraproject.org/pub/epel/RPM-GPG-KEY-EPEL-10 --output /tmp/epelkey.txt ; 	GNUPGHOME="$(mktemp -d)"; export GNUPGHOME ; 	gpg --batch --import /tmp/epelkey.txt ; 	gpg --batch --armor --export 7D8D15CBFC4E62688591FB2633D98517E37ED158 > /tmp/epelkey.txt ; 	rpmkeys --import /tmp/epelkey.txt ; 	curl --fail https://dl.fedoraproject.org/pub/epel/epel-release-latest-10.noarch.rpm --output /tmp/epel-release-latest-10.noarch.rpm ; 	rpm -K /tmp/epel-release-latest-10.noarch.rpm ; 	rpm -ivh /tmp/epel-release-latest-10.noarch.rpm ; 	rm /tmp/epelkey.txt /tmp/epel-release-latest-10.noarch.rpm ; 	curl --fail https://archive.mariadb.org/PublicKey --output /tmp/MariaDB-Server-GPG-KEY ; 	gpg --batch --import /tmp/MariaDB-Server-GPG-KEY; 	gpg --batch --armor --export 177F4010FE56CA3336300305F1656F24C74CD1D8 > /tmp/MariaDB-Server-GPG-KEY ; 	rpmkeys --import /tmp/MariaDB-Server-GPG-KEY ; 	rm -rf "$GNUPGHOME" /tmp/MariaDB-Server-GPG-KEY ; 	unset GNUPGHOME ; 	microdnf update -y ; 	microdnf install -y tzdata ; 	microdnf install --enablerepo=epel --disablerepo=mariadb --releasever=10.1 -y procps-ng zstd xz gzip tar jemalloc gperftools-libs pwgen pv util-linux-core ; 	mkdir -p /etc/mysql/conf.d /etc/mysql/mariadb.conf.d/ /var/lib/mysql/mysql /run/mariadb /usr/lib64/galera ; 	chmod ugo+rwx,o+t /run/mariadb ; 	microdnf install -y MariaDB-backup-${MARIADB_VERSION}  MariaDB-server-galera-${MARIADB_VERSION} ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib/libgalera_smm.so ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib64/galera/libgalera_smm.so ; 	openssl list -providers | awk '/^\s*fips/{f=1} f && /status: active/{print "FIPS is active"; found=1; exit 0} END { if (!found) { print "FIPS is not active"; exit 1} }'; 	microdnf clean all ; 	rmdir /var/lib/mysql/mysql ; 	chown -R mysql:mysql /var/lib/mysql /run/mariadb ; 	mkdir /licenses ; 	ln -s /usr/share/doc/MariaDB-server-${MARIADB_VERSION}/COPYING /licenses/GPL-2 ; 	ln -s /usr/share/licenses /licenses/package-licenses ; 	ln -s Apache-2.0-license /licenses/gosu # buildkit
# Mon, 28 Dec 2026 23:48:10 GMT
VOLUME [/var/lib/mysql]
# Mon, 28 Dec 2026 23:48:10 GMT
# ARGS: MARIADB_VERSION=12.3.4
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 28 Dec 2026 23:48:10 GMT
COPY healthcheck.sh /usr/local/bin/healthcheck.sh # buildkit
# Mon, 28 Dec 2026 23:48:10 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 28 Dec 2026 23:48:10 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 28 Dec 2026 23:48:10 GMT
USER mysql
# Mon, 28 Dec 2026 23:48:10 GMT
EXPOSE map[3306/tcp:{}]
# Mon, 28 Dec 2026 23:48:10 GMT
CMD ["mariadbd"]
```

-	Layers:
	-	`sha256:ced1ca398d72f65863e4b06485edfdec687296431ed4471452505c5e70d07589`  
		Last Modified: Tue, 22 Dec 2026 18:10:45 GMT  
		Size: 35.0 MB (35020897 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7041b0f5f2a1ce0e90c8aea2833a192573dde07eedc90dab11adde804b6eae4c`  
		Last Modified: Mon, 28 Dec 2026 23:48:32 GMT  
		Size: 284.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9e47d8849912f58fd55f51746af3f1aa03678616e257597397dc0b7f4248cc3`  
		Last Modified: Mon, 28 Dec 2026 23:48:32 GMT  
		Size: 2.3 MB (2325609 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7c7f25bb0f5b5948d50b50225f1dd4b2b071849a2633a9029dd427bcae809d19`  
		Last Modified: Mon, 28 Dec 2026 23:48:32 GMT  
		Size: 10.2 MB (10228136 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cba7c7b3f370c6ca5228018e26b00b133db19fff1d66327224d1f967609b6a4a`  
		Last Modified: Mon, 28 Dec 2026 23:48:32 GMT  
		Size: 300.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6197cf7a224fe7d3fc0c22e4fe68985197d7e8dca148e7c7ddd89309ced12fab`  
		Last Modified: Mon, 28 Dec 2026 23:48:33 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c878e65b3266fcad66357c75fe1f42f624b09aee1dcdb86b1afe5c5851cc4614`  
		Last Modified: Mon, 28 Dec 2026 23:48:36 GMT  
		Size: 119.9 MB (119936465 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cdb6796e54adfd087058c255c35a03db0985aa07aa6ab5a8169a4eac16b2c629`  
		Last Modified: Mon, 28 Dec 2026 23:48:33 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ea97dd4c81f2993096e6a6a0ec0d24f7cfac323446e9584613960958cef4cc38`  
		Last Modified: Mon, 28 Dec 2026 23:48:34 GMT  
		Size: 4.2 KB (4218 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c0a57b7bc06f3ec2ef4f248c189b447a7ab4c7635519f445fa1ad22070d25c3a`  
		Last Modified: Mon, 28 Dec 2026 23:48:34 GMT  
		Size: 8.5 KB (8493 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mariadb:lts-ubi10` - unknown; unknown

```console
$ docker pull mariadb@sha256:476a46055cc16b7c99e35811280f05bf0c6b28de5737ad24ab536803474e0cbc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.0 MB (5005125 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:100b6a4b422eb9296e5a21df9234d703e9a237e14f31649425ed8d18027746ba`

```dockerfile
```

-	Layers:
	-	`sha256:b3994e43d76dc4cc0f3e4a989b20c2dec49b51f4467254f64a4453303edbef30`  
		Last Modified: Mon, 28 Dec 2026 23:48:32 GMT  
		Size: 5.0 MB (4970753 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b0b78a2b19983f4e47d13faf4ef29043c7a8df885470c639b9a001c224ea7722`  
		Last Modified: Mon, 28 Dec 2026 23:48:32 GMT  
		Size: 34.4 KB (34372 bytes)  
		MIME: application/vnd.in-toto+json

### `mariadb:lts-ubi10` - linux; arm64 variant v8

```console
$ docker pull mariadb@sha256:5d846cdf6ef31185cb12773e5609b61a49a36e15ad57cd3d144224ff5ec3c61a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **163.2 MB (163168540 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6de38f863d9e8766e28368182a564ae7c5f0bc29f9d0bdaf89edf952ab5048ed`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mariadbd"]`

```dockerfile
# Tue, 22 Dec 2026 11:32:35 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Tue, 22 Dec 2026 11:32:35 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 22 Dec 2026 11:32:35 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 22 Dec 2026 11:32:35 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 22 Dec 2026 11:32:35 GMT
LABEL com.redhat.component="ubi10-minimal-container"       name="ubi10/ubi-minimal"       version="10.3"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       distribution-scope="public"
# Tue, 22 Dec 2026 11:32:35 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 22 Dec 2026 11:32:35 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 10."
# Tue, 22 Dec 2026 11:32:35 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 22 Dec 2026 11:32:35 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 22 Dec 2026 11:32:35 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10 Minimal"
# Tue, 22 Dec 2026 11:32:35 GMT
LABEL io.openshift.expose-services=""
# Tue, 22 Dec 2026 11:32:35 GMT
LABEL io.openshift.tags="minimal rhel10"
# Tue, 22 Dec 2026 11:32:35 GMT
ENV container oci
# Tue, 22 Dec 2026 11:32:36 GMT
COPY dir:8f60e79770a619023bad870d62d31d144f4879f49c9df9ddd074405356e0e1d7 in /      
# Tue, 22 Dec 2026 11:32:36 GMT
COPY file:5de33b5fc08b00635bccf9134a18978dba13e2250aa51838f9969515a3957847 in /etc/yum.repos.d/.      
# Tue, 22 Dec 2026 11:32:36 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 11:32:36 GMT
COPY dir:811b3b750ca5e0f31a2fce5cc455becfd63195699a6902dad0673db675110d50 in /usr/share/buildinfo/      
# Tue, 22 Dec 2026 11:32:36 GMT
COPY dir:811b3b750ca5e0f31a2fce5cc455becfd63195699a6902dad0673db675110d50 in /root/buildinfo/      
# Tue, 22 Dec 2026 11:32:37 GMT
LABEL "org.opencontainers.image.created"="2026-12-22T11:32:14Z" "org.opencontainers.image.revision"="5a479c9bdc31d6812b32721760f37d09c9f2c696" "build-date"="2026-12-22T11:32:14Z" "architecture"="aarch64" "vcs-ref"="5a479c9bdc31d6812b32721760f37d09c9f2c696" "vcs-type"="git" "release"="1797938795"org.opencontainers.image.created=2026-12-22T11:32:14Z,org.opencontainers.image.revision=5a479c9bdc31d6812b32721760f37d09c9f2c696
# Sat, 02 Jan 2027 01:51:28 GMT
COPY openssl-fips.conf /etc/pki/tls/openssl-fips.cnf # buildkit
# Sat, 02 Jan 2027 01:51:31 GMT
ENV OPENSSL_CONF=/etc/pki/tls/openssl-fips.cnf
# Sat, 02 Jan 2027 01:51:31 GMT
RUN microdnf install -y shadow-utils && 	groupadd --gid 999 -r mysql && 	useradd -r -g mysql mysql --home-dir /var/lib/mysql --uid 999 && 	microdnf remove -y shadow-utils && 	microdnf clean all # buildkit
# Sat, 02 Jan 2027 01:51:31 GMT
ENV GOSU_VERSION=1.20
# Sat, 02 Jan 2027 01:51:36 GMT
RUN set -eux; 	rpmArch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$rpmArch" in 		aarch64) dpkgArch='arm64' ;; 		armv7*) dpkgArch='armhf' ;; 		i686) dpkgArch='i386' ;; 		ppc64le) dpkgArch='ppc64el' ;; 		s390x|riscv64) dpkgArch=$rpmArch ;; 		x86_64) dpkgArch='amd64' ;; 		*) echo >&2 "error: unknown/unsupported architecture '$rpmArch'"; exit 1 ;; 	esac; 	curl --fail --location --output /usr/local/bin/gosu https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch} ; 	curl --fail --location --output /usr/local/bin/gosu.asc https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch}.asc; 	GNUPGHOME="$(mktemp -d)"; 	export GNUPGHOME; 	microdnf install -y gnupg2; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	chmod a+x /usr/local/bin/gosu; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	gosu --version; 	gosu nobody true # buildkit
# Sat, 02 Jan 2027 01:51:36 GMT
COPY --chmod=0644 docker.cnf /etc/my.cnf.d/ # buildkit
# Sat, 02 Jan 2027 01:51:36 GMT
COPY MariaDB.repo /etc/yum.repos.d/ # buildkit
# Sat, 02 Jan 2027 01:51:36 GMT
LABEL name=MariaDB Server vendor=MariaDB Community version=12.3.4 release=Refer to Annotations org.opencontainers.image.{revision,source} summary=MariaDB Database description=MariaDB Database for relational SQL
# Sat, 02 Jan 2027 01:51:36 GMT
LABEL org.opencontainers.image.authors=MariaDB Community org.opencontainers.image.title=MariaDB Database org.opencontainers.image.description=MariaDB Database for relational SQL org.opencontainers.image.documentation=https://hub.docker.com/_/mariadb/ org.opencontainers.image.base.name=docker.io/redhat/ubi9-minimal org.opencontainers.image.licenses=GPL-2.0 org.opencontainers.image.source=https://github.com/MariaDB/mariadb-docker org.opencontainers.image.vendor=MariaDB Community org.opencontainers.image.version=12.3.4 org.opencontainers.image.url=https://github.com/MariaDB/mariadb-docker
# Sat, 02 Jan 2027 01:51:36 GMT
ARG MARIADB_VERSION=12.3.4
# Sat, 02 Jan 2027 01:51:36 GMT
ENV MARIADB_VERSION=12.3.4
# Sat, 02 Jan 2027 01:52:07 GMT
# ARGS: MARIADB_VERSION=12.3.4
RUN set -eux ; 	curl --fail https://dl.fedoraproject.org/pub/epel/RPM-GPG-KEY-EPEL-10 --output /tmp/epelkey.txt ; 	GNUPGHOME="$(mktemp -d)"; export GNUPGHOME ; 	gpg --batch --import /tmp/epelkey.txt ; 	gpg --batch --armor --export 7D8D15CBFC4E62688591FB2633D98517E37ED158 > /tmp/epelkey.txt ; 	rpmkeys --import /tmp/epelkey.txt ; 	curl --fail https://dl.fedoraproject.org/pub/epel/epel-release-latest-10.noarch.rpm --output /tmp/epel-release-latest-10.noarch.rpm ; 	rpm -K /tmp/epel-release-latest-10.noarch.rpm ; 	rpm -ivh /tmp/epel-release-latest-10.noarch.rpm ; 	rm /tmp/epelkey.txt /tmp/epel-release-latest-10.noarch.rpm ; 	curl --fail https://archive.mariadb.org/PublicKey --output /tmp/MariaDB-Server-GPG-KEY ; 	gpg --batch --import /tmp/MariaDB-Server-GPG-KEY; 	gpg --batch --armor --export 177F4010FE56CA3336300305F1656F24C74CD1D8 > /tmp/MariaDB-Server-GPG-KEY ; 	rpmkeys --import /tmp/MariaDB-Server-GPG-KEY ; 	rm -rf "$GNUPGHOME" /tmp/MariaDB-Server-GPG-KEY ; 	unset GNUPGHOME ; 	microdnf update -y ; 	microdnf install -y tzdata ; 	microdnf install --enablerepo=epel --disablerepo=mariadb --releasever=10.1 -y procps-ng zstd xz gzip tar jemalloc gperftools-libs pwgen pv util-linux-core ; 	mkdir -p /etc/mysql/conf.d /etc/mysql/mariadb.conf.d/ /var/lib/mysql/mysql /run/mariadb /usr/lib64/galera ; 	chmod ugo+rwx,o+t /run/mariadb ; 	microdnf install -y MariaDB-backup-${MARIADB_VERSION}  MariaDB-server-galera-${MARIADB_VERSION} ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib/libgalera_smm.so ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib64/galera/libgalera_smm.so ; 	openssl list -providers | awk '/^\s*fips/{f=1} f && /status: active/{print "FIPS is active"; found=1; exit 0} END { if (!found) { print "FIPS is not active"; exit 1} }'; 	microdnf clean all ; 	rmdir /var/lib/mysql/mysql ; 	chown -R mysql:mysql /var/lib/mysql /run/mariadb ; 	mkdir /licenses ; 	ln -s /usr/share/doc/MariaDB-server-${MARIADB_VERSION}/COPYING /licenses/GPL-2 ; 	ln -s /usr/share/licenses /licenses/package-licenses ; 	ln -s Apache-2.0-license /licenses/gosu # buildkit
# Sat, 02 Jan 2027 01:52:07 GMT
VOLUME [/var/lib/mysql]
# Sat, 02 Jan 2027 01:52:07 GMT
# ARGS: MARIADB_VERSION=12.3.4
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Sat, 02 Jan 2027 01:52:07 GMT
COPY healthcheck.sh /usr/local/bin/healthcheck.sh # buildkit
# Sat, 02 Jan 2027 01:52:07 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 02 Jan 2027 01:52:07 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 02 Jan 2027 01:52:07 GMT
USER mysql
# Sat, 02 Jan 2027 01:52:07 GMT
EXPOSE map[3306/tcp:{}]
# Sat, 02 Jan 2027 01:52:07 GMT
CMD ["mariadbd"]
```

-	Layers:
	-	`sha256:e2ea104ebf35a43122df6f9e7a57a388e00dab29820d57763f5fbf61a15707a6`  
		Last Modified: Tue, 22 Dec 2026 18:20:21 GMT  
		Size: 33.2 MB (33179748 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7429b6877b423312de7eca30e4c05a14dadaf4e088355d5ae986d9424278b0cb`  
		Last Modified: Sat, 02 Jan 2027 01:52:31 GMT  
		Size: 284.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5b16008883e81936e8abbae1141aa2c3b87c03d7abaf7fd75227134c3b528671`  
		Last Modified: Sat, 02 Jan 2027 01:52:31 GMT  
		Size: 2.3 MB (2318341 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84e434ea9da8b2086cb8466745df7dfd7d4f7fcec28ad7d230f796cc3f4f7002`  
		Last Modified: Sat, 02 Jan 2027 01:52:31 GMT  
		Size: 10.0 MB (10009109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a92f0d9939d9e6027332525007812ee348e7484e5adf4f47b43b3b638316b7a1`  
		Last Modified: Sat, 02 Jan 2027 01:52:31 GMT  
		Size: 301.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cf6cd8d2540be63c56e2b928837e04d1e90f1b8ae854365621e8d4d485b9ee59`  
		Last Modified: Sat, 02 Jan 2027 01:52:32 GMT  
		Size: 333.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:628f9e8b38264f7f8dfcc026908ee2b91f1cc207ce65c857233750bc94fd2dcf`  
		Last Modified: Sat, 02 Jan 2027 01:52:34 GMT  
		Size: 117.6 MB (117647597 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a0abae4db8635b473540e82dcdbf2b8cf409c3bd6521c50a01ee32b88a3b4243`  
		Last Modified: Sat, 02 Jan 2027 01:52:32 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:01699075bbd67cd7ae7ab8896c1ef5d74600aacb5508884b40c431b9dcd0d2bd`  
		Last Modified: Sat, 02 Jan 2027 01:52:32 GMT  
		Size: 4.2 KB (4218 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2269e7e8bdc57f9ff4c47b878d5ec791abeed444f805560a3c0bacae4df341fb`  
		Last Modified: Sat, 02 Jan 2027 01:52:33 GMT  
		Size: 8.5 KB (8493 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mariadb:lts-ubi10` - unknown; unknown

```console
$ docker pull mariadb@sha256:a74febdf5e7c74ce867332410f61a15207f6ccea352a578264976210f16beda3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.0 MB (5005420 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1437ad036c038616e5944defd9ebe655b74242e0e17f2513ff5003726a72359b`

```dockerfile
```

-	Layers:
	-	`sha256:047ee426713dfc32d872b1d922e2ddc933458a95a0f4bbc9e8f29542460dcc9d`  
		Last Modified: Sat, 02 Jan 2027 01:52:31 GMT  
		Size: 5.0 MB (4970858 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:487f8b429f72e3d92436742dd97311a692c124282f7fa394caf12cf4adc61123`  
		Last Modified: Sat, 02 Jan 2027 01:52:31 GMT  
		Size: 34.6 KB (34562 bytes)  
		MIME: application/vnd.in-toto+json

### `mariadb:lts-ubi10` - linux; ppc64le

```console
$ docker pull mariadb@sha256:9bc3c28d6826a0f5f20835bf1c0c6ffb8d2e2be8ce660a35a8a23e40caf00736
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **177.7 MB (177664024 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:69c5fe166ec5500f6a6d82750ee3ea902d0716d1f04391ad66ae8520e167e391`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mariadbd"]`

```dockerfile
# Mon, 14 Dec 2026 06:25:13 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Mon, 14 Dec 2026 06:25:13 GMT
LABEL maintainer="Red Hat, Inc."
# Mon, 14 Dec 2026 06:25:13 GMT
LABEL vendor="Red Hat, Inc."
# Mon, 14 Dec 2026 06:25:13 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Mon, 14 Dec 2026 06:25:13 GMT
LABEL com.redhat.component="ubi10-minimal-container"       name="ubi10/ubi-minimal"       version="10.3"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       distribution-scope="public"
# Mon, 14 Dec 2026 06:25:14 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Mon, 14 Dec 2026 06:25:14 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 10."
# Mon, 14 Dec 2026 06:25:14 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 14 Dec 2026 06:25:14 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 14 Dec 2026 06:25:14 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10 Minimal"
# Mon, 14 Dec 2026 06:25:14 GMT
LABEL io.openshift.expose-services=""
# Mon, 14 Dec 2026 06:25:14 GMT
LABEL io.openshift.tags="minimal rhel10"
# Mon, 14 Dec 2026 06:25:14 GMT
ENV container oci
# Mon, 14 Dec 2026 06:25:15 GMT
COPY dir:3f04abb6284f546ccadb416cda7c24f741ee8b182a7d1c20ac7827d4651c9d3c in /      
# Mon, 14 Dec 2026 06:25:15 GMT
COPY file:5de33b5fc08b00635bccf9134a18978dba13e2250aa51838f9969515a3957847 in /etc/yum.repos.d/.      
# Mon, 14 Dec 2026 06:25:15 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 06:25:15 GMT
COPY dir:a783daf9fcc3dd81664b0702c7ac23b6a965f8bf96d8cc0b612319aa480facde in /usr/share/buildinfo/      
# Mon, 14 Dec 2026 06:25:15 GMT
COPY dir:a783daf9fcc3dd81664b0702c7ac23b6a965f8bf96d8cc0b612319aa480facde in /root/buildinfo/      
# Mon, 14 Dec 2026 06:25:16 GMT
LABEL "org.opencontainers.image.created"="2026-12-14T06:21:10Z" "org.opencontainers.image.revision"="2898f2f2eda3cd80b14c14bb24929c1dc417f0d7" "build-date"="2026-12-14T06:21:10Z" "architecture"="ppc64le" "vcs-ref"="2898f2f2eda3cd80b14c14bb24929c1dc417f0d7" "vcs-type"="git" "release"="1797228972"org.opencontainers.image.created=2026-12-14T06:21:10Z,org.opencontainers.image.revision=2898f2f2eda3cd80b14c14bb24929c1dc417f0d7
# Mon, 14 Dec 2026 21:56:19 GMT
COPY openssl-fips.conf /etc/pki/tls/openssl-fips.cnf # buildkit
# Mon, 14 Dec 2026 21:56:24 GMT
ENV OPENSSL_CONF=/etc/pki/tls/openssl-fips.cnf
# Mon, 14 Dec 2026 21:56:24 GMT
RUN microdnf install -y shadow-utils && 	groupadd --gid 999 -r mysql && 	useradd -r -g mysql mysql --home-dir /var/lib/mysql --uid 999 && 	microdnf remove -y shadow-utils && 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 21:56:24 GMT
ENV GOSU_VERSION=1.20
# Mon, 14 Dec 2026 21:56:33 GMT
RUN set -eux; 	rpmArch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$rpmArch" in 		aarch64) dpkgArch='arm64' ;; 		armv7*) dpkgArch='armhf' ;; 		i686) dpkgArch='i386' ;; 		ppc64le) dpkgArch='ppc64el' ;; 		s390x|riscv64) dpkgArch=$rpmArch ;; 		x86_64) dpkgArch='amd64' ;; 		*) echo >&2 "error: unknown/unsupported architecture '$rpmArch'"; exit 1 ;; 	esac; 	curl --fail --location --output /usr/local/bin/gosu https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch} ; 	curl --fail --location --output /usr/local/bin/gosu.asc https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch}.asc; 	GNUPGHOME="$(mktemp -d)"; 	export GNUPGHOME; 	microdnf install -y gnupg2; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	chmod a+x /usr/local/bin/gosu; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 21:56:34 GMT
COPY --chmod=0644 docker.cnf /etc/my.cnf.d/ # buildkit
# Mon, 14 Dec 2026 21:58:39 GMT
COPY MariaDB.repo /etc/yum.repos.d/ # buildkit
# Mon, 14 Dec 2026 21:58:39 GMT
LABEL name=MariaDB Server vendor=MariaDB Community version=12.3.4 release=Refer to Annotations org.opencontainers.image.{revision,source} summary=MariaDB Database description=MariaDB Database for relational SQL
# Mon, 14 Dec 2026 21:58:39 GMT
LABEL org.opencontainers.image.authors=MariaDB Community org.opencontainers.image.title=MariaDB Database org.opencontainers.image.description=MariaDB Database for relational SQL org.opencontainers.image.documentation=https://hub.docker.com/_/mariadb/ org.opencontainers.image.base.name=docker.io/redhat/ubi9-minimal org.opencontainers.image.licenses=GPL-2.0 org.opencontainers.image.source=https://github.com/MariaDB/mariadb-docker org.opencontainers.image.vendor=MariaDB Community org.opencontainers.image.version=12.3.4 org.opencontainers.image.url=https://github.com/MariaDB/mariadb-docker
# Mon, 14 Dec 2026 21:58:39 GMT
ARG MARIADB_VERSION=12.3.4
# Mon, 14 Dec 2026 21:58:39 GMT
ENV MARIADB_VERSION=12.3.4
# Mon, 14 Dec 2026 21:59:18 GMT
# ARGS: MARIADB_VERSION=12.3.4
RUN set -eux ; 	curl --fail https://dl.fedoraproject.org/pub/epel/RPM-GPG-KEY-EPEL-10 --output /tmp/epelkey.txt ; 	GNUPGHOME="$(mktemp -d)"; export GNUPGHOME ; 	gpg --batch --import /tmp/epelkey.txt ; 	gpg --batch --armor --export 7D8D15CBFC4E62688591FB2633D98517E37ED158 > /tmp/epelkey.txt ; 	rpmkeys --import /tmp/epelkey.txt ; 	curl --fail https://dl.fedoraproject.org/pub/epel/epel-release-latest-10.noarch.rpm --output /tmp/epel-release-latest-10.noarch.rpm ; 	rpm -K /tmp/epel-release-latest-10.noarch.rpm ; 	rpm -ivh /tmp/epel-release-latest-10.noarch.rpm ; 	rm /tmp/epelkey.txt /tmp/epel-release-latest-10.noarch.rpm ; 	curl --fail https://archive.mariadb.org/PublicKey --output /tmp/MariaDB-Server-GPG-KEY ; 	gpg --batch --import /tmp/MariaDB-Server-GPG-KEY; 	gpg --batch --armor --export 177F4010FE56CA3336300305F1656F24C74CD1D8 > /tmp/MariaDB-Server-GPG-KEY ; 	rpmkeys --import /tmp/MariaDB-Server-GPG-KEY ; 	rm -rf "$GNUPGHOME" /tmp/MariaDB-Server-GPG-KEY ; 	unset GNUPGHOME ; 	microdnf update -y ; 	microdnf install -y tzdata ; 	microdnf install --enablerepo=epel --disablerepo=mariadb --releasever=10.1 -y procps-ng zstd xz gzip tar jemalloc gperftools-libs pwgen pv util-linux-core ; 	mkdir -p /etc/mysql/conf.d /etc/mysql/mariadb.conf.d/ /var/lib/mysql/mysql /run/mariadb /usr/lib64/galera ; 	chmod ugo+rwx,o+t /run/mariadb ; 	microdnf install -y MariaDB-backup-${MARIADB_VERSION}  MariaDB-server-galera-${MARIADB_VERSION} ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib/libgalera_smm.so ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib64/galera/libgalera_smm.so ; 	openssl list -providers | awk '/^\s*fips/{f=1} f && /status: active/{print "FIPS is active"; found=1; exit 0} END { if (!found) { print "FIPS is not active"; exit 1} }'; 	microdnf clean all ; 	rmdir /var/lib/mysql/mysql ; 	chown -R mysql:mysql /var/lib/mysql /run/mariadb ; 	mkdir /licenses ; 	ln -s /usr/share/doc/MariaDB-server-${MARIADB_VERSION}/COPYING /licenses/GPL-2 ; 	ln -s /usr/share/licenses /licenses/package-licenses ; 	ln -s Apache-2.0-license /licenses/gosu # buildkit
# Mon, 14 Dec 2026 21:59:18 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 21:59:19 GMT
# ARGS: MARIADB_VERSION=12.3.4
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 14 Dec 2026 21:59:19 GMT
COPY healthcheck.sh /usr/local/bin/healthcheck.sh # buildkit
# Mon, 14 Dec 2026 21:59:20 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:59:20 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 21:59:20 GMT
USER mysql
# Mon, 14 Dec 2026 21:59:20 GMT
EXPOSE map[3306/tcp:{}]
# Mon, 14 Dec 2026 21:59:20 GMT
CMD ["mariadbd"]
```

-	Layers:
	-	`sha256:113a624e29253b5dce1e5dddf6d4c023479bf3ebff192527572aa4f4af26771c`  
		Last Modified: Mon, 14 Dec 2026 12:19:37 GMT  
		Size: 39.1 MB (39138757 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5307b19159dda8eec14b84bb4fd2a5d5864e35ab4e517882d0fb937988b2eebb`  
		Last Modified: Mon, 14 Dec 2026 21:58:24 GMT  
		Size: 284.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:47cfbbf7a512472a2eebb5b3c89f55363f0f20fd428fccc02734c97a094beda5`  
		Last Modified: Mon, 14 Dec 2026 21:58:23 GMT  
		Size: 2.3 MB (2343369 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:790c5eac920fed0cc78bbf1b3b1b65d460ee169b1b9e1a0640e5f31559a20960`  
		Last Modified: Mon, 14 Dec 2026 21:58:24 GMT  
		Size: 10.7 MB (10694438 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9f173b863c7087fcfb91037426ab0e62174e9112a98b1177906da4c440234f68`  
		Last Modified: Mon, 14 Dec 2026 21:58:23 GMT  
		Size: 297.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d40f00c6632d6577edebd4e6c199d1b0f2851a44dfe64b43173bc74e9bb093dc`  
		Last Modified: Mon, 14 Dec 2026 22:00:11 GMT  
		Size: 335.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b4a6a7a808f98bdc4520c1308cc753f82b7452a83cc30527213f4e1204644507`  
		Last Modified: Mon, 14 Dec 2026 22:00:16 GMT  
		Size: 125.5 MB (125473717 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8aca4d86845d7b416305d2f2b1fb3beffe094a8fa342e1908cbc86e2d3e6cdb9`  
		Last Modified: Mon, 14 Dec 2026 22:00:10 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fbb905f497fcaafabed1c2453811c2bf564fb00ffe851dc57a76cd52a52d610d`  
		Last Modified: Mon, 14 Dec 2026 22:00:12 GMT  
		Size: 4.2 KB (4219 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:edc1471775025e13023840f83e15ad0ce89a88fee2c0e8f071af9fec5a91d62c`  
		Last Modified: Mon, 14 Dec 2026 22:00:14 GMT  
		Size: 8.5 KB (8492 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mariadb:lts-ubi10` - unknown; unknown

```console
$ docker pull mariadb@sha256:7a44378862b1af67ad2af3a0e1e761476d3f22cbf7433be2c642b4cd2acb4801
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.9 MB (4928124 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bb607492e54a19a7f131c8180c9e15292613ef2756e6ac46fd66a7149b5f35b2`

```dockerfile
```

-	Layers:
	-	`sha256:c884f9668eac66247e549a1d965921faa9a64c1b898e74d3c06f0f45cc13b4cf`  
		Last Modified: Mon, 14 Dec 2026 22:00:12 GMT  
		Size: 4.9 MB (4893684 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:00ff128b865f4ab6944ea8871174013c5393fc48c64214514a7b16510ccb3464`  
		Last Modified: Mon, 14 Dec 2026 22:00:09 GMT  
		Size: 34.4 KB (34440 bytes)  
		MIME: application/vnd.in-toto+json

### `mariadb:lts-ubi10` - linux; s390x

```console
$ docker pull mariadb@sha256:7ca3e587952ff80ca9642363e74cf15a9171580b9945164c3837358b30c1255a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **173.7 MB (173703688 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c5e0bd1612a24c5bcaff852d568b07ab5ba895e1e4607a52d4d7e55e7b2e74b4`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mariadbd"]`

```dockerfile
# Tue, 22 Dec 2026 11:36:52 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Tue, 22 Dec 2026 11:36:52 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 22 Dec 2026 11:36:52 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 22 Dec 2026 11:36:52 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 22 Dec 2026 11:36:52 GMT
LABEL com.redhat.component="ubi10-minimal-container"       name="ubi10/ubi-minimal"       version="10.3"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       distribution-scope="public"
# Tue, 22 Dec 2026 11:36:52 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 22 Dec 2026 11:36:52 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 10."
# Tue, 22 Dec 2026 11:36:52 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 22 Dec 2026 11:36:52 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 22 Dec 2026 11:36:52 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10 Minimal"
# Tue, 22 Dec 2026 11:36:52 GMT
LABEL io.openshift.expose-services=""
# Tue, 22 Dec 2026 11:36:52 GMT
LABEL io.openshift.tags="minimal rhel10"
# Tue, 22 Dec 2026 11:36:52 GMT
ENV container oci
# Tue, 22 Dec 2026 11:36:53 GMT
COPY dir:41e64757722778b5119f33746153a59f5b4b8b5b6bea06014f009a52d18bed5f in /      
# Tue, 22 Dec 2026 11:36:53 GMT
COPY file:5de33b5fc08b00635bccf9134a18978dba13e2250aa51838f9969515a3957847 in /etc/yum.repos.d/.      
# Tue, 22 Dec 2026 11:36:53 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 11:36:53 GMT
COPY dir:131374e707f0ad070397064ef3717a308e51a74d126d19957070e2d8673b130e in /usr/share/buildinfo/      
# Tue, 22 Dec 2026 11:36:53 GMT
COPY dir:131374e707f0ad070397064ef3717a308e51a74d126d19957070e2d8673b130e in /root/buildinfo/      
# Tue, 22 Dec 2026 11:36:53 GMT
LABEL "org.opencontainers.image.created"="2026-12-22T11:35:48Z" "org.opencontainers.image.revision"="5a479c9bdc31d6812b32721760f37d09c9f2c696" "build-date"="2026-12-22T11:35:48Z" "architecture"="s390x" "vcs-ref"="5a479c9bdc31d6812b32721760f37d09c9f2c696" "vcs-type"="git" "release"="1797938795"org.opencontainers.image.created=2026-12-22T11:35:48Z,org.opencontainers.image.revision=5a479c9bdc31d6812b32721760f37d09c9f2c696
# Mon, 28 Dec 2026 22:03:47 GMT
COPY openssl-fips.conf /etc/pki/tls/openssl-fips.cnf # buildkit
# Mon, 28 Dec 2026 22:03:48 GMT
ENV OPENSSL_CONF=/etc/pki/tls/openssl-fips.cnf
# Mon, 28 Dec 2026 22:03:48 GMT
RUN microdnf install -y shadow-utils && 	groupadd --gid 999 -r mysql && 	useradd -r -g mysql mysql --home-dir /var/lib/mysql --uid 999 && 	microdnf remove -y shadow-utils && 	microdnf clean all # buildkit
# Mon, 28 Dec 2026 22:03:48 GMT
ENV GOSU_VERSION=1.20
# Mon, 28 Dec 2026 22:03:51 GMT
RUN set -eux; 	rpmArch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$rpmArch" in 		aarch64) dpkgArch='arm64' ;; 		armv7*) dpkgArch='armhf' ;; 		i686) dpkgArch='i386' ;; 		ppc64le) dpkgArch='ppc64el' ;; 		s390x|riscv64) dpkgArch=$rpmArch ;; 		x86_64) dpkgArch='amd64' ;; 		*) echo >&2 "error: unknown/unsupported architecture '$rpmArch'"; exit 1 ;; 	esac; 	curl --fail --location --output /usr/local/bin/gosu https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch} ; 	curl --fail --location --output /usr/local/bin/gosu.asc https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch}.asc; 	GNUPGHOME="$(mktemp -d)"; 	export GNUPGHOME; 	microdnf install -y gnupg2; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	chmod a+x /usr/local/bin/gosu; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 28 Dec 2026 22:03:51 GMT
COPY --chmod=0644 docker.cnf /etc/my.cnf.d/ # buildkit
# Mon, 28 Dec 2026 22:03:51 GMT
COPY MariaDB.repo /etc/yum.repos.d/ # buildkit
# Mon, 28 Dec 2026 22:03:51 GMT
LABEL name=MariaDB Server vendor=MariaDB Community version=12.3.4 release=Refer to Annotations org.opencontainers.image.{revision,source} summary=MariaDB Database description=MariaDB Database for relational SQL
# Mon, 28 Dec 2026 22:03:51 GMT
LABEL org.opencontainers.image.authors=MariaDB Community org.opencontainers.image.title=MariaDB Database org.opencontainers.image.description=MariaDB Database for relational SQL org.opencontainers.image.documentation=https://hub.docker.com/_/mariadb/ org.opencontainers.image.base.name=docker.io/redhat/ubi9-minimal org.opencontainers.image.licenses=GPL-2.0 org.opencontainers.image.source=https://github.com/MariaDB/mariadb-docker org.opencontainers.image.vendor=MariaDB Community org.opencontainers.image.version=12.3.4 org.opencontainers.image.url=https://github.com/MariaDB/mariadb-docker
# Mon, 28 Dec 2026 22:03:51 GMT
ARG MARIADB_VERSION=12.3.4
# Mon, 28 Dec 2026 22:03:51 GMT
ENV MARIADB_VERSION=12.3.4
# Tue, 29 Dec 2026 06:07:43 GMT
# ARGS: MARIADB_VERSION=12.3.4
RUN set -eux ; 	curl --fail https://dl.fedoraproject.org/pub/epel/RPM-GPG-KEY-EPEL-10 --output /tmp/epelkey.txt ; 	GNUPGHOME="$(mktemp -d)"; export GNUPGHOME ; 	gpg --batch --import /tmp/epelkey.txt ; 	gpg --batch --armor --export 7D8D15CBFC4E62688591FB2633D98517E37ED158 > /tmp/epelkey.txt ; 	rpmkeys --import /tmp/epelkey.txt ; 	curl --fail https://dl.fedoraproject.org/pub/epel/epel-release-latest-10.noarch.rpm --output /tmp/epel-release-latest-10.noarch.rpm ; 	rpm -K /tmp/epel-release-latest-10.noarch.rpm ; 	rpm -ivh /tmp/epel-release-latest-10.noarch.rpm ; 	rm /tmp/epelkey.txt /tmp/epel-release-latest-10.noarch.rpm ; 	curl --fail https://archive.mariadb.org/PublicKey --output /tmp/MariaDB-Server-GPG-KEY ; 	gpg --batch --import /tmp/MariaDB-Server-GPG-KEY; 	gpg --batch --armor --export 177F4010FE56CA3336300305F1656F24C74CD1D8 > /tmp/MariaDB-Server-GPG-KEY ; 	rpmkeys --import /tmp/MariaDB-Server-GPG-KEY ; 	rm -rf "$GNUPGHOME" /tmp/MariaDB-Server-GPG-KEY ; 	unset GNUPGHOME ; 	microdnf update -y ; 	microdnf install -y tzdata ; 	microdnf install --enablerepo=epel --disablerepo=mariadb --releasever=10.1 -y procps-ng zstd xz gzip tar jemalloc gperftools-libs pwgen pv util-linux-core ; 	mkdir -p /etc/mysql/conf.d /etc/mysql/mariadb.conf.d/ /var/lib/mysql/mysql /run/mariadb /usr/lib64/galera ; 	chmod ugo+rwx,o+t /run/mariadb ; 	microdnf install -y MariaDB-backup-${MARIADB_VERSION}  MariaDB-server-galera-${MARIADB_VERSION} ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib/libgalera_smm.so ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib64/galera/libgalera_smm.so ; 	openssl list -providers | awk '/^\s*fips/{f=1} f && /status: active/{print "FIPS is active"; found=1; exit 0} END { if (!found) { print "FIPS is not active"; exit 1} }'; 	microdnf clean all ; 	rmdir /var/lib/mysql/mysql ; 	chown -R mysql:mysql /var/lib/mysql /run/mariadb ; 	mkdir /licenses ; 	ln -s /usr/share/doc/MariaDB-server-${MARIADB_VERSION}/COPYING /licenses/GPL-2 ; 	ln -s /usr/share/licenses /licenses/package-licenses ; 	ln -s Apache-2.0-license /licenses/gosu # buildkit
# Tue, 29 Dec 2026 06:07:43 GMT
VOLUME [/var/lib/mysql]
# Tue, 29 Dec 2026 06:07:43 GMT
# ARGS: MARIADB_VERSION=12.3.4
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Tue, 29 Dec 2026 06:07:43 GMT
COPY healthcheck.sh /usr/local/bin/healthcheck.sh # buildkit
# Tue, 29 Dec 2026 06:07:43 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 29 Dec 2026 06:07:43 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 29 Dec 2026 06:07:43 GMT
USER mysql
# Tue, 29 Dec 2026 06:07:43 GMT
EXPOSE map[3306/tcp:{}]
# Tue, 29 Dec 2026 06:07:43 GMT
CMD ["mariadbd"]
```

-	Layers:
	-	`sha256:67047921b1262718a79a4b71e75377955583cb94fb6e8694ddf19010d7c92aae`  
		Last Modified: Tue, 22 Dec 2026 18:20:29 GMT  
		Size: 34.9 MB (34883967 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:01087db7e5b79ca74b56069623f2adbd3316234e2db22e10ef80f8fde4e2e48f`  
		Last Modified: Tue, 29 Dec 2026 06:08:17 GMT  
		Size: 283.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2ab52b89e4fc130bc4fc4466ed89f5e313133824ee1da9a4bc766c8ce44494f0`  
		Last Modified: Tue, 29 Dec 2026 06:08:18 GMT  
		Size: 2.3 MB (2335785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e8f60b8305e8f45fb3d773ae74bb1aaf48569872051558476c183935f32232d`  
		Last Modified: Tue, 29 Dec 2026 06:08:18 GMT  
		Size: 10.4 MB (10367505 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9b0bb6df8f3aa2bbf9e847d152b000429cfe20348ab6b797ce4c9238c8984293`  
		Last Modified: Tue, 29 Dec 2026 06:08:17 GMT  
		Size: 299.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f09b334d91e299e5f8025bdc2e6dab5a447b5d0ff148c8b64c4285efd5b569b5`  
		Last Modified: Tue, 29 Dec 2026 06:08:18 GMT  
		Size: 330.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad5bf1294e5f3e9b2d264977c5771e345570d4588ec1b8c544c460f260b74f76`  
		Last Modified: Tue, 29 Dec 2026 06:08:20 GMT  
		Size: 126.1 MB (126102686 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:88979ef36bf87a5f159528803230f7851f83fb4fe774a9ddc95944c4cdac1fe2`  
		Last Modified: Tue, 29 Dec 2026 06:08:19 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:019080f9bbc9005e60b94d27dc04c65924fa2664990a6df0c4031b97e1334747`  
		Last Modified: Tue, 29 Dec 2026 06:08:19 GMT  
		Size: 4.2 KB (4221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f27a702372b8a4fc0536a6e0912bbd153ed375ca72649ff1926533df493fa7da`  
		Last Modified: Tue, 29 Dec 2026 06:08:19 GMT  
		Size: 8.5 KB (8496 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mariadb:lts-ubi10` - unknown; unknown

```console
$ docker pull mariadb@sha256:d4d2cbcc65b6c452ae7da8ba5d8f506854a35b6abb67ce5c7fb5840fe8dca3b7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.0 MB (4998237 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:95817bbc875f36f56986d61fdb466eb4be792166fb662a726b7ed5e0aa52fa9c`

```dockerfile
```

-	Layers:
	-	`sha256:02e86d01bc01c1364eb8b4349f0acd248c1ac0eb179dfe0e494c48ef2b06edbd`  
		Last Modified: Tue, 29 Dec 2026 06:08:18 GMT  
		Size: 5.0 MB (4963865 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:31e70e3e8e29a22ebccc8290e6d08bcb69e55f71f6ccce2e08138c5db9c7af10`  
		Last Modified: Tue, 29 Dec 2026 06:08:17 GMT  
		Size: 34.4 KB (34372 bytes)  
		MIME: application/vnd.in-toto+json
