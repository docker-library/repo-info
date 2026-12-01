## `mariadb:lts-ubi10`

```console
$ docker pull mariadb@sha256:e0576ef85ff3f2ee1f879759cbbffcd3e84123f9efc5f501c4737a33c91d4070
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
$ docker pull mariadb@sha256:ea6f8c8365d6694131319b4baf54de1dbf13ec16c7ce9e5462eb3914e5e394bb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **166.3 MB (166321854 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dc47d00a8063f7acfffd5ee8e769a83da2b08841478de3735e9d39534cc5c03a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mariadbd"]`

```dockerfile
# Mon, 30 Nov 2026 23:51:39 GMT
LABEL maintainer="Red Hat, Inc."
# Mon, 30 Nov 2026 23:51:39 GMT
LABEL vendor="Red Hat, Inc."
# Mon, 30 Nov 2026 23:51:39 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Mon, 30 Nov 2026 23:51:39 GMT
LABEL com.redhat.component="ubi10-minimal-container"       name="ubi10/ubi-minimal"       version="10.3"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       distribution-scope="public"
# Mon, 30 Nov 2026 23:51:39 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Mon, 30 Nov 2026 23:51:39 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 10."
# Mon, 30 Nov 2026 23:51:39 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 30 Nov 2026 23:51:39 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 30 Nov 2026 23:51:40 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10 Minimal"
# Mon, 30 Nov 2026 23:51:40 GMT
LABEL io.openshift.expose-services=""
# Mon, 30 Nov 2026 23:51:40 GMT
LABEL io.openshift.tags="minimal rhel10"
# Mon, 30 Nov 2026 23:51:40 GMT
ENV container oci
# Mon, 30 Nov 2026 23:51:40 GMT
COPY dir:93c30c698c804eecc26888f75b2eebad9ba385bdd5823ab95b81de9ba66eca23 in /      
# Mon, 30 Nov 2026 23:51:40 GMT
COPY file:5de33b5fc08b00635bccf9134a18978dba13e2250aa51838f9969515a3957847 in /etc/yum.repos.d/.      
# Mon, 30 Nov 2026 23:51:40 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 23:51:41 GMT
COPY dir:9e2d4536eafeab71632e3e17ebd303633d5cc9415880e13b47546f9b278e537e in /usr/share/buildinfo/      
# Mon, 30 Nov 2026 23:51:41 GMT
COPY dir:9e2d4536eafeab71632e3e17ebd303633d5cc9415880e13b47546f9b278e537e in /root/buildinfo/      
# Mon, 30 Nov 2026 23:51:41 GMT
LABEL "org.opencontainers.image.created"="2026-11-30T23:51:18Z" "org.opencontainers.image.revision"="ee9cb3eb15c9a144c3a025be7defba721ac720fe" "build-date"="2026-11-30T23:51:18Z" "architecture"="x86_64" "vcs-ref"="ee9cb3eb15c9a144c3a025be7defba721ac720fe" "vcs-type"="git" "release"="1796082554"org.opencontainers.image.created=2026-11-30T23:51:18Z,org.opencontainers.image.revision=ee9cb3eb15c9a144c3a025be7defba721ac720fe
# Tue, 01 Dec 2026 18:42:20 GMT
COPY openssl-fips.conf /etc/pki/tls/openssl-fips.cnf # buildkit
# Tue, 01 Dec 2026 18:42:25 GMT
ENV OPENSSL_CONF=/etc/pki/tls/openssl-fips.cnf
# Tue, 01 Dec 2026 18:42:25 GMT
RUN microdnf install -y shadow-utils && 	groupadd --gid 999 -r mysql && 	useradd -r -g mysql mysql --home-dir /var/lib/mysql --uid 999 && 	microdnf remove -y shadow-utils && 	microdnf clean all # buildkit
# Tue, 01 Dec 2026 18:42:25 GMT
ENV GOSU_VERSION=1.20
# Tue, 01 Dec 2026 18:42:32 GMT
RUN set -eux; 	rpmArch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$rpmArch" in 		aarch64) dpkgArch='arm64' ;; 		armv7*) dpkgArch='armhf' ;; 		i686) dpkgArch='i386' ;; 		ppc64le) dpkgArch='ppc64el' ;; 		s390x|riscv64) dpkgArch=$rpmArch ;; 		x86_64) dpkgArch='amd64' ;; 		*) echo >&2 "error: unknown/unsupported architecture '$rpmArch'"; exit 1 ;; 	esac; 	curl --fail --location --output /usr/local/bin/gosu https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch} ; 	curl --fail --location --output /usr/local/bin/gosu.asc https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch}.asc; 	GNUPGHOME="$(mktemp -d)"; 	export GNUPGHOME; 	microdnf install -y gnupg2; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	chmod a+x /usr/local/bin/gosu; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 01 Dec 2026 18:42:32 GMT
COPY --chmod=0644 docker.cnf /etc/my.cnf.d/ # buildkit
# Tue, 01 Dec 2026 18:42:32 GMT
COPY MariaDB.repo /etc/yum.repos.d/ # buildkit
# Tue, 01 Dec 2026 18:42:32 GMT
LABEL name=MariaDB Server vendor=MariaDB Community version=12.3.4 release=Refer to Annotations org.opencontainers.image.{revision,source} summary=MariaDB Database description=MariaDB Database for relational SQL
# Tue, 01 Dec 2026 18:42:32 GMT
LABEL org.opencontainers.image.authors=MariaDB Community org.opencontainers.image.title=MariaDB Database org.opencontainers.image.description=MariaDB Database for relational SQL org.opencontainers.image.documentation=https://hub.docker.com/_/mariadb/ org.opencontainers.image.base.name=docker.io/redhat/ubi9-minimal org.opencontainers.image.licenses=GPL-2.0 org.opencontainers.image.source=https://github.com/MariaDB/mariadb-docker org.opencontainers.image.vendor=MariaDB Community org.opencontainers.image.version=12.3.4 org.opencontainers.image.url=https://github.com/MariaDB/mariadb-docker
# Tue, 01 Dec 2026 18:42:32 GMT
ARG MARIADB_VERSION=12.3.4
# Tue, 01 Dec 2026 18:42:32 GMT
ENV MARIADB_VERSION=12.3.4
# Tue, 01 Dec 2026 18:43:04 GMT
# ARGS: MARIADB_VERSION=12.3.4
RUN set -eux ; 	curl --fail https://dl.fedoraproject.org/pub/epel/RPM-GPG-KEY-EPEL-10 --output /tmp/epelkey.txt ; 	GNUPGHOME="$(mktemp -d)"; export GNUPGHOME ; 	gpg --batch --import /tmp/epelkey.txt ; 	gpg --batch --armor --export 7D8D15CBFC4E62688591FB2633D98517E37ED158 > /tmp/epelkey.txt ; 	rpmkeys --import /tmp/epelkey.txt ; 	curl --fail https://dl.fedoraproject.org/pub/epel/epel-release-latest-10.noarch.rpm --output /tmp/epel-release-latest-10.noarch.rpm ; 	rpm -K /tmp/epel-release-latest-10.noarch.rpm ; 	rpm -ivh /tmp/epel-release-latest-10.noarch.rpm ; 	rm /tmp/epelkey.txt /tmp/epel-release-latest-10.noarch.rpm ; 	curl --fail https://archive.mariadb.org/PublicKey --output /tmp/MariaDB-Server-GPG-KEY ; 	gpg --batch --import /tmp/MariaDB-Server-GPG-KEY; 	gpg --batch --armor --export 177F4010FE56CA3336300305F1656F24C74CD1D8 > /tmp/MariaDB-Server-GPG-KEY ; 	rpmkeys --import /tmp/MariaDB-Server-GPG-KEY ; 	rm -rf "$GNUPGHOME" /tmp/MariaDB-Server-GPG-KEY ; 	unset GNUPGHOME ; 	microdnf update -y ; 	microdnf install -y tzdata ; 	microdnf install --enablerepo=epel --disablerepo=mariadb --releasever=10.1 -y procps-ng zstd xz gzip tar jemalloc gperftools-libs pwgen pv util-linux-core ; 	mkdir -p /etc/mysql/conf.d /etc/mysql/mariadb.conf.d/ /var/lib/mysql/mysql /run/mariadb /usr/lib64/galera ; 	chmod ugo+rwx,o+t /run/mariadb ; 	microdnf install -y MariaDB-backup-${MARIADB_VERSION}  MariaDB-server-galera-${MARIADB_VERSION} ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib/libgalera_smm.so ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib64/galera/libgalera_smm.so ; 	openssl list -providers | awk '/^\s*fips/{f=1} f && /status: active/{print "FIPS is active"; found=1; exit 0} END { if (!found) { print "FIPS is not active"; exit 1} }'; 	microdnf clean all ; 	rmdir /var/lib/mysql/mysql ; 	chown -R mysql:mysql /var/lib/mysql /run/mariadb ; 	mkdir /licenses ; 	ln -s /usr/share/doc/MariaDB-server-${MARIADB_VERSION}/COPYING /licenses/GPL-2 ; 	ln -s /usr/share/licenses /licenses/package-licenses ; 	ln -s Apache-2.0-license /licenses/gosu # buildkit
# Tue, 01 Dec 2026 18:43:04 GMT
VOLUME [/var/lib/mysql]
# Tue, 01 Dec 2026 18:43:04 GMT
# ARGS: MARIADB_VERSION=12.3.4
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Tue, 01 Dec 2026 18:43:04 GMT
COPY healthcheck.sh /usr/local/bin/healthcheck.sh # buildkit
# Tue, 01 Dec 2026 18:43:04 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 01 Dec 2026 18:43:04 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 01 Dec 2026 18:43:04 GMT
USER mysql
# Tue, 01 Dec 2026 18:43:04 GMT
EXPOSE map[3306/tcp:{}]
# Tue, 01 Dec 2026 18:43:04 GMT
CMD ["mariadbd"]
```

