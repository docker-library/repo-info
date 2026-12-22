## `mariadb:11-ubi`

```console
$ docker pull mariadb@sha256:22b62e627132521aebdcabaaf3be2dd259c8c5ab60a4d2a3f2ff78658facd39e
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
$ docker pull mariadb@sha256:5f76b692f32539b3690bd2274ab1e0b68a786c02f102ea7e9c6299cfa251a800
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **177.9 MB (177861856 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5d9d18d72bd31957ed643fe2cb2857bd2a2ae58c51829ef9fb7d9715a7787e4c`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mariadbd"]`

```dockerfile
# Thu, 17 Dec 2026 08:37:05 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Thu, 17 Dec 2026 08:37:05 GMT
LABEL maintainer="Red Hat, Inc."
# Thu, 17 Dec 2026 08:37:05 GMT
LABEL vendor="Red Hat, Inc."
# Thu, 17 Dec 2026 08:37:05 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Thu, 17 Dec 2026 08:37:05 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Thu, 17 Dec 2026 08:37:05 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Thu, 17 Dec 2026 08:37:05 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Thu, 17 Dec 2026 08:37:05 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 17 Dec 2026 08:37:05 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 17 Dec 2026 08:37:05 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Thu, 17 Dec 2026 08:37:05 GMT
LABEL io.openshift.expose-services=""
# Thu, 17 Dec 2026 08:37:05 GMT
LABEL io.openshift.tags="minimal rhel9"
# Thu, 17 Dec 2026 08:37:05 GMT
ENV container oci
# Thu, 17 Dec 2026 08:37:06 GMT
COPY dir:473c18cd7b3d5ca4029d791f81ccd5748054017b46281ea23c75ec3d537d57e5 in /      
# Thu, 17 Dec 2026 08:37:07 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Thu, 17 Dec 2026 08:37:07 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 08:37:07 GMT
COPY dir:d8691412af6178321859f502764b12ae7d296171f75defed6134a417975de771 in /usr/share/buildinfo/      
# Thu, 17 Dec 2026 08:37:07 GMT
COPY dir:d8691412af6178321859f502764b12ae7d296171f75defed6134a417975de771 in /root/buildinfo/      
# Thu, 17 Dec 2026 08:37:08 GMT
LABEL "org.opencontainers.image.created"="2026-12-17T08:36:31Z" "org.opencontainers.image.revision"="9e33f8325fe013d44b5eebee8c592a2d91eae524" "build-date"="2026-12-17T08:36:31Z" "architecture"="ppc64le" "vcs-ref"="9e33f8325fe013d44b5eebee8c592a2d91eae524" "vcs-type"="git" "release"="1797496055"org.opencontainers.image.created=2026-12-17T08:36:31Z,org.opencontainers.image.revision=9e33f8325fe013d44b5eebee8c592a2d91eae524
# Fri, 18 Dec 2026 23:59:36 GMT
COPY openssl-fips.conf /etc/pki/tls/openssl-fips.cnf # buildkit
# Fri, 18 Dec 2026 23:59:40 GMT
ENV OPENSSL_CONF=/etc/pki/tls/openssl-fips.cnf
# Fri, 18 Dec 2026 23:59:40 GMT
RUN microdnf install -y shadow-utils && 	groupadd --gid 999 -r mysql && 	useradd -r -g mysql mysql --home-dir /var/lib/mysql --uid 999 && 	microdnf remove -y shadow-utils && 	microdnf clean all # buildkit
# Fri, 18 Dec 2026 23:59:40 GMT
ENV GOSU_VERSION=1.20
# Fri, 18 Dec 2026 23:59:45 GMT
RUN set -eux; 	rpmArch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$rpmArch" in 		aarch64) dpkgArch='arm64' ;; 		armv7*) dpkgArch='armhf' ;; 		i686) dpkgArch='i386' ;; 		ppc64le) dpkgArch='ppc64el' ;; 		s390x|riscv64) dpkgArch=$rpmArch ;; 		x86_64) dpkgArch='amd64' ;; 		*) echo >&2 "error: unknown/unsupported architecture '$rpmArch'"; exit 1 ;; 	esac; 	curl --fail --location --output /usr/local/bin/gosu https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch} ; 	curl --fail --location --output /usr/local/bin/gosu.asc https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch}.asc; 	GNUPGHOME="$(mktemp -d)"; 	export GNUPGHOME; 	microdnf install -y gnupg2; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	chmod a+x /usr/local/bin/gosu; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 22 Dec 2026 05:58:32 GMT
COPY --chmod=0644 docker.cnf /etc/my.cnf.d/ # buildkit
# Tue, 22 Dec 2026 05:58:33 GMT
COPY MariaDB.repo /etc/yum.repos.d/ # buildkit
# Tue, 22 Dec 2026 05:58:33 GMT
LABEL name=MariaDB Server vendor=MariaDB Community version=11.8.10 release=Refer to Annotations org.opencontainers.image.{revision,source} summary=MariaDB Database description=MariaDB Database for relational SQL
# Tue, 22 Dec 2026 05:58:33 GMT
LABEL org.opencontainers.image.authors=MariaDB Community org.opencontainers.image.title=MariaDB Database org.opencontainers.image.description=MariaDB Database for relational SQL org.opencontainers.image.documentation=https://hub.docker.com/_/mariadb/ org.opencontainers.image.base.name=docker.io/redhat/ubi9-minimal org.opencontainers.image.licenses=GPL-2.0 org.opencontainers.image.source=https://github.com/MariaDB/mariadb-docker org.opencontainers.image.vendor=MariaDB Community org.opencontainers.image.version=11.8.10 org.opencontainers.image.url=https://github.com/MariaDB/mariadb-docker
# Tue, 22 Dec 2026 05:58:33 GMT
ARG MARIADB_VERSION=11.8.10
# Tue, 22 Dec 2026 05:58:33 GMT
ENV MARIADB_VERSION=11.8.10
# Tue, 22 Dec 2026 05:59:24 GMT
# ARGS: MARIADB_VERSION=11.8.10
RUN set -eux ; 	curl --fail https://dl.fedoraproject.org/pub/epel/RPM-GPG-KEY-EPEL-9 --output /tmp/epelkey.txt ; 	GNUPGHOME="$(mktemp -d)"; export GNUPGHOME ; 	gpg --batch --import /tmp/epelkey.txt ; 	gpg --batch --armor --export FF8AD1344597106ECE813B918A3872BF3228467C > /tmp/epelkey.txt ; 	rpmkeys --import /tmp/epelkey.txt ; 	curl --fail https://dl.fedoraproject.org/pub/epel/epel-release-latest-9.noarch.rpm --output /tmp/epel-release-latest-9.noarch.rpm ; 	rpm -K /tmp/epel-release-latest-9.noarch.rpm ; 	rpm -ivh /tmp/epel-release-latest-9.noarch.rpm ; 	rm /tmp/epelkey.txt /tmp/epel-release-latest-9.noarch.rpm ; 	curl --fail https://archive.mariadb.org/PublicKey --output /tmp/MariaDB-Server-GPG-KEY ; 	gpg --batch --import /tmp/MariaDB-Server-GPG-KEY; 	gpg --batch --armor --export 177F4010FE56CA3336300305F1656F24C74CD1D8 > /tmp/MariaDB-Server-GPG-KEY ; 	rpmkeys --import /tmp/MariaDB-Server-GPG-KEY ; 	rm -rf "$GNUPGHOME" /tmp/MariaDB-Server-GPG-KEY ; 	unset GNUPGHOME ; 	microdnf update -y ; 	microdnf reinstall -y tzdata ; 	microdnf install -y procps-ng zstd xz gzip tar jemalloc gperftools-libs pwgen pv util-linux-core ; 	mkdir -p /etc/mysql/conf.d /etc/mysql/mariadb.conf.d/ /var/lib/mysql/mysql /run/mariadb /usr/lib64/galera ; 	chmod ugo+rwx,o+t /run/mariadb ; 	microdnf install -y MariaDB-backup-${MARIADB_VERSION}  MariaDB-server-${MARIADB_VERSION} ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib/libgalera_smm.so ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib64/galera/libgalera_smm.so ; 	openssl list -providers | awk '/^\s*fips/{f=1} f && /status: active/{print "FIPS is active"; found=1; exit 0} END { if (!found) { print "FIPS is not active"; exit 1} }'; 	microdnf clean all ; 	rmdir /var/lib/mysql/mysql ; 	chown -R mysql:mysql /var/lib/mysql /run/mariadb ; 	mkdir /licenses ; 	ln -s /usr/share/doc/MariaDB-server-${MARIADB_VERSION}/COPYING /licenses/GPL-2 ; 	ln -s /usr/share/licenses /licenses/package-licenses ; 	ln -s Apache-2.0-license /licenses/gosu # buildkit
# Tue, 22 Dec 2026 05:59:24 GMT
VOLUME [/var/lib/mysql]
# Tue, 22 Dec 2026 05:59:25 GMT
# ARGS: MARIADB_VERSION=11.8.10
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Tue, 22 Dec 2026 05:59:25 GMT
COPY healthcheck.sh /usr/local/bin/healthcheck.sh # buildkit
# Tue, 22 Dec 2026 05:59:26 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 05:59:26 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 05:59:26 GMT
USER mysql
# Tue, 22 Dec 2026 05:59:26 GMT
EXPOSE map[3306/tcp:{}]
# Tue, 22 Dec 2026 05:59:26 GMT
CMD ["mariadbd"]
```

