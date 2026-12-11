## `mariadb:11-ubi`

```console
$ docker pull mariadb@sha256:59a6d6d25c9f5018f07c662c1644446c7179bfea55352ec3f72b7f7703cdead7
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
$ docker pull mariadb@sha256:de17fa47ef33f2f0d52ab3894efbc9cef85e10a328e57f280beb6ea6b23f48e6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **165.1 MB (165148507 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:52dfe18eb3273248b1cb15ba098209af5e6bb7a055020123365dc6ba635b73c3`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mariadbd"]`

```dockerfile
# Thu, 10 Dec 2026 05:54:15 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Thu, 10 Dec 2026 05:54:15 GMT
LABEL maintainer="Red Hat, Inc."
# Thu, 10 Dec 2026 05:54:15 GMT
LABEL vendor="Red Hat, Inc."
# Thu, 10 Dec 2026 05:54:15 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Thu, 10 Dec 2026 05:54:15 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Thu, 10 Dec 2026 05:54:15 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Thu, 10 Dec 2026 05:54:15 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Thu, 10 Dec 2026 05:54:15 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 10 Dec 2026 05:54:15 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 10 Dec 2026 05:54:16 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Thu, 10 Dec 2026 05:54:16 GMT
LABEL io.openshift.expose-services=""
# Thu, 10 Dec 2026 05:54:16 GMT
LABEL io.openshift.tags="minimal rhel9"
# Thu, 10 Dec 2026 05:54:16 GMT
ENV container oci
# Thu, 10 Dec 2026 05:54:16 GMT
COPY dir:dc3fe4d7676ff4ed49f02b81ee826539e4d56e9e65f5cd990533271e6efe8e2a in /      
# Thu, 10 Dec 2026 05:54:16 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Thu, 10 Dec 2026 05:54:17 GMT
CMD ["/bin/bash"]
# Thu, 10 Dec 2026 05:54:17 GMT
COPY dir:1fbe7a2c7d37f3d0c309193f0401d3ee6f6d6c060dd0809cac11677c3dda6baf in /usr/share/buildinfo/      
# Thu, 10 Dec 2026 05:54:17 GMT
COPY dir:1fbe7a2c7d37f3d0c309193f0401d3ee6f6d6c060dd0809cac11677c3dda6baf in /root/buildinfo/      
# Thu, 10 Dec 2026 05:54:17 GMT
LABEL "org.opencontainers.image.created"="2026-12-10T05:53:54Z" "org.opencontainers.image.revision"="d20a1f59b3590312861c55fb4a04c9a4c0e91d0d" "build-date"="2026-12-10T05:53:54Z" "architecture"="x86_64" "vcs-ref"="d20a1f59b3590312861c55fb4a04c9a4c0e91d0d" "vcs-type"="git" "release"="1796881798"org.opencontainers.image.created=2026-12-10T05:53:54Z,org.opencontainers.image.revision=d20a1f59b3590312861c55fb4a04c9a4c0e91d0d
# Fri, 11 Dec 2026 00:30:58 GMT
COPY openssl-fips.conf /etc/pki/tls/openssl-fips.cnf # buildkit
# Fri, 11 Dec 2026 00:31:02 GMT
ENV OPENSSL_CONF=/etc/pki/tls/openssl-fips.cnf
# Fri, 11 Dec 2026 00:31:02 GMT
RUN microdnf install -y shadow-utils && 	groupadd --gid 999 -r mysql && 	useradd -r -g mysql mysql --home-dir /var/lib/mysql --uid 999 && 	microdnf remove -y shadow-utils && 	microdnf clean all # buildkit
# Fri, 11 Dec 2026 00:31:02 GMT
ENV GOSU_VERSION=1.20
# Fri, 11 Dec 2026 00:31:07 GMT
RUN set -eux; 	rpmArch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$rpmArch" in 		aarch64) dpkgArch='arm64' ;; 		armv7*) dpkgArch='armhf' ;; 		i686) dpkgArch='i386' ;; 		ppc64le) dpkgArch='ppc64el' ;; 		s390x|riscv64) dpkgArch=$rpmArch ;; 		x86_64) dpkgArch='amd64' ;; 		*) echo >&2 "error: unknown/unsupported architecture '$rpmArch'"; exit 1 ;; 	esac; 	curl --fail --location --output /usr/local/bin/gosu https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch} ; 	curl --fail --location --output /usr/local/bin/gosu.asc https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch}.asc; 	GNUPGHOME="$(mktemp -d)"; 	export GNUPGHOME; 	microdnf install -y gnupg2; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	chmod a+x /usr/local/bin/gosu; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	gosu --version; 	gosu nobody true # buildkit
# Fri, 11 Dec 2026 00:31:07 GMT
COPY --chmod=0644 docker.cnf /etc/my.cnf.d/ # buildkit
# Fri, 11 Dec 2026 00:31:07 GMT
COPY MariaDB.repo /etc/yum.repos.d/ # buildkit
# Fri, 11 Dec 2026 00:31:07 GMT
LABEL name=MariaDB Server vendor=MariaDB Community version=11.8.10 release=Refer to Annotations org.opencontainers.image.{revision,source} summary=MariaDB Database description=MariaDB Database for relational SQL
# Fri, 11 Dec 2026 00:31:07 GMT
LABEL org.opencontainers.image.authors=MariaDB Community org.opencontainers.image.title=MariaDB Database org.opencontainers.image.description=MariaDB Database for relational SQL org.opencontainers.image.documentation=https://hub.docker.com/_/mariadb/ org.opencontainers.image.base.name=docker.io/redhat/ubi9-minimal org.opencontainers.image.licenses=GPL-2.0 org.opencontainers.image.source=https://github.com/MariaDB/mariadb-docker org.opencontainers.image.vendor=MariaDB Community org.opencontainers.image.version=11.8.10 org.opencontainers.image.url=https://github.com/MariaDB/mariadb-docker
# Fri, 11 Dec 2026 00:31:07 GMT
ARG MARIADB_VERSION=11.8.10
# Fri, 11 Dec 2026 00:31:07 GMT
ENV MARIADB_VERSION=11.8.10
# Fri, 11 Dec 2026 00:31:33 GMT
# ARGS: MARIADB_VERSION=11.8.10
RUN set -eux ; 	curl --fail https://dl.fedoraproject.org/pub/epel/RPM-GPG-KEY-EPEL-9 --output /tmp/epelkey.txt ; 	GNUPGHOME="$(mktemp -d)"; export GNUPGHOME ; 	gpg --batch --import /tmp/epelkey.txt ; 	gpg --batch --armor --export FF8AD1344597106ECE813B918A3872BF3228467C > /tmp/epelkey.txt ; 	rpmkeys --import /tmp/epelkey.txt ; 	curl --fail https://dl.fedoraproject.org/pub/epel/epel-release-latest-9.noarch.rpm --output /tmp/epel-release-latest-9.noarch.rpm ; 	rpm -K /tmp/epel-release-latest-9.noarch.rpm ; 	rpm -ivh /tmp/epel-release-latest-9.noarch.rpm ; 	rm /tmp/epelkey.txt /tmp/epel-release-latest-9.noarch.rpm ; 	curl --fail https://archive.mariadb.org/PublicKey --output /tmp/MariaDB-Server-GPG-KEY ; 	gpg --batch --import /tmp/MariaDB-Server-GPG-KEY; 	gpg --batch --armor --export 177F4010FE56CA3336300305F1656F24C74CD1D8 > /tmp/MariaDB-Server-GPG-KEY ; 	rpmkeys --import /tmp/MariaDB-Server-GPG-KEY ; 	rm -rf "$GNUPGHOME" /tmp/MariaDB-Server-GPG-KEY ; 	unset GNUPGHOME ; 	microdnf update -y ; 	microdnf reinstall -y tzdata ; 	microdnf install -y procps-ng zstd xz gzip tar jemalloc gperftools-libs pwgen pv util-linux-core ; 	mkdir -p /etc/mysql/conf.d /etc/mysql/mariadb.conf.d/ /var/lib/mysql/mysql /run/mariadb /usr/lib64/galera ; 	chmod ugo+rwx,o+t /run/mariadb ; 	microdnf install -y MariaDB-backup-${MARIADB_VERSION}  MariaDB-server-${MARIADB_VERSION} ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib/libgalera_smm.so ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib64/galera/libgalera_smm.so ; 	openssl list -providers | awk '/^\s*fips/{f=1} f && /status: active/{print "FIPS is active"; found=1; exit 0} END { if (!found) { print "FIPS is not active"; exit 1} }'; 	microdnf clean all ; 	rmdir /var/lib/mysql/mysql ; 	chown -R mysql:mysql /var/lib/mysql /run/mariadb ; 	mkdir /licenses ; 	ln -s /usr/share/doc/MariaDB-server-${MARIADB_VERSION}/COPYING /licenses/GPL-2 ; 	ln -s /usr/share/licenses /licenses/package-licenses ; 	ln -s Apache-2.0-license /licenses/gosu # buildkit
# Fri, 11 Dec 2026 00:31:33 GMT
VOLUME [/var/lib/mysql]
# Fri, 11 Dec 2026 00:31:33 GMT
# ARGS: MARIADB_VERSION=11.8.10
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Fri, 11 Dec 2026 00:31:33 GMT
COPY healthcheck.sh /usr/local/bin/healthcheck.sh # buildkit
# Fri, 11 Dec 2026 00:31:33 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 11 Dec 2026 00:31:33 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 11 Dec 2026 00:31:33 GMT
USER mysql
# Fri, 11 Dec 2026 00:31:33 GMT
EXPOSE map[3306/tcp:{}]
# Fri, 11 Dec 2026 00:31:33 GMT
CMD ["mariadbd"]
```