-	Layers:
	-	`sha256:ffe9628f44f92d3fbd6eb6d37ec2fdc5070b3677df264e1632311f6dce4746af`  
		Last Modified: Tue, 01 Dec 2026 01:29:49 GMT  
		Size: 35.0 MB (34984222 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e9eed95be5f3501b238f4211cbbda296cfa08d21d778e4548efa8e99ba3593c7`  
		Last Modified: Tue, 01 Dec 2026 18:43:23 GMT  
		Size: 280.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eef177b3eca8148ceacb00637aab8210b0a7abb516e8702b1151b750351d76dd`  
		Last Modified: Tue, 01 Dec 2026 18:43:23 GMT  
		Size: 2.3 MB (2313692 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:711919d0ae070d3d28131f06956c0802458f46ed4f46fa0d43718ad5cb3c96ab`  
		Last Modified: Tue, 01 Dec 2026 18:43:23 GMT  
		Size: 10.2 MB (10210943 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c5a52196890a74042e770d78a38a40449575d6034261c8cf6cf71d3be03e4ee6`  
		Last Modified: Tue, 01 Dec 2026 18:43:23 GMT  
		Size: 300.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc8f0d06ca78a1cfd5b9bed87fc86f2486d2c46ebd14980dcf8b7968cdd573b3`  
		Last Modified: Tue, 01 Dec 2026 18:43:24 GMT  
		Size: 333.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d313498ad8117f223b7d9ff61311a18b4df237a05ae2ceb8f50c3d29e1efe947`  
		Last Modified: Tue, 01 Dec 2026 18:43:27 GMT  
		Size: 118.8 MB (118799270 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3ae8e4a40d26bd2e4adfadbb7db92abe34fb7431c1e65f078cbbe6a3aad1405d`  
		Last Modified: Tue, 01 Dec 2026 18:43:24 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d0f93d270dfa7ad75d77f10fb3a7322c8c257851125efbc648ee5cd5b2d45ccf`  
		Last Modified: Tue, 01 Dec 2026 18:43:25 GMT  
		Size: 4.2 KB (4212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:97c8971c84485c597bb5a946b17162aa1f6e1bc9bfb4faa5d998fd88505a0d7b`  
		Last Modified: Tue, 01 Dec 2026 18:43:25 GMT  
		Size: 8.5 KB (8486 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mariadb:lts-ubi10` - unknown; unknown

```console
$ docker pull mariadb@sha256:c14d5887799a928d4043c942556d965cfd26b35c1b4422a1332e74b5138afb37
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.9 MB (4938791 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:29f141f5081b4cfcaa532af7fc8e707c84c3eade314bac1ed17b1b196dd5b799`

```dockerfile
```

-	Layers:
	-	`sha256:aefd25591e7e94fd36d896ee2b9260d4561b7c57ca3b292f59e426fdc8fe3408`  
		Last Modified: Tue, 01 Dec 2026 18:43:23 GMT  
		Size: 4.9 MB (4904421 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c43e6e12b931a6781dd479ca23aa4606d0cfe81c3aedd98bacab935175e03872`  
		Last Modified: Tue, 01 Dec 2026 18:43:23 GMT  
		Size: 34.4 KB (34370 bytes)  
		MIME: application/vnd.in-toto+json

### `mariadb:lts-ubi10` - linux; arm64 variant v8

```console
$ docker pull mariadb@sha256:ef3abad475c097ee3a17953541f37283f5e1a27d79630c58f4073b3c59c5d71d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **162.0 MB (161977111 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:41605774b64d4573fdbe42d09f783dbf76058ed9326d6cf148d6375beb2e6bbd`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mariadbd"]`

```dockerfile
# Mon, 30 Nov 2026 23:55:12 GMT
LABEL maintainer="Red Hat, Inc."
# Mon, 30 Nov 2026 23:55:12 GMT
LABEL vendor="Red Hat, Inc."
# Mon, 30 Nov 2026 23:55:12 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Mon, 30 Nov 2026 23:55:12 GMT
LABEL com.redhat.component="ubi10-minimal-container"       name="ubi10/ubi-minimal"       version="10.3"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       distribution-scope="public"
# Mon, 30 Nov 2026 23:55:12 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Mon, 30 Nov 2026 23:55:12 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 10."
# Mon, 30 Nov 2026 23:55:12 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 30 Nov 2026 23:55:12 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 30 Nov 2026 23:55:12 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10 Minimal"
# Mon, 30 Nov 2026 23:55:12 GMT
LABEL io.openshift.expose-services=""
# Mon, 30 Nov 2026 23:55:12 GMT
LABEL io.openshift.tags="minimal rhel10"
# Mon, 30 Nov 2026 23:55:12 GMT
ENV container oci
# Mon, 30 Nov 2026 23:55:13 GMT
COPY dir:e2a84473a56085c160b8c4a2910a9413e76c3040e43a2b926b7675f505888ace in /      
# Mon, 30 Nov 2026 23:55:14 GMT
COPY file:5de33b5fc08b00635bccf9134a18978dba13e2250aa51838f9969515a3957847 in /etc/yum.repos.d/.      
# Mon, 30 Nov 2026 23:55:14 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 23:55:14 GMT
COPY dir:f280b9334e69ecc18cc5e38307a7ab65616dba7d3cb4d9fedc419597798d0e63 in /usr/share/buildinfo/      
# Mon, 30 Nov 2026 23:55:15 GMT
COPY dir:f280b9334e69ecc18cc5e38307a7ab65616dba7d3cb4d9fedc419597798d0e63 in /root/buildinfo/      
# Mon, 30 Nov 2026 23:55:15 GMT
LABEL "org.opencontainers.image.created"="2026-11-30T23:54:43Z" "org.opencontainers.image.revision"="ee9cb3eb15c9a144c3a025be7defba721ac720fe" "build-date"="2026-11-30T23:54:43Z" "architecture"="aarch64" "vcs-ref"="ee9cb3eb15c9a144c3a025be7defba721ac720fe" "vcs-type"="git" "release"="1796082554"org.opencontainers.image.created=2026-11-30T23:54:43Z,org.opencontainers.image.revision=ee9cb3eb15c9a144c3a025be7defba721ac720fe
# Tue, 01 Dec 2026 18:41:58 GMT
COPY openssl-fips.conf /etc/pki/tls/openssl-fips.cnf # buildkit
# Tue, 01 Dec 2026 18:42:03 GMT
ENV OPENSSL_CONF=/etc/pki/tls/openssl-fips.cnf
# Tue, 01 Dec 2026 18:42:03 GMT
RUN microdnf install -y shadow-utils && 	groupadd --gid 999 -r mysql && 	useradd -r -g mysql mysql --home-dir /var/lib/mysql --uid 999 && 	microdnf remove -y shadow-utils && 	microdnf clean all # buildkit
# Tue, 01 Dec 2026 18:42:03 GMT
ENV GOSU_VERSION=1.20
# Tue, 01 Dec 2026 18:42:09 GMT
RUN set -eux; 	rpmArch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$rpmArch" in 		aarch64) dpkgArch='arm64' ;; 		armv7*) dpkgArch='armhf' ;; 		i686) dpkgArch='i386' ;; 		ppc64le) dpkgArch='ppc64el' ;; 		s390x|riscv64) dpkgArch=$rpmArch ;; 		x86_64) dpkgArch='amd64' ;; 		*) echo >&2 "error: unknown/unsupported architecture '$rpmArch'"; exit 1 ;; 	esac; 	curl --fail --location --output /usr/local/bin/gosu https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch} ; 	curl --fail --location --output /usr/local/bin/gosu.asc https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch}.asc; 	GNUPGHOME="$(mktemp -d)"; 	export GNUPGHOME; 	microdnf install -y gnupg2; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	chmod a+x /usr/local/bin/gosu; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 01 Dec 2026 18:42:09 GMT
COPY --chmod=0644 docker.cnf /etc/my.cnf.d/ # buildkit
# Tue, 01 Dec 2026 18:42:09 GMT
COPY MariaDB.repo /etc/yum.repos.d/ # buildkit
# Tue, 01 Dec 2026 18:42:09 GMT
LABEL name=MariaDB Server vendor=MariaDB Community version=12.3.4 release=Refer to Annotations org.opencontainers.image.{revision,source} summary=MariaDB Database description=MariaDB Database for relational SQL
# Tue, 01 Dec 2026 18:42:09 GMT
LABEL org.opencontainers.image.authors=MariaDB Community org.opencontainers.image.title=MariaDB Database org.opencontainers.image.description=MariaDB Database for relational SQL org.opencontainers.image.documentation=https://hub.docker.com/_/mariadb/ org.opencontainers.image.base.name=docker.io/redhat/ubi9-minimal org.opencontainers.image.licenses=GPL-2.0 org.opencontainers.image.source=https://github.com/MariaDB/mariadb-docker org.opencontainers.image.vendor=MariaDB Community org.opencontainers.image.version=12.3.4 org.opencontainers.image.url=https://github.com/MariaDB/mariadb-docker
# Tue, 01 Dec 2026 18:42:09 GMT
ARG MARIADB_VERSION=12.3.4
# Tue, 01 Dec 2026 18:42:09 GMT
ENV MARIADB_VERSION=12.3.4
# Tue, 01 Dec 2026 18:42:46 GMT
# ARGS: MARIADB_VERSION=12.3.4
RUN set -eux ; 	curl --fail https://dl.fedoraproject.org/pub/epel/RPM-GPG-KEY-EPEL-10 --output /tmp/epelkey.txt ; 	GNUPGHOME="$(mktemp -d)"; export GNUPGHOME ; 	gpg --batch --import /tmp/epelkey.txt ; 	gpg --batch --armor --export 7D8D15CBFC4E62688591FB2633D98517E37ED158 > /tmp/epelkey.txt ; 	rpmkeys --import /tmp/epelkey.txt ; 	curl --fail https://dl.fedoraproject.org/pub/epel/epel-release-latest-10.noarch.rpm --output /tmp/epel-release-latest-10.noarch.rpm ; 	rpm -K /tmp/epel-release-latest-10.noarch.rpm ; 	rpm -ivh /tmp/epel-release-latest-10.noarch.rpm ; 	rm /tmp/epelkey.txt /tmp/epel-release-latest-10.noarch.rpm ; 	curl --fail https://archive.mariadb.org/PublicKey --output /tmp/MariaDB-Server-GPG-KEY ; 	gpg --batch --import /tmp/MariaDB-Server-GPG-KEY; 	gpg --batch --armor --export 177F4010FE56CA3336300305F1656F24C74CD1D8 > /tmp/MariaDB-Server-GPG-KEY ; 	rpmkeys --import /tmp/MariaDB-Server-GPG-KEY ; 	rm -rf "$GNUPGHOME" /tmp/MariaDB-Server-GPG-KEY ; 	unset GNUPGHOME ; 	microdnf update -y ; 	microdnf install -y tzdata ; 	microdnf install --enablerepo=epel --disablerepo=mariadb --releasever=10.1 -y procps-ng zstd xz gzip tar jemalloc gperftools-libs pwgen pv util-linux-core ; 	mkdir -p /etc/mysql/conf.d /etc/mysql/mariadb.conf.d/ /var/lib/mysql/mysql /run/mariadb /usr/lib64/galera ; 	chmod ugo+rwx,o+t /run/mariadb ; 	microdnf install -y MariaDB-backup-${MARIADB_VERSION}  MariaDB-server-galera-${MARIADB_VERSION} ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib/libgalera_smm.so ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib64/galera/libgalera_smm.so ; 	openssl list -providers | awk '/^\s*fips/{f=1} f && /status: active/{print "FIPS is active"; found=1; exit 0} END { if (!found) { print "FIPS is not active"; exit 1} }'; 	microdnf clean all ; 	rmdir /var/lib/mysql/mysql ; 	chown -R mysql:mysql /var/lib/mysql /run/mariadb ; 	mkdir /licenses ; 	ln -s /usr/share/doc/MariaDB-server-${MARIADB_VERSION}/COPYING /licenses/GPL-2 ; 	ln -s /usr/share/licenses /licenses/package-licenses ; 	ln -s Apache-2.0-license /licenses/gosu # buildkit
# Tue, 01 Dec 2026 18:42:46 GMT
VOLUME [/var/lib/mysql]
# Tue, 01 Dec 2026 18:42:46 GMT
# ARGS: MARIADB_VERSION=12.3.4
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Tue, 01 Dec 2026 18:42:46 GMT
COPY healthcheck.sh /usr/local/bin/healthcheck.sh # buildkit
# Tue, 01 Dec 2026 18:42:46 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 01 Dec 2026 18:42:46 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 01 Dec 2026 18:42:46 GMT
USER mysql
# Tue, 01 Dec 2026 18:42:46 GMT
EXPOSE map[3306/tcp:{}]
# Tue, 01 Dec 2026 18:42:46 GMT
CMD ["mariadbd"]
```

-	Layers:
	-	`sha256:7c6153e3c74a04c1030ee1e9ccc9d64fd7ddf77dc403175150b4e4abc6017418`  
		Last Modified: Tue, 01 Dec 2026 03:19:02 GMT  
		Size: 33.1 MB (33075627 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2aa7ca5c94b460cd83f631295733edc09df9fa21732572add09f6e019e4afb78`  
		Last Modified: Tue, 01 Dec 2026 18:43:07 GMT  
		Size: 283.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:802f2c95756ad19f988198813c08b6f3f1e510d889f1df2abb81f67dd8bfc81d`  
		Last Modified: Tue, 01 Dec 2026 18:43:07 GMT  
		Size: 2.3 MB (2309579 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9db0efb1a368925d0b2553a13e36496969724501d163c71c6853a1cdcb895b68`  
		Last Modified: Tue, 01 Dec 2026 18:43:07 GMT  
		Size: 10.0 MB (9992799 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:991eae770f105f7154c92e4d9dcda986b8c3e942d71a42b9ef1039fc39ba47d5`  
		Last Modified: Tue, 01 Dec 2026 18:43:07 GMT  
		Size: 301.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:443efb1b93d82b7430ca9356dd57c300da9399d00b1d5b691efc9e630973fdc3`  
		Last Modified: Tue, 01 Dec 2026 18:43:08 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a124b6c9f19116e2cb995a92e4ac2170afd73134cb28771d538fa8e1c329e4d7`  
		Last Modified: Tue, 01 Dec 2026 18:43:11 GMT  
		Size: 116.6 MB (116585362 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:03630c3083fbc912555a4eb51e7551703e4fc96cd05b3804f09e9c9eec76b1a8`  
		Last Modified: Tue, 01 Dec 2026 18:43:08 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e7f23bd48a872d937e59362b0c4e1e624fdb0650eba2ade032049b1d7e21b743`  
		Last Modified: Tue, 01 Dec 2026 18:43:09 GMT  
		Size: 4.2 KB (4218 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d230ea010c4ed4a01d3f82f91762324b59b49c8bd9b7ef0efcdac9fbe6eddff2`  
		Last Modified: Tue, 01 Dec 2026 18:43:09 GMT  
		Size: 8.5 KB (8492 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mariadb:lts-ubi10` - unknown; unknown

```console
$ docker pull mariadb@sha256:533f65df235eabba9ef064000d1ad0a53c1b773ef5279b7e32fdd02b34fcdb37
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.9 MB (4939081 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9de902fb792ae0fdd2f29c46830cc0a67cefed8043f7c95d76599f4cfc07675e`

```dockerfile
```

-	Layers:
	-	`sha256:a5e6e2ca1ab13701722742aec37721cebe75aa93d74590b3c319e7eced387556`  
		Last Modified: Tue, 01 Dec 2026 18:43:07 GMT  
		Size: 4.9 MB (4904526 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ba8b1622d1548eadbcdcef570eb91b9313be1ab09fbccc9ec8511c142bf450be`  
		Last Modified: Tue, 01 Dec 2026 18:43:07 GMT  
		Size: 34.6 KB (34555 bytes)  
		MIME: application/vnd.in-toto+json

### `mariadb:lts-ubi10` - linux; ppc64le

```console
$ docker pull mariadb@sha256:b1d0dcc08358ff48e505a36167c1df178584d7e10afb982e521d7d11b399af79
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **178.0 MB (177993100 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e74f0f6e2778cbd7cd4bdeda7637dbaeb608a1b99ee5d695477a1c6dfca3bf8e`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mariadbd"]`

```dockerfile
# Mon, 30 Nov 2026 23:54:23 GMT
LABEL maintainer="Red Hat, Inc."
# Mon, 30 Nov 2026 23:54:23 GMT
LABEL vendor="Red Hat, Inc."
# Mon, 30 Nov 2026 23:54:23 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Mon, 30 Nov 2026 23:54:23 GMT
LABEL com.redhat.component="ubi10-minimal-container"       name="ubi10/ubi-minimal"       version="10.3"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       distribution-scope="public"
# Mon, 30 Nov 2026 23:54:23 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Mon, 30 Nov 2026 23:54:23 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 10."
# Mon, 30 Nov 2026 23:54:23 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 30 Nov 2026 23:54:23 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 30 Nov 2026 23:54:23 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10 Minimal"
# Mon, 30 Nov 2026 23:54:24 GMT
LABEL io.openshift.expose-services=""
# Mon, 30 Nov 2026 23:54:24 GMT
LABEL io.openshift.tags="minimal rhel10"
# Mon, 30 Nov 2026 23:54:24 GMT
ENV container oci
# Mon, 30 Nov 2026 23:54:24 GMT
COPY dir:d84d64a7afd3cbdb16794d1897ff199b7a0d6e31c798f056dbdc9a5d30038fe2 in /      
# Mon, 30 Nov 2026 23:54:25 GMT
COPY file:5de33b5fc08b00635bccf9134a18978dba13e2250aa51838f9969515a3957847 in /etc/yum.repos.d/.      
# Mon, 30 Nov 2026 23:54:25 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 23:54:25 GMT
COPY dir:33017c0c0f9ea10aa4fdd12a233f130dff637df8c3123c16a02777b7e5208ace in /usr/share/buildinfo/      
# Mon, 30 Nov 2026 23:54:25 GMT
COPY dir:33017c0c0f9ea10aa4fdd12a233f130dff637df8c3123c16a02777b7e5208ace in /root/buildinfo/      
# Mon, 30 Nov 2026 23:54:26 GMT
LABEL "org.opencontainers.image.created"="2026-11-30T23:54:02Z" "org.opencontainers.image.revision"="ee9cb3eb15c9a144c3a025be7defba721ac720fe" "build-date"="2026-11-30T23:54:02Z" "architecture"="ppc64le" "vcs-ref"="ee9cb3eb15c9a144c3a025be7defba721ac720fe" "vcs-type"="git" "release"="1796082554"org.opencontainers.image.created=2026-11-30T23:54:02Z,org.opencontainers.image.revision=ee9cb3eb15c9a144c3a025be7defba721ac720fe
# Tue, 01 Dec 2026 18:51:37 GMT
COPY openssl-fips.conf /etc/pki/tls/openssl-fips.cnf # buildkit
# Tue, 01 Dec 2026 18:51:45 GMT
ENV OPENSSL_CONF=/etc/pki/tls/openssl-fips.cnf
# Tue, 01 Dec 2026 18:51:45 GMT
RUN microdnf install -y shadow-utils && 	groupadd --gid 999 -r mysql && 	useradd -r -g mysql mysql --home-dir /var/lib/mysql --uid 999 && 	microdnf remove -y shadow-utils && 	microdnf clean all # buildkit
# Tue, 01 Dec 2026 18:51:45 GMT
ENV GOSU_VERSION=1.20
# Tue, 01 Dec 2026 18:51:56 GMT
RUN set -eux; 	rpmArch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$rpmArch" in 		aarch64) dpkgArch='arm64' ;; 		armv7*) dpkgArch='armhf' ;; 		i686) dpkgArch='i386' ;; 		ppc64le) dpkgArch='ppc64el' ;; 		s390x|riscv64) dpkgArch=$rpmArch ;; 		x86_64) dpkgArch='amd64' ;; 		*) echo >&2 "error: unknown/unsupported architecture '$rpmArch'"; exit 1 ;; 	esac; 	curl --fail --location --output /usr/local/bin/gosu https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch} ; 	curl --fail --location --output /usr/local/bin/gosu.asc https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch}.asc; 	GNUPGHOME="$(mktemp -d)"; 	export GNUPGHOME; 	microdnf install -y gnupg2; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	chmod a+x /usr/local/bin/gosu; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 01 Dec 2026 18:51:56 GMT
COPY --chmod=0644 docker.cnf /etc/my.cnf.d/ # buildkit
# Tue, 01 Dec 2026 18:54:16 GMT
COPY MariaDB.repo /etc/yum.repos.d/ # buildkit
# Tue, 01 Dec 2026 18:54:16 GMT
LABEL name=MariaDB Server vendor=MariaDB Community version=12.3.4 release=Refer to Annotations org.opencontainers.image.{revision,source} summary=MariaDB Database description=MariaDB Database for relational SQL
# Tue, 01 Dec 2026 18:54:16 GMT
LABEL org.opencontainers.image.authors=MariaDB Community org.opencontainers.image.title=MariaDB Database org.opencontainers.image.description=MariaDB Database for relational SQL org.opencontainers.image.documentation=https://hub.docker.com/_/mariadb/ org.opencontainers.image.base.name=docker.io/redhat/ubi9-minimal org.opencontainers.image.licenses=GPL-2.0 org.opencontainers.image.source=https://github.com/MariaDB/mariadb-docker org.opencontainers.image.vendor=MariaDB Community org.opencontainers.image.version=12.3.4 org.opencontainers.image.url=https://github.com/MariaDB/mariadb-docker
# Tue, 01 Dec 2026 18:54:16 GMT
ARG MARIADB_VERSION=12.3.4
# Tue, 01 Dec 2026 18:54:16 GMT
ENV MARIADB_VERSION=12.3.4
# Tue, 01 Dec 2026 18:55:14 GMT
# ARGS: MARIADB_VERSION=12.3.4
RUN set -eux ; 	curl --fail https://dl.fedoraproject.org/pub/epel/RPM-GPG-KEY-EPEL-10 --output /tmp/epelkey.txt ; 	GNUPGHOME="$(mktemp -d)"; export GNUPGHOME ; 	gpg --batch --import /tmp/epelkey.txt ; 	gpg --batch --armor --export 7D8D15CBFC4E62688591FB2633D98517E37ED158 > /tmp/epelkey.txt ; 	rpmkeys --import /tmp/epelkey.txt ; 	curl --fail https://dl.fedoraproject.org/pub/epel/epel-release-latest-10.noarch.rpm --output /tmp/epel-release-latest-10.noarch.rpm ; 	rpm -K /tmp/epel-release-latest-10.noarch.rpm ; 	rpm -ivh /tmp/epel-release-latest-10.noarch.rpm ; 	rm /tmp/epelkey.txt /tmp/epel-release-latest-10.noarch.rpm ; 	curl --fail https://archive.mariadb.org/PublicKey --output /tmp/MariaDB-Server-GPG-KEY ; 	gpg --batch --import /tmp/MariaDB-Server-GPG-KEY; 	gpg --batch --armor --export 177F4010FE56CA3336300305F1656F24C74CD1D8 > /tmp/MariaDB-Server-GPG-KEY ; 	rpmkeys --import /tmp/MariaDB-Server-GPG-KEY ; 	rm -rf "$GNUPGHOME" /tmp/MariaDB-Server-GPG-KEY ; 	unset GNUPGHOME ; 	microdnf update -y ; 	microdnf install -y tzdata ; 	microdnf install --enablerepo=epel --disablerepo=mariadb --releasever=10.1 -y procps-ng zstd xz gzip tar jemalloc gperftools-libs pwgen pv util-linux-core ; 	mkdir -p /etc/mysql/conf.d /etc/mysql/mariadb.conf.d/ /var/lib/mysql/mysql /run/mariadb /usr/lib64/galera ; 	chmod ugo+rwx,o+t /run/mariadb ; 	microdnf install -y MariaDB-backup-${MARIADB_VERSION}  MariaDB-server-galera-${MARIADB_VERSION} ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib/libgalera_smm.so ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib64/galera/libgalera_smm.so ; 	openssl list -providers | awk '/^\s*fips/{f=1} f && /status: active/{print "FIPS is active"; found=1; exit 0} END { if (!found) { print "FIPS is not active"; exit 1} }'; 	microdnf clean all ; 	rmdir /var/lib/mysql/mysql ; 	chown -R mysql:mysql /var/lib/mysql /run/mariadb ; 	mkdir /licenses ; 	ln -s /usr/share/doc/MariaDB-server-${MARIADB_VERSION}/COPYING /licenses/GPL-2 ; 	ln -s /usr/share/licenses /licenses/package-licenses ; 	ln -s Apache-2.0-license /licenses/gosu # buildkit
# Tue, 01 Dec 2026 18:55:14 GMT
VOLUME [/var/lib/mysql]
# Tue, 01 Dec 2026 18:55:15 GMT
# ARGS: MARIADB_VERSION=12.3.4
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Tue, 01 Dec 2026 18:55:16 GMT
COPY healthcheck.sh /usr/local/bin/healthcheck.sh # buildkit
# Tue, 01 Dec 2026 18:55:16 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 01 Dec 2026 18:55:16 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 01 Dec 2026 18:55:16 GMT
USER mysql
# Tue, 01 Dec 2026 18:55:16 GMT
EXPOSE map[3306/tcp:{}]
# Tue, 01 Dec 2026 18:55:16 GMT
CMD ["mariadbd"]
```

-	Layers:
	-	`sha256:e1bb2508b21b441a47b0bc8759a0109223887fa10e8e6db35357b614b0fc5f9d`  
		Last Modified: Tue, 01 Dec 2026 06:22:20 GMT  
		Size: 39.1 MB (39134864 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de40c68fec42ed851ce6113807b69819581ac4c5d9800f1b56dcb2cfae445df9`  
		Last Modified: Tue, 01 Dec 2026 18:53:47 GMT  
		Size: 283.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:33dacf7b037ac923d5a11a6e2eb8b6256c0cf229e2355b5575e76da22444a394`  
		Last Modified: Tue, 01 Dec 2026 18:53:48 GMT  
		Size: 2.3 MB (2332120 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9cc33e94ca3debe664857a2b07a6f0995bf1569077e36aa5bf4f0ac9bd058d0b`  
		Last Modified: Tue, 01 Dec 2026 18:53:48 GMT  
		Size: 10.7 MB (10678758 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:972a89d55b5e2ffa0c40d6769cbd960765ab0664d80550b9088fbf3c5a0d8297`  
		Last Modified: Tue, 01 Dec 2026 18:53:48 GMT  
		Size: 299.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3c16d2f91c75826d8a57625f138004db569c011a4c72d4d7eaf7a53ec8a0692c`  
		Last Modified: Tue, 01 Dec 2026 18:56:12 GMT  
		Size: 337.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fd5ce53bac0e005ece8c7992dbf9e013877f7663d7a6322b4491896842a22b26`  
		Last Modified: Tue, 01 Dec 2026 18:56:15 GMT  
		Size: 125.8 MB (125833613 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:641d5549f2ec8ba3c84dbed9f681c5c3c85d2ccfffc25b293a9d4945836c7584`  
		Last Modified: Tue, 01 Dec 2026 18:56:12 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6cc2e30f9cae42c42392f1004eb331eb615268eb32898180459c217ceb8a1de6`  
		Last Modified: Tue, 01 Dec 2026 18:56:12 GMT  
		Size: 4.2 KB (4217 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:af64f3cac336113a546c7b504141c04429da93924cfad2fcce43324cc61d9660`  
		Last Modified: Tue, 01 Dec 2026 18:56:13 GMT  
		Size: 8.5 KB (8493 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mariadb:lts-ubi10` - unknown; unknown

```console
$ docker pull mariadb@sha256:29bfc8d23a96a93bdfc93c03769b26483202fd79a6a198f9d1156f24e34c5d93
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.9 MB (4930551 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3e14141f33796a97c80281fb7d7fa66b6157b9834e982de1a02e60ad6467d72c`

```dockerfile
```

-	Layers:
	-	`sha256:dfbc8b4fac5bc992039343a99c4c6ac70f20f189e13b0bdba9cf68f5277793db`  
		Last Modified: Tue, 01 Dec 2026 18:56:12 GMT  
		Size: 4.9 MB (4896111 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:702c234b62ad8102b29ee8deabf093987d37115231804a54b23fd99aa9e654e4`  
		Last Modified: Tue, 01 Dec 2026 18:56:12 GMT  
		Size: 34.4 KB (34440 bytes)  
		MIME: application/vnd.in-toto+json

### `mariadb:lts-ubi10` - linux; s390x

```console
$ docker pull mariadb@sha256:76ec9f6e444a71e47826940878783e980c9b77e4ee66326e0f5778ec61722f98
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **172.5 MB (172450841 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d68f1a89a88f656b3cc85cf90cd348e3351990b1f223ed9357d5c9559f5851aa`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mariadbd"]`

```dockerfile
# Tue, 01 Dec 2026 00:03:54 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 01 Dec 2026 00:03:54 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 01 Dec 2026 00:03:55 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 01 Dec 2026 00:03:55 GMT
LABEL com.redhat.component="ubi10-minimal-container"       name="ubi10/ubi-minimal"       version="10.3"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       distribution-scope="public"
# Tue, 01 Dec 2026 00:03:55 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 01 Dec 2026 00:03:55 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 10."
# Tue, 01 Dec 2026 00:03:55 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 00:03:55 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 00:03:55 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10 Minimal"
# Tue, 01 Dec 2026 00:03:55 GMT
LABEL io.openshift.expose-services=""
# Tue, 01 Dec 2026 00:03:55 GMT
LABEL io.openshift.tags="minimal rhel10"
# Tue, 01 Dec 2026 00:03:55 GMT
ENV container oci
# Tue, 01 Dec 2026 00:03:56 GMT
COPY dir:f0cc886bedfb0ec60f567f11c66f3487c29b08d615a87130b8a6525f46e4bfe8 in /      
# Tue, 01 Dec 2026 00:03:56 GMT
COPY file:5de33b5fc08b00635bccf9134a18978dba13e2250aa51838f9969515a3957847 in /etc/yum.repos.d/.      
# Tue, 01 Dec 2026 00:03:56 GMT
CMD ["/bin/bash"]
# Tue, 01 Dec 2026 00:03:57 GMT
COPY dir:1bb132fc1a441632c9a52e3cbd0b895fa67d6a63abfa3f2fbb90e30594f42f3b in /usr/share/buildinfo/      
# Tue, 01 Dec 2026 00:03:57 GMT
COPY dir:1bb132fc1a441632c9a52e3cbd0b895fa67d6a63abfa3f2fbb90e30594f42f3b in /root/buildinfo/      
# Tue, 01 Dec 2026 00:03:57 GMT
LABEL "org.opencontainers.image.created"="2026-12-01T00:02:26Z" "org.opencontainers.image.revision"="ee9cb3eb15c9a144c3a025be7defba721ac720fe" "build-date"="2026-12-01T00:02:26Z" "architecture"="s390x" "vcs-ref"="ee9cb3eb15c9a144c3a025be7defba721ac720fe" "vcs-type"="git" "release"="1796082554"org.opencontainers.image.created=2026-12-01T00:02:26Z,org.opencontainers.image.revision=ee9cb3eb15c9a144c3a025be7defba721ac720fe
# Tue, 01 Dec 2026 18:40:14 GMT
COPY openssl-fips.conf /etc/pki/tls/openssl-fips.cnf # buildkit
# Tue, 01 Dec 2026 18:40:18 GMT
ENV OPENSSL_CONF=/etc/pki/tls/openssl-fips.cnf
# Tue, 01 Dec 2026 18:40:18 GMT
RUN microdnf install -y shadow-utils && 	groupadd --gid 999 -r mysql && 	useradd -r -g mysql mysql --home-dir /var/lib/mysql --uid 999 && 	microdnf remove -y shadow-utils && 	microdnf clean all # buildkit
# Tue, 01 Dec 2026 18:40:18 GMT
ENV GOSU_VERSION=1.20
# Tue, 01 Dec 2026 18:40:24 GMT
RUN set -eux; 	rpmArch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$rpmArch" in 		aarch64) dpkgArch='arm64' ;; 		armv7*) dpkgArch='armhf' ;; 		i686) dpkgArch='i386' ;; 		ppc64le) dpkgArch='ppc64el' ;; 		s390x|riscv64) dpkgArch=$rpmArch ;; 		x86_64) dpkgArch='amd64' ;; 		*) echo >&2 "error: unknown/unsupported architecture '$rpmArch'"; exit 1 ;; 	esac; 	curl --fail --location --output /usr/local/bin/gosu https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch} ; 	curl --fail --location --output /usr/local/bin/gosu.asc https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch}.asc; 	GNUPGHOME="$(mktemp -d)"; 	export GNUPGHOME; 	microdnf install -y gnupg2; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	chmod a+x /usr/local/bin/gosu; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 01 Dec 2026 18:40:24 GMT
COPY --chmod=0644 docker.cnf /etc/my.cnf.d/ # buildkit
# Tue, 01 Dec 2026 18:40:24 GMT
COPY MariaDB.repo /etc/yum.repos.d/ # buildkit
# Tue, 01 Dec 2026 18:40:24 GMT
LABEL name=MariaDB Server vendor=MariaDB Community version=12.3.4 release=Refer to Annotations org.opencontainers.image.{revision,source} summary=MariaDB Database description=MariaDB Database for relational SQL
# Tue, 01 Dec 2026 18:40:24 GMT
LABEL org.opencontainers.image.authors=MariaDB Community org.opencontainers.image.title=MariaDB Database org.opencontainers.image.description=MariaDB Database for relational SQL org.opencontainers.image.documentation=https://hub.docker.com/_/mariadb/ org.opencontainers.image.base.name=docker.io/redhat/ubi9-minimal org.opencontainers.image.licenses=GPL-2.0 org.opencontainers.image.source=https://github.com/MariaDB/mariadb-docker org.opencontainers.image.vendor=MariaDB Community org.opencontainers.image.version=12.3.4 org.opencontainers.image.url=https://github.com/MariaDB/mariadb-docker
# Tue, 01 Dec 2026 18:40:24 GMT
ARG MARIADB_VERSION=12.3.4
# Tue, 01 Dec 2026 18:40:24 GMT
ENV MARIADB_VERSION=12.3.4
# Tue, 01 Dec 2026 18:40:56 GMT
# ARGS: MARIADB_VERSION=12.3.4
RUN set -eux ; 	curl --fail https://dl.fedoraproject.org/pub/epel/RPM-GPG-KEY-EPEL-10 --output /tmp/epelkey.txt ; 	GNUPGHOME="$(mktemp -d)"; export GNUPGHOME ; 	gpg --batch --import /tmp/epelkey.txt ; 	gpg --batch --armor --export 7D8D15CBFC4E62688591FB2633D98517E37ED158 > /tmp/epelkey.txt ; 	rpmkeys --import /tmp/epelkey.txt ; 	curl --fail https://dl.fedoraproject.org/pub/epel/epel-release-latest-10.noarch.rpm --output /tmp/epel-release-latest-10.noarch.rpm ; 	rpm -K /tmp/epel-release-latest-10.noarch.rpm ; 	rpm -ivh /tmp/epel-release-latest-10.noarch.rpm ; 	rm /tmp/epelkey.txt /tmp/epel-release-latest-10.noarch.rpm ; 	curl --fail https://archive.mariadb.org/PublicKey --output /tmp/MariaDB-Server-GPG-KEY ; 	gpg --batch --import /tmp/MariaDB-Server-GPG-KEY; 	gpg --batch --armor --export 177F4010FE56CA3336300305F1656F24C74CD1D8 > /tmp/MariaDB-Server-GPG-KEY ; 	rpmkeys --import /tmp/MariaDB-Server-GPG-KEY ; 	rm -rf "$GNUPGHOME" /tmp/MariaDB-Server-GPG-KEY ; 	unset GNUPGHOME ; 	microdnf update -y ; 	microdnf install -y tzdata ; 	microdnf install --enablerepo=epel --disablerepo=mariadb --releasever=10.1 -y procps-ng zstd xz gzip tar jemalloc gperftools-libs pwgen pv util-linux-core ; 	mkdir -p /etc/mysql/conf.d /etc/mysql/mariadb.conf.d/ /var/lib/mysql/mysql /run/mariadb /usr/lib64/galera ; 	chmod ugo+rwx,o+t /run/mariadb ; 	microdnf install -y MariaDB-backup-${MARIADB_VERSION}  MariaDB-server-galera-${MARIADB_VERSION} ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib/libgalera_smm.so ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib64/galera/libgalera_smm.so ; 	openssl list -providers | awk '/^\s*fips/{f=1} f && /status: active/{print "FIPS is active"; found=1; exit 0} END { if (!found) { print "FIPS is not active"; exit 1} }'; 	microdnf clean all ; 	rmdir /var/lib/mysql/mysql ; 	chown -R mysql:mysql /var/lib/mysql /run/mariadb ; 	mkdir /licenses ; 	ln -s /usr/share/doc/MariaDB-server-${MARIADB_VERSION}/COPYING /licenses/GPL-2 ; 	ln -s /usr/share/licenses /licenses/package-licenses ; 	ln -s Apache-2.0-license /licenses/gosu # buildkit
# Tue, 01 Dec 2026 18:40:56 GMT
VOLUME [/var/lib/mysql]
# Tue, 01 Dec 2026 18:40:57 GMT
# ARGS: MARIADB_VERSION=12.3.4
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Tue, 01 Dec 2026 18:40:57 GMT
COPY healthcheck.sh /usr/local/bin/healthcheck.sh # buildkit
# Tue, 01 Dec 2026 18:40:57 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 01 Dec 2026 18:40:57 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 01 Dec 2026 18:40:57 GMT
USER mysql
# Tue, 01 Dec 2026 18:40:57 GMT
EXPOSE map[3306/tcp:{}]
# Tue, 01 Dec 2026 18:40:57 GMT
CMD ["mariadbd"]
```

-	Layers:
	-	`sha256:b6d8f6ec3c57a9cf91481b2e5f49badfb993d01bc52b9f963999cd59d083eaae`  
		Last Modified: Tue, 01 Dec 2026 06:21:41 GMT  
		Size: 34.8 MB (34797144 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ec494168156d56b78942671460a1e325a8e2422fdc3484467537bc0239110c5`  
		Last Modified: Tue, 01 Dec 2026 18:41:26 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e139d989f1b5a2d8fccf77cdf546dd9ed4cb853602856d7a4acb3188d24f7f4c`  
		Last Modified: Tue, 01 Dec 2026 18:41:26 GMT  
		Size: 2.3 MB (2318903 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a686b879f1d1a2921af50fbea57f070b9f78c35db85ab175e707dfcf8bd2504e`  
		Last Modified: Tue, 01 Dec 2026 18:41:26 GMT  
		Size: 10.4 MB (10355889 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5b258938896ce12fda59c18bed87a8879e2760aa29083a3fa8fb780b8e8e96e`  
		Last Modified: Tue, 01 Dec 2026 18:41:26 GMT  
		Size: 301.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:af9537f20cb826d1c0e348134a64da01519bf7ecd8c016639f7d9d9e4a241deb`  
		Last Modified: Tue, 01 Dec 2026 18:41:33 GMT  
		Size: 333.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ff7b779a4d3617f4da9377fe085bcd814337a090fa217d6af4c513bafe4405e`  
		Last Modified: Tue, 01 Dec 2026 18:41:36 GMT  
		Size: 125.0 MB (124965167 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4ed7565218f2fc7dfdb1525f056de062f0d41e50b3ef0c53ff3379094fc7c39d`  
		Last Modified: Tue, 01 Dec 2026 18:41:33 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c422f9e11ae0f84e64dc254a389a55f13049b1867eaa586104f758d2d586dd51`  
		Last Modified: Tue, 01 Dec 2026 18:41:33 GMT  
		Size: 4.2 KB (4215 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4403967cf4d3064863fcde9ebbd0b91dfd1b331cf9d13f052d1c663a7962cfc6`  
		Last Modified: Tue, 01 Dec 2026 18:41:34 GMT  
		Size: 8.5 KB (8491 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mariadb:lts-ubi10` - unknown; unknown

```console
$ docker pull mariadb@sha256:c5ba9c0d4e291b7783f5ad44ecd683eff03705718fde4ac2d3e4b0c5b1d2b536
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.9 MB (4931905 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3e7b1a8ccdf4395ec63d52e5e5586bd3b139ad416a0380b9114d3da59eb82e33`

```dockerfile
```

-	Layers:
	-	`sha256:192cc87ccdf755b5427973be9f2ae82f5eea996982e92097b2d631c8efdccb99`  
		Last Modified: Tue, 01 Dec 2026 18:41:34 GMT  
		Size: 4.9 MB (4897533 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0625aaf1ea42d89e5abeb6e20cef48bdd0316945f8676c3384f52e5735fee89d`  
		Last Modified: Tue, 01 Dec 2026 18:41:33 GMT  
		Size: 34.4 KB (34372 bytes)  
		MIME: application/vnd.in-toto+json