-	Layers:
	-	`sha256:653e68e432dd1b4d31c0752425129a2473b1a583cbccbf55d42bb805f28c70c1`  
		Last Modified: Thu, 17 Dec 2026 12:18:52 GMT  
		Size: 45.1 MB (45062497 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7be8c937557af016a5d1a3b4277d2b3a082f473eb97670cee3020e2c4cf96220`  
		Last Modified: Sat, 19 Dec 2026 00:01:30 GMT  
		Size: 284.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b1d1804378aee4aacad31d8b793a4b19d416e8548b324c277b9e2d9c161c18b1`  
		Last Modified: Sat, 19 Dec 2026 00:01:31 GMT  
		Size: 2.0 MB (1965231 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0af5769b6ecf791eed3730904593738eedd30ae858d3ef5d65c5b31d8b04b52a`  
		Last Modified: Sat, 19 Dec 2026 00:01:31 GMT  
		Size: 7.1 MB (7052516 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b50d9ae977597d96409bc2b48f0a04d061205e055620e568233b3676cfacc7f5`  
		Last Modified: Tue, 22 Dec 2026 06:00:21 GMT  
		Size: 301.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:567ac00383b7e267c5586d59f9e9c6b9d5ade0643a77153069d2e13a485e6686`  
		Last Modified: Tue, 22 Dec 2026 06:00:21 GMT  
		Size: 337.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2bbc5b0e7c11a3554921b4bb2774b20aae206a2b7cfd27b2883fb651185df21`  
		Last Modified: Tue, 22 Dec 2026 06:00:25 GMT  
		Size: 123.8 MB (123767863 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a919e542ace8878aba39dc9b0bb202f082d23382bc136bb81c229d3868395abd`  
		Last Modified: Tue, 22 Dec 2026 06:00:22 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6bb8720f6ea239aa78a8cb54b5258d9c9f9ec5c756ab1bae51c224e4672d0231`  
		Last Modified: Tue, 22 Dec 2026 06:00:23 GMT  
		Size: 4.2 KB (4217 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a5c15625de444a6295f568c3e5a8d69901313b41d31cf0bb6cf1bbf3ae76657d`  
		Last Modified: Tue, 22 Dec 2026 06:00:23 GMT  
		Size: 8.5 KB (8494 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mariadb:11-ubi` - unknown; unknown

```console
$ docker pull mariadb@sha256:746f10e19636473e7d9fdcd0c39ddc84a2b39273f9a80021ed70b5eb875a0210
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.8 MB (4818971 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e63450bf901d5e8197c70d221d2f8cd3765c4abd0b7dd5b2af1273ff56adfefa`

```dockerfile
```

-	Layers:
	-	`sha256:26e9f53aaf4ac195d5627e9003b5c245f94f4020db131df23fee803a8e5debc3`  
		Last Modified: Tue, 22 Dec 2026 06:00:22 GMT  
		Size: 4.8 MB (4785263 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f5ac9ebe1d861a69e3f3e9c627ec5624e6ca1d4a6cfbb1491a177fc4e52d0651`  
		Last Modified: Tue, 22 Dec 2026 06:00:21 GMT  
		Size: 33.7 KB (33708 bytes)  
		MIME: application/vnd.in-toto+json

### `mariadb:11-ubi` - linux; s390x

```console
$ docker pull mariadb@sha256:306009d71408623f686b66d47b368a8de1538c652168dbe662879e61693c60b7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **162.4 MB (162405085 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:43798cf9643ae50fcc6f1306ec2083c250ed8942eb9294be4941099864d6cb46`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mariadbd"]`

```dockerfile
# Thu, 17 Dec 2026 08:36:14 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Thu, 17 Dec 2026 08:36:14 GMT
LABEL maintainer="Red Hat, Inc."
# Thu, 17 Dec 2026 08:36:14 GMT
LABEL vendor="Red Hat, Inc."
# Thu, 17 Dec 2026 08:36:14 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Thu, 17 Dec 2026 08:36:14 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Thu, 17 Dec 2026 08:36:14 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Thu, 17 Dec 2026 08:36:14 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Thu, 17 Dec 2026 08:36:14 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 17 Dec 2026 08:36:15 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 17 Dec 2026 08:36:15 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Thu, 17 Dec 2026 08:36:15 GMT
LABEL io.openshift.expose-services=""
# Thu, 17 Dec 2026 08:36:15 GMT
LABEL io.openshift.tags="minimal rhel9"
# Thu, 17 Dec 2026 08:36:15 GMT
ENV container oci
# Thu, 17 Dec 2026 08:36:16 GMT
COPY dir:26e26a4f132bb9f143df2ae001795ec33f9c3054aa7d450a40e0100ec9b904df in /      
# Thu, 17 Dec 2026 08:36:16 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Thu, 17 Dec 2026 08:36:16 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 08:36:16 GMT
COPY dir:34b61575d5ce282a08db937610c01a32be65bf6a4767b52af4306f9677f99d5e in /usr/share/buildinfo/      
# Thu, 17 Dec 2026 08:36:17 GMT
COPY dir:34b61575d5ce282a08db937610c01a32be65bf6a4767b52af4306f9677f99d5e in /root/buildinfo/      
# Thu, 17 Dec 2026 08:36:17 GMT
LABEL "org.opencontainers.image.created"="2026-12-17T08:35:03Z" "org.opencontainers.image.revision"="9e33f8325fe013d44b5eebee8c592a2d91eae524" "build-date"="2026-12-17T08:35:03Z" "architecture"="s390x" "vcs-ref"="9e33f8325fe013d44b5eebee8c592a2d91eae524" "vcs-type"="git" "release"="1797496055"org.opencontainers.image.created=2026-12-17T08:35:03Z,org.opencontainers.image.revision=9e33f8325fe013d44b5eebee8c592a2d91eae524
# Fri, 18 Dec 2026 21:46:08 GMT
COPY openssl-fips.conf /etc/pki/tls/openssl-fips.cnf # buildkit
# Fri, 18 Dec 2026 21:46:10 GMT
ENV OPENSSL_CONF=/etc/pki/tls/openssl-fips.cnf
# Fri, 18 Dec 2026 21:46:10 GMT
RUN microdnf install -y shadow-utils && 	groupadd --gid 999 -r mysql && 	useradd -r -g mysql mysql --home-dir /var/lib/mysql --uid 999 && 	microdnf remove -y shadow-utils && 	microdnf clean all # buildkit
# Fri, 18 Dec 2026 21:46:10 GMT
ENV GOSU_VERSION=1.20
# Fri, 18 Dec 2026 21:46:13 GMT
RUN set -eux; 	rpmArch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$rpmArch" in 		aarch64) dpkgArch='arm64' ;; 		armv7*) dpkgArch='armhf' ;; 		i686) dpkgArch='i386' ;; 		ppc64le) dpkgArch='ppc64el' ;; 		s390x|riscv64) dpkgArch=$rpmArch ;; 		x86_64) dpkgArch='amd64' ;; 		*) echo >&2 "error: unknown/unsupported architecture '$rpmArch'"; exit 1 ;; 	esac; 	curl --fail --location --output /usr/local/bin/gosu https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch} ; 	curl --fail --location --output /usr/local/bin/gosu.asc https://github.com/tianon/gosu/releases/download/${GOSU_VERSION}/gosu-${dpkgArch}.asc; 	GNUPGHOME="$(mktemp -d)"; 	export GNUPGHOME; 	microdnf install -y gnupg2; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	chmod a+x /usr/local/bin/gosu; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 	gosu --version; 	gosu nobody true # buildkit
# Sun, 20 Dec 2026 06:19:43 GMT
COPY --chmod=0644 docker.cnf /etc/my.cnf.d/ # buildkit
# Sun, 20 Dec 2026 06:19:43 GMT
COPY MariaDB.repo /etc/yum.repos.d/ # buildkit
# Sun, 20 Dec 2026 06:19:43 GMT
LABEL name=MariaDB Server vendor=MariaDB Community version=11.8.10 release=Refer to Annotations org.opencontainers.image.{revision,source} summary=MariaDB Database description=MariaDB Database for relational SQL
# Sun, 20 Dec 2026 06:19:43 GMT
LABEL org.opencontainers.image.authors=MariaDB Community org.opencontainers.image.title=MariaDB Database org.opencontainers.image.description=MariaDB Database for relational SQL org.opencontainers.image.documentation=https://hub.docker.com/_/mariadb/ org.opencontainers.image.base.name=docker.io/redhat/ubi9-minimal org.opencontainers.image.licenses=GPL-2.0 org.opencontainers.image.source=https://github.com/MariaDB/mariadb-docker org.opencontainers.image.vendor=MariaDB Community org.opencontainers.image.version=11.8.10 org.opencontainers.image.url=https://github.com/MariaDB/mariadb-docker
# Sun, 20 Dec 2026 06:19:43 GMT
ARG MARIADB_VERSION=11.8.10
# Sun, 20 Dec 2026 06:19:43 GMT
ENV MARIADB_VERSION=11.8.10
# Sun, 20 Dec 2026 06:37:59 GMT
# ARGS: MARIADB_VERSION=11.8.10
RUN set -eux ; 	curl --fail https://dl.fedoraproject.org/pub/epel/RPM-GPG-KEY-EPEL-9 --output /tmp/epelkey.txt ; 	GNUPGHOME="$(mktemp -d)"; export GNUPGHOME ; 	gpg --batch --import /tmp/epelkey.txt ; 	gpg --batch --armor --export FF8AD1344597106ECE813B918A3872BF3228467C > /tmp/epelkey.txt ; 	rpmkeys --import /tmp/epelkey.txt ; 	curl --fail https://dl.fedoraproject.org/pub/epel/epel-release-latest-9.noarch.rpm --output /tmp/epel-release-latest-9.noarch.rpm ; 	rpm -K /tmp/epel-release-latest-9.noarch.rpm ; 	rpm -ivh /tmp/epel-release-latest-9.noarch.rpm ; 	rm /tmp/epelkey.txt /tmp/epel-release-latest-9.noarch.rpm ; 	curl --fail https://archive.mariadb.org/PublicKey --output /tmp/MariaDB-Server-GPG-KEY ; 	gpg --batch --import /tmp/MariaDB-Server-GPG-KEY; 	gpg --batch --armor --export 177F4010FE56CA3336300305F1656F24C74CD1D8 > /tmp/MariaDB-Server-GPG-KEY ; 	rpmkeys --import /tmp/MariaDB-Server-GPG-KEY ; 	rm -rf "$GNUPGHOME" /tmp/MariaDB-Server-GPG-KEY ; 	unset GNUPGHOME ; 	microdnf update -y ; 	microdnf reinstall -y tzdata ; 	microdnf install -y procps-ng zstd xz gzip tar jemalloc gperftools-libs pwgen pv util-linux-core ; 	mkdir -p /etc/mysql/conf.d /etc/mysql/mariadb.conf.d/ /var/lib/mysql/mysql /run/mariadb /usr/lib64/galera ; 	chmod ugo+rwx,o+t /run/mariadb ; 	microdnf install -y MariaDB-backup-${MARIADB_VERSION}  MariaDB-server-${MARIADB_VERSION} ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib/libgalera_smm.so ; 	ln -s /usr/lib64/galera-4/libgalera_smm.so /usr/lib64/galera/libgalera_smm.so ; 	openssl list -providers | awk '/^\s*fips/{f=1} f && /status: active/{print "FIPS is active"; found=1; exit 0} END { if (!found) { print "FIPS is not active"; exit 1} }'; 	microdnf clean all ; 	rmdir /var/lib/mysql/mysql ; 	chown -R mysql:mysql /var/lib/mysql /run/mariadb ; 	mkdir /licenses ; 	ln -s /usr/share/doc/MariaDB-server-${MARIADB_VERSION}/COPYING /licenses/GPL-2 ; 	ln -s /usr/share/licenses /licenses/package-licenses ; 	ln -s Apache-2.0-license /licenses/gosu # buildkit
# Sun, 20 Dec 2026 06:37:59 GMT
VOLUME [/var/lib/mysql]
# Sun, 20 Dec 2026 06:37:59 GMT
# ARGS: MARIADB_VERSION=11.8.10
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Sun, 20 Dec 2026 06:37:59 GMT
COPY healthcheck.sh /usr/local/bin/healthcheck.sh # buildkit
# Sun, 20 Dec 2026 06:37:59 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sun, 20 Dec 2026 06:37:59 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sun, 20 Dec 2026 06:37:59 GMT
USER mysql
# Sun, 20 Dec 2026 06:37:59 GMT
EXPOSE map[3306/tcp:{}]
# Sun, 20 Dec 2026 06:37:59 GMT
CMD ["mariadbd"]
```

-	Layers:
	-	`sha256:04da6777edf737866854dca9f9d134bfa6fee23d1fbdaed29ded3886d09eafc0`  
		Last Modified: Thu, 17 Dec 2026 10:05:25 GMT  
		Size: 38.7 MB (38711785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:76da24a62818003848b3f2ba04632c9f23dd389b847a5472e6ce1498c0eb2af7`  
		Last Modified: Fri, 18 Dec 2026 21:47:02 GMT  
		Size: 285.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a63612a89ccea8c83f9062f5f51b479a9e475a2a97b1466108791655ede7a0e`  
		Last Modified: Fri, 18 Dec 2026 21:47:02 GMT  
		Size: 2.0 MB (1981395 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c832c4ce6f1308ae47f1c433eeb8a9d7a11cb4dceef3c2685d1455324c24b5ad`  
		Last Modified: Fri, 18 Dec 2026 21:47:02 GMT  
		Size: 7.1 MB (7082748 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c255172e30115b4fe36a8f706259da65e2efec1a4fe6bfaf5d040b5181daa63d`  
		Last Modified: Sun, 20 Dec 2026 06:38:31 GMT  
		Size: 295.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f9a9d8e0d772360d7f1e4abfcb9868f74e791f8a63ba1764c92fc9dddf55ebe`  
		Last Modified: Sun, 20 Dec 2026 06:38:31 GMT  
		Size: 330.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:065446a11a6069c0fe046843a66c96a14ba88eb64e252b03067fe85a42e0a8c9`  
		Last Modified: Sun, 20 Dec 2026 06:38:33 GMT  
		Size: 114.6 MB (114615423 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7cf30da88628737d52809bb0853b22ad0e30bbf9f4743dc745096ae56021b0f9`  
		Last Modified: Sun, 20 Dec 2026 06:38:31 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7caa006ca1713fb477b1d6ebfc3d8998fe16c02349fd9e5de8e6ce811518429d`  
		Last Modified: Sun, 20 Dec 2026 06:38:32 GMT  
		Size: 4.2 KB (4216 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:323fee111faa38e0cae151f8c35092e7a189b021118640f55ceced1116d0d2c6`  
		Last Modified: Sun, 20 Dec 2026 06:38:32 GMT  
		Size: 8.5 KB (8492 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mariadb:11-ubi` - unknown; unknown

```console
$ docker pull mariadb@sha256:5013ac2ed1f91a2c3b5ef7f62a94c5bd4e4c6d718b2d7c871090643cc6f0ff13
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.8 MB (4810088 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:84b26c37c64c08595bb20da51176c5276e5a6b6c66878a69d408710748821d24`

```dockerfile
```

-	Layers:
	-	`sha256:bc156e1514cb731de28f0123c98ba03999b4f6496432f76b0b14fa698be128db`  
		Last Modified: Sun, 20 Dec 2026 06:38:31 GMT  
		Size: 4.8 MB (4776436 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3eb9297bcac1367c12ca473846d0ade9e13182a9b0929df00770b53593e9ae14`  
		Last Modified: Sun, 20 Dec 2026 06:38:31 GMT  
		Size: 33.7 KB (33652 bytes)  
		MIME: application/vnd.in-toto+json
