## `mariadb:lts-ubi10`

```console
$ docker pull mariadb@sha256:b319f609cda19b2906bef4c46433466cd300f994b77769bcce0fac122a66b7f2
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
$ docker pull mariadb@sha256:0fc4300edf1e5c6a98f9eacf9efc2c876d48a5f0d2811f2752aaac4b41f91374
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **166.4 MB (166397682 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2e6dd54dcf70e9910c2690dae9b1321bb6b861024f5eac7f9e0ddf4396736efd`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mariadbd"]`

```dockerfile
# Mon, 14 Dec 2026 06:18:44 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Mon, 14 Dec 2026 06:18:44 GMT
LABEL maintainer="Red Hat, Inc."
# Mon, 14 Dec 2026 06:18:44 GMT
LABEL vendor="Red Hat, Inc."
# Mon, 14 Dec 2026 06:18:44 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Mon, 14 Dec 2026 06:18:44 GMT
LABEL com.redhat.component="ubi10-minimal-container"       name="ubi10/ubi-minimal"       version="10.3"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       distribution-scope="public"
# Mon, 14 Dec 2026 06:18:44 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Mon, 14 Dec 2026 06:18:44 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 10."
# Mon, 14 Dec 2026 06:18:44 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 14 Dec 2026 06:18:44 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 14 Dec 2026 06:18:44 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10 Minimal"
# Mon, 14 Dec 2026 06:18:44 GMT
LABEL io.openshift.expose-services=""
# Mon, 14 Dec 2026 06:18:44 GMT
LABEL io.openshift.tags="minimal rhel10"
# Mon, 14 Dec 2026 06:18:44 GMT
ENV container oci
# Mon, 14 Dec 2026 06:18:45 GMT
COPY dir:7d3488795de00503d9f51bb40606c37087f3214cb49f84d4057a71c9c90dc15d in /      
# Mon, 14 Dec 2026 06:18:45 GMT
COPY file:5de33b5fc08b00635bccf9134a18978dba13e2250aa51838f9969515a3957847 in /etc/yum.repos.d/.      
# Mon, 14 Dec 2026 06:18:45 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 06:18:45 GMT
COPY dir:d948bbd6fa8189f04e5959127b5382947afe6ba256eb206df37574d69e711881 in /usr/share/buildinfo/      
# Mon, 14 Dec 2026 06:18:46 GMT
COPY dir:d948bbd6fa8189f04e5959127b5382947afe6ba256eb206df37574d69e711881 in /root/buildinfo/      
# Mon, 14 Dec 2026 06:18:46 GMT
LABEL "org.opencontainers.image.created"="2026-12-14T06:18:20Z" "org.opencontainers.image.revision"="2898f2f2eda3cd80b14c14bb24929c1dc417f0d7" "build-date"="2026-12-14T06:18:20Z" "architecture"="x86_64" "vcs-ref"="2898f2f2eda3cd80b14c14bb24929c1dc417f0d7" "vcs-type"="git" "release"="1797228972"org.opencontainers.image.created=2026-12-14T06:18:20Z,org.opencontainers.image.revision=2898f2f2eda3cd80b14c14bb24929c1dc417f0d7
# Mon, 14 Dec 2026 21:43:46 GMT
COPY openssl-fips.conf /etc/pki/tls/openssl-fips.cnf # buildkit
# Mon, 14 Dec 2026 21:43:49 GMT
ENV OPENSSL_CONF=/etc/pki/tls/openssl-fips.cnf
# Mon, 14 Dec 2026 21:43:49 GMT
RUN microdnf install -y shadow-utils && 	groupadd --gid 999 -r mysql && 	useradd -r -g mysql mysql --home-dir /var/lib/mysql --uid 999 && 	microdnf remove -y shadow-utils && 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 21:43:49 GMT
ENV GOSU_VERSION=1.20
# Mon, 14 Dec 2026 21:43:53 GMT
RUN set -eux; 	rpmArch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$rpmArch" in 		aarch64) dpkgArch='arm64' ;; 		armv7*) dpkgArch='armhf' ;; 		i686) dpkgArch='i386' ;; 		ppc64le) dpkgArch='ppc64el' ;; 		s390x|riscv64) dpkgArch=$rpmArch ;; 		x86_64) dpkgArch='amd64' ;; 		*) echo >&2 "error: unknown/unsupported architecture '$rpmArch'"; exit 1 ;; 	esac; 	curl --fail --location --output /usr/local/bin/gosu https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch} ; 	curl --fail --location --output /usr/local/bin/gosu.asc https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch}.asc; 	GNUPGHOME="$(mktemp -d)"; 	export GNUPGHOME; 	microdnf install -y gnupg2; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	chmod a+x /usr/local/bin/gosu; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 21:43:53 GMT
COPY --chmod=0644 docker.cnf /etc/my.cnf.d/ # buildkit
# Mon, 14 Dec 2026 21:43:53 GMT
COPY MariaDB.repo /etc/yum.repos.d/ # buildkit
# Mon, 14 Dec 2026 21:43:53 GMT
LABEL name=MariaDB Server vendor=MariaDB Community version=12.3.4 release=Refer to Annotations org.opencontainers.image.{revision,source} summary=MariaDB Database description=MariaDB Database for relational SQL
# Mon, 14 Dec 2026 21:43:53 GMT
LABEL org.opencontainers.image.authors=MariaDB Community org.opencontainers.image.title=MariaDB Database org.opencontainers.image.description=MariaDB Database for relational SQL org.opencontainers.image.documentation=https://hub.docker.com/_/mariadb/ org.opencontainers.image.base.name=docker.io/redhat/ubi9-minimal org.opencontainers.image.licenses=GPL-2.0 org.opencontainers.image.source=https://github.com/MariaDB/mariadb-docker org.opencontainers.image.vendor=MariaDB Community org.opencontainers.image.version=12.3.4 org.opencontainers.image.url=https://github.com/MariaDB/mariadb-docker
# Mon, 14 Dec 2026 21:43:53 GMT
ARG MARIADB_VERSION=12.3.4
# Mon, 14 Dec 2026 21:43:53 GMT
ENV MARIADB_VERSION=12.3.4
# Mon, 14 Dec 2026 21:44:16 GMT
# ARGS: MARIADB_VERSION=12.3.4
RUN set -eux ; 	curl --fail https://dl.fedoraproject.org/pub/epel/RPM-GPG-KEY-EPEL-10 --output /tmp/epelkey.txt ; 	GNUPGHOME="$(mktemp -d)"; export GNUPGHOME ; 	gpg --batch --import /tmp/epelkey.txt ; 	gpg --batch --armor --export 7D8D15CBFC4E62688591FB2633D98517E37ED158 > /tmp/epelkey.txt ; 	rpmkeys --import /tmp/epelkey.txt ; 	curl --fail https://dl.fedoraproject.org/pub/epel/epel-release-latest-10.noarch.rpm --output /tmp/epel-release-latest-10.noarch.rpm ; 	rpm -K /tmp/epel-release-latest-10.noarch.rpm ; 	rpm -ivh /tmp/epel-release-latest-10.noarch.rpm ; 	rm /tmp/epelkey.txt /tmp/epel-release-latest-10.noarch.rpm ; 	curl --fail https://archive.mariadb.org/PublicKey --output /tmp/MariaDB-Server-GPG-KEY ; 	gpg --batch --import /tmp/MariaDB-Server-GPG-KEY; 	gpg --batch --armor --export 177F4010FE56CA3336300305F1656F24C74CD1D8 > /tmp/MariaDB-Server-GPG-KEY ; 	rpmkeys --import /tmp/MariaDB-Server-GPG-KEY ; 	rm -rf "$GNUPGHOME" /tmp/MariaDB-Server-GPG-KEY ; 	unset GNUPGHOME ; 	microdnf update -y ; 	microdnf install -y tzdata ; 	microdnf install --enablerepo=epel --disablerepo=mariadb --releasever=10.1 -y procps-ng zstd xz gzip tar jemalloc gperftools-libs pwgen pv util-linux-core ; 	mkdir -p /etc/mysql/conf.d /etc/mysql/mariadb.conf.d/ /var/lib/mysql/mysql /run/mariadb /usr/lib64/galera ; 	chmod ugo+rwx,o+t /run/mariadb ; 	microdnf install -y MariaDB-backup-${MARIADB_VERSION}  MariaDB-server-galera-${MARIADB_VERSION} ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib/libgalera_smm.so ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib64/galera/libgalera_smm.so ; 	openssl list -providers | awk '/^\s*fips/{f=1} f && /status: active/{print "FIPS is active"; found=1; exit 0} END { if (!found) { print "FIPS is not active"; exit 1} }'; 	microdnf clean all ; 	rmdir /var/lib/mysql/mysql ; 	chown -R mysql:mysql /var/lib/mysql /run/mariadb ; 	mkdir /licenses ; 	ln -s /usr/share/doc/MariaDB-server-${MARIADB_VERSION}/COPYING /licenses/GPL-2 ; 	ln -s /usr/share/licenses /licenses/package-licenses ; 	ln -s Apache-2.0-license /licenses/gosu # buildkit
# Mon, 14 Dec 2026 21:44:16 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 21:44:17 GMT
# ARGS: MARIADB_VERSION=12.3.4
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 14 Dec 2026 21:44:17 GMT
COPY healthcheck.sh /usr/local/bin/healthcheck.sh # buildkit
# Mon, 14 Dec 2026 21:44:17 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:44:17 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 21:44:17 GMT
USER mysql
# Mon, 14 Dec 2026 21:44:17 GMT
EXPOSE map[3306/tcp:{}]
# Mon, 14 Dec 2026 21:44:17 GMT
CMD ["mariadbd"]
```

