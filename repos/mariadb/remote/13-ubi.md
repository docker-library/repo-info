## `mariadb:13-ubi`

```console
$ docker pull mariadb@sha256:d7899b3fe6408a5a7e51dfe72ceb63fe3f781a7e6ee45e53187426f5d6182a99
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
$ docker pull mariadb@sha256:472d3196e48f2d38417e10acf6657d0e554b513e8caa5a71c1db18b320d7fe9d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **166.9 MB (166911170 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f698e6548f86c8330036f981b6b01a7aa170494422b6cf2d62cdab4b0501fd11`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mariadbd"]`

```dockerfile
# Tue, 01 Dec 2026 21:51:20 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 01 Dec 2026 21:51:20 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 01 Dec 2026 21:51:20 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 01 Dec 2026 21:51:20 GMT
LABEL com.redhat.component="ubi10-minimal-container"       name="ubi10/ubi-minimal"       version="10.3"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       distribution-scope="public"
# Tue, 01 Dec 2026 21:51:20 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 01 Dec 2026 21:51:20 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 10."
# Tue, 01 Dec 2026 21:51:20 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 21:51:20 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 21:51:20 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10 Minimal"
# Tue, 01 Dec 2026 21:51:20 GMT
LABEL io.openshift.expose-services=""
# Tue, 01 Dec 2026 21:51:20 GMT
LABEL io.openshift.tags="minimal rhel10"
# Tue, 01 Dec 2026 21:51:20 GMT
ENV container oci
# Tue, 01 Dec 2026 21:51:21 GMT
COPY dir:bc41c94934bdd8f07952d4625d58cb57ccdfe4bb55837975d04734f404bea215 in /      
# Tue, 01 Dec 2026 21:51:21 GMT
COPY file:5de33b5fc08b00635bccf9134a18978dba13e2250aa51838f9969515a3957847 in /etc/yum.repos.d/.      
# Tue, 01 Dec 2026 21:51:21 GMT
CMD ["/bin/bash"]
# Tue, 01 Dec 2026 21:51:22 GMT
COPY dir:59dd8135599a886c85206c40d41a603c1c8f9379ad96d1d72514fb6a2053d5e3 in /usr/share/buildinfo/      
# Tue, 01 Dec 2026 21:51:22 GMT
COPY dir:59dd8135599a886c85206c40d41a603c1c8f9379ad96d1d72514fb6a2053d5e3 in /root/buildinfo/      
# Tue, 01 Dec 2026 21:51:22 GMT
LABEL "org.opencontainers.image.created"="2026-12-01T21:50:59Z" "org.opencontainers.image.revision"="c458fd9f7f8471cc2c62318941d680e9dad2ee04" "build-date"="2026-12-01T21:50:59Z" "architecture"="x86_64" "vcs-ref"="c458fd9f7f8471cc2c62318941d680e9dad2ee04" "vcs-type"="git" "release"="1796161733"org.opencontainers.image.created=2026-12-01T21:50:59Z,org.opencontainers.image.revision=c458fd9f7f8471cc2c62318941d680e9dad2ee04
# Wed, 02 Dec 2026 19:59:37 GMT
COPY openssl-fips.conf /etc/pki/tls/openssl-fips.cnf # buildkit
# Wed, 02 Dec 2026 19:59:43 GMT
ENV OPENSSL_CONF=/etc/pki/tls/openssl-fips.cnf
# Wed, 02 Dec 2026 19:59:43 GMT
RUN microdnf install -y shadow-utils && 	groupadd --gid 999 -r mysql && 	useradd -r -g mysql mysql --home-dir /var/lib/mysql --uid 999 && 	microdnf remove -y shadow-utils && 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 19:59:43 GMT
ENV GOSU_VERSION=1.20
# Wed, 02 Dec 2026 19:59:50 GMT
RUN set -eux; 	rpmArch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$rpmArch" in 		aarch64) dpkgArch='arm64' ;; 		armv7*) dpkgArch='armhf' ;; 		i686) dpkgArch='i386' ;; 		ppc64le) dpkgArch='ppc64el' ;; 		s390x|riscv64) dpkgArch=$rpmArch ;; 		x86_64) dpkgArch='amd64' ;; 		*) echo >&2 "error: unknown/unsupported architecture '$rpmArch'"; exit 1 ;; 	esac; 	curl --fail --location --output /usr/local/bin/gosu https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch} ; 	curl --fail --location --output /usr/local/bin/gosu.asc https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch}.asc; 	GNUPGHOME="$(mktemp -d)"; 	export GNUPGHOME; 	microdnf install -y gnupg2; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	chmod a+x /usr/local/bin/gosu; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 19:59:50 GMT
COPY --chmod=0644 docker.cnf /etc/my.cnf.d/ # buildkit
# Wed, 02 Dec 2026 19:59:50 GMT
COPY MariaDB.repo /etc/yum.repos.d/ # buildkit
# Wed, 02 Dec 2026 19:59:50 GMT
LABEL name=MariaDB Server vendor=MariaDB Community version=13.1.2 release=Refer to Annotations org.opencontainers.image.{revision,source} summary=MariaDB Database description=MariaDB Database for relational SQL
# Wed, 02 Dec 2026 19:59:50 GMT
LABEL org.opencontainers.image.authors=MariaDB Community org.opencontainers.image.title=MariaDB Database org.opencontainers.image.description=MariaDB Database for relational SQL org.opencontainers.image.documentation=https://hub.docker.com/_/mariadb/ org.opencontainers.image.base.name=docker.io/redhat/ubi9-minimal org.opencontainers.image.licenses=GPL-2.0 org.opencontainers.image.source=https://github.com/MariaDB/mariadb-docker org.opencontainers.image.vendor=MariaDB Community org.opencontainers.image.version=13.1.2 org.opencontainers.image.url=https://github.com/MariaDB/mariadb-docker
# Wed, 02 Dec 2026 19:59:50 GMT
ARG MARIADB_VERSION=13.1.2
# Wed, 02 Dec 2026 19:59:50 GMT
ENV MARIADB_VERSION=13.1.2
# Wed, 02 Dec 2026 20:00:20 GMT
# ARGS: MARIADB_VERSION=13.1.2
RUN set -eux ; 	curl --fail https://dl.fedoraproject.org/pub/epel/RPM-GPG-KEY-EPEL-10 --output /tmp/epelkey.txt ; 	GNUPGHOME="$(mktemp -d)"; export GNUPGHOME ; 	gpg --batch --import /tmp/epelkey.txt ; 	gpg --batch --armor --export 7D8D15CBFC4E62688591FB2633D98517E37ED158 > /tmp/epelkey.txt ; 	rpmkeys --import /tmp/epelkey.txt ; 	curl --fail https://dl.fedoraproject.org/pub/epel/epel-release-latest-10.noarch.rpm --output /tmp/epel-release-latest-10.noarch.rpm ; 	rpm -K /tmp/epel-release-latest-10.noarch.rpm ; 	rpm -ivh /tmp/epel-release-latest-10.noarch.rpm ; 	rm /tmp/epelkey.txt /tmp/epel-release-latest-10.noarch.rpm ; 	curl --fail https://archive.mariadb.org/PublicKey --output /tmp/MariaDB-Server-GPG-KEY ; 	gpg --batch --import /tmp/MariaDB-Server-GPG-KEY; 	gpg --batch --armor --export 177F4010FE56CA3336300305F1656F24C74CD1D8 > /tmp/MariaDB-Server-GPG-KEY ; 	rpmkeys --import /tmp/MariaDB-Server-GPG-KEY ; 	rm -rf "$GNUPGHOME" /tmp/MariaDB-Server-GPG-KEY ; 	unset GNUPGHOME ; 	microdnf update -y ; 	microdnf install -y tzdata ; 	microdnf install --enablerepo=epel --disablerepo=mariadb --releasever=10.1 -y procps-ng zstd xz gzip tar jemalloc gperftools-libs pwgen pv util-linux-core ; 	mkdir -p /etc/mysql/conf.d /etc/mysql/mariadb.conf.d/ /var/lib/mysql/mysql /run/mariadb /usr/lib64/galera ; 	chmod ugo+rwx,o+t /run/mariadb ; 	microdnf install -y MariaDB-backup-${MARIADB_VERSION}  MariaDB-server-galera-${MARIADB_VERSION} ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib/libgalera_smm.so ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib64/galera/libgalera_smm.so ; 	openssl list -providers | awk '/^\s*fips/{f=1} f && /status: active/{print "FIPS is active"; found=1; exit 0} END { if (!found) { print "FIPS is not active"; exit 1} }'; 	microdnf clean all ; 	rmdir /var/lib/mysql/mysql ; 	chown -R mysql:mysql /var/lib/mysql /run/mariadb ; 	mkdir /licenses ; 	ln -s /usr/share/doc/MariaDB-server-${MARIADB_VERSION}/COPYING /licenses/GPL-2 ; 	ln -s /usr/share/licenses /licenses/package-licenses ; 	ln -s Apache-2.0-license /licenses/gosu # buildkit
# Wed, 02 Dec 2026 20:00:20 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:00:20 GMT
# ARGS: MARIADB_VERSION=13.1.2
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 02 Dec 2026 20:00:20 GMT
COPY healthcheck.sh /usr/local/bin/healthcheck.sh # buildkit
# Wed, 02 Dec 2026 20:00:20 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:00:20 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:00:20 GMT
USER mysql
# Wed, 02 Dec 2026 20:00:20 GMT
EXPOSE map[3306/tcp:{}]
# Wed, 02 Dec 2026 20:00:20 GMT
CMD ["mariadbd"]
```

