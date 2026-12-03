## `mariadb:lts-ubi10`

```console
$ docker pull mariadb@sha256:b9cfb4beccd5014267f611bc494d910c7bd5b75bab7d1b5ab9db9901b24ef640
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
$ docker pull mariadb@sha256:5d4de3c98bf36702f5be8bbb0b50efabc70f8b74d437e524c4904375693de303
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **166.3 MB (166325129 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2d265107d4fee0e9a520e7a85b5b9e4df27b767e26d2ba6d890b579a36848a99`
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
# Wed, 02 Dec 2026 19:58:16 GMT
COPY openssl-fips.conf /etc/pki/tls/openssl-fips.cnf # buildkit
# Wed, 02 Dec 2026 19:58:20 GMT
ENV OPENSSL_CONF=/etc/pki/tls/openssl-fips.cnf
# Wed, 02 Dec 2026 19:58:20 GMT
RUN microdnf install -y shadow-utils && 	groupadd --gid 999 -r mysql && 	useradd -r -g mysql mysql --home-dir /var/lib/mysql --uid 999 && 	microdnf remove -y shadow-utils && 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 19:58:20 GMT
ENV GOSU_VERSION=1.20
# Wed, 02 Dec 2026 19:58:26 GMT
RUN set -eux; 	rpmArch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$rpmArch" in 		aarch64) dpkgArch='arm64' ;; 		armv7*) dpkgArch='armhf' ;; 		i686) dpkgArch='i386' ;; 		ppc64le) dpkgArch='ppc64el' ;; 		s390x|riscv64) dpkgArch=$rpmArch ;; 		x86_64) dpkgArch='amd64' ;; 		*) echo >&2 "error: unknown/unsupported architecture '$rpmArch'"; exit 1 ;; 	esac; 	curl --fail --location --output /usr/local/bin/gosu https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch} ; 	curl --fail --location --output /usr/local/bin/gosu.asc https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch}.asc; 	GNUPGHOME="$(mktemp -d)"; 	export GNUPGHOME; 	microdnf install -y gnupg2; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	chmod a+x /usr/local/bin/gosu; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 19:58:27 GMT
COPY --chmod=0644 docker.cnf /etc/my.cnf.d/ # buildkit
# Wed, 02 Dec 2026 19:59:39 GMT
COPY MariaDB.repo /etc/yum.repos.d/ # buildkit
# Wed, 02 Dec 2026 19:59:39 GMT
LABEL name=MariaDB Server vendor=MariaDB Community version=12.3.4 release=Refer to Annotations org.opencontainers.image.{revision,source} summary=MariaDB Database description=MariaDB Database for relational SQL
# Wed, 02 Dec 2026 19:59:39 GMT
LABEL org.opencontainers.image.authors=MariaDB Community org.opencontainers.image.title=MariaDB Database org.opencontainers.image.description=MariaDB Database for relational SQL org.opencontainers.image.documentation=https://hub.docker.com/_/mariadb/ org.opencontainers.image.base.name=docker.io/redhat/ubi9-minimal org.opencontainers.image.licenses=GPL-2.0 org.opencontainers.image.source=https://github.com/MariaDB/mariadb-docker org.opencontainers.image.vendor=MariaDB Community org.opencontainers.image.version=12.3.4 org.opencontainers.image.url=https://github.com/MariaDB/mariadb-docker
# Wed, 02 Dec 2026 19:59:39 GMT
ARG MARIADB_VERSION=12.3.4
# Wed, 02 Dec 2026 19:59:39 GMT
ENV MARIADB_VERSION=12.3.4
# Wed, 02 Dec 2026 20:00:12 GMT
# ARGS: MARIADB_VERSION=12.3.4
RUN set -eux ; 	curl --fail https://dl.fedoraproject.org/pub/epel/RPM-GPG-KEY-EPEL-10 --output /tmp/epelkey.txt ; 	GNUPGHOME="$(mktemp -d)"; export GNUPGHOME ; 	gpg --batch --import /tmp/epelkey.txt ; 	gpg --batch --armor --export 7D8D15CBFC4E62688591FB2633D98517E37ED158 > /tmp/epelkey.txt ; 	rpmkeys --import /tmp/epelkey.txt ; 	curl --fail https://dl.fedoraproject.org/pub/epel/epel-release-latest-10.noarch.rpm --output /tmp/epel-release-latest-10.noarch.rpm ; 	rpm -K /tmp/epel-release-latest-10.noarch.rpm ; 	rpm -ivh /tmp/epel-release-latest-10.noarch.rpm ; 	rm /tmp/epelkey.txt /tmp/epel-release-latest-10.noarch.rpm ; 	curl --fail https://archive.mariadb.org/PublicKey --output /tmp/MariaDB-Server-GPG-KEY ; 	gpg --batch --import /tmp/MariaDB-Server-GPG-KEY; 	gpg --batch --armor --export 177F4010FE56CA3336300305F1656F24C74CD1D8 > /tmp/MariaDB-Server-GPG-KEY ; 	rpmkeys --import /tmp/MariaDB-Server-GPG-KEY ; 	rm -rf "$GNUPGHOME" /tmp/MariaDB-Server-GPG-KEY ; 	unset GNUPGHOME ; 	microdnf update -y ; 	microdnf install -y tzdata ; 	microdnf install --enablerepo=epel --disablerepo=mariadb --releasever=10.1 -y procps-ng zstd xz gzip tar jemalloc gperftools-libs pwgen pv util-linux-core ; 	mkdir -p /etc/mysql/conf.d /etc/mysql/mariadb.conf.d/ /var/lib/mysql/mysql /run/mariadb /usr/lib64/galera ; 	chmod ugo+rwx,o+t /run/mariadb ; 	microdnf install -y MariaDB-backup-${MARIADB_VERSION}  MariaDB-server-galera-${MARIADB_VERSION} ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib/libgalera_smm.so ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib64/galera/libgalera_smm.so ; 	openssl list -providers | awk '/^\s*fips/{f=1} f && /status: active/{print "FIPS is active"; found=1; exit 0} END { if (!found) { print "FIPS is not active"; exit 1} }'; 	microdnf clean all ; 	rmdir /var/lib/mysql/mysql ; 	chown -R mysql:mysql /var/lib/mysql /run/mariadb ; 	mkdir /licenses ; 	ln -s /usr/share/doc/MariaDB-server-${MARIADB_VERSION}/COPYING /licenses/GPL-2 ; 	ln -s /usr/share/licenses /licenses/package-licenses ; 	ln -s Apache-2.0-license /licenses/gosu # buildkit
# Wed, 02 Dec 2026 20:00:12 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:00:12 GMT
# ARGS: MARIADB_VERSION=12.3.4
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 02 Dec 2026 20:00:12 GMT
COPY healthcheck.sh /usr/local/bin/healthcheck.sh # buildkit
# Wed, 02 Dec 2026 20:00:12 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:00:12 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:00:12 GMT
USER mysql
# Wed, 02 Dec 2026 20:00:12 GMT
EXPOSE map[3306/tcp:{}]
# Wed, 02 Dec 2026 20:00:12 GMT
CMD ["mariadbd"]
```

-	Layers:
	-	`sha256:9c13e916709c57f1c3ce268f6b3b5c08e68568486efa51249873955d6bfbb47e`  
		Last Modified: Tue, 01 Dec 2026 23:16:38 GMT  
		Size: 34.9 MB (34944513 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f4066db9e697deab67980b177270ce8e04dc646f85d4e4b18255d231f7db42e`  
		Last Modified: Wed, 02 Dec 2026 19:59:29 GMT  
		Size: 280.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eb3085e6a82b6894e1066eecc8bec7394c7f5fa8769e9013e1feed8d3beac78f`  
		Last Modified: Wed, 02 Dec 2026 19:59:29 GMT  
		Size: 2.3 MB (2321291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f839936f6cdabbb861c451e337b51859cf9424043b90cc902d7e5d42d288bbeb`  
		Last Modified: Wed, 02 Dec 2026 19:59:30 GMT  
		Size: 10.2 MB (10224488 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b677f4cee4adc8d19cd1682c1e0f556b878f4b85a07a35c88e112583518b05e`  
		Last Modified: Wed, 02 Dec 2026 19:59:29 GMT  
		Size: 300.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:360bed11ebe5c58bb2d5557bd2ba64d98056778fd1d67ac30ed8a2f8121da6ae`  
		Last Modified: Wed, 02 Dec 2026 20:00:31 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9804eddc73df24a7606b8c63f5e08d1d80a154c39d5c60d9e1e9ae25eef58425`  
		Last Modified: Wed, 02 Dec 2026 20:00:34 GMT  
		Size: 118.8 MB (118821097 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d33faf77c56029583c5da14ad7ee41aae64e4d070ebeabb5a42934e2fa23f265`  
		Last Modified: Wed, 02 Dec 2026 20:00:31 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4a01576df5323c48811c3516c9a62ded79f64457b943053f3ea5fb8f4b817b00`  
		Last Modified: Wed, 02 Dec 2026 20:00:31 GMT  
		Size: 4.2 KB (4219 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad9095537377a2f4d7b41b39385ebb86841aed14636a65cf908bdb164a547688`  
		Last Modified: Wed, 02 Dec 2026 20:00:32 GMT  
		Size: 8.5 KB (8493 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mariadb:lts-ubi10` - unknown; unknown

```console
$ docker pull mariadb@sha256:a988ffdd5f6e9f43a9900699f04e90e7069e0decd40e721c5f1fa7cb9368f23e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.9 MB (4938800 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2dd5bf63db56e36eb42c985cb68dc93409bd78095f93db133c9895a72f79c414`

```dockerfile
```

-	Layers:
	-	`sha256:2b1190b8be6d35310dac5ceb63a3d6ca4a1906d5559d1a0d0427c22d3563f1bc`  
		Last Modified: Wed, 02 Dec 2026 20:00:31 GMT  
		Size: 4.9 MB (4904429 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:218658a7370e00b0dfbd8fdd50725d8891bcfb787be71d7bc520f7c8e0479a8d`  
		Last Modified: Wed, 02 Dec 2026 20:00:31 GMT  
		Size: 34.4 KB (34371 bytes)  
		MIME: application/vnd.in-toto+json

### `mariadb:lts-ubi10` - linux; arm64 variant v8

```console
$ docker pull mariadb@sha256:d027ac1304951f2fa182383353c4667f6d71108e01b9154d4dc0f12877a15d55
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **162.1 MB (162050999 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:df3a4a50a0a12a0a560576872e5f34466a6c2065378a429bd249ee00af55351e`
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
# Wed, 02 Dec 2026 19:57:31 GMT
COPY openssl-fips.conf /etc/pki/tls/openssl-fips.cnf # buildkit
# Wed, 02 Dec 2026 19:57:36 GMT
ENV OPENSSL_CONF=/etc/pki/tls/openssl-fips.cnf
# Wed, 02 Dec 2026 19:57:36 GMT
RUN microdnf install -y shadow-utils && 	groupadd --gid 999 -r mysql && 	useradd -r -g mysql mysql --home-dir /var/lib/mysql --uid 999 && 	microdnf remove -y shadow-utils && 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 19:57:36 GMT
ENV GOSU_VERSION=1.20
# Wed, 02 Dec 2026 19:57:44 GMT
RUN set -eux; 	rpmArch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$rpmArch" in 		aarch64) dpkgArch='arm64' ;; 		armv7*) dpkgArch='armhf' ;; 		i686) dpkgArch='i386' ;; 		ppc64le) dpkgArch='ppc64el' ;; 		s390x|riscv64) dpkgArch=$rpmArch ;; 		x86_64) dpkgArch='amd64' ;; 		*) echo >&2 "error: unknown/unsupported architecture '$rpmArch'"; exit 1 ;; 	esac; 	curl --fail --location --output /usr/local/bin/gosu https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch} ; 	curl --fail --location --output /usr/local/bin/gosu.asc https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch}.asc; 	GNUPGHOME="$(mktemp -d)"; 	export GNUPGHOME; 	microdnf install -y gnupg2; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	chmod a+x /usr/local/bin/gosu; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 19:57:44 GMT
COPY --chmod=0644 docker.cnf /etc/my.cnf.d/ # buildkit
# Wed, 02 Dec 2026 19:57:44 GMT
COPY MariaDB.repo /etc/yum.repos.d/ # buildkit
# Wed, 02 Dec 2026 19:57:44 GMT
LABEL name=MariaDB Server vendor=MariaDB Community version=12.3.4 release=Refer to Annotations org.opencontainers.image.{revision,source} summary=MariaDB Database description=MariaDB Database for relational SQL
# Wed, 02 Dec 2026 19:57:44 GMT
LABEL org.opencontainers.image.authors=MariaDB Community org.opencontainers.image.title=MariaDB Database org.opencontainers.image.description=MariaDB Database for relational SQL org.opencontainers.image.documentation=https://hub.docker.com/_/mariadb/ org.opencontainers.image.base.name=docker.io/redhat/ubi9-minimal org.opencontainers.image.licenses=GPL-2.0 org.opencontainers.image.source=https://github.com/MariaDB/mariadb-docker org.opencontainers.image.vendor=MariaDB Community org.opencontainers.image.version=12.3.4 org.opencontainers.image.url=https://github.com/MariaDB/mariadb-docker
# Wed, 02 Dec 2026 19:57:44 GMT
ARG MARIADB_VERSION=12.3.4
# Wed, 02 Dec 2026 19:57:44 GMT
ENV MARIADB_VERSION=12.3.4
# Wed, 02 Dec 2026 19:58:26 GMT
# ARGS: MARIADB_VERSION=12.3.4
RUN set -eux ; 	curl --fail https://dl.fedoraproject.org/pub/epel/RPM-GPG-KEY-EPEL-10 --output /tmp/epelkey.txt ; 	GNUPGHOME="$(mktemp -d)"; export GNUPGHOME ; 	gpg --batch --import /tmp/epelkey.txt ; 	gpg --batch --armor --export 7D8D15CBFC4E62688591FB2633D98517E37ED158 > /tmp/epelkey.txt ; 	rpmkeys --import /tmp/epelkey.txt ; 	curl --fail https://dl.fedoraproject.org/pub/epel/epel-release-latest-10.noarch.rpm --output /tmp/epel-release-latest-10.noarch.rpm ; 	rpm -K /tmp/epel-release-latest-10.noarch.rpm ; 	rpm -ivh /tmp/epel-release-latest-10.noarch.rpm ; 	rm /tmp/epelkey.txt /tmp/epel-release-latest-10.noarch.rpm ; 	curl --fail https://archive.mariadb.org/PublicKey --output /tmp/MariaDB-Server-GPG-KEY ; 	gpg --batch --import /tmp/MariaDB-Server-GPG-KEY; 	gpg --batch --armor --export 177F4010FE56CA3336300305F1656F24C74CD1D8 > /tmp/MariaDB-Server-GPG-KEY ; 	rpmkeys --import /tmp/MariaDB-Server-GPG-KEY ; 	rm -rf "$GNUPGHOME" /tmp/MariaDB-Server-GPG-KEY ; 	unset GNUPGHOME ; 	microdnf update -y ; 	microdnf install -y tzdata ; 	microdnf install --enablerepo=epel --disablerepo=mariadb --releasever=10.1 -y procps-ng zstd xz gzip tar jemalloc gperftools-libs pwgen pv util-linux-core ; 	mkdir -p /etc/mysql/conf.d /etc/mysql/mariadb.conf.d/ /var/lib/mysql/mysql /run/mariadb /usr/lib64/galera ; 	chmod ugo+rwx,o+t /run/mariadb ; 	microdnf install -y MariaDB-backup-${MARIADB_VERSION}  MariaDB-server-galera-${MARIADB_VERSION} ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib/libgalera_smm.so ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib64/galera/libgalera_smm.so ; 	openssl list -providers | awk '/^\s*fips/{f=1} f && /status: active/{print "FIPS is active"; found=1; exit 0} END { if (!found) { print "FIPS is not active"; exit 1} }'; 	microdnf clean all ; 	rmdir /var/lib/mysql/mysql ; 	chown -R mysql:mysql /var/lib/mysql /run/mariadb ; 	mkdir /licenses ; 	ln -s /usr/share/doc/MariaDB-server-${MARIADB_VERSION}/COPYING /licenses/GPL-2 ; 	ln -s /usr/share/licenses /licenses/package-licenses ; 	ln -s Apache-2.0-license /licenses/gosu # buildkit
# Wed, 02 Dec 2026 19:58:26 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 19:58:26 GMT
# ARGS: MARIADB_VERSION=12.3.4
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 02 Dec 2026 19:58:26 GMT
COPY healthcheck.sh /usr/local/bin/healthcheck.sh # buildkit
# Wed, 02 Dec 2026 19:58:26 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 19:58:26 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 19:58:26 GMT
USER mysql
# Wed, 02 Dec 2026 19:58:26 GMT
EXPOSE map[3306/tcp:{}]
# Wed, 02 Dec 2026 19:58:26 GMT
CMD ["mariadbd"]
```

-	Layers:
	-	`sha256:b9841cef3ad91213ed1509f63da3d56af683d1c66e48267f279d280ebb627185`  
		Last Modified: Tue, 01 Dec 2026 23:16:44 GMT  
		Size: 33.1 MB (33123955 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:948ea51f820f535b568095c12ee702bd95e1e41179156cbc19d82fbefa6e3e9f`  
		Last Modified: Wed, 02 Dec 2026 19:58:48 GMT  
		Size: 284.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62a269015c2bc09f81ad67438c40f0fdd259158fb02285c74af1381aa5a6034c`  
		Last Modified: Wed, 02 Dec 2026 19:58:48 GMT  
		Size: 2.3 MB (2317130 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:93ac7f3544f3086f81f04ff13312554793db2da1a929344981a27f2949bbf504`  
		Last Modified: Wed, 02 Dec 2026 19:58:48 GMT  
		Size: 10.0 MB (10009509 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6e0f11645e5fa4ad4a10952e95c6f2611f3e6c2c165bbb1f3b9066e3b9783214`  
		Last Modified: Wed, 02 Dec 2026 19:58:48 GMT  
		Size: 300.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:733e37f584e8f342bd15682e0b8efd4bdb82774566d09d1d240d5a13a4830963`  
		Last Modified: Wed, 02 Dec 2026 19:58:49 GMT  
		Size: 331.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:876b50e69480bb702f54f3fa397c20d234542212086fab8e0faac944e17c80f3`  
		Last Modified: Wed, 02 Dec 2026 19:58:51 GMT  
		Size: 116.6 MB (116586676 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6952e2ee1fa04bfb3fcc4730ad5e2ba2b586e993561b36f7a65aef2a1aa1fa57`  
		Last Modified: Wed, 02 Dec 2026 19:58:49 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4dcc04d921a267e0c8532bf649ae3e2e1d14ffc2825cca3e1cb9b83eddbf9268`  
		Last Modified: Wed, 02 Dec 2026 19:58:49 GMT  
		Size: 4.2 KB (4212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:57c7de153b1d6d9d67b43eb48b2c1a6e79b82736975ca1249007125361407bb6`  
		Last Modified: Wed, 02 Dec 2026 19:58:50 GMT  
		Size: 8.5 KB (8486 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mariadb:lts-ubi10` - unknown; unknown

```console
$ docker pull mariadb@sha256:6307728363860dfe0c3c05ee4af994888fa00b8a94b9b45609710fe4ed360728
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.9 MB (4939097 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:54610ba90d56dac31f2544d2a12ec92f4785bcba984dd893b3a0129cd1109d39`

```dockerfile
```

-	Layers:
	-	`sha256:7393b37ae03f0c6aa936fe266473ce788c0ac80c0fdbbe79f32bc836fed85ddb`  
		Last Modified: Wed, 02 Dec 2026 19:58:48 GMT  
		Size: 4.9 MB (4904534 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c793efd206da2d451c2d0352a71f11b383920a4f4face51273e7d773578aeb99`  
		Last Modified: Wed, 02 Dec 2026 19:58:48 GMT  
		Size: 34.6 KB (34563 bytes)  
		MIME: application/vnd.in-toto+json

### `mariadb:lts-ubi10` - linux; ppc64le

```console
$ docker pull mariadb@sha256:024bd32b678c43caa651a91ead3d9c74d0c5abf63822978a99c2022252e486f9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **177.6 MB (177647002 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ec4b0215b8e9a5e49b9643dc5d8597cde27d9a180090aba1896c71343a0f7e4d`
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
# Wed, 02 Dec 2026 20:14:34 GMT
COPY MariaDB.repo /etc/yum.repos.d/ # buildkit
# Wed, 02 Dec 2026 20:14:34 GMT
LABEL name=MariaDB Server vendor=MariaDB Community version=12.3.4 release=Refer to Annotations org.opencontainers.image.{revision,source} summary=MariaDB Database description=MariaDB Database for relational SQL
# Wed, 02 Dec 2026 20:14:34 GMT
LABEL org.opencontainers.image.authors=MariaDB Community org.opencontainers.image.title=MariaDB Database org.opencontainers.image.description=MariaDB Database for relational SQL org.opencontainers.image.documentation=https://hub.docker.com/_/mariadb/ org.opencontainers.image.base.name=docker.io/redhat/ubi9-minimal org.opencontainers.image.licenses=GPL-2.0 org.opencontainers.image.source=https://github.com/MariaDB/mariadb-docker org.opencontainers.image.vendor=MariaDB Community org.opencontainers.image.version=12.3.4 org.opencontainers.image.url=https://github.com/MariaDB/mariadb-docker
# Wed, 02 Dec 2026 20:14:34 GMT
ARG MARIADB_VERSION=12.3.4
# Wed, 02 Dec 2026 20:14:34 GMT
ENV MARIADB_VERSION=12.3.4
# Wed, 02 Dec 2026 20:22:23 GMT
# ARGS: MARIADB_VERSION=12.3.4
RUN set -eux ; 	curl --fail https://dl.fedoraproject.org/pub/epel/RPM-GPG-KEY-EPEL-10 --output /tmp/epelkey.txt ; 	GNUPGHOME="$(mktemp -d)"; export GNUPGHOME ; 	gpg --batch --import /tmp/epelkey.txt ; 	gpg --batch --armor --export 7D8D15CBFC4E62688591FB2633D98517E37ED158 > /tmp/epelkey.txt ; 	rpmkeys --import /tmp/epelkey.txt ; 	curl --fail https://dl.fedoraproject.org/pub/epel/epel-release-latest-10.noarch.rpm --output /tmp/epel-release-latest-10.noarch.rpm ; 	rpm -K /tmp/epel-release-latest-10.noarch.rpm ; 	rpm -ivh /tmp/epel-release-latest-10.noarch.rpm ; 	rm /tmp/epelkey.txt /tmp/epel-release-latest-10.noarch.rpm ; 	curl --fail https://archive.mariadb.org/PublicKey --output /tmp/MariaDB-Server-GPG-KEY ; 	gpg --batch --import /tmp/MariaDB-Server-GPG-KEY; 	gpg --batch --armor --export 177F4010FE56CA3336300305F1656F24C74CD1D8 > /tmp/MariaDB-Server-GPG-KEY ; 	rpmkeys --import /tmp/MariaDB-Server-GPG-KEY ; 	rm -rf "$GNUPGHOME" /tmp/MariaDB-Server-GPG-KEY ; 	unset GNUPGHOME ; 	microdnf update -y ; 	microdnf install -y tzdata ; 	microdnf install --enablerepo=epel --disablerepo=mariadb --releasever=10.1 -y procps-ng zstd xz gzip tar jemalloc gperftools-libs pwgen pv util-linux-core ; 	mkdir -p /etc/mysql/conf.d /etc/mysql/mariadb.conf.d/ /var/lib/mysql/mysql /run/mariadb /usr/lib64/galera ; 	chmod ugo+rwx,o+t /run/mariadb ; 	microdnf install -y MariaDB-backup-${MARIADB_VERSION}  MariaDB-server-galera-${MARIADB_VERSION} ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib/libgalera_smm.so ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib64/galera/libgalera_smm.so ; 	openssl list -providers | awk '/^\s*fips/{f=1} f && /status: active/{print "FIPS is active"; found=1; exit 0} END { if (!found) { print "FIPS is not active"; exit 1} }'; 	microdnf clean all ; 	rmdir /var/lib/mysql/mysql ; 	chown -R mysql:mysql /var/lib/mysql /run/mariadb ; 	mkdir /licenses ; 	ln -s /usr/share/doc/MariaDB-server-${MARIADB_VERSION}/COPYING /licenses/GPL-2 ; 	ln -s /usr/share/licenses /licenses/package-licenses ; 	ln -s Apache-2.0-license /licenses/gosu # buildkit
# Wed, 02 Dec 2026 20:22:23 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 20:22:23 GMT
# ARGS: MARIADB_VERSION=12.3.4
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 02 Dec 2026 20:22:24 GMT
COPY healthcheck.sh /usr/local/bin/healthcheck.sh # buildkit
# Wed, 02 Dec 2026 20:22:26 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 20:22:26 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 20:22:26 GMT
USER mysql
# Wed, 02 Dec 2026 20:22:26 GMT
EXPOSE map[3306/tcp:{}]
# Wed, 02 Dec 2026 20:22:26 GMT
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
	-	`sha256:81a931f9d933490fea2ec7f93015b15c4a42416fcc8c7ce8ade8b602ee95ccdc`  
		Last Modified: Wed, 02 Dec 2026 20:23:15 GMT  
		Size: 336.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cddc75823315108b9d7bbf199b9cabe1c9140fd6e5c9318cecff96d72dff0deb`  
		Last Modified: Wed, 02 Dec 2026 20:23:18 GMT  
		Size: 125.5 MB (125470753 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:60f3c98e3cbfcf92e13c05b0e33a004ff5d52083df0cd272bd58f62fcc6886e5`  
		Last Modified: Wed, 02 Dec 2026 20:23:15 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:da1abe8aff9d97382dffb6a8b276dfa12237f02e5e86700a6f359ee9b5c5815c`  
		Last Modified: Wed, 02 Dec 2026 20:23:15 GMT  
		Size: 4.2 KB (4217 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:76f7973b28be908b31d7d900dc4d0d5315513c3f7a456b833dd866af8bc410a2`  
		Last Modified: Wed, 02 Dec 2026 20:23:16 GMT  
		Size: 8.5 KB (8494 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mariadb:lts-ubi10` - unknown; unknown

```console
$ docker pull mariadb@sha256:260f4dbb86a2f8c075c25fc2b084873120726f18f01337e40ba1e707c6fe1367
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.9 MB (4927274 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bc692db0fb7513465f37f376041a21a494800c856c57633d2218f3a14d0e0ffe`

```dockerfile
```

-	Layers:
	-	`sha256:f3525b8179482993c51bb159f4bc4117d7c0ef22c9a9238dd87263b17579936a`  
		Last Modified: Wed, 02 Dec 2026 20:23:16 GMT  
		Size: 4.9 MB (4893632 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9460150e52abd75f29acd354090781e37545f7cd7879e6766b217f100262a7ec`  
		Last Modified: Wed, 02 Dec 2026 20:23:15 GMT  
		Size: 33.6 KB (33642 bytes)  
		MIME: application/vnd.in-toto+json

### `mariadb:lts-ubi10` - linux; s390x

```console
$ docker pull mariadb@sha256:c3bf662e99e06e0aa149df03776a39478a0183be70f2481027005002239d7558
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **172.5 MB (172537040 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:92b7a8e0611b5a5dcf51d915ad9f80b3aed8773ffd46769934206dbea99a3f1a`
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
# Wed, 02 Dec 2026 19:57:05 GMT
COPY openssl-fips.conf /etc/pki/tls/openssl-fips.cnf # buildkit
# Wed, 02 Dec 2026 19:57:08 GMT
ENV OPENSSL_CONF=/etc/pki/tls/openssl-fips.cnf
# Wed, 02 Dec 2026 19:57:08 GMT
RUN microdnf install -y shadow-utils && 	groupadd --gid 999 -r mysql && 	useradd -r -g mysql mysql --home-dir /var/lib/mysql --uid 999 && 	microdnf remove -y shadow-utils && 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 19:57:08 GMT
ENV GOSU_VERSION=1.20
# Wed, 02 Dec 2026 19:57:14 GMT
RUN set -eux; 	rpmArch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$rpmArch" in 		aarch64) dpkgArch='arm64' ;; 		armv7*) dpkgArch='armhf' ;; 		i686) dpkgArch='i386' ;; 		ppc64le) dpkgArch='ppc64el' ;; 		s390x|riscv64) dpkgArch=$rpmArch ;; 		x86_64) dpkgArch='amd64' ;; 		*) echo >&2 "error: unknown/unsupported architecture '$rpmArch'"; exit 1 ;; 	esac; 	curl --fail --location --output /usr/local/bin/gosu https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch} ; 	curl --fail --location --output /usr/local/bin/gosu.asc https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch}.asc; 	GNUPGHOME="$(mktemp -d)"; 	export GNUPGHOME; 	microdnf install -y gnupg2; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	chmod a+x /usr/local/bin/gosu; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 19:57:14 GMT
COPY --chmod=0644 docker.cnf /etc/my.cnf.d/ # buildkit
# Wed, 02 Dec 2026 19:57:15 GMT
COPY MariaDB.repo /etc/yum.repos.d/ # buildkit
# Wed, 02 Dec 2026 19:57:15 GMT
LABEL name=MariaDB Server vendor=MariaDB Community version=12.3.4 release=Refer to Annotations org.opencontainers.image.{revision,source} summary=MariaDB Database description=MariaDB Database for relational SQL
# Wed, 02 Dec 2026 19:57:15 GMT
LABEL org.opencontainers.image.authors=MariaDB Community org.opencontainers.image.title=MariaDB Database org.opencontainers.image.description=MariaDB Database for relational SQL org.opencontainers.image.documentation=https://hub.docker.com/_/mariadb/ org.opencontainers.image.base.name=docker.io/redhat/ubi9-minimal org.opencontainers.image.licenses=GPL-2.0 org.opencontainers.image.source=https://github.com/MariaDB/mariadb-docker org.opencontainers.image.vendor=MariaDB Community org.opencontainers.image.version=12.3.4 org.opencontainers.image.url=https://github.com/MariaDB/mariadb-docker
# Wed, 02 Dec 2026 19:57:15 GMT
ARG MARIADB_VERSION=12.3.4
# Wed, 02 Dec 2026 19:57:15 GMT
ENV MARIADB_VERSION=12.3.4
# Wed, 02 Dec 2026 19:57:47 GMT
# ARGS: MARIADB_VERSION=12.3.4
RUN set -eux ; 	curl --fail https://dl.fedoraproject.org/pub/epel/RPM-GPG-KEY-EPEL-10 --output /tmp/epelkey.txt ; 	GNUPGHOME="$(mktemp -d)"; export GNUPGHOME ; 	gpg --batch --import /tmp/epelkey.txt ; 	gpg --batch --armor --export 7D8D15CBFC4E62688591FB2633D98517E37ED158 > /tmp/epelkey.txt ; 	rpmkeys --import /tmp/epelkey.txt ; 	curl --fail https://dl.fedoraproject.org/pub/epel/epel-release-latest-10.noarch.rpm --output /tmp/epel-release-latest-10.noarch.rpm ; 	rpm -K /tmp/epel-release-latest-10.noarch.rpm ; 	rpm -ivh /tmp/epel-release-latest-10.noarch.rpm ; 	rm /tmp/epelkey.txt /tmp/epel-release-latest-10.noarch.rpm ; 	curl --fail https://archive.mariadb.org/PublicKey --output /tmp/MariaDB-Server-GPG-KEY ; 	gpg --batch --import /tmp/MariaDB-Server-GPG-KEY; 	gpg --batch --armor --export 177F4010FE56CA3336300305F1656F24C74CD1D8 > /tmp/MariaDB-Server-GPG-KEY ; 	rpmkeys --import /tmp/MariaDB-Server-GPG-KEY ; 	rm -rf "$GNUPGHOME" /tmp/MariaDB-Server-GPG-KEY ; 	unset GNUPGHOME ; 	microdnf update -y ; 	microdnf install -y tzdata ; 	microdnf install --enablerepo=epel --disablerepo=mariadb --releasever=10.1 -y procps-ng zstd xz gzip tar jemalloc gperftools-libs pwgen pv util-linux-core ; 	mkdir -p /etc/mysql/conf.d /etc/mysql/mariadb.conf.d/ /var/lib/mysql/mysql /run/mariadb /usr/lib64/galera ; 	chmod ugo+rwx,o+t /run/mariadb ; 	microdnf install -y MariaDB-backup-${MARIADB_VERSION}  MariaDB-server-galera-${MARIADB_VERSION} ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib/libgalera_smm.so ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib64/galera/libgalera_smm.so ; 	openssl list -providers | awk '/^\s*fips/{f=1} f && /status: active/{print "FIPS is active"; found=1; exit 0} END { if (!found) { print "FIPS is not active"; exit 1} }'; 	microdnf clean all ; 	rmdir /var/lib/mysql/mysql ; 	chown -R mysql:mysql /var/lib/mysql /run/mariadb ; 	mkdir /licenses ; 	ln -s /usr/share/doc/MariaDB-server-${MARIADB_VERSION}/COPYING /licenses/GPL-2 ; 	ln -s /usr/share/licenses /licenses/package-licenses ; 	ln -s Apache-2.0-license /licenses/gosu # buildkit
# Wed, 02 Dec 2026 19:57:47 GMT
VOLUME [/var/lib/mysql]
# Wed, 02 Dec 2026 19:57:48 GMT
# ARGS: MARIADB_VERSION=12.3.4
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 02 Dec 2026 19:57:48 GMT
COPY healthcheck.sh /usr/local/bin/healthcheck.sh # buildkit
# Wed, 02 Dec 2026 19:57:48 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 19:57:48 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 19:57:48 GMT
USER mysql
# Wed, 02 Dec 2026 19:57:48 GMT
EXPOSE map[3306/tcp:{}]
# Wed, 02 Dec 2026 19:57:48 GMT
CMD ["mariadbd"]
```

-	Layers:
	-	`sha256:f972bb9772590e5e6971ac90d8eae526e9fa9ea316842c5826251856145bede9`  
		Last Modified: Wed, 02 Dec 2026 00:22:13 GMT  
		Size: 34.9 MB (34863688 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5dd598976822a72f1cb21dac53893308a451ef04eae0b9c646f09c7fa691452c`  
		Last Modified: Wed, 02 Dec 2026 19:58:36 GMT  
		Size: 280.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:01bffd7281b828cf5aea5027284018665402da074fd204f2ca6e1657fa29ad2d`  
		Last Modified: Wed, 02 Dec 2026 19:58:36 GMT  
		Size: 2.3 MB (2332284 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:583a0a5fea0580894009e2230179d9431b9ef047ed5dcf6d9222a2d9f1ec0cf3`  
		Last Modified: Wed, 02 Dec 2026 19:58:36 GMT  
		Size: 10.4 MB (10370504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7a552d13c39155f2e7567ba6a1430fe7ecaf6e29853d907d8d4b211adfe11737`  
		Last Modified: Wed, 02 Dec 2026 19:58:36 GMT  
		Size: 300.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:32b13bc8dbe47374c3a32b04467936a72a9147ba3599b6341dddbc29d5dd4603`  
		Last Modified: Wed, 02 Dec 2026 19:58:38 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:88737ff69bebfdde343ca18c78ffe89df3e3d89004efaf9b2e42be745aae5242`  
		Last Modified: Wed, 02 Dec 2026 19:58:44 GMT  
		Size: 125.0 MB (124956830 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:073a2ff03bdc551e08927a793a78e0f2f20b0e935eda82a8dfbb1868b8a6291f`  
		Last Modified: Wed, 02 Dec 2026 19:58:38 GMT  
		Size: 114.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8392ab0122878e0900803c1cb6d1ac067c1c9c64b3b9234aac88ccd68055713f`  
		Last Modified: Wed, 02 Dec 2026 19:58:38 GMT  
		Size: 4.2 KB (4215 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:befdb06ad2072c76d9baa0f2c1c46334ff9d5d5093a4be26308d17a2d9a18b88`  
		Last Modified: Wed, 02 Dec 2026 19:58:39 GMT  
		Size: 8.5 KB (8491 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mariadb:lts-ubi10` - unknown; unknown

```console
$ docker pull mariadb@sha256:365bf2e0338f9e85b1c1118e2ab17812071f02589314a4d01680b49babd75496
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.9 MB (4929986 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a768726a3d61c193a36f046d7f70a4ca98448590c04b1382a8c716293ee830a2`

```dockerfile
```

-	Layers:
	-	`sha256:1d6f7468450ec9fb16f4772733816b2f78c554e4459763227a2643074478bc74`  
		Last Modified: Wed, 02 Dec 2026 19:58:38 GMT  
		Size: 4.9 MB (4897541 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d559ca1d2786020f6a85a119ffb83b1bc5a72242a5dffad576b447873031853b`  
		Last Modified: Wed, 02 Dec 2026 19:58:37 GMT  
		Size: 32.4 KB (32445 bytes)  
		MIME: application/vnd.in-toto+json