-	Layers:
	-	`sha256:5105ca326b6d956b4ccdac5338421e70461f540035f860036904d275bb5f3e40`  
		Last Modified: Thu, 10 Dec 2026 06:29:40 GMT  
		Size: 40.6 MB (40633430 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3c67b1318e922fca3e3d0c109d01ff776d5cc5aef11b16c1f323d84c0037326f`  
		Last Modified: Fri, 11 Dec 2026 00:31:53 GMT  
		Size: 279.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:da7c23c5355befce0798b3be09f939044c7c19a7dc2108a7bc2bda3c25ed6972`  
		Last Modified: Fri, 11 Dec 2026 00:31:54 GMT  
		Size: 2.0 MB (1981612 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61420b8a35078a9a58539303b059c050e8c7c8b84cf4b46bd3d1099217073d65`  
		Last Modified: Fri, 11 Dec 2026 00:31:54 GMT  
		Size: 8.3 MB (8339756 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c6875e65041130a762818059a19e7e3ac98978bc585df39a8ed51b612550fb93`  
		Last Modified: Fri, 11 Dec 2026 00:31:53 GMT  
		Size: 301.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:13f61d2b81d69fe1026a6d39bb64c9a35d9ba4743621625f50b0ca4a714961b2`  
		Last Modified: Fri, 11 Dec 2026 00:31:55 GMT  
		Size: 335.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:329b12113b5d1798bde48f520f45e6a521f0784766966024205794c6eeff22c9`  
		Last Modified: Fri, 11 Dec 2026 00:31:57 GMT  
		Size: 114.2 MB (114179968 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5b75f57111792014cf40dcf2b4bec17d2582b6560851b01cb42e8e332b9d8f5a`  
		Last Modified: Fri, 11 Dec 2026 00:31:55 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3d7a18eccc652c17c5f9bc6bb187d4b9c1029e83f4c78b0f1a4494538d7938f7`  
		Last Modified: Fri, 11 Dec 2026 00:31:55 GMT  
		Size: 4.2 KB (4216 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67322f80cd707abf9a2c8583c7433b3664aeec6c84eb704faa79ba45d686ed96`  
		Last Modified: Fri, 11 Dec 2026 00:31:56 GMT  
		Size: 8.5 KB (8494 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mariadb:11-ubi` - unknown; unknown

```console
$ docker pull mariadb@sha256:2c84397b203f34c81bb879faab1bb5fe96fd427440043b6b5b2a955c7c0b29ca
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.8 MB (4759826 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:48cc9143a46b38de03a9c4eb7004986576e6b8dcd532e680c97bacdab9f5f299`

```dockerfile
```

-	Layers:
	-	`sha256:e6153a5510df34d0ad66b251c6d15a83aa9bff47089d6822a51c3e9d97eb6157`  
		Last Modified: Fri, 11 Dec 2026 00:31:54 GMT  
		Size: 4.7 MB (4726174 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:741a83804af047d3decbed2150df57d7bfbc40065738f8c6faf011ab102c01eb`  
		Last Modified: Fri, 11 Dec 2026 00:31:54 GMT  
		Size: 33.7 KB (33652 bytes)  
		MIME: application/vnd.in-toto+json

### `mariadb:11-ubi` - linux; arm64 variant v8

```console
$ docker pull mariadb@sha256:4dfa63f3543d0c1cf13d4c8f85e34696fa24502673232df81e3a676a51ce1a02
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **160.6 MB (160592448 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:188226495e26103f3b774d628fb790ad770dbe6de5504faad4675c43147177ea`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mariadbd"]`

```dockerfile
# Thu, 10 Dec 2026 05:55:04 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Thu, 10 Dec 2026 05:55:04 GMT
LABEL maintainer="Red Hat, Inc."
# Thu, 10 Dec 2026 05:55:04 GMT
LABEL vendor="Red Hat, Inc."
# Thu, 10 Dec 2026 05:55:04 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Thu, 10 Dec 2026 05:55:05 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Thu, 10 Dec 2026 05:55:05 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Thu, 10 Dec 2026 05:55:05 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Thu, 10 Dec 2026 05:55:05 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 10 Dec 2026 05:55:05 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 10 Dec 2026 05:55:05 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Thu, 10 Dec 2026 05:55:05 GMT
LABEL io.openshift.expose-services=""
# Thu, 10 Dec 2026 05:55:05 GMT
LABEL io.openshift.tags="minimal rhel9"
# Thu, 10 Dec 2026 05:55:05 GMT
ENV container oci
# Thu, 10 Dec 2026 05:55:06 GMT
COPY dir:e50ed8a899bf9693035484c8eaa748344b86db8a61acd8e3a2747b8a954eede1 in /      
# Thu, 10 Dec 2026 05:55:07 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Thu, 10 Dec 2026 05:55:07 GMT
CMD ["/bin/bash"]
# Thu, 10 Dec 2026 05:55:07 GMT
COPY dir:54c9ddcd2c5d3645bb1ed0b036d9ea1d2bcb756f70808c048bf484136a103c56 in /usr/share/buildinfo/      
# Thu, 10 Dec 2026 05:55:07 GMT
COPY dir:54c9ddcd2c5d3645bb1ed0b036d9ea1d2bcb756f70808c048bf484136a103c56 in /root/buildinfo/      
# Thu, 10 Dec 2026 05:55:08 GMT
LABEL "org.opencontainers.image.created"="2026-12-10T05:54:32Z" "org.opencontainers.image.revision"="d20a1f59b3590312861c55fb4a04c9a4c0e91d0d" "build-date"="2026-12-10T05:54:32Z" "architecture"="aarch64" "vcs-ref"="d20a1f59b3590312861c55fb4a04c9a4c0e91d0d" "vcs-type"="git" "release"="1796881798"org.opencontainers.image.created=2026-12-10T05:54:32Z,org.opencontainers.image.revision=d20a1f59b3590312861c55fb4a04c9a4c0e91d0d
# Fri, 11 Dec 2026 00:30:15 GMT
COPY openssl-fips.conf /etc/pki/tls/openssl-fips.cnf # buildkit
# Fri, 11 Dec 2026 00:30:19 GMT
ENV OPENSSL_CONF=/etc/pki/tls/openssl-fips.cnf
# Fri, 11 Dec 2026 00:30:19 GMT
RUN microdnf install -y shadow-utils && 	groupadd --gid 999 -r mysql && 	useradd -r -g mysql mysql --home-dir /var/lib/mysql --uid 999 && 	microdnf remove -y shadow-utils && 	microdnf clean all # buildkit
# Fri, 11 Dec 2026 00:30:19 GMT
ENV GOSU_VERSION=1.20
# Fri, 11 Dec 2026 00:30:25 GMT
RUN set -eux; 	rpmArch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$rpmArch" in 		aarch64) dpkgArch='arm64' ;; 		armv7*) dpkgArch='armhf' ;; 		i686) dpkgArch='i386' ;; 		ppc64le) dpkgArch='ppc64el' ;; 		s390x|riscv64) dpkgArch=$rpmArch ;; 		x86_64) dpkgArch='amd64' ;; 		*) echo >&2 "error: unknown/unsupported architecture '$rpmArch'"; exit 1 ;; 	esac; 	curl --fail --location --output /usr/local/bin/gosu https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch} ; 	curl --fail --location --output /usr/local/bin/gosu.asc https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch}.asc; 	GNUPGHOME="$(mktemp -d)"; 	export GNUPGHOME; 	microdnf install -y gnupg2; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	chmod a+x /usr/local/bin/gosu; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	gosu --version; 	gosu nobody true # buildkit
# Fri, 11 Dec 2026 00:30:25 GMT
COPY --chmod=0644 docker.cnf /etc/my.cnf.d/ # buildkit
# Fri, 11 Dec 2026 00:30:25 GMT
COPY MariaDB.repo /etc/yum.repos.d/ # buildkit
# Fri, 11 Dec 2026 00:30:25 GMT
LABEL name=MariaDB Server vendor=MariaDB Community version=11.8.10 release=Refer to Annotations org.opencontainers.image.{revision,source} summary=MariaDB Database description=MariaDB Database for relational SQL
# Fri, 11 Dec 2026 00:30:25 GMT
LABEL org.opencontainers.image.authors=MariaDB Community org.opencontainers.image.title=MariaDB Database org.opencontainers.image.description=MariaDB Database for relational SQL org.opencontainers.image.documentation=https://hub.docker.com/_/mariadb/ org.opencontainers.image.base.name=docker.io/redhat/ubi9-minimal org.opencontainers.image.licenses=GPL-2.0 org.opencontainers.image.source=https://github.com/MariaDB/mariadb-docker org.opencontainers.image.vendor=MariaDB Community org.opencontainers.image.version=11.8.10 org.opencontainers.image.url=https://github.com/MariaDB/mariadb-docker
# Fri, 11 Dec 2026 00:30:25 GMT
ARG MARIADB_VERSION=11.8.10
# Fri, 11 Dec 2026 00:30:25 GMT
ENV MARIADB_VERSION=11.8.10
# Fri, 11 Dec 2026 00:30:51 GMT
# ARGS: MARIADB_VERSION=11.8.10
RUN set -eux ; 	curl --fail https://dl.fedoraproject.org/pub/epel/RPM-GPG-KEY-EPEL-9 --output /tmp/epelkey.txt ; 	GNUPGHOME="$(mktemp -d)"; export GNUPGHOME ; 	gpg --batch --import /tmp/epelkey.txt ; 	gpg --batch --armor --export FF8AD1344597106ECE813B918A3872BF3228467C > /tmp/epelkey.txt ; 	rpmkeys --import /tmp/epelkey.txt ; 	curl --fail https://dl.fedoraproject.org/pub/epel/epel-release-latest-9.noarch.rpm --output /tmp/epel-release-latest-9.noarch.rpm ; 	rpm -K /tmp/epel-release-latest-9.noarch.rpm ; 	rpm -ivh /tmp/epel-release-latest-9.noarch.rpm ; 	rm /tmp/epelkey.txt /tmp/epel-release-latest-9.noarch.rpm ; 	curl --fail https://archive.mariadb.org/PublicKey --output /tmp/MariaDB-Server-GPG-KEY ; 	gpg --batch --import /tmp/MariaDB-Server-GPG-KEY; 	gpg --batch --armor --export 177F4010FE56CA3336300305F1656F24C74CD1D8 > /tmp/MariaDB-Server-GPG-KEY ; 	rpmkeys --import /tmp/MariaDB-Server-GPG-KEY ; 	rm -rf "$GNUPGHOME" /tmp/MariaDB-Server-GPG-KEY ; 	unset GNUPGHOME ; 	microdnf update -y ; 	microdnf reinstall -y tzdata ; 	microdnf install -y procps-ng zstd xz gzip tar jemalloc gperftools-libs pwgen pv util-linux-core ; 	mkdir -p /etc/mysql/conf.d /etc/mysql/mariadb.conf.d/ /var/lib/mysql/mysql /run/mariadb /usr/lib64/galera ; 	chmod ugo+rwx,o+t /run/mariadb ; 	microdnf install -y MariaDB-backup-${MARIADB_VERSION}  MariaDB-server-${MARIADB_VERSION} ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib/libgalera_smm.so ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib64/galera/libgalera_smm.so ; 	openssl list -providers | awk '/^\s*fips/{f=1} f && /status: active/{print "FIPS is active"; found=1; exit 0} END { if (!found) { print "FIPS is not active"; exit 1} }'; 	microdnf clean all ; 	rmdir /var/lib/mysql/mysql ; 	chown -R mysql:mysql /var/lib/mysql /run/mariadb ; 	mkdir /licenses ; 	ln -s /usr/share/doc/MariaDB-server-${MARIADB_VERSION}/COPYING /licenses/GPL-2 ; 	ln -s /usr/share/licenses /licenses/package-licenses ; 	ln -s Apache-2.0-license /licenses/gosu # buildkit
# Fri, 11 Dec 2026 00:30:51 GMT
VOLUME [/var/lib/mysql]
# Fri, 11 Dec 2026 00:30:51 GMT
# ARGS: MARIADB_VERSION=11.8.10
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Fri, 11 Dec 2026 00:30:51 GMT
COPY healthcheck.sh /usr/local/bin/healthcheck.sh # buildkit
# Fri, 11 Dec 2026 00:30:51 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 11 Dec 2026 00:30:51 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 11 Dec 2026 00:30:51 GMT
USER mysql
# Fri, 11 Dec 2026 00:30:51 GMT
EXPOSE map[3306/tcp:{}]
# Fri, 11 Dec 2026 00:30:51 GMT
CMD ["mariadbd"]
```

-	Layers:
	-	`sha256:f7688b0b220bbbca86bea0144145505e99763f57b080bf66d4facd00d7e65cee`  
		Last Modified: Thu, 10 Dec 2026 06:44:29 GMT  
		Size: 38.7 MB (38707677 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a492020cf32a3026817e720ab4234fe2d938cb7aee0814f84d0f24350dd9f2b`  
		Last Modified: Fri, 11 Dec 2026 00:31:11 GMT  
		Size: 280.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1bd3064a6bad7b7db79f29cb01f80e16ba5d5d7699171787f0fad5ecbb837461`  
		Last Modified: Fri, 11 Dec 2026 00:31:11 GMT  
		Size: 2.0 MB (1967194 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b945f05d03767b4df5814734bcc904f0bc6ace51fb5c0d8f32c3c0059b464154`  
		Last Modified: Fri, 11 Dec 2026 00:31:11 GMT  
		Size: 7.1 MB (7071591 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9fccfef0f33225605435968844295bbd951ee57e0f9c654ebbd21a14cd39588a`  
		Last Modified: Fri, 11 Dec 2026 00:31:11 GMT  
		Size: 300.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2867521d8182a16d20752ff3deac836ea7374515e0f7213d9a88b99e93750914`  
		Last Modified: Fri, 11 Dec 2026 00:31:13 GMT  
		Size: 336.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2fcb7f1a097d58e92f87db0a7ca0b846f84db4753e3e63ad3870585b6d340e13`  
		Last Modified: Fri, 11 Dec 2026 00:31:15 GMT  
		Size: 112.8 MB (112832243 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:43c922bb41a32fa35f68fb740f861b0146613d48e1fc5e3211adf8acf3263db1`  
		Last Modified: Fri, 11 Dec 2026 00:31:12 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:00367c24dc85544dc1dd84e9e854434de2e60da3a9c414eb5e394433e277824c`  
		Last Modified: Fri, 11 Dec 2026 00:31:13 GMT  
		Size: 4.2 KB (4217 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48845be5cf0f688e0b68a5784c42440c9fb05695e0e799918c843de3fca587e8`  
		Last Modified: Fri, 11 Dec 2026 00:31:14 GMT  
		Size: 8.5 KB (8494 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mariadb:11-ubi` - unknown; unknown

```console
$ docker pull mariadb@sha256:e1db20bb7217ae63c8dc12923b6d66aa162010c9c940a57995d346f459fbe72f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.8 MB (4757022 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ba70845f734245a45d278034579b3d4568f45bde0361ba38bc27f9de60e91dad`

```dockerfile
```

-	Layers:
	-	`sha256:e90bd93dda9b9e2eea9ae73d9441cbdb7a8a8ca4f971545305cc34640e17f874`  
		Last Modified: Fri, 11 Dec 2026 00:31:11 GMT  
		Size: 4.7 MB (4723203 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c9e793e8c1f8559ba54f9361df16c8046f73c2c64c84a39f76c731e4e8ee4e3e`  
		Last Modified: Fri, 11 Dec 2026 00:31:11 GMT  
		Size: 33.8 KB (33819 bytes)  
		MIME: application/vnd.in-toto+json

### `mariadb:11-ubi` - linux; ppc64le

```console
$ docker pull mariadb@sha256:4ee1e6d2303351a061703ac882937287ceb36f7699ff37b69a46b65e3f9ede66
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **175.5 MB (175490749 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:70c573a97ccb1b1c038bb00182953bb85b2e57e771c21672f6e745d7d7e64e38`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mariadbd"]`

```dockerfile
# Thu, 10 Dec 2026 05:55:34 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Thu, 10 Dec 2026 05:55:34 GMT
LABEL maintainer="Red Hat, Inc."
# Thu, 10 Dec 2026 05:55:34 GMT
LABEL vendor="Red Hat, Inc."
# Thu, 10 Dec 2026 05:55:34 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Thu, 10 Dec 2026 05:55:34 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Thu, 10 Dec 2026 05:55:34 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Thu, 10 Dec 2026 05:55:34 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Thu, 10 Dec 2026 05:55:34 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 10 Dec 2026 05:55:34 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 10 Dec 2026 05:55:34 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Thu, 10 Dec 2026 05:55:35 GMT
LABEL io.openshift.expose-services=""
# Thu, 10 Dec 2026 05:55:35 GMT
LABEL io.openshift.tags="minimal rhel9"
# Thu, 10 Dec 2026 05:55:35 GMT
ENV container oci
# Thu, 10 Dec 2026 05:55:36 GMT
COPY dir:a647484c2f304208db8935b546c4eb90b7bd30800ec4623fffaacd7230a2f7b7 in /      
# Thu, 10 Dec 2026 05:55:36 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Thu, 10 Dec 2026 05:55:36 GMT
CMD ["/bin/bash"]
# Thu, 10 Dec 2026 05:55:36 GMT
COPY dir:324f67c7ccca7a69f7a9975132f132385c06299b88ba37a652300d996606b0ff in /usr/share/buildinfo/      
# Thu, 10 Dec 2026 05:55:37 GMT
COPY dir:324f67c7ccca7a69f7a9975132f132385c06299b88ba37a652300d996606b0ff in /root/buildinfo/      
# Thu, 10 Dec 2026 05:55:37 GMT
LABEL "org.opencontainers.image.created"="2026-12-10T05:55:05Z" "org.opencontainers.image.revision"="d20a1f59b3590312861c55fb4a04c9a4c0e91d0d" "build-date"="2026-12-10T05:55:05Z" "architecture"="ppc64le" "vcs-ref"="d20a1f59b3590312861c55fb4a04c9a4c0e91d0d" "vcs-type"="git" "release"="1796881798"org.opencontainers.image.created=2026-12-10T05:55:05Z,org.opencontainers.image.revision=d20a1f59b3590312861c55fb4a04c9a4c0e91d0d
# Fri, 11 Dec 2026 00:38:23 GMT
COPY openssl-fips.conf /etc/pki/tls/openssl-fips.cnf # buildkit
# Fri, 11 Dec 2026 00:38:28 GMT
ENV OPENSSL_CONF=/etc/pki/tls/openssl-fips.cnf
# Fri, 11 Dec 2026 00:38:28 GMT
RUN microdnf install -y shadow-utils && 	groupadd --gid 999 -r mysql && 	useradd -r -g mysql mysql --home-dir /var/lib/mysql --uid 999 && 	microdnf remove -y shadow-utils && 	microdnf clean all # buildkit
# Fri, 11 Dec 2026 00:38:28 GMT
ENV GOSU_VERSION=1.20
# Fri, 11 Dec 2026 00:38:35 GMT
RUN set -eux; 	rpmArch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$rpmArch" in 		aarch64) dpkgArch='arm64' ;; 		armv7*) dpkgArch='armhf' ;; 		i686) dpkgArch='i386' ;; 		ppc64le) dpkgArch='ppc64el' ;; 		s390x|riscv64) dpkgArch=$rpmArch ;; 		x86_64) dpkgArch='amd64' ;; 		*) echo >&2 "error: unknown/unsupported architecture '$rpmArch'"; exit 1 ;; 	esac; 	curl --fail --location --output /usr/local/bin/gosu https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch} ; 	curl --fail --location --output /usr/local/bin/gosu.asc https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch}.asc; 	GNUPGHOME="$(mktemp -d)"; 	export GNUPGHOME; 	microdnf install -y gnupg2; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	chmod a+x /usr/local/bin/gosu; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	gosu --version; 	gosu nobody true # buildkit
# Fri, 11 Dec 2026 00:38:36 GMT
COPY --chmod=0644 docker.cnf /etc/my.cnf.d/ # buildkit
# Fri, 11 Dec 2026 00:38:36 GMT
COPY MariaDB.repo /etc/yum.repos.d/ # buildkit
# Fri, 11 Dec 2026 00:38:36 GMT
LABEL name=MariaDB Server vendor=MariaDB Community version=11.8.10 release=Refer to Annotations org.opencontainers.image.{revision,source} summary=MariaDB Database description=MariaDB Database for relational SQL
# Fri, 11 Dec 2026 00:38:36 GMT
LABEL org.opencontainers.image.authors=MariaDB Community org.opencontainers.image.title=MariaDB Database org.opencontainers.image.description=MariaDB Database for relational SQL org.opencontainers.image.documentation=https://hub.docker.com/_/mariadb/ org.opencontainers.image.base.name=docker.io/redhat/ubi9-minimal org.opencontainers.image.licenses=GPL-2.0 org.opencontainers.image.source=https://github.com/MariaDB/mariadb-docker org.opencontainers.image.vendor=MariaDB Community org.opencontainers.image.version=11.8.10 org.opencontainers.image.url=https://github.com/MariaDB/mariadb-docker
# Fri, 11 Dec 2026 00:38:36 GMT
ARG MARIADB_VERSION=11.8.10
# Fri, 11 Dec 2026 00:38:36 GMT
ENV MARIADB_VERSION=11.8.10
# Fri, 11 Dec 2026 00:39:22 GMT
# ARGS: MARIADB_VERSION=11.8.10
RUN set -eux ; 	curl --fail https://dl.fedoraproject.org/pub/epel/RPM-GPG-KEY-EPEL-9 --output /tmp/epelkey.txt ; 	GNUPGHOME="$(mktemp -d)"; export GNUPGHOME ; 	gpg --batch --import /tmp/epelkey.txt ; 	gpg --batch --armor --export FF8AD1344597106ECE813B918A3872BF3228467C > /tmp/epelkey.txt ; 	rpmkeys --import /tmp/epelkey.txt ; 	curl --fail https://dl.fedoraproject.org/pub/epel/epel-release-latest-9.noarch.rpm --output /tmp/epel-release-latest-9.noarch.rpm ; 	rpm -K /tmp/epel-release-latest-9.noarch.rpm ; 	rpm -ivh /tmp/epel-release-latest-9.noarch.rpm ; 	rm /tmp/epelkey.txt /tmp/epel-release-latest-9.noarch.rpm ; 	curl --fail https://archive.mariadb.org/PublicKey --output /tmp/MariaDB-Server-GPG-KEY ; 	gpg --batch --import /tmp/MariaDB-Server-GPG-KEY; 	gpg --batch --armor --export 177F4010FE56CA3336300305F1656F24C74CD1D8 > /tmp/MariaDB-Server-GPG-KEY ; 	rpmkeys --import /tmp/MariaDB-Server-GPG-KEY ; 	rm -rf "$GNUPGHOME" /tmp/MariaDB-Server-GPG-KEY ; 	unset GNUPGHOME ; 	microdnf update -y ; 	microdnf reinstall -y tzdata ; 	microdnf install -y procps-ng zstd xz gzip tar jemalloc gperftools-libs pwgen pv util-linux-core ; 	mkdir -p /etc/mysql/conf.d /etc/mysql/mariadb.conf.d/ /var/lib/mysql/mysql /run/mariadb /usr/lib64/galera ; 	chmod ugo+rwx,o+t /run/mariadb ; 	microdnf install -y MariaDB-backup-${MARIADB_VERSION}  MariaDB-server-${MARIADB_VERSION} ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib/libgalera_smm.so ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib64/galera/libgalera_smm.so ; 	openssl list -providers | awk '/^\s*fips/{f=1} f && /status: active/{print "FIPS is active"; found=1; exit 0} END { if (!found) { print "FIPS is not active"; exit 1} }'; 	microdnf clean all ; 	rmdir /var/lib/mysql/mysql ; 	chown -R mysql:mysql /var/lib/mysql /run/mariadb ; 	mkdir /licenses ; 	ln -s /usr/share/doc/MariaDB-server-${MARIADB_VERSION}/COPYING /licenses/GPL-2 ; 	ln -s /usr/share/licenses /licenses/package-licenses ; 	ln -s Apache-2.0-license /licenses/gosu # buildkit
# Fri, 11 Dec 2026 00:39:22 GMT
VOLUME [/var/lib/mysql]
# Fri, 11 Dec 2026 00:39:22 GMT
# ARGS: MARIADB_VERSION=11.8.10
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Fri, 11 Dec 2026 00:39:23 GMT
COPY healthcheck.sh /usr/local/bin/healthcheck.sh # buildkit
# Fri, 11 Dec 2026 00:39:24 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 11 Dec 2026 00:39:24 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 11 Dec 2026 00:39:24 GMT
USER mysql
# Fri, 11 Dec 2026 00:39:24 GMT
EXPOSE map[3306/tcp:{}]
# Fri, 11 Dec 2026 00:39:24 GMT
CMD ["mariadbd"]
```

-	Layers:
	-	`sha256:cff2ee8f60d3263eae1af0e521ab17bd280a615d4296bbb31e69a08107c569ec`  
		Last Modified: Thu, 10 Dec 2026 12:16:58 GMT  
		Size: 45.0 MB (45015588 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cafe27477a1b414bfc3a33417f9cfd88c3cda3187b1422b3ca61ff72affb7e34`  
		Last Modified: Fri, 11 Dec 2026 00:40:07 GMT  
		Size: 284.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8718da800770838b9e41b72ded0e2197f9fc55bb5713299f71364e94e1a6f335`  
		Last Modified: Fri, 11 Dec 2026 00:40:08 GMT  
		Size: 2.0 MB (1964985 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d0ea4d2ec096fa0a5848a89fca81f80a75e57997b4688675ac7ec22007076f88`  
		Last Modified: Fri, 11 Dec 2026 00:40:08 GMT  
		Size: 7.1 MB (7052812 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d2eb2d65024e97ce115b496eb450227171ae5a22d947a5309b275c5f5affabee`  
		Last Modified: Fri, 11 Dec 2026 00:40:07 GMT  
		Size: 301.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7e85a96248ad8779515dfb3de05bcb34e48ed3ae0a1535ce73c28bbc42861c4f`  
		Last Modified: Fri, 11 Dec 2026 00:40:08 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1e1499a59ef327de44bc0fb374bce060724d184ee2abc509694ceb8a64cffac1`  
		Last Modified: Fri, 11 Dec 2026 00:40:12 GMT  
		Size: 121.4 MB (121443618 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:428752fff4dcd21723f1ba70265640f764e79a380857830b9d23a33fde2b061f`  
		Last Modified: Fri, 11 Dec 2026 00:40:09 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b5cca12be10435d603447ccb2ad4e93a6e107dc2213eee3b1d2e905edc948ad`  
		Last Modified: Fri, 11 Dec 2026 00:40:09 GMT  
		Size: 4.2 KB (4219 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9973b69a3f1395138a43f15a7666e7877ac828c565eb2b1c99da29ece2f11852`  
		Last Modified: Fri, 11 Dec 2026 00:40:10 GMT  
		Size: 8.5 KB (8492 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mariadb:11-ubi` - unknown; unknown

```console
$ docker pull mariadb@sha256:7f670405327f14a6fbebadf6768e6342e047b45e878ba2e7e601ac9a4f697c87
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.8 MB (4752416 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:44d4ea6fdde5802b853fd466394330012306cfba1771e0be5b36cb770924fc6c`

```dockerfile
```

-	Layers:
	-	`sha256:f991279a0e3a54fead11ca46ff9405bb1973c970d857823ea72e5e6da3652c1e`  
		Last Modified: Fri, 11 Dec 2026 00:40:07 GMT  
		Size: 4.7 MB (4718708 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6920e70d0cf51a1c0f44ab29ae9668ab845fcc9f223211d5a14d13b57f2d05be`  
		Last Modified: Fri, 11 Dec 2026 00:40:07 GMT  
		Size: 33.7 KB (33708 bytes)  
		MIME: application/vnd.in-toto+json

### `mariadb:11-ubi` - linux; s390x

```console
$ docker pull mariadb@sha256:b686dcbfead39b96713015fda328d331e93d5219c03400398f1c90b5037721e7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **162.4 MB (162410951 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:622e60834fc3b96d87e68fa3126f361e01f08c39be1af2a2edfd3f870619d63f`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mariadbd"]`

```dockerfile
# Thu, 10 Dec 2026 06:02:01 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Thu, 10 Dec 2026 06:02:01 GMT
LABEL maintainer="Red Hat, Inc."
# Thu, 10 Dec 2026 06:02:01 GMT
LABEL vendor="Red Hat, Inc."
# Thu, 10 Dec 2026 06:02:01 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Thu, 10 Dec 2026 06:02:01 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Thu, 10 Dec 2026 06:02:01 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Thu, 10 Dec 2026 06:02:01 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Thu, 10 Dec 2026 06:02:01 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 10 Dec 2026 06:02:01 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 10 Dec 2026 06:02:02 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Thu, 10 Dec 2026 06:02:03 GMT
LABEL io.openshift.expose-services=""
# Thu, 10 Dec 2026 06:02:07 GMT
LABEL io.openshift.tags="minimal rhel9"
# Thu, 10 Dec 2026 06:02:13 GMT
ENV container oci
# Thu, 10 Dec 2026 06:02:15 GMT
COPY dir:713572279c524461ab61d0057955abc5c42fff9c33f901b283664abb7abab3b7 in /      
# Thu, 10 Dec 2026 06:02:16 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Thu, 10 Dec 2026 06:02:16 GMT
CMD ["/bin/bash"]
# Thu, 10 Dec 2026 06:02:16 GMT
COPY dir:e220ba7c2505474b822074314ec49f71d0265f791f7f816e0c5b77c839760d74 in /usr/share/buildinfo/      
# Thu, 10 Dec 2026 06:02:17 GMT
COPY dir:e220ba7c2505474b822074314ec49f71d0265f791f7f816e0c5b77c839760d74 in /root/buildinfo/      
# Thu, 10 Dec 2026 06:02:17 GMT
LABEL "org.opencontainers.image.created"="2026-12-10T06:00:39Z" "org.opencontainers.image.revision"="d20a1f59b3590312861c55fb4a04c9a4c0e91d0d" "build-date"="2026-12-10T06:00:39Z" "architecture"="s390x" "vcs-ref"="d20a1f59b3590312861c55fb4a04c9a4c0e91d0d" "vcs-type"="git" "release"="1796881798"org.opencontainers.image.created=2026-12-10T06:00:39Z,org.opencontainers.image.revision=d20a1f59b3590312861c55fb4a04c9a4c0e91d0d
# Fri, 11 Dec 2026 00:31:30 GMT
COPY openssl-fips.conf /etc/pki/tls/openssl-fips.cnf # buildkit
# Fri, 11 Dec 2026 00:31:34 GMT
ENV OPENSSL_CONF=/etc/pki/tls/openssl-fips.cnf
# Fri, 11 Dec 2026 00:31:34 GMT
RUN microdnf install -y shadow-utils && 	groupadd --gid 999 -r mysql && 	useradd -r -g mysql mysql --home-dir /var/lib/mysql --uid 999 && 	microdnf remove -y shadow-utils && 	microdnf clean all # buildkit
# Fri, 11 Dec 2026 00:31:34 GMT
ENV GOSU_VERSION=1.20
# Fri, 11 Dec 2026 00:31:38 GMT
RUN set -eux; 	rpmArch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$rpmArch" in 		aarch64) dpkgArch='arm64' ;; 		armv7*) dpkgArch='armhf' ;; 		i686) dpkgArch='i386' ;; 		ppc64le) dpkgArch='ppc64el' ;; 		s390x|riscv64) dpkgArch=$rpmArch ;; 		x86_64) dpkgArch='amd64' ;; 		*) echo >&2 "error: unknown/unsupported architecture '$rpmArch'"; exit 1 ;; 	esac; 	curl --fail --location --output /usr/local/bin/gosu https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch} ; 	curl --fail --location --output /usr/local/bin/gosu.asc https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch}.asc; 	GNUPGHOME="$(mktemp -d)"; 	export GNUPGHOME; 	microdnf install -y gnupg2; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	chmod a+x /usr/local/bin/gosu; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	gosu --version; 	gosu nobody true # buildkit
# Fri, 11 Dec 2026 00:31:38 GMT
COPY --chmod=0644 docker.cnf /etc/my.cnf.d/ # buildkit
# Fri, 11 Dec 2026 00:31:38 GMT
COPY MariaDB.repo /etc/yum.repos.d/ # buildkit
# Fri, 11 Dec 2026 00:31:38 GMT
LABEL name=MariaDB Server vendor=MariaDB Community version=11.8.10 release=Refer to Annotations org.opencontainers.image.{revision,source} summary=MariaDB Database description=MariaDB Database for relational SQL
# Fri, 11 Dec 2026 00:31:38 GMT
LABEL org.opencontainers.image.authors=MariaDB Community org.opencontainers.image.title=MariaDB Database org.opencontainers.image.description=MariaDB Database for relational SQL org.opencontainers.image.documentation=https://hub.docker.com/_/mariadb/ org.opencontainers.image.base.name=docker.io/redhat/ubi9-minimal org.opencontainers.image.licenses=GPL-2.0 org.opencontainers.image.source=https://github.com/MariaDB/mariadb-docker org.opencontainers.image.vendor=MariaDB Community org.opencontainers.image.version=11.8.10 org.opencontainers.image.url=https://github.com/MariaDB/mariadb-docker
# Fri, 11 Dec 2026 00:31:38 GMT
ARG MARIADB_VERSION=11.8.10
# Fri, 11 Dec 2026 00:31:38 GMT
ENV MARIADB_VERSION=11.8.10
# Fri, 11 Dec 2026 00:42:42 GMT
# ARGS: MARIADB_VERSION=11.8.10
RUN set -eux ; 	curl --fail https://dl.fedoraproject.org/pub/epel/RPM-GPG-KEY-EPEL-9 --output /tmp/epelkey.txt ; 	GNUPGHOME="$(mktemp -d)"; export GNUPGHOME ; 	gpg --batch --import /tmp/epelkey.txt ; 	gpg --batch --armor --export FF8AD1344597106ECE813B918A3872BF3228467C > /tmp/epelkey.txt ; 	rpmkeys --import /tmp/epelkey.txt ; 	curl --fail https://dl.fedoraproject.org/pub/epel/epel-release-latest-9.noarch.rpm --output /tmp/epel-release-latest-9.noarch.rpm ; 	rpm -K /tmp/epel-release-latest-9.noarch.rpm ; 	rpm -ivh /tmp/epel-release-latest-9.noarch.rpm ; 	rm /tmp/epelkey.txt /tmp/epel-release-latest-9.noarch.rpm ; 	curl --fail https://archive.mariadb.org/PublicKey --output /tmp/MariaDB-Server-GPG-KEY ; 	gpg --batch --import /tmp/MariaDB-Server-GPG-KEY; 	gpg --batch --armor --export 177F4010FE56CA3336300305F1656F24C74CD1D8 > /tmp/MariaDB-Server-GPG-KEY ; 	rpmkeys --import /tmp/MariaDB-Server-GPG-KEY ; 	rm -rf "$GNUPGHOME" /tmp/MariaDB-Server-GPG-KEY ; 	unset GNUPGHOME ; 	microdnf update -y ; 	microdnf reinstall -y tzdata ; 	microdnf install -y procps-ng zstd xz gzip tar jemalloc gperftools-libs pwgen pv util-linux-core ; 	mkdir -p /etc/mysql/conf.d /etc/mysql/mariadb.conf.d/ /var/lib/mysql/mysql /run/mariadb /usr/lib64/galera ; 	chmod ugo+rwx,o+t /run/mariadb ; 	microdnf install -y MariaDB-backup-${MARIADB_VERSION}  MariaDB-server-${MARIADB_VERSION} ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib/libgalera_smm.so ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib64/galera/libgalera_smm.so ; 	openssl list -providers | awk '/^\s*fips/{f=1} f && /status: active/{print "FIPS is active"; found=1; exit 0} END { if (!found) { print "FIPS is not active"; exit 1} }'; 	microdnf clean all ; 	rmdir /var/lib/mysql/mysql ; 	chown -R mysql:mysql /var/lib/mysql /run/mariadb ; 	mkdir /licenses ; 	ln -s /usr/share/doc/MariaDB-server-${MARIADB_VERSION}/COPYING /licenses/GPL-2 ; 	ln -s /usr/share/licenses /licenses/package-licenses ; 	ln -s Apache-2.0-license /licenses/gosu # buildkit
# Fri, 11 Dec 2026 00:42:42 GMT
VOLUME [/var/lib/mysql]
# Fri, 11 Dec 2026 00:42:43 GMT
# ARGS: MARIADB_VERSION=11.8.10
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Fri, 11 Dec 2026 00:42:43 GMT
COPY healthcheck.sh /usr/local/bin/healthcheck.sh # buildkit
# Fri, 11 Dec 2026 00:42:44 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 11 Dec 2026 00:42:44 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 11 Dec 2026 00:42:44 GMT
USER mysql
# Fri, 11 Dec 2026 00:42:44 GMT
EXPOSE map[3306/tcp:{}]
# Fri, 11 Dec 2026 00:42:44 GMT
CMD ["mariadbd"]
```

-	Layers:
	-	`sha256:93f3cb16a8ce618aec06944a4013ee05d598c571ddd4c33ebc0d6507f8e6486d`  
		Last Modified: Thu, 10 Dec 2026 06:44:29 GMT  
		Size: 38.7 MB (38723104 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eb9b59e98284d21a5e3776bc362f3acbc1d1014b38174a6a535e12846d0829e5`  
		Last Modified: Fri, 11 Dec 2026 00:43:31 GMT  
		Size: 279.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fe1274c8956f23ced31bab16cb398305bffe9db16edf483d3cb9e70a72ce7358`  
		Last Modified: Fri, 11 Dec 2026 00:43:31 GMT  
		Size: 2.0 MB (1980605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:be13e033b2e32f792c246be10e75146207ad95a353e7db930f106171a3773438`  
		Last Modified: Fri, 11 Dec 2026 00:43:31 GMT  
		Size: 7.1 MB (7076847 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a4f9efa434fc2c198fff01a39dda3e1e5d10509924fa77b72cdf02f9aa57a53b`  
		Last Modified: Fri, 11 Dec 2026 00:43:31 GMT  
		Size: 301.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:999a2a14b366f2a7a21fe0b89021788c2fd0c204e56bd7cff924424da6c4f257`  
		Last Modified: Fri, 11 Dec 2026 00:43:32 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b75f893d99681827802f5f2cbfc0ca94900754b05d69f9c35de8000b4fcc0388`  
		Last Modified: Fri, 11 Dec 2026 00:43:34 GMT  
		Size: 114.6 MB (114616653 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:91bfe5d19eeefbf5d04152bc4c27bb51d9047c50904ab3cb74863ae4aff1487b`  
		Last Modified: Fri, 11 Dec 2026 00:43:32 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:af471b55bcb9bd5c93b2ff327b654b5a57eb79095b7776833adff94fd2b0f794`  
		Last Modified: Fri, 11 Dec 2026 00:43:33 GMT  
		Size: 4.2 KB (4219 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:28c9000adf1b16c63811dd0b09e7f908952b4ec5a8f4b96186fd85cd816303c4`  
		Last Modified: Fri, 11 Dec 2026 00:43:33 GMT  
		Size: 8.5 KB (8493 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mariadb:11-ubi` - unknown; unknown

```console
$ docker pull mariadb@sha256:e184ddeb9e993a2b35bfa8c3aa0d1c41dd342d20acf069f3e2777c0232e1c990
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.7 MB (4746778 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eb03ed367cbd6c251eb083d63a348fa7a5fdb02b434c822381936357e486f84f`

```dockerfile
```

-	Layers:
	-	`sha256:1b0269fdb7872a3e33c372182f97b3ce5649d741e0276a8f3140e9a199fb3706`  
		Last Modified: Fri, 11 Dec 2026 00:43:31 GMT  
		Size: 4.7 MB (4713126 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3dbdcf36c4d58e2c038fa81b981353330a53cf6aa906d53da623389961c00b81`  
		Last Modified: Fri, 11 Dec 2026 00:43:31 GMT  
		Size: 33.7 KB (33652 bytes)  
		MIME: application/vnd.in-toto+json