-	Layers:
	-	`sha256:9c13e916709c57f1c3ce268f6b3b5c08e68568486efa51249873955d6bfbb47e`  
		Last Modified: Tue, 01 Dec 2026 23:16:38 GMT  
		Size: 34.9 MB (34944513 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:184a0aee78054b95effd65da6967fd10bf7480ac7e05f7847cc9856b293b5ac0`  
		Last Modified: Wed, 02 Dec 2026 20:00:43 GMT  
		Size: 279.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f40c3ca60c1022ce08623c946f69fc6673b6578398e2f55175eef8978ca948e1`  
		Last Modified: Wed, 02 Dec 2026 20:00:42 GMT  
		Size: 2.3 MB (2321292 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:06af303eb2bbe2a1f725f79fd4706ac39d936d9b87c8b3d6d8622ff4f1e59bf2`  
		Last Modified: Wed, 02 Dec 2026 20:00:44 GMT  
		Size: 10.2 MB (10224554 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8ba4d6d73bf435987920328eaa9a48ae2bff65df29ebb65b3acb58e0942db6e`  
		Last Modified: Wed, 02 Dec 2026 20:00:42 GMT  
		Size: 301.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3c06e7f51119a86c7b22234b00d8efa7d19096ec5fab218bac1d84ff389a6b2c`  
		Last Modified: Wed, 02 Dec 2026 20:00:44 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:774911aa647f754b5cb0487696aa4c111d83b49b5a4a9fc606c4a5b2a2978ac7`  
		Last Modified: Wed, 02 Dec 2026 20:00:48 GMT  
		Size: 119.4 MB (119407071 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:27cb21e276b725d9dd32fd1b1bff9b925b824fe30a7164e202484ed4dc59ffb0`  
		Last Modified: Wed, 02 Dec 2026 20:00:44 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:49efd8d920bcf9a43a8aad278c237a726afddcb9979ae867d3c55826af6f6a95`  
		Last Modified: Wed, 02 Dec 2026 20:00:45 GMT  
		Size: 4.2 KB (4218 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0573614104a4ad7c2f4fedae9daa6f83edcc0b0c146ea5ef84f17259367c70dc`  
		Last Modified: Wed, 02 Dec 2026 20:00:45 GMT  
		Size: 8.5 KB (8492 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mariadb:13-ubi` - unknown; unknown

```console
$ docker pull mariadb@sha256:4e35d754b31898c0b92e9635c625304ea6901847292d1bc155db7b67abdb0add
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.9 MB (4937573 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8a73d58105e0799468486dbe44769b4fbc95c2c6652e83c144a1851adb4e197c`

```dockerfile
```

-	Layers:
	-	`sha256:f6d0c73f5c8f48ab1f2306053489b348fa7e7181d4151a7fe149e94d01b7b9b7`  
		Last Modified: Wed, 02 Dec 2026 20:00:43 GMT  
		Size: 4.9 MB (4903821 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a81d2417ab98a7837dd4f7d79580339881e929168a390852ec5cad36815fe644`  
		Last Modified: Wed, 02 Dec 2026 20:00:42 GMT  
		Size: 33.8 KB (33752 bytes)  
		MIME: application/vnd.in-toto+json

### `mariadb:13-ubi` - linux; arm64 variant v8

```console
$ docker pull mariadb@sha256:573053fd3a40dc541b54e78c2115c0a3fd3c74435ced93a4f7a510128c69c0f7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **162.6 MB (162551372 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c35ea15c8461c6cf248965369fdcacc5a813b07347425f6c17effde3a901b7e6`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mariadbd"]`

```dockerfile
# Tue, 01 Dec 2026 21:54:03 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 01 Dec 2026 21:54:04 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 01 Dec 2026 21:54:04 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 01 Dec 2026 21:54:04 GMT
LABEL com.redhat.component="ubi10-minimal-container"       name="ubi10/ubi-minimal"       version="10.3"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       distribution-scope="public"
# Tue, 01 Dec 2026 21:54:04 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 01 Dec 2026 21:54:04 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 10."
# Tue, 01 Dec 2026 21:54:04 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 21:54:04 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 21:54:04 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10 Minimal"
# Tue, 01 Dec 2026 21:54:04 GMT
LABEL io.openshift.expose-services=""
# Tue, 01 Dec 2026 21:54:04 GMT
LABEL io.openshift.tags="minimal rhel10"
# Tue, 01 Dec 2026 21:54:04 GMT
ENV container oci
# Tue, 01 Dec 2026 21:54:05 GMT
COPY dir:5c9ebe77b96621f6c0cc6168f476be13d486b70d1dcd9eba590240ce72374d5f in /      
# Tue, 01 Dec 2026 21:54:06 GMT
COPY file:5de33b5fc08b00635bccf9134a18978dba13e2250aa51838f9969515a3957847 in /etc/yum.repos.d/.      
# Tue, 01 Dec 2026 21:54:06 GMT
CMD ["/bin/bash"]
# Tue, 01 Dec 2026 21:54:06 GMT
COPY dir:668c338d7742c7bbddb2ef0bdaaf65702d0bcb3da08f8e31ca6efe3d51dd6474 in /usr/share/buildinfo/      
# Tue, 01 Dec 2026 21:54:06 GMT
COPY dir:668c338d7742c7bbddb2ef0bdaaf65702d0bcb3da08f8e31ca6efe3d51dd6474 in /root/buildinfo/      
# Tue, 01 Dec 2026 21:54:07 GMT
LABEL "org.opencontainers.image.created"="2026-12-01T21:53:36Z" "org.opencontainers.image.revision"="c458fd9f7f8471cc2c62318941d680e9dad2ee04" "build-date"="2026-12-01T21:53:36Z" "architecture"="aarch64" "vcs-ref"="c458fd9f7f8471cc2c62318941d680e9dad2ee04" "vcs-type"="git" "release"="1796161733"org.opencontainers.image.created=2026-12-01T21:53:36Z,org.opencontainers.image.revision=c458fd9f7f8471cc2c62318941d680e9dad2ee04
# Wed, 02 Dec 2026 19:57:28 GMT
COPY openssl-fips.conf /etc/pki/tls/openssl-fips.cnf # buildkit
# Wed, 02 Dec 2026 19:57:33 GMT
ENV OPENSSL_CONF=/etc/pki/tls/openssl-fips.cnf
# Wed, 02 Dec 2026 19:57:33 GMT
RUN microdnf install -y shadow-utils && 	groupadd --gid 999 -r mysql && 	useradd -r -g mysql mysql --home-dir /var/lib/mysql --uid 999 && 	microdnf remove -y shadow-utils && 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 19:57:33 GMT
ENV GOSU_VERSION=1.20
# Wed, 02 Dec 2026 19:57:41 GMT
RUN set -eux; 	rpmArch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$rpmArch" in 		aarch64) dpkgArch='arm64' ;; 		armv7*) dpkgArch='armhf' ;; 		i686) dpkgArch='i386' ;; 		ppc64le) dpkgArch='ppc64el' ;; 		s390x|riscv64) dpkgArch=$rpmArch ;; 		x86_64) dpkgArch='amd64' ;; 		*) echo >&2 "error: unknown/unsupported architecture '$rpmArch'"; exit 1 ;; 	esac; 	curl --fail --location --output /usr/local/bin/gosu https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch} ; 	curl --fail --location --output /usr/local/bin/gosu.asc https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch}.asc; 	GNUPGHOME="$(mktemp -d)"; 	export GNUPGHOME; 	microdnf install -y gnupg2; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	chmod a+x /usr/local/bin/gosu; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 19:57:41 GMT
COPY --chmod=0644 docker.cnf /etc/my.cnf.d/ # buildkit
# Wed, 02 Dec 2026 19:57:41 GMT
COPY MariaDB.repo /etc/yum.repos.d/ # buildkit
# Wed, 02 Dec 2026 19:57:41 GMT
LABEL name=MariaDB Server vendor=MariaDB Community version=13.1.2 release=Refer to Annotations org.opencontainers.image.{revision,source} summary=MariaDB Database description=MariaDB Database for relational SQL
# Wed, 02 Dec 2026 19:57:41 GMT
LABEL org.opencontainers.image.authors=MariaDB Community org.opencontainers.image.title=MariaDB Database org.opencontainers.image.description=MariaDB Database for relational SQL org.opencontainers.image.documentation=https://hub.docker.com/_/mariadb/ org.opencontainers.image.base.name=docker.io/redhat/ubi9-minimal org.opencontainers.image.licenses=GPL-2.0 org.opencontainers.image.source=https://github.com/MariaDB/mariadb-docker org.opencontainers.image.vendor=MariaDB Community org.opencontainers.image.version=13.1.2 org.opencontainers.image.url=https://github.com/MariaDB/mariadb-docker
# Wed, 02 Dec 2026 19:57:41 GMT
ARG MARIADB_VERSION=13.1.2
# Wed, 02 Dec 2026 19:57:41 GMT
ENV MARIADB_VERSION=13.1.2
# Wed, 02 Dec 2026 19:58:15 GMT
# ARGS: MARIADB_VERSION=13.1.2
RUN set -eux ; 	curl --fail https://dl.fedoraproject.org/pub/epel/RPM-GPG-KEY-EPEL-10 --output /tmp/epelkey.txt ; 	GNUPGHOME="$(mktemp -d)"; export GNUPGHOME ; 	gpg --batch --import /tmp/epelkey.txt ; 	gpg --batch --armor --export 7D8D15CBFC4E62688591FB2633D98517E37ED158 > /tmp/epelkey.txt ; 	rpmkeys --import /tmp/epelkey.txt ; 	curl --fail https://dl.fedoraproject.org/pub/epel/epel-release-latest-10.noarch.rpm --output /tmp/epel-release-latest-10.noarch.rpm ; 	rpm -K /tmp/epel-release-latest-10.noarch.rpm ; 	rpm -ivh /tmp/epel-release-latest-10.noarch.rpm ; 	rm /tmp/epelkey.txt /tmp/epel-release-latest-10.noarch.rpm ; 	curl --fail https://archive.mariadb.org/PublicKey --output /tmp/MariaDB-Server-GPG-KEY ; 	gpg --batch --import /tmp/MariaDB-Server-GPG-KEY; 	gpg --batch --armor --export 177F4010FE56CA3336300305F1656F24C74CD1D8 > /tmp/MariaDB-Server-GPG-KEY ; 	rpmkeys --import /tmp/MariaDB-Server-GPG-KEY ; 	rm -rf "$GNUPGHOME" /tmp/MariaDB-Server-GPG-KEY ; 	unset GNUPGHOME ; 	microdnf update -y ; 	microdnf install -y tzdata ; 	microdnf install --enablerepo=epel --disablerepo=mariadb --releasever=10.1 -y procps-ng zstd xz gzip tar jemalloc gperftools-libs pwgen pv util-linux-core ; 	mkdir -p /etc/mysql/conf.d /etc/mysql/mariadb.conf.d/ /var/lib/mysql/mysql /run/mariadb /usr/lib64/galera ; 	chmod ugo+rwx,o+t /run/mariadb ; 	microdnf install -y MariaDB-backup-${MARIADB_VERSION}  MariaDB-server-galera-${MARIADB_VERSION} ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib/libgalera_smm.so ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib64/galera/libgalera_smm.so ; 	openssl list -providers | awk '/^\s*fips/{f=1} f && /status: active/{print "FIPS is active"; found=1; exit 0} END { if (!found) { print "FIPS is not active"; exit 1} }'; 	microdnf clean all ; 	rmdir /var/lib/mysql/mysql ; 	chown -R mysql:mysql /var/lib/mysql /run/mariadb ; 	mkdir /licenses ; 	ln -s /usr/share/doc/MariaDB-server-${MARIADB_VERSION}/COPYING /licenses/GPL-2 ; 	ln -s /usr/share/licenses /licenses/package-licenses ; 	ln -s Apache-2.0-license /licenses/gosu # buildkit
# Wed, 02 Dec 2026 19:58:15 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 19:58:16 GMT
# ARGS: MARIADB_VERSION=13.1.2
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 02 Dec 2026 19:58:16 GMT
COPY healthcheck.sh /usr/local/bin/healthcheck.sh # buildkit
# Wed, 02 Dec 2026 19:58:16 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 19:58:16 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 19:58:16 GMT
USER mysql
# Wed, 02 Dec 2026 19:58:16 GMT
EXPOSE map[3306/tcp:{}]
# Wed, 02 Dec 2026 19:58:16 GMT
CMD ["mariadbd"]
```

-	Layers:
	-	`sha256:b9841cef3ad91213ed1509f63da3d56af683d1c66e48267f279d280ebb627185`  
		Last Modified: Tue, 01 Dec 2026 23:16:44 GMT  
		Size: 33.1 MB (33123955 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:533baa79d0ef9fa0d83298fa958f702b63a1cefd6eca3dbfabb5c4e4e14a7896`  
		Last Modified: Wed, 02 Dec 2026 19:58:37 GMT  
		Size: 284.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:02d50c50909513e97d94c6f75ce79529f9d6362529a856e53a757714a0e4f2c5`  
		Last Modified: Wed, 02 Dec 2026 19:58:37 GMT  
		Size: 2.3 MB (2317138 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f1559d3e068ee5bf7e4621a8584605550963032c1915b7dd4dc9c51211591ec6`  
		Last Modified: Wed, 02 Dec 2026 19:58:38 GMT  
		Size: 10.0 MB (10009484 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6f8f8d00e0d8fd590c7e01e3cdde2ac6ca2fd260ba911eb5d6a1c8b2a06b0b5d`  
		Last Modified: Wed, 02 Dec 2026 19:58:37 GMT  
		Size: 299.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4c2e5cf1f30181d3e650d838a33f1723189a39e77906a7297e932fe25f7c352d`  
		Last Modified: Wed, 02 Dec 2026 19:58:38 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0afbf45f7f40cacdef6f986d98458177862a1ed8c43950be3d16cb5e1c5199a8`  
		Last Modified: Wed, 02 Dec 2026 19:58:41 GMT  
		Size: 117.1 MB (117087058 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:66a64b6f35be13e8227604d769707f297df8b905297b1c6700ceedbd09f50215`  
		Last Modified: Wed, 02 Dec 2026 19:58:39 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d8ead417aa890d8db16d987e3d3a3741316719a0df55510c1624aaf21e86d1df`  
		Last Modified: Wed, 02 Dec 2026 19:58:39 GMT  
		Size: 4.2 KB (4215 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9b6ba724614e38ab8df375654c91a09dd00159ed1fa67d381fb4745c82d20eca`  
		Last Modified: Wed, 02 Dec 2026 19:58:40 GMT  
		Size: 8.5 KB (8489 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mariadb:13-ubi` - unknown; unknown

```console
$ docker pull mariadb@sha256:508c8170bc3bcc348f02abf0d8040bd26f24b0f98bbcd4b9b045101b5e144cb5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.9 MB (4937821 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3c00ffe9e07fea40d49a5190846eb8702906475387abe0c06f19f94d5c761782`

```dockerfile
```

-	Layers:
	-	`sha256:9e38e8377f341a11919aaf6ff31aa1c0559f27580337ad244ea786d9c6486eb9`  
		Last Modified: Wed, 02 Dec 2026 19:58:37 GMT  
		Size: 4.9 MB (4903902 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2e8ee28acf6097922ebdf8571f0d47d7855a5b4900a7bb128ee6cd228930e50b`  
		Last Modified: Wed, 02 Dec 2026 19:58:37 GMT  
		Size: 33.9 KB (33919 bytes)  
		MIME: application/vnd.in-toto+json

### `mariadb:13-ubi` - linux; ppc64le

```console
$ docker pull mariadb@sha256:3233ef10ecb9b129513c37a38d0c748581e18c07f23ffc627f7a25ac7eb09795
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **178.3 MB (178275250 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:54e2f6ab38b054f8cccd3b298904662603d1c5ee0d8d747a8a22585e009d3da3`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mariadbd"]`

```dockerfile
# Tue, 01 Dec 2026 21:53:48 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 01 Dec 2026 21:53:48 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 01 Dec 2026 21:53:48 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 01 Dec 2026 21:53:48 GMT
LABEL com.redhat.component="ubi10-minimal-container"       name="ubi10/ubi-minimal"       version="10.3"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       distribution-scope="public"
# Tue, 01 Dec 2026 21:53:48 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 01 Dec 2026 21:53:48 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 10."
# Tue, 01 Dec 2026 21:53:48 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 21:53:49 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 21:53:49 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10 Minimal"
# Tue, 01 Dec 2026 21:53:49 GMT
LABEL io.openshift.expose-services=""
# Tue, 01 Dec 2026 21:53:49 GMT
LABEL io.openshift.tags="minimal rhel10"
# Tue, 01 Dec 2026 21:53:49 GMT
ENV container oci
# Tue, 01 Dec 2026 21:53:49 GMT
COPY dir:3d169610ce6051919892d1121cd4ee52e800fa36a72f41fed23eda566324771b in /      
# Tue, 01 Dec 2026 21:53:50 GMT
COPY file:5de33b5fc08b00635bccf9134a18978dba13e2250aa51838f9969515a3957847 in /etc/yum.repos.d/.      
# Tue, 01 Dec 2026 21:53:50 GMT
CMD ["/bin/bash"]
# Tue, 01 Dec 2026 21:53:50 GMT
COPY dir:10b39355cbba5b15ecc6a5ac37eade20e60280a20d8393da72b2f9185db3141d in /usr/share/buildinfo/      
# Tue, 01 Dec 2026 21:53:50 GMT
COPY dir:10b39355cbba5b15ecc6a5ac37eade20e60280a20d8393da72b2f9185db3141d in /root/buildinfo/      
# Tue, 01 Dec 2026 21:53:51 GMT
LABEL "org.opencontainers.image.created"="2026-12-01T21:53:20Z" "org.opencontainers.image.revision"="c458fd9f7f8471cc2c62318941d680e9dad2ee04" "build-date"="2026-12-01T21:53:20Z" "architecture"="ppc64le" "vcs-ref"="c458fd9f7f8471cc2c62318941d680e9dad2ee04" "vcs-type"="git" "release"="1796161733"org.opencontainers.image.created=2026-12-01T21:53:20Z,org.opencontainers.image.revision=c458fd9f7f8471cc2c62318941d680e9dad2ee04
# Wed, 02 Dec 2026 20:03:26 GMT
COPY openssl-fips.conf /etc/pki/tls/openssl-fips.cnf # buildkit
# Wed, 02 Dec 2026 20:03:35 GMT
ENV OPENSSL_CONF=/etc/pki/tls/openssl-fips.cnf
# Wed, 02 Dec 2026 20:03:35 GMT
RUN microdnf install -y shadow-utils && 	groupadd --gid 999 -r mysql && 	useradd -r -g mysql mysql --home-dir /var/lib/mysql --uid 999 && 	microdnf remove -y shadow-utils && 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:03:35 GMT
ENV GOSU_VERSION=1.20
# Wed, 02 Dec 2026 20:03:46 GMT
RUN set -eux; 	rpmArch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$rpmArch" in 		aarch64) dpkgArch='arm64' ;; 		armv7*) dpkgArch='armhf' ;; 		i686) dpkgArch='i386' ;; 		ppc64le) dpkgArch='ppc64el' ;; 		s390x|riscv64) dpkgArch=$rpmArch ;; 		x86_64) dpkgArch='amd64' ;; 		*) echo >&2 "error: unknown/unsupported architecture '$rpmArch'"; exit 1 ;; 	esac; 	curl --fail --location --output /usr/local/bin/gosu https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch} ; 	curl --fail --location --output /usr/local/bin/gosu.asc https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch}.asc; 	GNUPGHOME="$(mktemp -d)"; 	export GNUPGHOME; 	microdnf install -y gnupg2; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	chmod a+x /usr/local/bin/gosu; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 20:03:46 GMT
COPY --chmod=0644 docker.cnf /etc/my.cnf.d/ # buildkit
# Wed, 02 Dec 2026 20:03:47 GMT
COPY MariaDB.repo /etc/yum.repos.d/ # buildkit
# Wed, 02 Dec 2026 20:03:47 GMT
LABEL name=MariaDB Server vendor=MariaDB Community version=13.1.2 release=Refer to Annotations org.opencontainers.image.{revision,source} summary=MariaDB Database description=MariaDB Database for relational SQL
# Wed, 02 Dec 2026 20:03:47 GMT
LABEL org.opencontainers.image.authors=MariaDB Community org.opencontainers.image.title=MariaDB Database org.opencontainers.image.description=MariaDB Database for relational SQL org.opencontainers.image.documentation=https://hub.docker.com/_/mariadb/ org.opencontainers.image.base.name=docker.io/redhat/ubi9-minimal org.opencontainers.image.licenses=GPL-2.0 org.opencontainers.image.source=https://github.com/MariaDB/mariadb-docker org.opencontainers.image.vendor=MariaDB Community org.opencontainers.image.version=13.1.2 org.opencontainers.image.url=https://github.com/MariaDB/mariadb-docker
# Wed, 02 Dec 2026 20:03:47 GMT
ARG MARIADB_VERSION=13.1.2
# Wed, 02 Dec 2026 20:03:47 GMT
ENV MARIADB_VERSION=13.1.2
# Wed, 02 Dec 2026 20:16:34 GMT
# ARGS: MARIADB_VERSION=13.1.2
RUN set -eux ; 	curl --fail https://dl.fedoraproject.org/pub/epel/RPM-GPG-KEY-EPEL-10 --output /tmp/epelkey.txt ; 	GNUPGHOME="$(mktemp -d)"; export GNUPGHOME ; 	gpg --batch --import /tmp/epelkey.txt ; 	gpg --batch --armor --export 7D8D15CBFC4E62688591FB2633D98517E37ED158 > /tmp/epelkey.txt ; 	rpmkeys --import /tmp/epelkey.txt ; 	curl --fail https://dl.fedoraproject.org/pub/epel/epel-release-latest-10.noarch.rpm --output /tmp/epel-release-latest-10.noarch.rpm ; 	rpm -K /tmp/epel-release-latest-10.noarch.rpm ; 	rpm -ivh /tmp/epel-release-latest-10.noarch.rpm ; 	rm /tmp/epelkey.txt /tmp/epel-release-latest-10.noarch.rpm ; 	curl --fail https://archive.mariadb.org/PublicKey --output /tmp/MariaDB-Server-GPG-KEY ; 	gpg --batch --import /tmp/MariaDB-Server-GPG-KEY; 	gpg --batch --armor --export 177F4010FE56CA3336300305F1656F24C74CD1D8 > /tmp/MariaDB-Server-GPG-KEY ; 	rpmkeys --import /tmp/MariaDB-Server-GPG-KEY ; 	rm -rf "$GNUPGHOME" /tmp/MariaDB-Server-GPG-KEY ; 	unset GNUPGHOME ; 	microdnf update -y ; 	microdnf install -y tzdata ; 	microdnf install --enablerepo=epel --disablerepo=mariadb --releasever=10.1 -y procps-ng zstd xz gzip tar jemalloc gperftools-libs pwgen pv util-linux-core ; 	mkdir -p /etc/mysql/conf.d /etc/mysql/mariadb.conf.d/ /var/lib/mysql/mysql /run/mariadb /usr/lib64/galera ; 	chmod ugo+rwx,o+t /run/mariadb ; 	microdnf install -y MariaDB-backup-${MARIADB_VERSION}  MariaDB-server-galera-${MARIADB_VERSION} ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib/libgalera_smm.so ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib64/galera/libgalera_smm.so ; 	openssl list -providers | awk '/^\s*fips/{f=1} f && /status: active/{print "FIPS is active"; found=1; exit 0} END { if (!found) { print "FIPS is not active"; exit 1} }'; 	microdnf clean all ; 	rmdir /var/lib/mysql/mysql ; 	chown -R mysql:mysql /var/lib/mysql /run/mariadb ; 	mkdir /licenses ; 	ln -s /usr/share/doc/MariaDB-server-${MARIADB_VERSION}/COPYING /licenses/GPL-2 ; 	ln -s /usr/share/licenses /licenses/package-licenses ; 	ln -s Apache-2.0-license /licenses/gosu # buildkit
# Wed, 02 Dec 2026 20:16:34 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:16:35 GMT
# ARGS: MARIADB_VERSION=13.1.2
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 02 Dec 2026 20:16:35 GMT
COPY healthcheck.sh /usr/local/bin/healthcheck.sh # buildkit
# Wed, 02 Dec 2026 20:16:35 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:16:35 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:16:35 GMT
USER mysql
# Wed, 02 Dec 2026 20:16:35 GMT
EXPOSE map[3306/tcp:{}]
# Wed, 02 Dec 2026 20:16:35 GMT
CMD ["mariadbd"]
```

-	Layers:
	-	`sha256:38e5b6a9d77e9897425be0b851cfd9a2e8e6fa5ccb52239472a1d9eefbeb8335`  
		Last Modified: Wed, 02 Dec 2026 00:22:21 GMT  
		Size: 39.1 MB (39132393 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:23596b6b3b1658c71afdc6bda67d3cdae71a917e1592ec645ff402a42f8d2b91`  
		Last Modified: Wed, 02 Dec 2026 20:14:12 GMT  
		Size: 283.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4c6b471ff11b60144eb588a5e26ba0cc060a054cbd6ba169a24966d381967b7c`  
		Last Modified: Wed, 02 Dec 2026 20:14:12 GMT  
		Size: 2.3 MB (2342926 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ce30932a348845c8f4feb920b1c9e947ca32838d14ec00711bb57af05ededecd`  
		Last Modified: Wed, 02 Dec 2026 20:14:13 GMT  
		Size: 10.7 MB (10687184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:821f7053c7b2d8c2873858c2b11703d4cad93906a501f5a64949ca91443e146f`  
		Last Modified: Wed, 02 Dec 2026 20:14:12 GMT  
		Size: 300.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:32e6dee7a777951c9ab9825edddf438044c73afaf3ce3d747e7f65481e1bbf89`  
		Last Modified: Wed, 02 Dec 2026 20:17:28 GMT  
		Size: 333.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:510f39e87c1b0d7a88cb48a1c80ca5bd7c5e6860bc302f137cf0cf6c88b86b49`  
		Last Modified: Wed, 02 Dec 2026 20:17:31 GMT  
		Size: 126.1 MB (126099003 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:27c20a732204619ac45691da765221d0eebdf2625d67bb509d882dd271ef42e3`  
		Last Modified: Wed, 02 Dec 2026 20:17:28 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:18f42bb3ed1d074ef6b4a75701e1a8b95dc42f3a42cd03ddc10be30ee157dc89`  
		Last Modified: Wed, 02 Dec 2026 20:17:28 GMT  
		Size: 4.2 KB (4219 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0878f49c31c182684a1b22ee0f5647826ef8c68110f73942dd4b5958a437743c`  
		Last Modified: Wed, 02 Dec 2026 20:17:29 GMT  
		Size: 8.5 KB (8493 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mariadb:13-ubi` - unknown; unknown

```console
$ docker pull mariadb@sha256:427d2b750127fccf0592f6364695117bdb21543f997ccb376594a160142899f0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.9 MB (4924893 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:83940f8c25d98304a9312a198bc634a0fc71a4db3c724a992b61491101f08376`

```dockerfile
```

-	Layers:
	-	`sha256:dc56b15603dcca8de28d8f98d5795a0b2bb9a77fe14e24a4d37e75529b7e69b6`  
		Last Modified: Wed, 02 Dec 2026 20:17:28 GMT  
		Size: 4.9 MB (4893012 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:097d35c129a8158837826fed26cdaf93588c5947eeba80a7fb786dfcbeceb4b6`  
		Last Modified: Wed, 02 Dec 2026 20:17:28 GMT  
		Size: 31.9 KB (31881 bytes)  
		MIME: application/vnd.in-toto+json

### `mariadb:13-ubi` - linux; s390x

```console
$ docker pull mariadb@sha256:55a0ae66ec79e547d59ddb709e49543c9072c8408c3088f63631f6f673c36bdc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **173.1 MB (173133419 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:33c356c275f3973e21d8d117e32b31c92515b318aacfdc37914e48a6501a1079`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mariadbd"]`

```dockerfile
# Tue, 01 Dec 2026 22:09:10 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 01 Dec 2026 22:09:10 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 01 Dec 2026 22:09:10 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 01 Dec 2026 22:09:11 GMT
LABEL com.redhat.component="ubi10-minimal-container"       name="ubi10/ubi-minimal"       version="10.3"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       distribution-scope="public"
# Tue, 01 Dec 2026 22:09:11 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 01 Dec 2026 22:09:11 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 10."
# Tue, 01 Dec 2026 22:09:11 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 22:09:11 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 22:09:11 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10 Minimal"
# Tue, 01 Dec 2026 22:09:11 GMT
LABEL io.openshift.expose-services=""
# Tue, 01 Dec 2026 22:09:11 GMT
LABEL io.openshift.tags="minimal rhel10"
# Tue, 01 Dec 2026 22:09:11 GMT
ENV container oci
# Tue, 01 Dec 2026 22:09:12 GMT
COPY dir:6a52084bfc1e4bb85737fddab44b6247a58524ad4c16afac34c4354c90b1c3b5 in /      
# Tue, 01 Dec 2026 22:09:12 GMT
COPY file:5de33b5fc08b00635bccf9134a18978dba13e2250aa51838f9969515a3957847 in /etc/yum.repos.d/.      
# Tue, 01 Dec 2026 22:09:12 GMT
CMD ["/bin/bash"]
# Tue, 01 Dec 2026 22:09:13 GMT
COPY dir:2523dd4dac05ad808f9d47ed7ecdb83ae70f73e143126a1e6e7c91868c059e72 in /usr/share/buildinfo/      
# Tue, 01 Dec 2026 22:09:13 GMT
COPY dir:2523dd4dac05ad808f9d47ed7ecdb83ae70f73e143126a1e6e7c91868c059e72 in /root/buildinfo/      
# Tue, 01 Dec 2026 22:09:13 GMT
LABEL "org.opencontainers.image.created"="2026-12-01T22:07:57Z" "org.opencontainers.image.revision"="c458fd9f7f8471cc2c62318941d680e9dad2ee04" "build-date"="2026-12-01T22:07:57Z" "architecture"="s390x" "vcs-ref"="c458fd9f7f8471cc2c62318941d680e9dad2ee04" "vcs-type"="git" "release"="1796161733"org.opencontainers.image.created=2026-12-01T22:07:57Z,org.opencontainers.image.revision=c458fd9f7f8471cc2c62318941d680e9dad2ee04
# Wed, 02 Dec 2026 19:57:07 GMT
COPY openssl-fips.conf /etc/pki/tls/openssl-fips.cnf # buildkit
# Wed, 02 Dec 2026 19:57:12 GMT
ENV OPENSSL_CONF=/etc/pki/tls/openssl-fips.cnf
# Wed, 02 Dec 2026 19:57:12 GMT
RUN microdnf install -y shadow-utils && 	groupadd --gid 999 -r mysql && 	useradd -r -g mysql mysql --home-dir /var/lib/mysql --uid 999 && 	microdnf remove -y shadow-utils && 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 19:57:12 GMT
ENV GOSU_VERSION=1.20
# Wed, 02 Dec 2026 19:57:18 GMT
RUN set -eux; 	rpmArch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$rpmArch" in 		aarch64) dpkgArch='arm64' ;; 		armv7*) dpkgArch='armhf' ;; 		i686) dpkgArch='i386' ;; 		ppc64le) dpkgArch='ppc64el' ;; 		s390x|riscv64) dpkgArch=$rpmArch ;; 		x86_64) dpkgArch='amd64' ;; 		*) echo >&2 "error: unknown/unsupported architecture '$rpmArch'"; exit 1 ;; 	esac; 	curl --fail --location --output /usr/local/bin/gosu https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch} ; 	curl --fail --location --output /usr/local/bin/gosu.asc https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch}.asc; 	GNUPGHOME="$(mktemp -d)"; 	export GNUPGHOME; 	microdnf install -y gnupg2; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	chmod a+x /usr/local/bin/gosu; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 19:57:18 GMT
COPY --chmod=0644 docker.cnf /etc/my.cnf.d/ # buildkit
# Wed, 02 Dec 2026 19:57:18 GMT
COPY MariaDB.repo /etc/yum.repos.d/ # buildkit
# Wed, 02 Dec 2026 19:57:18 GMT
LABEL name=MariaDB Server vendor=MariaDB Community version=13.1.2 release=Refer to Annotations org.opencontainers.image.{revision,source} summary=MariaDB Database description=MariaDB Database for relational SQL
# Wed, 02 Dec 2026 19:57:18 GMT
LABEL org.opencontainers.image.authors=MariaDB Community org.opencontainers.image.title=MariaDB Database org.opencontainers.image.description=MariaDB Database for relational SQL org.opencontainers.image.documentation=https://hub.docker.com/_/mariadb/ org.opencontainers.image.base.name=docker.io/redhat/ubi9-minimal org.opencontainers.image.licenses=GPL-2.0 org.opencontainers.image.source=https://github.com/MariaDB/mariadb-docker org.opencontainers.image.vendor=MariaDB Community org.opencontainers.image.version=13.1.2 org.opencontainers.image.url=https://github.com/MariaDB/mariadb-docker
# Wed, 02 Dec 2026 19:57:18 GMT
ARG MARIADB_VERSION=13.1.2
# Wed, 02 Dec 2026 19:57:18 GMT
ENV MARIADB_VERSION=13.1.2
# Wed, 02 Dec 2026 19:57:57 GMT
# ARGS: MARIADB_VERSION=13.1.2
RUN set -eux ; 	curl --fail https://dl.fedoraproject.org/pub/epel/RPM-GPG-KEY-EPEL-10 --output /tmp/epelkey.txt ; 	GNUPGHOME="$(mktemp -d)"; export GNUPGHOME ; 	gpg --batch --import /tmp/epelkey.txt ; 	gpg --batch --armor --export 7D8D15CBFC4E62688591FB2633D98517E37ED158 > /tmp/epelkey.txt ; 	rpmkeys --import /tmp/epelkey.txt ; 	curl --fail https://dl.fedoraproject.org/pub/epel/epel-release-latest-10.noarch.rpm --output /tmp/epel-release-latest-10.noarch.rpm ; 	rpm -K /tmp/epel-release-latest-10.noarch.rpm ; 	rpm -ivh /tmp/epel-release-latest-10.noarch.rpm ; 	rm /tmp/epelkey.txt /tmp/epel-release-latest-10.noarch.rpm ; 	curl --fail https://archive.mariadb.org/PublicKey --output /tmp/MariaDB-Server-GPG-KEY ; 	gpg --batch --import /tmp/MariaDB-Server-GPG-KEY; 	gpg --batch --armor --export 177F4010FE56CA3336300305F1656F24C74CD1D8 > /tmp/MariaDB-Server-GPG-KEY ; 	rpmkeys --import /tmp/MariaDB-Server-GPG-KEY ; 	rm -rf "$GNUPGHOME" /tmp/MariaDB-Server-GPG-KEY ; 	unset GNUPGHOME ; 	microdnf update -y ; 	microdnf install -y tzdata ; 	microdnf install --enablerepo=epel --disablerepo=mariadb --releasever=10.1 -y procps-ng zstd xz gzip tar jemalloc gperftools-libs pwgen pv util-linux-core ; 	mkdir -p /etc/mysql/conf.d /etc/mysql/mariadb.conf.d/ /var/lib/mysql/mysql /run/mariadb /usr/lib64/galera ; 	chmod ugo+rwx,o+t /run/mariadb ; 	microdnf install -y MariaDB-backup-${MARIADB_VERSION}  MariaDB-server-galera-${MARIADB_VERSION} ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib/libgalera_smm.so ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib64/galera/libgalera_smm.so ; 	openssl list -providers | awk '/^\s*fips/{f=1} f && /status: active/{print "FIPS is active"; found=1; exit 0} END { if (!found) { print "FIPS is not active"; exit 1} }'; 	microdnf clean all ; 	rmdir /var/lib/mysql/mysql ; 	chown -R mysql:mysql /var/lib/mysql /run/mariadb ; 	mkdir /licenses ; 	ln -s /usr/share/doc/MariaDB-server-${MARIADB_VERSION}/COPYING /licenses/GPL-2 ; 	ln -s /usr/share/licenses /licenses/package-licenses ; 	ln -s Apache-2.0-license /licenses/gosu # buildkit
# Wed, 02 Dec 2026 19:57:57 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 19:57:58 GMT
# ARGS: MARIADB_VERSION=13.1.2
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 02 Dec 2026 19:57:58 GMT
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
	-	`sha256:f972bb9772590e5e6971ac90d8eae526e9fa9ea316842c5826251856145bede9`  
		Last Modified: Wed, 02 Dec 2026 00:22:13 GMT  
		Size: 34.9 MB (34863688 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bcdbae37cb44065710dff2ebeda4d17ede2118317d700fffb44a4fe80be1684a`  
		Last Modified: Wed, 02 Dec 2026 19:59:07 GMT  
		Size: 281.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a18b1eaa97fc21582d4a13a31b277166bf8ee4b9888967dc33ff9ea08bb705e`  
		Last Modified: Wed, 02 Dec 2026 19:59:07 GMT  
		Size: 2.3 MB (2332346 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d652e0b61ea3617bb86b57cc8a405cb437b43029182f4b46a262b0929278c402`  
		Last Modified: Wed, 02 Dec 2026 19:59:08 GMT  
		Size: 10.4 MB (10370604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d9f232779d951e77f1fecf72938953f18bf8c469b51cf914232622fbb5be6b4e`  
		Last Modified: Wed, 02 Dec 2026 19:59:07 GMT  
		Size: 301.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:29a704a98407622202cd94f3455e262c929010034e8190a2b5f88aac9abd6ccc`  
		Last Modified: Wed, 02 Dec 2026 19:59:08 GMT  
		Size: 333.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cf03307e53a5721662583919f319e45f5d4391802dcabb400c124f1c4372c571`  
		Last Modified: Wed, 02 Dec 2026 19:59:11 GMT  
		Size: 125.6 MB (125553039 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:01fd83052e3e8f4439be5922c858e2f64e707926f2f67663f09d6a75e9295292`  
		Last Modified: Wed, 02 Dec 2026 19:58:46 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f8100c77b39c7a827a691f45c8394d1a8575f6ccb60ec710d5bb278d44e8caad`  
		Last Modified: Wed, 02 Dec 2026 19:59:09 GMT  
		Size: 4.2 KB (4218 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:53ad86946a6e9c027d581a3da2c17158311c49e149a13d176ea4e06cd52050af`  
		Last Modified: Wed, 02 Dec 2026 19:59:09 GMT  
		Size: 8.5 KB (8493 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mariadb:13-ubi` - unknown; unknown

```console
$ docker pull mariadb@sha256:ca2bf3cc07b337b8a3c130fa44f862c944f091adf0abed0ae55a14e2d96d2f18
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.9 MB (4930684 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4398029b887ae1e115839df1e55fa9a68964487ee0c8338cdfdae1af16b8339a`

```dockerfile
```

-	Layers:
	-	`sha256:29405ea1362ad93fa7ce381e0ff28cd0188654f0df29887c7acd194ebbd6010b`  
		Last Modified: Wed, 02 Dec 2026 19:59:07 GMT  
		Size: 4.9 MB (4896933 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:19d95ca094804ae95ce5908145619512ce37ee90d582ea3329f743d6fa84086d`  
		Last Modified: Wed, 02 Dec 2026 19:59:07 GMT  
		Size: 33.8 KB (33751 bytes)  
		MIME: application/vnd.in-toto+json