-	Layers:
	-	`sha256:b2e3d6f312f235c6d2a70b54a5e47c3cca5817f8d5d23a250650bfa2b5593407`  
		Last Modified: Mon, 14 Dec 2026 07:22:24 GMT  
		Size: 35.0 MB (35001437 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9253fb2caf50474ba198fb8187f29b5e218e4a9f17afe5216002b965f293790c`  
		Last Modified: Mon, 14 Dec 2026 21:44:36 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:74e060593e2e1fa86d87dfb1ca066191a0602c9d1c66059f9c533bcbb61d0e86`  
		Last Modified: Mon, 14 Dec 2026 21:44:37 GMT  
		Size: 2.3 MB (2322677 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:13a3c5716cfdae7cb64daa467f77072f439bc5f48b73fabccd3d38e324704ca6`  
		Last Modified: Mon, 14 Dec 2026 21:44:37 GMT  
		Size: 10.2 MB (10228953 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca5bb0ac211dbe3d3e18fd45e6121fe0c6c905cc482d6c93136b5923b8084ca8`  
		Last Modified: Mon, 14 Dec 2026 21:44:37 GMT  
		Size: 299.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e0ddfd29134d4c364c216d6c734ec9ac9106c41a55e324d591dba3be147efec`  
		Last Modified: Mon, 14 Dec 2026 21:44:38 GMT  
		Size: 333.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:51f2181cfe6f0d260bf609e76b09fc9407ec2d6666ee1beaecae8fca8603f6b3`  
		Last Modified: Mon, 14 Dec 2026 21:44:40 GMT  
		Size: 118.8 MB (118830883 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:475e7a76089cafae73934044bfae3615ffb07c8b884a0f26db00d1ac6789b1a2`  
		Last Modified: Mon, 14 Dec 2026 21:44:38 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7335eff28a7a0609dc16d2132826a9f3adc3660ac287f460da8680ec9ae9d004`  
		Last Modified: Mon, 14 Dec 2026 21:44:38 GMT  
		Size: 4.2 KB (4214 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25fa51db91fb3d74b43767f62d20ae34b65363a98c72e12f97cdea4a5dc7e350`  
		Last Modified: Mon, 14 Dec 2026 21:44:39 GMT  
		Size: 8.5 KB (8488 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mariadb:lts-ubi10` - unknown; unknown

```console
$ docker pull mariadb@sha256:f6c876fd6b203b26774a68953cde04cf7a764447d5f9bd434b0812b08bc0e642
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.9 MB (4938853 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:108888be3d6e6e5696c8d8ebef099288ae34848aaa68285f97c8bf6530fef9ae`

```dockerfile
```

-	Layers:
	-	`sha256:610e94d0f77355e96a4dd90f6b6cc5448dfe7a111ec1fae9bfc9c4044ac1d57d`  
		Last Modified: Mon, 14 Dec 2026 21:44:37 GMT  
		Size: 4.9 MB (4904481 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:63b333be16370f7c03d47318da65d80a51f499b1ff77d5c4c8438f56d39e10f5`  
		Last Modified: Mon, 14 Dec 2026 21:44:36 GMT  
		Size: 34.4 KB (34372 bytes)  
		MIME: application/vnd.in-toto+json

### `mariadb:lts-ubi10` - linux; arm64 variant v8

```console
$ docker pull mariadb@sha256:94d00fbc2207bf08fcaf6b3ba320dfc2d10746f9ac4eeddce35b5895c3b0a115
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **162.1 MB (162121181 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:74fb30a41db39b9a8b95519a6334553ee7abf9b90fb508c59d42e56712540103`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mariadbd"]`

```dockerfile
# Thu, 17 Dec 2026 08:49:51 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Thu, 17 Dec 2026 08:49:51 GMT
LABEL maintainer="Red Hat, Inc."
# Thu, 17 Dec 2026 08:49:51 GMT
LABEL vendor="Red Hat, Inc."
# Thu, 17 Dec 2026 08:49:51 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Thu, 17 Dec 2026 08:49:51 GMT
LABEL com.redhat.component="ubi10-minimal-container"       name="ubi10/ubi-minimal"       version="10.3"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       distribution-scope="public"
# Thu, 17 Dec 2026 08:49:51 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Thu, 17 Dec 2026 08:49:52 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 10."
# Thu, 17 Dec 2026 08:49:52 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 17 Dec 2026 08:49:52 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 17 Dec 2026 08:49:52 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10 Minimal"
# Thu, 17 Dec 2026 08:49:52 GMT
LABEL io.openshift.expose-services=""
# Thu, 17 Dec 2026 08:49:52 GMT
LABEL io.openshift.tags="minimal rhel10"
# Thu, 17 Dec 2026 08:49:52 GMT
ENV container oci
# Thu, 17 Dec 2026 08:49:53 GMT
COPY dir:2e946d3cf8fc78881e6b163e86a45240079b3d1628d3b0d4729e6f94043550fd in /      
# Thu, 17 Dec 2026 08:49:53 GMT
COPY file:5de33b5fc08b00635bccf9134a18978dba13e2250aa51838f9969515a3957847 in /etc/yum.repos.d/.      
# Thu, 17 Dec 2026 08:49:53 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 08:49:54 GMT
COPY dir:e523e3a3d08eb61231653f7d4b77fc637ac895f91c0c0b13e3996874b2477465 in /usr/share/buildinfo/      
# Thu, 17 Dec 2026 08:49:54 GMT
COPY dir:e523e3a3d08eb61231653f7d4b77fc637ac895f91c0c0b13e3996874b2477465 in /root/buildinfo/      
# Thu, 17 Dec 2026 08:49:54 GMT
LABEL "org.opencontainers.image.created"="2026-12-17T08:49:22Z" "org.opencontainers.image.revision"="7a6622f00aac7ec5bc380c5ec81692ed3d374218" "build-date"="2026-12-17T08:49:22Z" "architecture"="aarch64" "vcs-ref"="7a6622f00aac7ec5bc380c5ec81692ed3d374218" "vcs-type"="git" "release"="1797496997"org.opencontainers.image.created=2026-12-17T08:49:22Z,org.opencontainers.image.revision=7a6622f00aac7ec5bc380c5ec81692ed3d374218
# Sat, 19 Dec 2026 05:57:27 GMT
COPY openssl-fips.conf /etc/pki/tls/openssl-fips.cnf # buildkit
# Sat, 19 Dec 2026 05:57:29 GMT
ENV OPENSSL_CONF=/etc/pki/tls/openssl-fips.cnf
# Sat, 19 Dec 2026 05:57:29 GMT
RUN microdnf install -y shadow-utils && 	groupadd --gid 999 -r mysql && 	useradd -r -g mysql mysql --home-dir /var/lib/mysql --uid 999 && 	microdnf remove -y shadow-utils && 	microdnf clean all # buildkit
# Sat, 19 Dec 2026 05:57:29 GMT
ENV GOSU_VERSION=1.20
# Sat, 19 Dec 2026 05:57:33 GMT
RUN set -eux; 	rpmArch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$rpmArch" in 		aarch64) dpkgArch='arm64' ;; 		armv7*) dpkgArch='armhf' ;; 		i686) dpkgArch='i386' ;; 		ppc64le) dpkgArch='ppc64el' ;; 		s390x|riscv64) dpkgArch=$rpmArch ;; 		x86_64) dpkgArch='amd64' ;; 		*) echo >&2 "error: unknown/unsupported architecture '$rpmArch'"; exit 1 ;; 	esac; 	curl --fail --location --output /usr/local/bin/gosu https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch} ; 	curl --fail --location --output /usr/local/bin/gosu.asc https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch}.asc; 	GNUPGHOME="$(mktemp -d)"; 	export GNUPGHOME; 	microdnf install -y gnupg2; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	chmod a+x /usr/local/bin/gosu; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	gosu --version; 	gosu nobody true # buildkit
# Sat, 19 Dec 2026 05:57:33 GMT
COPY --chmod=0644 docker.cnf /etc/my.cnf.d/ # buildkit
# Sat, 19 Dec 2026 05:57:33 GMT
COPY MariaDB.repo /etc/yum.repos.d/ # buildkit
# Sat, 19 Dec 2026 05:57:33 GMT
LABEL name=MariaDB Server vendor=MariaDB Community version=12.3.4 release=Refer to Annotations org.opencontainers.image.{revision,source} summary=MariaDB Database description=MariaDB Database for relational SQL
# Sat, 19 Dec 2026 05:57:33 GMT
LABEL org.opencontainers.image.authors=MariaDB Community org.opencontainers.image.title=MariaDB Database org.opencontainers.image.description=MariaDB Database for relational SQL org.opencontainers.image.documentation=https://hub.docker.com/_/mariadb/ org.opencontainers.image.base.name=docker.io/redhat/ubi9-minimal org.opencontainers.image.licenses=GPL-2.0 org.opencontainers.image.source=https://github.com/MariaDB/mariadb-docker org.opencontainers.image.vendor=MariaDB Community org.opencontainers.image.version=12.3.4 org.opencontainers.image.url=https://github.com/MariaDB/mariadb-docker
# Sat, 19 Dec 2026 05:57:33 GMT
ARG MARIADB_VERSION=12.3.4
# Sat, 19 Dec 2026 05:57:33 GMT
ENV MARIADB_VERSION=12.3.4
# Sat, 19 Dec 2026 05:58:02 GMT
# ARGS: MARIADB_VERSION=12.3.4
RUN set -eux ; 	curl --fail https://dl.fedoraproject.org/pub/epel/RPM-GPG-KEY-EPEL-10 --output /tmp/epelkey.txt ; 	GNUPGHOME="$(mktemp -d)"; export GNUPGHOME ; 	gpg --batch --import /tmp/epelkey.txt ; 	gpg --batch --armor --export 7D8D15CBFC4E62688591FB2633D98517E37ED158 > /tmp/epelkey.txt ; 	rpmkeys --import /tmp/epelkey.txt ; 	curl --fail https://dl.fedoraproject.org/pub/epel/epel-release-latest-10.noarch.rpm --output /tmp/epel-release-latest-10.noarch.rpm ; 	rpm -K /tmp/epel-release-latest-10.noarch.rpm ; 	rpm -ivh /tmp/epel-release-latest-10.noarch.rpm ; 	rm /tmp/epelkey.txt /tmp/epel-release-latest-10.noarch.rpm ; 	curl --fail https://archive.mariadb.org/PublicKey --output /tmp/MariaDB-Server-GPG-KEY ; 	gpg --batch --import /tmp/MariaDB-Server-GPG-KEY; 	gpg --batch --armor --export 177F4010FE56CA3336300305F1656F24C74CD1D8 > /tmp/MariaDB-Server-GPG-KEY ; 	rpmkeys --import /tmp/MariaDB-Server-GPG-KEY ; 	rm -rf "$GNUPGHOME" /tmp/MariaDB-Server-GPG-KEY ; 	unset GNUPGHOME ; 	microdnf update -y ; 	microdnf install -y tzdata ; 	microdnf install --enablerepo=epel --disablerepo=mariadb --releasever=10.1 -y procps-ng zstd xz gzip tar jemalloc gperftools-libs pwgen pv util-linux-core ; 	mkdir -p /etc/mysql/conf.d /etc/mysql/mariadb.conf.d/ /var/lib/mysql/mysql /run/mariadb /usr/lib64/galera ; 	chmod ugo+rwx,o+t /run/mariadb ; 	microdnf install -y MariaDB-backup-${MARIADB_VERSION}  MariaDB-server-galera-${MARIADB_VERSION} ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib/libgalera_smm.so ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib64/galera/libgalera_smm.so ; 	openssl list -providers | awk '/^\s*fips/{f=1} f && /status: active/{print "FIPS is active"; found=1; exit 0} END { if (!found) { print "FIPS is not active"; exit 1} }'; 	microdnf clean all ; 	rmdir /var/lib/mysql/mysql ; 	chown -R mysql:mysql /var/lib/mysql /run/mariadb ; 	mkdir /licenses ; 	ln -s /usr/share/doc/MariaDB-server-${MARIADB_VERSION}/COPYING /licenses/GPL-2 ; 	ln -s /usr/share/licenses /licenses/package-licenses ; 	ln -s Apache-2.0-license /licenses/gosu # buildkit
# Sat, 19 Dec 2026 05:58:02 GMT
VOLUME [/var/lib/mysql]
# Sat, 19 Dec 2026 05:58:02 GMT
# ARGS: MARIADB_VERSION=12.3.4
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Sat, 19 Dec 2026 05:58:02 GMT
COPY healthcheck.sh /usr/local/bin/healthcheck.sh # buildkit
# Sat, 19 Dec 2026 05:58:02 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 05:58:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 05:58:02 GMT
USER mysql
# Sat, 19 Dec 2026 05:58:02 GMT
EXPOSE map[3306/tcp:{}]
# Sat, 19 Dec 2026 05:58:02 GMT
CMD ["mariadbd"]
```

-	Layers:
	-	`sha256:e9decb61565f37024b545f5d50795b848df92cee11a4189e3f1338d44e136b16`  
		Last Modified: Thu, 17 Dec 2026 11:42:01 GMT  
		Size: 33.2 MB (33179479 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0335ad557ca28df1236446d385cc6f3d4763b411bda80f5fe4658b0ace88b194`  
		Last Modified: Sat, 19 Dec 2026 05:58:26 GMT  
		Size: 285.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37284d89a3b2c51bd4885e9ca73138185d72fe09ce297c8a0c1f2fc99b4eecc3`  
		Last Modified: Sat, 19 Dec 2026 05:58:27 GMT  
		Size: 2.3 MB (2318617 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc7a67bf7e61af8b3e8b3a0f386667b218308f1837d8b3f76dc46a3e72e2f7f9`  
		Last Modified: Sat, 19 Dec 2026 05:58:27 GMT  
		Size: 10.0 MB (10015069 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4517a0f6c68832a453af271737137fede66ba20babbc1e7adb3975e08db057bb`  
		Last Modified: Sat, 19 Dec 2026 05:58:26 GMT  
		Size: 300.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:715a6c389c9e922f402177747eef2edab821b16703d7229ade31b0c9e3a84a38`  
		Last Modified: Sat, 19 Dec 2026 05:58:28 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cf777af89eb9c0750dedbdbc04698592a8abced27ff900cb408eb2bd6464b741`  
		Last Modified: Sat, 19 Dec 2026 05:58:30 GMT  
		Size: 116.6 MB (116594269 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6679d519839cc6ae47c4814186c6f7c19f967699e4a7fdef979b6518efb0bfd9`  
		Last Modified: Sat, 19 Dec 2026 05:58:28 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:920f7f3bd3e291f3dbccb92b37006426e26014b26805da71586a1a9cc7c1a65a`  
		Last Modified: Sat, 19 Dec 2026 05:58:28 GMT  
		Size: 4.2 KB (4219 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7d19ec284e98fd8a1b0e81856db28e471c47f6f7ed13b64c98b9c60d9b9c834e`  
		Last Modified: Sat, 19 Dec 2026 05:58:29 GMT  
		Size: 8.5 KB (8493 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mariadb:lts-ubi10` - unknown; unknown

```console
$ docker pull mariadb@sha256:cce39bd4b06735eaf2219fc9bcd48c9fd8b8d605baebc3cd9b520331d27faf1d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.0 MB (5002979 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8d569e4ae2f8f069b5b8baf7d8492d0897a29d613d85f77aa0dd97be07b9953e`

```dockerfile
```

-	Layers:
	-	`sha256:691df31ef2b449d430b5a36decc722801279b045a9eade633ba6b83d754e7a23`  
		Last Modified: Sat, 19 Dec 2026 05:58:27 GMT  
		Size: 5.0 MB (4968416 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f2482b52d253060a4dc8a9edbf09e9a517b0dbaf20d4bbbe7d7779d6911a36c0`  
		Last Modified: Sat, 19 Dec 2026 05:58:26 GMT  
		Size: 34.6 KB (34563 bytes)  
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
$ docker pull mariadb@sha256:42c1192f1d532f3098a2953ad76afece4fc1456205c4463d4f2d0ff0af74e473
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **172.5 MB (172525409 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e07b9a6b0176cfb905e8367f3a054ffb9f08f255903c425b4977f1f5e07ab1ed`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mariadbd"]`

```dockerfile
# Mon, 14 Dec 2026 06:41:14 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Mon, 14 Dec 2026 06:41:14 GMT
LABEL maintainer="Red Hat, Inc."
# Mon, 14 Dec 2026 06:41:14 GMT
LABEL vendor="Red Hat, Inc."
# Mon, 14 Dec 2026 06:41:14 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Mon, 14 Dec 2026 06:41:14 GMT
LABEL com.redhat.component="ubi10-minimal-container"       name="ubi10/ubi-minimal"       version="10.3"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       distribution-scope="public"
# Mon, 14 Dec 2026 06:41:14 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Mon, 14 Dec 2026 06:41:14 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 10."
# Mon, 14 Dec 2026 06:41:14 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 14 Dec 2026 06:41:14 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 14 Dec 2026 06:41:14 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10 Minimal"
# Mon, 14 Dec 2026 06:41:15 GMT
LABEL io.openshift.expose-services=""
# Mon, 14 Dec 2026 06:41:15 GMT
LABEL io.openshift.tags="minimal rhel10"
# Mon, 14 Dec 2026 06:41:15 GMT
ENV container oci
# Mon, 14 Dec 2026 06:41:15 GMT
COPY dir:d1cfa39bfb65720b56372c3ee31fc321cf94533f3ba73533c5b6188300c2c811 in /      
# Mon, 14 Dec 2026 06:41:16 GMT
COPY file:5de33b5fc08b00635bccf9134a18978dba13e2250aa51838f9969515a3957847 in /etc/yum.repos.d/.      
# Mon, 14 Dec 2026 06:41:16 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 06:41:16 GMT
COPY dir:539b88203493f305d11572376430385c8308fb88b7c7b864daf61cd78f076a33 in /usr/share/buildinfo/      
# Mon, 14 Dec 2026 06:41:16 GMT
COPY dir:539b88203493f305d11572376430385c8308fb88b7c7b864daf61cd78f076a33 in /root/buildinfo/      
# Mon, 14 Dec 2026 06:41:17 GMT
LABEL "org.opencontainers.image.created"="2026-12-14T06:40:01Z" "org.opencontainers.image.revision"="2898f2f2eda3cd80b14c14bb24929c1dc417f0d7" "build-date"="2026-12-14T06:40:01Z" "architecture"="s390x" "vcs-ref"="2898f2f2eda3cd80b14c14bb24929c1dc417f0d7" "vcs-type"="git" "release"="1797228972"org.opencontainers.image.created=2026-12-14T06:40:01Z,org.opencontainers.image.revision=2898f2f2eda3cd80b14c14bb24929c1dc417f0d7
# Mon, 14 Dec 2026 21:41:07 GMT
COPY openssl-fips.conf /etc/pki/tls/openssl-fips.cnf # buildkit
# Mon, 14 Dec 2026 21:41:10 GMT
ENV OPENSSL_CONF=/etc/pki/tls/openssl-fips.cnf
# Mon, 14 Dec 2026 21:41:10 GMT
RUN microdnf install -y shadow-utils && 	groupadd --gid 999 -r mysql && 	useradd -r -g mysql mysql --home-dir /var/lib/mysql --uid 999 && 	microdnf remove -y shadow-utils && 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 21:41:10 GMT
ENV GOSU_VERSION=1.20
# Mon, 14 Dec 2026 21:41:15 GMT
RUN set -eux; 	rpmArch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$rpmArch" in 		aarch64) dpkgArch='arm64' ;; 		armv7*) dpkgArch='armhf' ;; 		i686) dpkgArch='i386' ;; 		ppc64le) dpkgArch='ppc64el' ;; 		s390x|riscv64) dpkgArch=$rpmArch ;; 		x86_64) dpkgArch='amd64' ;; 		*) echo >&2 "error: unknown/unsupported architecture '$rpmArch'"; exit 1 ;; 	esac; 	curl --fail --location --output /usr/local/bin/gosu https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch} ; 	curl --fail --location --output /usr/local/bin/gosu.asc https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch}.asc; 	GNUPGHOME="$(mktemp -d)"; 	export GNUPGHOME; 	microdnf install -y gnupg2; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	chmod a+x /usr/local/bin/gosu; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 21:41:15 GMT
COPY --chmod=0644 docker.cnf /etc/my.cnf.d/ # buildkit
# Mon, 14 Dec 2026 21:43:27 GMT
COPY MariaDB.repo /etc/yum.repos.d/ # buildkit
# Mon, 14 Dec 2026 21:43:27 GMT
LABEL name=MariaDB Server vendor=MariaDB Community version=12.3.4 release=Refer to Annotations org.opencontainers.image.{revision,source} summary=MariaDB Database description=MariaDB Database for relational SQL
# Mon, 14 Dec 2026 21:43:27 GMT
LABEL org.opencontainers.image.authors=MariaDB Community org.opencontainers.image.title=MariaDB Database org.opencontainers.image.description=MariaDB Database for relational SQL org.opencontainers.image.documentation=https://hub.docker.com/_/mariadb/ org.opencontainers.image.base.name=docker.io/redhat/ubi9-minimal org.opencontainers.image.licenses=GPL-2.0 org.opencontainers.image.source=https://github.com/MariaDB/mariadb-docker org.opencontainers.image.vendor=MariaDB Community org.opencontainers.image.version=12.3.4 org.opencontainers.image.url=https://github.com/MariaDB/mariadb-docker
# Mon, 14 Dec 2026 21:43:27 GMT
ARG MARIADB_VERSION=12.3.4
# Mon, 14 Dec 2026 21:43:27 GMT
ENV MARIADB_VERSION=12.3.4
# Mon, 14 Dec 2026 21:43:48 GMT
# ARGS: MARIADB_VERSION=12.3.4
RUN set -eux ; 	curl --fail https://dl.fedoraproject.org/pub/epel/RPM-GPG-KEY-EPEL-10 --output /tmp/epelkey.txt ; 	GNUPGHOME="$(mktemp -d)"; export GNUPGHOME ; 	gpg --batch --import /tmp/epelkey.txt ; 	gpg --batch --armor --export 7D8D15CBFC4E62688591FB2633D98517E37ED158 > /tmp/epelkey.txt ; 	rpmkeys --import /tmp/epelkey.txt ; 	curl --fail https://dl.fedoraproject.org/pub/epel/epel-release-latest-10.noarch.rpm --output /tmp/epel-release-latest-10.noarch.rpm ; 	rpm -K /tmp/epel-release-latest-10.noarch.rpm ; 	rpm -ivh /tmp/epel-release-latest-10.noarch.rpm ; 	rm /tmp/epelkey.txt /tmp/epel-release-latest-10.noarch.rpm ; 	curl --fail https://archive.mariadb.org/PublicKey --output /tmp/MariaDB-Server-GPG-KEY ; 	gpg --batch --import /tmp/MariaDB-Server-GPG-KEY; 	gpg --batch --armor --export 177F4010FE56CA3336300305F1656F24C74CD1D8 > /tmp/MariaDB-Server-GPG-KEY ; 	rpmkeys --import /tmp/MariaDB-Server-GPG-KEY ; 	rm -rf "$GNUPGHOME" /tmp/MariaDB-Server-GPG-KEY ; 	unset GNUPGHOME ; 	microdnf update -y ; 	microdnf install -y tzdata ; 	microdnf install --enablerepo=epel --disablerepo=mariadb --releasever=10.1 -y procps-ng zstd xz gzip tar jemalloc gperftools-libs pwgen pv util-linux-core ; 	mkdir -p /etc/mysql/conf.d /etc/mysql/mariadb.conf.d/ /var/lib/mysql/mysql /run/mariadb /usr/lib64/galera ; 	chmod ugo+rwx,o+t /run/mariadb ; 	microdnf install -y MariaDB-backup-${MARIADB_VERSION}  MariaDB-server-galera-${MARIADB_VERSION} ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib/libgalera_smm.so ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib64/galera/libgalera_smm.so ; 	openssl list -providers | awk '/^\s*fips/{f=1} f && /status: active/{print "FIPS is active"; found=1; exit 0} END { if (!found) { print "FIPS is not active"; exit 1} }'; 	microdnf clean all ; 	rmdir /var/lib/mysql/mysql ; 	chown -R mysql:mysql /var/lib/mysql /run/mariadb ; 	mkdir /licenses ; 	ln -s /usr/share/doc/MariaDB-server-${MARIADB_VERSION}/COPYING /licenses/GPL-2 ; 	ln -s /usr/share/licenses /licenses/package-licenses ; 	ln -s Apache-2.0-license /licenses/gosu # buildkit
# Mon, 14 Dec 2026 21:43:48 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 21:43:48 GMT
# ARGS: MARIADB_VERSION=12.3.4
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 14 Dec 2026 21:43:48 GMT
COPY healthcheck.sh /usr/local/bin/healthcheck.sh # buildkit
# Mon, 14 Dec 2026 21:43:48 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:43:48 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 21:43:48 GMT
USER mysql
# Mon, 14 Dec 2026 21:43:48 GMT
EXPOSE map[3306/tcp:{}]
# Mon, 14 Dec 2026 21:43:48 GMT
CMD ["mariadbd"]
```

-	Layers:
	-	`sha256:f478f555ab7537e2eaa1e425e2c28c64d7cca58f6a09dc10edf9e99ad3155d59`  
		Last Modified: Mon, 14 Dec 2026 12:19:29 GMT  
		Size: 34.8 MB (34830615 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab035b39510045cf67f8c5485d96e30d5d20509784fc427c961fb095f453215b`  
		Last Modified: Mon, 14 Dec 2026 21:42:12 GMT  
		Size: 283.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1e087b775b4a10b36d77c7d55a474fc916b1a3818c0437989b3c0e951f843dc3`  
		Last Modified: Mon, 14 Dec 2026 21:42:12 GMT  
		Size: 2.3 MB (2336121 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c435d758e267eb2276489da58d3c5799e4a90a3015f9f982e903cc0532c93984`  
		Last Modified: Mon, 14 Dec 2026 21:42:13 GMT  
		Size: 10.4 MB (10369617 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d010ab922f6d15dba037ea97060a52c5c614871545eff16c6e6ee10991fa54f0`  
		Last Modified: Mon, 14 Dec 2026 21:42:12 GMT  
		Size: 299.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5c7c41931de6d0bc722bf1ff78d918815cc48e08b164669425c3020317e2cde8`  
		Last Modified: Mon, 14 Dec 2026 21:44:17 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:953eb1265d2680bbdd6f9e3a8c6d473a578e0d03c89e8d2d662857a599d929a1`  
		Last Modified: Mon, 14 Dec 2026 21:44:20 GMT  
		Size: 125.0 MB (124975313 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b4aee1a2550c8c2a142a0ab251e3ae36c3535aa49326e285ab3d15a49f18b253`  
		Last Modified: Mon, 14 Dec 2026 21:44:17 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:565e1d492f79b238e5a81076d71fe2fd8100e67a8198406e95924026ad562596`  
		Last Modified: Mon, 14 Dec 2026 21:44:17 GMT  
		Size: 4.2 KB (4219 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:92370f2278a6c40b060bbea1e7201e34c60f3b7759ba8950e8d6769949e5bdea`  
		Last Modified: Mon, 14 Dec 2026 21:44:18 GMT  
		Size: 8.5 KB (8494 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mariadb:lts-ubi10` - unknown; unknown

```console
$ docker pull mariadb@sha256:4d49aa60747579191e72b4960aa50b798780cd6501c4b029bea70c8a0d0d920f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.9 MB (4931965 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:34a870255dee54a5f89a69f6186fcbecd49f4d122b96cae137ad2c8701a1f7d3`

```dockerfile
```

-	Layers:
	-	`sha256:8d574771a4ff10b9c02333f7ae8b5082748e63fcdc8444129b3a27afe18e282f`  
		Last Modified: Mon, 14 Dec 2026 21:44:17 GMT  
		Size: 4.9 MB (4897593 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ea1524fda622801d3bf8847bc496398adb89daf3b5e2b39616690cb0285f0770`  
		Last Modified: Mon, 14 Dec 2026 21:44:17 GMT  
		Size: 34.4 KB (34372 bytes)  
		MIME: application/vnd.in-toto+json
