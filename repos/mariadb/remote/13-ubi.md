## `mariadb:13-ubi`

```console
$ docker pull mariadb@sha256:3fc9698e13c77a3d0919481044af5fd76f31c37b58f81a78bf1283c6f81c333d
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

### `mariadb:13-ubi` - linux; amd64

```console
$ docker pull mariadb@sha256:2cc027b4a7779d02a3c24fc5ee03c09620ee3bd2164672c218385b1afddb3d11
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **167.0 MB (166985226 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3a61c3ad16ed6a692c1352cecea9017353ea4ac646e16b28964ec5560e1f1313`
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
# Mon, 14 Dec 2026 21:43:44 GMT
COPY openssl-fips.conf /etc/pki/tls/openssl-fips.cnf # buildkit
# Mon, 14 Dec 2026 21:43:47 GMT
ENV OPENSSL_CONF=/etc/pki/tls/openssl-fips.cnf
# Mon, 14 Dec 2026 21:43:47 GMT
RUN microdnf install -y shadow-utils && 	groupadd --gid 999 -r mysql && 	useradd -r -g mysql mysql --home-dir /var/lib/mysql --uid 999 && 	microdnf remove -y shadow-utils && 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 21:43:47 GMT
ENV GOSU_VERSION=1.20
# Mon, 14 Dec 2026 21:43:51 GMT
RUN set -eux; 	rpmArch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$rpmArch" in 		aarch64) dpkgArch='arm64' ;; 		armv7*) dpkgArch='armhf' ;; 		i686) dpkgArch='i386' ;; 		ppc64le) dpkgArch='ppc64el' ;; 		s390x|riscv64) dpkgArch=$rpmArch ;; 		x86_64) dpkgArch='amd64' ;; 		*) echo >&2 "error: unknown/unsupported architecture '$rpmArch'"; exit 1 ;; 	esac; 	curl --fail --location --output /usr/local/bin/gosu https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch} ; 	curl --fail --location --output /usr/local/bin/gosu.asc https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch}.asc; 	GNUPGHOME="$(mktemp -d)"; 	export GNUPGHOME; 	microdnf install -y gnupg2; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	chmod a+x /usr/local/bin/gosu; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 21:43:51 GMT
COPY --chmod=0644 docker.cnf /etc/my.cnf.d/ # buildkit
# Mon, 14 Dec 2026 21:43:51 GMT
COPY MariaDB.repo /etc/yum.repos.d/ # buildkit
# Mon, 14 Dec 2026 21:43:51 GMT
LABEL name=MariaDB Server vendor=MariaDB Community version=13.1.2 release=Refer to Annotations org.opencontainers.image.{revision,source} summary=MariaDB Database description=MariaDB Database for relational SQL
# Mon, 14 Dec 2026 21:43:51 GMT
LABEL org.opencontainers.image.authors=MariaDB Community org.opencontainers.image.title=MariaDB Database org.opencontainers.image.description=MariaDB Database for relational SQL org.opencontainers.image.documentation=https://hub.docker.com/_/mariadb/ org.opencontainers.image.base.name=docker.io/redhat/ubi9-minimal org.opencontainers.image.licenses=GPL-2.0 org.opencontainers.image.source=https://github.com/MariaDB/mariadb-docker org.opencontainers.image.vendor=MariaDB Community org.opencontainers.image.version=13.1.2 org.opencontainers.image.url=https://github.com/MariaDB/mariadb-docker
# Mon, 14 Dec 2026 21:43:51 GMT
ARG MARIADB_VERSION=13.1.2
# Mon, 14 Dec 2026 21:43:51 GMT
ENV MARIADB_VERSION=13.1.2
# Mon, 14 Dec 2026 21:44:16 GMT
# ARGS: MARIADB_VERSION=13.1.2
RUN set -eux ; 	curl --fail https://dl.fedoraproject.org/pub/epel/RPM-GPG-KEY-EPEL-10 --output /tmp/epelkey.txt ; 	GNUPGHOME="$(mktemp -d)"; export GNUPGHOME ; 	gpg --batch --import /tmp/epelkey.txt ; 	gpg --batch --armor --export 7D8D15CBFC4E62688591FB2633D98517E37ED158 > /tmp/epelkey.txt ; 	rpmkeys --import /tmp/epelkey.txt ; 	curl --fail https://dl.fedoraproject.org/pub/epel/epel-release-latest-10.noarch.rpm --output /tmp/epel-release-latest-10.noarch.rpm ; 	rpm -K /tmp/epel-release-latest-10.noarch.rpm ; 	rpm -ivh /tmp/epel-release-latest-10.noarch.rpm ; 	rm /tmp/epelkey.txt /tmp/epel-release-latest-10.noarch.rpm ; 	curl --fail https://archive.mariadb.org/PublicKey --output /tmp/MariaDB-Server-GPG-KEY ; 	gpg --batch --import /tmp/MariaDB-Server-GPG-KEY; 	gpg --batch --armor --export 177F4010FE56CA3336300305F1656F24C74CD1D8 > /tmp/MariaDB-Server-GPG-KEY ; 	rpmkeys --import /tmp/MariaDB-Server-GPG-KEY ; 	rm -rf "$GNUPGHOME" /tmp/MariaDB-Server-GPG-KEY ; 	unset GNUPGHOME ; 	microdnf update -y ; 	microdnf install -y tzdata ; 	microdnf install --enablerepo=epel --disablerepo=mariadb --releasever=10.1 -y procps-ng zstd xz gzip tar jemalloc gperftools-libs pwgen pv util-linux-core ; 	mkdir -p /etc/mysql/conf.d /etc/mysql/mariadb.conf.d/ /var/lib/mysql/mysql /run/mariadb /usr/lib64/galera ; 	chmod ugo+rwx,o+t /run/mariadb ; 	microdnf install -y MariaDB-backup-${MARIADB_VERSION}  MariaDB-server-galera-${MARIADB_VERSION} ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib/libgalera_smm.so ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib64/galera/libgalera_smm.so ; 	openssl list -providers | awk '/^\s*fips/{f=1} f && /status: active/{print "FIPS is active"; found=1; exit 0} END { if (!found) { print "FIPS is not active"; exit 1} }'; 	microdnf clean all ; 	rmdir /var/lib/mysql/mysql ; 	chown -R mysql:mysql /var/lib/mysql /run/mariadb ; 	mkdir /licenses ; 	ln -s /usr/share/doc/MariaDB-server-${MARIADB_VERSION}/COPYING /licenses/GPL-2 ; 	ln -s /usr/share/licenses /licenses/package-licenses ; 	ln -s Apache-2.0-license /licenses/gosu # buildkit
# Mon, 14 Dec 2026 21:44:16 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 21:44:16 GMT
# ARGS: MARIADB_VERSION=13.1.2
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 14 Dec 2026 21:44:16 GMT
COPY healthcheck.sh /usr/local/bin/healthcheck.sh # buildkit
# Mon, 14 Dec 2026 21:44:16 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:44:16 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 21:44:16 GMT
USER mysql
# Mon, 14 Dec 2026 21:44:16 GMT
EXPOSE map[3306/tcp:{}]
# Mon, 14 Dec 2026 21:44:16 GMT
CMD ["mariadbd"]
```

-	Layers:
	-	`sha256:b2e3d6f312f235c6d2a70b54a5e47c3cca5817f8d5d23a250650bfa2b5593407`  
		Last Modified: Mon, 14 Dec 2026 07:22:24 GMT  
		Size: 35.0 MB (35001437 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3bf1772f590812d1b3f6e07a5f6ab85b80933de348bfdb6ee8539394c30c228`  
		Last Modified: Mon, 14 Dec 2026 21:44:35 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79d1514c363f71332f1b85bd9f7cbbbe146189039c2dad826de1a33e174b4ecb`  
		Last Modified: Mon, 14 Dec 2026 21:44:35 GMT  
		Size: 2.3 MB (2322615 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:06eaab7a92b0e36c3b59751afc9fb475dc2b009e83a9ddef6a1211ea89123661`  
		Last Modified: Mon, 14 Dec 2026 21:44:35 GMT  
		Size: 10.2 MB (10228904 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4982917fac7997c52fda9c15df93b0fcce60c1456066c36a52d07699daa3897b`  
		Last Modified: Mon, 14 Dec 2026 21:44:35 GMT  
		Size: 300.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d4cf3ac2e611f5d9f286903c6ba73472edd99314197829e581efbdc2e1c925ea`  
		Last Modified: Mon, 14 Dec 2026 21:44:36 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8cb5c52b859d274b97ebc3a51f7cb020197aa4d768acbfa98a1155df6c3c77c8`  
		Last Modified: Mon, 14 Dec 2026 21:44:39 GMT  
		Size: 119.4 MB (119418543 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:268721437c7ac494cc3aada94160ae1319d2aa7d908b96c9cacac17494ebca16`  
		Last Modified: Mon, 14 Dec 2026 21:44:36 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e756907d6b3bc9cc3ee347a5aabd35701d8b283e79e1235b7c6fbed2da3ceb14`  
		Last Modified: Mon, 14 Dec 2026 21:44:37 GMT  
		Size: 4.2 KB (4210 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a18eee61c4520b5d0762d837741e2f9ef604ce891d6527d0661a65ffc983d05c`  
		Last Modified: Mon, 14 Dec 2026 21:44:37 GMT  
		Size: 8.5 KB (8487 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mariadb:13-ubi` - unknown; unknown

```console
$ docker pull mariadb@sha256:765fdb39fa810a7c1d437186422b2d6b211e37b1f928c10d93b82dbec55b0de4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.9 MB (4937625 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0b0c35ebe06060b8b63f197a852b24496433735098ce71dfe4b98ecd24faec58`

```dockerfile
```

-	Layers:
	-	`sha256:867c0f507cd45f03ccb4d6927d2140c6a2f80d78fb25674bd64d3603bce2c388`  
		Last Modified: Mon, 14 Dec 2026 21:44:35 GMT  
		Size: 4.9 MB (4903873 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:df87c275b77ba37a2b08a9be850023f5331a0e55f84e320908a48214c76856fe`  
		Last Modified: Mon, 14 Dec 2026 21:44:35 GMT  
		Size: 33.8 KB (33752 bytes)  
		MIME: application/vnd.in-toto+json

### `mariadb:13-ubi` - linux; arm64 variant v8

```console
$ docker pull mariadb@sha256:c2e6d9d68049e0d5ae9dd1240eef0a1e85264125896896f3f81958c6570e466b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **162.6 MB (162610866 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dbdeae77bd04801bfa583669c315ee7ce27c8381d1e072477b3f539e268c034b`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mariadbd"]`

```dockerfile
# Mon, 14 Dec 2026 06:21:09 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Mon, 14 Dec 2026 06:21:09 GMT
LABEL maintainer="Red Hat, Inc."
# Mon, 14 Dec 2026 06:21:10 GMT
LABEL vendor="Red Hat, Inc."
# Mon, 14 Dec 2026 06:21:10 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Mon, 14 Dec 2026 06:21:10 GMT
LABEL com.redhat.component="ubi10-minimal-container"       name="ubi10/ubi-minimal"       version="10.3"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       distribution-scope="public"
# Mon, 14 Dec 2026 06:21:10 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Mon, 14 Dec 2026 06:21:10 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 10."
# Mon, 14 Dec 2026 06:21:10 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 14 Dec 2026 06:21:10 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 14 Dec 2026 06:21:10 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10 Minimal"
# Mon, 14 Dec 2026 06:21:10 GMT
LABEL io.openshift.expose-services=""
# Mon, 14 Dec 2026 06:21:10 GMT
LABEL io.openshift.tags="minimal rhel10"
# Mon, 14 Dec 2026 06:21:10 GMT
ENV container oci
# Mon, 14 Dec 2026 06:21:11 GMT
COPY dir:35202a88aae820fd093a7f8151cc02c4e9fd1658524da28cb153bf1c4e2972a3 in /      
# Mon, 14 Dec 2026 06:21:12 GMT
COPY file:5de33b5fc08b00635bccf9134a18978dba13e2250aa51838f9969515a3957847 in /etc/yum.repos.d/.      
# Mon, 14 Dec 2026 06:21:12 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 06:21:12 GMT
COPY dir:0b0c5be4271031b1ca24357573962a2d5c19b97adf660ead210f95883890ae7c in /usr/share/buildinfo/      
# Mon, 14 Dec 2026 06:21:12 GMT
COPY dir:0b0c5be4271031b1ca24357573962a2d5c19b97adf660ead210f95883890ae7c in /root/buildinfo/      
# Mon, 14 Dec 2026 06:21:13 GMT
LABEL "org.opencontainers.image.created"="2026-12-14T06:20:39Z" "org.opencontainers.image.revision"="2898f2f2eda3cd80b14c14bb24929c1dc417f0d7" "build-date"="2026-12-14T06:20:39Z" "architecture"="aarch64" "vcs-ref"="2898f2f2eda3cd80b14c14bb24929c1dc417f0d7" "vcs-type"="git" "release"="1797228972"org.opencontainers.image.created=2026-12-14T06:20:39Z,org.opencontainers.image.revision=2898f2f2eda3cd80b14c14bb24929c1dc417f0d7
# Mon, 14 Dec 2026 21:43:03 GMT
COPY openssl-fips.conf /etc/pki/tls/openssl-fips.cnf # buildkit
# Mon, 14 Dec 2026 21:43:06 GMT
ENV OPENSSL_CONF=/etc/pki/tls/openssl-fips.cnf
# Mon, 14 Dec 2026 21:43:06 GMT
RUN microdnf install -y shadow-utils && 	groupadd --gid 999 -r mysql && 	useradd -r -g mysql mysql --home-dir /var/lib/mysql --uid 999 && 	microdnf remove -y shadow-utils && 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 21:43:06 GMT
ENV GOSU_VERSION=1.20
# Mon, 14 Dec 2026 21:43:11 GMT
RUN set -eux; 	rpmArch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$rpmArch" in 		aarch64) dpkgArch='arm64' ;; 		armv7*) dpkgArch='armhf' ;; 		i686) dpkgArch='i386' ;; 		ppc64le) dpkgArch='ppc64el' ;; 		s390x|riscv64) dpkgArch=$rpmArch ;; 		x86_64) dpkgArch='amd64' ;; 		*) echo >&2 "error: unknown/unsupported architecture '$rpmArch'"; exit 1 ;; 	esac; 	curl --fail --location --output /usr/local/bin/gosu https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch} ; 	curl --fail --location --output /usr/local/bin/gosu.asc https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch}.asc; 	GNUPGHOME="$(mktemp -d)"; 	export GNUPGHOME; 	microdnf install -y gnupg2; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	chmod a+x /usr/local/bin/gosu; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	gosu --version; 	gosu nobody true # buildkit
# Mon, 14 Dec 2026 21:43:11 GMT
COPY --chmod=0644 docker.cnf /etc/my.cnf.d/ # buildkit
# Mon, 14 Dec 2026 21:43:11 GMT
COPY MariaDB.repo /etc/yum.repos.d/ # buildkit
# Mon, 14 Dec 2026 21:43:11 GMT
LABEL name=MariaDB Server vendor=MariaDB Community version=13.1.2 release=Refer to Annotations org.opencontainers.image.{revision,source} summary=MariaDB Database description=MariaDB Database for relational SQL
# Mon, 14 Dec 2026 21:43:11 GMT
LABEL org.opencontainers.image.authors=MariaDB Community org.opencontainers.image.title=MariaDB Database org.opencontainers.image.description=MariaDB Database for relational SQL org.opencontainers.image.documentation=https://hub.docker.com/_/mariadb/ org.opencontainers.image.base.name=docker.io/redhat/ubi9-minimal org.opencontainers.image.licenses=GPL-2.0 org.opencontainers.image.source=https://github.com/MariaDB/mariadb-docker org.opencontainers.image.vendor=MariaDB Community org.opencontainers.image.version=13.1.2 org.opencontainers.image.url=https://github.com/MariaDB/mariadb-docker
# Mon, 14 Dec 2026 21:43:11 GMT
ARG MARIADB_VERSION=13.1.2
# Mon, 14 Dec 2026 21:43:11 GMT
ENV MARIADB_VERSION=13.1.2
# Mon, 14 Dec 2026 21:43:39 GMT
# ARGS: MARIADB_VERSION=13.1.2
RUN set -eux ; 	curl --fail https://dl.fedoraproject.org/pub/epel/RPM-GPG-KEY-EPEL-10 --output /tmp/epelkey.txt ; 	GNUPGHOME="$(mktemp -d)"; export GNUPGHOME ; 	gpg --batch --import /tmp/epelkey.txt ; 	gpg --batch --armor --export 7D8D15CBFC4E62688591FB2633D98517E37ED158 > /tmp/epelkey.txt ; 	rpmkeys --import /tmp/epelkey.txt ; 	curl --fail https://dl.fedoraproject.org/pub/epel/epel-release-latest-10.noarch.rpm --output /tmp/epel-release-latest-10.noarch.rpm ; 	rpm -K /tmp/epel-release-latest-10.noarch.rpm ; 	rpm -ivh /tmp/epel-release-latest-10.noarch.rpm ; 	rm /tmp/epelkey.txt /tmp/epel-release-latest-10.noarch.rpm ; 	curl --fail https://archive.mariadb.org/PublicKey --output /tmp/MariaDB-Server-GPG-KEY ; 	gpg --batch --import /tmp/MariaDB-Server-GPG-KEY; 	gpg --batch --armor --export 177F4010FE56CA3336300305F1656F24C74CD1D8 > /tmp/MariaDB-Server-GPG-KEY ; 	rpmkeys --import /tmp/MariaDB-Server-GPG-KEY ; 	rm -rf "$GNUPGHOME" /tmp/MariaDB-Server-GPG-KEY ; 	unset GNUPGHOME ; 	microdnf update -y ; 	microdnf install -y tzdata ; 	microdnf install --enablerepo=epel --disablerepo=mariadb --releasever=10.1 -y procps-ng zstd xz gzip tar jemalloc gperftools-libs pwgen pv util-linux-core ; 	mkdir -p /etc/mysql/conf.d /etc/mysql/mariadb.conf.d/ /var/lib/mysql/mysql /run/mariadb /usr/lib64/galera ; 	chmod ugo+rwx,o+t /run/mariadb ; 	microdnf install -y MariaDB-backup-${MARIADB_VERSION}  MariaDB-server-galera-${MARIADB_VERSION} ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib/libgalera_smm.so ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib64/galera/libgalera_smm.so ; 	openssl list -providers | awk '/^\s*fips/{f=1} f && /status: active/{print "FIPS is active"; found=1; exit 0} END { if (!found) { print "FIPS is not active"; exit 1} }'; 	microdnf clean all ; 	rmdir /var/lib/mysql/mysql ; 	chown -R mysql:mysql /var/lib/mysql /run/mariadb ; 	mkdir /licenses ; 	ln -s /usr/share/doc/MariaDB-server-${MARIADB_VERSION}/COPYING /licenses/GPL-2 ; 	ln -s /usr/share/licenses /licenses/package-licenses ; 	ln -s Apache-2.0-license /licenses/gosu # buildkit
# Mon, 14 Dec 2026 21:43:39 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 21:43:39 GMT
# ARGS: MARIADB_VERSION=13.1.2
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 14 Dec 2026 21:43:39 GMT
COPY healthcheck.sh /usr/local/bin/healthcheck.sh # buildkit
# Mon, 14 Dec 2026 21:43:39 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:43:39 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 21:43:39 GMT
USER mysql
# Mon, 14 Dec 2026 21:43:39 GMT
EXPOSE map[3306/tcp:{}]
# Mon, 14 Dec 2026 21:43:39 GMT
CMD ["mariadbd"]
```

-	Layers:
	-	`sha256:a25dd8333a96e96f02c442d3280df00a2c45e833bd5f95b565d3e949255003e4`  
		Last Modified: Mon, 14 Dec 2026 07:22:27 GMT  
		Size: 33.2 MB (33166438 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:245b0ec5af95b86cd7c87cc9b5c8c3efea52eab13a1ccd0606594572ae2ac26d`  
		Last Modified: Mon, 14 Dec 2026 21:44:00 GMT  
		Size: 281.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5877b0b85dfc03493d6bbc65d19b323a6996c7309746e5914332d4a9b4c62880`  
		Last Modified: Mon, 14 Dec 2026 21:44:00 GMT  
		Size: 2.3 MB (2315621 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4039ae1bc2a785449065421e4b2409838023a017c31cd6f91f665baea331393`  
		Last Modified: Mon, 14 Dec 2026 21:44:01 GMT  
		Size: 10.0 MB (10010042 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a730dde999a6ec62e45b4a2968a951b0538cf54aaebc575ad7641544c82ad1ab`  
		Last Modified: Mon, 14 Dec 2026 21:44:00 GMT  
		Size: 298.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5c1cfd59b592ecb066bb710e81726c36a239f6cb0228e9c9acacf545f2aac847`  
		Last Modified: Mon, 14 Dec 2026 21:44:01 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:92b9711c3a9cdd788d2708b3ea1bab408651289aa967c77213e0e042c9850a98`  
		Last Modified: Mon, 14 Dec 2026 21:44:04 GMT  
		Size: 117.1 MB (117105028 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fe1e4b754509310f5ace40aa2f3e44ac58376d77ac35c6c2853e3c89fddfb110`  
		Last Modified: Mon, 14 Dec 2026 21:44:02 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5ea668e3ed817eb1327274660d7f2c45caadecd3508e90cb607207fadd7cacec`  
		Last Modified: Mon, 14 Dec 2026 21:44:02 GMT  
		Size: 4.2 KB (4218 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8481fbc80d8b3fc59d984f63260899cba81b968d1ea9aa1d0044eb3823129b05`  
		Last Modified: Mon, 14 Dec 2026 21:44:03 GMT  
		Size: 8.5 KB (8492 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mariadb:13-ubi` - unknown; unknown

```console
$ docker pull mariadb@sha256:8978ea76df08c62583cdc9deffee54787e3b7f8ca95671abf23b69647296612a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.9 MB (4937873 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c82eaf3ef47589769d11327ee8ae71486f8458b2d0922fe42a4a8c72c0d59e99`

```dockerfile
```

-	Layers:
	-	`sha256:977b7fb10e6cea93b0a7aaaf41f4f74f0100b9209f9bed5bb2ed638c889d5162`  
		Last Modified: Mon, 14 Dec 2026 21:44:00 GMT  
		Size: 4.9 MB (4903954 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a5eda450fabdb305c2094b21aa0d3bb30f5dc84041c0258bf00fc71d26f6b29b`  
		Last Modified: Mon, 14 Dec 2026 21:44:00 GMT  
		Size: 33.9 KB (33919 bytes)  
		MIME: application/vnd.in-toto+json

### `mariadb:13-ubi` - linux; ppc64le

```console
$ docker pull mariadb@sha256:02a860309aeb159734a0c9e9abda7c10507d90483d6915ca699cbe6a7fae7528
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **178.3 MB (178291511 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:533e4bd9d6e684c227d8a56559eed4e74e2b1ae0b574e5cc88c7ea8c45b0fec0`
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
# Mon, 14 Dec 2026 21:56:35 GMT
COPY MariaDB.repo /etc/yum.repos.d/ # buildkit
# Mon, 14 Dec 2026 21:56:35 GMT
LABEL name=MariaDB Server vendor=MariaDB Community version=13.1.2 release=Refer to Annotations org.opencontainers.image.{revision,source} summary=MariaDB Database description=MariaDB Database for relational SQL
# Mon, 14 Dec 2026 21:56:35 GMT
LABEL org.opencontainers.image.authors=MariaDB Community org.opencontainers.image.title=MariaDB Database org.opencontainers.image.description=MariaDB Database for relational SQL org.opencontainers.image.documentation=https://hub.docker.com/_/mariadb/ org.opencontainers.image.base.name=docker.io/redhat/ubi9-minimal org.opencontainers.image.licenses=GPL-2.0 org.opencontainers.image.source=https://github.com/MariaDB/mariadb-docker org.opencontainers.image.vendor=MariaDB Community org.opencontainers.image.version=13.1.2 org.opencontainers.image.url=https://github.com/MariaDB/mariadb-docker
# Mon, 14 Dec 2026 21:56:35 GMT
ARG MARIADB_VERSION=13.1.2
# Mon, 14 Dec 2026 21:56:35 GMT
ENV MARIADB_VERSION=13.1.2
# Mon, 14 Dec 2026 21:57:27 GMT
# ARGS: MARIADB_VERSION=13.1.2
RUN set -eux ; 	curl --fail https://dl.fedoraproject.org/pub/epel/RPM-GPG-KEY-EPEL-10 --output /tmp/epelkey.txt ; 	GNUPGHOME="$(mktemp -d)"; export GNUPGHOME ; 	gpg --batch --import /tmp/epelkey.txt ; 	gpg --batch --armor --export 7D8D15CBFC4E62688591FB2633D98517E37ED158 > /tmp/epelkey.txt ; 	rpmkeys --import /tmp/epelkey.txt ; 	curl --fail https://dl.fedoraproject.org/pub/epel/epel-release-latest-10.noarch.rpm --output /tmp/epel-release-latest-10.noarch.rpm ; 	rpm -K /tmp/epel-release-latest-10.noarch.rpm ; 	rpm -ivh /tmp/epel-release-latest-10.noarch.rpm ; 	rm /tmp/epelkey.txt /tmp/epel-release-latest-10.noarch.rpm ; 	curl --fail https://archive.mariadb.org/PublicKey --output /tmp/MariaDB-Server-GPG-KEY ; 	gpg --batch --import /tmp/MariaDB-Server-GPG-KEY; 	gpg --batch --armor --export 177F4010FE56CA3336300305F1656F24C74CD1D8 > /tmp/MariaDB-Server-GPG-KEY ; 	rpmkeys --import /tmp/MariaDB-Server-GPG-KEY ; 	rm -rf "$GNUPGHOME" /tmp/MariaDB-Server-GPG-KEY ; 	unset GNUPGHOME ; 	microdnf update -y ; 	microdnf install -y tzdata ; 	microdnf install --enablerepo=epel --disablerepo=mariadb --releasever=10.1 -y procps-ng zstd xz gzip tar jemalloc gperftools-libs pwgen pv util-linux-core ; 	mkdir -p /etc/mysql/conf.d /etc/mysql/mariadb.conf.d/ /var/lib/mysql/mysql /run/mariadb /usr/lib64/galera ; 	chmod ugo+rwx,o+t /run/mariadb ; 	microdnf install -y MariaDB-backup-${MARIADB_VERSION}  MariaDB-server-galera-${MARIADB_VERSION} ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib/libgalera_smm.so ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib64/galera/libgalera_smm.so ; 	openssl list -providers | awk '/^\s*fips/{f=1} f && /status: active/{print "FIPS is active"; found=1; exit 0} END { if (!found) { print "FIPS is not active"; exit 1} }'; 	microdnf clean all ; 	rmdir /var/lib/mysql/mysql ; 	chown -R mysql:mysql /var/lib/mysql /run/mariadb ; 	mkdir /licenses ; 	ln -s /usr/share/doc/MariaDB-server-${MARIADB_VERSION}/COPYING /licenses/GPL-2 ; 	ln -s /usr/share/licenses /licenses/package-licenses ; 	ln -s Apache-2.0-license /licenses/gosu # buildkit
# Mon, 14 Dec 2026 21:57:27 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 21:57:28 GMT
# ARGS: MARIADB_VERSION=13.1.2
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 14 Dec 2026 21:57:29 GMT
COPY healthcheck.sh /usr/local/bin/healthcheck.sh # buildkit
# Mon, 14 Dec 2026 21:57:31 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:57:31 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 21:57:31 GMT
USER mysql
# Mon, 14 Dec 2026 21:57:31 GMT
EXPOSE map[3306/tcp:{}]
# Mon, 14 Dec 2026 21:57:31 GMT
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
	-	`sha256:703478c511d053037e453d72d18fa3afe07588c6ee91cb4671707e09c965bf40`  
		Last Modified: Mon, 14 Dec 2026 21:58:24 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6b291b201773a8abe7734b0682e2d86f6081d48fd93d7e8f99fcf81c489c581c`  
		Last Modified: Mon, 14 Dec 2026 21:58:28 GMT  
		Size: 126.1 MB (126101204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5d3d89110e9a7eae6e6d6c88d99c03bebc6b3f8cf30ec1db36c223fc6a6bcb60`  
		Last Modified: Mon, 14 Dec 2026 21:58:24 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:95ffd8861c2db007ee2e7c620ee036a165b0b9d65bb9edd28b8ec5941ab0137d`  
		Last Modified: Mon, 14 Dec 2026 21:58:25 GMT  
		Size: 4.2 KB (4218 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e59ccc61e50f59466091ea03108e80aa47f306a5e5f05d77265993531da28928`  
		Last Modified: Mon, 14 Dec 2026 21:58:25 GMT  
		Size: 8.5 KB (8494 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mariadb:13-ubi` - unknown; unknown

```console
$ docker pull mariadb@sha256:bc7caf30884dba6b23732cf60d14c2d42168e2e1ad9191aad8dd4b36a63c8f6f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.9 MB (4925430 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c643bede5d947af28a69857b588360068bacd509fd4a896e66c8642e3d2c0363`

```dockerfile
```

-	Layers:
	-	`sha256:d59b05d2d6408322fbd1add57576cd67af2e4bc71653fb5021be745301ea2909`  
		Last Modified: Mon, 14 Dec 2026 21:58:23 GMT  
		Size: 4.9 MB (4893064 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:99e673f874886ab55a15e3d8a40bd6c7c69cd904de89ff24004fceff9f2aa1ef`  
		Last Modified: Mon, 14 Dec 2026 21:58:23 GMT  
		Size: 32.4 KB (32366 bytes)  
		MIME: application/vnd.in-toto+json

### `mariadb:13-ubi` - linux; s390x

```console
$ docker pull mariadb@sha256:b9cc0bf1e96aa3aebcf0366099e4a6cf0f6ec3e5610054a3b2241389fb90be4e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **173.1 MB (173116915 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6809cbcb6ec6634d7dbf69036efbe94079cfcb210a66c2886482b1cb5904fa8e`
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
# Mon, 14 Dec 2026 21:42:33 GMT
COPY MariaDB.repo /etc/yum.repos.d/ # buildkit
# Mon, 14 Dec 2026 21:42:33 GMT
LABEL name=MariaDB Server vendor=MariaDB Community version=13.1.2 release=Refer to Annotations org.opencontainers.image.{revision,source} summary=MariaDB Database description=MariaDB Database for relational SQL
# Mon, 14 Dec 2026 21:42:33 GMT
LABEL org.opencontainers.image.authors=MariaDB Community org.opencontainers.image.title=MariaDB Database org.opencontainers.image.description=MariaDB Database for relational SQL org.opencontainers.image.documentation=https://hub.docker.com/_/mariadb/ org.opencontainers.image.base.name=docker.io/redhat/ubi9-minimal org.opencontainers.image.licenses=GPL-2.0 org.opencontainers.image.source=https://github.com/MariaDB/mariadb-docker org.opencontainers.image.vendor=MariaDB Community org.opencontainers.image.version=13.1.2 org.opencontainers.image.url=https://github.com/MariaDB/mariadb-docker
# Mon, 14 Dec 2026 21:42:33 GMT
ARG MARIADB_VERSION=13.1.2
# Mon, 14 Dec 2026 21:42:33 GMT
ENV MARIADB_VERSION=13.1.2
# Mon, 14 Dec 2026 21:42:54 GMT
# ARGS: MARIADB_VERSION=13.1.2
RUN set -eux ; 	curl --fail https://dl.fedoraproject.org/pub/epel/RPM-GPG-KEY-EPEL-10 --output /tmp/epelkey.txt ; 	GNUPGHOME="$(mktemp -d)"; export GNUPGHOME ; 	gpg --batch --import /tmp/epelkey.txt ; 	gpg --batch --armor --export 7D8D15CBFC4E62688591FB2633D98517E37ED158 > /tmp/epelkey.txt ; 	rpmkeys --import /tmp/epelkey.txt ; 	curl --fail https://dl.fedoraproject.org/pub/epel/epel-release-latest-10.noarch.rpm --output /tmp/epel-release-latest-10.noarch.rpm ; 	rpm -K /tmp/epel-release-latest-10.noarch.rpm ; 	rpm -ivh /tmp/epel-release-latest-10.noarch.rpm ; 	rm /tmp/epelkey.txt /tmp/epel-release-latest-10.noarch.rpm ; 	curl --fail https://archive.mariadb.org/PublicKey --output /tmp/MariaDB-Server-GPG-KEY ; 	gpg --batch --import /tmp/MariaDB-Server-GPG-KEY; 	gpg --batch --armor --export 177F4010FE56CA3336300305F1656F24C74CD1D8 > /tmp/MariaDB-Server-GPG-KEY ; 	rpmkeys --import /tmp/MariaDB-Server-GPG-KEY ; 	rm -rf "$GNUPGHOME" /tmp/MariaDB-Server-GPG-KEY ; 	unset GNUPGHOME ; 	microdnf update -y ; 	microdnf install -y tzdata ; 	microdnf install --enablerepo=epel --disablerepo=mariadb --releasever=10.1 -y procps-ng zstd xz gzip tar jemalloc gperftools-libs pwgen pv util-linux-core ; 	mkdir -p /etc/mysql/conf.d /etc/mysql/mariadb.conf.d/ /var/lib/mysql/mysql /run/mariadb /usr/lib64/galera ; 	chmod ugo+rwx,o+t /run/mariadb ; 	microdnf install -y MariaDB-backup-${MARIADB_VERSION}  MariaDB-server-galera-${MARIADB_VERSION} ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib/libgalera_smm.so ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib64/galera/libgalera_smm.so ; 	openssl list -providers | awk '/^\s*fips/{f=1} f && /status: active/{print "FIPS is active"; found=1; exit 0} END { if (!found) { print "FIPS is not active"; exit 1} }'; 	microdnf clean all ; 	rmdir /var/lib/mysql/mysql ; 	chown -R mysql:mysql /var/lib/mysql /run/mariadb ; 	mkdir /licenses ; 	ln -s /usr/share/doc/MariaDB-server-${MARIADB_VERSION}/COPYING /licenses/GPL-2 ; 	ln -s /usr/share/licenses /licenses/package-licenses ; 	ln -s Apache-2.0-license /licenses/gosu # buildkit
# Mon, 14 Dec 2026 21:42:54 GMT
VOLUME [/var/lib/mysql]
# Mon, 14 Dec 2026 21:42:54 GMT
# ARGS: MARIADB_VERSION=13.1.2
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 14 Dec 2026 21:42:54 GMT
COPY healthcheck.sh /usr/local/bin/healthcheck.sh # buildkit
# Mon, 14 Dec 2026 21:42:54 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:42:54 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 21:42:54 GMT
USER mysql
# Mon, 14 Dec 2026 21:42:54 GMT
EXPOSE map[3306/tcp:{}]
# Mon, 14 Dec 2026 21:42:54 GMT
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
	-	`sha256:b703a4f726f25b5a75e0dd05bb68903cf9c1397bdf60915b28281be5fe7d3f57`  
		Last Modified: Mon, 14 Dec 2026 21:43:25 GMT  
		Size: 335.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:85be69a354d37de985dcc483dc64b90a75492c85ac99043adfdc47e505d4ba95`  
		Last Modified: Mon, 14 Dec 2026 21:43:27 GMT  
		Size: 125.6 MB (125566820 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ea53db205b94e0f2619650a7edb7f967af8ed21645acab9788dbd1e3daa2b1c`  
		Last Modified: Mon, 14 Dec 2026 21:43:25 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:04624bea89f058c5cc4a2a2a2dba30ab18ecb6b9d37af1b95015db8c0a2ecc46`  
		Last Modified: Mon, 14 Dec 2026 21:43:25 GMT  
		Size: 4.2 KB (4218 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a061ff33cc605e4cd9f92b59a253100f218b767c977b54507a20dbc9fb207830`  
		Last Modified: Mon, 14 Dec 2026 21:43:26 GMT  
		Size: 8.5 KB (8491 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mariadb:13-ubi` - unknown; unknown

```console
$ docker pull mariadb@sha256:968fb6e1e51f7fb933793604318dd1b9cfbeb86fcab8ae34d059f69527c3b14b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.9 MB (4930737 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:29ea28deb62b5e74d170e1aa93b30e89321c2998fbf0bb60ac3f0da9f7ba94c5`

```dockerfile
```

-	Layers:
	-	`sha256:b3764a00eded987d0a80e21d03953a665ded986f741d6c736e1fc852e030f1e1`  
		Last Modified: Mon, 14 Dec 2026 21:43:25 GMT  
		Size: 4.9 MB (4896985 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fbb6611457ca9a2e4d64bc1bb893bb2c233000052e8b0479e38406851915f2b4`  
		Last Modified: Mon, 14 Dec 2026 21:43:25 GMT  
		Size: 33.8 KB (33752 bytes)  
		MIME: application/vnd.in-toto+json
